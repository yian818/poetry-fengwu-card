<template>
  <div class="app">
    <header class="app-header">
      <h1>四季节气诗词</h1>
      <nav class="nav-tabs">
        <button 
          class="nav-tab" 
          :class="{ active: currentView === 'main' }"
          @click="currentView = 'main'"
        >
          诗词
        </button>
        <button 
          class="nav-tab" 
          :class="{ active: currentView === 'favorites' }"
          @click="currentView = 'favorites'"
        >
          收藏
          <span v-if="favoritePoems.length > 0" class="badge">{{ favoritePoems.length }}</span>
        </button>
      </nav>
    </header>

    <!-- 主页面：诗词卡片 -->
    <div v-if="currentView === 'main'" class="main-view">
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

      <div class="progress-bar" v-if="shuffledPoems.length > 0">
        <div 
          class="progress-fill" 
          :style="{ width: progressPercent + '%' }"
        ></div>
        <span class="progress-text">{{ progressText }}</span>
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
                </div>
              </template>
            </div>
          </div>
        </div>
      </div>

      <div class="actions">
        <button 
          @click="nextPoem" 
          class="refresh-btn"
          :disabled="isRefreshing || shuffledPoems.length === 0"
        >
          {{ hasNext ? '下一首' : '重新开始' }}
        </button>
        <button 
          @click="toggleFavorite" 
          class="favorite-btn"
          :class="{ favorited: isFavorited }"
          :disabled="!currentPoem.title"
        >
          <span class="heart">{{ isFavorited ? '♥' : '♡' }}</span>
          {{ isFavorited ? '已收藏' : '收藏' }}
        </button>
      </div>
    </div>

    <!-- 收藏页面 -->
    <div v-else class="favorites-view">
      <div v-if="favoritePoems.length === 0" class="empty-state">
        <div class="empty-icon">📖</div>
        <h3>暂无收藏</h3>
        <p>点击诗词卡片右侧的收藏按钮，将喜欢的诗词保存到这里</p>
        <button class="go-main-btn" @click="currentView = 'main'">
          去看诗词
        </button>
      </div>

      <div v-else class="favorites-list">
        <div class="filter-bar">
          <span class="total">共 {{ favoritePoems.length }} 首收藏</span>
          <select class="filter-select" v-model="filterSeason" @change="applyFilter">
            <option value="">全部季节</option>
            <option v-for="s in seasons" :key="s" :value="s">{{ s }}</option>
          </select>
        </div>

        <div class="favorites-grid">
          <div 
            v-for="(poem, index) in filteredFavorites" 
            :key="generatePoemId(poem) + '-' + index"
            class="favorite-card"
            @click="viewFavoritePoem(poem)"
          >
            <div class="card-body">
              <h3>{{ poem.title }}</h3>
              <p class="fav-author">{{ poem.author }}</p>
              <span class="fav-tag">{{ poem.season }} · {{ poem.solarTerm }}</span>
              <p class="fav-preview">{{ getPreview(poem.content) }}</p>
            </div>
            <button 
              class="fav-remove-btn" 
              @click.stop="removeFromFavorites(poem)"
              title="取消收藏"
            >
              ✕
            </button>
          </div>
        </div>
      </div>

      <!-- 收藏查看弹窗 -->
      <div v-if="showingFavorite" class="modal-overlay" @click="closeFavoriteModal">
        <div class="modal-card" @click.stop>
          <button class="modal-close" @click="closeFavoriteModal">✕</button>
          <div class="modal-header">
            <h2>{{ detailPoem.title }}</h2>
            <p class="modal-author">{{ detailPoem.author }}</p>
            <span class="modal-tag">{{ detailPoem.season }} · {{ detailPoem.solarTerm }}</span>
          </div>
          <div class="modal-content">
            <h4>诗词</h4>
            <div class="poem-text">{{ detailPoem.content }}</div>
            <h4>注释</h4>
            <p>{{ detailPoem.notes }}</p>
            <h4>赏析</h4>
            <p>{{ detailPoem.appreciation }}</p>
          </div>
          <div class="modal-actions">
            <button 
              class="modal-btn danger" 
              @click="removeDetailFavorite"
            >
              取消收藏
            </button>
            <button 
              class="modal-btn primary" 
              @click="goToPoemFromModal"
            >
              在主页面查看
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted, nextTick, watch } from 'vue'
import { poetryData } from './data/poetryData.js'

const LOCAL_STORAGE_KEY = 'seasonal_poetry_favorites'

// Fisher-Yates 洗牌算法
function shuffleArray(array) {
  const result = [...array]
  for (let i = result.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[result[i], result[j]] = [result[j], result[i]]
  }
  return result
}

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

function saveToStorage(key, value) {
  try {
    localStorage.setItem(key, JSON.stringify(value))
    return true
  } catch (e) {
    console.warn('Failed to save to localStorage:', e)
    return false
  }
}

export default {
  name: 'App',
  setup() {
    // 视图状态
    const currentView = ref('main') // 'main' | 'favorites'
    
    // 收藏页面状态
    const showingFavorite = ref(false)
    const detailPoem = ref({})
    const filterSeason = ref('')
    
    // 诗词数据状态
    const seasons = ['春', '夏', '秋', '冬']
    const currentSeason = ref('春')
    const currentSolarTerm = ref('立春')
    const isFlipped = ref(false)
    const isRefreshing = ref(false)
    
    // 去重机制：洗牌后的诗词列表和当前索引
    const shuffledPoems = ref([])
    const currentShuffleIndex = ref(-1)
    
    // 收藏数据
    const favoritePoems = ref(
      safeParseJson(localStorage.getItem(LOCAL_STORAGE_KEY), [])
    )
    
    // 节气映射
    const solarTerms = {
      '春': ['立春', '雨水', '惊蛰', '春分', '清明', '谷雨'],
      '夏': ['立夏', '小满', '芒种', '夏至', '小暑', '大暑'],
      '秋': ['立秋', '处暑', '白露', '秋分', '寒露', '霜降'],
      '冬': ['立冬', '小雪', '大雪', '冬至', '小寒', '大寒']
    }
    
    // Computed
    const currentSolarTerms = computed(() => {
      return solarTerms[currentSeason.value] || []
    })
    
    // 当前节气的原始诗词列表
    const currentTermPoems = computed(() => {
      return poetryData.filter(poem => 
        poem.season === currentSeason.value && 
        poem.solarTerm === currentSolarTerm.value
      )
    })
    
    const currentPoem = computed(() => {
      if (currentShuffleIndex.value < 0 || currentShuffleIndex.value >= shuffledPoems.value.length) {
        return {}
      }
      return shuffledPoems.value[currentShuffleIndex.value] || {}
    })
    
    const hasNext = computed(() => {
      return (
        shuffledPoems.value.length > 0 && 
        currentShuffleIndex.value < shuffledPoems.value.length - 1
      )
    })
    
    const progressPercent = computed(() => {
      if (shuffledPoems.value.length === 0) return 0
      return Math.round(((currentShuffleIndex.value + 1) / shuffledPoems.value.length) * 100)
    })
    
    const progressText = computed(() => {
      if (shuffledPoems.value.length === 0) return ''
      return `${currentShuffleIndex.value + 1} / ${shuffledPoems.value.length}`
    })
    
    const isFavorited = computed(() => {
      if (!currentPoem.value.title) return false
      const currentId = generatePoemId(currentPoem.value)
      return favoritePoems.value.some(poem => generatePoemId(poem) === currentId)
    })
    
    // 收藏页面过滤
    const filteredFavorites = computed(() => {
      if (!filterSeason.value) return favoritePoems.value
      return favoritePoems.value.filter(p => p.season === filterSeason.value)
    })
    
    // Functions
    function initShuffle() {
      if (currentTermPoems.value.length === 0) {
        shuffledPoems.value = []
        currentShuffleIndex.value = -1
        return
      }
      shuffledPoems.value = shuffleArray(currentTermPoems.value)
      currentShuffleIndex.value = 0
      isFlipped.value = false
    }
    
    function setSeason(season) {
      if (isRefreshing.value) return
      currentSeason.value = season
      currentSolarTerm.value = solarTerms[season]?.[0] || ''
    }
    
    function setSolarTerm(term) {
      if (isRefreshing.value) return
      currentSolarTerm.value = term
    }
    
    function nextPoem() {
      if (isRefreshing.value) return
      
      isRefreshing.value = true
      
      // 如果已经是最后一首，重新洗牌
      if (currentShuffleIndex.value >= shuffledPoems.value.length - 1) {
        initShuffle()
      } else {
        currentShuffleIndex.value++
        isFlipped.value = false
      }
      
      setTimeout(() => {
        isRefreshing.value = false
      }, 200)
    }
    
    function toggleFlip() {
      if (!currentPoem.value.title) return
      isFlipped.value = !isFlipped.value
    }
    
    function toggleFavorite() {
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
      
      saveToStorage(LOCAL_STORAGE_KEY, favoritePoems.value)
    }
    
    // 收藏页面函数
    function viewFavoritePoem(poem) {
      detailPoem.value = { ...poem }
      showingFavorite.value = true
    }
    
    function closeFavoriteModal() {
      showingFavorite.value = false
      detailPoem.value = {}
    }
    
    function removeFromFavorites(poem) {
      const poemId = generatePoemId(poem)
      favoritePoems.value = favoritePoems.value.filter(
        p => generatePoemId(p) !== poemId
      )
      saveToStorage(LOCAL_STORAGE_KEY, favoritePoems.value)
    }
    
    function removeDetailFavorite() {
      removeFromFavorites(detailPoem.value)
      closeFavoriteModal()
    }
    
    function goToPoemFromModal() {
      currentSeason.value = detailPoem.value.season
      currentSolarTerm.value = detailPoem.value.solarTerm
      // 等待 computed 更新后，将当前诗词放到洗牌列表的开头
      nextTick(() => {
        // 重新洗牌并将目标诗词放到当前位置
        const targetId = generatePoemId(detailPoem.value)
        const poems = currentTermPoems.value
        const targetIndex = poems.findIndex(p => generatePoemId(p) === targetId)
        
        if (targetIndex >= 0) {
          // 将目标诗词放到第一位
          const newList = [...poems]
          const [target] = newList.splice(targetIndex, 1)
          const others = shuffleArray(newList)
          shuffledPoems.value = [target, ...others]
          currentShuffleIndex.value = 0
          isFlipped.value = false
        }
      })
      closeFavoriteModal()
      currentView.value = 'main'
    }
    
    function getPreview(text = '') {
      const firstLine = text.split('\n')[0] || ''
      return firstLine.length > 20 ? firstLine.slice(0, 20) + '...' : firstLine
    }
    
    function applyFilter() {
      // 过滤由 computed 自动处理
    }
    
    // Watch
    watch([currentSeason, currentSolarTerm], () => {
      nextTick(() => {
        initShuffle()
      })
    })
    
    // Mount
    onMounted(() => {
      initShuffle()
    })
    
    return {
      // 视图
      currentView,
      
      // 诗词
      seasons,
      currentSeason,
      currentSolarTerm,
      currentSolarTerms,
      currentPoem,
      isFlipped,
      isRefreshing,
      hasNext,
      shuffledPoems,
      progressPercent,
      progressText,
      
      // 收藏
      favoritePoems,
      isFavorited,
      showingFavorite,
      detailPoem,
      filterSeason,
      filteredFavorites,
      
      // 函数
      setSeason,
      setSolarTerm,
      nextPoem,
      toggleFlip,
      toggleFavorite,
      generatePoemId,
      
      // 收藏页面
      viewFavoritePoem,
      closeFavoriteModal,
      removeFromFavorites,
      removeDetailFavorite,
      goToPoemFromModal,
      getPreview,
      applyFilter
    }
  }
}
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.app {
  max-width: 800px;
  margin: 0 auto;
  font-family: 'Microsoft YaHei', 'PingFang SC', -apple-system, BlinkMacSystemFont, sans-serif;
  background-color: #f9f3e9;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* 顶部导航 */
.app-header {
  background-color: #fff;
  border-bottom: 1px solid rgba(212, 184, 150, 0.3);
  padding: 16px 20px;
  position: sticky;
  top: 0;
  z-index: 100;
}

.app-header h1 {
  text-align: center;
  color: #8a6d3b;
  margin: 0 0 12px;
  font-size: 22px;
  font-weight: 500;
  letter-spacing: 2px;
}

.nav-tabs {
  display: flex;
  justify-content: center;
  gap: 8px;
}

.nav-tab {
  position: relative;
  padding: 8px 24px;
  border: 1px solid #d4b896;
  background-color: #fff;
  color: #8a6d3b;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.25s ease;
  font-size: 14px;
}

.nav-tab:hover {
  background-color: #f5f0e6;
}

.nav-tab.active {
  background-color: #8a6d3b;
  color: #fff;
  border-color: #8a6d3b;
}

.badge {
  position: absolute;
  top: -4px;
  right: -4px;
  background-color: #e74c3c;
  color: #fff;
  font-size: 11px;
  min-width: 18px;
  height: 18px;
  border-radius: 9px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0 5px;
}

/* 主视图 */
.main-view {
  flex: 1;
  padding: 20px;
}

/* 季节选择 */
.season-selector {
  display: flex;
  justify-content: center;
  margin-bottom: 12px;
  gap: 8px;
  flex-wrap: wrap;
}

.season-selector button {
  padding: 8px 20px;
  border: 1px solid #d4b896;
  background-color: #fff;
  color: #8a6d3b;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.25s ease;
  font-size: 14px;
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
  opacity: 0.5;
  cursor: not-allowed;
}

/* 节气选择 */
.solar-term-selector {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 6px;
  margin-bottom: 16px;
}

.solar-term-selector button {
  padding: 6px 14px;
  border: 1px solid #d4b896;
  background-color: #fff;
  color: #8a6d3b;
  border-radius: 14px;
  cursor: pointer;
  transition: all 0.25s ease;
  font-size: 13px;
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
  opacity: 0.5;
  cursor: not-allowed;
}

/* 进度条 */
.progress-bar {
  position: relative;
  height: 4px;
  background-color: rgba(212, 184, 150, 0.3);
  border-radius: 2px;
  margin: 0 auto 20px;
  max-width: 500px;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #8a6d3b, #a67c52);
  border-radius: 2px;
  transition: width 0.3s ease;
}

.progress-text {
  position: absolute;
  right: 0;
  top: 8px;
  font-size: 11px;
  color: #a67c52;
}

/* 卡片容器 */
.card-container {
  display: flex;
  justify-content: center;
  margin-bottom: 24px;
  -webkit-perspective: 1200px;
  perspective: 1200px;
}

.card {
  width: 100%;
  max-width: 500px;
  aspect-ratio: 5 / 4;
  min-height: 280px;
  position: relative;
  -webkit-transform-style: preserve-3d;
  transform-style: preserve-3d;
  -webkit-transition: -webkit-transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
  transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
  cursor: pointer;
  box-shadow: 0 4px 24px rgba(138, 109, 59, 0.12);
  border-radius: 16px;
  will-change: transform;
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
  padding: 28px 24px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  background-color: #fff;
  border: 1px solid rgba(212, 184, 150, 0.5);
  border-radius: 16px;
  overflow: hidden;
}

.card-front::before, .card-back::before {
  content: '';
  position: absolute;
  top: 12px;
  left: 12px;
  right: 12px;
  bottom: 12px;
  border: 1px solid rgba(212, 184, 150, 0.25);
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
  margin: 0 0 8px;
  text-align: center;
  font-size: 22px;
  font-weight: 500;
}

.author {
  text-align: center;
  color: #a67c52;
  margin: 0 0 20px;
  font-size: 14px;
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
  font-size: 15px;
  letter-spacing: 0.5px;
  padding: 0 8px;
  overflow-y: auto;
}

.card-back h3 {
  color: #8a6d3b;
  margin: 0 0 8px;
  font-size: 15px;
  font-weight: 500;
}

.card-back p {
  color: #5a5a5a;
  line-height: 1.7;
  margin: 0 0 14px;
  font-size: 13px;
  overflow-y: auto;
}

/* 骨架屏 */
.loading-placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 0 10px;
}

.skeleton-line {
  height: 18px;
  background: linear-gradient(90deg, #f0e8dc 25%, #f5f0e6 50%, #f0e8dc 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
  border-radius: 4px;
  margin-bottom: 10px;
}

.skeleton-title {
  width: 60%;
  height: 26px;
  margin: 0 auto 8px;
}

.skeleton-author {
  width: 30%;
  height: 14px;
  margin: 0 auto 20px;
}

.skeleton-block {
  flex: 1;
  min-height: 60px;
  background: linear-gradient(90deg, #f0e8dc 25%, #f5f0e6 50%, #f0e8dc 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
  border-radius: 8px;
}

@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

/* 操作按钮 */
.actions {
  display: flex;
  justify-content: center;
  gap: 16px;
  margin-bottom: 16px;
}

.actions button {
  padding: 12px 28px;
  border: none;
  border-radius: 24px;
  cursor: pointer;
  transition: all 0.25s ease;
  font-size: 15px;
  font-weight: 500;
  min-width: 130px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
}

.actions button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.refresh-btn {
  background: linear-gradient(135deg, #8a6d3b 0%, #a67c52 100%);
  color: #fff;
  box-shadow: 0 3px 12px rgba(138, 109, 59, 0.25);
}

.refresh-btn:hover:not(:disabled) {
  transform: translateY(-1px);
  box-shadow: 0 4px 16px rgba(138, 109, 59, 0.35);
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

.heart {
  font-size: 16px;
}

/* 收藏页面 */
.favorites-view {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.empty-state {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
  text-align: center;
}

.empty-icon {
  font-size: 64px;
  margin-bottom: 20px;
  opacity: 0.5;
}

.empty-state h3 {
  color: #8a6d3b;
  margin: 0 0 10px;
  font-size: 18px;
}

.empty-state p {
  color: #a67c52;
  margin: 0 0 24px;
  font-size: 14px;
  max-width: 280px;
}

.go-main-btn {
  padding: 10px 28px;
  background: linear-gradient(135deg, #8a6d3b 0%, #a67c52 100%);
  color: #fff;
  border: none;
  border-radius: 20px;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.25s ease;
}

.go-main-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(138, 109, 59, 0.3);
}

/* 收藏列表 */
.favorites-list {
  flex: 1;
  padding: 16px 20px;
}

.filter-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.total {
  font-size: 14px;
  color: #8a6d3b;
}

.filter-select {
  padding: 6px 12px;
  border: 1px solid #d4b896;
  border-radius: 14px;
  background-color: #fff;
  color: #8a6d3b;
  font-size: 13px;
  outline: none;
  cursor: pointer;
}

.favorites-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
  gap: 12px;
}

.favorite-card {
  background: linear-gradient(135deg, #fff 0%, #faf6f0 100%);
  border: 1px solid rgba(212, 184, 150, 0.5);
  border-radius: 12px;
  padding: 14px;
  cursor: pointer;
  transition: all 0.25s ease;
  position: relative;
  min-height: 100px;
}

.favorite-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 16px rgba(138, 109, 59, 0.15);
}

.card-body {
  padding-right: 20px;
}

.favorite-card h3 {
  color: #8a6d3b;
  margin: 0 0 4px;
  font-size: 15px;
  font-weight: 500;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.fav-author {
  color: #a67c52;
  font-size: 12px;
  margin: 0 0 6px;
}

.fav-tag {
  display: inline-block;
  padding: 2px 8px;
  background-color: rgba(212, 184, 150, 0.2);
  color: #8a6d3b;
  font-size: 11px;
  border-radius: 10px;
  margin-bottom: 6px;
}

.fav-preview {
  color: #666;
  font-size: 12px;
  margin: 0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.fav-remove-btn {
  position: absolute;
  top: 8px;
  right: 8px;
  background-color: #f5f0e6;
  color: #8a6d3b;
  border: none;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  font-size: 11px;
  cursor: pointer;
  transition: all 0.25s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0.7;
}

.fav-remove-btn:hover {
  background-color: #e74c3c;
  color: #fff;
  opacity: 1;
}

/* 弹窗 */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.4);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 20px;
  animation: fadeIn 0.2s ease;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.modal-card {
  background-color: #fff;
  border-radius: 16px;
  max-width: 500px;
  width: 100%;
  max-height: 85vh;
  overflow-y: auto;
  position: relative;
  animation: slideUp 0.3s ease;
}

@keyframes slideUp {
  from {
    transform: translateY(20px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.modal-close {
  position: absolute;
  top: 12px;
  right: 12px;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  border: none;
  background-color: #f5f0e6;
  color: #8a6d3b;
  font-size: 14px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s ease;
  z-index: 10;
}

.modal-close:hover {
  background-color: #8a6d3b;
  color: #fff;
}

.modal-header {
  padding: 24px 24px 16px;
  text-align: center;
  border-bottom: 1px solid rgba(212, 184, 150, 0.2);
}

.modal-header h2 {
  color: #8a6d3b;
  margin: 0 0 8px;
  font-size: 22px;
}

.modal-author {
  color: #a67c52;
  margin: 0 0 8px;
  font-size: 14px;
}

.modal-tag {
  display: inline-block;
  padding: 4px 12px;
  background-color: rgba(212, 184, 150, 0.2);
  color: #8a6d3b;
  font-size: 12px;
  border-radius: 12px;
}

.modal-content {
  padding: 20px 24px;
}

.modal-content h4 {
  color: #8a6d3b;
  margin: 0 0 8px;
  font-size: 14px;
}

.poem-text {
  white-space: pre-wrap;
  line-height: 2;
  color: #4a4a4a;
  text-align: center;
  margin: 0 0 20px;
  font-size: 15px;
  padding: 12px 8px;
  background-color: #faf6f0;
  border-radius: 8px;
}

.modal-content p {
  color: #5a5a5a;
  line-height: 1.7;
  margin: 0 0 20px;
  font-size: 14px;
}

.modal-actions {
  display: flex;
  padding: 16px 24px 24px;
  gap: 12px;
}

.modal-btn {
  flex: 1;
  padding: 12px;
  border: none;
  border-radius: 20px;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.25s ease;
}

.modal-btn.danger {
  background-color: #fef2f2;
  color: #e74c3c;
  border: 1px solid #fee2e2;
}

.modal-btn.danger:hover {
  background-color: #fee2e2;
}

.modal-btn.primary {
  background: linear-gradient(135deg, #8a6d3b 0%, #a67c52 100%);
  color: #fff;
}

.modal-btn.primary:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(138, 109, 59, 0.3);
}

/* 响应式 */
@media (max-width: 600px) {
  .app-header {
    padding: 12px 16px;
  }

  .app-header h1 {
    font-size: 19px;
    margin-bottom: 10px;
  }

  .nav-tab {
    padding: 7px 18px;
    font-size: 13px;
  }

  .main-view {
    padding: 16px;
  }

  .season-selector button {
    padding: 7px 16px;
    font-size: 13px;
  }

  .solar-term-selector button {
    padding: 5px 12px;
    font-size: 12px;
  }

  .card {
    aspect-ratio: 4 / 5;
    min-height: 260px;
  }

  .card-front, .card-back {
    padding: 20px 16px;
  }

  .card-front h2 {
    font-size: 19px;
  }

  .author {
    font-size: 13px;
  }

  .content {
    font-size: 14px;
  }

  .actions {
    flex-direction: column;
    align-items: center;
    gap: 12px;
  }

  .actions button {
    width: 100%;
    max-width: 260px;
    padding: 11px 24px;
  }

  .favorites-grid {
    grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
    gap: 10px;
  }

  .favorite-card {
    padding: 12px;
  }

  .favorite-card h3 {
    font-size: 14px;
  }

  .modal-card {
    max-height: 90vh;
  }

  .modal-header {
    padding: 20px 20px 14px;
  }

  .modal-content {
    padding: 16px 20px;
  }

  .modal-actions {
    padding: 12px 20px 20px;
    flex-direction: column;
  }
}

@media (max-width: 400px) {
  .app-header h1 {
    font-size: 17px;
  }

  .nav-tab {
    padding: 6px 16px;
    font-size: 12px;
  }

  .season-selector {
    gap: 6px;
  }

  .season-selector button {
    padding: 6px 14px;
    font-size: 12px;
  }

  .solar-term-selector {
    gap: 5px;
  }

  .solar-term-selector button {
    padding: 4px 10px;
    font-size: 11px;
  }

  .card {
    aspect-ratio: 3 / 4;
    min-height: 240px;
  }

  .card-front, .card-back {
    padding: 16px 12px;
  }

  .card-front h2 {
    font-size: 17px;
  }

  .content {
    font-size: 13px;
  }

  .favorites-grid {
    grid-template-columns: 1fr;
  }

  .favorite-card {
    min-height: auto;
  }
}

@supports not (aspect-ratio: 1 / 1) {
  .card {
    height: 380px;
  }
  
  @media (max-width: 600px) {
    .card {
      height: 340px;
    }
  }
  
  @media (max-width: 400px) {
    .card {
      height: 300px;
    }
  }
}
</style>