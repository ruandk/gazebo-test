<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { SceneManager } from 'gzweb'

// SceneManager 实例
let sceneMgr = null

// 响应式状态
const connectionStatus = ref('disconnected')
const wsUrl = ref('ws://localhost:9002')
const authKey = ref('')
const models = ref([])
const following = ref(false)
const fullscreen = ref(false)

// DOM 引用
const containerRef = ref(null)
const fullscreenRef = ref(null)

// 连接到仿真
const connect = () => {
  sceneMgr = new SceneManager({
    websocketUrl: wsUrl.value,
    websocketKey: authKey.value,
  })
  connectionStatus.value = 'connected'
}

// 断开连接
const disconnect = () => {
  if (sceneMgr) {
    sceneMgr.disconnect()
    sceneMgr = null
  }
  connectionStatus.value = 'disconnected'
  models.value = []
  following.value = false
}

// 选择模型
const select = (model) => {
  if (sceneMgr) {
    sceneMgr.select(model.gz3dName)
  }
}

// 移动到模型
const moveTo = (model) => {
  if (sceneMgr) {
    sceneMgr.moveTo(model.gz3dName)
  }
}

// 跟随模型
const follow = (model) => {
  if (sceneMgr) {
    if (model !== undefined && model !== null) {
      following.value = true
      sceneMgr.follow(model.gz3dName)
    } else {
      following.value = false
      sceneMgr.follow(null)
    }
  }
}

// 切换全屏
const toggleFullscreen = () => {
  const elem = fullscreenRef.value
  
  if (!fullscreen.value) {
    if (elem.requestFullscreen) {
      elem.requestFullscreen()
    } else if (elem.msRequestFullscreen) {
      elem.msRequestFullscreen()
    } else if (elem.mozRequestFullScreen) {
      elem.mozRequestFullScreen()
    } else if (elem.webkitRequestFullscreen) {
      elem.webkitRequestFullscreen()
    }
  } else {
    if (document.exitFullscreen) {
      document.exitFullscreen()
    } else if (document.msExitFullscreen) {
      document.msExitFullscreen()
    } else if (document.mozCancelFullScreen) {
      document.mozCancelFullScreen()
    } else if (document.webkitExitFullscreen) {
      document.webkitExitFullscreen()
    }
  }
  fullscreen.value = !fullscreen.value
}

// 调整大小
const resize = () => {
  if (sceneMgr) {
    sceneMgr.resize()
  }
}

// 重置视角
const resetView = () => {
  if (sceneMgr) {
    sceneMgr.resetView()
  }
}

// 截图
const snapshot = () => {
  if (sceneMgr) {
    sceneMgr.snapshot()
  }
}

// 键盘事件处理
const handleKeydown = (event) => {
  if (event.key === 'Escape' || event.code === 'Escape') {
    if (sceneMgr && following.value) {
      sceneMgr.follow(null)
      following.value = false
    }
  }
}

// 窗口大小变化处理
const handleResize = () => {
  resize()
}

// 全屏变化处理
const handleFullscreenChange = () => {
  fullscreen.value = !!document.fullscreenElement
}

onMounted(() => {
  window.addEventListener('resize', handleResize)
  window.addEventListener('keydown', handleKeydown)
  document.addEventListener('fullscreenchange', handleFullscreenChange)
})

onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
  window.removeEventListener('keydown', handleKeydown)
  document.removeEventListener('fullscreenchange', handleFullscreenChange)
  disconnect()
})
</script>

<template>
  <div class="gzweb-container">
    <!-- 控制面板 -->
    <div class="control-panel">
      <h2>Gzweb Vue3 Demo</h2>
      
      <!-- 连接状态 -->
      <div class="status" :class="{ connected: connectionStatus === 'connected' }">
        状态: {{ connectionStatus === 'connected' ? '已连接' : '未连接' }}
      </div>
      
      <!-- WebSocket 配置 -->
      <div class="config-section">
        <label>WebSocket URL:</label>
        <input 
          v-model="wsUrl" 
          type="text" 
          :disabled="connectionStatus === 'connected'"
          placeholder="ws://localhost:9002"
        />
      </div>
      
      <div class="config-section">
        <label>Auth Key (可选):</label>
        <input 
          v-model="authKey" 
          type="text" 
          :disabled="connectionStatus === 'connected'"
          placeholder="授权密钥"
        />
      </div>
      
      <!-- 连接按钮 -->
      <div class="button-group">
        <button 
          @click="connect" 
          :disabled="connectionStatus === 'connected'"
          class="btn btn-primary"
        >
          连接
        </button>
        <button 
          @click="disconnect" 
          :disabled="connectionStatus !== 'connected'"
          class="btn btn-danger"
        >
          断开
        </button>
      </div>
      
      <!-- 视图控制 -->
      <div class="button-group">
        <button 
          @click="resetView" 
          :disabled="connectionStatus !== 'connected'"
          class="btn btn-secondary"
        >
          重置视角
        </button>
        <button 
          @click="snapshot" 
          :disabled="connectionStatus !== 'connected'"
          class="btn btn-info"
        >
          截图
        </button>
      </div>
      
      <div class="button-group">
        <button 
          @click="toggleFullscreen" 
          :disabled="connectionStatus !== 'connected'"
          class="btn btn-success"
        >
          {{ fullscreen ? '退出全屏' : '全屏' }}
        </button>
      </div>
      
      <!-- 模型列表 -->
      <div class="model-list" v-if="models.length > 0">
        <h3>模型列表</h3>
        <ul>
          <li v-for="model in models" :key="model.gz3dName">
            <span>{{ model.name || model.gz3dName }}</span>
            <div class="model-actions">
              <button @click="select(model)" class="btn-small">选择</button>
              <button @click="moveTo(model)" class="btn-small">定位</button>
              <button @click="follow(model)" class="btn-small">
                {{ following ? '取消跟随' : '跟随' }}
              </button>
            </div>
          </li>
        </ul>
      </div>
    </div>
    
    <!-- 3D 渲染容器 -->
    <div ref="fullscreenRef" class="render-wrapper">
      <div ref="containerRef" class="render-container" id="gz-scene"></div>
    </div>
  </div>
</template>

<style scoped>
.gzweb-container {
  width: 100vw;
  height: 100vh;
  display: flex;
  position: relative;
}

.control-panel {
  position: absolute;
  top: 20px;
  left: 20px;
  background: rgba(255, 255, 255, 0.95);
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  z-index: 100;
  min-width: 260px;
  max-height: calc(100vh - 40px);
  overflow-y: auto;
}

.control-panel h2 {
  margin: 0 0 15px 0;
  color: #333;
  font-size: 1.4em;
  border-bottom: 2px solid #42b883;
  padding-bottom: 10px;
}

.status {
  padding: 10px;
  margin-bottom: 15px;
  border-radius: 5px;
  background: #f0f0f0;
  color: #666;
  font-weight: 500;
  text-align: center;
}

.status.connected {
  background: #e8f5e9;
  color: #2e7d32;
}

.config-section {
  margin-bottom: 12px;
}

.config-section label {
  display: block;
  margin-bottom: 5px;
  font-size: 0.85em;
  color: #555;
  font-weight: 500;
}

.config-section input {
  width: 100%;
  padding: 8px 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 0.9em;
  box-sizing: border-box;
}

.config-section input:focus {
  outline: none;
  border-color: #42b883;
}

.config-section input:disabled {
  background: #f5f5f5;
  cursor: not-allowed;
}

.button-group {
  display: flex;
  gap: 10px;
  margin-bottom: 10px;
}

.btn {
  flex: 1;
  padding: 10px 15px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-weight: 500;
  transition: all 0.2s;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-primary {
  background: #42b883;
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background: #369970;
}

.btn-danger {
  background: #e74c3c;
  color: white;
}

.btn-danger:hover:not(:disabled) {
  background: #c0392b;
}

.btn-secondary {
  background: #3498db;
  color: white;
}

.btn-secondary:hover:not(:disabled) {
  background: #2980b9;
}

.btn-info {
  background: #9b59b6;
  color: white;
}

.btn-info:hover:not(:disabled) {
  background: #8e44ad;
}

.btn-success {
  background: #27ae60;
  color: white;
}

.btn-success:hover:not(:disabled) {
  background: #1e8449;
}

.model-list {
  margin-top: 15px;
  padding-top: 15px;
  border-top: 1px solid #eee;
}

.model-list h3 {
  margin: 0 0 10px 0;
  font-size: 0.95em;
  color: #555;
}

.model-list ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.model-list li {
  padding: 8px 0;
  border-bottom: 1px solid #f0f0f0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
}

.model-list li:last-child {
  border-bottom: none;
}

.model-list span {
  font-size: 0.85em;
  color: #333;
}

.model-actions {
  display: flex;
  gap: 5px;
}

.btn-small {
  padding: 4px 8px;
  font-size: 0.75em;
  border: none;
  border-radius: 3px;
  cursor: pointer;
  background: #42b883;
  color: white;
  transition: background 0.2s;
}

.btn-small:hover {
  background: #369970;
}

.info {
  margin-top: 15px;
  padding-top: 15px;
  border-top: 1px solid #eee;
}

.info h3 {
  margin: 0 0 10px 0;
  font-size: 0.95em;
  color: #555;
}

.info ul {
  margin: 0;
  padding-left: 20px;
  color: #666;
  font-size: 0.85em;
  line-height: 1.6;
}

.render-wrapper {
  flex: 1;
  background: #1a1a2e;
}

.render-container {
  width: 100%;
  height: 100%;
}

.render-wrapper:-webkit-full-screen,
.render-wrapper:-moz-full-screen,
.render-wrapper:-ms-full-screen,
.render-wrapper:fullscreen {
  width: 100vw;
  height: 100vh;
}
</style>