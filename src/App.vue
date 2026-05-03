<template>
  <div class="app">
    <h1>四季节气诗词风物卡片</h1>
    <div class="season-selector">
      <button 
        v-for="season in seasons" 
        :key="season"
        :class="{ active: currentSeason === season }"
        @click="setSeason(season)"
        :disabled="isRefreshing"
      >
        {{ season }}
      </button>
    </div>
    <div class="solar-term-selector">
      <button 
        v-for="term in currentSolarTerms" 
        :key="term"
        :class="{ active: currentSolarTerm === term }"
        @click="setSolarTerm(term)"
        :disabled="isRefreshing"
      >
        {{ term }}
      </button>
    </div>
    <div class="card-container">
      <div 
        class="card" 
        :class="{ flipped: isFlipped, loading: !currentPoem.title }"
        @click="toggleFlip"
      >
        <div class="card-inner">
          <div class="card-front">
            <template v-if="currentPoem.title">
              <h2>{{ currentPoem.title }}</h2>
              <p class="author">{{ currentPoem.author }}</p>
              <div class="content">{{ currentPoem.content }}</div>
            </template>
            <template v-else>
              <div class="loading-placeholder">
                <div class="skeleton-line skeleton-title"></div>
                <div class="skeleton-line skeleton-author"></div>
                <div class="skeleton-block"></div>
              </div>
            </template>
          </div>
          <div class="card-back">
            <template v-if="currentPoem.title">
              <h3>注释</h3>
              <p>{{ currentPoem.notes }}</p>
              <h3>赏析</h3>
              <p>{{ currentPoem.appreciation }}</p>
            </template>
            <template v-else>
              <div class="loading-placeholder">
                <div class="skeleton-line"></div>
                <div class="skeleton-block"></div>
                <div class="skeleton-line"></div>
                <div class="skeleton-block"></div>
              </div>
            </template>
          </div>
        </div>
      </div>
    </div>
    <div class="actions">
      <button 
        @click="refreshPoem" 
        class="refresh-btn"
        :disabled="isRefreshing"
      >
        随机换一首
      </button>
      <button 
        @click="toggleFavorite" 
        class="favorite-btn"
        :class="{ favorited: isFavorited }"
        :disabled="!currentPoem.title"
      >
        {{ isFavorited ? '已收藏' : '收藏' }}
      </button>
    </div>
    <div class="favorites-section" v-if="favoritePoems.length > 0">
      <h2>收藏的诗词</h2>
      <div class="favorites-grid">
        <div 
          v-for="(poem, index) in favoritePoems" 
          :key="`${poem.title}-${poem.author}-${index}`"
          class="favorite-card"
          @click="showFavoritePoem(poem)"
        >
          <h3>{{ poem.title }}</h3>
          <p>{{ poem.author }}</p>
          <span class="tag">{{ poem.season }} · {{ poem.solarTerm }}</span>
          <button @click.stop="removeFavorite(poem)" class="remove-btn">
            ✕
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted, nextTick, watch } from 'vue'
import { poetryData } from './data/poetryData.js'

const LOCAL_STORAGE_KEY = 'seasonal_poetry_favorites'

function safeParseJson(str, defaultValue = []) {
  try {
    const parsed = JSON.parse(str)
    return Array.isArray(parsed) ? parsed : defaultValue
  } catch (e) {
    console.warn('Failed to parse JSON:', e)
    return defaultValue
  }
}

function generatePoemId(poem) {
  return `${poem.season}-${poem.solarTerm}-${poem.title}-${poem.author}`
}

export default {
  name: 'App',
  setup() {
    const seasons = ['春', '夏', '秋', '冬']
    const currentSeason = ref('春')
    const currentSolarTerm = ref('立春')
    const isFlipped = ref(false)
    const isRefreshing = ref(false)
    const lastPoemIndex = ref(-1)
    
    let refreshTimeout = null
    
    const solarTerms = {
      '春': ['立春', '雨水', '惊蛰', '春分', '清明', '谷雨'],
      '夏': ['立夏', '小满', '芒种', '夏至', '小暑', '大暑'],
      '秋': ['立秋', '处暑', '白露', '秋分', '寒露', '霜降'],
      '冬': ['立冬', '小雪', '大雪', '冬至', '小寒', '大寒']
    }
    
    const favoritePoems = ref(
      safeParseJson(localStorage.getItem(LOCAL_STORAGE_KEY), [])
    )
    
    const currentSolarTerms = computed(() => {
      return solarTerms[currentSeason.value] || []
    })
    
    const filteredPoems = computed(() => {
      return poetryData.filter(poem => 
        poem.season === currentSeason.value && 
        poem.solarTerm === currentSolarTerm.value
      )
    })
    
    const currentPoem = ref({})
    
    const setSeason = (season) => {
      if (isRefreshing.value) return
      currentSeason.value = season
      currentSolarTerm.value = solarTerms[season]?.[0] || ''
    }
    
    const setSolarTerm = (term) => {
      if (isRefreshing.value) return
      currentSolarTerm.value = term
    }
    
    const doRefreshPoem = () => {
      const poems = filteredPoems.value
      if (poems.length === 0) {
        currentPoem.value = {}
        return
      }
      
      let newIndex
      if (poems.length === 1) {
        newIndex = 0
      } else {
        do {
          newIndex = Math.floor(Math.random() * poems.length)
        } while (newIndex === lastPoemIndex.value && poems.length > 1)
      }
      
      lastPoemIndex.value = newIndex
      currentPoem.value = { ...poems[newIndex] }
      isFlipped.value = false
    }
    
    const refreshPoem = () => {
      if (isRefreshing.value) return
      
      isRefreshing.value = true
      
      if (refreshTimeout) {
        clearTimeout(refreshTimeout)
      }
      
      refreshTimeout = setTimeout(() => {
        doRefreshPoem()
        isRefreshing.value = false
      }, 300)
    }
    
    const toggleFlip = () => {
      if (!currentPoem.value.title) return
      isFlipped.value = !isFlipped.value
    }
    
    const isFavorited = computed(() => {
      if (!currentPoem.value.title) return false
      const currentId = generatePoemId(currentPoem.value)
      return favoritePoems.value.some(poem => 
        generatePoemId(poem) === currentId
      )
    })
    
    const saveFavorites = () => {
      try {
        localStorage.setItem(LOCAL_STORAGE_KEY, JSON.stringify(favoritePoems.value))
      } catch (e) {
        console.warn('Failed to save to localStorage:', e)
      }
    }
    
    const toggleFavorite = () => {
      if (!currentPoem.value.title) return
      
      const currentId = generatePoemId(currentPoem.value)
      const existingIndex = favoritePoems.value.findIndex(
        poem => generatePoemId(poem) === currentId
      )
      
      if (existingIndex >= 0) {
        favoritePoems.value.splice(existingIndex, 1)
      } else {
        favoritePoems.value.push({ ...currentPoem.value })
      }
      
      saveFavorites()
    }
    
    const removeFavorite = (poem) => {
      const poemId = generatePoemId(poem)
      favoritePoems.value = favoritePoems.value.filter(
        p => generatePoemId(p) !== poemId
      )
      saveFavorites()
    }
    
    const showFavoritePoem = (poem) => {
      currentPoem.value = { ...poem }
      currentSeason.value = poem.season
      currentSolarTerm.value = poem.solarTerm
      isFlipped.value = false
    }
    
    watch([currentSeason, currentSolarTerm], () => {
      nextTick(() => {
        lastPoemIndex.value = -1
        doRefreshPoem()
      })
    })
    
    onMounted(() => {
      doRefreshPoem()
    })
    
    return {
      seasons,
      currentSeason,
      currentSolarTerm,
      currentSolarTerms,
      currentPoem,
      isFlipped,
      isRefreshing,
      favoritePoems,
      isFavorited,
      setSeason,
      setSolarTerm,
      refreshPoem,
      toggleFlip,
      toggleFavorite,
      removeFavorite,
      showFavoritePoem
    }
  }
}
</script>

<style scoped>
.app {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Microsoft YaHei', 'PingFang SC', sans-serif;
  background-color: #f9f3e9;
  min-height: 100vh;
}

h1 {
  text-align: center;
  color: #8a6d3b;
  margin-bottom: 30px;
  font-size: 28px;
  font-weight: 500;
  letter-spacing: 2px;
}

.season-selector {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
  gap: 10px;
  flex-wrap: wrap;
}

.season-selector button {
  padding: 10px 24px;
  border: 1px solid #d4b896;
  background-color: #fff;
  color: #8a6d3b;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 15px;
}

.season-selector button:hover:not(:disabled) {
  background-color: #f5f0e6;
}

.season-selector button.active {
  background-color: #8a6d3b;
  color: #fff;
  border-color: #8a6d3b;
}

.season-selector button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.solar-term-selector {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 8px;
  margin-bottom: 30px;
}

.solar-term-selector button {
  padding: 8px 16px;
  border: 1px solid #d4b896;
  background-color: #fff;
  color: #8a6d3b;
  border-radius: 16px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 14px;
}

.solar-term-selector button:hover:not(:disabled) {
  background-color: #f5f0e6;
}

.solar-term-selector button.active {
  background-color: #d4b896;
  color: #fff;
  border-color: #d4b896;
}

.solar-term-selector button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.card-container {
  display: flex;
  justify-content: center;
  margin-bottom: 30px;
  -webkit-perspective: 1200px;
  perspective: 1200px;
}

.card {
  width: 100%;
  max-width: 500px;
  aspect-ratio: 5 / 4;
  min-height: 300px;
  position: relative;
  -webkit-transform-style: preserve-3d;
  transform-style: preserve-3d;
  -webkit-transition: -webkit-transform 0.7s ease;
  transition: transform 0.7s ease;
  cursor: pointer;
  box-shadow: 0 8px 32px rgba(138, 109, 59, 0.15);
  border-radius: 16px;
  overflow: visible;
}

.card.flipped {
  -webkit-transform: rotateY(180deg);
  transform: rotateY(180deg);
}

.card-inner {
  position: absolute;
  width: 100%;
  height: 100%;
  -webkit-transform-style: preserve-3d;
  transform-style: preserve-3d;
}

.card-front, .card-back {
  position: absolute;
  width: 100%;
  height: 100%;
  -webkit-backface-visibility: hidden;
  backface-visibility: hidden;
  padding: 30px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  background-color: #fff;
  border: 1px solid #e8e0d0;
  border-radius: 16px;
  box-sizing: border-box;
  overflow: hidden;
}

.card-front::before, .card-back::before {
  content: '';
  position: absolute;
  top: 10px;
  left: 10px;
  right: 10px;
  bottom: 10px;
  border: 1px solid rgba(212, 184, 150, 0.3);
  border-radius: 12px;
  pointer-events: none;
}

.card-back {
  -webkit-transform: rotateY(180deg);
  transform: rotateY(180deg);
  background: linear-gradient(135deg, #faf6f0 0%, #f5f0e6 100%);
}

.card-front h2 {
  color: #8a6d3b;
  margin-bottom: 12px;
  text-align: center;
  font-size: 24px;
  font-weight: 500;
}

.author {
  text-align: center;
  color: #a67c52;
  margin-bottom: 24px;
  font-style: normal;
  font-size: 15px;
}

.content {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  line-height: 2;
  color: #4a4a4a;
  text-align: center;
  white-space: pre-wrap;
  font-size: 16px;
  letter-spacing: 1px;
  padding: 0 10px;
  overflow-y: auto;
}

.card-back h3 {
  color: #8a6d3b;
  margin-bottom: 10px;
  font-size: 16px;
  font-weight: 500;
}

.card-back p {
  color: #5a5a5a;
  line-height: 1.8;
  margin-bottom: 16px;
  font-size: 14px;
  overflow-y: auto;
}

.loading-placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 0 10px;
}

.skeleton-line {
  height: 20px;
  background: linear-gradient(90deg, #f0e8dc 25%, #f5f0e6 50%, #f0e8dc 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 4px;
  margin-bottom: 12px;
}

.skeleton-title {
  width: 60%;
  height: 28px;
  margin: 0 auto 12px;
}

.skeleton-author {
  width: 30%;
  height: 16px;
  margin: 0 auto 24px;
}

.skeleton-block {
  flex: 1;
  min-height: 80px;
  background: linear-gradient(90deg, #f0e8dc 25%, #f5f0e6 50%, #f0e8dc 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 8px;
}

@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

.actions {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-bottom: 30px;
}

.actions button {
  padding: 14px 32px;
  border: none;
  border-radius: 25px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 16px;
  font-weight: 500;
  min-width: 140px;
}

.actions button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.refresh-btn {
  background: linear-gradient(135deg, #8a6d3b 0%, #a67c52 100%);
  color: #fff;
  box-shadow: 0 4px 15px rgba(138, 109, 59, 0.3);
}

.refresh-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(138, 109, 59, 0.4);
}

.favorite-btn {
  background-color: #fff;
  color: #8a6d3b;
  border: 2px solid #8a6d3b;
}

.favorite-btn:hover:not(:disabled) {
  background-color: #faf6f0;
}

.favorite-btn.favorited {
  background: linear-gradient(135deg, #c0392b 0%, #e74c3c 100%);
  color: #fff;
  border-color: #c0392b;
}

.favorites-section {
  margin-top: 40px;
  padding-top: 30px;
  border-top: 1px solid rgba(212, 184, 150, 0.3);
}

.favorites-section h2 {
  color: #8a6d3b;
  margin-bottom: 24px;
  text-align: center;
  font-size: 20px;
  font-weight: 500;
}

.favorites-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 16px;
}

.favorite-card {
  background: linear-gradient(135deg, #fff 0%, #faf6f0 100%);
  border: 1px solid #e8e0d0;
  border-radius: 12px;
  padding: 16px;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  min-height: 100px;
}

.favorite-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(138, 109, 59, 0.15);
}

.favorite-card h3 {
  color: #8a6d3b;
  margin-bottom: 6px;
  font-size: 16px;
  font-weight: 500;
  padding-right: 24px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.favorite-card p {
  color: #a67c52;
  font-size: 13px;
  margin-bottom: 8px;
}

.favorite-card .tag {
  display: inline-block;
  padding: 2px 8px;
  background-color: rgba(212, 184, 150, 0.2);
  color: #8a6d3b;
  font-size: 12px;
  border-radius: 10px;
}

.remove-btn {
  position: absolute;
  top: 12px;
  right: 12px;
  background-color: #f5f0e6;
  color: #8a6d3b;
  border: none;
  border-radius: 50%;
  width: 22px;
  height: 22px;
  font-size: 12px;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.remove-btn:hover {
  background-color: #e74c3c;
  color: #fff;
}

@media (max-width: 600px) {
  .app {
    padding: 12px;
  }
  
  h1 {
    font-size: 22px;
    margin-bottom: 20px;
  }
  
  .season-selector {
    gap: 6px;
    margin-bottom: 12px;
  }
  
  .season-selector button {
    padding: 8px 16px;
    font-size: 14px;
  }
  
  .solar-term-selector {
    gap: 6px;
    margin-bottom: 20px;
  }
  
  .solar-term-selector button {
    padding: 6px 12px;
    font-size: 12px;
    border-radius: 12px;
  }
  
  .card {
    aspect-ratio: 4 / 5;
    min-height: 280px;
  }
  
  .card-front, .card-back {
    padding: 20px 16px;
  }
  
  .card-front h2 {
    font-size: 20px;
    margin-bottom: 8px;
  }
  
  .author {
    font-size: 14px;
    margin-bottom: 16px;
  }
  
  .content {
    font-size: 15px;
    line-height: 1.8;
    letter-spacing: 0.5px;
  }
  
  .card-back h3 {
    font-size: 15px;
    margin-bottom: 8px;
  }
  
  .card-back p {
    font-size: 13px;
    line-height: 1.6;
    margin-bottom: 12px;
  }
  
  .actions {
    flex-direction: column;
    align-items: center;
    gap: 12px;
    margin-bottom: 24px;
  }
  
  .actions button {
    width: 100%;
    max-width: 280px;
    padding: 12px 24px;
    min-width: auto;
  }
  
  .favorites-section {
    margin-top: 30px;
    padding-top: 20px;
  }
  
  .favorites-section h2 {
    font-size: 18px;
    margin-bottom: 16px;
  }
  
  .favorites-grid {
    grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
    gap: 12px;
  }
  
  .favorite-card {
    padding: 12px;
    min-height: 80px;
  }
  
  .favorite-card h3 {
    font-size: 14px;
    padding-right: 20px;
  }
  
  .favorite-card p {
    font-size: 12px;
  }
  
  .favorite-card .tag {
    font-size: 11px;
    padding: 1px 6px;
  }
  
  .remove-btn {
    top: 8px;
    right: 8px;
    width: 20px;
    height: 20px;
    font-size: 11px;
  }
}

@media (max-width: 400px) {
  .app {
    padding: 8px;
  }
  
  h1 {
    font-size: 20px;
  }
  
  .season-selector button {
    padding: 7px 14px;
    font-size: 13px;
  }
  
  .solar-term-selector button {
    padding: 5px 10px;
    font-size: 11px;
  }
  
  .card {
    aspect-ratio: 3 / 4;
    min-height: 260px;
  }
  
  .card-front, .card-back {
    padding: 16px 12px;
  }
  
  .card-front h2 {
    font-size: 18px;
  }
  
  .content {
    font-size: 14px;
  }
  
  .actions button {
    font-size: 15px;
    padding: 11px 20px;
  }
}

@supports not (aspect-ratio: 1 / 1) {
  .card {
    height: 400px;
  }
  
  @media (max-width: 600px) {
    .card {
      height: 350px;
    }
  }
  
  @media (max-width: 400px) {
    .card {
      height: 300px;
    }
  }
}
</style>