<script setup>
import { onUnmounted, ref } from 'vue'
import {
  collection,
  doc,
  increment,
  onSnapshot,
  runTransaction,
  serverTimestamp,
} from 'firebase/firestore'
import { auth, db } from './firebase'

const events = ref([])
const loading = ref(true)
const errorMessage = ref('')

const votingFor = ref(null)
const voted = ref(new Set())
const voteMessages = ref(new Map())

const unsubscribe = onSnapshot(
  collection(db, 'Events'),
  (snapshot) => {
    events.value = snapshot.docs.map((document) => ({
      ...document.data(),
      id: document.id,
    }))
    loading.value = false
  },
  (error) => {
    errorMessage.value = `Impossible de charger les événements (${error.code}).`
    loading.value = false
  },
)

onUnmounted(unsubscribe)

function formatDate(value) {
  if (!value) return 'Date à préciser'

  const date = typeof value.toDate === 'function'
    ? value.toDate()
    : new Date(value)

  if (Number.isNaN(date.getTime())) return 'Date à préciser'

  return date.toLocaleString('fr-MA', {
    dateStyle: 'long',
    timeStyle: 'short',
  })
}

async function voter(eventId, choix) {
  const user = auth.currentUser
  if (!user || votingFor.value !== null || voted.value.has(eventId)) return

  votingFor.value = eventId
  voteMessages.value.delete(eventId)

  const eventRef = doc(db, 'Events', eventId)
  const voteRef = doc(db, 'Votes', `${eventId}_${user.uid}`)
  const compteur = choix === 'yes' ? 'yesVotes' : 'noVotes'

  try {
    const nouveauVote = await runTransaction(db, async (transaction) => {
      const vote = await transaction.get(voteRef)
      if (vote.exists()) return false

      transaction.set(voteRef, {
        eventId,
        userId: user.uid,
        vote: choix,
        createdAt: serverTimestamp(),
      })

      transaction.update(eventRef, { [compteur]: increment(1) })
      return true
    })

    voted.value.add(eventId)
    voteMessages.value.set(
      eventId,
      nouveauVote ? 'Vote enregistré.' : 'Tu as déjà voté pour cet événement.',
    )
  } catch (error) {
    voteMessages.value.set(eventId, `Impossible de voter (${error.code}).`)
  } finally {
    votingFor.value = null
  }
}
</script>

<template>
  <section class="mx-auto w-full max-w-5xl">
    <h2 class="mb-5 text-2xl font-bold tracking-tight text-slate-900">
      Événements du campus
    </h2>

    <p v-if="loading" role="status">Chargement des événements…</p>
    <p v-else-if="errorMessage" class="text-red-700" role="alert">
      {{ errorMessage }}
    </p>
    <p v-else-if="!events.length">Aucun événement disponible pour le moment.</p>

    <div v-else class="grid gap-6 sm:grid-cols-2">
      <article
        v-for="event in events"
        :key="event.id"
        class="flex flex-col overflow-hidden rounded-2xl border border-slate-200
               bg-white shadow-sm transition-shadow hover:shadow-lg"
      >
        <div class="aspect-video bg-linear-to-br from-indigo-200 to-sky-100">
          <img
            v-if="event.img"
            :src="event.img"
            alt=""
            loading="lazy"
            class="h-full w-full object-cover"
            @error="$event.currentTarget.hidden = true"
          />
        </div>

        <div class="flex flex-1 flex-col p-5 sm:p-6">
          <p class="text-sm font-medium text-indigo-700">
            {{ formatDate(event.date) }}
          </p>

          <h3 class="mt-2 text-xl font-bold tracking-tight text-slate-900">
            {{ event.title }}
          </h3>

          <p class="mt-2 flex-1 leading-relaxed text-slate-600">
            {{ event.description }}
          </p>

          <div class="mt-6 grid grid-cols-2 gap-3">
            <button
              type="button"
              class="flex items-center justify-between rounded-xl bg-emerald-700
                     px-4 py-3 font-semibold text-white enabled:hover:bg-emerald-800
                     focus-visible:outline-2 focus-visible:outline-offset-2
                     disabled:opacity-60"
              :disabled="votingFor !== null || voted.has(event.id)"
              :aria-label="`Voter Yes pour ${event.title}, ${event.yesVotes} votes`"
              @click="voter(event.id, 'yes')"
            >
              <span>Yes</span>
              <span class="tabular-nums">{{ event.yesVotes }}</span>
            </button>

            <button
              type="button"
              class="flex items-center justify-between rounded-xl bg-rose-700
                     px-4 py-3 font-semibold text-white enabled:hover:bg-rose-800
                     focus-visible:outline-2 focus-visible:outline-offset-2
                     disabled:opacity-60"
              :disabled="votingFor !== null || voted.has(event.id)"
              :aria-label="`Voter No pour ${event.title}, ${event.noVotes} votes`"
              @click="voter(event.id, 'no')"
            >
              <span>No</span>
              <span class="tabular-nums">{{ event.noVotes }}</span>
            </button>
          </div>

          <p class="mt-2 text-sm text-slate-600" role="status">
            {{ votingFor === event.id ? 'Enregistrement…' : voteMessages.get(event.id) }}
          </p>
        </div>
      </article>
    </div>
  </section>
</template>