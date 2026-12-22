<!-- The upstairs at night, cut away. The decoy phone sits in the office lamp's glow
     while the real one lights up a duvet across the hallway. Every so often the hall
     light comes on, and the duvet goes dark until it passes. Wordless, pure CSS. -->
<svg class="plate" viewBox="0 0 600 300" aria-hidden="true">
  <defs>
    <radialGradient id="duvet-glow" gradientUnits="userSpaceOnUse" cx="446" cy="196" r="120">
      <stop offset="0.1" stop-color="#fff" />
      <stop offset="0.55" stop-color="#d4d4d4" />
      <stop offset="1" stop-color="#6a6a6a" />
    </radialGradient>
    <linearGradient id="lamp-glow" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0" stop-color="#fff" stop-opacity="0.75" />
      <stop offset="1" stop-color="#fff" stop-opacity="0.18" />
    </linearGradient>
  </defs>

  <!-- Office -->
  <path class="glow" d="M66 142 L94 142 L142 200 H22 Z" />
  <path
    class="faint"
    d="M30 62 H84 M30 66 V40 M38 62 V44 H44 V62 M44 62 V48 H49 V62 M56 62 L62 45"
  />
  <path class="line" d="M14 200 H160 M24 200 V262 M150 200 V262 M112 200 V222 H150" />
  <path class="line" d="M46 200 H68 M57 200 L46 158 L78 130" />
  <path class="shade" d="M72 126 L88 126 L97 143 H63 Z" />
  <path class="line" d="M117 200 C117 212 134 206 136 230 S150 246 168 246" />
  <g class="decoy">
    <rect x="109" y="172" width="15" height="28" rx="2.5" />
    <path d="M112 193 L121 177" />
  </g>

  <!-- Hallway, dark until someone comes -->
  <g class="hall">
    <path class="lit" d="M194 0 H306 V262 H194 Z" />
    <path class="spill" d="M308 262 H398 L308 112 Z" />
    <path
      class="parent"
      d="M249 128 a10.5 11.5 0 1 1 7 0 q16 3 18 20 l5 42 q0 5 -5 5 l-3 -22 l1 30 l5 40 h-11 l-1 19 h-9 l-2 -19 h-3 l-2 19 h-9 l-1 -19 h-11 l5 -40 l1 -30 l-3 22 q-5 0 -5 -5 l5 -42 q2 -17 18 -20 Z"
    />
  </g>
  <path class="line" d="M250 0 V34" />
  <path class="pendant" d="M243 34 H257 L265 48 H235 Z" />
  <path class="wall" d="M193 0 V104 M307 0 V104" />
  <path class="line" d="M193 104 V262 M307 104 V262" />

  <!-- Bedroom -->
  <path class="line" d="M336 36 H396 V110 H336 Z M366 36 V110 M336 73 H396" />
  <path class="moon" d="M386 47 a11 11 0 1 0 3 17 a9 9 0 0 1 -3 -17 Z" />
  <path class="star" d="M346 50 h0 M354 92 h0 M377 98 h0 M343 81 h0 M358 63 h0" />
  <path
    class="line"
    d="M328 256 h36 v6 h-36 Z M332 250 h34 v6 h-34 Z M329 244 h32 v6 h-32 Z M334 238 h30 v6 h-30 Z"
  />

  <path class="line" d="M576 164 V262 M394 232 H576 M398 246 H576 M398 232 V262" />
  <g class="asleep">
    <path class="pillow" d="M536 232 Q532 214 548 214 H568 Q578 216 574 232 Z" />
    <path class="hair" d="M538 224 a13 13 0 0 1 24 -8 q3 8 -2 14 h-20 Z" />
    <path
      class="cover"
      d="M396 236 Q398 218 424 214 Q452 194 480 206 Q512 196 532 206 Q548 214 546 236 Z"
    />
    <path class="line" d="M424 214 Q440 220 446 232 M480 206 Q490 218 488 232" />
  </g>
  <g class="awake">
    <path
      class="tent"
      d="M394 236 C400 206 424 188 440 168 C456 148 474 133 494 133 C514 133 526 152 535 176 C544 200 562 212 566 236 Z"
    />
    <path
      class="boy"
      d="M486 176 q-13 -2 -14 -14 q-1 -15 14 -17 q17 -1 18 14 q0 9 -6 14 q17 10 23 33 q4 16 2 30 H436 q-6 0 -5 -6 q2 -5 9 -6 l20 -3 q-8 -16 -5 -20 l-5 0 q-3 -1 -2 -5 l18 -4 q10 -11 17 -16 Z"
    />
    <path
      class="fold"
      d="M424 236 Q424 216 434 200 M546 236 Q544 206 526 178 M410 236 Q411 224 417 216"
    />
    <rect
      class="phone"
      x="441"
      y="186"
      width="6"
      height="18"
      rx="1.5"
      transform="rotate(-14 444 195)"
    />
  </g>

  <path class="floor" d="M0 262 H600" />
  <path
    class="faint"
    d="M0 274 H600 M60 262 V274 M170 262 V274 M282 262 V274 M390 262 V274 M505 262 V274"
  />
</svg>

<style>
  .plate {
    height: auto;
    border-color: var(--color-ink);
    background: var(--color-ink);
    fill: none;
    stroke-linecap: round;
    stroke-linejoin: round;
  }

  .line,
  .fold {
    stroke: #8a8a8a;
  }

  .faint {
    stroke: #444;
  }

  .floor,
  .wall {
    stroke: #8a8a8a;
    stroke-width: 2;
  }

  .glow {
    fill: url("#lamp-glow");
  }

  .shade,
  .lit,
  .moon,
  .phone {
    fill: var(--color-background);
  }

  .decoy,
  .pendant,
  .boy,
  .parent,
  .hair {
    fill: var(--color-ink);
  }

  .decoy {
    stroke: var(--color-background);
  }

  .spill {
    fill: var(--color-background);
    opacity: 0.14;
  }

  .star {
    stroke: var(--color-background);
    stroke-width: 2;
  }

  .pillow,
  .cover {
    fill: #2a2a2a;
    stroke: #8a8a8a;
  }

  .hair,
  .pendant {
    stroke: #8a8a8a;
  }

  .tent {
    fill: url("#duvet-glow");
  }

  .phone {
    stroke: var(--color-ink);
  }

  .hall,
  .asleep {
    opacity: 0;
  }

  .hall {
    animation: hall 18s infinite;
  }

  .asleep {
    animation: asleep 18s infinite;
  }

  .awake {
    animation: awake 18s infinite;
  }

  @keyframes hall {
    0%,
    55% {
      opacity: 0;
    }
    56%,
    76% {
      opacity: 1;
    }
    77%,
    100% {
      opacity: 0;
    }
  }

  @keyframes asleep {
    0%,
    57% {
      opacity: 0;
    }
    58%,
    85% {
      opacity: 1;
    }
    86%,
    100% {
      opacity: 0;
    }
  }

  @keyframes awake {
    0%,
    57% {
      opacity: 1;
    }
    58%,
    85% {
      opacity: 0;
    }
    86%,
    100% {
      opacity: 1;
    }
  }
</style>
