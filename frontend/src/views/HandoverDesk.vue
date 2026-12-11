<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { internalReceipt, receivingDesks, receiveHandover, resolveHandover, transferHandover, transferredReceipt, type Desk } from '@/handover/ledger'
import { useLedger } from '@/handover/useLedger'

const { ledger, notice, error, run } = useLedger()
const desk = ref<Desk>('早班')
const selected = ref('')
const explanation = ref('')
const transferTarget = ref<Desk>('晚班')
const transfers = computed(() => ledger.value.handovers.filter(r => r.desk === desk.value))
const otherDesks = computed(() => receivingDesks.filter(r => r !== desk.value))
const outgoing = computed(() => ledger.value.handovers
  .filter(r => r.desk !== desk.value && (r.transfers ?? []).some(t => t.fromDesk === desk.value))
  .map(item => ({ item, receipt: [...item.transfers ?? []].reverse().find(t => t.fromDesk === desk.value)?.receipt })))
const active = computed(() => transfers.value.find(r => r.id === selected.value))
const title = (key: string) => ledger.value.materials.find(r => r.id === key)?.title ?? '已归档材料'
const lastFrom = (key: string) => {
  const list = transfers.value.find(r => r.id === key)?.transfers ?? []
  return list.length ? list[list.length - 1].fromDesk : ''
}

watch(desk, () => {
  selected.value = ''
  explanation.value = ''
  transferTarget.value = otherDesks.value[0] ?? '晚班'
})

function resolve(next: '已办结' | '已退回') {
  if (run(() => { resolveHandover(selected.value, next, explanation.value, desk.value); return true }, '办理结果已登记')) explanation.value = ''
}

function transfer() {
  if (run(() => { transferHandover(selected.value, transferTarget.value, desk.value); return true }, `已换班转出至${transferTarget.value}`)) selected.value = ''
}

async function exportReceipt() {
  const { downloadJson } = await import('@/handover/download')
  run(() => downloadJson('handover-receipt.json', internalReceipt(ledger.value, selected.value)), '内部回执已生成')
}

async function exportOutgoing(key: string) {
  const { downloadJson } = await import('@/handover/download')
  run(() => downloadJson('handover-receipt.json', transferredReceipt(ledger.value, key, desk.value)), '当时回执已生成')
}
</script>

<template>
  <section class="page handover-page">
    <header class="page-head"><div><h2>接班办理</h2><p class="page-desc">领取已核发材料、核对实收正文，再办结或退回；已实收的交接可主动换班。</p></div></header>
    <label>值守席 <select v-model="desk"><option v-for="name in receivingDesks" :key="name">{{ name }}</option></select></label>
    <ul class="handover-list">
      <li v-for="item in transfers" :key="item.id">
        <button class="btn" @click="selected = item.id; explanation = ''">{{ title(item.materialId) }} · 第 {{ item.revision }} 版</button>
        <span>{{ item.state }}</span>
      </li>
      <li v-if="!transfers.length">这个席位暂无交接</li>
    </ul>
    <section v-if="active" class="handover-card" aria-label="本次交接">
      <h3>{{ title(active.materialId) }} · {{ active.state }}</h3>
      <button v-if="active.state === '待领取'" class="btn primary" @click="run(() => receiveHandover(selected, desk), '已领取材料')">领取材料</button>
      <p v-if="active.state === '待接办'">本交接由{{ lastFrom(active.id) || '其他席位' }}换班转入：请在回执复核打开移交回执，核看正文后确认接办；确认前不能办结或退回。</p>
      <template v-if="active.receipt">
        <h4>第 {{ active.receipt.revision }} 版实收正文</h4>
        <p class="handover-body">{{ active.receipt.body }}</p>
        <p v-if="active.receipt.source">来源 {{ active.receipt.source.title }} · {{ active.receipt.source.state }}</p>
        <p v-if="active.receipt.resolution">办理说明 {{ active.receipt.resolution }}</p>
        <button class="btn" @click="exportReceipt">下载内部回执</button>
      </template>
      <div v-if="active.state === '已领取'" class="handover-form">
        <label>办理说明 <input v-model="explanation" maxlength="300" /></label>
        <div><button class="btn primary" @click="resolve('已办结')">办结交接</button><button class="btn" @click="resolve('已退回')">退回交接</button></div>
        <label>换班至 <select v-model="transferTarget"><option v-for="name in otherDesks" :key="name">{{ name }}</option></select></label>
        <div><button class="btn" @click="transfer">换班转出</button></div>
      </div>
    </section>
    <section v-if="outgoing.length" aria-label="已转出交接">
      <h3>已转出的交接</h3>
      <article v-for="entry in outgoing" :key="entry.item.id" class="handover-card">
        <h4>{{ title(entry.item.materialId) }} · 第 {{ entry.item.revision }} 版 · 已转出</h4>
        <p>现属席位 {{ entry.item.desk }} · 当前状态 {{ entry.item.state }}</p>
        <template v-if="entry.receipt">
          <h4>本席当时的收货凭据 · 第 {{ entry.receipt.revision }} 版</h4>
          <p class="handover-body">{{ entry.receipt.body }}</p>
          <p>实收时间 {{ new Date(entry.receipt.receivedAt).toLocaleString() }}</p>
          <button class="btn" @click="exportOutgoing(entry.item.id)">下载当时回执</button>
        </template>
      </article>
    </section>
    <p v-if="notice" role="status">{{ notice }}</p>
    <p v-if="error" role="alert" class="error-text">{{ error }}</p>
  </section>
</template>
