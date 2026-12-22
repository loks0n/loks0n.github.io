<script lang="ts">
  // Shape of a median edge execution, rounded from production metrics.
  import Figure from "./Figure.svelte";

  const TOTAL = 165;
  const spans = [
    { name: "execution", note: "millions a day", start: 0, ms: 165 },
    { name: "wait for runtime", note: "warm · ~98%", start: 0, ms: 2.5 },
    { name: "execute", note: "customer code", start: 2.5, ms: 158 },
    { name: "collect logs", note: "", start: 160.5, ms: 4.2 },
  ];
  const pct = (v: number) => `${(v / TOTAL) * 100}%`;
</script>

<Figure
  title="edge · all regions"
  meta="p50 ~{TOTAL}ms"
  label="A median edge execution takes around 165ms: a couple of milliseconds waiting for a warm runtime, almost all the rest executing customer code, and a few milliseconds collecting logs. About 2% of executions need a cold start, which takes a few seconds."
>
  {#each spans as span, i (span.name)}
    <div class="span" class:child={i}>
      <span><b>{span.name}</b>{span.note}</span>
      <span>{i ? "~" : ""}{Math.round(span.ms)}ms</span>
      <span class="lane">
        <i style="left: {pct(span.start)}; width: {pct(span.ms)}; --i: {i}"></i>
      </span>
    </div>
  {/each}
  <div class="cold">cold start on the other ~2%: create runtime, a few seconds</div>
</Figure>

<style>
  .span {
    display: grid;
    grid-template-columns: 1fr auto;
    column-gap: 0.75rem;
    margin-bottom: 0.875rem;
  }

  b {
    display: inline-block;
    min-width: 18ch;
    color: var(--color-ink);
  }

  .lane {
    grid-column: 1 / -1;
    position: relative;
    height: 0.5rem;
    margin-top: 0.25rem;
    background: var(--color-surface);
  }

  i {
    position: absolute;
    height: 100%;
    min-width: 2px;
    background: var(--color-mark);
    transform-origin: left;
    animation: grow 0.6s ease-out calc(var(--i) * 0.2s) backwards;
  }

  .child i {
    background: var(--color-ink);
  }

  @keyframes grow {
    from {
      transform: scaleX(0);
    }
  }
</style>
