<script setup>
import { ref } from 'vue'
import {
  createUserWithEmailAndPassword,
  sendEmailVerification,
  signInWithEmailAndPassword,
} from 'firebase/auth'
import { auth } from './firebase'

const universityDomain = 'uca.ac.ma'
const email = ref('')
const password = ref('')
const message = ref('')
const busy = ref(false)

async function submit(mode) {
  message.value = ''
  const address = email.value.trim().toLowerCase()

  if (address.split('@')[1] !== universityDomain) {
    message.value = 'Utilise ton adresse e-mail universitaire.'
    return
  }

  busy.value = true

  try {
    if (mode === 'register') {
      const { user } = await createUserWithEmailAndPassword(
        auth,
        address,
        password.value,
      )
      await sendEmailVerification(user)
      message.value = 'E-mail de vérification envoyé. Consulte ta boîte mail.'
    } else {
      await signInWithEmailAndPassword(auth, address, password.value)
    }
  } catch (error) {
    message.value = `Erreur Firebase (${error.code}).`
  } finally {
    busy.value = false
  }
}
</script>

<template>
  <section class="w-full max-w-md rounded-2xl border border-slate-200 bg-white p-6 shadow-sm sm:p-8">
    <form
      class="space-y-5"
      @submit.prevent="submit($event.submitter?.value || 'login')"
    >
      <div>
        <label for="email" class="block text-sm font-medium text-slate-800">
          Adresse e-mail universitaire
        </label>
        <input
          id="email"
          v-model="email"
          type="email"
          autocomplete="username"
          required
          class="mt-2 w-full rounded-lg border border-slate-300 px-4 py-3 focus:border-blue-600 focus:outline-2 focus:outline-offset-2 focus:outline-blue-600"
        />
      </div>

      <div>
        <label for="password" class="block text-sm font-medium text-slate-800">
          Mot de passe
        </label>
        <input
          id="password"
          v-model="password"
          type="password"
          required
          class="mt-2 w-full rounded-lg border border-slate-300 px-4 py-3 focus:border-blue-600 focus:outline-2 focus:outline-offset-2 focus:outline-blue-600"
        />
      </div>

      <div class="grid gap-3">
        <button
          type="submit"
          value="login"
          :disabled="busy"
          class="rounded-lg bg-blue-700 px-4 py-3 font-semibold text-white hover:bg-blue-800 disabled:opacity-50"
        >
          Se connecter
        </button>

        <button
          type="submit"
          value="register"
          :disabled="busy"
          class="rounded-lg border border-slate-300 px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50 disabled:opacity-50"
        >
          S’inscrire
        </button>
      </div>
    </form>

    <p v-if="message" role="status" class="mt-4 rounded-lg bg-slate-100 p-3 text-sm text-slate-800">
      {{ message }}
    </p>
  </section>
</template>