<style src="@/assets/main.css"></style>
<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from "vue";

import ChatMessage from "@/views/chatMessage.vue";
import ConversationSidebar from "@/components/chat/ConversationSidebar.vue";
import { useThemeStore } from "@/stores/theme";
import { useSessionStore } from "@/stores/session";
import { Close, Menu, Setting } from "@element-plus/icons-vue";
import { ElMessage } from "element-plus";
import { clearApiKey, hasApiKey, setApiKey } from "@/apis/deepseek";

/**
 * 保存右侧对话面板的组件引用，方便在侧边栏切换会话时
 * 调用内部暴露的方法来同步消息列表。
 */
const chatPanelRef = ref(null);
const themeStore = useThemeStore();
const sessionStore = useSessionStore();

// ---- API Key 设置（BYOK：密钥只存当前浏览器，不进代码库）----
const showKeyDialog = ref(false);
const keyInput = ref("");
const keyConfigured = ref(hasApiKey());

const openKeyDialog = () => {
  keyInput.value = "";
  showKeyDialog.value = true;
};

const saveKey = () => {
  const value = keyInput.value.trim();
  if (!value) {
    ElMessage.warning("请输入 API Key");
    return;
  }
  setApiKey(value);
  keyConfigured.value = true;
  showKeyDialog.value = false;
  ElMessage.success("API Key 已保存到当前浏览器");
};

const clearKey = () => {
  clearApiKey();
  keyConfigured.value = false;
  showKeyDialog.value = false;
  ElMessage.success("已清除本地保存的 API Key");
};

const MOBILE_BREAKPOINT = 1024;

const isSidebarOpen = ref(false);
const isMobile = ref(false);

const currentConversationTitle = computed(
  () => sessionStore.curname || "DeepSeek 对话",
);

onBeforeUnmount(() => {
  themeStore.cleanup();
  if (typeof window !== "undefined") {
    window.removeEventListener("resize", updateViewportMode);
  }
});

/**
 * 当侧边栏选中一个历史会话时，将事件继续传递给
 * ChatMessage 组件，从而刷新当前的消息内容。
 */
const handleHistorySelect = (conversation) => {
  chatPanelRef.value?.selecthistory(conversation);
  if (isMobile.value) {
    isSidebarOpen.value = false;
  }
};

const updateViewportMode = () => {
  if (typeof window === "undefined") return;
  isMobile.value = window.innerWidth <= MOBILE_BREAKPOINT;
  if (!isMobile.value) {
    isSidebarOpen.value = false;
  }
};

const toggleSidebar = () => {
  if (!isMobile.value) return;
  isSidebarOpen.value = !isSidebarOpen.value;
};

const closeSidebar = () => {
  if (!isMobile.value) return;
  isSidebarOpen.value = false;
};

onMounted(() => {
  updateViewportMode();
  if (!hasApiKey()) {
    showKeyDialog.value = true;
  }
  if (typeof window !== "undefined") {
    window.addEventListener("resize", updateViewportMode, { passive: true });
  }
});
</script>

<template>
  <div class="app-shell" :class="{ 'is-sidebar-open': isSidebarOpen }">
    <header class="mobile-header">
      <button
        class="mobile-header__action"
        type="button"
        @click="toggleSidebar"
        aria-label="切换会话列表"
      >
        <el-icon>
          <component :is="isSidebarOpen ? Close : Menu" />
        </el-icon>
      </button>
      <div class="mobile-header__title" :title="currentConversationTitle">
        {{ currentConversationTitle }}
      </div>
    </header>
    <div class="box">
      <div class="sideleft" :class="{ 'is-mobile-active': isSidebarOpen }">
        <ConversationSidebar @callR="handleHistorySelect" />
      </div>
      <div class="sideright">
        <ChatMessage ref="chatPanelRef" />
      </div>
    </div>
    <div
      v-if="isMobile && isSidebarOpen"
      class="mobile-overlay"
      @click="closeSidebar"
    ></div>
    <button
      class="key-settings-btn"
      :class="{ 'is-configured': keyConfigured }"
      type="button"
      :title="keyConfigured ? 'API Key 已配置' : '配置 API Key'"
      @click="openKeyDialog"
    >
      <el-icon><Setting /></el-icon>
    </button>
    <el-dialog
      v-model="showKeyDialog"
      title="DeepSeek API Key"
      width="min(92vw, 480px)"
      :close-on-click-modal="false"
    >
      <p class="key-dialog-tip">
        密钥只保存在当前浏览器（localStorage），不会上传服务器或代码库。
        可在 <a href="https://platform.deepseek.com/api_keys" target="_blank" rel="noopener">DeepSeek 控制台</a> 创建。
      </p>
      <el-input
        v-model="keyInput"
        type="password"
        show-password
        placeholder="sk-..."
        @keyup.enter="saveKey"
      />
      <template #footer>
        <el-button v-if="keyConfigured" type="danger" plain @click="clearKey">清除已保存</el-button>
        <el-button @click="showKeyDialog = false">取消</el-button>
        <el-button type="primary" @click="saveKey">保存</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<style scoped>
.key-settings-btn {
  position: fixed;
  right: 20px;
  bottom: 20px;
  z-index: 30;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 42px;
  height: 42px;
  border-radius: 50%;
  border: 1px solid var(--color-border);
  background: var(--color-surface);
  color: var(--color-text-secondary);
  cursor: pointer;
  box-shadow: 0 6px 20px rgba(15, 23, 42, 0.18);
  transition: transform 0.15s ease, color 0.15s ease;
}

.key-settings-btn:hover {
  transform: translateY(-2px);
  color: var(--color-heading);
}

.key-settings-btn.is-configured {
  color: #16a34a;
}

.key-dialog-tip {
  margin: 0 0 12px;
  font-size: 13px;
  line-height: 1.6;
  color: var(--color-text-secondary);
}
.app-shell {
  height: 100%;
  display: flex;
  flex-direction: column;
  position: relative;
}

.box {
  display: flex;
  height: 100%;
  width: 100%;
  background: var(--color-app-background);
}

.mobile-header {
  display: none;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  background: var(--color-panel);
  border-bottom: 1px solid var(--color-border);
  position: sticky;
  top: 0;
  z-index: 12;
}

.mobile-header__action {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  border-radius: 12px;
  border: 1px solid var(--color-border);
  background: var(--color-surface);
  cursor: pointer;
  color: var(--color-text-secondary);
  transition: background-color 0.2s ease, color 0.2s ease;
}

.mobile-header__action:hover {
  background: var(--color-toolbar-bg);
  color: var(--color-heading);
}

.mobile-header__title {
  flex: 1;
  font-size: 16px;
  font-weight: 600;
  color: var(--color-heading);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.sideleft {
  height: 100%;
  background: var(--color-sidebar-surface);
  width: 400px;
  border-right: 1px solid var(--color-border-strong);
}
.sideright {
  height: 100%;
  width: 100%;
  background: var(--color-panel-alt);
  display: flex;
  flex-direction: column;

  position: relative;
}

.mobile-overlay {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.45);
  backdrop-filter: blur(2px);
  z-index: 10;
}

@media (max-width: 1024px) {
  .box {
    flex: 1;
    position: relative;
  }

  .mobile-header {
    display: flex;
  }

  .sideleft {
    position: fixed;
    top: 0;
    left: 0;
    bottom: 0;
    width: min(360px, 85vw);
    max-width: 100%;
    transform: translateX(-100%);
    transition: transform 0.25s ease, box-shadow 0.25s ease;
    z-index: 11;
    box-shadow: none;
  }

  .sideleft.is-mobile-active {
    transform: translateX(0);
    box-shadow: 12px 0 32px rgba(15, 23, 42, 0.24);
  }

  .sideright {
    width: 100%;
  }
}

@media (max-width: 640px) {
  .mobile-header {
    padding: 10px 14px;
  }

  .mobile-header__action {
    width: 36px;
    height: 36px;
  }

  .mobile-header__title {
    font-size: 15px;
  }
}
</style>
