<script lang="ts">
  // pfp's live `top` view.
  import Figure from "./Figure.svelte";

  const rows = [
    { fn: "WP_Hook::apply_filters", pct: 38 },
    { fn: "json_encode", pct: 22 },
    { fn: "Repository::all", pct: 16 },
    { fn: "PDOStatement::execute", pct: 11 },
    { fn: "array_map", pct: 8 },
    { fn: "mysqli::query", pct: 5 },
  ];
</script>

<Figure
  title="$ pfp -p 4821 -f top"
  meta="999 Hz"
  label="pfp in live top mode, showing the share of CPU time spent in each PHP function"
>
  <div class="rows">
    <span>function</span><span class="self">self</span>
    {#each rows as row, i (row.fn)}
      <span class="fn">{row.fn}</span>
      <span class="pct">{row.pct}%</span>
      <span class="bar" style="width: {(row.pct / rows[0].pct) * 100}%; --i: {i}"></span>
    {/each}
  </div>
  <div class="status">4996/5000 samples · 3.1 MB RSS</div>
</Figure>

<style>
  .rows {
    display: grid;
    grid-template-columns: auto auto 1fr;
    gap: 0.5rem 1rem;
    align-items: center;
  }

  .self {
    grid-column: 2 / -1;
  }

  .fn {
    color: var(--color-ink);
  }

  .pct {
    text-align: right;
  }

  .bar {
    height: 0.5rem;
    background: var(--color-ink);
    transform-origin: left;
    animation: grow 0.6s ease-out calc(var(--i) * 0.08s) backwards;
  }

  .status {
    margin-top: 1rem;
  }

  @keyframes grow {
    from {
      transform: scaleX(0);
    }
  }
</style>
