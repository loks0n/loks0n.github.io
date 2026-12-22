<!-- A drop falls into still water and sends rings across it. Wordless, pure CSS. -->
<svg class="plate" viewBox="0 0 600 240" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
  {#each [0.25, 0.55, 0.9] as size, i (size)}
    <ellipse class="ring" cx="300" cy="130" rx="280" ry="100" style="--size: {size}; --i: {i}" />
  {/each}
  <path class="drop" d="M300 14 C300 14 295 23 295 27 a5 5 0 0 0 10 0 C305 23 300 14 300 14 Z" />
</svg>

<style>
  .ring {
    fill: none;
    stroke: var(--color-ink);
    vector-effect: non-scaling-stroke;
    transform-origin: 300px 130px;
    transform: scale(var(--size));
    opacity: calc(1 - var(--size));
    animation: ripple 6s cubic-bezier(0.2, 0.6, 0.4, 1) calc(var(--i) * 0.35s) infinite backwards;
  }

  .drop {
    fill: var(--color-ink);
    animation: drip 6s ease-in infinite;
  }

  @keyframes ripple {
    0%,
    18% {
      transform: scale(0);
      opacity: 0;
    }
    20% {
      opacity: 0.8;
    }
    90%,
    100% {
      transform: scale(1.1);
      opacity: 0;
    }
  }

  @keyframes drip {
    0% {
      transform: translateY(-40px);
    }
    18% {
      transform: translateY(98px);
      opacity: 1;
    }
    19%,
    100% {
      transform: translateY(98px);
      opacity: 0;
    }
  }
</style>
