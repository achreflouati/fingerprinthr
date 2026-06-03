<template>
	<ion-page>
		<ion-content class="ion-padding">
			<div class="flex h-screen w-screen flex-col justify-center bg-white">
				<div class="flex flex-col mx-auto gap-3 items-center">
					<FrappeHRLogo class="h-8 w-8" />
					<div class="text-3xl font-semibold text-gray-900 text-center">
						{{ __("Login to Frappe HR") }}
					</div>
				</div>

				<div class="mx-auto mt-10 w-full px-8 sm:w-96">
					<form v-if="!user_pass_login_disabled.data" class="flex flex-col space-y-4" @submit.prevent="submit">
						<Input
							:label="__('Email')"
							:placeholder="__('johndoe@mail.com')"
							v-model="email"
							type="text"
							autocomplete="username"
						/>
						<Input
							:label="__('Password')"
							type="password"
							placeholder="••••••"
							v-model="password"
							autocomplete="current-password"
						/>
						<ErrorMessage :message="errorMessage" />
						<Button
							:loading="session.login.loading"
							variant="solid"
							class="disabled:bg-gray-700 disabled:text-white !mt-6"
						>
							{{ __("Login") }}
						</Button>
					</form>

					<!-- Séparateur -->
					<div class="flex items-center gap-3 mt-6">
						<div class="flex-1 h-px bg-gray-200"></div>
						<span class="text-xs text-gray-400">{{ __("ou") }}</span>
						<div class="flex-1 h-px bg-gray-200"></div>
					</div>

					<!-- Bouton empreinte digitale -->
					<button
						type="button"
						:disabled="fpLoading"
						@click="loginWithFingerprint"
						class="mt-4 w-full flex flex-col items-center justify-center gap-2 py-5 rounded-xl border-2 border-gray-200 hover:border-gray-400 hover:bg-gray-50 active:scale-95 transition-all disabled:opacity-50"
					>
						<div
							:class="[
								'w-14 h-14 rounded-full flex items-center justify-center transition-all',
								fpLoading ? 'bg-blue-50 animate-pulse' : 'bg-gray-100',
								fpError ? '!bg-red-50' : '',
							]"
						>
							<svg
								xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none"
								stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"
								:class="['w-8 h-8 transition-colors', fpLoading ? 'text-blue-500' : 'text-gray-500', fpError ? '!text-red-400' : '']"
							>
								<path d="M17.657 6.343A8 8 0 0 0 4.343 19.657"/>
								<path d="M6.343 4.343A8 8 0 0 1 19.657 17.657"/>
								<path d="M8 12a4 4 0 0 1 8 0c0 3-1.5 6-4 7"/>
								<path d="M12 12v.01"/>
							</svg>
						</div>
						<span class="text-sm font-medium text-gray-700">
							{{ fpLoading ? __("Scan en cours...") : __("Se connecter par empreinte") }}
						</span>
						<span v-if="fpError" class="text-xs text-red-500">{{ fpError }}</span>
					</button>

					<template v-if="authProviders.data?.length">
						<div v-if="!user_pass_login_disabled.data" class="text-center text-sm text-gray-600 my-4">or</div>
						<div class="space-y-4">
							<a
								v-for="provider in authProviders.data"
								:key="provider.name"
								class="flex items-center justify-center gap-2 transition-colors focus:outline-none text-gray-800 bg-gray-100 hover:bg-gray-200 active:bg-gray-300 focus-visible:ring focus-visible:ring-gray-400 h-7 text-base p-2 rounded"
								:href="provider.auth_url"
							>
								<img class="h-4 w-4" :src="provider.icon" :alt="provider.provider_name" />
								<span>Login with {{ provider.provider_name }}</span>
							</a>
						</div>
					</template>

					<div v-else-if="user_pass_login_disabled.data" class="text-center text-gray-600 py-8">{{ __("No login methods are available. Please contact your administrator.") }}</div>
				</div>
			</div>

			<Dialog v-model="resetPassword.showDialog">
				<template #body-title>
					<h2 class="text-lg font-bold">{{ __("Reset Password") }} </h2>
				</template>
				<template #body-content>
					<p>
						{{ __("Your password has expired. Please reset your password to continue") }}
					</p>
				</template>
				<template #actions>
					<a
						class="inline-flex items-center justify-center gap-2 transition-colors focus:outline-none text-white bg-gray-900 hover:bg-gray-800 active:bg-gray-700 focus-visible:ring focus-visible:ring-gray-400 h-7 text-base px-2 rounded"
						:href="resetPassword.link"
						target="_blank"
					>
						{{ __("Go to Reset Password page") }}
					</a>
				</template>
			</Dialog>

			<Dialog v-model="otp.showDialog">
				<template #body-title>
					<h2 class="text-lg font-bold">{{ __("OTP Verification") }}</h2>
				</template>
				<template #body-content>
					<p class="mb-4" v-if="otp.verification.prompt">
						{{ otp.verification.prompt }}
					</p>

					<form class="flex flex-col space-y-4" @submit.prevent="submit">
						<Input
							:label="__('OTP Code')"
							type="text"
							placeholder="000000"
							v-model="otp.code"
							autocomplete="one-time-code"
						/>
						<ErrorMessage :message="errorMessage" />
						<Button
							:loading="session.otp.loading"
							variant="solid"
							class="disabled:bg-gray-700 disabled:text-white !mt-6"
						>
							{{ __("Verify") }}
						</Button>
					</form>
				</template>
			</Dialog>
		</ion-content>
	</ion-page>
</template>

<script setup>
import { IonPage, IonContent } from "@ionic/vue"
import { inject, reactive, ref } from "vue"
import { useRouter } from "vue-router"
import { Input, Button, ErrorMessage, Dialog, createResource, call } from "frappe-ui"

import FrappeHRLogo from "@/components/icons/FrappeHRLogo.vue"

const email = ref(null)
const password = ref(null)
const errorMessage = ref("")

const resetPassword = reactive({
	showDialog: false,
	link: "",
})
const otp = reactive({
	showDialog: false,
	tmp_id: "",
	code: "",
	verification: {},
})

const session = inject("$session")
const __ = inject("$translate")
const router = useRouter()

// ── Empreinte digitale (WebAuthn) ────────────────────────────────────────
const fpLoading = ref(false)
const fpError = ref("")

async function loginWithFingerprint() {
	fpLoading.value = true
	fpError.value = ""
	try {
		if (!window.PublicKeyCredential) {
			fpError.value = __("Votre appareil ne supporte pas la biométrie.")
			return
		}
		const begin = await call("lsi_provisioning.fingerprint_api.webauthn_login_begin")
		if (!begin?.challenge) {
			fpError.value = __("Aucune empreinte enregistrée sur ce serveur.")
			return
		}
		const assertion = await navigator.credentials.get({
			publicKey: {
				challenge: _b64ToBytes(begin.challenge),
				allowCredentials: begin.allow_credentials.map((c) => ({
					id: _b64ToBytes(c.id),
					type: "public-key",
				})),
				userVerification: "required",
				timeout: 30000,
			},
		})
		const result = await call("lsi_provisioning.fingerprint_api.webauthn_login_complete", {
			credential_id: _bytesToB64(new Uint8Array(assertion.rawId)),
			authenticator_data: _bytesToB64(new Uint8Array(assertion.response.authenticatorData)),
			client_data_json: _bytesToB64(new Uint8Array(assertion.response.clientDataJSON)),
			signature: _bytesToB64(new Uint8Array(assertion.response.signature)),
		})
		if (result?.message === "Logged In") {
			router.replace({ path: "/" })
		} else {
			fpError.value = __("Authentification échouée. Réessayez.")
		}
	} catch (err) {
		fpError.value = err.name === "NotAllowedError"
			? __("Scan annulé.")
			: __("Erreur biométrique. Réessayez.")
	} finally {
		fpLoading.value = false
	}
}

function _b64ToBytes(b64) {
	const s = atob(b64.replace(/-/g, "+").replace(/_/g, "/"))
	return Uint8Array.from(s, (c) => c.charCodeAt(0))
}

function _bytesToB64(bytes) {
	return btoa(String.fromCharCode(...bytes)).replace(/\+/g, "-").replace(/\//g, "_").replace(/=/g, "")
}
// ─────────────────────────────────────────────────────────────────────────

async function submit(e) {
	try {
		let response
		if (otp.showDialog) {
			response = await session.otp(otp.tmp_id, otp.code)
		} else {
			response = await session.login(email.value, password.value)
		}
		if (response.message === "Password Reset") {
			resetPassword.showDialog = true
			resetPassword.link = response.redirect_to
		} else {
			resetPassword.showDialog = false
			resetPassword.link = ""
		}
		if (response.verification) {
			if (response.verification.setup) {
				otp.showDialog = true
				otp.tmp_id = response.tmp_id
				otp.verification = response.verification
			} else {
				window.open("/login?redirect-to=" + encodeURIComponent(window.location.pathname), "_blank")
			}
		}
	} catch (error) {
		errorMessage.value = error.messages.join("\n")
	}
}

const user_pass_login_disabled = createResource({
	url: "hrms.api.system_settings.get_user_pass_login_disabled",
	method: 'GET',
	initialData: 1,
	auto: true,
})

const authProviders = createResource({
	url: "hrms.api.oauth.oauth_providers",
	auto: true,
})
</script>
