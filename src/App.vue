<template>
  <div class="app">
    <h1>四季节气诗词风物卡片</h1>
    <div class="season-selector">
      <button 
        v-for="season in seasons" 
        :key="season"
        :class="{ active: currentSeason === season }"
        @click="setSeason(season)"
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
      >
        {{ term }}
      </button>
    </div>
    <div class="card-container">
      <div 
        class="card" 
        :class="{ flipped: isFlipped }"
        @click="toggleFlip"
      >
        <div class="card-front">
          <h2>{{ currentPoem.title }}</h2>
          <p class="author">{{ currentPoem.author }}</p>
          <div class="content">{{ currentPoem.content }}</div>
        </div>
        <div class="card-back">
          <h3>注释</h3>
          <p>{{ currentPoem.notes }}</p>
          <h3>赏析</h3>
          <p>{{ currentPoem.appreciation }}</p>
        </div>
      </div>
    </div>
    <div class="actions">
      <button @click="refreshPoem" class="refresh-btn">
        随机换一首
      </button>
      <button 
        @click="toggleFavorite" 
        class="favorite-btn"
        :class="{ favorited: isFavorited }"
      >
        {{ isFavorited ? '已收藏' : '收藏' }}
      </button>
    </div>
    <div class="favorites-section">
      <h2>收藏的诗词</h2>
      <div class="favorites-grid">
        <div 
          v-for="(poem, index) in favoritePoems" 
          :key="index"
          class="favorite-card"
          @click="showFavoritePoem(poem)"
        >
          <h3>{{ poem.title }}</h3>
          <p>{{ poem.author }}</p>
          <button @click.stop="removeFavorite(poem)" class="remove-btn">
            移除
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { poetryData } from './data/poetryData.js'

export default {
  name: 'App',
  setup() {
    const seasons = ['春', '夏', '秋', '冬']
    const currentSeason = ref('春')
    const currentSolarTerm = ref('立春')
    const isFlipped = ref(false)
    const favoritePoems = ref(JSON.parse(localStorage.getItem('favoritePoems') || '[]'))
    
    const solarTerms = {
      '春': ['立春', '雨水', '惊蛰', '春分', '清明', '谷雨'],
      '夏': ['立夏', '小满', '芒种', '夏至', '小暑', '大暑'],
      '秋': ['立秋', '处暑', '白露', '秋分', '寒露', '霜降'],
      '冬': ['立冬', '小雪', '大雪', '冬至', '小寒', '大寒']
    }
    
    const currentSolarTerms = computed(() => {
      return solarTerms[currentSeason.value]
    })
    
    const filteredPoems = computed(() => {
      return poetryData.filter(poem => 
        poem.season === currentSeason.value && 
        poem.solarTerm === currentSolarTerm.value
      )
    })
    
    const currentPoem = ref({})
    
    const setSeason = (season) => {
      currentSeason.value = season
      currentSolarTerm.value = solarTerms[season][0]
      refreshPoem()
    }
    
    const setSolarTerm = (term) => {
      currentSolarTerm.value = term
      refreshPoem()
    }
    
    const refreshPoem = () => {
      if (filteredPoems.value.length > 0) {
        const randomIndex = Math.floor(Math.random() * filteredPoems.value.length)
        currentPoem.value = filteredPoems.value[randomIndex]
        isFlipped.value = false
      }
    }
    
    const toggleFlip = () => {
      isFlipped.value = !isFlipped.value
    }
    
    const isFavorited = computed(() => {
      return favoritePoems.value.some(poem => poem.title === currentPoem.value.title && poem.author === currentPoem.value.author)
    })
    
    const toggleFavorite = () => {
      if (isFavorited.value) {
        favoritePoems.value = favoritePoems.value.filter(poem => 
          !(poem.title === currentPoem.value.title && poem.author === currentPoem.value.author)
        )
      } else {
        favoritePoems.value.push({ ...currentPoem.value })
      }
      localStorage.setItem('favoritePoems', JSON.stringify(favoritePoems.value))
    }
    
    const removeFavorite = (poem) => {
      favoritePoems.value = favoritePoems.value.filter(p => 
        !(p.title === poem.title && p.author === poem.author)
      )
      localStorage.setItem('favoritePoems', JSON.stringify(favoritePoems.value))
    }
    
    const showFavoritePoem = (poem) => {
      currentPoem.value = poem
      currentSeason.value = poem.season
      currentSolarTerm.value = poem.solarTerm
      isFlipped.value = false
    }
    
    onMounted(() => {
      refreshPoem()
    })
    
    return {
      seasons,
      currentSeason,
      currentSolarTerm,
      currentSolarTerms,
      currentPoem,
      isFlipped,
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
  font-family: 'Microsoft YaHei', sans-serif;
  background-color: #f9f3e9;
  min-height: 100vh;
}

h1 {
  text-align: center;
  color: #8a6d3b;
  margin-bottom: 30px;
  font-size: 28px;
}

.season-selector {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
  gap: 10px;
}

.season-selector button {
  padding: 10px 20px;
  border: 1px solid #d4b896;
  background-color: #fff;
  color: #8a6d3b;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.3s;
}

.season-selector button.active {
  background-color: #8a6d3b;
  color: #fff;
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
  transition: all 0.3s;
  font-size: 14px;
}

.solar-term-selector button.active {
  background-color: #d4b896;
  color: #fff;
}

.card-container {
  display: flex;
  justify-content: center;
  margin-bottom: 30px;
  perspective: 1000px;
}

.card {
  width: 100%;
  max-width: 500px;
  height: 400px;
  position: relative;
  transform-style: preserve-3d;
  transition: transform 0.6s;
  cursor: pointer;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  border-radius: 10px;
  overflow: hidden;
}

.card.flipped {
  transform: rotateY(180deg);
}

.card-front, .card-back {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  padding: 30px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  background-color: #fff;
  border: 1px solid #d4b896;
  border-radius: 10px;
}

.card-back {
  transform: rotateY(180deg);
  background-color: #f5f0e6;
}

.card-front h2 {
  color: #8a6d3b;
  margin-bottom: 10px;
  text-align: center;
}

.author {
  text-align: center;
  color: #a67c52;
  margin-bottom: 20px;
  font-style: italic;
}

.content {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  line-height: 1.8;
  color: #333;
  text-align: center;
  white-space: pre-wrap;
}

.card-back h3 {
  color: #8a6d3b;
  margin-bottom: 10px;
}

.card-back p {
  color: #555;
  line-height: 1.6;
  margin-bottom: 20px;
}

.actions {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-bottom: 30px;
}

.actions button {
  padding: 12px 24px;
  border: none;
  border-radius: 25px;
  cursor: pointer;
  transition: all 0.3s;
  font-size: 16px;
}

.refresh-btn {
  background-color: #8a6d3b;
  color: #fff;
}

.favorite-btn {
  background-color: #fff;
  color: #8a6d3b;
  border: 1px solid #8a6d3b;
}

.favorite-btn.favorited {
  background-color: #e74c3c;
  color: #fff;
  border-color: #e74c3c;
}

.favorites-section {
  margin-top: 40px;
}

.favorites-section h2 {
  color: #8a6d3b;
  margin-bottom: 20px;
  text-align: center;
}

.favorites-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 15px;
}

.favorite-card {
  background-color: #fff;
  border: 1px solid #d4b896;
  border-radius: 8px;
  padding: 15px;
  cursor: pointer;
  transition: all 0.3s;
  position: relative;
}

.favorite-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.favorite-card h3 {
  color: #8a6d3b;
  margin-bottom: 5px;
  font-size: 16px;
}

.favorite-card p {
  color: #a67c52;
  font-size: 14px;
  margin-bottom: 10px;
}

.remove-btn {
  position: absolute;
  top: 10px;
  right: 10px;
  background-color: #e74c3c;
  color: #fff;
  border: none;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  font-size: 12px;
  cursor: pointer;
}

@media (max-width: 768px) {
  .app {
    padding: 15px;
  }
  
  h1 {
    font-size: 24px;
  }
  
  .card {
    height: 350px;
  }
  
  .card-front, .card-back {
    padding: 20px;
  }
  
  .actions {
    flex-direction: column;
    align-items: center;
  }
  
  .actions button {
    width: 200px;
  }
  
  .favorites-grid {
    grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
  }
}
</style>