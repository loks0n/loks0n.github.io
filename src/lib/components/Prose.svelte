<!-- An Entry's page: a label in the gutter, then the title and its rendered markdoc. -->
<script lang="ts">
  import type { Component, Snippet } from "svelte";

  let { title, body: Body, label }: { title: string; body: Component; label: Snippet } = $props();
</script>

<div class="row">
  <p class="label">{@render label()}</p>
  <div class="prose">
    <h1>{title}</h1>
    <Body />
  </div>
</div>

<style>
  .prose > :global(* + *),
  .prose > :global(article > * + *),
  .prose :global(blockquote > * + *) {
    margin-top: 1.25rem;
  }

  .prose :global {
    p,
    li {
      text-wrap: pretty;
    }

    em {
      font-style: italic;
    }

    :is(h2, h3, h4, h5, h6) {
      margin-top: 2.25rem;
      letter-spacing: -0.015em;
      line-height: 1.3;
    }

    :is(h2, h3, h4, h5, h6) + * {
      margin-top: 0.75rem;
    }

    h2 {
      font-size: 1.3125rem;
    }

    h3 {
      font-size: 1.125rem;
    }

    .heading-anchor {
      position: absolute;
      translate: -1.25em;
      color: var(--color-mark);
      font-weight: 400;
      text-decoration: none;
      opacity: 0;
      transition: opacity var(--transition-fast);
    }

    :is(h2, h3, h4, h5, h6):hover > .heading-anchor {
      opacity: 1;
    }

    :is(ul, ol) {
      padding-left: 1.25rem;
    }

    ul {
      list-style: none;
    }

    li + li {
      margin-top: 0.5rem;
    }

    li > :is(ul, ol) {
      margin-top: 0.5rem;
    }

    ul > li {
      position: relative;
    }

    ul > li::before {
      content: "";
      position: absolute;
      left: -1.25rem;
      top: 0.8em;
      width: 0.4rem;
      border-top: 1px solid var(--color-mark);
    }

    blockquote {
      border-left: 1px solid var(--color-mark);
      padding-left: 1.25rem;
      color: var(--color-text-muted);
    }

    hr {
      border: 0;
      border-top: 1px solid var(--color-rule);
    }

    :not(pre) > code {
      background: var(--color-surface);
      font-family: var(--font-mono);
      font-size: 0.875em;
      padding: 0.1em 0.3em;
      border-radius: 0.25em;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.875rem;
      line-height: 1.4;
      font-variant-numeric: tabular-nums;
    }

    :is(th, td) {
      text-align: left;
      padding: 0.6em 1em 0.6em 0;
      vertical-align: top;
      border-bottom: 1px solid var(--color-rule);
    }

    th {
      color: var(--color-ink);
      font-weight: 500;
    }
  }
</style>
