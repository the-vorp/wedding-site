<script>
  import { site } from '#lib/site';
  import { supabase } from '#lib/supabaseClient';

  let attending = $state('yes');
  let sent = $state(false);
  let error = $state(false);
  let submitting = $state(false);
  let phone = $state('');

  function formatPhone(value) {
    const d = value.replace(/\D/g, '').slice(0, 10);
    if (d.length === 0) return '';
    if (d.length <= 3) return `(${d}`;
    if (d.length <= 6) return `(${d.slice(0, 3)})${d.slice(3)}`;
    return `(${d.slice(0, 3)})${d.slice(3, 6)}-${d.slice(6)}`;
  }

  async function submit(e) {
    e.preventDefault();
    error = false;
    submitting = true;

    const d = Object.fromEntries(new FormData(e.target));
    const isAttending = d.attending === 'yes';

    const { error: dbError } = await supabase.from('rsvps').insert({
      first_name: d.firstName.trim(),
      last_name: d.lastName.trim(),
      phone_number: d.phone,
      attending: isAttending,
      num_guests: isAttending ? Number(d.guests) || 1 : null,
      message: d.message?.trim() || null
    });

    submitting = false;
    if (dbError) {
      console.error(dbError);
      error = true;
    } else {
      sent = true;
    }
  }
</script>

<svelte:head><title>RSVP · {site.names}</title></svelte:head>

<section class="section" style="background:var(--cream)">
  <div class="wrap narrow">
    {#if sent}
      <h2>Thank you</h2>
      <p>We received your reply and can't wait to celebrate with you!</p>
      <a class="btn" href="/">Back to home</a>
    {:else}
      <h2>Will you join us?</h2>
      <p>Please reply by September 12th, 2027.</p>

      <form onsubmit={submit}>
        <div class="row">
          <label>First name
            <input name="firstName" required autocomplete="given-name" />
          </label>
          <label>Last name
            <input name="lastName" required autocomplete="family-name" />
          </label>
        </div>

        <label>Phone number
          <input
            name="phone"
            type="tel"
            required
            autocomplete="tel"
            inputmode="numeric"
            maxlength="13"
            pattern={'\\(\\d{3}\\)\\d{3}-\\d{4}'}
            title="Enter a 10-digit phone number"
            value={phone}
            oninput={(e) => {
              phone = formatPhone(e.target.value);
              e.target.value = phone;
            }}
          />
        </label>

        <fieldset>
          <legend>Will you be attending?</legend>
          <label class="inline">
            <input type="radio" name="attending" value="yes" bind:group={attending} />
            Yes, I will be attending
          </label>
          <label class="inline">
            <input type="radio" name="attending" value="no" bind:group={attending} />
            No, I will not be attending
          </label>
        </fieldset>

        {#if attending === 'yes'}
          <label>Number of guests in your party (including yourself)
            <input name="guests" type="number" min="1" max="10" value="1" required />
          </label>
        {/if}

        <label>Anything you'd like to add?
          <textarea name="message" rows="4"></textarea>
        </label>

        {#if error}
          <p role="alert">Something went wrong. Please try again.</p>
        {/if}

        <button class="btn" type="submit" disabled={submitting}>
          {submitting ? 'Sending...' : 'Send reply'}
        </button>
      </form>
    {/if}
  </div>
</section>

<style>
  .narrow { max-width: 560px; }
  form { display: grid; gap: 1.4rem; margin-top: 2rem; }
  .row { display: grid; grid-template-columns: 1fr 1fr; gap: 1.4rem; }
  label { display: grid; gap: 0.3rem; font: 300 0.85rem var(--serif); letter-spacing: 0.05em; }
  input:not([type='radio']), textarea {
    font: 300 1rem var(--sans); color: var(--ink); background: none;
    border: 0; border-bottom: 1px solid var(--line); padding: 0.4rem 0; border-radius: 0;
  }
  input:focus, textarea:focus { outline: none; border-color: var(--burgundy); }
  fieldset { border: 0; padding: 0; margin: 0; display: grid; gap: 0.4rem; }
  legend { font: 300 0.85rem var(--serif); letter-spacing: 0.05em; margin-bottom: 0.4rem; }
  .inline { display: flex; gap: 0.6rem; align-items: center; font-family: var(--sans); letter-spacing: 0; }
  button { justify-self: start; }
  @media (max-width: 480px) { .row { grid-template-columns: 1fr; } }
</style>