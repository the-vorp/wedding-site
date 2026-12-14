<script>
  import '../app.css';
  import { page } from '$app/state';
  import { site } from '#lib/site';
  let { children } = $props();
  const onHome = $derived(page.url.pathname === '/');
</script>

<header class:overlay={onHome}>
  <a class="mono" href="/" aria-label="Home">{site.monogram}</a>
  <nav aria-label="Main">
    {#each site.nav as l}
      <a href={l.href} aria-current={page.url.pathname === l.href ? 'page' : undefined}>{l.label}</a>
    {/each}
  </nav>
  <a class="btn rsvp" href="/rsvp">RSVP</a>
</header>

<main>{@render children()}</main>

<footer>
  <p class="script">{site.names}</p>
  <p>{site.date} · {site.place}</p>
</footer>

<style>
  header {
    display: flex; align-items: center; justify-content: space-between;
    padding: 1.2rem var(--pad); background: var(--cream); color: var(--ink);
  }
  header.overlay { position: absolute; inset: 0 0 auto; z-index: 5; background: none; color: #fff; }
  .mono { font: 300 1.1rem var(--serif); text-decoration: none; color: inherit; letter-spacing: 0.1em; }
  nav { display: flex; gap: clamp(1rem, 3vw, 2.5rem); }
  nav a { color: inherit; text-decoration: none; font: 300 0.85rem var(--serif); letter-spacing: 0.06em; padding-bottom: 2px; border-bottom: 1px solid transparent; }
  nav a[aria-current='page'], nav a:hover { border-color: currentColor; }
  .rsvp { padding: 0.3rem 1.2rem; }
  footer { background: var(--forest); color: var(--cream); text-align: center; padding: 3.5rem 1rem; }
  footer p { margin: 0 auto 0.25rem; font: 300 0.85rem var(--serif); letter-spacing: 0.08em; }
  footer .script { font-size: 2rem; letter-spacing: 0; }
  @media (max-width: 640px) { .rsvp { display: none; } }
</style>
