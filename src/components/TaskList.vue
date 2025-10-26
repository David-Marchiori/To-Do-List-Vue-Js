<template>
  <div class="task-card">
    <p>{{ taskDescription }}</p>
    <button @click="$emit('remove-task', taskDescription)">Remover</button>
  </div>
</template>

<script>
export default {
  name: "Task",
  props: {
    taskDescription: {
      type: String,
      required: true,
    },
  },
};
</script>
