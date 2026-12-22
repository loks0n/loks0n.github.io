<!-- Rings spreading slowly over still water. -->
<svg class="plate" viewBox="0 0 600 240" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
  {#each [0.2, 0.45, 0.7, 0.95] as size, i (size)}
    <ellipse class="ring" cx="300" cy="124" rx="280" ry="92" style="--size: {size}; --i: {i}" />
  {/each}
</svg>

<style>
  .ring {
    fill: none;
    stroke: var(--color-ink);
    vector-effect: non-scaling-stroke;
    transform-origin: 300px 124px;
    transform: scale(var(--size));
    opacity: calc(0.6 - var(--size) * 0.6);
    animation: ripple 16s linear calc(var(--i) * -4s) infinite;
  }

  @keyframes ripple {
    from {
      transform: scale(0);
      opacity: 0.6;
    }
    to {
      transform: scale(1);
      opacity: 0;
    }
  }
</style>
