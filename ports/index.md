---
layout: default
title: Connect to Forge and EWS to Graph ports
description: Fixed-price ports of one Atlassian Connect app to Forge, or one EWS script or app to Microsoft Graph. $750 small, $1,500 standard, 50% deposit.
permalink: /ports/
ld: service
service_type: "Connect to Forge and EWS to Microsoft Graph ports"
---
{%- assign atl_forge = site.data.products | where: 'group', 'atlassian' -%}
{%- assign atl_live = atl_forge | where: 'status', 'live' -%}
{%- assign atl_rev = atl_forge.size | minus: atl_live.size -%}
<div class="ports">

<section class="ports-hero" aria-labelledby="ports-h1">
  <p class="ports-eyebrow">Fixed-price ports</p>
  <h1 id="ports-h1">Your app's platform is being switched off. Move it for a fixed price.</h1>
  <p class="ports-lead">Atlassian Connect support ends on 31 January 2027.<sup class="ports-cite"><a href="#ports-src-1" aria-label="Source 1">1</a></sup> Microsoft has started disabling Exchange Web Services (EWS) in Exchange Online and will finish in April 2027.<sup class="ports-cite"><a href="#ports-src-3" aria-label="Source 3">3</a></sup></p>
  <p class="ports-lead">I port one Connect app to Forge, or one EWS script or app to Microsoft Graph. You get a fixed price before any work starts: <strong>$750 for a small port, $1,500 for a standard one.</strong></p>
  <p class="ports-cta-row"><a class="btn primary big" href="mailto:support@ironmile.dev?subject=Port%20quote">Get a fixed quote</a></p>
</section>

<section class="ports-sec" aria-labelledby="ports-who">
  <h2 id="ports-who">Who this is for</h2>
  <div class="ports-cards">
    <div class="ports-card">
      <h3>Marketplace vendors still on Connect</h3>
      <p>Atlassian has moved Connect end of support to 31 January 2027.<sup class="ports-cite"><a href="#ports-src-1" aria-label="Source 1">1</a></sup> Forge also costs you less: from 1 October 2026, Atlassian keeps 25% of Connect revenue but 17% of Forge revenue. Partners also keep 100% of eligible Forge revenue up to their first $1 million in lifetime Forge revenue.<sup class="ports-cite"><a href="#ports-src-4" aria-label="Source 4">4</a></sup></p>
    </div>
    <div class="ports-card">
      <h3>Atlassian Solution Partners with more Connect work than staff</h3>
      <p>Atlassian tells admins of private Connect apps to "engage an Atlassian Solution Partner" when they have no in-house developers.<sup class="ports-cite"><a href="#ports-src-2" aria-label="Source 2">2</a></sup> If those requests pile up, I can take a port as a subcontractor, under your name and your client relationship.</p>
    </div>
    <div class="ports-card">
      <h3>Companies whose EWS scripts are being switched off</h3>
      <p>Microsoft's timeline says EWS "starts to be disabled globally for all organizations" in October 2026 and "is fully disabled" in April 2027.<sup class="ports-cite"><a href="#ports-src-3" aria-label="Source 3">3</a></sup> If a mailbox export, a ticket importer or a calendar sync stopped working, it may be using EWS.</p>
    </div>
  </div>
</section>

<section class="ports-sec" aria-labelledby="ports-pricing">
  <h2 id="ports-pricing">Two services, two sizes</h2>

  <h3 id="ports-forge">1. Atlassian Connect to Forge</h3>
  <div class="ports-table-wrap" role="region" aria-labelledby="ports-forge" tabindex="0">
    <table class="ports-table">
      <caption class="sr">Connect to Forge: what fits in the small and standard sizes</caption>
      <thead>
        <tr><th scope="col"><span class="sr">Item</span></th><th scope="col">Small<span class="ports-price">$750</span></th><th scope="col">Standard<span class="ports-price">$1,500</span></th></tr>
      </thead>
      <tbody>
        <tr><th scope="row">App size</th><td>Up to 2,000 lines of app code</td><td>Up to 8,000 lines of app code</td></tr>
        <tr><th scope="row">Modules (panels, macros, pages, gadgets)</th><td>Up to 3</td><td>Up to 8</td></tr>
        <tr><th scope="row">Atlassian REST calls</th><td>Any</td><td>Any</td></tr>
        <tr><th scope="row">Outside APIs your app calls</th><td>None</td><td>Up to 3</td></tr>
        <tr><th scope="row">Webhooks and lifecycle events</th><td>Up to 2</td><td>Up to 10</td></tr>
        <tr><th scope="row">Stored data</th><td>App or entity properties only</td><td>Your own database moved to Forge storage, with a migration script</td></tr>
        <tr><th scope="row">Products</th><td>One (Jira or Confluence)</td><td>Up to two</td></tr>
      </tbody>
    </table>
  </div>

  <h3 id="ports-graph">2. EWS to Microsoft Graph</h3>
  <div class="ports-table-wrap" role="region" aria-labelledby="ports-graph" tabindex="0">
    <table class="ports-table">
      <caption class="sr">EWS to Microsoft Graph: what fits in the small and standard sizes</caption>
      <thead>
        <tr><th scope="col"><span class="sr">Item</span></th><th scope="col">Small<span class="ports-price">$750</span></th><th scope="col">Standard<span class="ports-price">$1,500</span></th></tr>
      </thead>
      <tbody>
        <tr><th scope="row">Code size</th><td>One script, up to 500 lines</td><td>Up to 3,000 lines, across files or services</td></tr>
        <tr><th scope="row">EWS operations replaced</th><td>Up to 5</td><td>Up to 15</td></tr>
        <tr><th scope="row">Languages</th><td>PowerShell, Python, C# or Node.js</td><td>Same</td></tr>
        <tr><th scope="row">Mailboxes</th><td>One mailbox or one shared mailbox</td><td>Many mailboxes, app-only access</td></tr>
        <tr><th scope="row">Sync</th><td>One-off or scheduled runs</td><td>Adds change tracking (delta queries) or change notifications</td></tr>
      </tbody>
    </table>
  </div>

  <div class="ports-note">
    <p><strong>Both sizes: 50% deposit to start, the rest on delivery.</strong></p>
    <p>If your app fits neither size, I quote it separately. You see that price before you pay anything.</p>
  </div>
</section>

<section class="ports-sec" aria-labelledby="ports-get">
  <h2 id="ports-get">What you get</h2>
  <div class="ports-two">
    <ul class="ports-list ports-yes">
      <li><strong>The ported code</strong> in your repository, on a branch, with a clear commit history.</li>
      <li><strong>Tests</strong> for the code I change, runnable with one command.</li>
      <li><strong>A working deploy to your test setup.</strong> For Forge: your Atlassian development site. For Graph: your test tenant or a test mailbox.</li>
      <li><strong>Handover notes.</strong> What changed, how to deploy, which scopes or Graph permissions the code needs and why, and what to watch after go-live.</li>
      <li><strong>One revision round.</strong> Send a list of fixes within 14 days of delivery. I fix anything that does not match the agreed scope.</li>
    </ul>
    <div class="ports-out">
      <h3>Not included (quoted separately if you want it)</h3>
      <ul class="ports-list ports-no">
        <li>New features, or a redesign of the user interface.</li>
        <li>Moving your customers' production data.</li>
        <li>Deploying to production, or submitting a Marketplace listing or update. You keep control of both.</li>
        <li>Marketplace listing copy, security questionnaires and app review.</li>
        <li>For Graph: features Microsoft has said it will not add to Graph (generic public folder access, generic Microsoft 365 Group mailbox access, legacy Discovery Mailboxes).<sup class="ports-cite"><a href="#ports-src-3" aria-label="Source 3">3</a></sup> If your code uses one, the quote says so and suggests an alternative.</li>
        <li>Support after the revision round. Ask for a separate support quote.</li>
      </ul>
    </div>
  </div>
</section>

<section class="ports-sec" aria-labelledby="ports-how">
  <h2 id="ports-how">How it works</h2>
  <ol class="ports-steps">
    <li><h3>Send the code.</h3><p>Email a link to the repository or attach the script. Add one line on what it does and who uses it.</p></li>
    <li><h3>Get a fixed quote in 2 business days.</h3><p>It names the size (small, standard or custom), the price, the delivery date and anything that will not port cleanly.</p></li>
    <li><h3>Pay the 50% deposit.</h3><p>Work starts when it arrives.</p></li>
    <li><h3>Get the delivery.</h3><p>Code, tests, the deploy to your test setup and handover notes. Pay the other 50%. The revision round starts that day.</p></li>
  </ol>
</section>

<section class="ports-sec" aria-labelledby="ports-built">
  <h2 id="ports-built">What I have built</h2>
  <p>I have not done a paid port before. Here is the Forge work you can judge me on. {{ atl_live.size }} of these apps are live on the Atlassian Marketplace{% if atl_rev > 0 %}; {{ atl_rev }} in review{% endif %}.</p>
  <ul class="ports-work">
    <li><h3><a href="/text-gadget/">Text &amp; Announcement Gadget for Jira</a></h3><p>A dashboard gadget built on Forge UI Kit. No backend, no scopes, no outbound network calls. Eligible for Runs on Atlassian{% assign tg = atl_forge | where: 'slug', 'text-gadget' | first %}{% if tg.status != 'live' %}; in Marketplace review{% endif %}.</p></li>
    <li><h3><a href="/code-block-plus/">Code Block Plus for Confluence</a></h3><p>A Forge macro with syntax highlighting for 84 languages, PDF and Word export, and an admin page that scans a site for Better Code Macro blocks.</p></li>
    <li><h3><a href="/azure-builds/">Pipeline Builds &amp; Deployments via Webhook for Jira</a></h3><p>Azure DevOps service hooks feed Jira's builds, deployments and development panel through a Forge web trigger. It has secret rotation, retries through a Forge queue, and Runs on Atlassian eligibility, confirmed on a development deploy.</p></li>
    <li><h3><a href="/worklog-sync/">Worklog Sync for Harvest</a></h3><p>Turns Harvest time entries into Jira worklogs and runs a Harvest timer from the issue. 745 automated tests pass.</p></li>
    <li><h3><a href="/email-viewer/">Email Attachment Viewer for Jira</a></h3><p>Renders <code>.msg</code> and <code>.eml</code> attachments in the issue view: headers, body, inline images and nested messages. It parses Outlook's message file format, including compressed RTF bodies.</p></li>
  </ul>
  <p class="ports-ews"><strong>On EWS:</strong> I have no past EWS-to-Graph job to show. The email viewer shows I can work with Outlook message formats. For a Graph port, my method is to list every EWS call in your code, map each one to its Graph equivalent using Microsoft's EWS-to-Graph mapping,<sup class="ports-cite"><a href="#ports-src-3" aria-label="Source 3">3</a></sup> and flag anything without one before you pay.</p>
</section>

<section class="ports-sec" aria-labelledby="ports-faq">
  <h2 id="ports-faq">Questions</h2>
  <div class="ports-faq">
    <div class="ports-q"><h3>What if my app is bigger than standard?</h3>
    <p>I quote it as a custom job before you pay anything. You can also split it: port the parts that break first, and do the rest later.</p></div>
    <div class="ports-q"><h3>Do you need admin access?</h3>
    <p>No production admin access. For Forge, I need read access to the repository and an install on a development site. A free Atlassian developer site works. For Graph, I need a test tenant or a test mailbox. Your admin grants consent to the app registration. I never ask for a global admin password.</p></div>
    <div class="ports-q"><h3>What about our data and security?</h3>
    <p>I work only in your development site or test tenant, never in production, and I do not need production data. Use test data or made-up data. The handover notes list every scope and Graph permission the code asks for, so your security team can review it.</p></div>
    <div class="ports-q"><h3>Are you an Atlassian Solution Partner?</h3>
    <p>No. Ironmile is a Marketplace vendor with {{ atl_live.size }} Forge apps live on the Atlassian Marketplace. If your client needs a Solution Partner, I can work as a subcontractor behind one.</p></div>
    <div class="ports-q"><h3>Will my app keep its Marketplace listing and customers?</h3>
    <p>That depends on how the app moves. Atlassian documents a path for moving an existing Connect app onto Forge. Which path fits your app goes in the quote. Listing changes and the Marketplace submission stay with you.</p></div>
    <div class="ports-q"><h3>When should I start?</h3>
    <p>Before your deadline, with time left to test. Connect support ends on 31 January 2027.<sup class="ports-cite"><a href="#ports-src-1" aria-label="Source 1">1</a></sup> Microsoft started disabling EWS in October 2026 and will finish in April 2027.<sup class="ports-cite"><a href="#ports-src-3" aria-label="Source 3">3</a></sup> Private Connect apps "may stop working properly" after support ends, according to Atlassian.<sup class="ports-cite"><a href="#ports-src-2" aria-label="Source 2">2</a></sup></p></div>
  </div>
</section>

<section class="ports-final" aria-labelledby="ports-quote">
  <h2 id="ports-quote">Get a quote</h2>
  <p>Email the repository link or the script to <strong>support@ironmile.dev</strong>. You get a fixed price within 2 business days.</p>
  <p class="ports-cta-row"><a class="btn primary big" href="mailto:support@ironmile.dev?subject=Port%20quote">Get a fixed quote</a></p>
</section>

<section class="ports-sources" aria-labelledby="ports-src">
  <h2 id="ports-src">Sources</h2>
  <ol>
    <li id="ports-src-1">Atlassian, <a href="https://community.developer.atlassian.com/t/connect-end-of-support-extended-to-january-31-2027/102002">"Connect end of support extended to January 31, 2027"</a> (3 August 2026).</li>
    <li id="ports-src-2">Atlassian, <a href="https://developer.atlassian.com/platform/adopting-forge-from-connect/connect-end-of-support-private-apps/">Connect end of support for private apps</a>.</li>
    <li id="ports-src-3">Microsoft Learn, <a href="https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/deprecation-of-ews-exchange-online">"Deprecation of Exchange Web Services in Exchange Online"</a> (updated 23 October 2026).</li>
    <li id="ports-src-4">Atlassian, Marketplace revenue share updates: <a href="https://www.atlassian.com/blog/developer/updates-to-marketplace-revenue-share-2026">developer blog</a> and <a href="https://developer.atlassian.com/market/faqs/pricing-payment-billing">pricing and billing FAQ</a>.</li>
  </ol>
</section>

</div>
