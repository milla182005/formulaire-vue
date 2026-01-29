<script setup>
import { ref, computed, watch } from 'vue'

const form = ref({
  name: '',
  email: '',
  subject: '',
  message: ''
})

const errors = ref({
  name: '',
  email: '',
  subject: '',
  message: ''
})

const loading = ref(false)
const success = ref(false)

/* VALIDATION EN TEMPS RÉEL */
const validate = () => {
  errors.value.name =
    form.value.name.trim().length < 2
      ? 'Le nom doit contenir au moins 2 caractères'
      : ''

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  errors.value.email =
    !emailRegex.test(form.value.email)
      ? 'Adresse email invalide'
      : ''

  errors.value.subject =
    !form.value.subject
      ? 'Veuillez sélectionner un sujet'
      : ''

  errors.value.message =
    form.value.message.trim().length < 20
      ? 'Le message doit contenir au moins 20 caractères'
      : ''
}

watch(form, validate, { deep: true })

/* VALIDITÉ GLOBALE (RÈGLES STRICTES) */
const isFormValid = computed(() => {
  return (
    form.value.name.trim().length >= 2 &&
    /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.value.email) &&
    !!form.value.subject &&
    form.value.message.trim().length >= 20
  )
})

/* SOUMISSION */
const submitForm = async () => {
  validate()
  if (!isFormValid.value) return

  loading.value = true
  success.value = false

  try {
    await fetch('https://jsonplaceholder.typicode.com/posts', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form.value)
    })

    success.value = true

    // reset formulaire
    form.value = {
      name: '',
      email: '',
      subject: '',
      message: ''
    }
  } catch (error) {
    alert('Erreur lors de l’envoi du formulaire')
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="container">
    <form class="form" @submit.prevent="submitForm" novalidate>
      <h1>Formulaire de contact</h1>
      <p class="subtitle">Tous les champs sont obligatoires</p>

      <!-- NOM -->
      <div class="field">
        <label for="name">Nom</label>
        <input
          id="name"
          type="text"
          v-model="form.name"
          placeholder="Votre nom"
        />
        <span class="error" v-if="errors.name">{{ errors.name }}</span>
      </div>

      <!-- EMAIL -->
      <div class="field">
        <label for="email">Email</label>
        <input
          id="email"
          type="email"
          v-model="form.email"
          placeholder="exemple@email.com"
        />
        <span class="error" v-if="errors.email">{{ errors.email }}</span>
      </div>

      <!-- SUJET -->
      <div class="field">
        <label for="subject">Sujet</label>
        <select id="subject" v-model="form.subject">
          <option value="">-- Sélectionner un sujet --</option>
          <option>Bug</option>
          <option>Question</option>
          <option>Autre</option>
        </select>
        <span class="error" v-if="errors.subject">{{ errors.subject }}</span>
      </div>

      <!-- MESSAGE -->
      <div class="field">
        <label for="message">Message</label>
        <textarea
          id="message"
          rows="5"
          v-model="form.message"
          placeholder="Votre message (20 caractères minimum)"
        ></textarea>
        <span class="error" v-if="errors.message">{{ errors.message }}</span>
      </div>

      <!-- BOUTON -->
      <button type="submit" :disabled="!isFormValid || loading">
        {{ loading ? 'Envoi en cours...' : 'Envoyer le message' }}
      </button>

      <!-- SUCCÈS -->
      <p v-if="success" class="success">
        ✅ Votre message a bien été envoyé
      </p>
    </form>
  </div>
</template>

<style scoped>
.container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #f4f6fb;
}

.form {
  width: 100%;
  max-width: 480px;
  background: white;
  padding: 32px;
  border-radius: 16px;
  box-shadow: 0 15px 40px rgba(0,0,0,0.12);
}

h1 {
  margin-bottom: 5px;
}

.subtitle {
  color: #666;
  margin-bottom: 25px;
}

.field {
  display: flex;
  flex-direction: column;
  margin-bottom: 18px;
}

label {
  font-weight: 600;
  margin-bottom: 6px;
}

input,
select,
textarea {
  padding: 10px;
  border-radius: 8px;
  border: 1px solid #ccc;
  font-size: 14px;
}

input:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: #6366f1;
}

.error {
  color: #dc2626;
  font-size: 13px;
  margin-top: 4px;
}

button {
  width: 100%;
  margin-top: 10px;
  padding: 12px;
  background: #6366f1;
  color: white;
  border: none;
  border-radius: 999px;
  font-size: 15px;
  cursor: pointer;
}

button:disabled {
  background: #c7c7c7;
  cursor: not-allowed;
}

.success {
  margin-top: 15px;
  color: #15803d;
  font-weight: 600;
  text-align: center;
}
</style>
