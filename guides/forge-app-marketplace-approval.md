---
layout: default
title: "Getting a Forge app approved on the Atlassian Marketplace"
description: "Getting a Forge app approved on the Atlassian Marketplace: the three items every approval ticket asked me for, the traps I hit, and what to prepare first."
permalink: /guides/forge-app-marketplace-approval/
ld: article
date: 2026-12-17
updated: 2026-12-17
---
{%- assign atl_forge = site.data.products | where: 'group', 'atlassian' -%}{%- assign atl_live = atl_forge | where: 'status', 'live' -%}{%- assign atl_rev = atl_forge.size | minus: atl_live.size -%}

I have listed {{ atl_forge.size }} Forge apps for Jira and Confluence on the Atlassian Marketplace. {{ atl_live.size }} are live{% if atl_rev > 0 %} and {{ atl_rev }} {% if atl_rev == 1 %}is{% else %}are{% endif %} still in review{% endif %}. This is what approval asked of me, and where I lost time. It is my own experience, not Atlassian's official process. The official pages I rely on are linked at the end.

Need a Forge app built and ready for Marketplace review? See [Forge app development](/forge-app-development/) or [email me for a fixed quote](mailto:support@ironmile.dev?subject=Forge%20app%20quote).

## Three items, every time {#ap-three}

Every approval ticket I got listed the same three required items:

1. **Partner verification.** This is an identity check of the business owner. For me, that meant verifying myself as the owner of Ironmile.
2. **The listing's Privacy & Security tab, submitted and published.** Saving it is not enough. "Save and preview" is not a submission.
3. **The Marketplace security questionnaire.**

Atlassian's guide to listing Forge apps says it is your "legal responsibility to provide accurate privacy and security information", particularly through the listing's Privacy and Security tab.<sup class="ports-cite"><a href="#ap-src-1" aria-label="Source 1">1</a></sup>

## Start identity verification first {#ap-identity}

My first approvals took several weeks from submission, and most of that was waiting on identity verification. The functional review itself took roughly 10 business days.

Two of my submissions timed out in review while verification was stuck. Resubmitting opened a new review ticket that listed the same three items again. My advice: start partner verification before the app is finished. Nothing else can finish without it.

## The Privacy & Security tab {#ap-privacy}

Every data use needs a written justification. I first left some fields as "Data not provided", and that held my submissions back. What worked was a short justification for each scope, plus a link to the app's security policy page.

Two traps here:

- **Submit, do not just save.** Check that the tab shows as submitted and published.
- **Old tickets close with bad news.** When you resubmit the tab, the old submission's ticket can close with a "does not meet requirements" email. Check the newest ticket before you act on that email.

## The security questionnaire {#ap-quest}

The questionnaire has shared tabs and per-app tabs. You answer the shared, partner-level questions once for all your apps. The per-app tabs (Forge, contacts) belong to each app. A per-app tab can still show "Not submitted" after the shared tabs are done, so open each app and submit it there.

Some questions I had to make true before I could answer yes:

- two-factor authentication on my Atlassian account,
- two-factor authentication on my code host account,
- a written password policy,
- no known high-severity npm advisories. I ran `npm audit fix` and redeployed before answering.

Fix first, then answer. Do not answer yes to something you plan to fix later.

## Documentation and policies {#ap-docs}

A reviewer asked me for a real documentation link, not my support page. Atlassian's guide to creating a listing says that an End User License Agreement, app documentation and partner support information must be available for customers.<sup class="ports-cite"><a href="#ap-src-2" aria-label="Source 2">2</a></sup> Atlassian also offers a standard, customizable end-user agreement. You can choose it as your EULA for an app version instead of linking your own.<sup class="ports-cite"><a href="#ap-src-3" aria-label="Source 3">3</a></sup>

I now publish five pages per app on my own domain: privacy policy, terms (EULA), security policy, support page and documentation. You can see how they fit together on the [docs](/docs/) and [support](/support/) pages.

## Keep the scope small {#ap-scope}

Every scope you request is one more justification to write and one more question from a reviewer or an admin. Two of my apps, the Text & Announcement Gadget and Pipeline Builds, pass Forge's eligibility check for Runs on Atlassian. The smallest one, the Text & Announcement Gadget, has no backend, no scopes and no outbound network calls. If a feature needs a new scope, ask whether it is worth the extra review.

## Portal and sign-in traps {#ap-portal}

- **Use the right account.** The ticket portal can sign you in as a separate, portal-only customer that cannot see all your tickets. Sign in with the same Atlassian account that owns the Marketplace partner profile.
- **Expect an extra check.** The Marketplace manage pages asked me for an extra verification step by email.

## Before you submit {#ap-before}

- Partner verification started, ideally finished.
- Two-factor authentication on your Atlassian account and your code host account. A written password policy. A clean `npm audit`.
- Docs, privacy policy, EULA, security policy and support pages live on your domain.
- Privacy & Security tab: a justification for every data use, submitted and published.
- Security questionnaire: shared tabs and every per-app tab submitted.
- Signed in to the portal with the account that owns the partner profile. Read the newest ticket first.

<div class="ports-final">
<h2 id="g-help">Want this done for you?</h2>
<p>I build Forge apps for Jira and Confluence and get them ready for Marketplace review. See <a href="/forge-app-development/">Forge app development</a>. You get a fixed quote within 2 business days, with a 50% deposit to start and one revision round.</p>
<p class="ports-cta-row"><a class="btn primary big" href="mailto:support@ironmile.dev?subject=Forge%20app%20quote">Get a fixed quote</a> <a class="btn ghost big" href="/services/">All services</a> <a class="btn ghost big" href="/guides/">All guides</a></p>
</div>

## Sources {#ap-src}

1. {:#ap-src-1} Atlassian, [Listing Forge apps](https://developer.atlassian.com/platform/marketplace/listing-forge-apps/).
2. {:#ap-src-2} Atlassian, [Creating a Marketplace listing](https://developer.atlassian.com/platform/marketplace/creating-a-marketplace-listing/).
3. {:#ap-src-3} Atlassian, [Adopting the standard, customizable end-user agreement](https://developer.atlassian.com/platform/marketplace/list-customizable-end-user-agreement/).
