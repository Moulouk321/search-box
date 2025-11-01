<script setup>
import {ref, computed} from 'vue'
import {articles} from './data/articles.js'

const search = ref('')
const filteredArticles = computed(() => {
  if (!search.value) {
    return articles
  }
  return articles.filter(article =>
    article.title.toLowerCase().includes(search.value.toLowerCase()) ||
    article.content.toLowerCase().includes(search.value.toLowerCase())
  )
})

function highlight(text) {
  if (!search.value) return text
  const regex = new RegExp(`(${search.value})`, 'gi')
  return text.replace(regex, '<mark>$1</mark>')
}
</script>

<template>
  <div class="container">
    <input type="text" v-model="search" placeholder="Search..." />
    <div class="article" v-for="article in filteredArticles" :key="article.title">
      <h2 v-html="highlight(article.title)"></h2>
      <p v-html="highlight(article.content)"></p>
    </div>
  </div>
</template>

<style scoped>
</style>
