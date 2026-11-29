<script setup lang="ts">
import PrivacyDeleteAction from './PrivacyDeleteAction.vue'
import type { PrivacyDeletion, PrivacyResource } from '~/types/privacy'

withDefaults(defineProps<{ resourceType: PrivacyResource; resourceId: string; name: string; projectLabel: string; disabled?: boolean; source?: boolean }>(), { disabled: false, source: false })
const emit = defineEmits<{ accepted: [record: PrivacyDeletion]; completed: [record: PrivacyDeletion] }>()
</script>

<template>
  <section class="mt-6 overflow-hidden rounded-xl border border-slate-200" aria-label="Manage files">
    <div class="border-b border-slate-100 bg-slate-50 px-4 py-3"><h3 class="text-sm font-semibold text-slate-700">Manage files</h3><p class="mt-1 text-xs text-slate-500">Choose what to remove. You’ll confirm before anything is deleted.</p></div>
    <div class="divide-y divide-slate-100">
      <div v-if="source" class="flex items-center justify-between gap-4 px-4 py-3">
        <div class="min-w-0"><p class="text-sm font-medium text-slate-700">Source file</p><p class="mt-1 text-xs leading-relaxed text-slate-500">Remove the original upload. Saved text and downloads stay available.</p></div>
        <PrivacyDeleteAction :resource-type="resourceType" :resource-id="resourceId" scope="source" :name="name" label="Delete source file" :disabled="disabled" @completed="emit('completed', $event)" />
      </div>
      <div class="flex items-center justify-between gap-4 px-4 py-3">
        <div class="min-w-0"><p class="text-sm font-medium text-slate-700">{{ projectLabel }}</p><p class="mt-1 text-xs leading-relaxed text-slate-500">Permanently remove this project, its saved text and generated files.</p></div>
        <PrivacyDeleteAction :resource-type="resourceType" :resource-id="resourceId" scope="project" :name="name" :label="`Delete ${projectLabel.toLowerCase()}`" :disabled="disabled" @accepted="emit('accepted', $event)" />
      </div>
    </div>
  </section>
</template>
