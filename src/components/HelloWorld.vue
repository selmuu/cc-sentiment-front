<script setup>
import { ref } from 'vue'

const text = ref('')
const sentiment = ref('')

function analyzeSentiment() {
  if (!text.value.trim()) return

  const results = [
    { label: 'Positive 😊', type: 'positive' },
    { label: 'Neutral 😐', type: 'neutral' },
    { label: 'Negative 😡', type: 'negative' }
  ]

  const result = results[Math.floor(Math.random() * results.length)]
  sentiment.value = result
}
</script>

<template>
  <section id="center">
    <div>
      <h1>Sentiment Analysis</h1>
      <p>Analyze the emotion behind any text</p>

    </div>
    <div class="analyzer">
      <textarea
        id="textInput"
        v-model="text"
        placeholder="Enter text"
        rows="5"
      ></textarea>
    </div>
      <button class="analyze" @click="analyzeSentiment">Analyze Text</button>

      <div v-if="sentiment">
        <h2>{{ sentiment.label }}</h2>
        <p>No backend yet!</p>
      </div>
  </section>
</template>
