<script lang="ts">
  // A mouse's tracks pressed into the sand, appearing one by one as you scroll,
  // leading the way onward. Wordless, scroll-driven, pure CSS.
  const prints = Array.from({ length: 26 }, (_, i) => ({
    x: +(5 + i * 3.1).toFixed(1),
    y: i % 2 === 0 ? 6 : 15,
    start: +(12 + i * 2.6).toFixed(1),
  }));
</script>

<div class="track" aria-hidden="true">
  {#each prints as p (p.x)}
    <svg
      class="print"
      viewBox="0 0 14 12"
      style="left:{p.x}%; top:{p.y}px; animation-range: cover {p.start}% cover {p.start + 9}%;"
    >
      <ellipse cx="4" cy="6" rx="2.6" ry="2" />
      <circle cx="7.6" cy="2" r="0.9" />
      <circle cx="10" cy="4.6" r="0.9" />
      <circle cx="10" cy="7.4" r="0.9" />
      <circle cx="7.6" cy="10" r="0.9" />
    </svg>
  {/each}
</div>

<style>
  .track {
    position: relative;
    height: 40px;
    view-timeline-name: --track;
    view-timeline-axis: block;
  }
  .print {
    position: absolute;
    width: 13px;
    height: auto;
    fill: var(--color-ink);
    opacity: 0;
    animation: press linear both;
    animation-timeline: --track;
  }

  @keyframes press {
    from {
      opacity: 0;
      transform: scale(0.3);
    }
    to {
      opacity: 0.6;
      transform: scale(1);
    }
  }

  @supports not (animation-timeline: view()) {
    .print {
      animation: none;
      opacity: 0.6;
    }
  }
  @media (prefers-reduced-motion: reduce) {
    .print {
      animation: none;
      opacity: 0.6;
    }
  }
</style>
