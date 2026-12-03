---
layout: page
title: "Webinar: Agent-ready SFCC"
subtitle: "Protocols, architecture options and trade-offs for exposing your Commerce Cloud catalog, cart and checkout to ChatGPT, Claude and Gemini."
description: "Free live webinar, Friday 11 December 2026, 15:00 CET. How to make your Salesforce Commerce Cloud store sell through AI shopping agents in ChatGPT, Claude and Gemini."
permalink: /webinar/
# Google Apps Script web app URL (ends in /exec). See _webinar/registrations.gs.
# Same Sheet as the 22 Oct 2026 Tokenwright webinar; rows are told apart by webinar_id.
webinar_endpoint: "https://script.google.com/macros/s/AKfycbz_ge1B-rfOCuu1CQOweO-C6sFKETk53xbYN5dJvv8n3StFpzIPmI1pA91CA8BjSQdV/exec"
# Written to the Sheet's "Webinar" column; duplicates are checked per webinar.
webinar_id: "2026-12-11 Agent-ready SFCC"
# After this moment the form is replaced by an "ended" notice.
webinar_ends_at: "2026-12-11T15:45:00+01:00"
---

{%- capture hero_meta -%}
<span class="meta-item"><span class="meta-item__k">Date</span>Fri, 11 December 2026</span>
<span class="meta-item"><span class="meta-item__k">Time</span>15:00 CET</span>
<span class="meta-item"><span class="meta-item__k">Length</span>45 minutes</span>
<span class="meta-item"><span class="meta-item__k">Format</span>Online, free</span>
{%- endcapture -%}

{% include page-hero.html eyebrow="Live webinar" title="Agent-ready SFCC: selling through AI shopping agents." subtitle=page.subtitle meta=hero_meta %}

<section class="section section--tight">
  <div class="container webinar-grid">
    <div class="webinar-info">
      <p class="eyebrow">What we'll cover</p>
      <ol class="webinar-agenda">
        <li><span class="webinar-agenda__n">01</span><div><strong>Discovery.</strong> How AI agents find your products: catalog, search and stock, and what they need from SCAPI.</div></li>
        <li><span class="webinar-agenda__n">02</span><div><strong>Agentic checkout.</strong> Cart and payment inside ChatGPT, Claude and Gemini, and where protocols like ACP fit.</div></li>
        <li><span class="webinar-agenda__n">03</span><div><strong>Post-purchase.</strong> Orders and returns over MCP, and how to keep the customer relationship yours.</div></li>
        <li><span class="webinar-agenda__n">04</span><div><strong>Your questions.</strong> Open Q&amp;A with our SFCC architects.</div></li>
      </ol>
    </div>

    <div class="webinar-form-col">
      <div class="form-card" data-webinar-form-card>
        <h2 class="form-card__title">Register for the webinar</h2>
        <p class="webinar-form__sub">We'll email you the joining link before the session.</p>
        <form class="form" data-webinar-form novalidate>
          <div class="field">
            <label for="wb-name">Full name <span aria-hidden="true">*</span></label>
            <input type="text" name="name" id="wb-name" autocomplete="name" placeholder="Jane Park" required>
            <p class="webinar-err" data-err="name" hidden></p>
          </div>
          <div class="field">
            <label for="wb-email">Work email <span aria-hidden="true">*</span></label>
            <input type="email" name="email" id="wb-email" autocomplete="email" placeholder="jane@retailer.com" required>
            <p class="webinar-err" data-err="email" hidden></p>
          </div>
          <div class="form__row">
            <div class="field">
              <label for="wb-company">Company <span aria-hidden="true">*</span></label>
              <input type="text" name="company" id="wb-company" autocomplete="organization" placeholder="Northstar Retail" required>
              <p class="webinar-err" data-err="company" hidden></p>
            </div>
            <div class="field">
              <label for="wb-title">Job title <span aria-hidden="true">*</span></label>
              <input type="text" name="title" id="wb-title" autocomplete="organization-title" placeholder="Head of Digital" required>
              <p class="webinar-err" data-err="title" hidden></p>
            </div>
          </div>
          <div class="field">
            <label for="wb-phone">Phone <span aria-hidden="true">*</span></label>
            <input type="tel" name="phone" id="wb-phone" autocomplete="tel" placeholder="+49 151 2345 6789" required>
            <p class="webinar-err" data-err="phone" hidden></p>
          </div>
          <div class="webinar-hp" aria-hidden="true">
            <label for="wb-website">Website</label>
            <input type="text" name="website" id="wb-website" tabindex="-1" autocomplete="off">
          </div>
          <div class="form__actions">
            <button type="submit" class="btn btn--primary btn--lg" data-webinar-submit>Register {% include icon.html name="arrow" size="18" %}</button>
            <p class="form__note">Free. We use these details for this webinar only. <a href="{{ '/privacy/' | relative_url }}">Privacy policy</a></p>
          </div>
          <p class="form__error" role="alert" hidden data-webinar-error></p>
        </form>
      </div>

      <div class="form-card webinar-done" data-webinar-done hidden>
        <span class="webinar-done__check">{% include icon.html name="check" size="26" stroke="2.25" %}</span>
        <h2 class="form-card__title">You're registered.</h2>
        <p>We'll email the joining link to you before the session on Friday, 11 December at 15:00 CET.</p>
      </div>

      <div class="form-card webinar-done" data-webinar-ended hidden>
        <h2 class="form-card__title">This webinar has ended.</h2>
        <p>Thanks to everyone who joined. Want to talk agentic commerce for your store? <a href="{{ '/contact/' | relative_url }}">Talk to an engineer</a>.</p>
      </div>
    </div>
  </div>
</section>

<section class="section section--raised">
  <div class="container">
    <div class="section-head">
      <p class="eyebrow">Who it's for</p>
      <h2>Teams running Salesforce Commerce Cloud.</h2>
      <p class="section-head__lede">For anyone who wants their store to sell where shoppers are starting to ask AI.</p>
    </div>
    <div class="card-grid card-grid--3">
      <div class="card" data-reveal>
        <span class="card__icon">{% include icon.html name="activity" size="22" %}</span>
        <h3>E-commerce leaders</h3>
        <p>What agentic commerce means for traffic, conversion and who owns the customer.</p>
      </div>
      <div class="card" data-reveal>
        <span class="card__icon">{% include icon.html name="code" size="22" %}</span>
        <h3>SFCC architects &amp; developers</h3>
        <p>The protocols, the SCAPI surface and the architecture options, with their trade-offs.</p>
      </div>
      <div class="card" data-reveal>
        <span class="card__icon">{% include icon.html name="layers" size="22" %}</span>
        <h3>Digital &amp; product owners</h3>
        <p>Where to start, what it takes, and how to plan it on your roadmap.</p>
      </div>
    </div>
  </div>
</section>

<script>
  (function () {
    // Registrations land in a Google Sheet via an Apps Script web app
    // (_webinar/registrations.gs). A form-encoded POST is a "simple" CORS
    // request, so there is no preflight and the script's JSON reply is readable.
    var ENDPOINT = {{ page.webinar_endpoint | jsonify }};
    var ENDS_AT = new Date({{ page.webinar_ends_at | jsonify }});
    var WEBINAR_ID = {{ page.webinar_id | jsonify }};
    var FIELDS = ['name', 'email', 'company', 'title', 'phone'];

    var card = document.querySelector('[data-webinar-form-card]');
    var form = document.querySelector('[data-webinar-form]');
    var done = document.querySelector('[data-webinar-done]');
    var ended = document.querySelector('[data-webinar-ended]');
    var formError = document.querySelector('[data-webinar-error]');
    var submitBtn = document.querySelector('[data-webinar-submit]');
    var submitHtml = submitBtn.innerHTML;

    if (Date.now() > ENDS_AT.getTime()) {
      card.hidden = true;
      ended.hidden = false;
      return;
    }

    function showFormError(msg) {
      formError.textContent = msg || '';
      formError.hidden = !msg;
    }

    function setError(name, msg) {
      var el = form.querySelector('[data-err="' + name + '"]');
      el.textContent = msg || '';
      el.hidden = !msg;
      form.elements[name].setAttribute('aria-invalid', msg ? 'true' : 'false');
    }

    form.addEventListener('submit', function (e) {
      e.preventDefault();
      showFormError('');

      var firstBad = null;
      FIELDS.forEach(function (f) {
        var v = form.elements[f].value.trim();
        var msg = '';
        if (!v) msg = 'Required.';
        else if (f === 'email' && !/^\S+@\S+\.\S+$/.test(v)) msg = 'That email looks off. Double-check it.';
        else if (f === 'phone' && v.replace(/\D/g, '').length < 6) msg = 'That number looks off. Double-check it.';
        setError(f, msg);
        if (msg && !firstBad) firstBad = form.elements[f];
      });
      if (firstBad) { firstBad.focus(); return; }

      if (!ENDPOINT) {
        showFormError("Registration isn't open yet. Please try again shortly.");
        return;
      }

      var body = new URLSearchParams();
      FIELDS.forEach(function (f) { body.append(f, form.elements[f].value.trim()); });
      body.append('webinar', WEBINAR_ID);
      body.append('website', form.elements.website.value); // honeypot: humans leave it empty

      submitBtn.disabled = true;
      submitBtn.textContent = 'Sending...';
      fetch(ENDPOINT, { method: 'POST', body: body })
        .then(function (res) {
          return res.json().catch(function () { return {}; }).then(function (out) {
            if (!res.ok || !out.ok) {
              showFormError(out.error || 'Something went wrong. Please try again.');
              return;
            }
            card.hidden = true;
            done.hidden = false;
          });
        })
        .catch(function () {
          showFormError("Couldn't reach the server. Check your connection and try again.");
        })
        .then(function () {
          submitBtn.disabled = false;
          submitBtn.innerHTML = submitHtml;
        });
    });
  })();
</script>
