<script setup lang="ts">
// 首页右侧卡片：window.moire 成员树，展示单一全局对象上的能力成员
</script>

<template>
  <div class="fx-hero-card fx-tree">
    <div class="fx-tree-root">window.moire</div>
    <ul class="fx-tree-list">
      <li><code>enum</code><span>19 组具名枚举</span></li>
      <li><code>utils</code><span>判定、对象、文本、时间</span></li>
      <li><code>i18n</code><span>词条与语言切换</span></li>
      <li><code>http</code><span>请求客户端</span></li>
      <li><code>fields</code><span>16 种字段渲染器</span></li>
      <li><code>views</code><span>列表与表单装配</span></li>
      <li><code>tools</code><span>删除、导出、导入</span></li>
      <li><code>ui</code><span>界面适配，缺失即降级</span></li>
    </ul>
    <p class="fx-tree-note">单一全局对象，界面库缺失即降级</p>
  </div>
</template>

<style scoped>
.fx-hero-card {
  width: 100%;
  padding: 16px;
  border: 1px solid var(--fx-border, var(--vp-c-divider));
  border-radius: 16px;
  background: var(--fx-bg, var(--vp-c-bg));
  box-shadow: 0 10px 30px var(--fx-shadow, rgba(29, 33, 41, 0.08));
  color: var(--fx-text-1, var(--vp-c-text-1));
  font-size: 13px;
  line-height: 1.5;
}

.fx-tree-root {
  font-family: var(--vp-font-family-mono, ui-monospace, monospace);
  font-size: 13px;
  font-weight: 600;
  color: var(--fx-accent, var(--vp-c-brand-1));
}

.fx-tree-list {
  margin: 10px 0 0;
  padding: 0;
  list-style: none;
  font-family: var(--vp-font-family-mono, ui-monospace, monospace);
  font-size: 12px;
}

.fx-tree-list li {
  position: relative;
  display: flex;
  align-items: baseline;
  gap: 10px;
  padding: 3px 0 3px 18px;
}

.fx-tree-list li::before {
  content: '├─';
  position: absolute;
  left: 0;
  color: var(--fx-text-3, var(--vp-c-text-3));
}

.fx-tree-list li:last-child::before {
  content: '└─';
}

.fx-tree-list code {
  flex: none;
  width: 56px;
  color: var(--fx-text-1, var(--vp-c-text-1));
  font-weight: 600;
}

.fx-tree-list span {
  color: var(--fx-text-3, var(--vp-c-text-3));
  font-family: var(--vp-font-family-base, inherit);
}

.fx-tree-note {
  margin: 12px 0 0;
  font-size: 12px;
  color: var(--fx-text-3, var(--vp-c-text-3));
}
</style>
