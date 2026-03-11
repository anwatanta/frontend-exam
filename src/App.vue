<script setup>
import { ref, onMounted } from 'vue'

const isOpen = ref(false)

const currentTheme = ref('blue-theme')
const currentMode = ref('light')

const setTheme = (themeName) => {
  currentTheme.value = themeName
  document.documentElement.setAttribute('data-theme', themeName)
}

const setMode = (mode) => {
  currentMode.value = mode
  document.documentElement.setAttribute('data-mode', mode)
}

const toggleMode = () => {
  setMode(currentMode.value === 'light' ? 'dark' : 'light')
}

onMounted(() => {
  setTheme(currentTheme.value)
  setMode(currentMode.value)
})

const tabs = ['ALL', 'TYPE1', 'TYPE2', 'TYPE3', 'TYPE4', 'TYPE5']
const activeTab = ref('ALL')

const items = [
  'A',
  'B',
  'C',
  'D',
  'E',
  'F',
  'G',
  'H',
  'I',
  'J',
  'K',
  'L',
  'M',
  'N',
  'O',
  'P',
  'Q',
  'R',
  'S',
  'T',
]

const menuItems = [
  { label: 'Home', icon: 'home' },
  { label: 'About', icon: 'info' },
  { label: 'Post 1', icon: 'post', active: true },
  { label: 'Post 2', icon: 'post' },
  { label: 'Post 3', icon: 'post' },
]
</script>

<template>
  <div class="flex flex-col h-screen bg-surface text-text transition-colors duration-300">
    <div class="flex items-center px-2 py-1 bg-primary gap-2">
      <h1 class="flex-1 text-center text-sm font-semibold">Change Color</h1>
      <!-- 主題色切換 -->
      <div
        @click="setTheme('blue-theme')"
        class="w-7 h-7 bg-blue-600 cursor-pointer shrink-0"
        title="藍色主題"
      ></div>
      <div
        @click="setTheme('red-theme')"
        class="w-7 h-7 bg-red-600 cursor-pointer shrink-0"
        title="紅色主題"
      ></div>
      <div
        @click="setTheme('green-theme')"
        class="w-7 h-7 bg-green-600 cursor-pointer shrink-0"
        title="綠色主題"
      ></div>
      <!-- Dark / Light 切換 -->
      <button
        @click="toggleMode"
        class="px-2 py-0.5 text-xs rounded border border-text/50 shrink-0"
      >
        {{ currentMode === 'light' ? '🌙 Dark' : '☀️ Light' }}
      </button>
    </div>

    <div class="relative flex-1 overflow-hidden">
      <!-- Sidebar Drawer -->
      <div
        class="absolute inset-y-0 left-0 w-[75%] bg-primary z-30 transition-transform duration-300 ease-in-out border-r border-text/20"
        :class="isOpen ? 'translate-x-0' : '-translate-x-full'"
      >
        <div class="flex items-center justify-end h-10 border-b border-text/20">
          <button @click="isOpen = false" class="w-10">✕</button>
        </div>

        <nav>
          <a
            v-for="item in menuItems"
            :key="item.label"
            href="#"
            class="flex items-center gap-3 px-5 py-3 hover:bg-text/5 transition-colors"
          >
            <!-- Home Icon -->
            <template v-if="item.icon === 'home'">
              <svg
                class="w-6 h-6"
                fill="none"
                stroke="currentColor"
                stroke-width="1.5"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M2.25 12l8.954-8.955c.44-.439 1.152-.439 1.591 0L21.75 12M4.5 9.75v10.125c0 .621.504 1.125 1.125 1.125H9.75v-4.875c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125V21h4.125c.621 0 1.125-.504 1.125-1.125V9.75M8.25 21h8.25"
                />
              </svg>
            </template>

            <!-- Info Icon -->
            <template v-else-if="item.icon === 'info'">
              <svg
                class="w-6 h-6"
                fill="none"
                stroke="currentColor"
                stroke-width="1.5"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M11.25 11.25l.041-.02a.75.75 0 011.063.852l-.708 2.836a.75.75 0 001.063.853l.041-.021M21 12a9 9 0 11-18 0 9 9 0 0118 0zm-9-3.75h.008v.008H12V8.25z"
                />
              </svg>
            </template>

            <!-- Post Icon -->
            <template v-else>
              <svg
                class="w-6 h-6"
                fill="none"
                stroke="currentColor"
                stroke-width="1.5"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M16.862 4.487l1.687-1.688a1.875 1.875 0 112.652 2.652L10.582 16.07a4.5 4.5 0 01-1.897 1.13L6 18l.8-2.685a4.5 4.5 0 011.13-1.897l8.932-8.931zm0 0L19.5 7.125M18 14v4.75A2.25 2.25 0 0115.75 21H5.25A2.25 2.25 0 013 18.75V8.25A2.25 2.25 0 015.25 6H10"
                />
              </svg>
            </template>

            <span class="text-base">
              {{ item.label }}
            </span>
          </a>
        </nav>
      </div>

      <!-- Main Content (shifts right when sidebar opens) -->
      <div
        class="h-full flex flex-col transition-transform duration-300 ease-in-out"
        :class="isOpen ? 'translate-x-[75%]' : 'translate-x-0'"
      >
        <button @click="isOpen = true" class="text-2xl px-2 py-1 leading-none z-10 text-left">
          ☰
        </button>

        <!-- Filter Tabs -->
        <div class="flex px-1 py-2 gap-1">
          <button class="px-1 text-2xl">‹</button>

          <div class="flex items-center gap-1 flex-1 overflow-x-auto">
            <!-- Search icon -->
            <button
              class="shrink-0 w-7 h-7 flex items-center justify-center border border-text/40 rounded text-xs"
            >
              🔍
            </button>

            <button
              v-for="tab in tabs"
              :key="tab"
              @click="activeTab = tab"
              class="h-full px-2 py-0.5 text-xs rounded border transition-colors"
              :class="
                activeTab === tab
                  ? 'bg-primary border-text/70 font-semibold'
                  : 'border-text/40 text-text/70 hover:border-text'
              "
            >
              {{ tab }}
            </button>
          </div>

          <button class="px-1 text-2xl">›</button>
        </div>

        <!-- Grid -->
        <div
          class="grid flex-1 grid-cols-2 border-t border-l border-text/20 overflow-y-auto content-start"
        >
          <div
            v-for="item in items"
            :key="item"
            class="flex items-center justify-center h-24 border-r border-b border-text/20 text-lg font-medium"
          >
            {{ item }}
          </div>
        </div>
      </div>
    </div>
    <!-- Footer -->
    <div class="bg-primary h-10"></div>
  </div>
</template>
