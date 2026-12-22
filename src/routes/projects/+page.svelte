<script lang="ts">
  import { SITE_TITLE } from "#lib/config.ts";

  let { data } = $props();
  const work = $derived(data.projects.filter((p) => p.employer));
  const side = $derived(data.projects.filter((p) => !p.employer));
</script>

<svelte:head>
  <title>Projects | {SITE_TITLE}</title>
  <meta
    name="description"
    content="Things Luke B. Silver has built, at Appwrite and on the side."
  />
</svelte:head>

<h1 class="sr-only">Projects</h1>
{#each [{ title: "at appwrite", items: work }, { title: "on the side", items: side }] as group (group.title)}
  <section class="row">
    <h2 class="label">{group.title}</h2>
    <ul class="entries">
      {#each group.items as project (project.slug)}
        <li>
          <a href="/projects/{project.slug}">{project.name}</a>
          <p>{project.description}</p>
        </li>
      {/each}
    </ul>
  </section>
{/each}
