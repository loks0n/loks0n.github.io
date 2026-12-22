<script lang="ts">
  import { SITE_TITLE } from "#lib/config.ts";
  import me from "./me.webp?enhanced";

  let { data } = $props();

  const jobs = [
    { dates: "2025 – now", role: "Engineering Lead, Cloud", company: "Appwrite" },
    { dates: "2023 – 2025", role: "Platform Engineer", company: "Appwrite" },
    { dates: "2020 – 2022", role: "Software Engineer", company: "THG" },
    { dates: "2019", role: "Software Engineer Intern", company: "Samsung" },
  ];
</script>

<svelte:head>
  <title>About | {SITE_TITLE}</title>
  <meta
    name="description"
    content="Luke B. Silver leads the Cloud team at Appwrite, which runs Appwrite Cloud and builds much of the product on top of it."
  />
</svelte:head>

<h1 class="sr-only">About</h1>

<div class="row intro">
  <enhanced:img src={me} alt="Luke B. Silver" sizes="136px" />
  <p class="lede">
    I lead the Cloud team at <a href="https://appwrite.io">Appwrite</a>. We run Appwrite Cloud,
    about twenty production Kubernetes clusters in six regions serving about 160 million requests a
    day, and we build a large part of the product on top of it.
  </p>
</div>

<section class="row">
  <h2 class="label">team</h2>
  <div>
    <p>
      That covers reliability and on-call, infrastructure and its cost, CI and deployment, the core
      server, billing and usage, the SDK generator and the SDKs it ships, and the libraries
      underneath them. There are four of us. Over the last 90 days we merged about 4,000 pull
      requests, left about 3,700 reviews and made over 11,000 commits, across more than a hundred
      repositories.
    </p>
  </div>
</section>

<section class="row">
  <h2 class="label">selected work</h2>
  <ul class="entries">
    {#each data.work as project (project.slug)}
      <li>
        <a href="/projects/{project.slug}">{project.name}</a>
        <p>{project.description}</p>
      </li>
    {/each}
  </ul>
</section>

<section class="experience">
  <h2 class="label">experience</h2>
  <ol class="timeline">
    {#each jobs as job (job.dates)}
      <li class="row">
        <span class="label">{job.dates}</span>
        <p><strong>{job.company}</strong> · {job.role}</p>
      </li>
    {/each}
  </ol>
</section>

{#if data.weeks.length}
  <section class="row">
    <h2 class="label">contributions</h2>
    <svg viewBox="0 0 {data.weeks.length * 12 - 2} 82" aria-hidden="true">
      {#each data.weeks as week, x (x)}
        {#each week as level, y (y)}
          {#if level >= 0}
            <rect
              x={x * 12}
              y={y * 12}
              width="10"
              height="10"
              rx="1"
              fill-opacity={[0.06, 0.2, 0.4, 0.65, 0.9][level]}
            />
          {/if}
        {/each}
      {/each}
    </svg>
  </section>
{/if}

<section class="row">
  <h2 class="label">contact</h2>
  <p><a href="https://www.linkedin.com/in/lukebsilver/">LinkedIn</a></p>
</section>

<style>
  .intro {
    align-items: start;
    row-gap: 1.25rem;
  }

  .intro :global(img) {
    width: var(--gutter);
    aspect-ratio: 1;
    object-fit: cover;
    object-position: 50% 30%;
    border-radius: 0.25rem;
  }

  .experience {
    margin: 3rem 0;
  }

  .experience h2 {
    margin-bottom: 0.5rem;
  }

  svg {
    width: 100%;
    align-self: center;
  }
</style>
