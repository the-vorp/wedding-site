<script>
  import { site } from '#lib/site';
</script>

<svelte:head><title>{site.names}</title></svelte:head>

<section class="hero img" style="background-image: linear-gradient(rgba(33,32,28,.4), rgba(33,32,28,.4)), url(/dc.jpg)">
  <div class="veil">
    <p class="date">{site.date}</p>
    <h1>{site.names.toUpperCase()}</h1>
    <p class="script place">{site.tagline}</p>
  </div>
</section>
<section class="section story" style="background:var(--cream)">
  <div class="wrap grid">
    <div class="img portrait" style="background-image:url(/ring.gif)" role="img" aria-label="The couple"></div>
    <div>
      <h2>{site.intro}</h2>
      <p>We fell in love in a Computer Graphics class. It was our first day of senior year when Jesse sat down next to me and struck up a conversation about our summer break.
        He sat by me the next class and the next, until he eventually asked me on a coffee date. I said yes, and a quiet coffee date turned into hours of talking and walking around local shops.
        Following that date, we went to an art center, the movies, a barcade, and we officially began our relationship on October 6th, 2023. The years since have been a whirlwind.
        We graduated together, started our careers, traveled to the mountains and beaches, attended concerts, visited zoos, aquariums, everything in between. I love going anywhere, doing anything,
        as long as he's there with me. I've been incredibly lucky to have him by my side since that Computer Graphics class, and I can't wait for everyone to celebrate our love with us! </p>
      <p>-Anna</p>
    </div>
  </div>
</section>

<section class="section venue" style="background:var(--cream)">
  <div class="wrap grid flip">
    <div>
      <h2>In the Heart of <span class="script">{site.place}</span></h2>
      <p>Annabella at Cedar Glen sets the scene for our wedding day. Built in 2002, Annabella blends traditional Southern architecture with lush gardens to create the perfect indoor-outdoor space for our celebration!</p>
      <p>Upon arrival, park in the back lot and head through the gate to the ceremony area.</p>
      <p><b>Address:</b> <a href="https://www.google.com/maps/search/?api=1&query=Annabella+At+Cedar+Glen+Huntsville+AL" target="_blank" rel="noopener">5264 Rustic Trail, Huntsville, Alabama 35811</a></p>
    </div>
    <div class="img landscape" style="background-image:url(/annabella.jpg)" role="img" aria-label="The venue"></div>
  </div>
</section>

<section class="section dark schedule" style="background:var(--olive);color:var(--cream)">
  <div class="wrap">
    <h2>Wedding Day Schedule</h2>
    <div class="events">
      {#each site.schedule as e}
        <div>
          <h3>{e.time}</h3>
          <p>{e.title}</p>
          <p class="small">{e.text}</p>
        </div>
      {/each}
    </div>
    <a class="btn" href="/rsvp">RSVP</a>
  </div>
</section>

<section class="section info" style="background:var(--cream)">
  <div class="wrap grid">
    <div>
      <h2>Useful <span class="script">Info</span></h2>
      {#each site.info as i}
        <h3>{i.title}</h3>
        <p>{i.text}</p>
      {/each}
    </div>
    <div>
      <h2><span class="script">Recommendations</span></h2>
      {#each site.recommendations as i}
        <h3>{i.title}</h3>
        <p>{i.text}</p>
      {/each}
    </div>
  </div>
</section>

<section class="section party" style="background:var(--paper)">
  <div class="wrap">
    <h2>The <span class="script">Wedding Party</span></h2>

    <h3 class="group">Bridesmaids</h3>
    <div class="people">
      {#each site.weddingParty.bridesmaids as p}
        <div class="person">
          <div class="img headshot" style="background-image:url({p.photo})" role="img" aria-label={p.name}></div>
          <h4>{p.name}</h4>
          <p class="role">{p.role}</p>
          <p class="small">{p.text}</p>
        </div>
      {/each}
    </div>

    <h3 class="group">Groomsmen</h3>
    <div class="people">
      {#each site.weddingParty.groomsmen as p}
        <div class="person">
          <div class="img headshot" style="background-image:url({p.photo})" role="img" aria-label={p.name}></div>
          <h4>{p.name}</h4>
          <p class="role">{p.role}</p>
          <p class="small">{p.text}</p>
        </div>
      {/each}
    </div>
  </div>
</section>

<style>
  .hero { min-height: 92vh; display: grid; place-items: end center; text-align: center; color: #fff; }
  .veil { width: 100%; padding: 6rem 1rem 3rem; background: linear-gradient(transparent, rgba(0,0,0,.35)); }
  .date { margin: 0 auto 0.5rem; font: 300 0.8rem var(--serif); letter-spacing: 0.2em; }
  h1 { font-size: clamp(2.2rem, 7vw, 5rem); letter-spacing: 0.04em; margin: 0; }
  .place { font-size: clamp(2rem, 5vw, 3.5rem); margin: -0.5rem auto 0; }
  .grid { display: grid; grid-template-columns: 1fr 1fr; gap: clamp(2rem, 7vw, 6rem); align-items: center; }
  .portrait { aspect-ratio: 3 / 4; max-width: 380px; width: 100%; }
  .landscape { aspect-ratio: 4 / 5; }
  h2 { max-width: 16ch; }
  .events { display: grid; grid-template-columns: repeat(3, 1fr); gap: 2rem; text-align: center; margin: 3rem 0; }
  .events p { margin-inline: auto; }
  .events h3 { font-size: 1.5rem; }
  .small { font-size: 0.8rem; opacity: 0.8; }
  .schedule .wrap { text-align: center; }
  .schedule h2 { max-width: none; }
  .info h3 { font-size: 1.15rem; margin: 1.5rem 0 0.2rem; }
  @media (max-width: 760px) {
    .grid, .events { grid-template-columns: 1fr; }
    .flip > :first-child { order: 2; }
  }
  p a { color: var(--charcoal); text-underline-offset: 3px; }
  p a:hover { color: var(--burgundy); }
  .party h2 { max-width: none; text-align: center; margin-bottom: 3rem; }
  .group { text-align: center; font-size: 1.4rem; letter-spacing: 0.08em; margin: 3rem 0 2rem; }
  .people { display: grid; grid-template-columns: repeat(4, 1fr); gap: 2rem; }
  .person { text-align: center; }
  .person p { margin-inline: auto; }
  .headshot { width: 100%; max-width: 200px; aspect-ratio: 1; border-radius: 50%; margin: 0 auto 1rem; }
  .person h4 { font: 400 1.25rem var(--serif); margin: 0; }
  .role { font-size: 0.75rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--burnt); margin-bottom: 0.5rem; }
  @media (max-width: 900px) { .people { grid-template-columns: repeat(2, 1fr); } }
  @media (max-width: 480px) { .people { grid-template-columns: 1fr; } }
</style>