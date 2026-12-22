<!-- The frame every project figure shares: a caption line over a drawing in ink and greys. -->
<script lang="ts">
  import type { Snippet } from "svelte";

  let {
    title,
    meta,
    label,
    children,
  }: { title: string; meta: string; label: string; children: Snippet } = $props();
</script>

<div class="figure" role="img" aria-label={label}>
  <div class="caption"><span>{title}</span><span>{meta}</span></div>
  {@render children()}
</div>

<style>
  .figure {
    border: 1px solid var(--color-rule);
    border-radius: 0.25rem;
    padding: 0 1rem 1rem;
    color: var(--color-text-muted);
    font-family: var(--font-mono);
    font-size: 0.75rem;
    line-height: 1.5;
  }

  .caption {
    display: flex;
    justify-content: space-between;
    gap: 1rem;
    margin: 0 -1rem 1rem;
    padding: 0.5rem 1rem;
    border-bottom: 1px solid var(--color-rule);
  }

  .caption span:first-child {
    color: var(--color-ink);
  }
</style>
