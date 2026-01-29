<template>
  <div class="container">
    <form class="form" @submit.prevent="submitForm" novalidate>
      <h1>Formulaire de contact</h1>
      <p class="subtitle">Tous les champs sont obligatoires</p>

      <!-- NOM -->
      <div class="field">
        <label for="name">Nom <span class="required">*</span></label>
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
        <label for="email">Email <span class="required">*</span></label>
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
        <label for="subject">Sujet <span class="required">*</span></label>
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
        <label for="message">Message <span class="required">*</span></label>
        <textarea
          id="message"
          rows="6"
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

/* VALIDITÉ GLOBALE */
const isFormValid = computed(() => {
  return (
    form.value.name.trim().length >= 2 &&
    /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.value.email) &&
    !!form.value.subject &&
    form.value.message.trim().length >= 20
  )
})

/* SAUVEGARDE DANS UN FICHIER JSON (CLIENT-SIDE) */
const saveAsJSON = (data) => {
  const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' })
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = 'contact_form.json'
  document.body.appendChild(link)
  link.click()
  document.body.removeChild(link)
  URL.revokeObjectURL(url)
}

/* SOUMISSION */
const submitForm = async () => {
  validate()
  if (!isFormValid.value) return

  loading.value = true
  success.value = false

  try {
    // Simulation d'envoi
    await fetch('https://jsonplaceholder.typicode.com/posts', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form.value)
    })

    // Sauvegarde côté client en JSON
    saveAsJSON(form.value)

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

<style scoped>
.container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #e0f7fa 0%, #e1bee7 100%);
  padding: 20px;
}

.form {
  width: 100%;
  max-width: 500px;
  background: white;
  padding: 40px;
  border-radius: 20px;
  box-shadow: 0 25px 60px rgba(0, 0, 0, 0.15);
  font-family: 'Segoe UI', sans-serif;
  transition: all 0.3s ease;
}

h1 {
  margin-bottom: 8px;
  color: #2c3e50;
  font-size: 28px;
  text-align: center;
}

.subtitle {
  color: #4b5563;
  margin-bottom: 30px;
  text-align: center;
}

.field {
  display: flex;
  flex-direction: column;
  margin-bottom: 20px;
}

label {
  font-weight: 600;
  margin-bottom: 6px;
  color: #2c3e50;
}

.required {
  color: #dc2626;
  margin-left: 2px;
}

input,
select,
textarea {
  padding: 12px;
  border-radius: 10px;
  border: 1px solid #b0bec5;
  font-size: 14px;
  transition: all 0.2s ease;
}

input:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: #8e24aa;
  box-shadow: 0 0 0 3px rgba(142,36,170,0.15);
}

.error {
  color: #d32f2f;
  font-size: 13px;
  margin-top: 4px;
}

button {
  width: 100%;
  margin-top: 12px;
  padding: 14px;
  background: #8e24aa;
  color: white;
  border: none;
  border-radius: 50px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

button:hover:not(:disabled) {
  background: #6a1b9a;
}

button:disabled {
  background: #c7c7c7;
  cursor: not-allowed;
}

.success {
  margin-top: 18px;
  color: #2e7d32;
  font-weight: 600;
  text-align: center;
  font-size: 15px;
}
</style>
