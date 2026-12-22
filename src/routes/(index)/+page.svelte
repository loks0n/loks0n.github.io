<script lang="ts">
  import { SITE_TITLE, SITE_DESCRIPTION } from "#lib/config.ts";
  import DateFormat from "#lib/components/DateFormat.svelte";

  let { data } = $props();
</script>

<svelte:head>
  <title>{SITE_TITLE}</title>
  <meta name="description" content={SITE_DESCRIPTION} />
</svelte:head>

<h1 class="sr-only">Blog</h1>
<p class="lede">
  I'm Luke, and I lead the Cloud team at <a href="https://appwrite.io">Appwrite</a>. The work is on
  <a href="/projects">projects</a>, there's more <a href="/about">about me</a>, and my posts are
  below.
</p>

<ol class="timeline">
  {#each data.posts as post (post.slug)}
    <li class="row">
      <span class="label"><DateFormat date={post.date} /></span>
      <a href={`/${post.slug}`}>{post.title}</a>
    </li>
  {/each}
</ol>

<style>
  ol {
    margin-top: 2.5rem;
  }

  li a {
    justify-self: start;
    text-decoration-color: transparent;
  }
</style>
