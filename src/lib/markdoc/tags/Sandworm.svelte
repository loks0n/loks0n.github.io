<!-- Dunes, and something long moving under them: the sand swells as you scroll past. -->
<script lang="ts">
  // Each ridge is a gentle wave plus a swell that is strongest in the middle rows
  const ridges = Array.from({ length: 13 }, (_, row) => {
    const swell = 58 * Math.exp(-(((row - 6) / 2.6) ** 2));
    const points = Array.from({ length: 81 }, (_, i) => {
      const x = i * 7.5;
      const wave = 5 * Math.sin(x / 90 + row * 0.55) + 2.5 * Math.sin(x / 37 - row * 0.8);
      const rise = swell * Math.exp(-(((x - 330 - row * 9) / 88) ** 2));
      return `${x} ${(wave - rise).toFixed(1)}`;
    });
    return { y: 92 + row * 12, d: `M${points.join("L")}V200H0Z` };
  });
</script>

<svg class="plate" viewBox="0 0 600 240" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
  {#each ridges as { y, d } (y)}
    <g transform="translate(0 {y})"><path {d} /></g>
  {/each}
</svg>

<style>
  .plate {
    view-timeline-name: --dunes;
  }

  path {
    fill: var(--color-background);
    stroke: var(--color-text-muted);
    stroke-width: 0.75;
    vector-effect: non-scaling-stroke;
    animation: swell linear both;
    animation-timeline: --dunes;
    animation-range: entry 40% cover 75%;
  }

  @keyframes swell {
    from {
      transform: scaleY(0.25);
    }
  }

  @supports not (animation-timeline: view()) {
    path {
      animation: none;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    path {
      animation: none;
    }
  }
</style>
