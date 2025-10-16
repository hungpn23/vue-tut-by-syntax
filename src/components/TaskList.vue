<script setup lang="ts">
import { TransitionGroup } from "vue";
import type { Task } from "../types";

const props = defineProps<{ tasks: Task[] }>();

const emits = defineEmits<{
  toggleDone: [id: string];
  removeTask: [id: string];
}>();
</script>

<template>
  <div >
    <TransitionGroup name="task-list" tag="div" class="task-list">
      <article v-for="task in props.tasks" :key="task.id">
      <label>
        <input
          @input="emits('toggleDone', task.id)"
          :checked="task.done"
          type="checkbox"
        />
        <span :class="{ done: task.done }">{{ task.title }}</span>
      </label>

      <button @click="emits('removeTask', task.id)" class="outline">
        Remove
      </button>
    </article>
    </TransitionGroup name="T" tag="div">
  </div>
</template>

<style>
.task-list {
  margin-top: 1rem;
}

.task-list article {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.done {
  text-decoration: line-through;
  opacity: 0.6;
}

.task-list-enter-active,
.task-list-leave-active {
  transition: all 0.5s ease;
}
.task-list-enter-from,
.task-list-leave-to {
  opacity: 0;
  transform: translateX(300px);
}
</style>
