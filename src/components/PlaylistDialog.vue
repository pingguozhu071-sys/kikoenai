<script setup lang="ts">
/**
 * 加入播放列表 —— 列出账号下所有列表（默认收藏夹置顶），可加入任意一个或新建。
 */
import { computed, onMounted, ref, watch } from 'vue'
import UiIcon from './UiIcon.vue'
import {
  addWorksToPlaylist, createPlaylist, getDefaultMarkPlaylist, getPlaylists,
  type PlaylistPrivacy,
} from '../api/client'
import type { PlaylistMeta } from '../api/types'
import { refreshFavorites } from '../stores/favorites'
import { useSession } from '../stores/session'
import { ui } from '../stores/ui'
import { toast } from '../stores/toast'

const props = defineProps<{ modelValue: boolean; workId: number; workTitle: string }>()
const emit = defineEmits<{ 'update:modelValue': [boolean] }>()

const session = useSession
const playlists = ref<PlaylistMeta[]>([])
const defaultId = ref<number | string | null>(null)
const newName = ref('')
const newPrivacy = ref<PlaylistPrivacy>(0)
const busyId = ref<string | null>(null)
const creating = ref(false)
const loading = ref(false)
const error = ref('')

const PRIVACY_OPTIONS: { value: PlaylistPrivacy; label: string; desc: string }[] = [
  { value: 0, label: '私享', desc: '只有自己可见' },
  { value: 1, label: '不公开', desc: '知道链接的人可以看' },
  { value: 2, label: '公开', desc: '所有人可见' },
]
const privacyHint = computed(() => PRIVACY_OPTIONS.find((p) => p.value === newPrivacy.value)?.desc ?? '')

function isDefault(list: PlaylistMeta): boolean {
  return defaultId.value !== null && list.id === defaultId.value
}

function displayName(list: PlaylistMeta): string {
  return isDefault(list) ? '默认收藏夹' : (list.name || `列表 ${list.id}`)
}

function privacyLabel(list: PlaylistMeta): string {
  const p = list.privacy
  if (p === 2 || p === 'public') return '公开'
  if (p === 1 || p === 'known') return '不公开'
  return '私享'
}

function workCount(list: PlaylistMeta): number {
  const n = Number(list.works_count ?? list.workCount ?? list.works?.length ?? 0)
  return Number.isFinite(n) ? n : 0
}

async function loadLists() {
  if (!session.loggedIn) { playlists.value = []; return }
  loading.value = true
  error.value = ''
  try {
    const [meta, all] = await Promise.all([
      getDefaultMarkPlaylist().catch(() => null),
      getPlaylists(),
    ])
    defaultId.value = (meta?.id as number | string) ?? null
    const normal = all.filter((p) => !String(p.name || '').startsWith('__SYS'))
    const merged: PlaylistMeta[] = []
    if (meta?.id !== undefined && meta?.id !== null) {
      merged.push({ ...meta, name: '默认收藏夹' })
    }
    for (const p of normal) {
      if (meta?.id !== undefined && p.id === meta.id) continue
      merged.push(p)
    }
    playlists.value = merged
  } catch (e) {
    error.value = e instanceof Error ? e.message : String(e)
    playlists.value = []
  } finally {
    loading.value = false
  }
}

onMounted(() => { if (props.modelValue) void loadLists() })
watch(() => props.modelValue, (v) => { if (v) void loadLists() })

function close() { emit('update:modelValue', false) }

async function addTo(list: PlaylistMeta) {
  if (!session.loggedIn) { ui.openLogin('播放列表需要登录'); return }
  if (busyId.value || creating.value) return
  busyId.value = String(list.id)
  try {
    await addWorksToPlaylist(list.id, [props.workId])
    // 默认收藏夹就是收藏 store 的数据源：加完必须刷新，否则详情页/播放条的心还是空的
    if (isDefault(list)) void refreshFavorites()
    toast(`已加入「${displayName(list)}」`, 'success')
    close()
  } catch (e) {
    toast(`加入失败：${e instanceof Error ? e.message : String(e)}`, 'error')
  } finally {
    busyId.value = null
  }
}

async function createAndAdd() {
  if (!session.loggedIn) { ui.openLogin('播放列表需要登录'); return }
  const name = newName.value.trim()
  if (!name) { toast('请输入播放列表名称', 'info'); return }
  if (creating.value) return
  creating.value = true
  try {
    await createPlaylist(name, newPrivacy.value, [props.workId])
    toast(`已新建「${name}」并加入`, 'success')
    newName.value = ''
    close()
  } catch (e) {
    toast(`创建失败：${e instanceof Error ? e.message : String(e)}`, 'error')
  } finally {
    creating.value = false
  }
}
</script>

<template>
  <Teleport to="body">
    <Transition name="dialog" :duration="{ enter: 240, leave: 180 }">
      <div v-if="modelValue" class="dl-backdrop" @click.self="close">
        <div class="pl-dialog">
          <header class="pl-head">
            <UiIcon name="queue_music" :size="18" />
            <span>加入播放列表</span>
            <div style="flex: 1" />
            <button class="icon-btn" @click="close"><UiIcon name="close" :size="16" /></button>
          </header>

          <div class="pl-body">
            <div class="pl-work">{{ workTitle }}</div>

            <div v-if="!session.loggedIn" class="pl-empty">
              登录后才能使用播放列表
              <button class="chip" @click="ui.openLogin('播放列表需要登录')">去登录</button>
            </div>

            <template v-else>
              <div v-if="loading" class="pl-empty">读取列表中…</div>

              <div v-else-if="error" class="pl-empty">
                <span>{{ error }}</span>
                <button class="chip" @click="loadLists">重试</button>
              </div>

              <template v-else>
                <div class="pl-list">
                  <button
                    v-for="p in playlists" :key="String(p.id)"
                    class="pl-item" :disabled="!!busyId || creating"
                    @click="addTo(p)"
                  >
                    <UiIcon :name="isDefault(p) ? 'favorite' : 'queue_music'" :size="17" />
                    <span class="pl-name">{{ displayName(p) }}</span>
                    <span class="pl-count">{{ workCount(p) }} 部</span>
                    <span v-if="busyId === String(p.id)" class="pl-tag">加入中…</span>
                    <span v-else class="pl-tag">{{ privacyLabel(p) }}</span>
                  </button>
                  <div v-if="!playlists.length" class="pl-empty">还没有播放列表，下面新建一个</div>
                </div>

                <div class="pl-divider">或者新建一个</div>
                <div class="pl-create">
                  <input v-model="newName" class="text-field" placeholder="播放列表名称" @keyup.enter="createAndAdd" />
                  <button class="filled-btn slim" :disabled="creating || !newName.trim()" @click="createAndAdd">新建并加入</button>
                </div>
                <div class="pl-privacy">
                  <button
                    v-for="p in PRIVACY_OPTIONS" :key="p.value"
                    class="chip" :class="{ plain: newPrivacy !== p.value }"
                    :title="p.desc" @click="newPrivacy = p.value"
                  >{{ p.label }}</button>
                  <span class="card-sub">{{ privacyHint }}</span>
                </div>
              </template>
            </template>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<style scoped>
.pl-dialog {
  width: 420px; max-height: 70vh;
  background: var(--md-surface-container-high);
  border-radius: 20px; overflow: hidden;
  display: flex; flex-direction: column;
  box-shadow: 0 14px 50px color-mix(in srgb, var(--md-scrim) 55%, transparent);
}
.pl-head {
  display: flex; align-items: center; gap: 8px;
  padding: 14px 16px; font-weight: 700; font-size: 14px;
  border-bottom: 1px solid color-mix(in srgb, var(--md-outline-variant) 45%, transparent);
}
.pl-body { padding: 14px 16px 18px; display: flex; flex-direction: column; gap: 10px; }
.pl-list { display: flex; flex-direction: column; gap: 6px; max-height: 40vh; overflow: auto; }
.pl-count {
  font-size: 10.5px; color: var(--md-on-surface-variant); white-space: nowrap;
}
.pl-work {
  font-size: 12px; color: var(--md-on-surface-variant);
  overflow: hidden; text-overflow: ellipsis; white-space: nowrap;
}
.pl-item {
  display: flex; align-items: center; gap: 10px;
  padding: 10px 12px; border: none; border-radius: 10px;
  background: color-mix(in srgb, var(--md-surface-container-lowest) 55%, transparent);
  color: var(--md-on-surface); font-family: inherit; font-size: 13px;
  cursor: pointer; text-align: left;
}
.pl-item:hover { background: var(--md-surface-container-highest); }
.pl-item:disabled { opacity: 0.5; cursor: default; }
.pl-name { flex: 1; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.pl-tag {
  font-size: 10.5px; padding: 1px 6px; border-radius: 5px;
  background: color-mix(in srgb, var(--md-primary) 18%, transparent);
  color: var(--md-primary);
}
.pl-divider {
  font-size: 11.5px; color: var(--md-on-surface-variant);
  margin-top: 4px;
}
.pl-create { display: flex; gap: 8px; }
.pl-create .text-field { flex: 1; min-width: 0; }
.pl-privacy { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
.pl-empty { display: flex; align-items: center; justify-content: space-between; gap: 10px; font-size: 12.5px; color: var(--md-on-surface-variant); }
</style>
