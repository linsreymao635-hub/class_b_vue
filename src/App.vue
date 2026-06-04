<template>
  <div>
    <h1>Student Score Tracking</h1>

    <p>Total Score: {{ totalScore }}</p>
    <p>Average Score: {{ average }}</p>
    <p>Highest Score: {{ highestScore }}</p>
    <p>Lowest Score: {{ lowestScore }}</p>
    <p>Student's Grade: {{ grade }}</p>

    <hr>

    <p>
      Summary:
      {{ studentName }} |
      Avg: {{ average }} |
      Grade: {{ grade }}
    </p>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const studentName = ref('Lita')

const scores = ref([
  { subject: 'English', score: 50 },
  { subject: 'PL', score: 75 },
  { subject: 'Vue.Js', score: 80 },
  { subject: 'Laravel', score: 90 }
])

const totalScore = computed(() => {
  let total = 0

  scores.value.forEach(subject => {
    total += subject.score
  })

  return total
})

const average = computed(() => {
  return totalScore.value / scores.value.length
})

const highestScore = computed(() => {
  let highest = scores.value[0].score

  scores.value.forEach(subject => {
    if (subject.score > highest) {
      highest = subject.score
    }
  })

  return highest
})

const lowestScore = computed(() => {
  let lowest = scores.value[0].score

  scores.value.forEach(subject => {
    if (subject.score < lowest) {
      lowest = subject.score
    }
  })

  return lowest
})

const grade = computed(() => {
  if (average.value >= 90) return 'A'
  if (average.value >= 80) return 'B'
  if (average.value >= 70) return 'C'
  if (average.value >= 60) return 'D'
  return 'F'
})
</script>

<style scoped>
</style>