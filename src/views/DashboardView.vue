<script setup lang="ts">
import { computed, onMounted, ref, watch } from 'vue'
import { useRouter } from 'vue-router'
import { Download, Folder, FolderPlus, Plus, Upload } from 'lucide-vue-next'
import { api } from '@/api'
import { dateInputToEpoch, epochToDateInput, formatDate } from '@/date'
import type { Folder as FolderItem, PaginatedFiles, SharedFile } from '@/types'

const router = useRouter()
const folders = ref<FolderItem[]>([])
const files = ref<SharedFile[]>([])
const totalFiles = ref(0)
const filePage = ref(1)
const filePageSize = 30
const fileQuery = ref('')
const selectedFolderId = ref<string>('')
const newFolderNameInput = ref<HTMLInputElement | null>(null)
const newFolderName = ref('')
const newFolderParentId = ref<string>('')
const newFolderExpiresAt = ref('')
const selectedFolderExpiresAt = ref('')
const uploadFiles = ref<File[]>([])
const fileUploadInput = ref<HTMLInputElement | null>(null)
const folderUploadInput = ref<HTMLInputElement | null>(null)
const uploadProgress = ref<{ uploaded: number; total: number; currentBytes?: number; currentTotal?: number } | null>(null)
const isUploadDragging = ref(false)
const newMarkdownName = ref('')
const shareDuration = ref(1)
const shareUnit = ref<'days' | 'hours'>('days')
const shareMessage = ref('')
const pendingShare = ref<{ targetType: 'file' | 'folder'; targetId: string; targetName: string } | null>(null)
const sharing = ref(false)
const loading = ref(false)
const error = ref('')
const draggedFolderId = ref<string | null>(null)
const dropTarget = ref<{ folderId: string; position: DropPosition } | null>(null)
const dragOverRoot = ref(false)
const maxUploadBytes = 100 * 1024 * 1024
const maxVideoUploadBytes = 500 * 1024 * 1024
const acceptedFileTypes = [
  'application/pdf',
  'text/markdown',
  'text/x-markdown',
  'image/jpeg',
  'image/png',
  'image/webp',
  'image/gif',
  'application/vnd.ms-powerpoint',
  'application/vnd.openxmlformats-officedocument.presentationml.presentation',
  'application/vnd.openxmlformats-officedocument.wordprocessingml.document',
  'application/vnd.ms-excel',
  'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',
  'video/mp4',
  '.pdf',
  '.md',
  '.markdown',
  '.jpg',
  '.jpeg',
  '.png',
  '.webp',
  '.gif',
  '.ppt',
  '.pptx',
  '.docx',
  '.xls',
  '.xlsx',
  '.mp4',
].join(',')

type FolderTreeNode = FolderItem & {
  children: FolderTreeNode[]
}

type DropPosition = 'before' | 'inside' | 'after'

const selectedFolder = computed(() => folders.value.find((folder) => folder.id === selectedFolderId.value) ?? null)
const parentOptions = computed(() => folders.value.filter((folder) => folder.depth < 3))
const folderTree = computed(() => {
  const nodeById = new Map<string, FolderTreeNode>()
  const roots: FolderTreeNode[] = []

  for (const folder of folders.value) {
    nodeById.set(folder.id, { ...folder, children: [] })
  }

  for (const folder of folders.value) {
    const node = nodeById.get(folder.id)
    if (!node) {
      continue
    }

    const parent = folder.parent_id ? nodeById.get(folder.parent_id) : null
    if (parent) {
      parent.children.push(node)
    } else {
      roots.push(node)
    }
  }

  return roots
})

const folderById = computed(() => new Map(folders.value.map((folder) => [folder.id, folder])))
const uploadProgressLabel = computed(() => {
  if (!uploadProgress.value) {
    return '上传文档'
  }
  if (uploadProgress.value.currentTotal) {
    const percent = Math.round(((uploadProgress.value.currentBytes ?? 0) / uploadProgress.value.currentTotal) * 100)
    return `上传中 ${uploadProgress.value.uploaded}/${uploadProgress.value.total} · ${percent}%`
  }
  return `上传中 ${uploadProgress.value.uploaded}/${uploadProgress.value.total}`
})

const uploadSelectionText = computed(() => {
  if (uploadFiles.value.length === 0) {
    return `支持 PDF、Markdown、图片、PPT、MP4，普通文件最大 ${formatSize(maxUploadBytes)}，视频最大 ${formatSize(maxVideoUploadBytes)}`
  }

  const totalSize = uploadFiles.value.reduce((total, file) => total + file.size, 0)
  if (uploadFiles.value.length === 1) {
    return `已选择：${uploadFileDisplayName(uploadFiles.value[0])}（${formatSize(totalSize)}）`
  }

  return `已选择 ${uploadFiles.value.length} 个文件，合计 ${formatSize(totalSize)}，将逐个上传`
})
let fileQueryTimer: number | null = null

onMounted(loadFolders)

watch(fileQuery, () => {
  if (fileQueryTimer) {
    window.clearTimeout(fileQueryTimer)
  }
  fileQueryTimer = window.setTimeout(() => {
    filePage.value = 1
    void loadFiles()
  }, 300)
})

async function loadFolders() {
  error.value = ''
  folders.value = await api<FolderItem[]>('/api/folders/tree')
  if (!selectedFolderId.value && folders.value.length > 0) {
    selectedFolderId.value = folders.value[0].id
    selectedFolderExpiresAt.value = epochToDateInput(folders.value[0].expires_at)
    await loadFiles()
  }
}

async function loadFiles() {
  if (!selectedFolderId.value) {
    files.value = []
    totalFiles.value = 0
    return
  }
  const params = new URLSearchParams({
    page: String(filePage.value),
    pageSize: String(filePageSize),
    visibleAfter: '0',
  })
  const query = fileQuery.value.trim()
  if (query) {
    params.set('q', query)
  }
  const result = await api<PaginatedFiles>(`/api/folders/${selectedFolderId.value}/files?${params.toString()}`)
  files.value = result.items
  totalFiles.value = result.total
  filePage.value = result.page
}

async function createFolder() {
  if (!newFolderName.value.trim()) {
    return
  }
  loading.value = true
  error.value = ''
  try {
    await api('/api/folders', {
      method: 'POST',
      body: JSON.stringify({
        name: newFolderName.value,
        parentId: newFolderParentId.value || null,
        expiresAt: dateInputToEpoch(newFolderExpiresAt.value),
      }),
    })
    newFolderName.value = ''
    newFolderExpiresAt.value = ''
    await loadFolders()
  } catch (err) {
    error.value = err instanceof Error ? err.message : '创建失败'
  } finally {
    loading.value = false
  }
}

function prepareChildFolder(parent: FolderItem) {
  if (parent.depth >= 3) {
    return
  }
  newFolderParentId.value = parent.id
  newFolderName.value = ''
  newFolderNameInput.value?.focus()
}

async function updateSelectedFolderExpiration() {
  if (!selectedFolder.value) {
    return
  }
  await api(`/api/folders/${selectedFolder.value.id}`, {
    method: 'PATCH',
    body: JSON.stringify({
      name: selectedFolder.value.name,
      expiresAt: dateInputToEpoch(selectedFolderExpiresAt.value),
    }),
  })
  await loadFolders()
}

async function moveFolder(folderId: string, parentId: string | null) {
  loading.value = true
  error.value = ''
  try {
    await api(`/api/folders/${folderId}`, {
      method: 'PATCH',
      body: JSON.stringify({ parentId }),
    })
    await loadFolders()
  } catch (err) {
    error.value = err instanceof Error ? err.message : '移动失败'
  } finally {
    loading.value = false
    clearFolderDrag()
  }
}

async function updateFileExpiration(file: SharedFile, event: Event) {
  const input = event.target as HTMLInputElement
  await api(`/api/files/${file.id}`, {
    method: 'PATCH',
    body: JSON.stringify({
      name: file.name,
      expiresAt: dateInputToEpoch(input.value),
    }),
  })
  await loadFiles()
}

async function upload() {
  if (!selectedFolderId.value || uploadFiles.value.length === 0) {
    return
  }

  const oversizedFile = uploadFiles.value.find((file) => file.size > uploadLimitFor(file))
  if (oversizedFile) {
    error.value = `${uploadFileDisplayName(oversizedFile)} 超过 ${formatSize(uploadLimitFor(oversizedFile))}，请移除后再上传。`
    return
  }

  loading.value = true
  error.value = ''
  uploadProgress.value = { uploaded: 0, total: uploadFiles.value.length }
  try {
    for (const file of uploadFiles.value) {
      if (isVideoFile(file)) {
        await uploadVideo(file)
      } else {
        const form = new FormData()
        form.set('folderId', selectedFolderId.value)
        form.set('file', file)
        await api('/api/files/upload', {
          method: 'POST',
          body: form,
          headers: {},
        })
      }
      if (uploadProgress.value) {
        uploadProgress.value.uploaded += 1
        uploadProgress.value.currentBytes = undefined
        uploadProgress.value.currentTotal = undefined
      }
    }

    clearUploadSelection()
    await loadFiles()
    await loadFolders()
  } catch (err) {
    const current = uploadFiles.value[uploadProgress.value?.uploaded ?? 0]
    const prefix = current ? `${uploadFileDisplayName(current)} 上传失败：` : ''
    error.value = `${prefix}${err instanceof Error ? err.message : '上传失败'}`
  } finally {
    loading.value = false
    uploadProgress.value = null
  }
}

async function createMarkdownFile() {
  if (!selectedFolderId.value || !newMarkdownName.value.trim()) {
    return
  }
  loading.value = true
  error.value = ''
  try {
    const created = await api<{ id: string }>('/api/files/markdown', {
      method: 'POST',
      body: JSON.stringify({
        folderId: selectedFolderId.value,
        name: newMarkdownName.value,
        content: `# ${newMarkdownName.value.replace(/\.(md|markdown)$/i, '')}\n\n`,
      }),
    })
    newMarkdownName.value = ''
    await loadFiles()
    router.push(`/reader/file/${created.id}?edit=1`)
  } catch (err) {
    error.value = err instanceof Error ? err.message : '新建 Markdown 失败'
  } finally {
    loading.value = false
  }
}

function openShareDialog(targetType: 'file' | 'folder', targetId: string, targetName: string) {
  pendingShare.value = { targetType, targetId, targetName }
  shareDuration.value = 1
  shareUnit.value = 'days'
  shareMessage.value = ''
  error.value = ''
}

function closeShareDialog() {
  pendingShare.value = null
  sharing.value = false
}

async function confirmShare() {
  if (!pendingShare.value) {
    return
  }
  if (shareDuration.value <= 0) {
    error.value = '分享有效期必须大于 0。'
    return
  }

  sharing.value = true
  error.value = ''
  try {
    const result = await api<{ publicUrl: string; expiresAt: number }>('/api/shares', {
      method: 'POST',
      body: JSON.stringify({
        targetType: pendingShare.value.targetType,
        targetId: pendingShare.value.targetId,
        duration: shareDuration.value,
        unit: shareUnit.value,
      }),
    })
    shareMessage.value = result.publicUrl
    try {
      await navigator.clipboard?.writeText(result.publicUrl)
    } catch {
      // 剪贴板权限不可用时，仍保留页面上的分享链接。
    }
  } catch (err) {
    error.value = err instanceof Error ? err.message : '创建分享失败'
  } finally {
    sharing.value = false
  }
}

async function trashFile(file: SharedFile) {
  await api(`/api/files/${file.id}/trash`, { method: 'POST' })
  await loadFiles()
}

function downloadFile(file: SharedFile) {
  const link = document.createElement('a')
  link.href = `/api/files/${file.id}/content?download=1`
  link.download = file.name
  document.body.append(link)
  link.click()
  link.remove()
}

async function trashFolder(folder: FolderItem) {
  await api(`/api/folders/${folder.id}/trash`, { method: 'POST' })
  if (selectedFolderId.value === folder.id) {
    selectedFolderId.value = ''
    files.value = []
  }
  await loadFolders()
}

function formatSize(size: number): string {
  if (size < 1024 * 1024) {
    return `${Math.round(size / 1024)} KB`
  }
  return `${(size / 1024 / 1024).toFixed(1)} MB`
}

function setUpload(event: Event) {
  const input = event.target as HTMLInputElement
  setUploadFiles(input.files ? Array.from(input.files) : [])
}

function setUploadFiles(files: File[]) {
  uploadFiles.value = files
    .filter((file) => file.name)
    .sort((left, right) => uploadFileDisplayName(left).localeCompare(uploadFileDisplayName(right), 'zh-Hans-CN'))
  uploadProgress.value = null

  if (fileUploadInput.value) {
    fileUploadInput.value.value = ''
  }
  if (folderUploadInput.value) {
    folderUploadInput.value.value = ''
  }

  const oversizedFile = uploadFiles.value.find((file) => file.size > uploadLimitFor(file))
  if (oversizedFile) {
    error.value = `${uploadFileDisplayName(oversizedFile)} 超过 ${formatSize(uploadLimitFor(oversizedFile))}。`
  } else {
    error.value = ''
  }
}

function clearUploadSelection() {
  uploadFiles.value = []
  if (fileUploadInput.value) {
    fileUploadInput.value.value = ''
  }
  if (folderUploadInput.value) {
    folderUploadInput.value.value = ''
  }
}

function isVideoFile(file: File): boolean {
  return file.name.toLowerCase().endsWith('.mp4') && (file.type === '' || file.type === 'video/mp4' || file.type === 'application/octet-stream')
}

function uploadLimitFor(file: File): number {
  return isVideoFile(file) ? maxVideoUploadBytes : maxUploadBytes
}

async function uploadVideo(file: File): Promise<void> {
  const header = new Uint8Array(await file.slice(0, 64).arrayBuffer())
  const started = await api<{ fileId: string; key: string; uploadId: string; partSize: number; partCount: number }>('/api/files/video/multipart', {
    method: 'POST',
    body: JSON.stringify({
      folderId: selectedFolderId.value,
      name: uploadFileDisplayName(file),
      size: file.size,
      mimeType: file.type,
      header: Array.from(header),
    }),
  })
  const parts: Array<{ partNumber: number; etag: string }> = []
  try {
    for (let index = 0; index < started.partCount; index += 1) {
      const partNumber = index + 1
      const chunk = file.slice(index * started.partSize, Math.min(file.size, (index + 1) * started.partSize))
      const part = await api<{ partNumber: number; etag: string }>(`/api/files/video/multipart/${started.uploadId}/parts/${partNumber}?key=${encodeURIComponent(started.key)}`, {
        method: 'PUT',
        body: chunk,
        headers: { 'Content-Type': 'application/octet-stream' },
      })
      parts.push(part)
      if (uploadProgress.value) {
        uploadProgress.value.currentBytes = Math.min(file.size, (index + 1) * started.partSize)
        uploadProgress.value.currentTotal = file.size
      }
    }
    await api(`/api/files/video/multipart/${started.uploadId}/complete`, {
      method: 'POST',
      body: JSON.stringify({
        key: started.key,
        fileId: started.fileId,
        folderId: selectedFolderId.value,
        name: uploadFileDisplayName(file),
        size: file.size,
        parts,
      }),
    })
  } catch (err) {
    await api(`/api/files/video/multipart/${started.uploadId}?key=${encodeURIComponent(started.key)}`, { method: 'DELETE' }).catch(() => undefined)
    throw err
  }
}

function uploadFileDisplayName(file: File): string {
  return file.webkitRelativePath || file.name
}

function dragOverUpload(event: DragEvent) {
  event.preventDefault()
  isUploadDragging.value = true
  if (event.dataTransfer) {
    event.dataTransfer.dropEffect = selectedFolderId.value ? 'copy' : 'none'
  }
}

async function dropUpload(event: DragEvent) {
  event.preventDefault()
  isUploadDragging.value = false
  const droppedFiles = event.dataTransfer?.files ? Array.from(event.dataTransfer.files) : []
  if (droppedFiles.length === 0) {
    return
  }
  if (!selectedFolderId.value) {
    error.value = '请先选择目标文件夹。'
    return
  }
  setUploadFiles(droppedFiles)
  await upload()
}

function formatFileKind(file: SharedFile): string {
  if (file.mime_type.startsWith('text/markdown')) {
    return 'Markdown'
  }
  if (file.mime_type === 'application/pdf') {
    return 'PDF'
  }
  if (file.mime_type.startsWith('image/')) {
    return '图片'
  }
  if (file.mime_type === 'video/mp4') {
    return 'MP4 视频'
  }
  if (isPresentationFile(file)) {
    return 'PPT'
  }
  if (isDocumentFile(file)) {
    return 'Word'
  }
  if (isSpreadsheetFile(file)) {
    return 'Excel'
  }
  return '文件'
}

function isPresentationFile(file: SharedFile): boolean {
  return file.mime_type === 'application/vnd.ms-powerpoint' || file.mime_type === 'application/vnd.openxmlformats-officedocument.presentationml.presentation'
}

function isDocumentFile(file: SharedFile): boolean {
  return file.mime_type === 'application/vnd.openxmlformats-officedocument.wordprocessingml.document'
}

function isSpreadsheetFile(file: SharedFile): boolean {
  return file.mime_type === 'application/vnd.ms-excel' || file.mime_type === 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'
}

function openDatePicker(event: MouseEvent) {
  const input = event.currentTarget as HTMLInputElement
  input.showPicker?.()
}

async function selectFolder(folder: FolderItem) {
  selectedFolderId.value = folder.id
  selectedFolderExpiresAt.value = epochToDateInput(folder.expires_at)
  filePage.value = 1
  await loadFiles()
}

async function changeFilePage(delta: number) {
  const nextPage = filePage.value + delta
  const lastPage = Math.max(Math.ceil(totalFiles.value / filePageSize), 1)
  if (nextPage < 1 || nextPage > lastPage) {
    return
  }
  filePage.value = nextPage
  await loadFiles()
}

function startFolderDrag(folder: FolderItem, event: DragEvent) {
  draggedFolderId.value = folder.id
  event.dataTransfer?.setData('text/plain', folder.id)
  if (event.dataTransfer) {
    event.dataTransfer.effectAllowed = 'move'
  }
}

function clearFolderDrag() {
  draggedFolderId.value = null
  dropTarget.value = null
  dragOverRoot.value = false
}

function canDropFolder(targetParentId: string | null, targetFolderId: string | null = null): boolean {
  const movingId = draggedFolderId.value
  if (!movingId) {
    return false
  }
  if (movingId === targetParentId || movingId === targetFolderId) {
    return false
  }

  const moving = folderById.value.get(movingId)
  if (!moving || moving.parent_id === targetParentId) {
    return false
  }

  let current = targetParentId ? folderById.value.get(targetParentId) : null
  while (current) {
    if (current.id === movingId) {
      return false
    }
    current = current.parent_id ? folderById.value.get(current.parent_id) ?? null : null
  }

  return targetDepth(targetParentId) + maxDescendantDepthOffset(movingId) <= 3
}

function maxDescendantDepthOffset(folderId: string): number {
  const base = folderById.value.get(folderId)
  if (!base) {
    return 0
  }

  let maxDepth = base.depth
  const stack = [folderId]
  while (stack.length > 0) {
    const parentId = stack.pop()
    for (const folder of folders.value) {
      if (folder.parent_id === parentId) {
        maxDepth = Math.max(maxDepth, folder.depth)
        stack.push(folder.id)
      }
    }
  }
  return maxDepth - base.depth
}

function targetDepth(parentId: string | null): number {
  if (!parentId) {
    return 1
  }
  const parent = folderById.value.get(parentId)
  return parent ? parent.depth + 1 : 4
}

function dragOverFolder(folder: FolderItem, event: DragEvent) {
  const position = getDropPosition(event)
  const parentId = position === 'inside' ? folder.id : folder.parent_id
  if (!canDropFolder(parentId, folder.id)) {
    dropTarget.value = null
    return
  }
  event.preventDefault()
  dropTarget.value = { folderId: folder.id, position }
  dragOverRoot.value = false
  if (event.dataTransfer) {
    event.dataTransfer.dropEffect = 'move'
  }
}

async function dropOnFolder(folder: FolderItem) {
  const position = dropTarget.value?.folderId === folder.id ? dropTarget.value.position : 'inside'
  const parentId = position === 'inside' ? folder.id : folder.parent_id
  if (!draggedFolderId.value || !canDropFolder(parentId, folder.id)) {
    clearFolderDrag()
    return
  }
  await moveFolder(draggedFolderId.value, parentId)
}

function getDropPosition(event: DragEvent): DropPosition {
  const row = event.currentTarget as HTMLElement
  const rect = row.getBoundingClientRect()
  const offsetY = event.clientY - rect.top
  if (offsetY < rect.height * 0.28) {
    return 'before'
  }
  if (offsetY > rect.height * 0.72) {
    return 'after'
  }
  return 'inside'
}

function isDropTarget(folder: FolderItem, position: DropPosition): boolean {
  return dropTarget.value?.folderId === folder.id && dropTarget.value.position === position
}

function dragOverRootDropZone(event: DragEvent) {
  if (!canDropFolder(null)) {
    dragOverRoot.value = false
    return
  }
  event.preventDefault()
  dropTarget.value = null
  dragOverRoot.value = true
  if (event.dataTransfer) {
    event.dataTransfer.dropEffect = 'move'
  }
}

async function dropOnRoot() {
  if (!draggedFolderId.value || !canDropFolder(null)) {
    clearFolderDrag()
    return
  }
  await moveFolder(draggedFolderId.value, null)
}
</script>

<template>
  <section class="workspace">
    <header class="page-header">
      <div>
        <p class="eyebrow">文件库</p>
        <h1>文档在线阅读</h1>
      </div>
    </header>

    <p v-if="error" class="form-message">{{ error }}</p>

    <div class="split-layout">
      <section class="panel folder-panel">
        <div class="panel-title">
          <h2>文件夹</h2>
          <span>最多 3 级</span>
        </div>

        <form class="compact-form" @submit.prevent="createFolder">
          <input ref="newFolderNameInput" v-model="newFolderName" placeholder="新文件夹名称，例如 2026-06-19" />
          <select v-model="newFolderParentId">
            <option value="">根目录</option>
            <option v-for="folder in parentOptions" :key="folder.id" :value="folder.id">
              {{ '　'.repeat(folder.depth - 1) }}{{ folder.name }}
            </option>
          </select>
          <input
            v-model="newFolderExpiresAt"
            type="date"
            placeholder="文件夹有效期"
            title="文件夹有效期"
            @click="openDatePicker"
          />
          <button class="primary-button" type="submit" :disabled="loading">
            <FolderPlus :size="16" />
            新建
          </button>
        </form>

        <div
          class="folder-list"
          :class="{ 'drop-root-active': dragOverRoot }"
          @dragover.self="dragOverRootDropZone"
          @dragleave.self="dragOverRoot = false"
          @drop.self="dropOnRoot"
        >
          <ul class="tree-list">
            <li v-for="folder in folderTree" :key="folder.id" class="tree-item">
              <div class="folder-row-shell">
                <button
                  class="folder-row"
                  :class="{ active: folder.id === selectedFolderId, dragging: folder.id === draggedFolderId, 'drop-target': isDropTarget(folder, 'inside'), 'drop-before': isDropTarget(folder, 'before'), 'drop-after': isDropTarget(folder, 'after') }"
                  draggable="true"
                  @dragstart="startFolderDrag(folder, $event)"
                  @dragover="dragOverFolder(folder, $event)"
                  @dragleave="dropTarget = null"
                  @dragend="clearFolderDrag"
                  @drop.stop="dropOnFolder(folder)"
                  @click="selectFolder(folder)"
                >
                  <span class="folder-name">
                    <Folder :size="16" />
                    {{ folder.name }}
                  </span>
                  <small>{{ formatDate(folder.expires_at) }}</small>
                  <span class="folder-count">{{ folder.file_count ?? 0 }}</span>
                </button>
                <button class="folder-add-button" type="button" title="新增子文件夹" @click.stop="prepareChildFolder(folder)">
                  <Plus :size="16" />
                </button>
              </div>

              <ul v-if="folder.children.length" class="tree-list tree-children">
                <li v-for="child in folder.children" :key="child.id" class="tree-item">
                  <div class="folder-row-shell">
                    <button
                      class="folder-row"
                      :class="{ active: child.id === selectedFolderId, dragging: child.id === draggedFolderId, 'drop-target': isDropTarget(child, 'inside'), 'drop-before': isDropTarget(child, 'before'), 'drop-after': isDropTarget(child, 'after') }"
                      draggable="true"
                      @dragstart="startFolderDrag(child, $event)"
                      @dragover="dragOverFolder(child, $event)"
                      @dragleave="dropTarget = null"
                      @dragend="clearFolderDrag"
                      @drop.stop="dropOnFolder(child)"
                      @click="selectFolder(child)"
                    >
                      <span class="folder-name">
                        <Folder :size="16" />
                        {{ child.name }}
                      </span>
                      <small>{{ formatDate(child.expires_at) }}</small>
                      <span class="folder-count">{{ child.file_count ?? 0 }}</span>
                    </button>
                    <button class="folder-add-button" type="button" title="新增子文件夹" @click.stop="prepareChildFolder(child)">
                      <Plus :size="16" />
                    </button>
                  </div>

                  <ul v-if="child.children.length" class="tree-list tree-children">
                    <li v-for="grandchild in child.children" :key="grandchild.id" class="tree-item">
                      <button
                        class="folder-row"
                        :class="{ active: grandchild.id === selectedFolderId, dragging: grandchild.id === draggedFolderId, 'drop-target': isDropTarget(grandchild, 'inside'), 'drop-before': isDropTarget(grandchild, 'before'), 'drop-after': isDropTarget(grandchild, 'after') }"
                        draggable="true"
                        @dragstart="startFolderDrag(grandchild, $event)"
                        @dragover="dragOverFolder(grandchild, $event)"
                        @dragleave="dropTarget = null"
                        @dragend="clearFolderDrag"
                        @drop.stop="dropOnFolder(grandchild)"
                        @click="selectFolder(grandchild)"
                      >
                        <span class="folder-name">
                          <Folder :size="16" />
                          {{ grandchild.name }}
                        </span>
                        <small>{{ formatDate(grandchild.expires_at) }}</small>
                        <span class="folder-count">{{ grandchild.file_count ?? 0 }}</span>
                      </button>
                    </li>
                  </ul>
                </li>
              </ul>
            </li>
          </ul>
        </div>
      </section>

      <section class="panel file-panel">
        <div class="panel-title">
          <div>
            <h2>{{ selectedFolder?.name ?? '请选择文件夹' }}</h2>
            <span>{{ selectedFolder ? `有效期：${formatDate(selectedFolder.expires_at)}` : '选择文件夹后上传文档' }}</span>
          </div>
          <button v-if="selectedFolder" class="danger-button" type="button" @click="trashFolder(selectedFolder)">移入回收站</button>
        </div>

        <form v-if="selectedFolder" class="inline-form" @submit.prevent="updateSelectedFolderExpiration">
          <input
            v-model="selectedFolderExpiresAt"
            type="date"
            placeholder="文件夹有效期"
            title="文件夹有效期"
            @click="openDatePicker"
          />
          <button class="primary-button" type="submit">保存有效期</button>
        </form>

        <form v-if="selectedFolder" class="markdown-create-form" @submit.prevent="createMarkdownFile">
          <input v-model="newMarkdownName" placeholder="新建 Markdown，例如 会议纪要.md" />
          <button class="primary-button" type="submit" :disabled="loading || !newMarkdownName.trim()">新建 MD</button>
        </form>

        <button v-if="selectedFolder" class="text-button share-folder-button" type="button" @click="openShareDialog('folder', selectedFolder.id, selectedFolder.name)">分享文件夹</button>

        <form
          class="upload-bar"
          :class="{ 'upload-bar-dragging': isUploadDragging }"
          @submit.prevent="upload"
          @dragover="dragOverUpload"
          @dragleave="isUploadDragging = false"
          @drop="dropUpload"
        >
          <div class="upload-pickers">
            <label class="upload-picker">
              <input ref="fileUploadInput" type="file" :accept="acceptedFileTypes" @change="setUpload" />
              选择文件
            </label>
            <label class="upload-picker">
              <input ref="folderUploadInput" type="file" webkitdirectory directory multiple @change="setUpload" />
              选择文件夹
            </label>
          </div>
          <button class="primary-button" type="submit" :disabled="!selectedFolderId || uploadFiles.length === 0 || loading">
            <Upload :size="16" />
            {{ uploadProgress ? uploadProgressLabel : '上传文档' }}
          </button>
          <strong v-if="uploadProgress" class="upload-warning">上传中，请不要离开页面</strong>
          <span class="upload-hint">{{ uploadSelectionText }}</span>
        </form>

        <div class="file-toolbar">
          <input v-model="fileQuery" type="search" placeholder="按文件名查询" aria-label="按文件名查询" />
          <span>{{ totalFiles }} 个文件</span>
        </div>

        <div class="file-table">
          <div class="file-table-head">
            <span>文件名</span>
            <span>大小</span>
            <span>有效期</span>
            <span>操作</span>
          </div>
          <div v-for="file in files" :key="file.id" class="file-row">
            <span :title="file.name">{{ file.name }}</span>
            <span>{{ formatFileKind(file) }} · {{ formatSize(file.size) }}</span>
            <input
              class="table-input"
              type="date"
              :value="epochToDateInput(file.expires_at)"
              placeholder="文件夹有效期"
              title="文件夹有效期"
              @click="openDatePicker"
              @change="updateFileExpiration(file, $event)"
            />
            <div class="row-actions">
              <button class="text-button" type="button" @click="router.push(`/reader/file/${file.id}`)">阅读</button>
              <button class="text-button" type="button" @click="openShareDialog('file', file.id, file.name)">分享</button>
              <button class="text-button" type="button" @click="downloadFile(file)">
                <Download :size="14" />
                下载
              </button>
              <button class="text-button danger-text" type="button" @click="trashFile(file)">回收</button>
            </div>
          </div>
          <div class="table-pagination">
            <button class="text-button" type="button" :disabled="filePage <= 1" @click="changeFilePage(-1)">上一页</button>
            <span>第 {{ filePage }} 页 · {{ (filePage - 1) * filePageSize + files.length }} / {{ totalFiles }}</span>
            <button
              class="text-button"
              type="button"
              :disabled="(filePage - 1) * filePageSize + files.length >= totalFiles"
              @click="changeFilePage(1)"
            >
              下一页
            </button>
          </div>
          <p v-if="selectedFolderId && files.length === 0" class="empty-state">{{ fileQuery.trim() ? '没有找到匹配的文件。' : '当前文件夹还没有可阅读文档。' }}</p>
        </div>
      </section>
    </div>

    <div v-if="pendingShare" class="modal-backdrop" role="presentation" @click.self="closeShareDialog">
      <section class="modal-panel" role="dialog" aria-modal="true" aria-labelledby="share-dialog-title">
        <header class="modal-header">
          <div>
            <p class="eyebrow">分享</p>
            <h2 id="share-dialog-title">{{ pendingShare.targetType === 'file' ? '分享文件' : '分享文件夹' }}</h2>
          </div>
          <button class="icon-button" type="button" title="关闭" aria-label="关闭" @click="closeShareDialog">×</button>
        </header>

        <p class="modal-target" :title="pendingShare.targetName">{{ pendingShare.targetName }}</p>

        <div class="share-controls">
          <span>有效期</span>
          <input v-model.number="shareDuration" type="number" min="1" aria-label="分享有效期" />
          <select v-model="shareUnit" aria-label="分享有效期单位">
            <option value="days">天</option>
            <option value="hours">小时</option>
          </select>
        </div>

        <p v-if="error" class="form-message">{{ error }}</p>
        <div v-if="shareMessage" class="share-result">
          <span>分享链接</span>
          <input :value="shareMessage" readonly aria-label="分享链接" />
          <a class="text-button" :href="shareMessage" target="_blank" rel="noreferrer">打开</a>
        </div>

        <footer class="modal-actions">
          <button class="text-button" type="button" @click="closeShareDialog">取消</button>
          <button class="primary-button" type="button" :disabled="sharing" @click="confirmShare">{{ shareMessage ? '重新生成' : '确定' }}</button>
        </footer>
      </section>
    </div>
  </section>
</template>
