<template>
  <div class="app-container" @contextmenu.prevent @click="closeContextMenu">
    <!-- <div
      class="resize-handle resize-n"
      @mousedown="(e) => startResize(e, 'n')"
    ></div>
    <div
      class="resize-handle resize-s"
      @mousedown="(e) => startResize(e, 's')"
    ></div>
    <div
      class="resize-handle resize-e"
      @mousedown="(e) => startResize(e, 'e')"
    ></div>
    <div
      class="resize-handle resize-w"
      @mousedown="(e) => startResize(e, 'w')"
    ></div>
    <div
      class="resize-handle resize-ne"
      @mousedown="(e) => startResize(e, 'ne')"
    ></div>
    <div
      class="resize-handle resize-se"
      @mousedown="(e) => startResize(e, 'se')"
    ></div>
    <div
      class="resize-handle resize-sw"
      @mousedown="(e) => startResize(e, 'sw')"
    ></div>
    <div
      class="resize-handle resize-nw"
      @mousedown="(e) => startResize(e, 'nw')"
    ></div> -->

    <div>
      <Title
        ref="titleRef"
        :refresh="handleRefresh"
        @applyFilters="applyFilters"
        @deleteConfirmChange="handleDeleteConfirmChange"
      />
    </div>
    <div style="flex: 1">
      <Content
        ref="contentRef"
        :filters="filters"
        @contentClick="onContentClick"
        @showContextMenu="handleShowContextMenu"
      />
    </div>

    <!-- 全局右键菜单 -->
    <Transition name="menu">
      <div
        v-if="showContextMenu"
        class="context-menu"
        :style="{ left: menuPosition.x + 'px', top: menuPosition.y + 'px' }"
        @click.stop
      >
        <button class="menu-item" @click="handleOpen">
          <svg
            class="menu-icon"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
          >
            <path
              d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"
            />
            <path
              d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"
            />
          </svg>
          <span>打开</span>
        </button>
        <button class="menu-item" @click="handleFolder">
          <svg
            class="menu-icon"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
          >
            <path
              d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"
            />
          </svg>
          <span>打开文件夹</span>
        </button>
        <div class="menu-divider"></div>
        <button class="menu-item" @click="handleDelete">
          <svg
            class="menu-icon"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
          >
            <polyline points="3 6 5 6 21 6" />
            <path
              d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"
            />
            <line x1="10" y1="11" x2="10" y2="17" />
            <line x1="14" y1="11" x2="14" y2="17" />
          </svg>
          <span>删除</span>
        </button>
      </div>
    </Transition>

    <!-- 删除确认弹窗 -->
    <Modal
      :visible="showDeleteModal"
      :title="deleteModalTitle"
      :content="deleteModalContent"
      @confirm="confirmDelete"
      @cancel="cancelDelete"
    />
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from "vue";
import Title from "./title/title.vue";
import Content from "./content/content.vue";
import Modal from "./components/Modal.vue";
import Message from "./utils/message";
import { os, storage } from "@neutralinojs/lib";

const contentRef = ref(null);
const titleRef = ref(null);

// 删除确认相关状态
const deleteConfirmEnabled = ref(false);
const showDeleteModal = ref(false);

// 删除确认弹窗内容
const deleteModalTitle = ref("删除");
const deleteModalContent = ref("删除的文件无法恢复，是否删除");

// 初始化时读取参数
const initDeleteConfirm = async () => {
  const value = await storage.getData("deleteConfirmEnabled");
  deleteConfirmEnabled.value = value ? JSON.parse(value) : false;
};

// 处理删除确认状态变化
const handleDeleteConfirmChange = (value) => {
  deleteConfirmEnabled.value = value;
};

const handleRefresh = async () => {
  // 调用 Content 组件的 handle 方法
  if (contentRef.value) {
    contentRef.value.handleRefresh();
  }
};

const filters = ref({});
const applyFilters = (f) => {
  console.log(f);
  filters.value = f;
};

const onContentClick = () => {
  if (titleRef.value && typeof titleRef.value.closeFilter === "function") {
    titleRef.value.closeFilter();
  }
};

// 右键菜单相关
const showContextMenu = ref(false);
const menuPosition = ref({ x: 0, y: 0 });
const currentItemData = ref(null);

const handleShowContextMenu = (e, data) => {
  currentItemData.value = data;
  console.log(data);

  // 计算菜单位置：在鼠标点击位置的右下方（偏移10px）
  const offset = 10;
  let x = e.clientX + offset;
  let y = e.clientY + offset;

  // 确保菜单不会超出屏幕边界
  const menuWidth = 180;
  const menuHeight = 120;
  const screenWidth = window.innerWidth;
  const screenHeight = window.innerHeight;

  if (x + menuWidth > screenWidth) {
    x = screenWidth - menuWidth - offset;
  }
  if (y + menuHeight > screenHeight) {
    y = screenHeight - menuHeight - offset;
  }

  menuPosition.value = { x, y };
  showContextMenu.value = true;
};

const closeContextMenu = () => {
  showContextMenu.value = false;
};

const handleOpen = () => {
  if (!currentItemData.value) return;
  const type = currentItemData.value.type.toLowerCase();
  if (type === "video") {
    os.open(currentItemData.value.file);
  }
  showContextMenu.value = false;
};

const handleFolder = () => {
  if (!currentItemData.value) return;
  const f = currentItemData.value.file;
  const lastSlashIndex = f.lastIndexOf("/");
  const dirPath = f.substring(0, lastSlashIndex + 1);
  os.open(dirPath);
  showContextMenu.value = false;
};

const handleDelete = () => {
  showContextMenu.value = false;

  if (deleteConfirmEnabled.value) {
    // 如果已启用删除确认，显示确认弹窗
    showDeleteModal.value = true;
  } else {
    Message.show("删除功能暂未实现");
    // 如果未启用删除确认，直接执行删除（待实现）
    // TODO: 实现删除功能
    confirmDelete();
  }
};

// 确认删除
const confirmDelete = () => {
  // TODO: 实现删除功能
  showDeleteModal.value = false;
  deleteFile();
};

// 删除逻辑
const deleteFile = (file) => {
  // os.delete(file);
  Message.show("删除成功");
};

// 取消删除
const cancelDelete = () => {
  showDeleteModal.value = false;
};

const handleContextMenu = (e) => {
  e.stopPropagation();
};

onMounted(async () => {
  document.addEventListener("contextmenu", handleContextMenu);
  await initDeleteConfirm();
});

onUnmounted(() => {
  document.removeEventListener("contextmenu", handleContextMenu);
});
</script>

<style>
.app-container {
  width: 100vw;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--bg-primary);
  position: relative;
  overflow: hidden;
}

.resize-handle {
  position: absolute;
  background: transparent;
  z-index: 100;
  transition: background-color 0.2s;
}

.resize-handle:hover {
  background: rgba(64, 158, 255, 0.3);
}

.resize-n {
  top: 0;
  left: 32px;
  right: 32px;
  height: 8px;
  cursor: n-resize;
}

.resize-s {
  bottom: 0;
  left: 32px;
  right: 32px;
  height: 8px;
  cursor: s-resize;
}

.resize-e {
  right: 0;
  top: 32px;
  bottom: 32px;
  width: 8px;
  cursor: e-resize;
}

.resize-w {
  left: 0;
  top: 32px;
  bottom: 32px;
  width: 8px;
  cursor: w-resize;
}

.resize-ne {
  top: 0;
  right: 0;
  width: 32px;
  height: 32px;
  cursor: ne-resize;
}

.resize-se {
  bottom: 0;
  right: 0;
  width: 32px;
  height: 32px;
  cursor: se-resize;
}

.resize-sw {
  bottom: 0;
  left: 0;
  width: 32px;
  height: 32px;
  cursor: sw-resize;
}

.resize-nw {
  top: 0;
  left: 0;
  width: 32px;
  height: 32px;
  cursor: nw-resize;
}

/* 右键菜单样式 */
.context-menu {
  position: fixed;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
  padding: 4px;
  min-width: 160px;
  z-index: 10000;
  overflow: hidden;
}

.menu-item {
  width: 100%;
  padding: 8px 12px;
  display: flex;
  align-items: center;
  gap: 8px;
  background: transparent;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 13px;
  color: var(--text-primary);
  transition: background 0.15s ease;
  text-align: left;
}

.menu-item:hover {
  background: var(--bg-tertiary);
}

.menu-icon {
  width: 16px;
  height: 16px;
  flex-shrink: 0;
}

.menu-divider {
  height: 1px;
  background: var(--border-color);
  margin: 4px 0;
}

/* 右键菜单动画 */
.menu-enter-active,
.menu-leave-active {
  transition: all 0.15s ease;
}

.menu-enter-from,
.menu-leave-to {
  opacity: 0;
  transform: scale(0.95) translateY(-4px);
}
</style>
