<template>
  <div class="page-stack fade-up">
    <div class="card landing-intro">
      <h2>SOCKS5 落地绑定</h2>
      <p>选择入口，再指定固定出口。绑定流量直接走选中的 SOCKS5，连接失败时不会自动切换到 VPS 出口。</p>
      <div class="toolbar"><RouterLink to="/nodes">VPS 管理</RouterLink><RouterLink to="/clients">用户链接与订阅</RouterLink><RouterLink to="/outbounds">高级出站设置</RouterLink></div>
    </div>
    <p v-if="!ready" role="status">{{ error || '正在加载面板配置…' }}</p>
    <template v-else>
      <form class="card landing-intro" @submit.prevent="createExit">
        <h3>添加 SOCKS5 落地</h3>
        <div class="field-grid">
          <Field label="名称"><input v-model.trim="exit.tag" class="input" required maxlength="80" placeholder="美国办公" /></Field>
          <Field label="服务器地址"><input v-model.trim="exit.server" class="input" required placeholder="IP 或域名" /></Field>
          <Field label="端口"><input v-model.number="exit.server_port" class="input" type="number" min="1" max="65535" required /></Field>
          <Field label="用户名（可选）"><input v-model="exit.username" class="input" autocomplete="off" /></Field>
          <Field label="密码（可选）"><input v-model="exit.password" class="input" type="password" autocomplete="new-password" /></Field>
        </div>
        <button class="input" type="submit" :disabled="busy">{{ busy ? '正在保存…' : '保存落地' }}</button>
      </form>
      <div class="entity-grid">
        <div v-for="item in exits" :key="item.tag" class="card landing-intro">
          <h3>{{ item.tag }}</h3><p>{{ item.server }}:{{ item.server_port }}</p>
          <Btn sm :disabled="busy || checks[item.tag]?.loading" @click="check(item.tag)">检测连通性</Btn>
          <p v-if="checks[item.tag]" role="status">{{ checks[item.tag]?.loading ? '检测中…' : checks[item.tag]?.success ? `可连接 · ${checks[item.tag]?.data?.Delay ?? 0} ms` : '检测失败' }}</p>
        </div>
      </div>
      <form class="card landing-intro" @submit.prevent="bind">
        <h3>绑定入口 → 落地出口</h3>
        <p>当前支持本机入口。远程 VPS 请进入对应节点面板操作；用户链接在「用户链接与订阅」中生成。</p>
        <div class="field-grid">
          <Field label="本机入口"><Select v-model="inTag" required><option value="" disabled>选择入口</option><option v-for="item in localInbounds" :key="item.tag" :value="item.tag">{{ item.tag }} · {{ item.type }}</option></Select></Field>
          <Field label="SOCKS5 出口"><Select v-model="outTag" required><option value="" disabled>选择落地</option><option v-for="item in exits" :key="item.tag" :value="item.tag">{{ item.tag }}</option></Select></Field>
        </div>
        <p v-if="inTag && outTag" class="landing-path">{{ inTag }} → {{ outTag }} → Internet</p>
        <button class="input" type="submit" :disabled="busy || !inTag || !outTag">保存绑定</button>
        <p v-if="error" role="alert">{{ error }}</p>
      </form>
      <div class="card landing-intro">
        <h3>当前固定出口</h3><p v-if="!bindings.length">尚未设置固定出口。</p>
        <p v-for="(rule, index) in bindings" :key="index" class="landing-path">{{ rule.inbound.join('、') }} → {{ rule.outbound }}</p>
      </div>
    </template>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted, reactive, ref } from 'vue'
import { RouterLink } from 'vue-router'
import Data from '@/store/modules/data'
import Field from '@/components/ui/Field.vue'
import Select from '@/components/ui/Select.vue'
import Btn from '@/components/ui/Btn.vue'
import { useDelayCheck } from '@/plugins/useDelayCheck'
const store = Data()
const ready = ref(false)
const busy = ref(false)
const error = ref('')
const inTag = ref('')
const outTag = ref('')
const exit = reactive({ tag: '', server: '', server_port: 1080, username: '', password: '' })
const exits = computed(() => store.outbounds.filter(o => o.type === 'socks' && (!o.version || o.version === '5')))
const localInbounds = computed(() => store.inbounds.filter(i => !i.node_id))
const bindings = computed(() => (store.config.route?.rules ?? []).filter((r: any) => Array.isArray(r.inbound) && exits.value.some(o => o.tag === r.outbound)))
const { check, checkResults: checks } = useDelayCheck(() => exits.value)
onMounted(async () => {
  ready.value = await store.waitReady()
  if (!ready.value) error.value = '配置加载失败，请刷新页面重试。'
})
async function createExit() {
  if (busy.value) return
  error.value = ''
  if (!exit.tag || !exit.server || !Number.isInteger(exit.server_port) || exit.server_port < 1 || exit.server_port > 65535) {
    error.value = '请填写名称、服务器地址和有效端口。'; return
  }
  if (store.outboundTags.includes(exit.tag)) { error.value = '名称已存在，请换一个名称。'; return }
  busy.value = true
  try {
    if (await store.save('outbounds', 'new', { ...exit, type: 'socks', version: '5' })) {
      outTag.value = exit.tag
      Object.assign(exit, { tag: '', server: '', server_port: 1080, username: '', password: '' })
    }
  } catch { error.value = '保存失败，请检查面板连接后重试。' }
  finally { busy.value = false }
}
async function bind() {
  if (busy.value) return
  error.value = ''
  if (!localInbounds.value.some(i => i.tag === inTag.value) || !exits.value.some(o => o.tag === outTag.value)) {
    error.value = '请选择有效的本机入口和 SOCKS5 落地。'; return
  }
  const config = JSON.parse(JSON.stringify(store.config))
  config.route ??= {}
  const rules = config.route.rules ?? []
  // Refuse to override existing manual routing, including nested logical rules.
  if (JSON.stringify(rules).includes(JSON.stringify(inTag.value))) {
    error.value = '此入口已有路由规则，请先到路由页面检查并调整，避免覆盖现有配置。'; return
  }
  config.route.rules = [{ inbound: [inTag.value], action: 'route', outbound: outTag.value }, ...rules]
  busy.value = true
  try { await store.save('config', 'set', config) }
  catch { error.value = '绑定保存失败，请检查面板连接后重试。' }
  finally { busy.value = false }
}
</script>

<style scoped>
.landing-intro { padding: 22px; }
.landing-intro h2, .landing-intro h3 { margin: 0 0 12px; }
.landing-intro p { line-height: 1.7; overflow-wrap: anywhere; }
.landing-intro .toolbar { gap: 20px; margin-top: 16px; }
.landing-path { padding: 14px; border: 1px solid var(--border); border-radius: 10px; }
</style>

