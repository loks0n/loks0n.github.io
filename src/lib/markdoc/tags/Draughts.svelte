<!-- A position from a rapid-draughts game between two AlphaBeta players, last move shaded. -->
<script lang="ts">
  const board = [
    "···●·●·●",
    "······●·",
    "···●···●",
    "········",
    "·○···○·●",
    "····○·○·",
    "···○·○··",
    "····○·○·",
  ].join("");
  const moved = [33, 42];

  // A zero-length line per matching square, which a round or square line cap turns into a shape
  const marks = (match: (piece: string, i: number) => boolean) =>
    [...board]
      .map((piece, i) => (match(piece, i) ? `M${(i % 8) + 0.5} ${Math.floor(i / 8) + 0.5}h0` : ""))
      .join("");
</script>

<svg
  class="plate"
  viewBox="-5 -0.75 18 9.5"
  role="img"
  aria-label="A draughts board partway through a game"
>
  <path class="square" d={marks((_, i) => (i + Math.floor(i / 8)) % 2 === 1)} />
  <path class="moved" d={marks((_, i) => moved.includes(i))} />
  <path class="piece" d={marks((piece) => piece !== "·")} />
  <path class="light" d={marks((piece) => piece === "○")} />
</svg>

<style>
  .plate {
    height: auto;
  }

  path {
    stroke-linecap: round;
  }

  .square,
  .moved {
    stroke-linecap: square;
  }

  .square {
    stroke: var(--color-surface);
    stroke-width: 1;
  }

  .moved {
    stroke: var(--color-rule);
    stroke-width: 1;
  }

  .piece {
    stroke: var(--color-ink);
    stroke-width: 0.64;
  }

  .light {
    stroke: var(--color-background);
    stroke-width: 0.56;
  }
</style>
