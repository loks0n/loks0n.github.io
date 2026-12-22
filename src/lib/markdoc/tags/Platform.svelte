<!-- A bicycle left on an empty platform, and a light down the line that never gets any closer. -->
<script lang="ts">
  // Masts recede to the vanishing point at (424, 128), each a fixed ratio nearer it
  const masts = Array.from({ length: 7 }, (_, i) => 0.6 ** i);
</script>

<svg class="plate" viewBox="0 0 600 220" aria-hidden="true">
  <path class="faint" d="M0 128 H600" />
  <g class="line">
    {#each masts as s (s)}
      <path
        style="opacity: {0.35 + s * 0.65}"
        d="M{424 + 150 * s} {128 + 40 * s} V{128 - 118 * s} M{424 + 150 * s} {128 - 100 * s} H{424 +
          62 * s}"
      />
    {/each}
    <path d="M486 28 L424 128 M424 128 L470 220 M424 128 L372 220" />
  </g>
  <path class="edge" d="M424 128 L262 220 M0 186 H322" />
  <circle class="light" cx="424" cy="126.5" r="1.6" />

  <path class="line" d="M136 186 V42 q0 -8 8 -8 h16 M154 34 h14" />

  <g class="bike">
    <circle cx="96" cy="164" r="21" />
    <circle cx="160" cy="164" r="21" />
    <path
      d="M96 164 L115 135 L148 134 L123 165 Z M123 165 L113 129 M107 128 h13 M147 129 L160 164 M147 129 h8 q7 1 4 8 h-4"
    />
  </g>
</svg>

<style>
  .plate {
    height: auto;
    fill: none;
    stroke-linecap: round;
    stroke-linejoin: round;
  }

  .faint {
    stroke: var(--color-rule);
  }

  .line {
    stroke: var(--color-mark);
  }

  .edge,
  .bike {
    stroke: var(--color-ink);
  }

  .bike {
    stroke-width: 1.5;
  }

  .light {
    fill: var(--color-ink);
    animation: waver 6s ease-in-out infinite alternate;
  }

  @keyframes waver {
    to {
      opacity: 0.3;
    }
  }
</style>
