<script setup>
import { ref, onMounted, watch } from 'vue'
const nuevaTarea = ref('')
const tareas = ref([
 { id: 1, texto: 'Aprender Vue.js' },
 { id: 2, texto: 'Construir una app' },
 { id: 3, texto: 'Desplegar con Nginx' }
])
function agregarTarea() {
 if (nuevaTarea.value.trim() === '') return
 tareas.value.push({ id: Date.now(), texto: nuevaTarea.value })
 nuevaTarea.value = ''
}

function eliminarTarea(id) {
 tareas.value = tareas.value.filter(t => t.id !== id)
}

// Persistencia con localStorage
const STORAGE_KEY = 'mis-tareas-vue'

onMounted(() => {
 const raw = localStorage.getItem(STORAGE_KEY)
 if (raw) {
   try {
     const parsed = JSON.parse(raw)
     if (Array.isArray(parsed)) tareas.value = parsed
   } catch (e) {
     // si falla el parse, se mantiene el array por defecto
   }
 }
})

watch(tareas, (nv) => {
 try {
   localStorage.setItem(STORAGE_KEY, JSON.stringify(nv))
 } catch (e) {
   // si falla guardar, ignorar (opcional: mostrar aviso)
 }
}, { deep: true })
</script>

<template>
  <div class="app-center">
    <div class="card">
      <h1>Mi Lista de Tareas</h1>

      <div class="input-row">
        <input v-model="nuevaTarea" @keyup.enter="agregarTarea" placeholder="Añadir nueva tarea">
        <button class="btn primary" @click="agregarTarea">Agregar</button>
      </div>

      <ul class="tasks">
        <li v-for="tarea in tareas" :key="tarea.id" class="task-item">
          <span class="task-text">{{ tarea.texto }}</span>
          <div class="task-actions">
            <button class="btn delete" @click="eliminarTarea(tarea.id)">Eliminar</button>
          </div>
        </li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
.app-center {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  padding: 24px;
  box-sizing: border-box;
  background: linear-gradient(180deg, #fff9fb 0%, #fffafc 100%);
}
.card {
  width: 100%;
  max-width: 720px;
  background: #ffffff;
  border-radius: 14px;
  padding: 28px;
  box-shadow: 0 12px 32px rgba(0,0,0,0.08);
  border: 1px solid rgba(255,151,215,0.12);
}
h1 {
  color: #ff4fae;
  margin: 0 0 18px 0;
  text-align: center;
  font-size: 1.6rem;
}
.input-row {
  display: flex;
  gap: 10px;
  margin-bottom: 16px;
}
.input-row input {
  flex: 1;
  padding: 10px 12px;
  border-radius: 10px;
  border: 1px solid #f3d6e4;
  outline: none;
  font-size: 0.95rem;
  transition: box-shadow .15s ease, border-color .15s ease;
}
.input-row input::placeholder { color: #cfa7bf; }
.input-row input:focus {
  box-shadow: 0 6px 18px rgba(255,111,168,0.12);
  border-color: #ff97d7;
}
.btn {
  padding: 10px 14px;
  border-radius: 10px;
  border: none;
  cursor: pointer;
  font-weight: 600;
  transition: transform .08s ease, box-shadow .12s ease, opacity .12s ease;
}
.btn:active { transform: translateY(1px); }
.btn.primary {
  background: linear-gradient(90deg, #ff6fa8 0%, #ff97d7 100%);
  color: white;
  box-shadow: 0 8px 20px rgba(255,111,168,0.16);
}
.btn.primary:hover { opacity: 0.96; }
.btn.delete {
  background: transparent;
  color: #ff4f6e;
  border: 1px solid rgba(255,79,110,0.12);
  padding: 8px 10px;
  border-radius: 8px;
}
.btn.delete:hover { background: rgba(255,79,110,0.06); }
.tasks { margin: 0; padding: 0; list-style: none; }
.task-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 12px;
  border-radius: 10px;
  transition: background .12s ease, transform .08s ease;
}
.task-item + .task-item { margin-top: 10px; }
.task-item:hover { background: #fff6fb; }
.task-text { color: #333; }
.task-actions { display: flex; gap: 8px; }
</style>

