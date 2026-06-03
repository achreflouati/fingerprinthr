<template>
	<ion-page>
		<ion-content class="ion-padding">
			<div class="flex min-h-screen w-full flex-col justify-center bg-white px-6 py-12">

				<!-- Logo + titre -->
				<div class="flex flex-col items-center gap-3 mb-10">
					<div class="flex h-16 w-16 items-center justify-center rounded-2xl bg-green-50 shadow-sm">
						<FrappeHRLogo class="h-10 w-10" />
					</div>
					<h1 class="text-2xl font-bold text-gray-900">{{ __("Fingerprint HR") }}</h1>
					<p class="text-sm text-gray-500">{{ __("Connectez-vous à votre espace RH") }}</p>
				</div>

				<div class="mx-auto w-full max-w-sm">

					<!-- Formulaire email / mot de passe -->
					<form v-if="!user_pass_login_disabled.data" class="flex flex-col gap-4" @submit.prevent="submit">
						<Input
							:label="__('Email')"
							:placeholder="__('exemple@entreprise.com')"
							v-model="email"
							type="text"
							autocomplete="username"
						/>
						<Input
							:label="__('Mot de passe')"
							type="password"
							placeholder="••••••••"
							v-model="password"
							autocomplete="current-password"
						/>
						<ErrorMessage :message="errorMessage" />
						<Button
							:loading="session.login.loading"
							variant="solid"
							class="!mt-2 h-11 rounded-xl bg-gray-900 text-white hover:bg-gray-700 disabled:opacity-60"
						>
							{{ __("Se connecter") }}
						</Button>
					</form>

					<!-- Séparateur -->
					<div class="flex items-center gap-3 my-6">
						<div class="flex-1 h-px bg-gray-200"></div>
						<span class="text-xs font-medium text-gray-400 uppercase tracking-wide">{{ __("ou") }}</span>
						<div class="flex-1 h-px bg-gray-200"></div>
					</div>

					<!-- Bouton empreinte digitale -->
					<button
						type="button"
						:disabled="fpLoading"
						@click="loginWithFingerprint"
						:class="[
							'w-full flex items-center gap-4 px-5 py-4 rounded-2xl border-2 transition-all duration-200',
							fpError
								? 'border-red-200 bg-red-50'
								: fpSuccess
								? 'border-green-200 bg-green-50'
								: 'border-gray-200 bg-gray-50 hover:border-blue-300 hover:bg-blue-50 active:scale-98',
							fpLoading ? 'opacity-80' : '',
						]"
					>
						<!-- Icône cercle -->
						<div
							:class="[
								'flex h-14 w-14 shrink-0 items-center justify-center rounded-full transition-all duration-300',
								fpLoading ? 'bg-blue-100 animate-pulse' :
								fpError   ? 'bg-red-100' :
								fpSuccess  ? 'bg-green-100' : 'bg-white shadow',
							]"
						>
							<!-- Fingerprint SVG -->
							<svg v-if="!fpLoading && !fpSuccess" xmlns="http://www.w3.org/2000/svg"
								viewBox="0 0 24 24" fill="none" stroke="currentColor"
								stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"
								:class="['h-7 w-7', fpError ? 'text-red-400' : 'text-blue-500']"
							>
								<path d="M12 10a2 2 0 0 0-2 2c0 1.02-.1 2.51-.26 4"/>
								<path d="M14 13.12c0 2.38 0 6.38-1 8.88"/>
								<path d="M17.29 21.02c.12-.6.43-2.3.5-3.02"/>
								<path d="M2 12a10 10 0 0 1 18-6"/>
								<path d="M2 17.5a14.5 14.5 0 0 0 4.56 6.58"/>
								<path d="M20 10.06A10 10 0 0 1 22 12"/>
								<path d="M5.15 12a7 7 0 0 1 13.4-2.8"/>
								<path d="M5 15.5a12.5 12.5 0 0 0 2.59 5.35"/>
								<path d="M8.14 12.71a5 5 0 0 1 9.72.6"/>
							</svg>
							<!-- Spinner -->
							<svg v-else-if="fpLoading" class="h-7 w-7 text-blue-500 animate-spin"
								xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
								<circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"/>
								<path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v4a4 4 0 00-4 4H4z"/>
							</svg>
							<!-- Check -->
							<svg v-else class="h-7 w-7 text-green-500" xmlns="http://www.w3.org/2000/svg"
								viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"
								stroke-linecap="round" stroke-linejoin="round">
								<path d="M20 6L9 17l-5-5"/>
							</svg>
						</div>

						<!-- Texte -->
						<div class="flex flex-col items-start text-left">
							<span :class="['text-sm font-semibold', fpError ? 'text-red-600' : fpSuccess ? 'text-green-700' : 'text-gray-800']">
								{{ fpLoading ? __("Vérification en cours...") : fpSuccess ? __("Connecté !") : __("Empreinte digitale") }}
							</span>
							<span class="text-xs mt-0.5" :class="fpError ? 'text-red-500' : 'text-gray-400'">
								{{ fpError ? fpError : __("Touchez le capteur de votre téléphone") }}
							</span>
						</div>

						<!-- Flèche -->
						<svg v-if="!fpLoading && !fpError && !fpSuccess"
							class="ml-auto h-4 w-4 text-gray-400 shrink-0"
							xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none"
							stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
							<path d="M9 18l6-6-6-6"/>
						</svg>
					</button>

					<!-- Providers OAuth -->
					<template v-if="authProviders.data?.length">
						<div class="flex items-center gap-3 my-4">
							<div class="flex-1 h-px bg-gray-200"></div>
							<span class="text-xs text-gray-400">{{ __("ou") }}</span>
							<div class="flex-1 h-px bg-gray-200"></div>
						</div>
						<div class="space-y-3">
							<a
								v-for="provider in authProviders.data"
								:key="provider.name"
								class="flex items-center justify-center gap-2 rounded-xl border border-gray-200 bg-white px-4 py-3 text-sm font-medium text-gray-700 shadow-sm hover:bg-gray-50"
								:href="provider.auth_url"
							>
								<img class="h-4 w-4" :src="provider.icon" :alt="provider.provider_name" />
								<span>{{ __("Continuer avec") }} {{ provider.provider_name }}</span>
							</a>
						</div>
					</template>
				</div>
			</div>

			<!-- Dialog reset password -->
			<Dialog v-model="resetPassword.showDialog">
				<template #body-title>
					<h2 class="text-lg font-bold">{{ __("Réinitialiser le mot de passe") }}</h2>
				</template>
				<template #body-content>
					<p>{{ __("Votre mot de passe a expiré. Veuillez le réinitialiser pour continuer.") }}</p>
				</template>
				<template #actions>
					<a
						class="inline-flex items-center justify-center rounded-lg bg-gray-900 px-4 py-2 text-sm text-white hover:bg-gray-700"
						:href="resetPassword.link" target="_blank"
					>
						{{ __("Aller à la page de réinitialisation") }}
					</a>
				</template>
			</Dialog>

			<!-- Dialog OTP -->
			<Dialog v-model="otp.showDialog">
				<template #body-title>
					<h2 class="text-lg font-bold">{{ __("Vérification OTP") }}</h2>
				</template>
				<template #body-content>
					<p class="mb-4 text-sm text-gray-600" v-if="otp.verification.prompt">
						{{ otp.verification.prompt }}
					</p>
					<form class="flex flex-col gap-4" @submit.prevent="submit">
						<Input
							:label="__('Code OTP')"
							type="text"
							placeholder="000000"
							v-model="otp.code"
							autocomplete="one-time-code"
						/>
						<ErrorMessage :message="errorMessage" />
						<Button
							:loading="session.otp.loading"
							variant="solid"
							class="rounded-xl bg-gray-900 text-white"
						>
							{{ __("Vérifier") }}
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

const resetPassword = reactive({ showDialog: false, link: "" })
const otp = reactive({ showDialog: false, tmp_id: "", code: "", verification: {} })

const session = inject("$session")
const __ = inject("$translate")
const router = useRouter()

// ── Empreinte digitale (WebAuthn) ──────────────────────────────────────────
const fpLoading = ref(false)
const fpError   = ref("")
const fpSuccess = ref(false)

async function loginWithFingerprint() {
	fpLoading.value = true
	fpError.value   = ""
	fpSuccess.value = false

	try {
		// 1. Vérifier support WebAuthn
		if (!window.PublicKeyCredential) {
			fpError.value = __("Votre appareil ne supporte pas la biométrie WebAuthn.")
			return
		}

		// 2. Récupérer le challenge depuis le backend
		let begin
		try {
			begin = await call("lsi_provisioning.fingerprint_api.webauthn_login_begin")
		} catch (e) {
			fpError.value = __("Service d'empreinte non disponible sur ce serveur.")
			return
		}

		if (!begin?.challenge) {
			fpError.value = __("Aucune empreinte enregistrée. Contactez votre RH.")
			return
		}

		// 3. Déclencher le capteur biométrique du téléphone
		let assertion
		try {
			assertion = await navigator.credentials.get({
				publicKey: {
					challenge: _b64ToBytes(begin.challenge),
					allowCredentials: (begin.allow_credentials || []).map((c) => ({
						id: _b64ToBytes(c.id),
						type: "public-key",
					})),
					userVerification: "required",
					timeout: 60000,
				},
			})
		} catch (e) {
			if (e.name === "NotAllowedError") {
				fpError.value = __("Scan annulé ou non autorisé.")
			} else if (e.name === "SecurityError") {
				fpError.value = __("HTTPS requis pour la biométrie.")
			} else if (e.name === "NotSupportedError") {
				fpError.value = __("Biométrie non supportée sur cet appareil.")
			} else {
				fpError.value = __("Erreur capteur : ") + e.name
			}
			return
		}

		// 4. Vérification côté serveur
		const result = await call("lsi_provisioning.fingerprint_api.webauthn_login_complete", {
			credential_id:      _bytesToB64(new Uint8Array(assertion.rawId)),
			authenticator_data: _bytesToB64(new Uint8Array(assertion.response.authenticatorData)),
			client_data_json:   _bytesToB64(new Uint8Array(assertion.response.clientDataJSON)),
			signature:          _bytesToB64(new Uint8Array(assertion.response.signature)),
		})

		if (result?.message === "Logged In") {
			fpSuccess.value = true
			setTimeout(() => router.replace({ path: "/" }), 600)
		} else {
			fpError.value = __("Empreinte non reconnue. Réessayez.")
		}
	} catch (err) {
		fpError.value = __("Erreur inattendue. Réessayez.")
		console.error("[fingerprinthr] WebAuthn error:", err)
	} finally {
		fpLoading.value = false
	}
}

function _b64ToBytes(b64) {
	const s = atob(b64.replace(/-/g, "+").replace(/_/g, "/"))
	return Uint8Array.from(s, (c) => c.charCodeAt(0))
}

function _bytesToB64(bytes) {
	return btoa(String.fromCharCode(...bytes))
		.replace(/\+/g, "-").replace(/\//g, "_").replace(/=/g, "")
}
// ───────────────────────────────────────────────────────────────────────────

async function submit() {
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
		errorMessage.value = error.messages?.join("\n") || error.message || ""
	}
}

// ── Resources Frappe ───────────────────────────────────────────────────────
const user_pass_login_disabled = createResource({
	url: "hrms.api.system_settings.get_user_pass_login_disabled",
	method: "GET",
	initialData: 0,   // 0 = activé par défaut pendant le chargement
	auto: true,
})

const authProviders = createResource({
	url: "hrms.api.oauth.oauth_providers",
	auto: true,
})
</script>
