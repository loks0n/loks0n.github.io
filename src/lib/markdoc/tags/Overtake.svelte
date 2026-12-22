<!-- Luke overtakes a delayed LNER train by bicycle. The bike pedals on the spot while the
     railway slides by, repeating every 1600 units. Pure CSS. -->
<script lang="ts">
  const LOOP = 1600;
  const coaches = [980, 1310];
  // Passengers with nowhere to go, by window
  const heads = [1, 2, 5, 6, 8];
  const spokes = [0, 45, 90, 135];
</script>

{#snippet windows(x: number, count: number)}
  {#each { length: count }, i (i)}
    <rect class="window" x={x + i * 27} y="104" width="20" height="18" rx="3" />
    {#if heads.includes(i)}
      <path
        class="head"
        d="M{x +
          i * 27 +
          4} 122 q0 -5 6 -5 t6 5 Z m2.8 -8.5 a3.2 3.2 0 1 0 6.4 0 a3.2 3.2 0 1 0 -6.4 0"
      />
    {/if}
  {/each}
{/snippet}

{#snippet bogie(x: number)}
  <path class="line" d="M{x} 162 h44" />
  <circle class="wheel" cx={x + 8} cy="168" r="7" />
  <circle class="wheel" cx={x + 36} cy="168" r="7" />
{/snippet}

{#snippet leg()}
  <path d="M223 154 V179" />
  <g class="shin"><path d="M223 179 V204 h5" /></g>
{/snippet}

<svg
  class="plate"
  viewBox="0 22 600 212"
  role="img"
  aria-label="Luke cycling past a stationary LNER train. The departure board says the 16:46 is delayed."
>
  <g class="railway">
    <path class="faint" d="M0 60 H2200" />
    {#each { length: 11 }, i (i)}
      <path
        class="line"
        transform="translate({i * 200 + 30})"
        d="M0 175 V40 L-34 52 V60 M-34 52 H0"
      />
    {/each}
    {#each [-LOOP, 0, LOOP] as offset (offset)}
      <g transform="translate({offset})">
        <path class="line" d="M1200 92 l16 -16 l-14 -16 M1192 60 h20" />
        {#each coaches as x (x)}
          <path class="body" d="M{x} 98 q0 -6 6 -6 h312 q6 0 6 6 v64 h-324 Z" />
          <path
            class="line"
            d="M{x + 324} 104 h6 M{x + 324} 154 h6 M{x + 14} 98 h18 v64 h-18 Z M{x +
              292} 98 h18 v64 h-18 Z"
          />
          {@render windows(x + 44, 9)}
          {@render bogie(x + 30)}
          {@render bogie(x + 250)}
        {/each}
        <path
          class="body"
          d="M1640 98 q0 -6 6 -6 H1868 C1916 92 1950 120 1974 144 Q1986 162 1966 162 H1640 Z"
        />
        <path class="line" d="M1654 98 h18 v64 h-18 Z M1836 98 h18 v64 h-18 Z M1866 146 H1975" />
        <path
          class="screen"
          d="M1886 98 C1910 102 1928 114 1942 127 L1902 127 Q1890 124 1886 98 Z"
        />
        {@render windows(1684, 5)}
        {@render bogie(1670)}
        {@render bogie(1870)}

        <path class="line" d="M460 175 V122 M540 175 V122" />
        <rect class="board" x="444" y="84" width="112" height="42" rx="3" />
        <text x="454" y="102">16:46 York</text>
        <text class="late" x="454" y="117">Delayed</text>
      </g>
    {/each}
  </g>
  <path class="line" d="M0 175 H600" />
  <path class="road" d="M0 214.5 H600" />

  <path class="wind" d="M118 132 h34 M96 144 h44 M126 156 h26" />
  <g class="bike">
    {#each [206, 270] as x (x)}
      <circle class="tyre" cx={x} cy="192" r="21" />
      <g class="spokes" style="transform-origin: {x}px 192px">
        {#each spokes as angle (angle)}
          <path d="M{x - 20} 192 h40" transform="rotate({angle} {x} 192)" />
        {/each}
      </g>
    {/each}
    <g class="leg far">{@render leg()}</g>
    <path class="crank" d="M233 186 V200" />
    <path
      class="frame"
      d="M206 192 L225 163 L258 162 L233 193 Z L224 158 M218 157 h12 M257 157 L270 192 M257 157 h8 q7 1 4 8 h-4"
    />
    <g class="leg">{@render leg()}</g>
    <path class="torso" d="M223 154 Q230 132 250 131" />
    <path class="arm" d="M250 132 L256 149 L267 158" />
    <circle class="face" cx="261" cy="118" r="8" />
    <path
      class="scarf"
      d="M254 126 Q242 118 231 124 T210 120 L209 126 Q220 131 232 130 T254 131 Z"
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

  .line,
  .window,
  .wheel {
    stroke: var(--color-mark);
  }

  .faint {
    stroke: var(--color-rule);
  }

  .body,
  .road {
    stroke: var(--color-ink);
  }

  .body,
  .wheel {
    fill: var(--color-background);
  }

  .window {
    fill: var(--color-surface);
  }

  .head {
    fill: var(--color-mark);
  }

  .screen,
  .board,
  .face {
    fill: var(--color-ink);
  }

  text {
    fill: var(--color-background);
    font-family: var(--font-mono);
    font-size: 12px;
  }

  .late {
    animation: blink 2s step-end infinite;
  }

  .wind {
    stroke: var(--color-mark);
    animation: wind 1.4s ease-in-out infinite alternate;
  }

  .bike {
    stroke: var(--color-ink);
    stroke-width: 2;
  }

  .spokes {
    stroke-width: 0.5;
    animation: turn 1.7s linear infinite;
  }

  .crank {
    transform-origin: 233px 193px;
    animation: turn 1s linear infinite;
  }

  .leg,
  .arm {
    stroke-width: 5;
  }

  .torso {
    stroke-width: 11;
  }

  .leg {
    transform: rotate(-65.2deg);
    transform-origin: 223px 154px;
    animation: thigh 1s linear infinite;
  }

  .shin {
    transform: rotate(95.8deg);
    transform-origin: 223px 179px;
    animation: shin 1s linear infinite;
  }

  .far,
  .far .shin {
    animation-delay: -0.5s;
  }

  .far {
    stroke: var(--color-text-muted);
  }

  .scarf {
    fill: var(--color-background);
    stroke-width: 1.25;
    transform-origin: 254px 128px;
    animation: flutter 0.7s ease-in-out infinite alternate;
  }

  .railway {
    animation: pass 22s linear infinite;
  }

  @keyframes pass {
    to {
      transform: translateX(-1600px);
    }
  }

  @keyframes turn {
    to {
      transform: rotate(360deg);
    }
  }

  @keyframes flutter {
    from {
      transform: rotate(-5deg);
    }
    to {
      transform: rotate(7deg) scaleX(0.95);
    }
  }

  @keyframes wind {
    to {
      transform: translateX(-14px);
      opacity: 0.4;
    }
  }

  @keyframes blink {
    75% {
      opacity: 0;
    }
  }

  /* Hip and knee angles that keep the foot on the pedal through one turn of the crank */
  @keyframes thigh {
    0% {
      transform: rotate(-65.2deg);
    }
    12.5% {
      transform: rotate(-65.7deg);
    }
    25% {
      transform: rotate(-55.2deg);
    }
    37.5% {
      transform: rotate(-40.6deg);
    }
    50% {
      transform: rotate(-32deg);
    }
    62.5% {
      transform: rotate(-34.3deg);
    }
    75% {
      transform: rotate(-42.9deg);
    }
    87.5% {
      transform: rotate(-54.9deg);
    }
    100% {
      transform: rotate(-65.2deg);
    }
  }

  @keyframes shin {
    0% {
      transform: rotate(95.8deg);
    }
    12.5% {
      transform: rotate(83.9deg);
    }
    25% {
      transform: rotate(63.4deg);
    }
    37.5% {
      transform: rotate(43.6deg);
    }
    50% {
      transform: rotate(39.4deg);
    }
    62.5% {
      transform: rotate(55.6deg);
    }
    75% {
      transform: rotate(77.1deg);
    }
    87.5% {
      transform: rotate(93deg);
    }
    100% {
      transform: rotate(95.8deg);
    }
  }
</style>
