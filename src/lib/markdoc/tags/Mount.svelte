<script lang="ts">
  // How a build artifact reaches a pod, plus the four workload kinds.
  import Figure from "./Figure.svelte";

  const steps = [
    { title: "Object storage", body: "build.erofs", tag: "download, ~10× slower" },
    { title: "Mount agent", body: "loop + mount on host", tag: "mount, tens of ms" },
    { title: "Runtime pod", body: "/usr/code (read-only)", tag: "unprivileged" },
  ];
  const kinds = [
    { name: "deployment", note: "serves traffic", count: 2 },
    { name: "pool", note: "warm pods", count: 3 },
    { name: "sandbox", note: "untrusted code alone", count: 1 },
    { name: "job", note: "runs a build", count: 1 },
  ];
</script>

<Figure
  title="edge machine"
  meta="open-runtimes/orchestrator"
  label="On each machine, a build artifact downloads from object storage, the mount agent mounts it on the host in tens of milliseconds, and the runtime pod sees it read-only without a privileged container. The orchestrator runs deployments, pools, sandboxes and jobs."
>
  <div class="steps">
    {#each steps as step, i (step.title)}
      <div class="step" style="--i: {i}">
        <strong>{step.title}</strong>
        <div>{step.body}</div>
        <div>{step.tag}</div>
      </div>
    {/each}
  </div>

  <div class="kinds">
    {#each kinds as kind (kind.name)}
      <div>
        <div class="pods">
          {#each { length: kind.count }, n (n)}<i></i>{/each}
        </div>
        <strong>{kind.name}</strong>
        <div>{kind.note}</div>
      </div>
    {/each}
  </div>
</Figure>

<style>
  strong {
    font-family: var(--font-sans);
    font-size: 0.875rem;
    font-weight: 500;
  }

  .steps {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
  }

  .step {
    position: relative;
    padding: 1.25rem 1rem 0 0;
  }

  /* The rail into the next step, then the step's dot */
  .step:not(:last-child)::before {
    content: "";
    position: absolute;
    top: 6px;
    left: 0;
    width: 100%;
    border-top: 1px solid var(--color-rule);
  }

  .step::after {
    content: "";
    position: absolute;
    top: 3px;
    left: 0;
    width: 7px;
    height: 7px;
    border: 1px solid var(--color-mark);
    border-radius: 50%;
    background: var(--color-background);
    animation: arrive 4.5s calc(var(--i) * 1.5s) infinite;
  }

  .kinds {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1rem;
    margin-top: 1.25rem;
    padding-top: 1rem;
    border-top: 1px solid var(--color-rule);
  }

  .pods {
    display: flex;
    gap: 0.25rem;
    margin-bottom: 0.5rem;
  }

  .pods i {
    width: 0.75rem;
    height: 0.75rem;
    border: 1px solid var(--color-mark);
    border-radius: 2px;
  }

  @keyframes arrive {
    5%,
    30% {
      border-color: var(--color-ink);
      background: var(--color-ink);
    }
    40% {
      border-color: var(--color-mark);
      background: var(--color-background);
    }
  }

  @media (max-width: 640px) {
    .steps {
      grid-template-columns: 1fr;
    }

    .step {
      padding: 0 0 1rem 1.5rem;
    }

    .step:not(:last-child)::before {
      top: 10px;
      left: 3px;
      width: 0;
      height: 100%;
      border-left: 1px solid var(--color-rule);
    }

    .step::after {
      top: 7px;
    }

    .kinds {
      grid-template-columns: repeat(2, 1fr);
      margin-top: 0;
    }
  }
</style>
