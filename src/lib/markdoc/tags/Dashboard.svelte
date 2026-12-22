<script lang="ts">
  // The Grafana dashboard for the api-health HTTPProbe. Pure CSS motion.
  import Figure from "./Figure.svelte";

  const W = 400;
  const H = 100;
  const MAX = 160;
  // One period of latency samples in ms. The first follows the last, so the scroll loops.
  const ms = [
    88, 94, 86, 102, 97, 91, 118, 104, 95, 89, 93, 126, 142, 109, 98, 92, 87, 96, 101, 90, 113, 99,
    94, 85, 91, 107, 131, 103, 95, 90,
  ];
  const line = [...ms, ...ms, ms[0]]
    .map((v, i) => `${i ? "L" : "M"}${((i * W) / ms.length).toFixed(1)} ${H - (v / MAX) * H}`)
    .join("");

  const stats = [
    { name: "status", value: "up", unit: "" },
    { name: "p95 latency", value: "142", unit: "ms" },
    { name: "uptime 24h", value: "99.98", unit: "%" },
    { name: "tls expiry", value: "27", unit: "d" },
  ];
  const states = ["up", "degraded", "down"];
  const history = Array.from({ length: 48 }, (_, i) =>
    i === 16 || i === 17 ? "degraded" : i === 34 ? "down" : "up",
  );
</script>

<Figure
  title="api-health"
  meta="last 1h"
  label="Grafana dashboard for the api-health HTTP probe: status up, p95 latency 142ms, 99.98% uptime, with a live latency time series"
>
  <div class="stats">
    {#each stats as stat (stat.name)}
      <div>{stat.name}<strong>{stat.value}<small>{stat.unit}</small></strong></div>
    {/each}
  </div>

  <div class="heading">response time, ms</div>
  <div class="chart">
    {#each [150, 100, 50, 0] as tick (tick)}
      <span class="tick" style="bottom: {(tick / MAX) * 100}%"><i>{tick}</i></span>
    {/each}
    <svg viewBox="0 0 {W} {H}" preserveAspectRatio="none" aria-hidden="true">
      <path d={line} />
    </svg>
  </div>

  <div class="heading">
    state history
    <span class="key">
      {#each states as state (state)}<span><i class={state}></i>{state}</span>{/each}
    </span>
  </div>
  <div class="history">
    {#each history as state, i (i)}<i class={state}></i>{/each}
  </div>
</Figure>

<style>
  .stats {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1rem;
  }

  strong {
    display: block;
    font-family: var(--font-sans);
    font-size: 1.375rem;
    font-weight: 500;
    letter-spacing: -0.02em;
  }

  small {
    margin-left: 0.1em;
    color: var(--color-text-muted);
    font-size: 0.8125rem;
    letter-spacing: 0;
  }

  .heading {
    display: flex;
    justify-content: space-between;
    margin: 1.5rem 0 0.5rem;
  }

  .chart {
    position: relative;
    height: 7rem;
    padding-left: 2rem;
  }

  .tick {
    position: absolute;
    left: 2rem;
    right: 0;
    border-top: 1px solid var(--color-rule);
  }

  .tick i {
    position: absolute;
    right: calc(100% + 0.5rem);
    translate: 0 -50%;
  }

  svg {
    position: relative;
    width: 100%;
    height: 100%;
    overflow: hidden;
  }

  path {
    fill: none;
    stroke: var(--color-ink);
    stroke-width: 1.25;
    stroke-linejoin: round;
    vector-effect: non-scaling-stroke;
    animation: scroll 40s linear infinite;
  }

  .history {
    display: flex;
    gap: 2px;
    height: 1.25rem;
  }

  .history i {
    flex: 1;
  }

  .key {
    display: flex;
    gap: 1rem;
  }

  .key i {
    display: inline-block;
    width: 0.5rem;
    height: 0.5rem;
    margin-right: 0.5em;
  }

  .up {
    background: var(--color-rule);
  }

  .degraded {
    background: var(--color-mark);
  }

  .down {
    background: var(--color-ink);
  }

  @keyframes scroll {
    to {
      transform: translateX(-400px);
    }
  }

  @media (max-width: 640px) {
    .stats {
      grid-template-columns: repeat(2, 1fr);
    }
  }
</style>
