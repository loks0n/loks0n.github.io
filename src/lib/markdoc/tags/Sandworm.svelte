<!-- A vast toothed maw rises from behind a dune as you scroll past. A lone bird
     gives the scale. Wordless, pure CSS. -->
<script lang="ts">
  // Rows of teeth, each a spike from the gum (outer) towards the throat (inner)
  const rows = [
    { outer: 236, inner: 176, count: 64 },
    { outer: 180, inner: 134, count: 52 },
    { outer: 138, inner: 104, count: 40 },
  ].map(({ outer, inner, count }, row) =>
    Array.from({ length: count }, (_, i) => {
      const step = (Math.PI * 2) / count;
      const angle = (i + row / 2) * step;
      const at = (r: number, a: number) =>
        `${(Math.cos(a) * r).toFixed(1)} ${(Math.sin(a) * r).toFixed(1)}`;
      return `M${at(inner, angle)}L${at(outer, angle - step * 0.3)}L${at(outer, angle + step * 0.3)}Z`;
    }).join(""),
  );
</script>

<svg class="plate" viewBox="0 0 600 240" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
  <path class="bird" d="M188 40 Q193 33 198 38 Q203 33 208 40" />
  <g transform="translate(300 214)">
    <g class="maw">
      <circle class="flesh" r="246" />
      {#each rows as teeth (teeth)}<path class="teeth" d={teeth} />{/each}
      <circle class="throat" r="96" />
    </g>
  </g>
  <path class="dune" d="M-10 214 Q150 176 330 200 T610 190 V600 H-10 Z" />
  <path class="ripple" d="M-10 226 Q160 192 340 213 T610 204 M120 250 Q260 214 420 226 T610 219" />
</svg>

<style>
  .plate {
    view-timeline-name: --breach;
  }

  .maw {
    transform: scale(0.8, 0.68);
    animation: surface linear both;
    animation-timeline: --breach;
    animation-range: entry 0% cover 92%;
  }

  .flesh,
  .dune {
    fill: var(--color-background);
    stroke: var(--color-ink);
    vector-effect: non-scaling-stroke;
  }

  .teeth,
  .throat {
    fill: var(--color-ink);
  }

  .bird,
  .ripple {
    fill: none;
    stroke: var(--color-mark);
    stroke-linecap: round;
  }

  .bird {
    stroke: var(--color-ink);
    animation: drift 9s ease-in-out infinite;
  }

  @keyframes surface {
    from {
      transform: translateY(110px) scale(0.6, 0.51);
    }
    to {
      transform: translateY(-20px) scale(0.95, 0.81);
    }
  }

  @keyframes drift {
    50% {
      transform: translate(28px, -6px);
    }
  }

  @supports not (animation-timeline: view()) {
    .maw {
      animation: none;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .maw {
      animation: none;
    }
  }
</style>
