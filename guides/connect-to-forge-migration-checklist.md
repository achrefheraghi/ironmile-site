---
layout: default
title: "Connect to Forge migration checklist for 2027"
description: "A Connect to Forge migration checklist: what to inventory, how to map each piece to Forge, and what to test before Connect support ends on 31 January 2027."
permalink: /guides/connect-to-forge-migration-checklist/
ld: article
date: 2026-12-17
updated: 2026-12-17
---

This is the list I work through before moving an Atlassian Connect app to Forge. It is my own working order, not an official Atlassian process. Facts about Atlassian's dates and fees link to Atlassian's own pages in the sources at the end.

Want the port done for you? I do [fixed-price Connect to Forge ports](/ports/): $750 small, $1,500 standard. [Email me for a quote](mailto:support@ironmile.dev?subject=Connect%20to%20Forge%20port%20quote).

## Why now {#cl-why}

Three facts decide the timing.

- **Connect support ends on 31 January 2027.** Atlassian moved the date there in an announcement to developers.<sup class="ports-cite"><a href="#cl-src-1" aria-label="Source 1">1</a></sup>
- **Private apps are included.** Atlassian says private Connect apps "may stop working properly" after support ends.<sup class="ports-cite"><a href="#cl-src-2" aria-label="Source 2">2</a></sup>
- **Forge costs a Marketplace vendor less.** From 1 October 2026, Atlassian keeps 25% of Connect revenue but 17% of Forge revenue on apps paid via Atlassian. Partners also keep 100% of eligible Forge revenue up to their first $1 million in lifetime Forge revenue.<sup class="ports-cite"><a href="#cl-src-3" aria-label="Source 3">3</a></sup>

The deadline is not the day you finish coding. You also need time to test, to get a listing update through review, and for customers to move. Work back from 31 January 2027 and leave a margin.

## The checklist {#cl-list}

Work through the groups in order. Each step produces a note or a table you use in the next one.

### Inventory {#cl-inv}

1. **Modules.** Open `atlassian-connect.json`, the descriptor that describes your app to Atlassian,<sup class="ports-cite"><a href="#cl-src-12" aria-label="Source 12">12</a></sup> and list every module: its type, its key, the product (Jira or Confluence) and where a user sees it. Take a screenshot of each one on a working site. You will compare against these later.
2. **Atlassian REST calls.** Search the code for every call to the Jira or Confluence REST API. For each one, record the method, the path, whether it acts as the signed-in user or as the app, and the scope it relies on today.
3. **Webhooks and lifecycle events.** List every webhook in the descriptor and every lifecycle URL (the callbacks Atlassian sends for install events).<sup class="ports-cite"><a href="#cl-src-12" aria-label="Source 12">12</a></sup> Next to each, write one line on what your server does when it fires. Lifecycle handlers often hide setup work, such as creating default settings, that nobody remembers until it stops happening.
4. **Outside APIs.** List every host that is not Atlassian: payments, email, AI, analytics, your own services. Note how each one authenticates, who owns the credentials and what data you send.
5. **Stored data.** Write down where each kind of data lives: app properties, entity properties,<sup class="ports-cite"><a href="#cl-src-14" aria-label="Source 14">14</a></sup> your own database, file storage, caches. Note the size per site and the key you use to tell sites apart.
6. **Auth and JWT.** List every place the server checks or signs a JWT, where the per-install shared secrets are stored,<sup class="ports-cite"><a href="#cl-src-13" aria-label="Source 13">13</a></sup> and any code that acts on behalf of a user. Plan to rewrite this code, not copy it.

### Map {#cl-map}

7. **Make one table.** One row per item from the inventory, with four columns: the Connect piece, its Forge counterpart, the Atlassian page that says so, and a status (direct, needs changes, or no counterpart).
8. **Fill the counterpart column from Atlassian's documentation only.** Atlassian publishes its Connect-to-Forge material under "Adopting Forge from Connect" on developer.atlassian.com.<sup class="ports-cite"><a href="#cl-src-4" aria-label="Source 4">4</a></sup> Module names, limits and scopes change, so link the page for each row. Do not work from memory or old blog posts.
9. **Flag every gap.** For each row with no counterpart, choose: drop the feature, build it another way, or keep a service outside Forge. Agree this with whoever pays before work starts, not after.
10. **Choose the path.** Decide whether the app becomes a new Forge app or whether the existing Connect app takes on Forge piece by piece. Atlassian's overview has a section on what happens to existing installations and the Marketplace listing, and it says an app that adopts Forge "will keep its existing listing with its reviews and installations".<sup class="ports-cite"><a href="#cl-src-4" aria-label="Source 4">4</a></sup> The answer decides what happens to existing customers, so settle it first.

What Atlassian's pages say about some common pieces. Check each one again before you rely on it.

- **Descriptor to manifest.** Atlassian's converter reads your production descriptor: `npx @atlassian/connect-to-forge@latest convert --type <jira|confluence> --url <descriptor URL>`. It writes `manifest.yml`, with converted modules and lifecycle events under `connectModules`.<sup class="ports-cite"><a href="#cl-src-5" aria-label="Source 5">5</a></sup> After you register with Forge, the `enabled` and `disabled` lifecycle events are no longer sent.<sup class="ports-cite"><a href="#cl-src-6" aria-label="Source 6">6</a></sup>
- **`clientKey`.** If the manifest keeps the Connect `lifecycle` module in `connectModules`, the installed payload includes it. Without that module, a read-only app property with the reserved key `connect_client_key_<uuid>` holds it.<sup class="ports-cite"><a href="#cl-src-7" aria-label="Source 7">7</a></sup>
- **Macros.** `migratedFrom` maps old Connect macro keys to one Forge macro. The target macro must handle the old parameters.<sup class="ports-cite"><a href="#cl-src-8" aria-label="Source 8">8</a></sup>
- **Your own backend.** Forge Remote lets a Forge app work with "services hosted on other platforms that you control". Remote endpoints check a Forge Invocation Token, not a Connect JWT.<sup class="ports-cite"><a href="#cl-src-9" aria-label="Source 9">9</a></sup>
- **Incoming HTTP calls.** A `webtrigger` module "invokes a function as the result of an HTTP request".<sup class="ports-cite"><a href="#cl-src-11" aria-label="Source 11">11</a></sup> Atlassian's page does not say it replaces Connect webhooks, so check each one.
- **Storage.** Forge offers a key-value store, a custom entity store, SQL and an object store.<sup class="ports-cite"><a href="#cl-src-10" aria-label="Source 10">10</a></sup>

### Build and test {#cl-build}

11. **Work on a development site.** Never test on a customer's site, and never with real customer data. Made-up data is enough.
12. **Port one small module end to end first.** It shows you the auth, permission and deploy problems while they are cheap to fix.
13. **Ask for the fewest scopes that work.** Customers, admins and Marketplace reviewers can ask you to justify every scope. On my own Forge listings I had to write a justification for each data use (see the [approval guide](/guides/forge-app-marketplace-approval/)).
14. **Keep business logic apart from platform code.** Put the logic you move into plain functions with their own tests, runnable with one command. The platform layer then stays thin and easy to review.
15. **Compare old and new.** Run both versions on the same test data. Check against the screenshots from step 1, the REST results from step 2 and the event handling from step 3.
16. **Test the edges.** Install, uninstall, reinstall, an upgrade from the previous version, a user without permission, an empty site and a large one.

### Data and storage {#cl-data}

17. **Pick a home for each kind of data.** Use your notes from step 5. Check Atlassian's storage documentation for limits before you commit to a design.<sup class="ports-cite"><a href="#cl-src-10" aria-label="Source 10">10</a></sup>
18. **Write the migration script so it is safe to run twice.** Give it a dry-run mode that changes nothing and reports what it would move. Log every record it moves or skips, with the reason.
19. **Plan the switch.** Write down when the old backend stops writing, when the new app starts reading, and how you roll back if the counts do not match.
20. **Check the result with numbers.** Records before, records after, records skipped. A migration that "looks fine" on one site proves little.

### Listing and customers {#cl-cust}

21. **Update the listing's privacy and security answers** if data flows change. If your app stops sending data to your own servers, say so. Customers notice.
22. **Update your docs, privacy policy and terms** to match the new app. Reviewers read them.
23. **Tell customers early.** Say what changes, when, and whether they need to do anything. A short page and an email are enough.
24. **Keep the Connect version working** until the Forge version is confirmed on real sites, and finish well before 31 January 2027.<sup class="ports-cite"><a href="#cl-src-1" aria-label="Source 1">1</a></sup>

## Common traps {#cl-traps}

- **Starting the code before the inventory.** A webhook or lifecycle handler you missed turns up after launch, in a support ticket.
- **Copying JWT handling across.** Forge Remote requests carry a Forge Invocation Token, not a Connect JWT.<sup class="ports-cite"><a href="#cl-src-9" aria-label="Source 9">9</a></sup> Rewrite the checks against Atlassian's current docs.
- **Mapping from memory.** If you cannot link an Atlassian page for a row in the map, treat that row as unknown.
- **Asking for every scope "just in case".** It slows review and worries admins.
- **A migration script that only works once.** At some point it will fail halfway. Make it safe to re-run.
- **Forgetting private apps.** An internal Connect app that was never on the Marketplace has the same end date, and Atlassian warns it may stop working properly.<sup class="ports-cite"><a href="#cl-src-2" aria-label="Source 2">2</a></sup>
- **Leaving no time for review.** My own first Marketplace approvals took several weeks from submission. Plan for that.
- **Treating the revenue share as a later problem.** The 25% and 17% rates apply from 1 October 2026,<sup class="ports-cite"><a href="#cl-src-3" aria-label="Source 3">3</a></sup> so each month a paid app stays on Connect costs more than it would on Forge.

<div class="ports-final">
<h2 id="g-help">Want this done for you?</h2>
<p>I port one Connect app to Forge for a fixed price: $750 for a small port, $1,500 for a standard one. See what fits each size on the <a href="/ports/">ports page</a>. New Forge apps are on <a href="/forge-app-development/">Forge app development</a>.</p>
<p class="ports-cta-row"><a class="btn primary big" href="mailto:support@ironmile.dev?subject=Connect%20to%20Forge%20port%20quote">Get a fixed quote</a> <a class="btn ghost big" href="/services/">All services</a> <a class="btn ghost big" href="/guides/">All guides</a></p>
</div>

## Sources {#cl-src}

1. {:#cl-src-1} Atlassian, ["Connect end of support extended to January 31, 2027"](https://community.developer.atlassian.com/t/connect-end-of-support-extended-to-january-31-2027/102002) (3 August 2026).
2. {:#cl-src-2} Atlassian, [Connect end of support for private apps](https://developer.atlassian.com/platform/adopting-forge-from-connect/connect-end-of-support-private-apps/).
3. {:#cl-src-3} Atlassian, Marketplace revenue share updates: [developer blog](https://www.atlassian.com/blog/developer/updates-to-marketplace-revenue-share-2026) and [pricing and billing FAQ](https://developer.atlassian.com/market/faqs/pricing-payment-billing).
4. {:#cl-src-4} Atlassian, ["Incrementally adopting Forge from Connect"](https://developer.atlassian.com/platform/adopting-forge-from-connect/).
5. {:#cl-src-5} Atlassian, ["How to adopt Forge from Connect"](https://developer.atlassian.com/platform/adopting-forge-from-connect/how-to-adopt).
6. {:#cl-src-6} Atlassian, ["Limitations and differences"](https://developer.atlassian.com/platform/adopting-forge-from-connect/limitations-and-differences).
7. {:#cl-src-7} Atlassian, ["Retrieving the Connect clientKey in Forge"](https://developer.atlassian.com/platform/adopting-forge-from-connect/migrate-connect-clientkey/).
8. {:#cl-src-8} Atlassian, ["Macros module"](https://developer.atlassian.com/platform/adopting-forge-from-connect/migrate-macro/).
9. {:#cl-src-9} Atlassian, ["Forge Remote overview"](https://developer.atlassian.com/platform/forge/forge-remote-overview/).
10. {:#cl-src-10} Atlassian, ["Forge storage"](https://developer.atlassian.com/platform/forge/runtime-reference/storage-api/).
11. {:#cl-src-11} Atlassian, ["Web trigger"](https://developer.atlassian.com/platform/forge/manifest-reference/modules/web-trigger/).
12. {:#cl-src-12} Atlassian, ["App descriptor"](https://developer.atlassian.com/cloud/confluence/app-descriptor/).
13. {:#cl-src-13} Atlassian, ["Understanding JWT for Connect apps"](https://developer.atlassian.com/cloud/jira/platform/understanding-jwt-for-connect-apps/).
14. {:#cl-src-14} Atlassian, ["Jira entity properties"](https://developer.atlassian.com/cloud/jira/platform/jira-entity-properties/).
