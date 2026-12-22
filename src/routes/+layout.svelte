<script lang="ts">
  import "../app.css";
  import "../code.css";
  import "@fontsource-variable/geist";
  import "@fontsource-variable/geist/wght-italic.css";
  import "@fontsource-variable/geist-mono";
  import Nav from "#lib/components/Nav.svelte";
  import { SITE_TITLE } from "#lib/config.ts";
  import Footer from "#lib/components/Footer.svelte";
  interface Props {
    children?: import("svelte").Snippet;
  }

  let { children }: Props = $props();
</script>

<svelte:head>
  <link rel="alternate" type="application/atom+xml" title={SITE_TITLE} href="/rss.xml" />
</svelte:head>

<a class="skip" href="#content">Skip to content</a>

<div class="page">
  <Nav />
  <main id="content">
    {@render children?.()}
  </main>
  <Footer />
</div>

<style>
  .page {
    display: flex;
    flex-direction: column;
    width: min(100%, 50rem);
    min-height: 100dvh;
    margin: 0 auto;
    padding: 3rem 1.25rem 2rem;
  }

  main {
    flex: 1;
    padding: 2.5rem 0 4rem;
  }

  .skip {
    position: absolute;
    left: 1em;
    top: -3em;
    padding: 0.5em 1em;
    background: var(--color-background);
    z-index: 1;
  }

  .skip:focus {
    top: 1em;
  }
</style>
