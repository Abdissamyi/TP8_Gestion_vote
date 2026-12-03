<script setup>
import { onUnmounted, ref } from 'vue'
import { onAuthStateChanged, signOut } from 'firebase/auth'
import { auth } from './firebase'
import AuthForm from './AuthForm.vue'
import EventList from './EventList.vue'

const user = ref(null)
const loading = ref(true)

const unsubscribe = onAuthStateChanged(auth, (currentUser) => {
  user.value = currentUser
  loading.value = false
})

onUnmounted(unsubscribe)
</script>

<template>
  <main class="grid min-h-screen content-center justify-items-center gap-6 bg-slate-100 px-4 py-10 text-slate-900">
    <h1 class="text-center text-3xl font-bold tracking-tight sm:text-4xl">
      Vote étudiant
    </h1>

    <p v-if="loading">Chargement…</p>

    <AuthForm v-else-if="!user" />

    <section v-else class="w-full max-w-5xl space-y-6">
      <EventList v-if="user.emailVerified" />

      <p v-else>
        Vérifie ta boîte mail, clique sur le lien de vérification,
        puis déconnecte-toi et reconnecte-toi.
      </p>

      <button
        type="button"
        class="rounded-lg border border-slate-300 bg-white px-4 py-2 font-medium hover:bg-slate-50"
        @click="signOut(auth)"
      >
        Se déconnecter
      </button>
    </section>
  </main>
</template>