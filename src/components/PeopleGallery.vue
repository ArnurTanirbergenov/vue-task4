<template>
  <div>
    <div class="gallery">
      <PersonCard
        v-for="person in people"
        :key="person.id"
        :person="person"
        @like="onLike"
        @dislike="onDislike"
      />
    </div>
  </div>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue'
import PersonCard from './PersonCard.vue'

const props = defineProps({
  people: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['like', 'dislike'])

function onLike(personId) {
  emit('like', personId)
}

function onDislike(personId) {
  emit('dislike', personId)
}
</script>
