<script setup lang="ts">
withDefaults(
  defineProps<{
    kind: 'spider' | 'ant' | 'bee';
    size?: number;
    label?: string;
  }>(),
  { size: 28, label: '' },
);
</script>

<template>
  <svg
    class="pixel-creature"
    :class="`pixel-creature--${kind}`"
    :width="size"
    :height="size"
    viewBox="0 0 24 24"
    role="img"
    :aria-label="label || undefined"
    :aria-hidden="label ? undefined : 'true'"
    focusable="false"
  >
    <template v-if="kind === 'spider'">
      <path class="legs" d="M8 9 4 5 2 6M7 12H3L1 14M8 15 4 19 2 18M16 9l4-4 2 1m-1 6h2l1 2m-6 2 4 4 2-1" />
      <rect class="main" x="9" y="6" width="6" height="12" />
      <rect class="deep" x="10" y="3" width="4" height="4" />
      <rect class="eye" x="10" y="4" width="1" height="1" />
      <rect class="eye" x="13" y="4" width="1" height="1" />
      <rect class="spot" x="10" y="10" width="1" height="1" />
      <rect class="spot" x="13" y="13" width="1" height="1" />
    </template>
    <template v-else-if="kind === 'ant'">
      <path class="legs" d="m8 12-4-4-2 1m7 5-5 2-1 2m8-6 4-4 2 1m-5 4 5 2 1 2M8 7 6 4m3 3 1-4" />
      <rect class="leaf" x="2" y="2" width="5" height="3" />
      <rect class="leaf" x="4" y="1" width="2" height="1" />
      <rect class="deep" x="7" y="10" width="4" height="5" />
      <rect class="main" x="12" y="9" width="4" height="7" />
      <rect class="main" x="17" y="10" width="5" height="5" />
      <rect class="eye" x="19" y="11" width="1" height="1" />
    </template>
    <template v-else>
      <path class="legs" d="m8 15-2 3m6-2v3m5-5 2 3" />
      <path class="wing" d="M9 10V6h4V4h4v3h-2v4h-3v2H9z" />
      <rect class="main" x="7" y="11" width="12" height="7" />
      <rect class="stripe" x="10" y="11" width="2" height="7" />
      <rect class="stripe" x="15" y="11" width="2" height="7" />
      <rect class="deep" x="18" y="12" width="3" height="5" />
      <rect class="eye" x="19" y="13" width="1" height="1" />
      <rect class="antenna" x="19" y="9" width="1" height="3" />
      <rect class="antenna" x="21" y="8" width="1" height="4" />
    </template>
  </svg>
</template>

<style scoped>
.pixel-creature {
  display: inline-block;
  flex: none;
  overflow: visible;
  shape-rendering: crispEdges;
  image-rendering: pixelated;
  vertical-align: middle;
}
.legs {
  fill: none;
  stroke: currentColor;
  stroke-width: 2;
  stroke-linecap: square;
  stroke-linejoin: miter;
}
.pixel-creature--spider {
  color: var(--spider);
}
.pixel-creature--ant {
  color: var(--ant);
}
.pixel-creature--bee {
  color: var(--bee);
}
.main,
.antenna {
  fill: currentColor;
}
.deep {
  fill: var(--creature-deep, currentColor);
}
.eye {
  fill: var(--paper-2);
}
.spot {
  fill: var(--paper-2);
  opacity: 0.9;
}
.leaf {
  fill: var(--ant-leaf);
}
.wing {
  fill: var(--bee-wing);
}
.stripe {
  fill: var(--bee-deep);
}
.pixel-creature--spider {
  --creature-deep: var(--spider-deep);
}
.pixel-creature--ant {
  --creature-deep: var(--ant-deep);
}
.pixel-creature--bee {
  --creature-deep: var(--bee-deep);
}
</style>
