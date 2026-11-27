<script setup lang="ts">
/* Bloco de painel com contorno geométrico, número da seção e ferramentas.
   Pode abrir em tela cheia
   (modo foco) sem sair da página.
   Chegada: quando o usuário pula para o bloco (menu, atalho 1–8), a
   navegação dispara o evento "arrive" depois que a rolagem assenta; o
   bloco responde com a moldura na sua cor, um halo, o pictograma saltando
   e um círculo de caneta em volta do título — "é aqui".
   hero: a cabeça vira uma etiqueta de vidro sobre o conteúdo (Entrada,
   onde a paisagem ocupa o bloco inteiro). */
import { computed, nextTick, onBeforeUnmount, ref } from 'vue';
import { useUiStore, type PanelId } from '@/stores/ui';
import Icon from './Icon.vue';
import Picto from './Picto.vue';

const props = withDefaults(
  defineProps<{
    id: PanelId;
    index: number;
    title: string;
    sub?: string;
    picto: string;
    accent?: 'slate' | 'rose' | 'sage' | 'mustard' | 'sky';
    expandable?: boolean;
    flush?: boolean;
    hero?: boolean;
  }>(),
  { sub: '', accent: 'slate', expandable: false, flush: false, hero: false },
);

const ui = useUiStore();
const focused = computed(() => ui.focusPanel === props.id);
const num = computed(() => String(props.index).padStart(2, '0'));

function toggleFocus() {
  ui.focusPanel = focused.value ? null : props.id;
}

const arriving = ref(false);
let arriveTimer = 0;
async function onArrive() {
  // tira e repõe a classe para a animação recomeçar a cada chegada
  arriving.value = false;
  await nextTick();
  arriving.value = true;
  clearTimeout(arriveTimer);
  arriveTimer = window.setTimeout(() => (arriving.value = false), 2100);
}
onBeforeUnmount(() => clearTimeout(arriveTimer));
</script>

<template>
  <section
    :id="`painel-${id}`"
    class="tile"
    :class="[`accent-${accent}`, { 'is-focus': focused, flush, hero, arriving }]"
    :aria-labelledby="`titulo-${id}`"
    :data-panel="id"
    @arrive="onArrive"
  >
    <header class="tile-head">
      <span class="tile-label">
        <span class="tile-picto"><Picto :name="picto" :size="30" /></span>
        <span class="tile-titles">
          <h2 :id="`titulo-${id}`">
            <span class="tile-num">{{ num }}</span>{{ title }}
          </h2>
          <span v-if="sub" class="tile-sub">{{ sub }}</span>
        </span>
      </span>
      <div v-if="$slots.tools || (expandable && ui.isDesktop)" class="tile-tools">
        <slot name="tools" />
        <button
          v-if="expandable && ui.isDesktop"
          type="button"
          class="ink-round sm ghost"
          :aria-label="focused ? 'Sair da tela cheia' : 'Abrir em tela cheia'"
          :title="focused ? 'Sair da tela cheia (Esc)' : 'Tela cheia'"
          @click="toggleFocus"
        >
          <Icon :name="focused ? 'collapse' : 'expand'" size="sm" />
        </button>
      </div>
    </header>

    <div class="tile-body scroll">
      <slot />
    </div>
    <footer v-if="$slots.foot" class="tile-foot">
      <slot name="foot" />
    </footer>
  </section>
</template>

<style scoped>
.tile {
  --accent: var(--slate);
  --accent-soft: var(--slate-soft);
  --tile-r: var(--r-card);
  position: relative;
  display: flex;
  flex-direction: column;
  min-width: 0;
  min-height: 0;
  background-color: var(--paper-2);
  background-image: var(--grain);
  border: var(--edge) solid var(--ink-stroke);
  border-radius: var(--tile-r);
  box-shadow: var(--shadow-lift);
  isolation: isolate;
  scroll-margin-top: calc(var(--float-top) + 6px);
  animation: tile-in var(--d3) var(--ease) backwards;
  animation-delay: calc(var(--i, 0) * 70ms);
}
.accent-rose {
  --accent: var(--rose-ink);
  --accent-soft: var(--rose-soft);
}
.accent-sage {
  --accent: var(--teal);
  --accent-soft: var(--teal-soft);
}
.accent-mustard {
  --accent: var(--mustard-ink);
  --accent-soft: var(--mustard-soft);
}
.accent-sky {
  --accent: var(--slate-2);
  --accent-soft: var(--sky-soft);
}
@keyframes tile-in {
  from {
    opacity: 0;
    transform: translateY(14px);
  }
  to {
    opacity: 1;
    transform: none;
  }
}

/* ---------- cabeça ---------- */
.tile-head {
  position: relative;
  z-index: 4;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--s2) var(--s3);
  padding: 18px var(--tile-pad) 14px calc(var(--tile-pad) + 8px);
  min-height: 68px;
}
/* nos blocos comuns a etiqueta não existe para o layout (display: contents);
   no hero ela vira a pílula de vidro */
.tile-label {
  display: contents;
}
.tile-picto {
  display: grid;
  place-items: center;
  width: 42px;
  height: 42px;
  flex: none;
  border-radius: var(--r-sm);
  background: var(--accent-soft);
  color: var(--accent);
}
/* o título pede ~150 px; se as ferramentas não couberem ao lado,
   elas descem para a linha de baixo em vez de cobrir o título */
.tile-titles {
  display: grid;
  justify-items: start;
  min-width: min(150px, 100%);
  flex: 1 1 150px;
}
.tile-head h2 {
  position: relative;
  display: inline-flex;
  align-items: baseline;
  gap: 8px;
  font: 700 13px/1.2 var(--f-ui);
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--ink);
}
.tile-num {
  font: 700 11px/1 var(--f-display);
  letter-spacing: 0.04em;
  color: var(--accent);
}
.tile-sub {
  max-width: 100%;
  margin-top: 4px;
  font-size: 12px;
  color: var(--ink-3);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.tile-tools {
  display: flex;
  align-items: center;
  gap: 4px;
  flex: none;
  margin-left: auto;
}

/* ---------- corpo ---------- */
.tile-body {
  position: relative;
  z-index: 1;
  flex: 1 1 auto;
  min-height: 0;
  display: flex;
  flex-direction: column;
  gap: var(--s4);
  padding: 2px var(--tile-pad) var(--tile-pad);
  overflow: auto;
}
.flush .tile-body {
  padding: 0;
}
.tile-foot {
  position: relative;
  z-index: 4;
  display: flex;
  align-items: center;
  gap: var(--s2);
  flex-wrap: wrap;
  padding: var(--s3) var(--tile-pad);
  border-top: var(--edge) solid var(--line-2);
}

/* ---------- hero: etiqueta de vidro sobre a paisagem ---------- */
.hero .tile-head {
  position: absolute;
  inset: 0 0 auto;
  min-height: 0;
  padding: 14px;
  pointer-events: none;
}
.hero .tile-label {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  max-width: 100%;
  padding: 5px 18px 5px 5px;
  border: var(--edge) solid var(--ink-stroke);
  border-radius: var(--r-card);
  background: var(--paper-2);
  box-shadow: var(--shadow-lift);
  pointer-events: auto;
}
.hero .tile-picto {
  width: 38px;
  height: 38px;
}
.hero .tile-titles {
  flex: 0 1 auto;
  min-width: 0;
}
.hero .tile-body {
  padding: 0;
  gap: 0;
  overflow: visible;
}

/* ---------- chegada ---------- */
.tile::after {
  content: '';
  position: absolute;
  inset: 0;
  z-index: -1;
  border-radius: inherit;
  pointer-events: none;
}
.tile.arriving::after {
  animation: halo 0.95s var(--ease) 2;
}
@keyframes halo {
  from {
    box-shadow: 0 0 0 0 color-mix(in srgb, var(--accent) 50%, transparent);
  }
  to {
    box-shadow: 0 0 0 18px color-mix(in srgb, var(--accent) 0%, transparent);
  }
}
.arriving .tile-picto {
  animation: picto-hop 0.8s steps(4, end);
}
@keyframes picto-hop {
  25% {
    transform: translateY(-4px);
  }
  50% {
    transform: translateY(0);
  }
  75% {
    transform: translateY(-2px);
  }
}

/* ---------- modo foco: o bloco ocupa a tela, o resto fica sob um véu ---------- */
.tile.is-focus {
  position: fixed;
  inset: 12px;
  z-index: 60;
  animation: focus-in var(--d3) var(--spring);
  box-shadow: var(--shadow-pop);
}
.tile.is-focus .tile-body {
  max-height: none !important;
}
@keyframes focus-in {
  from {
    transform: scale(0.97);
    opacity: 0.6;
  }
  to {
    transform: none;
    opacity: 1;
  }
}

@media (max-width: 991px) {
  .tile-head {
    min-height: 60px;
    padding-top: 14px;
  }
}
</style>
