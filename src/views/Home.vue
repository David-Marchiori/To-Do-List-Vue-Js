<template>
  <main class="container-main">
    <TaskRegister @updateTask="addTask" />
    <div class="container-tasks" v-if="listTasks.length >= 1">
      <h2>Tarefas Pendentes</h2>

      <ul>
        <li class="card" v-for="task in listTasks" :key="task.id">
          <input
            type="checkbox"
            v-model="task.completed"
            @change="handleTaskComplete(task)"
          />
          <span>{{ task.description }}</span>

          <span class="btn-card-trash" @click="handleTaskRemove(task.id)"
            ><svg
              width="24"
              height="24"
              viewBox="0 0 24 24"
              fill="none"
              xmlns="http://www.w3.org/2000/svg"
            >
              <path
                d="M14.2021 9.98547H12.8716V15.5073H14.2021V9.98547Z"
                fill="#808080"
              />
              <path
                d="M11.4624 9.98547H10.1318V15.5073H11.4624V9.98547Z"
                fill="#808080"
              />
              <path
                d="M18.478 7.16712C18.4754 7.03061 18.4295 6.89846 18.3469 6.78975C18.2642 6.68104 18.1492 6.6014 18.0184 6.56232C17.9596 6.53782 17.8974 6.52252 17.8339 6.51696H14.2868C14.1525 6.07791 13.8808 5.69355 13.5117 5.42047C13.1426 5.14739 12.6956 5 12.2365 5C11.7774 5 11.3304 5.14739 10.9613 5.42047C10.5922 5.69355 10.3205 6.07791 10.1862 6.51696H6.63911C6.58068 6.51814 6.52269 6.52729 6.46674 6.54418H6.45162C6.31318 6.58701 6.19334 6.67547 6.11163 6.79515C6.02992 6.91483 5.99117 7.05866 6.00169 7.20319C6.01222 7.34771 6.0714 7.48441 6.16958 7.59099C6.26776 7.69757 6.39916 7.76774 6.54234 7.79006L7.25298 17.5334C7.26382 17.9127 7.41693 18.2741 7.68191 18.5458C7.94688 18.8175 8.30435 18.9797 8.68332 19H15.7867C16.1662 18.9804 16.5244 18.8186 16.79 18.5468C17.0556 18.2751 17.2092 17.9132 17.22 17.5334L17.9277 7.79914C18.0802 7.77797 18.22 7.70232 18.3212 7.58615C18.4223 7.46999 18.478 7.32116 18.478 7.16712ZM12.2365 6.21456C12.3661 6.21458 12.4943 6.24146 12.6129 6.29351C12.7316 6.34556 12.8382 6.42164 12.926 6.51696H11.547C11.6346 6.42135 11.7411 6.34507 11.8599 6.29299C11.9786 6.24092 12.1069 6.21421 12.2365 6.21456ZM15.7867 17.7904H8.68332C8.60168 17.7904 8.47467 17.6573 8.45955 17.4457L7.75798 7.81123H16.715L16.0135 17.4457C15.9984 17.6573 15.8714 17.7904 15.7867 17.7904Z"
                fill="#808080"
              />
            </svg>
          </span>
        </li>
      </ul>
    </div>
    <div class="container-completed-tasks" v-if="listCompleted.length >= 1">
      <h2>Tarefas Concluídas</h2>
      <ul>
        <li
          class="card"
          v-for="taskCompleted in listCompleted"
          :key="taskCompleted.id"
        >
          <span>{{ taskCompleted.description }}</span>
          <span
            class="btn-card-trash"
            @click="handleTaskRemove(taskCompleted.id)"
            ><svg
              width="24"
              height="24"
              viewBox="0 0 24 24"
              fill="none"
              xmlns="http://www.w3.org/2000/svg"
            >
              <path
                d="M14.2021 9.98547H12.8716V15.5073H14.2021V9.98547Z"
                fill="#808080"
              />
              <path
                d="M11.4624 9.98547H10.1318V15.5073H11.4624V9.98547Z"
                fill="#808080"
              />
              <path
                d="M18.478 7.16712C18.4754 7.03061 18.4295 6.89846 18.3469 6.78975C18.2642 6.68104 18.1492 6.6014 18.0184 6.56232C17.9596 6.53782 17.8974 6.52252 17.8339 6.51696H14.2868C14.1525 6.07791 13.8808 5.69355 13.5117 5.42047C13.1426 5.14739 12.6956 5 12.2365 5C11.7774 5 11.3304 5.14739 10.9613 5.42047C10.5922 5.69355 10.3205 6.07791 10.1862 6.51696H6.63911C6.58068 6.51814 6.52269 6.52729 6.46674 6.54418H6.45162C6.31318 6.58701 6.19334 6.67547 6.11163 6.79515C6.02992 6.91483 5.99117 7.05866 6.00169 7.20319C6.01222 7.34771 6.0714 7.48441 6.16958 7.59099C6.26776 7.69757 6.39916 7.76774 6.54234 7.79006L7.25298 17.5334C7.26382 17.9127 7.41693 18.2741 7.68191 18.5458C7.94688 18.8175 8.30435 18.9797 8.68332 19H15.7867C16.1662 18.9804 16.5244 18.8186 16.79 18.5468C17.0556 18.2751 17.2092 17.9132 17.22 17.5334L17.9277 7.79914C18.0802 7.77797 18.22 7.70232 18.3212 7.58615C18.4223 7.46999 18.478 7.32116 18.478 7.16712ZM12.2365 6.21456C12.3661 6.21458 12.4943 6.24146 12.6129 6.29351C12.7316 6.34556 12.8382 6.42164 12.926 6.51696H11.547C11.6346 6.42135 11.7411 6.34507 11.8599 6.29299C11.9786 6.24092 12.1069 6.21421 12.2365 6.21456ZM15.7867 17.7904H8.68332C8.60168 17.7904 8.47467 17.6573 8.45955 17.4457L7.75798 7.81123H16.715L16.0135 17.4457C15.9984 17.6573 15.8714 17.7904 15.7867 17.7904Z"
                fill="#808080"
              />
            </svg>
          </span>
        </li>
      </ul>
    </div>
  </main>
</template>

<script setup>
import { ref, onMounted } from "vue";
import TaskRegister from "../components/TaskRegister.vue";

const listTasks = ref([]);
const listCompleted = ref([]);

onMounted(() => {
  const tasksFromStorage = JSON.parse(localStorage.getItem("tasks")) || [];
  const completedFromStorage =
    JSON.parse(localStorage.getItem("tasksCompleted")) || [];

  listTasks.value = tasksFromStorage;
  listCompleted.value = completedFromStorage;
});

const addCompletedTaskToStorage = (completedTasks) => {
  localStorage.setItem("tasksCompleted", JSON.stringify(completedTasks));
};

const updateTaskList = (updatedTaskList) => {
  localStorage.setItem("tasks", JSON.stringify(updatedTaskList));
};

const addTask = (taskDescription) => {
  listTasks.value.push({
    id: Date.now(),
    description: taskDescription,
    completed: false,
  });
  updateTaskList(listTasks.value);
};

const handleTaskComplete = (taskToComplet) => {
  const positionTask = listTasks.value.findIndex(
    (t) => t.id === taskToComplet.id
  );

  listCompleted.value.push(taskToComplet);
  listTasks.value.splice(positionTask, 1);
  updateTaskList(listTasks.value);
  addCompletedTaskToStorage(listCompleted.value);
};

const handleTaskRemove = (taskToRemove) => {
  if (listTasks.value.findIndex((t) => t.id === taskToRemove) === -1) {
    const positionTaskToRemove = listCompleted.value.findIndex(
      (t) => t.id === taskToRemove
    );
    listCompleted.value.splice(positionTaskToRemove, 1);
    addCompletedTaskToStorage(listCompleted.value);
    return;
  } else {
    const positionTaskToRemove = listTasks.value.findIndex(
      (item) => item.id === taskToRemove
    );
    listTasks.value.splice(positionTaskToRemove, 1);
    updateTaskList(listTasks.value);
  }
};
</script>
<style scoped>
ul {
  margin: 0;
  padding: 0;
  list-style: none;
}
.container-main {
  width: 100%;
  margin: 0 auto;
  padding: 1rem;
  font-family: Arial, sans-serif;
}

.card {
  min-height: 54px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem;
  background-color: #3d3d3d;
  border-radius: 4px;
  margin-bottom: 0.5rem;
}

.btn-card-trash {
  cursor: pointer;
}
</style>
