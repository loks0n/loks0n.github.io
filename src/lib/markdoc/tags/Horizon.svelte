<!-- A small boat breathing on the line between sea and sky. Wordless, pure CSS. -->
<script lang="ts">
  // Broken strokes for the swell, longer and further apart as the water comes closer
  const swell = Array.from({ length: 7 }, (_, i) => ({
    y: 132 + i * i * 1.6 + i * 4,
    dash: `${14 + i * 12} ${40 + i * 22} ${6 + i * 8} ${70 + i * 18}`,
  }));
</script>

<svg class="plate" viewBox="0 0 600 220" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
  <line class="horizon" x1="0" y1="124" x2="600" y2="124" />
  {#each swell as { y, dash }, i (y)}
    <line class="swell" x1="-300" y1={y} x2="900" y2={y} stroke-dasharray={dash} style="--i: {i}" />
  {/each}
  <g class="boat">
    <path class="sail" d="M299 92 V119 H284 Z M302 97 V119 H313 Z" />
    <path class="hull" d="M284 122 H316 Q313 129 300 129 Q287 129 284 122 Z" />
  </g>
</svg>

<style>
  line {
    stroke: var(--color-mark);
  }

  .swell {
    opacity: 0.6;
    animation: swell calc(14s - var(--i) * 1s) ease-in-out infinite alternate;
  }

  .boat {
    transform-origin: 300px 126px;
    animation: bob 6.5s ease-in-out infinite;
  }

  .sail {
    fill: var(--color-background);
    stroke: var(--color-ink);
    stroke-linejoin: round;
  }

  .hull {
    fill: var(--color-ink);
  }

  @keyframes swell {
    to {
      transform: translateX(calc(20px + var(--i) * 8px));
    }
  }

  @keyframes bob {
    0%,
    100% {
      transform: rotate(-2deg);
    }
    50% {
      transform: translateY(-2px) rotate(2deg);
    }
  }
</style>
