<script lang="ts">
  // Each control moves off -> audit -> enforce, staging first.
  import Figure from "./Figure.svelte";

  const columns = ["staging", "edge", "cloud", "mgmt + dns", "databases"];
  const rows = [
    { name: "Deny egress", states: ["enforce", "enforce", "enforce", "enforce", "enforce"] },
    { name: "Pod security", states: ["enforce", "enforce", "enforce", "enforce", "audit"] },
    { name: "Seccomp", states: ["enforce", "enforce", "enforce", "enforce", "enforce"] },
    { name: "Escape detection", states: ["enforce", "enforce", "", "", ""] },
  ];
</script>

<Figure
  title="security controls"
  meta="staging first"
  label="Rollout of four security controls across Appwrite's cluster groups. Each went to staging first, then audit mode, then enforce mode. Default-deny egress and the seccomp profile are enforced everywhere, pod security is enforced except on the database clusters where it audits, and escape detection runs on staging and edge. A network-policy alert caught a missing exception before customers did."
>
  <div class="grid">
    <span></span>
    {#each columns as column (column)}<span>{column}</span>{/each}
    {#each rows as row, r (row.name)}
      <span class="name">{row.name}</span>
      {#each row.states as state, c (c)}
        <span>
          {#if state}<i class={state} style="--d: {c * 0.9 + r * 0.25}s"></i>{:else}–{/if}
        </span>
      {/each}
    {/each}
  </div>

  <div class="key">
    <span><i class="audit"></i> audit</span>
    <span><i class="enforce"></i> enforce</span>
    <span class="alert">
      <span class="firing">NetworkPolicyDrops firing: edge → storage</span>
      <span class="resolved">NetworkPolicyDrops resolved: exception added to edge</span>
    </span>
  </div>
</Figure>

<style>
  .grid {
    display: grid;
    grid-template-columns: 1.6fr repeat(5, 1fr);
    margin-top: -0.5rem;
  }

  .grid > span {
    padding: 0.5rem 0;
    border-bottom: 1px solid var(--color-rule);
    text-align: center;
  }

  .grid > .name {
    color: var(--color-ink);
    font-family: var(--font-sans);
    font-size: 0.875rem;
    line-height: 1.3;
    text-align: left;
  }

  i {
    display: inline-block;
    width: 9px;
    height: 9px;
    border: 1px solid var(--color-mark);
    border-radius: 50%;
  }

  .audit {
    background: var(--color-mark);
  }

  .enforce {
    border-color: var(--color-ink);
    background: var(--color-ink);
  }

  .grid .audit {
    animation: off 0.6s var(--d) backwards;
  }

  .grid .enforce {
    animation: audit 2s var(--d) backwards;
  }

  .key {
    display: flex;
    flex-wrap: wrap;
    gap: 0.25rem 1rem;
    margin-top: 1rem;
  }

  .alert {
    display: grid;
    margin-left: auto;
  }

  .alert > span {
    grid-area: 1 / 1;
    text-align: right;
  }

  .firing {
    color: var(--color-ink);
    opacity: 0;
    animation: firing 2.4s 3s;
  }

  .resolved {
    animation: hidden 0.3s 5.4s backwards;
  }

  @keyframes off {
    from {
      background: var(--color-background);
    }
  }

  @keyframes audit {
    from {
      border-color: var(--color-mark);
      background: var(--color-background);
    }
    30%,
    70% {
      border-color: var(--color-mark);
      background: var(--color-mark);
    }
  }

  @keyframes firing {
    10%,
    90% {
      opacity: 1;
    }
  }

  @keyframes hidden {
    from {
      opacity: 0;
    }
  }

  @media (max-width: 640px) {
    .grid {
      font-size: 0.5625rem;
    }

    .grid > .name {
      font-size: 0.75rem;
    }

    .alert {
      margin-left: 0;
    }

    .alert > span {
      text-align: left;
    }
  }
</style>
