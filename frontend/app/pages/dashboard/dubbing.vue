<script setup lang="ts">
import DubbingForm from '~/components/dubbing/DubbingForm.vue'
import DubbingResult from '~/components/dubbing/DubbingResult.vue'
import DubbingHistory from '~/components/dubbing/DubbingHistory.vue'
import type { PrivacyDeletion } from '~/types/privacy'
definePageMeta({ layout: 'dashboard', title: 'Dubbing' })
const features = useFeatures()
const activityTitle = computed(() => [features.enabled('audio_dubbing') ? 'Audio dubbing' : '', features.enabled('video_dubbing') ? 'Video dubbing' : '', features.enabled('subtitles') ? 'Subtitles' : ''].filter(Boolean).join(' · '))
const workflow = useDubbingWorkflow()
const resultPanel = useTemplateRef<HTMLElement>('resultPanel')
watch(() => workflow.record.value?.id, async (id) => {
  if (!id) return
  await nextTick()
  resultPanel.value?.focus({ preventScroll: true })
  resultPanel.value?.scrollIntoView({ behavior: window.matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth', block: 'start' })
}, { flush: 'post' })
const deletionRequested = ref(false)
function deletion(item: PrivacyDeletion) { deletionRequested.value = true; void workflow.remove(item.resourceId) }
</script>
<template>
  <div class="space-y-7">
    <header v-if="features.dubbing.value"><p class="text-xs font-semibold uppercase tracking-widest text-indigo-600">Make your voice travel</p><h1 class="mt-2 text-3xl font-semibold tracking-tight text-slate-900">{{ activityTitle }}</h1><p class="mt-3 max-w-2xl text-sm leading-relaxed text-slate-500">Choose an available tool for your next project.</p></header>
    <p v-if="deletionRequested" class="rounded-xl bg-indigo-50 p-4 text-sm text-indigo-700" role="status">Deletion requested. <NuxtLink to="/dashboard/settings#privacy" class="font-semibold underline">Follow cleanup progress</NuxtLink></p>
    <div class="grid items-start gap-6 xl:grid-cols-2"><DubbingForm v-if="features.dubbing.value" v-model:name="workflow.name.value" v-model:source="workflow.sourceLanguage.value" v-model:target="workflow.targetLanguage.value" :workflow="workflow" /><div ref="resultPanel" tabindex="-1" role="region" aria-label="Task result" class="scroll-mt-24 rounded-2xl focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-indigo-500"><DubbingResult :record="workflow.record.value" :opening="workflow.opening.value" :busy="workflow.busy.value" @retry="workflow.retryExports" @refresh="workflow.record.value && workflow.refresh(workflow.record.value.id)" @deletion="deletion" /></div></div>
    <DubbingHistory v-if="features.dubbing.value" :version="workflow.historyVersion.value" :languages="workflow.languages.value" @deletion="deletion" />
  </div>
</template>
