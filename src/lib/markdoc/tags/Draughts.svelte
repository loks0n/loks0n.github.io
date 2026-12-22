<script lang="ts">
  // A recorded rapid-draughts game, AlphaBeta vs AlphaBeta, replayed as a CSS
  // flipbook: a reel of boards stepped through one at a time.
  import frames from "./draughts-frames.json";
  import Figure from "./Figure.svelte";

  const cells = frames.map((f) => f.board.replace(/\s/g, ""));

  // A zero-length line per matching square, which a round or square line cap turns into a shape
  const marks = (board: string, match: (piece: string, i: number) => boolean) =>
    [...board]
      .map((piece, i) => (match(piece, i) ? `M${(i % 8) + 0.5} ${Math.floor(i / 8) + 0.5}h0` : ""))
      .join("");

  const boards = cells.map((board, n) => ({
    moved: marks(board, (piece, i) => n > 0 && piece !== cells[n - 1][i]),
    pieces: marks(board, (piece) => piece !== "·"),
    light: marks(board, (piece) => "○◎".includes(piece)),
    darkKings: marks(board, (piece) => piece === "◉"),
    lightKings: marks(board, (piece) => piece === "◎"),
    darkCount: board.match(/[●◉]/g)?.length ?? 0,
    lightCount: board.match(/[○◎]/g)?.length ?? 0,
  }));
</script>

<Figure
  title="rapid-draughts"
  meta="alphaBeta vs alphaBeta"
  label="A recorded game of draughts between two AlphaBeta players, replayed move by move"
>
  <div class="viewport">
    <div
      class="reel"
      style="animation-duration: {boards.length *
        0.4}s; animation-timing-function: steps({boards.length})"
    >
      {#each boards as board, n (n)}
        <div class="frame">
          <svg viewBox="0 0 8 8">
            <path class="moved" d={board.moved} />
            <path class="piece" d={board.pieces} />
            <path class="light" d={board.light} />
            <path class="light king" d={board.darkKings} />
            <path class="king" d={board.lightKings} />
          </svg>
          <div>
            move {n}<br />{n % 2 ? "light" : "dark"} to play<br /><br />{board.darkCount} dark<br
            />{board.lightCount} light
          </div>
        </div>
      {/each}
    </div>
  </div>
</Figure>

<style>
  .viewport,
  .frame {
    height: 15rem;
  }

  .viewport {
    overflow: hidden;
  }

  .reel {
    animation: reel infinite;
  }

  .frame {
    display: flex;
    gap: 1.25rem;
  }

  svg {
    flex: none;
    width: 15rem;
    height: 15rem;
    background: repeating-conic-gradient(var(--color-surface) 0 25%, transparent 0 50%) 0 0 / 25%
      25%;
    box-shadow: inset 0 0 0 1px var(--color-rule);
  }

  path {
    stroke: var(--color-ink);
    stroke-linecap: round;
  }

  .moved {
    stroke: var(--color-rule);
    stroke-width: 1;
    stroke-linecap: square;
  }

  .piece {
    stroke-width: 0.64;
  }

  .light {
    stroke: var(--color-background);
    stroke-width: 0.56;
  }

  .king {
    stroke-width: 0.2;
  }

  @keyframes reel {
    to {
      transform: translateY(-100%);
    }
  }

  @media (max-width: 640px) {
    .viewport,
    .frame,
    svg {
      height: 12rem;
    }

    svg {
      width: 12rem;
    }
  }
</style>
