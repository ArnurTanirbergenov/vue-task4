<template>
  <div :class="['person-card', { red: person.dislikes > person.likes }]">
    <div class="person-name">{{ person.name }}</div>

    <div class="counters">
      <div><strong>{{ person.likes }}</strong> <span class="small-muted">likes</span></div>
      <div><strong>{{ person.dislikes }}</strong> <span class="small-muted">dislikes</span></div>
    </div>

    <div class="btns">
      <button @click="like" aria-label="Like">👍 Like</button>
      <button @click="dislike" aria-label="Dislike">👎 Dislike</button>
    </div>
  </div>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps({
  person: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['like', 'dislike'])

function like() {
  emit('like', props.person.id)
}

function dislike() {
  emit('dislike', props.person.id)
}
</script>
