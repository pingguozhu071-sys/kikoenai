<script setup lang="ts">
/** 推荐整页 —— recommend-for-user，按本地画像生成 */
import { computed, ref } from 'vue'
import UiIcon from '../components/UiIcon.vue'
import WorkCard from '../components/WorkCard.vue'
import SkeletonGrid from '../components/SkeletonGrid.vue'
import { getWorks, postRecommendForUser } from '../api/client'
import { recommenderUuid } from '../stores/recommender'
import { useWorkFeed } from '../composables/useWorkFeed'
import type { WorksResponse } from '../api/types'

/** 推荐服务不可用时回退高分作品 */
const fallback = ref(false)
const source = ref<'recommender' | 'rate'>('rate')

async function loadRecommend(page: number, pageSize: number): Promise<WorksResponse> {
  if (page === 1) {
    // 推荐服务和稳定排序同时跑，谁先回来用谁
    const winner = await Promise.any([
      postRecommendForUser(recommenderUuid(), 1, pageSize, 4000)
        .then((res) => ({ src: 'recommender' as const, res })),
      getWorks(1, 'rate_average_2dp', 'desc', pageSize)
        .then((res) => ({ src: 'rate' as const, res })),
    ])
    source.value = winner.src
    fallback.value = winner.src === 'rate'
    return winner.res
  }
  return source.value === 'recommender'
    ? postRecommendForUser(recommenderUuid(), page, pageSize, 4000)
    : getWorks(page, 'rate_average_2dp', 'desc', pageSize)
}

const { works, total, loading, firstLoad, error, hasMore, scroller, sentinel, onScroll, load, maybeLoadMore } =
  useWorkFeed(loadRecommend)

const desc = computed(() => (
  fallback.value ? '推荐服务暂不可用 · 先看高分作品' : '按你的浏览画像推荐'
))
</script>

<template>
  <div class="view">
    <div v-if="loading" class="loading-bar" />
    <header class="app-header">
      <div class="header-left">
        <span class="brand">推荐</span>
        <span v-if="total" class="count">{{ total.toLocaleString() }}</span>
      </div>
      <div class="header-right">
        <span class="count">{{ desc }}</span>
      </div>
    </header>

    <div ref="scroller" class="page-scroll" @scroll.passive="onScroll">
      <SkeletonGrid v-if="firstLoad && loading" :count="18" />

      <div v-else-if="error && !works.length" class="empty-state">
        <UiIcon name="refresh" :size="38" />
        <div>{{ error }}</div>
        <button class="filled-btn" @click="load(true)">重试</button>
      </div>

      <div v-else-if="!loading && !works.length" class="empty-state">
        <UiIcon name="favorite" :size="38" />
        <div>还没有足够的浏览记录，先去「作品」逛几部再来</div>
      </div>

      <div v-else class="works-grid">
        <WorkCard v-for="w in works" :key="w.id" :work="w" />
      </div>

      <div ref="sentinel" class="sentinel" />

      <div v-if="works.length && loading" class="load-more">
        <span class="spinner" style="border-color: color-mix(in srgb, var(--md-on-surface) 18%, transparent); border-top-color: var(--md-primary)" />
        加载中
      </div>
      <div v-else-if="works.length && hasMore" class="load-more">
        <button class="filled-btn slim" @click="maybeLoadMore">加载更多</button>
      </div>
    </div>
  </div>
</template>
