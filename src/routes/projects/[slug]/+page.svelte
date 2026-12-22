<script lang="ts">
  import Prose from "#lib/components/Prose.svelte";
  import { SITE_TITLE } from "#lib/config.ts";

  let { data } = $props();
</script>

<svelte:head>
  <title>{data.entry.name} | {SITE_TITLE}</title>
  <meta name="description" content={data.entry.description} />
</svelte:head>

<Prose title={data.entry.name} body={data.component}>
  {#snippet label()}
    {#if data.entry.github}
      <a href={data.entry.github}>github</a>
    {:else}
      {data.entry.employer?.toLowerCase()}
    {/if}
  {/snippet}
</Prose>
