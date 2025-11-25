<template>
  <div class="container">
    <div class="header">
      <h1>People Gallery</h1>
      <div class="controls">
        <button @click="resetAll">Reset counts</button>
        <button @click="addRandomPerson">Add random person</button>
      </div>
    </div>

    <!-- Pass people list to gallery, listen to re-emitted events -->
    <PeopleGallery
      :people="people"
      @like="handleLike"
      @dislike="handleDislike"
    />

    <footer style="margin-top:16px" class="small-muted">
      Total people: {{ people.length }}
    </footer>
  </div>
</template>

<script setup>
import { reactive, toRefs } from 'vue'
import PeopleGallery from './components/PeopleGallery.vue'

// Initial list
const state = reactive({
  people: [
    { id: 1, name: 'Alice', likes: 0, dislikes: 0 },
    { id: 2, name: 'Bob', likes: 0, dislikes: 0 },
    { id: 3, name: 'Carla', likes: 0, dislikes: 0 },
    { id: 4, name: 'David', likes: 0, dislikes: 0 }
  ],
  nextId: 5
})

const { people } = toRefs(state)

// Handler called when a like event bubbles up with person's id
function handleLike(personId) {
  const p = state.people.find(x => x.id === personId)
  if (p) p.likes++
}

// Handler called for dislike
function handleDislike(personId) {
  const p = state.people.find(x => x.id === personId)
  if (p) p.dislikes++
}

// Reset button: set all counts to zero
function resetAll() {
  state.people.forEach(p => {
    p.likes = 0
    p.dislikes = 0
  })
}

// Extra helper to demonstrate dynamic list change
function addRandomPerson() {
  const names = ['Eve','Frank','Grace','Hugo','Ivy','Jack']
  const name = names[Math.floor(Math.random() * names.length)]
  state.people.push({ id: state.nextId++, name, likes: 0, dislikes: 0 })
}
</script>
