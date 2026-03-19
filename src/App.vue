<script setup lang="ts">
import { ref, computed } from 'vue'

const containerRef = ref<HTMLElement | null>(null)
const scrollTop = ref(0)

const onScroll = () => {
  if (containerRef.value) {
    scrollTop.value = containerRef.value.scrollTop
  }
}

// 滑动到 100px 开始渐变，150px 满背景色
const navBgOpacity = computed(() => {
  if (scrollTop.value < 100) return 0
  if (scrollTop.value > 150) return 1
  return (scrollTop.value - 100) / 50
})

// 头像动画：scrollTop 120-180 之间浮现
const avatarProgress = computed(() => {
  if (scrollTop.value < 120) return 0
  if (scrollTop.value > 180) return 1
  return (scrollTop.value - 120) / 60
})

const avatarOpacity = computed(() => avatarProgress.value)
// 头像从下往上浮动 20px
const avatarTranslateY = computed(() => (1 - avatarProgress.value) * 20)
</script>

<template>
  <div class="mobile-container" ref="containerRef" @scroll="onScroll">
    <!-- 吸顶导航区 -->
    <div class="sticky-nav">
      <div class="nav-bar-inner" :style="{ backgroundColor: `rgba(18,18,18,${navBgOpacity})` }">
        <div class="icon-back">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M15 18L9 12L15 6" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </div>
        
        <div class="nav-avatar-wrapper" :style="{ opacity: avatarOpacity, transform: `translateY(${avatarTranslateY}px)` }">
          <img src="./assets/avatar.png" alt="Avatar" class="nav-avatar">
        </div>

        <div class="icon-more">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <circle cx="5" cy="12" r="1.5" fill="white"/>
            <circle cx="12" cy="12" r="1.5" fill="white"/>
            <circle cx="19" cy="12" r="1.5" fill="white"/>
          </svg>
        </div>
      </div>
    </div>

    <!-- 主页背景与人物信息区域 -->
    <div class="profile-header">
      <!-- 顶部掩码，防止背景太亮导致文字看不清 -->
      <div class="header-overlay"></div>
      
      <!-- 原先的导航栏变为纯占位 -->
      <div class="nav-bar-placeholder" style="height: 32px; margin-bottom: 30px;"></div>

      <!-- 用户基础信息区 -->
      <div class="user-info-section">
        <div class="avatar-wrapper">
          <!-- 由于使用了 Vite，资源可以使用相对路径自动解析 -->
          <img src="./assets/avatar.png" alt="User Avatar" class="avatar-image">
        </div>
        
        <div class="user-text-info">
          <h1 class="user-name">陈溥江</h1>
          <p class="user-id">小红书号：974073609</p>
          <p class="user-ip">
            IP属地：海南
            <span class="info-icon">
              <!-- 用简单的圆圈包裹叹号代替 -->
              <svg width="12" height="12" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                <circle cx="12" cy="12" r="10" stroke="white" stroke-width="2" stroke-opacity="0.6"/>
                <path d="M12 8V12" stroke="white" stroke-width="2" stroke-opacity="0.6" stroke-linecap="round"/>
                <circle cx="12" cy="16" r="1" fill="white" fill-opacity="0.6"/>
              </svg>
            </span>
          </p>
        </div>
      </div>

      <!-- 用户简介 -->
      <div class="user-bio">
        <p>愿每一个人走向更广阔的世界</p>
        <p>📬 chenpujiang03@163.com</p>
      </div>

      <!-- 个人标签 -->
      <div class="user-tags">
        <span class="tag gender-tag">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" style="margin-right:2px; vertical-align:middle;">
            <circle cx="10" cy="14" r="5" stroke="#3b82f6" stroke-width="2"/>
            <path d="M13.5 10.5L18 6M18 6H14.5M18 6V9.5" stroke="#3b82f6" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
          双鱼座
        </span>
        <span class="tag">广东深圳</span>
        <span class="tag">香港科技大学</span>
      </div>

      <!-- 关注粉丝数据与操作按钮 -->
      <div class="user-stats-actions">
        <div class="stats-group">
          <div class="stat-item">
            <span class="stat-num">311</span>
            <span class="stat-label">关注</span>
          </div>
          <div class="stat-item">
            <span class="stat-num">86.2万</span>
            <span class="stat-label">粉丝</span>
          </div>
          <div class="stat-item">
            <span class="stat-num">413.5万</span>
            <span class="stat-label">获赞与收藏</span>
          </div>
        </div>
        
        <div class="action-buttons">
          <button class="btn btn-follow">关注</button>
          <button class="btn btn-message">私信</button>
        </div>
      </div>

      <!-- 动态/精选故事区 -->
      <div class="story-highlights">
        <div class="story-item">
          <div class="story-ring">
            <div class="story-img bg-gray"></div>
          </div>
          <span class="story-title">Fans浮力...</span>
        </div>
        <div class="story-item">
          <div class="story-ring">
            <div class="story-img bg-gray"></div>
          </div>
          <span class="story-title">Ta的瞬间</span>
        </div>
        <div class="story-item">
          <div class="story-ring">
            <div class="story-img bg-gray"></div>
          </div>
          <span class="story-title">我的综艺...</span>
        </div>
      </div>
    </div>

    <!-- 底部内容盖板（伪装成列表容器） -->
    <div class="bottom-sheet">
      <div class="tab-bar">
        <div class="tab active">笔记</div>
        <div class="tab">收藏</div>
        <div class="tab-search">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
             <circle cx="11" cy="11" r="7" stroke="#999" stroke-width="2"/>
             <path d="M20 20L16 16" stroke="#999" stroke-width="2" stroke-linecap="round"/>
          </svg>
        </div>
      </div>
      <div class="content-placeholder">
        <!-- 占位空间 -->
      </div>
    </div>
  </div>
</template>

<style scoped>
.mobile-container {
  width: 100%;
  max-width: 390px;
  height: 844px; /* iPhone 13 Pro height */
  background-color: #000;
  position: relative;
  overflow-y: auto;
  overflow-x: hidden;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}

.mobile-container::-webkit-scrollbar {
  display: none;
}

.profile-header {
  position: relative;
  height: 520px;
  /* 使用背景图并设置尺寸，靠右上一些对齐以模拟原图的视角 */
  background: url('./assets/bg.png') no-repeat center top / cover;
  color: #fff;
  padding: 40px 16px 20px;
  display: flex;
  flex-direction: column;
}

.header-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  /* 添加上下渐变以确保暗底使得文字可见，同时上方让导航栏看得清 */
  background: linear-gradient(
    to bottom, 
    rgba(0,0,0,0.3) 0%, 
    rgba(0,0,0,0.1) 40%, 
    rgba(0,0,0,0.6) 70%, 
    rgba(0,0,0,0.85) 100%
  );
  z-index: 1;
}

.profile-header > * {
  z-index: 2; /* 所有内容元素需悬浮于蒙版之上 */
}

.sticky-nav {
  position: sticky;
  top: 0;
  z-index: 100;
  height: 0;
  overflow: visible;
}

.nav-bar-inner {
  height: 72px; /* 40px top padding + 32px min-height icons */
  padding: 40px 16px 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: background-color 0.1s;
}

.nav-avatar-wrapper {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  overflow: hidden;
  border: 1px solid rgba(255,255,255,0.4);
}

.nav-avatar {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.icon-back, .icon-more {
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

.user-info-section {
  display: flex;
  align-items: center;
  margin-bottom: 12px;
}

.avatar-wrapper {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  border: 1px solid rgba(255,255,255,0.2);
  padding: 2px;
  margin-right: 16px;
  flex-shrink: 0;
}

.avatar-image {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
}

.user-text-info {
  display: flex;
  flex-direction: column;
}

.user-name {
  font-size: 22px;
  font-weight: 600;
  margin-bottom: 6px;
}

.user-id, .user-ip {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.6);
  line-height: 1.4;
}

.info-icon {
  display: inline-block;
  vertical-align: middle;
  margin-left: 4px;
}

.user-bio {
  font-size: 14px;
  line-height: 1.6;
  margin-bottom: 12px;
  white-space: pre-wrap;
}

.user-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 20px;
}

.tag {
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(4px);
  border-radius: 12px;
  padding: 4px 10px;
  font-size: 12px;
  color: rgba(255, 255, 255, 0.9);
  display: inline-flex;
  align-items: center;
}

.gender-tag {
  color: #a5c8ff;
}

.user-stats-actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
}

.stats-group {
  display: flex;
  gap: 16px;
}

.stat-item {
  display: flex;
  flex-direction: column;
}

.stat-num {
  font-size: 16px;
  font-weight: 600;
}

.stat-label {
  font-size: 11px;
  color: rgba(255, 255, 255, 0.6);
  margin-top: 2px;
}

.action-buttons {
  display: flex;
  gap: 8px;
}

.btn {
  border: none;
  border-radius: 20px;
  padding: 8px 20px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
}

.btn-follow {
  background-color: #ff2442;
  color: #fff;
}

.btn-message {
  background-color: rgba(255, 255, 255, 0.2);
  color: #fff;
  border: 1px solid rgba(255,255,255,0.1);
  backdrop-filter: blur(4px);
}

.story-highlights {
  display: flex;
  gap: 20px;
  margin-top: auto;
  padding-bottom: 10px;
}

.story-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 60px;
}

.story-ring {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  border: 1px dashed rgba(255,255,255,0.4);
  padding: 3px;
  margin-bottom: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.story-img {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  background-color: #ccc;
  background-size: cover;
  background-position: center;
}

.story-img.bg-gray {
  background-image: url('./assets/avatar.png'); 
}

.story-title {
  font-size: 11px;
  color: rgba(255,255,255,0.8);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 100%;
}

/* 底部白色盖板区域 */
.bottom-sheet {
  position: relative;
  margin-top: -20px;
  background-color: #f9f9f9;
  border-top-left-radius: 16px;
  border-top-right-radius: 16px;
  z-index: 10;
  display: flex;
  flex-direction: column;
  min-height: 800px;
}

.tab-bar {
  position: sticky;
  top: 72px;
  z-index: 20;
  display: flex;
  align-items: center;
  padding: 16px 20px;
  border-bottom: 1px solid #eee;
  background-color: #fff;
  border-top-left-radius: 16px;
  border-top-right-radius: 16px;
}

.tab {
  font-size: 16px;
  color: #999;
  margin-right: 30px;
  position: relative;
  cursor: pointer;
}

.tab.active {
  color: #333;
  font-weight: 600;
}

.tab.active::after {
  content: '';
  position: absolute;
  bottom: -6px;
  left: 50%;
  transform: translateX(-50%);
  width: 28px;
  height: 2px;
  background-color: #ff2442;
  border-radius: 2px;
}

.tab-search {
  margin-left: auto;
  cursor: pointer;
  display: flex;
  align-items: center;
}

.content-placeholder {
  flex: 1;
  background-color: #f9f9f9;
}

@media (max-width: 480px) {
  .mobile-container {
    max-width: 100vw;
    height: 100vh;
    height: 100dvh;
    border-radius: 0;
    box-shadow: none;
  }
}
</style>
