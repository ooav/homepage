<template>
  <div class="more-content">
    <div class="title">最新文章</div>
    <a v-for="post in posts" :key="post.link" class="post" :href="post.link" target="_blank" rel="noopener noreferrer">
      <span class="post-name">{{ post.name }}</span>
      <span class="post-date">{{ post.date }}</span>
    </a>
    <div class="tip">好难日记 · 记录生活，也记录自己</div>
  </div>
</template>

<script setup>
const posts = [
  { name: "这样的大学生活真的是我想要的吗", date: "2026-12-02", link: "https://blog.igloria.cc/posts/7.html" },
  { name: "国庆小记", date: "2026-10-15", link: "https://blog.igloria.cc/posts/6.html" },
  { name: "唏嘘", date: "2026-08-16", link: "https://blog.igloria.cc/posts/5.html" },
];
</script>

<style lang="scss" scoped>
.more-content {
  display: flex;
  flex-direction: column;
  justify-content: center;
  margin-top: 20px;
  width: 100%;
  height: 100%;
  color: #fff;
  .title { font-size: 1.1rem; font-weight: bold; margin-bottom: 12px; }
  .post {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    padding: 10px 14px;
    margin-bottom: 10px;
    border-radius: 8px;
    background: rgba(255, 255, 255, 0.1);
    color: #fff;
    text-decoration: none;
    transition: all 0.3s;
    &:hover { background: rgba(255, 255, 255, 0.25); transform: translateY(-2px); }
    .post-name { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
    .post-date { font-size: 0.85rem; opacity: 0.8; flex-shrink: 0; }
  }
  .tip { font-size: 0.85rem; opacity: 0.75; text-align: center; margin-top: 4px; }
}
</style>
