<!-- A dark bedroom: light under the door, and a faint glow inside the duvet. -->
<svg class="plate" viewBox="0 0 600 240" aria-hidden="true">
  <defs>
    <radialGradient id="duvet-glow" gradientUnits="userSpaceOnUse" cx="396" cy="214" r="150">
      <stop offset="0" stop-color="#fff" stop-opacity="0.6" />
      <stop offset="0.3" stop-color="#fff" stop-opacity="0.34" />
      <stop offset="0.65" stop-color="#fff" stop-opacity="0.1" />
      <stop offset="1" stop-color="#fff" stop-opacity="0" />
    </radialGradient>
    <radialGradient
      id="door-glow"
      gradientUnits="userSpaceOnUse"
      cx="0"
      cy="0"
      r="1"
      gradientTransform="translate(114 190) scale(86 30)"
    >
      <stop offset="0" stop-color="#fff" stop-opacity="0.3" />
      <stop offset="0.5" stop-color="#fff" stop-opacity="0.08" />
      <stop offset="1" stop-color="#fff" stop-opacity="0" />
    </radialGradient>
  </defs>

  <path class="door" d="M78 190 V52 H150 V190 M139 124 h3" />
  <path class="spill" d="M20 190 H208 V226 H20 Z" />
  <path class="gap" d="M80 190 H148" />

  <path
    class="glow"
    d="M262 206 C282 180 312 176 336 156 C358 138 384 128 412 136 C440 144 452 164 482 168 C512 172 530 180 540 206 Z"
  />
  <path
    class="duvet"
    d="M262 206 C282 180 312 176 336 156 C358 138 384 128 412 136 C440 144 452 164 482 168 C512 172 530 180 540 206"
  />
  <path
    class="fold"
    d="M336 156 C338 174 330 190 316 206 M412 136 C426 160 428 184 422 206 M482 168 C484 182 480 194 474 206"
  />
  <path class="bed" d="M250 206 H572 M572 150 V226 M250 206 V226" />
</svg>

<style>
  .plate {
    height: auto;
    border-color: var(--color-ink);
    background: var(--color-ink);
    fill: none;
    stroke-linecap: round;
  }

  .door,
  .bed,
  .fold {
    stroke: #444;
  }

  .duvet {
    stroke: #8a8a8a;
  }

  .gap {
    stroke: var(--color-background);
    stroke-width: 1.5;
  }

  .spill {
    fill: url("#door-glow");
  }

  .glow {
    fill: url("#duvet-glow");
    animation: breathe 7s ease-in-out infinite alternate;
  }

  @keyframes breathe {
    to {
      opacity: 0.55;
    }
  }
</style>
