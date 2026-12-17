---
layout: default
title: "EWS to Microsoft Graph: what breaks and what to check"
description: "EWS to Microsoft Graph: what breaks when Exchange Online turns EWS off, features not coming to Graph, and checks for auth, sync and testing."
permalink: /guides/ews-to-microsoft-graph/
ld: article
date: 2026-12-17
updated: 2026-12-17
---

Exchange Web Services (EWS) is being switched off in Exchange Online. This guide covers what breaks, what Microsoft will not add to Microsoft Graph, and what to check when you move a script or an app across. Facts about Microsoft's dates and features link to Microsoft's own page in the sources at the end.

Want the port done for you? I do [fixed-price EWS to Graph ports](/ports/): $750 small, $1,500 standard. [Email me for a quote](mailto:support@ironmile.dev?subject=EWS%20to%20Graph%20port%20quote).

## The dates {#ews-dates}

Microsoft's timeline says EWS "starts to be disabled globally for all organizations" in October 2026 and "is fully disabled" in April 2027.<sup class="ports-cite"><a href="#ews-src-1" aria-label="Source 1">1</a></sup> This guide is about Exchange Online, which is what that timeline covers.

So if something that used to work stopped in or after October 2026, check whether it uses EWS. Common suspects: a mailbox export, a ticket importer that reads a shared mailbox, a calendar sync, an archiving job, or a scheduled report script.

## What breaks {#ews-breaks}

Anything that sends EWS requests to Exchange Online. That includes code you did not write:

- **Your own scripts and services.** Search the code for the EWS endpoint address, for hand-built SOAP requests, and for an EWS client library.
- **Tools you bought.** Ask the vendor in writing whether the product uses EWS against Exchange Online and when their Graph version ships.
- **Old jobs nobody owns.** Scheduled tasks on a server under a desk are the usual surprise. List every scheduled job that touches mail.

For each one, write down what it does in plain words, which mailboxes it touches, how often it runs and who notices when it fails.

## Features not coming to Graph {#ews-gaps}

Microsoft lists features it will not add to Graph:<sup class="ports-cite"><a href="#ews-src-1" aria-label="Source 1">1</a></sup>

- generic public folder access,
- generic Microsoft 365 Group mailbox access,
- legacy Discovery Mailboxes.

If your code depends on one of these, there is no drop-in replacement. Decide early whether to change the workflow, move the data somewhere else, or retire the job. Do not port everything else first and leave this part for last. It is the part most likely to change the plan.

## Map each EWS operation {#ews-map}

List every EWS operation the code calls, then look up its Graph replacement in Microsoft's own mapping table.<sup class="ports-cite"><a href="#ews-src-2" aria-label="Source 2">2</a></sup> Microsoft's deprecation page links to it.<sup class="ports-cite"><a href="#ews-src-1" aria-label="Source 1">1</a></sup> Some pairs from that table:

- `FindItem` maps to List messages, and `GetItem` to Get message.
- `SendItem` maps to Send message or Send mail.
- `SyncFolderItems` maps to Get messages delta.
- `Subscribe` (push notifications) maps to Create subscription. If you use EWS pull notifications, Microsoft points to Get messages delta instead.

The table has many more rows, so look up every operation you use. Fill in a worksheet like this one, one row per operation, and link the Microsoft page for every Graph entry.

<div class="ports-table-wrap" role="region" aria-labelledby="ews-map" tabindex="0">
<table class="ports-table">
<caption class="sr">Worksheet: EWS operations and their Microsoft Graph replacements</caption>
<thead>
<tr><th scope="col">What the code does</th><th scope="col">EWS operation in your code</th><th scope="col">Graph replacement</th><th scope="col">Status</th></tr>
</thead>
<tbody>
<tr><th scope="row">Reads new mail in a shared mailbox</th><td>(from your code)</td><td>From Microsoft's mapping, with link</td><td>Direct / needs changes / none</td></tr>
<tr><th scope="row">Sends mail as a service account</th><td>(from your code)</td><td>From Microsoft's mapping, with link</td><td>Direct / needs changes / none</td></tr>
<tr><th scope="row">Picks up changes since the last run</th><td>(from your code)</td><td>From Microsoft's mapping, with link</td><td>Direct / needs changes / none</td></tr>
<tr><th scope="row">Reads or writes public folders</th><td>(from your code)</td><td>Generic access not coming to Graph<sup class="ports-cite"><a href="#ews-src-1" aria-label="Source 1">1</a></sup></td><td>None: redesign</td></tr>
<tr><th scope="row">Reads a Microsoft 365 Group mailbox generically</th><td>(from your code)</td><td>Generic access not coming to Graph<sup class="ports-cite"><a href="#ews-src-1" aria-label="Source 1">1</a></sup></td><td>None: redesign</td></tr>
<tr><th scope="row">Searches legacy Discovery Mailboxes</th><td>(from your code)</td><td>Not coming to Graph<sup class="ports-cite"><a href="#ews-src-1" aria-label="Source 1">1</a></sup></td><td>None: redesign</td></tr>
</tbody>
</table>
</div>

If you cannot find a Microsoft page for a row, mark it unknown. Do not guess what an API does.

## Auth changes {#ews-auth}

Auth is usually where a port takes the most thought. Check these points with your Microsoft 365 admin:

- **App registration.** The Graph version needs an app registration in your tenant, and the permissions you request may need your admin's consent.<sup class="ports-cite"><a href="#ews-src-3" aria-label="Source 3">3</a></sup> Nobody on the project should need a global admin password.
- **Delegated or application permissions.** Decide whether the code acts as a signed-in user or runs on its own with no user, as most scheduled scripts do. These are different kinds of permission.<sup class="ports-cite"><a href="#ews-src-3" aria-label="Source 3">3</a></sup> Pick the one that matches how the job really runs, and ask for the narrowest permissions that work.
- **Scope app access to mailboxes.** A job that runs on its own should only reach the mailboxes it needs. Ask your Exchange admin to limit it that way. Microsoft's Exchange Online feature for this is RBAC for Applications, which pairs an app's permission with a scope of mailboxes and replaces Application Access Policies.<sup class="ports-cite"><a href="#ews-src-4" aria-label="Source 4">4</a></sup>
- **Credentials.** Keep secrets and certificates out of the script and out of the repository. Write down who renews them, and when.

Write every permission into the handover notes, with one line on why the code needs it. Your security team will ask.

## Sync {#ews-sync}

Many EWS jobs poll a folder or keep a local copy in step. Graph offers two approaches: change tracking (delta queries), where your code asks what changed since its last run, and change notifications, where Graph tells your endpoint that something changed.<sup class="ports-cite"><a href="#ews-src-5" aria-label="Source 5">5</a></sup><sup class="ports-cite"><a href="#ews-src-6" aria-label="Source 6">6</a></sup>

- A scheduled script usually fits change tracking.
- A job that must react quickly may need change notifications, plus a delta query to fetch the changes. Microsoft describes this combination.<sup class="ports-cite"><a href="#ews-src-5" aria-label="Source 5">5</a></sup>
- Store the sync state per mailbox and per folder. Plan time and disk space for the first full run, which has to read everything once.

## Throttling {#ews-throttle}

Graph limits how fast you can call it. When you go over, it returns HTTP 429 with a `Retry-After` header, and Microsoft says to wait that long before retrying and to avoid immediate retries.<sup class="ports-cite"><a href="#ews-src-7" aria-label="Source 7">7</a></sup> Read the guidance before you design a bulk job, not after it fails. Microsoft also says to use change tracking and change notifications instead of constant polling.<sup class="ports-cite"><a href="#ews-src-7" aria-label="Source 7">7</a></sup>

## Testing {#ews-test}

- **Use a test tenant or a test mailbox.** Never point a first run at production.
- **Build a fixture set.** Messages with attachments, inline images, very large items, non-English subjects, recurring meetings and items from several time zones.
- **Compare old and new.** If your tenant still answers EWS, run both versions on the same mailbox and compare counts, subjects, dates and attachments. If EWS is already off, compare against an export you saved earlier.
- **Test permissions on purpose.** Run with exactly the permissions you will ask for in production. Then check that the app cannot reach a mailbox outside its scope.
- **Watch dates and time zones.** Off-by-one-hour bugs in calendar data are common after a port.

<div class="ports-final">
<h2 id="g-help">Want this done for you?</h2>
<p>I port one EWS script or app to Microsoft Graph for a fixed price: $750 for a small port, $1,500 for a standard one. I have not done a paid EWS port yet. The quote lists every EWS call in your code and flags anything with no Graph replacement before you pay. Details are on the <a href="/ports/">ports page</a>.</p>
<p class="ports-cta-row"><a class="btn primary big" href="mailto:support@ironmile.dev?subject=EWS%20to%20Graph%20port%20quote">Get a fixed quote</a> <a class="btn ghost big" href="/services/">All services</a> <a class="btn ghost big" href="/guides/">All guides</a></p>
</div>

## Sources {#ews-src}

1. {:#ews-src-1} Microsoft Learn, ["Deprecation of Exchange Web Services in Exchange Online"](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/deprecation-of-ews-exchange-online) (page last updated 10 December 2026).
2. {:#ews-src-2} Microsoft Learn, ["Exchange Web Services (EWS) to Microsoft Graph API mappings"](https://learn.microsoft.com/en-us/graph/migrate-exchange-web-services-api-mapping).
3. {:#ews-src-3} Microsoft Learn, ["Authentication and authorization basics"](https://learn.microsoft.com/en-us/graph/auth/auth-concepts).
4. {:#ews-src-4} Microsoft Learn, ["Role Based Access Control for Applications in Exchange Online"](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac).
5. {:#ews-src-5} Microsoft Learn, ["Use delta query to track changes in Microsoft Graph data"](https://learn.microsoft.com/en-us/graph/delta-query-overview).
6. {:#ews-src-6} Microsoft Learn, ["Set up notifications for changes in resource data"](https://learn.microsoft.com/en-us/graph/change-notifications-overview).
7. {:#ews-src-7} Microsoft Learn, ["Microsoft Graph throttling guidance"](https://learn.microsoft.com/en-us/graph/throttling).
