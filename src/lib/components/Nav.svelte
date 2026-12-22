<script>
  import { page } from "$app/state";
  import { SITE_TITLE } from "#lib/config.ts";

  const links = [
    { name: "blog", url: "/" },
    { name: "projects", url: "/projects" },
    { name: "about", url: "/about" },
  ];
</script>

<header>
  <div>
    <a class="name" href="/">{SITE_TITLE}</a>
    <p>Engineering Lead, Cloud at Appwrite</p>
  </div>
  <nav class="label">
    {#each links as link (link.url)}
      <a
        href={link.url}
        aria-current={page.url.pathname === link.url ? "page" : undefined}
        class:active={link.url === "/"
          ? page.url.pathname === "/"
          : page.url.pathname.startsWith(link.url)}
      >
        {link.name}
      </a>
    {/each}
  </nav>
</header>

<style>
  header {
    display: flex;
    flex-wrap: wrap;
    align-items: last baseline;
    justify-content: space-between;
    gap: 1rem;
    padding-bottom: 1.25rem;
    border-bottom: 1px solid var(--color-rule);
  }

  .name {
    font-size: 1.5rem;
    font-weight: 600;
    letter-spacing: -0.025em;
    line-height: 1.2;
    text-decoration: none;
  }

  p {
    color: var(--color-text-muted);
  }

  nav {
    display: flex;
    gap: 1.25rem;
  }

  nav a:not(.active) {
    color: inherit;
    text-decoration-color: transparent;
  }

  nav a:hover {
    color: var(--color-ink);
  }
</style>
