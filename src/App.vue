<script setup lang="ts">
import { ref, computed, watch, onMounted } from 'vue';


interface Task {
  id: string;
  name: string;
  status: 'TODO' | 'DONE';
}

interface ApiResponse {
  data: Task[];
  meta: {
    totalPages: number;
    currentPage: number;
  };
}


const currentView = ref<'home' | 'detail'>('home');
const activeTaskDetails = ref<Task | null>(null);
const detailLoading = ref<boolean>(false);
const detailError = ref<string | null>(null);

const tasks = ref<Task[]>([]);
const loading = ref<boolean>(true);
const page = ref<number>(1);
const totalPages = ref<number>(1);
const search = ref<string>('');
const filter = ref<string>('all'); // 'all', 'completed', 'incomplete'


const apiStatus = computed(() => {
  if (filter.value === 'completed') return 'DONE';
  if (filter.value === 'incomplete') return 'TODO';
  return '';
});


const apiUrl = computed(() => {
  const statusParam = apiStatus.value ? `&status=${apiStatus.value}` : '';
  const searchParam = search.value ? `&search=${encodeURIComponent(search.value)}` : '';
  return `https://api.oluwasetemi.dev/tasks?page=${page.value}&limit=10${statusParam}${searchParam}`;
});


const fetchTasks = async () => {
  loading.value = true;
  try {
    const res = await fetch(apiUrl.value);
    const json: ApiResponse = await res.json();
    tasks.value = json.data;
    totalPages.value = json.meta.totalPages;
  } catch (err) {
    console.error('Failed to load tasks', err);
  } finally {
    loading.value = false;
  }
};

const viewDetails = async (id: string) => {
  currentView.value = 'detail';
  detailLoading.value = true;
  detailError.value = null;
  activeTaskDetails.value = null;

  try {
    const res = await fetch(`https://api.oluwasetemi.dev/tasks/${id}`);
    
    if (!res.ok) {
      throw new Error(`Task details not found: ${res.status}`);
    }

    const json = await res.json();
    console.log('API Task Payload:', json);

    if (json && json.data) {
      activeTaskDetails.value = json.data;
    } else if (json && json.id) {
      activeTaskDetails.value = json;
    } else {
      throw new Error('Task details missing from response payload.');
    }
  } catch (err: any) {
    console.error('Failed to view details', err);
    detailError.value = err.message || 'Something went wrong';
  } finally {
    detailLoading.value = false;
  }
};

// Return back to the home screen
const goBack = () => {
  currentView.value = 'home';
  activeTaskDetails.value = null;
  detailError.value = null;
};

// Clear page resets on user filter/search change
const resetPaginationAndFetch = () => {
  page.value = 1;
  fetchTasks();
};

watch([search, filter], () => {
  resetPaginationAndFetch();
});

watch(page, () => {
  fetchTasks();
});

onMounted(() => {
  fetchTasks();
});
</script>

<template>
  <main class="page">
    
    <template v-if="currentView === 'home'">
      <header class="blog-header">
        <h1 class="blog-title">Your Tasks</h1>
        
        <div class="controls">
          <input 
            type="text" 
            v-model="search" 
            placeholder="Search for tasks..." 
            class="search-input"
          />

          <div class="filter-tabs">
            <button 
              :class="filter === 'all' ? 'active-filter' : 'filter-btn'" 
              @click="filter = 'all'"
            >
              All
            </button>
            <button 
              :class="filter === 'completed' ? 'active-filter' : 'filter-btn'" 
              @click="filter = 'completed'"
            >
              Completed
            </button>
            <button 
              :class="filter === 'incomplete' ? 'active-filter' : 'filter-btn'" 
              @click="filter = 'incomplete'"
            >
              Incomplete
            </button>
          </div>
        </div>
      </header>

      <p v-if="loading" class="loading">Loading tasks...</p>
      
      <template v-else>
        <div class="post-grid">
          <div v-for="task in tasks" :key="task.id" class="todo-card">
            <span :class="['todo-status', task.status.toLowerCase()]">
              {{ task.status }}
            </span>
            <h2 class="todo-title">{{ task.name }}</h2>
            
            <button @click="viewDetails(task.id)" class="read-more-btn">
              View Details →
            </button>
          </div>
        </div>

        <div class="pagination">
          <button 
            :disabled="page === 1" 
            @click="page--"
          >
            Previous
          </button>
          <span class="pagination-info">Page {{ page }} of {{ totalPages }}</span>
          <button 
            :disabled="page === totalPages" 
            @click="page++"
          >
            Next
          </button>
        </div>
      </template>
    </template>

    <template v-else>
      <button @click="goBack" class="back-button">
        ← Back to Tasks
      </button>

      <p v-if="detailLoading" class="loading">Loading task details...</p>
      
      <p v-else-if="detailError" class="loading" style="color: #ef4444;">
        {{ detailError }}
      </p>

      <div v-else-if="activeTaskDetails" class="todo-detail-card">
        <span :class="['todo-status', activeTaskDetails.status.toLowerCase()]">
          {{ activeTaskDetails.status }}
        </span>
        
        <h1 class="todo-detail-title">{{ activeTaskDetails.name }}</h1>
        
        <div class="todo-detail-meta">
          <span><strong>Task ID:</strong> {{ activeTaskDetails.id }}</span>
          <span><strong>Status:</strong> {{ activeTaskDetails.status === 'DONE' ? 'Completed' : 'Pending' }}</span>
        </div>
      </div>
    </template>

  </main>
</template>