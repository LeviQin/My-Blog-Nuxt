<template>
  <div v-if="article" class="container post-page">
    <div v-if="isPreview" class="preview-banner" role="status">
      <strong>预览模式</strong>
      <span>当前内容仅供查看，不会计入阅读量，也不会公开展示。</span>
    </div>
    <LifeMomentCard
      v-if="isLifeMoment"
      class="life-moment-detail"
      data-reading-scope
      detail
      :article="article"
      :tags="tags"
      :images="lifeMomentImages"
      :author-name="settings.blog_name"
      :author-image="settings.blog_logo"
      @image-click="openMomentImage"
    >
      <template #content>
        <template v-if="article.life_moment_text !== undefined">
          <h1 class="sr-only">{{ article.title }}</h1>
          <p v-if="article.life_moment_text.trim()" class="moment-detail-text">{{ article.life_moment_text }}</p>
        </template>
        <div v-else class="moment-detail-legacy">
          <h1>{{ article.title }}</h1>
          <p v-if="legacyMomentDescription" class="moment-detail-description">{{ legacyMomentDescription }}</p>
          <MarkdownBody ref="markdownBody" :source="article.content" :enable-image-preview="true" @image-click="openImageFromBody" />
        </div>
      </template>
      <template #footer>
        <div ref="completionMarker" class="article-completion-marker" data-reading-end aria-hidden="true"></div>
        <footer class="moment-detail-footer">
          <time :datetime="article.published_at || article.updated_at">{{ articleDate(article.published_at || article.updated_at) }}</time>
          <div v-if="!isPreview" class="moment-detail-actions">
            <button class="moment-like" type="button" :class="{ liked }" :aria-pressed="liked" :disabled="liked || liking" @click="likeArticle">
              <UiIcon name="heart" /> {{ liked ? '已点赞' : '点赞' }} · {{ article.likes + likeIncrease }}
            </button>
            <NuxtLink to="/guestbook">联系站长</NuxtLink>
          </div>
          <p v-if="likeError" class="moment-like-error" role="status">点赞失败，请重试</p>
        </footer>
        <NuxtLink class="moment-back" to="/category/daily"><UiIcon name="arrow-left" /> 返回生活碎片</NuxtLink>
      </template>
    </LifeMomentCard>
    <article v-else data-reading-scope>
      <header class="post-header post-reveal">
        <div class="article-meta"><span v-if="isPinnedArticle(article)" class="article-pin" aria-label="置顶文章">置顶</span><time :datetime="article.published_at || article.updated_at">{{ articleDate(article.published_at || article.updated_at) }}</time><span v-if="categoryLabel">{{ categoryLabel }}</span><span>{{ article.view_count }} 次阅读</span></div>
        <h1>{{ article.title }}</h1>
        <p>{{ article.article_description }}</p>
        <div v-if="visibleTags.length" class="tag-row"><template v-for="tag in visibleTags" :key="tag.id || tag.name"><NuxtLink v-if="tag.href" class="tag" :to="tag.href"># {{ tag.name }}</NuxtLink><span v-else class="tag"># {{ tag.name }}</span></template></div>
      </header>
      <button v-if="coverImage" class="post-cover-trigger post-reveal post-reveal--cover" type="button" aria-label="查看文章封面大图" @click="openCoverImage"><img class="post-cover" :src="coverImage" :alt="article.title" width="1200" height="640" decoding="async" @error="onCoverError"></button>
      <div class="post-layout post-reveal post-reveal--layout">
        <aside class="toc-card" aria-label="文章目录">
          <p class="card-kicker">on this page</p>
          <a v-for="heading in headings" :key="heading.id" :class="[`toc-level-${heading.level}`, { active: activeHeading === heading.id }]" :href="`#${heading.id}`" :aria-current="activeHeading === heading.id ? 'location' : undefined" @click="scrollToHeading($event, heading.id)">{{ heading.text }}</a>
        </aside>
        <div class="post-content"><MarkdownBody ref="markdownBody" :source="article.content" :omit-first-image-src="coverImage" :enable-image-preview="true" @image-click="openImageFromBody" /><div ref="completionMarker" class="article-completion-marker" data-reading-end aria-hidden="true"></div><div v-if="!isPreview" class="post-actions"><div class="post-action-group"><button class="button like-button" :class="{ liked }" type="button" :disabled="liked || liking" @click="likeArticle">{{ liked ? '已喜欢' : '喜欢这篇' }} · {{ article.likes + likeIncrease }}</button><ArticleShare :url="shareUrl" /></div><span class="reading-note">阅读进度 {{ progress }}%</span></div><Transition name="read-stamp"><div v-if="hasCompletedReading" class="read-complete-stamp" role="status" aria-live="polite"><img src="/images/ui/handmade/bookmark.webp" alt="" width="34" height="48" decoding="async"><div><strong>已读</strong><span>这一页被你认真翻完了</span></div></div></Transition></div>
      </div>
    </article>
    <section v-if="!isLifeMoment && relatedArticles.length" class="post-related" aria-label="继续阅读">
      <SectionHeading eyebrow="read next">你可能还会喜欢</SectionHeading>
      <div class="article-grid post-related-grid">
        <ArticleCard v-for="related in relatedArticles" :key="related.id" :article="related" :tags="tags" :category-names="categoryNames" />
      </div>
    </section>
    <section v-if="!isLifeMoment" class="post-comments"><SectionHeading eyebrow="private note">交流</SectionHeading><p class="page-lead">文章暂不开放公开评论。如果你有想法、问题或建议，欢迎私下联系站长。</p><NuxtLink class="button primary" to="/guestbook">联系站长 <UiIcon name="arrow-right" /></NuxtLink></section>
    <nav v-if="!isLifeMoment" class="neighbor-nav" aria-label="相邻文章"><NuxtLink v-if="previous" :to="`/posts/${previous.id}`"><UiIcon name="arrow-left" /> {{ previous.title }}</NuxtLink><span v-else /><NuxtLink v-if="next" :to="`/posts/${next.id}`">{{ next.title }} <UiIcon name="arrow-right" /></NuxtLink></nav>
    <ImageLightbox :open="Boolean(lightboxImage)" :images="lightboxImages" :index="lightboxIndex" :dialog-label="isLifeMoment ? '查看生活碎片大图' : '查看文章大图'" @close="closeImage" @change="changeLightbox" />
  </div>
</template>

<script setup lang="ts">
import type { Category, Tag } from '~/types/api'
import { articleDate, articleImage, dedupeGalleryImages, isPinnedArticle, markdownHeadings, resolveArticleTags } from '~/utils/article'
import { isMarkdownOpeningExcerpt, renderMarkdown } from '~/utils/markdown'

const route = useRoute()
const api = useBlogApi()
const id = Number(route.params.id)
const previewToken = typeof route.query.preview === 'string' ? route.query.preview.trim() : ''
const isPreview = Boolean(previewToken)
type GalleryImage = { src: string; alt: string }
const likedIds = useCookie<number[]>('liked-posts', { default: () => [] })
const liked = computed(() => likedIds.value.includes(id))
const liking = ref(false)
const likeIncrease = ref(0)
const likeError = ref(false)
const coverImageFailed = ref(false)
const activeHeading = ref('')
const markdownBody = ref<{ getImages: () => GalleryImage[] }>()
const lightboxImages = ref<GalleryImage[]>([])
const lightboxIndex = ref(0)
const lightboxImage = computed(() => lightboxImages.value[lightboxIndex.value])
let headingObserver: IntersectionObserver | null = null

const { data, error } = await useAsyncData(`post-${id}${isPreview ? '-preview' : ''}`, async () => {
  const [article, all, tags, categories] = await Promise.all([
    api.article(id, isPreview ? { preview: previewToken } : {}),
    isPreview ? Promise.resolve([]) : api.articles(),
    api.tags(),
    api.categories().catch(() => []),
  ])
  return { article, all, tags, categories }
})
if (error.value) throw error.value

const article = computed(() => data.value?.article)
const { settings } = useSiteSettings()
const config = useRuntimeConfig()
const shareUrl = computed(() => `${String(config.public.siteUrl || '').replace(/\/$/, '')}/posts/${id}`)
const coverImage = computed(() => {
  if (coverImageFailed.value) return ''
  const image = articleImage(article.value)
  return /default/i.test(image) ? '' : image
})
const headings = computed(() => markdownHeadings(article.value?.content || ''))
const tags = computed(() => (data.value?.tags || []) as Tag[])
const categoryNames = computed(() => new Map(((data.value?.categories || []) as Category[]).map((category) => [String(category.id), category.name || category.category_name || category.slug])))
const categoryLabel = computed(() => categoryNames.value.get(String(article.value?.category)) || (/^\d+$/.test(String(article.value?.category || '')) ? '' : String(article.value?.category || '').trim()))
const isLifeMoment = computed(() => (data.value?.categories || []).some(category =>
  category.slug === 'daily' && String(category.id) === String(article.value?.category),
))
const legacyMomentDescription = computed(() => {
  const description = article.value?.article_description?.trim()
  if (!description || description === article.value?.title?.trim()) return ''
  return isMarkdownOpeningExcerpt(article.value?.content || '', description) ? '' : description
})
const lifeMomentImages = computed(() => {
  if (!isLifeMoment.value || !article.value) return []
  if (article.value.life_moment_text !== undefined) return article.value.gallery_images || []
  const cover = coverImage.value
  if (!cover) return []
  const bodyImages = Array.from(renderMarkdown(article.value.content).matchAll(/<img\b[^>]*\bsrc="([^"]+)"/g), match => (match[1] || '').replace(/&amp;/g, '&'))
  const distinctImages = dedupeGalleryImages(bodyImages)
  return dedupeGalleryImages([...distinctImages, cover]).length > distinctImages.length ? [cover] : []
})
const visibleTags = computed(() => resolveArticleTags(article.value?.article_tags, tags.value))
const allArticles = computed(() => data.value?.all || [])
const relatedArticles = computed(() => {
  if (isPreview || !article.value) return []

  const tagKey = (tag: { id?: string; name: string }) => tag.id ? `id:${tag.id}` : `name:${tag.name.trim().toLowerCase()}`
  const currentTagKeys = new Set(visibleTags.value.map(tagKey))
  const currentCategory = String(article.value.category || '').trim()

  return allArticles.value
    .filter((candidate) => candidate.id !== id)
    .map((candidate) => {
      const sharedTags = resolveArticleTags(candidate.article_tags, tags.value)
        .filter((tag) => currentTagKeys.has(tagKey(tag))).length
      const sameCategory = Boolean(currentCategory && String(candidate.category || '').trim() === currentCategory)
      const timestamp = new Date(candidate.published_at || candidate.updated_at).getTime()
      return { candidate, score: sharedTags * 3 + (sameCategory ? 2 : 0), timestamp: Number.isNaN(timestamp) ? 0 : timestamp }
    })
    .filter((item) => item.score > 0)
    .sort((a, b) => b.score - a.score || b.timestamp - a.timestamp || b.candidate.id - a.candidate.id)
    .slice(0, 3)
    .map((item) => item.candidate)
})
const index = computed(() => allArticles.value.findIndex((item) => item.id === id))
const previous = computed(() => index.value > 0 ? allArticles.value[index.value - 1] : undefined)
const next = computed(() => index.value >= 0 ? allArticles.value[index.value + 1] : undefined)
const progress = useReadingProgress()
const hasCompletedReading = ref(false)
const completionMarker = ref<HTMLElement>()
const { completeArticle } = useReadingRewards()
const { track } = useAnalytics()
let completionObserver: IntersectionObserver | null = null
let engagementTimer: ReturnType<typeof setTimeout> | null = null
let engagementTracked = false

function trackEngagement() {
  if (isPreview || engagementTracked) return
  engagementTracked = true
  track('article_engaged', { article_id: id, page_path: route.path })
}

function onCoverError(event: Event) {
  const image = event.currentTarget as HTMLImageElement
  image.onerror = null
  coverImageFailed.value = true
}
function openGallery(images: GalleryImage[], index: number) {
  if (!images.length) return
  lightboxImages.value = images
  lightboxIndex.value = Math.min(Math.max(index, 0), images.length - 1)
}
function openImageFromBody(payload: { image: GalleryImage; images: GalleryImage[]; index: number }) {
  const cover = isLifeMoment.value ? lifeMomentImages.value[0] : coverImage.value
  const images = cover
    ? [{ src: cover, alt: article.value?.title || '文章封面' }, ...payload.images]
    : payload.images
  openGallery(images, payload.index + (cover ? 1 : 0))
}
function openMomentImage(payload: { images: GalleryImage[]; index: number }) {
  openGallery([...payload.images, ...(markdownBody.value?.getImages() || [])], payload.index)
}
function openCoverImage() {
  if (!coverImage.value) return
  openGallery([
    { src: coverImage.value, alt: article.value?.title || '文章封面' },
    ...(markdownBody.value?.getImages() || []),
  ], 0)
}
function changeLightbox(index: number) {
  if (index >= 0 && index < lightboxImages.value.length) lightboxIndex.value = index
}
function closeImage() {
  lightboxImages.value = []
  lightboxIndex.value = 0
}
async function likeArticle() {
  if (isPreview || liked.value || liking.value) return
  liking.value = true
  likeError.value = false
  try {
    await api.like(id)
    likedIds.value = [...likedIds.value, id]
    likeIncrease.value = 1
  } catch {
    likeError.value = true
  } finally {
    liking.value = false
  }
}

watch(progress, (value) => {
  if (!isPreview && value >= 100) {
    hasCompletedReading.value = true
    trackEngagement()
  }
})

function observeHeadings() {
  if (!import.meta.client) return
  const elements = headings.value.map((heading) => document.getElementById(heading.id)).filter(Boolean) as HTMLElement[]
  activeHeading.value = elements[0]?.id || ''
  headingObserver?.disconnect()
  if (!elements.length) return
  headingObserver = new IntersectionObserver((entries) => {
    const activeEntry = entries
      .filter((entry) => entry.isIntersecting)
      .sort((a, b) => a.boundingClientRect.top - b.boundingClientRect.top)[0]
    if (activeEntry) activeHeading.value = (activeEntry.target as HTMLElement).id
  }, { rootMargin: '-110px 0px -65% 0px', threshold: 0 })
  elements.forEach((element) => headingObserver?.observe(element))
}

function scrollToHeading(event: MouseEvent, headingId: string) {
  event.preventDefault()
  const element = document.getElementById(headingId)
  if (!element) return
  activeHeading.value = headingId
  element.scrollIntoView({ behavior: 'smooth', block: 'start' })
  history.replaceState(null, '', `#${headingId}`)
}

onMounted(() => {
  if (!isPreview) {
    track('article_view', { article_id: id, page_path: route.path })
    engagementTimer = setTimeout(trackEngagement, 30000)
  }
  nextTick(() => {
    if (!isLifeMoment.value) observeHeadings()
    if (!isPreview && completionMarker.value) {
      completionObserver = new IntersectionObserver(([entry]) => {
        if (!entry?.isIntersecting || hasCompletedReading.value) return
        hasCompletedReading.value = true
        trackEngagement()
        completeArticle(id)
        completionObserver?.disconnect()
      }, { threshold: 0.1 })
      completionObserver.observe(completionMarker.value)
    }
  })
})
onBeforeUnmount(() => { headingObserver?.disconnect(); completionObserver?.disconnect(); if (engagementTimer) clearTimeout(engagementTimer) })

useBlogSeo({
  title: () => article.value?.title || '文章',
  description: () => article.value?.article_description || '',
  image: coverImage,
  type: 'article',
  publishedTime: () => article.value?.published_at,
  modifiedTime: () => article.value?.content_updated_at,
  keywords: () => visibleTags.value.map(tag => tag.name).join(', '),
  robots: () => isPreview ? 'noindex,nofollow,noarchive' : undefined,
  breadcrumbs: () => [
    { name: '首页', path: '/' },
    { name: '全部文章', path: '/articles' },
    ...(article.value ? [{ name: article.value.title, path: `/posts/${article.value.id}` }] : []),
  ],
})
</script>

<style scoped>
.life-moment-detail {
  width: min(100%, 730px);
  margin: 0 auto;
  padding: clamp(16px, 4vw, 38px);
  border: 1px solid var(--line);
  border-radius: 18px 28px 18px 23px;
  background: var(--card);
}

.life-moment-detail :deep(.life-moment-author) { font-size: 1.08rem; }

.moment-detail-text {
  max-width: 68ch;
  margin: 6px 0 0;
  font-size: 1rem;
  line-height: 1.85;
  overflow-wrap: anywhere;
  white-space: pre-wrap;
}

.moment-detail-legacy { min-width: 0; }

.moment-detail-legacy h1 {
  margin: 6px 0 9px;
  font: 700 clamp(1.25rem, 3vw, 1.65rem)/1.35 var(--serif);
}

.moment-detail-description {
  margin: 0 0 12px;
  color: var(--muted);
  line-height: 1.7;
}

.moment-detail-footer {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding-top: 12px;
  margin-top: 14px;
  border-top: 1px solid var(--line);
  color: var(--muted);
  font-size: .8rem;
}

.moment-detail-actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 6px 12px;
}

.moment-detail-actions a,
.moment-like {
  display: inline-flex;
  align-items: center;
  min-height: 36px;
  gap: 5px;
  color: var(--forest);
  font: inherit;
}

.moment-like {
  padding: 2px 9px;
  border: 1px solid var(--line);
  border-radius: 9px;
  background: var(--paper-deep);
  cursor: pointer;
}

.moment-like.liked { background: color-mix(in srgb, var(--sage) 18%, var(--card)); }
.moment-like:disabled { cursor: default; }

.moment-like-error {
  width: 100%;
  margin: 0;
}

.moment-back {
  display: inline-flex;
  align-items: center;
  min-height: 36px;
  gap: 6px;
  margin-top: 10px;
  color: var(--forest);
  font-size: .83rem;
}

@media (max-width: 500px) {
  .life-moment-detail:not(.life-moment--anonymous) {
    grid-template-columns: 37px minmax(0, 1fr);
    gap: 10px;
  }

  .life-moment-detail :deep(.life-moment-avatar) {
    width: 37px;
    height: 37px;
  }
}
.preview-banner {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 18px;
  padding: 12px 16px;
  border: 1px solid rgba(183, 132, 72, 0.28);
  border-radius: 12px;
  color: #7f5d36;
  background: rgba(255, 248, 232, 0.92);
  font-size: 14px;
}

.preview-banner strong {
  color: #9b6424;
}
</style>
