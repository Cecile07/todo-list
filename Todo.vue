<template>
  <div>
    <input v-model="task" placeholder="Enter Something" />
    <button @click="addTask">Submit</button>
    <ul>
      <li v-for="(item, index) in tasks" :key="index">{{ item }}</li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      task: '',
      tasks: []
    }
  },
  methods: {
    addTask() {
      if (this.task.trim() !== '') {
        // alert('Task Added: ' + this.task);
        // console.log(this.task);
        // localStorage.setItem('task', this.task);
        this.tasks.push(this.task.trim());
        this.task = '';
      }
    }
  }
}
</script>