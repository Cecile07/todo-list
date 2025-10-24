<template>
  <div id="app">
    <h1>Vue To-Do List</h1>
    <Todo />
  </div>
</template>

<script>
import Todo from './components/Todo.vue'

export default {
  name: 'App',
  components: {
    Todo
  }
}
</script>