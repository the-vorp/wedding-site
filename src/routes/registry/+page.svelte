<script>
  import { site } from '#lib/site';
</script>

<svelte:head><title>Registry · {site.names}</title></svelte:head>

<section class="section" style="background:var(--cream)">
  <div class="wrap">
    <h2>Registry</h2>
    <p>Your presence is the greatest gift of all. If you wish to give something more, here are a few ideas.</p>
    <div class="list">
      {#each site.registry as r}
        <div class="item">
          <h3>{r.name}</h3>
          <p>{r.text}</p>
          <a class="btn" href={r.url} target="_blank" rel="noopener">Visit</a>
        </div>
      {/each}
    </div>
  </div>
</section>

<style>
  .list { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 3rem; margin-top: 3rem; }
  .item { border-top: 1px solid var(--line); padding-top: 1.5rem; }
  .item h3 { font-size: 1.5rem; }
</style>
