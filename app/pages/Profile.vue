<template>
  <div class="min-h-screen bg-slate-950 text-slate-100">
    <!-- Header -->
    <header class="border-b border-slate-800/50 backdrop-blur-sm bg-slate-950/80 sticky top-0 z-50">
      <div class="max-w-7xl mx-auto px-6 py-4">
        <div class="flex items-center justify-between">
          <div class="flex items-center space-x-4">
            <div class="w-10 h-10 bg-gradient-to-br from-amber-400 to-red-600 rounded-lg flex items-center justify-center">
              <svg class="w-6 h-6 text-slate-900" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/>
              </svg>
            </div>
            <h1 class="text-2xl font-bold bg-gradient-to-r from-amber-400 to-red-500 bg-clip-text text-transparent">
              Arsenal Imperial
            </h1>
          </div>
          
          <!-- User Info -->
          <div class="flex items-center space-x-4">
            <div class="text-right">
              <p class="text-sm text-slate-400">Comandante</p>
              <p class="font-medium">{{ user.username || 'Cargando...' }}</p>
            </div>
            <div class="w-10 h-10 bg-gradient-to-br from-slate-700 to-slate-600 rounded-full flex items-center justify-center">
              <span class="text-sm font-bold">{{ user.username?.charAt(0).toUpperCase() }}</span>
            </div>
          </div>
        </div>
      </div>
    </header>

    <main class="max-w-7xl mx-auto px-6 py-8">
      <!-- Stats Overview -->
      <div class="grid grid-cols-1 md:grid-cols-4 gap-6 mb-8">
        <div class="bg-slate-900/50 border border-slate-800 rounded-xl p-6 backdrop-blur-sm">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-slate-400 text-sm">Colecciones</p>
              <p class="text-2xl font-bold text-amber-400">{{ collections.length }}</p>
            </div>
            <div class="w-12 h-12 bg-amber-400/10 rounded-lg flex items-center justify-center">
              <svg class="w-6 h-6 text-amber-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"/>
              </svg>
            </div>
          </div>
        </div>
        
        <div class="bg-slate-900/50 border border-slate-800 rounded-xl p-6 backdrop-blur-sm">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-slate-400 text-sm">Miniaturas</p>
              <p class="text-2xl font-bold text-red-400">{{ totalMiniatures }}</p>
            </div>
            <div class="w-12 h-12 bg-red-400/10 rounded-lg flex items-center justify-center">
              <svg class="w-6 h-6 text-red-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>
              </svg>
            </div>
          </div>
        </div>

        <div class="bg-slate-900/50 border border-slate-800 rounded-xl p-6 backdrop-blur-sm">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-slate-400 text-sm">Juegos</p>
              <p class="text-2xl font-bold text-emerald-400">{{ games.length }}</p>
            </div>
            <div class="w-12 h-12 bg-emerald-400/10 rounded-lg flex items-center justify-center">
              <svg class="w-6 h-6 text-emerald-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
              </svg>
            </div>
          </div>
        </div>

        <div class="bg-slate-900/50 border border-slate-800 rounded-xl p-6 backdrop-blur-sm">
          <div class="flex items-center justify-between">
            <div>
              <p class="text-slate-400 text-sm">Facciones</p>
              <p class="text-2xl font-bold text-purple-400">{{ factions.length }}</p>
            </div>
            <div class="w-12 h-12 bg-purple-400/10 rounded-lg flex items-center justify-center">
              <svg class="w-6 h-6 text-purple-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.746 0 3.332.477 4.5 1.253v13C19.832 18.477 18.246 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/>
              </svg>
            </div>
          </div>
        </div>
      </div>

      <div class="grid grid-cols-1 xl:grid-cols-3 gap-8">
        <!-- Create Collection Form -->
        <div class="xl:col-span-1">
          <div class="bg-slate-900/30 border border-slate-800 rounded-2xl p-6 backdrop-blur-sm sticky top-24">
            <div class="flex items-center space-x-3 mb-6">
              <div class="w-8 h-8 bg-gradient-to-r from-amber-400 to-red-500 rounded-lg flex items-center justify-center">
                <svg class="w-5 h-5 text-slate-900" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M12 6v6m0 0v6m0-6h6m-6 0H6"/>
                </svg>
              </div>
              <h2 class="text-xl font-bold">Nueva Colección</h2>
            </div>

            <form @submit.prevent="createCollection" class="space-y-6">
              <!-- Collection Name -->
              <div class="space-y-2">
                <label class="text-sm font-medium text-slate-300">Nombre de la Colección</label>
                <input 
                  v-model="newCollectionName" 
                  type="text" 
                  required 
                  placeholder="Ej: Ultramarines 1ª Compañía"
                  class="w-full px-4 py-3 bg-slate-800/50 border border-slate-700 rounded-xl text-slate-100 placeholder-slate-500 focus:outline-none focus:ring-2 focus:ring-amber-400/50 focus:border-amber-400 transition-all duration-200"
                />
              </div>

              <!-- Game Selection -->
              <div class="space-y-2">
                <label class="text-sm font-medium text-slate-300">Juego</label>
                <select 
                  v-model="newCollectionGameId" 
                  required 
                  class="w-full px-4 py-3 bg-slate-800/50 border border-slate-700 rounded-xl text-slate-100 focus:outline-none focus:ring-2 focus:ring-amber-400/50 focus:border-amber-400 transition-all duration-200"
                >
                  <option value="" disabled>Selecciona un juego</option>
                  <option v-for="game in games" :key="game.id" :value="game.id">{{ game.name }}</option>
                </select>
              </div>

              <!-- Faction Selection -->
              <div class="space-y-2">
                <label class="text-sm font-medium text-slate-300">Facción</label>
                <select 
                  v-model="newFactionId" 
                  @change="fetchMiniaturesByFaction"
                  class="w-full px-4 py-3 bg-slate-800/50 border border-slate-700 rounded-xl text-slate-100 focus:outline-none focus:ring-2 focus:ring-red-400/50 focus:border-red-400 transition-all duration-200"
                >
                  <option value="" disabled>Selecciona una facción</option>
                  <option v-for="faction in factions" :key="faction.id" :value="faction.id">{{ faction.name }}</option>
                </select>
              </div>

              <!-- Description -->
              <div class="space-y-2">
                <label class="text-sm font-medium text-slate-300">Descripción</label>
                <textarea 
                  v-model="newCollectionDescription" 
                  placeholder="Describe tu colección..."
                  rows="3"
                  class="w-full px-4 py-3 bg-slate-800/50 border border-slate-700 rounded-xl text-slate-100 placeholder-slate-500 focus:outline-none focus:ring-2 focus:ring-amber-400/50 focus:border-amber-400 transition-all duration-200 resize-none"
                ></textarea>
              </div>

              <!-- Miniatures Selection -->
              <div v-if="miniatures.length" class="space-y-3">
                <label class="text-sm font-medium text-slate-300">Miniaturas Disponibles</label>
                <div class="max-h-64 overflow-y-auto space-y-2 pr-2 custom-scrollbar">
                  <div 
                    v-for="miniature in miniatures" 
                    :key="miniature.id"
                    class="flex items-center space-x-3 p-3 bg-slate-800/30 border border-slate-700/50 rounded-xl hover:border-slate-600 transition-all duration-200"
                  >
                    <img 
                      :src="miniature.image_url" 
                      :alt="miniature.name"
                      class="w-12 h-12 rounded-lg object-cover border border-slate-600"
                    />
                    <div class="flex-1 min-w-0">
                      <p class="text-sm font-medium text-slate-200 truncate">{{ miniature.name }}</p>
                    </div>
                    <input 
                      v-model.number="miniature.quantity" 
                      type="number" 
                      min="0" 
                      class="w-16 px-2 py-1 bg-slate-700 border border-slate-600 rounded-lg text-center text-sm focus:outline-none focus:ring-1 focus:ring-amber-400/50"
                    />
                  </div>
                </div>
              </div>

              <!-- Submit Button -->
              <button 
                type="submit"
                :disabled="isCreating"
                class="w-full bg-gradient-to-r from-amber-500 to-red-600 hover:from-amber-400 hover:to-red-500 text-slate-900 font-bold py-3 px-6 rounded-xl transition-all duration-300 transform hover:scale-[1.02] hover:shadow-lg hover:shadow-amber-500/25 disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:scale-100"
              >
                <span v-if="!isCreating">Crear Colección</span>
                <span v-else class="flex items-center justify-center">
                  <svg class="animate-spin -ml-1 mr-3 h-5 w-5" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                    <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                  </svg>
                  Creando...
                </span>
              </button>
            </form>
          </div>
        </div>

        <!-- Collections Grid -->
        <div class="xl:col-span-2">
          <div class="flex items-center justify-between mb-6">
            <h2 class="text-2xl font-bold">Tus Colecciones</h2>
            <div class="text-sm text-slate-400">
              {{ collections.length }} colección{{ collections.length !== 1 ? 'es' : '' }}
            </div>
          </div>

          <div v-if="collections.length === 0" class="text-center py-16">
            <div class="w-24 h-24 mx-auto mb-6 bg-slate-800/50 rounded-2xl flex items-center justify-center">
              <svg class="w-12 h-12 text-slate-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"/>
              </svg>
            </div>
            <h3 class="text-xl font-medium text-slate-300 mb-2">No hay colecciones</h3>
            <p class="text-slate-500">Crea tu primera colección para comenzar a organizar tus miniaturas.</p>
          </div>

          <div v-else class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <div 
              v-for="collection in collections" 
              :key="collection.id"
              class="group bg-slate-900/30 border border-slate-800 rounded-2xl p-6 backdrop-blur-sm hover:border-slate-700 transition-all duration-300 hover:transform hover:scale-[1.02]"
            >
              <div class="flex items-start justify-between mb-4">
                <div class="flex-1 min-w-0">
                  <h3 class="text-lg font-bold text-slate-100 mb-1 truncate">{{ collection.name }}</h3>
                  <p class="text-sm text-slate-400 line-clamp-2">{{ collection.description || 'Sin descripción' }}</p>
                </div>
                <div class="ml-4 flex-shrink-0">
                  <button class="p-2 text-slate-400 hover:text-slate-300 hover:bg-slate-800 rounded-lg transition-all duration-200">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 5v.01M12 12v.01M12 19v.01M12 6a1 1 0 110-2 1 1 0 010 2zm0 7a1 1 0 110-2 1 1 0 010 2zm0 7a1 1 0 110-2 1 1 0 010 2z"/>
                    </svg>
                  </button>
                </div>
              </div>

              <div class="flex items-center justify-between">
                <div class="flex items-center space-x-4 text-sm text-slate-400">
                  <div class="flex items-center space-x-1">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>
                    </svg>
                    <span>{{ collection.miniatures_count || 0 }}</span>
                  </div>
                </div>
                <button class="px-4 py-2 bg-slate-800 hover:bg-slate-700 text-slate-300 hover:text-slate-100 rounded-lg text-sm font-medium transition-all duration-200">
                  Ver Detalles
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'

const user = ref({})
const collections = ref([])
const games = ref([])
const factions = ref([])
const miniatures = ref([])
const isCreating = ref(false)

const newCollectionGameId = ref('')
const newFactionId = ref('')
const newCollectionName = ref('')
const newCollectionDescription = ref('')

const token = localStorage.getItem('token')

const totalMiniatures = computed(() => {
  return collections.value.reduce((total, collection) => total + (collection.miniatures_count || 0), 0)
})

// API Functions
const fetchProfile = async () => {
  try {
    const res = await fetch('http://127.0.0.1:8000/users/me', { 
      headers: { Authorization: token } 
    })
    if (res.ok) user.value = await res.json()
  } catch (error) {
    console.error('Error fetching profile:', error)
  }
}

const fetchCollections = async () => {
  try {
    const res = await fetch('http://127.0.0.1:8000/collections/my', { 
      headers: { Authorization: token } 
    })
    if (res.ok) collections.value = await res.json()
  } catch (error) {
    console.error('Error fetching collections:', error)
  }
}

const fetchGames = async () => {
  try {
    const res = await fetch('http://127.0.0.1:8000/games/', { 
      headers: { Authorization: token } 
    })
    if (res.ok) games.value = await res.json()
  } catch (error) {
    console.error('Error fetching games:', error)
  }
}

const fetchFactions = async () => {
  try {
    const res = await fetch('http://127.0.0.1:8000/factions/', { 
      headers: { Authorization: token } 
    })
    if (res.ok) factions.value = await res.json()
  } catch (error) {
    console.error('Error fetching factions:', error)
  }
}

const fetchMiniaturesByFaction = async () => {
  if (!newFactionId.value) return
  
  try {
    const res = await fetch(`http://127.0.0.1:8000/miniatures/by-faction/${newFactionId.value}`, {
      headers: { Authorization: token }
    })
    if (res.ok) {
      const data = await res.json()
      miniatures.value = data.map(m => ({ ...m, quantity: 0 }))
    }
  } catch (error) {
    console.error('Error fetching miniatures:', error)
  }
}

const createCollection = async () => {
  if (!newCollectionGameId.value || !newCollectionName.value) {
    return
  }

  isCreating.value = true

  try {
    const selectedMiniatures = miniatures.value
      .filter(m => m.quantity > 0)
      .map(m => ({ miniature_id: m.id, quantity: m.quantity }))

    const res = await fetch('http://127.0.0.1:8000/collections/', {
      method: 'POST',
      headers: { 
        'Content-Type': 'application/json', 
        Authorization: token 
      },
      body: JSON.stringify({
        name: newCollectionName.value,
        description: newCollectionDescription.value,
        game_id: newCollectionGameId.value,
        faction_ids: newFactionId.value ? [newFactionId.value] : [],
        miniatures: selectedMiniatures
      })
    })

    if (res.ok) {
      // Reset form
      newCollectionGameId.value = ''
      newFactionId.value = ''
      newCollectionName.value = ''
      newCollectionDescription.value = ''
      miniatures.value = []
      
      // Refresh collections
      await fetchCollections()
    } else {
      const error = await res.json()
      console.error('Error creating collection:', error)
    }
  } catch (error) {
    console.error('Error creating collection:', error)
  } finally {
    isCreating.value = false
  }
}

// Initialize
onMounted(() => {
  fetchProfile()
  fetchCollections()
  fetchGames()
  fetchFactions()
})
</script>

<style scoped>
/* Custom scrollbar */
.custom-scrollbar::-webkit-scrollbar {
  width: 6px;
}

.custom-scrollbar::-webkit-scrollbar-track {
  background: rgb(30 41 59 / 0.3);
  border-radius: 3px;
}

.custom-scrollbar::-webkit-scrollbar-thumb {
  background: rgb(100 116 139);
  border-radius: 3px;
}

.custom-scrollbar::-webkit-scrollbar-thumb:hover {
  background: rgb(148 163 184);
}

/* Line clamp utility */
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* Smooth transitions for all interactive elements */
* {
  transition-property: color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter;
  transition-duration: 150ms;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}
</style>