<script lang="ts">
  import { SITE_TITLE } from "#lib/config.ts";
  import DateFormat from "#lib/components/DateFormat.svelte";
  import Prose from "#lib/components/Prose.svelte";
  import ReadingProgress from "#lib/components/ReadingProgress.svelte";
  import type { PageData } from "./$types";

  interface Props {
    data: PageData;
  }

  let { data }: Props = $props();
</script>

<ReadingProgress />

<svelte:head>
  <title>{data.entry.title} | {SITE_TITLE}</title>
  <meta name="description" content={data.entry.excerpt || data.entry.title} />
</svelte:head>

<Prose title={data.entry.title} body={data.component}>
  {#snippet label()}<DateFormat date={data.entry.date} />{/snippet}
</Prose>
