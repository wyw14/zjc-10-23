<template>
  <div class="card">
    <div class="favorites-header">
      <h3>❤️ 我的收藏</h3>
      <div class="search-box">
        <input
          type="text"
          v-model="searchKeyword"
          class="search-input"
          placeholder="搜索问题或回答..."
          @input="handleSearch"
        />
        <span class="search-icon">🔍</span>
      </div>
    </div>

    <div v-if="loading" class="empty-note">加载中...</div>

    <div v-else-if="favorites.length === 0" class="empty-note">
      {{ searchKeyword ? '没有找到匹配的收藏内容' : '还没有收藏任何回答哦~' }}
    </div>

    <div v-else class="favorites-list">
      <div
        v-for="item in favorites"
        :key="item.date"
        class="favorite-item"
      >
        <div class="favorite-item-header">
          <span class="favorite-date">📅 {{ formatDate(item.date) }}</span>
          <button
            class="unfavorite-btn"
            @click="removeFavorite(item.date)"
          >
            💔 取消收藏
          </button>
        </div>
        <p class="favorite-question">❓ {{ item.question }}</p>
        <div class="favorite-answer">
          <p>{{ item.answer }}</p>
        </div>
        <div class="favorite-meta">
          <span>收藏于 {{ formatFavoritedTime(item.favoritedAt) }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'

const props = defineProps({
  refreshTrigger: Number
})

const emit = defineEmits(['toast'])

const favorites = ref([])
const loading = ref(false)
const searchKeyword = ref('')

let allFavorites = []

async function loadFavorites() {
  loading.value = true
  try {
    const url = searchKeyword.value.trim()
      ? `/api/favorites?keyword=${encodeURIComponent(searchKeyword.value.trim())}`
      : '/api/favorites'
    const res = await fetch(url)
    const json = await res.json()
    if (json.success) {
      favorites.value = json.data
      if (!searchKeyword.value.trim()) {
        allFavorites = [...json.data]
      }
    }
  } catch (e) {
    emit('toast', { message: '加载收藏失败', isError: true })
  } finally {
    loading.value = false
  }
}

function handleSearch() {
  loadFavorites()
}

async function removeFavorite(date) {
  if (!confirm('确定要取消收藏吗？')) return
  try {
    const res = await fetch(`/api/favorites/${date}`, {
      method: 'DELETE'
    })
    const json = await res.json()
    if (json.success) {
      emit('toast', { message: '已取消收藏' })
      loadFavorites()
    } else {
      emit('toast', { message: json.message || '操作失败', isError: true })
    }
  } catch (e) {
    emit('toast', { message: '网络错误', isError: true })
  }
}

function formatDate(dateStr) {
  if (!dateStr) return ''
  const d = new Date(dateStr)
  const weekdays = ['周日', '周一', '周二', '周三', '周四', '周五', '周六']
  return `${d.getFullYear()}年${d.getMonth() + 1}月${d.getDate()}日 ${weekdays[d.getDay()]}`
}

function formatFavoritedTime(timeStr) {
  if (!timeStr) return ''
  const d = new Date(timeStr)
  return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')} ${String(d.getHours()).padStart(2, '0')}:${String(d.getMinutes()).padStart(2, '0')}`
}

onMounted(() => {
  loadFavorites()
})
</script>

<style scoped>
.favorites-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 25px;
  flex-wrap: wrap;
  gap: 15px;
}

.favorites-header h3 {
  font-size: 1.4rem;
  color: #2d3748;
  font-weight: 700;
}

.search-box {
  position: relative;
  flex: 1;
  max-width: 300px;
}

.search-input {
  width: 100%;
  padding: 10px 40px 10px 15px;
  border: 2px solid #e2e8f0;
  border-radius: 10px;
  font-size: 0.95rem;
  font-family: inherit;
  transition: border-color 0.3s ease, box-shadow 0.3s ease;
}

.search-input:focus {
  outline: none;
  border-color: #764ba2;
  box-shadow: 0 0 0 3px rgba(118, 75, 162, 0.1);
}

.search-icon {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 1rem;
}

.favorites-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.favorite-item {
  padding: 20px;
  background: #f8f9fa;
  border-radius: 12px;
  border-left: 4px solid #e53e3e;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.favorite-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.favorite-item-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  flex-wrap: wrap;
  gap: 10px;
}

.favorite-date {
  font-size: 0.9rem;
  font-weight: 600;
  color: #764ba2;
}

.unfavorite-btn {
  padding: 6px 14px;
  border: none;
  border-radius: 8px;
  background: #fed7d7;
  color: #c53030;
  font-size: 0.85rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.unfavorite-btn:hover {
  background: #feb2b2;
  transform: translateY(-1px);
}

.favorite-question {
  font-weight: 600;
  color: #2d3748;
  margin-bottom: 10px;
  line-height: 1.6;
  font-size: 1.05rem;
}

.favorite-answer {
  background: white;
  padding: 12px 15px;
  border-radius: 8px;
  margin-bottom: 10px;
}

.favorite-answer p {
  color: #4a5568;
  line-height: 1.8;
  white-space: pre-wrap;
  font-size: 0.95rem;
}

.favorite-meta {
  font-size: 0.8rem;
  color: #a0aec0;
  text-align: right;
}
</style>
