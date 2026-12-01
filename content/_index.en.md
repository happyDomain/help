---
date: 2021-01-12T21:38:49+02:00
title: Welcome to HappyDomain
author: Frederic
description: "Finally a simple interface for domain names."
type: home
---

HappyDomain brings all your domain names together in a single interface, whoever hosts them, and keeps an eye on them for you.
We built it to give operational teams superpowers: all the power of DNS, without having to read every new RFC, while staying focused on what you need.

Here's an overview of HappyDomain's main features:

- **All your domains in one place**: over 55 [hosting providers and authoritative servers]({{% relref "/pages/provider-list" %}}), or [any public domain to monitor read-only]({{% relref "/pages/monitor-external-domain" %}}).
- **A zone organized by [services]({{% relref "/pages/services" %}})**: email, website, delegation, domain verifications, etc., with clear forms that [flag mistakes]({{% relref "/pages/compliance" %}}) (SPF, DKIM, DMARC, etc.) before you publish.
- **Changes under control**: [review every modification and pick the ones to apply]({{% relref "/pages/publish-changes" %}}), then roll back to a previous state from the [history]({{% relref "/pages/domain-history" %}}).
- **Continuous monitoring**: around forty [automatic checks]({{% relref "/reference/checkers" %}}) (expiration, DNSSEC, TLS, email, ping, etc.), a [dashboard]({{% relref "/pages/checks" %}}) showing what needs your attention, and the history of every metric.
- **[Alerts]({{% relref "/pages/notifications" %}})** by email, webhook or UnifiedPush as soon as a check changes state.
- **A [watchlist]({{% relref "/pages/domain-availability" %}})** to follow the life cycle of a domain you don't own yet, along with inspection tools ([WHOIS/RDAP]({{% relref "/pages/domain-availability#whois-lookup" %}}), [DNS resolver]({{% relref "/pages/domain-availability#dns-resolver" %}})).
- **[Zone templates]({{% relref "/pages/zone-templates" %}})** to set up a new domain in a few clicks.
- **Hosting of [companion files]({{% relref "/pages/hosted-files" %}})**: MTA-STS policy, BIMI logo, mail client autoconfiguration.
- **Your secrets under your control**: credentials encrypted in the [keystore of your choice]({{% relref "/pages/keystores" %}}) (passphrase, HashiCorp Vault, etc.).
- **Open and scriptable**: [BIND import/export]({{% relref "/pages/import-export" %}}), [audit log]({{% relref "/pages/domain-logs" %}}) and [REST API]({{% relref "/pages/api-keys" %}}).

We are a free and open source project: you can use the official interface available at [`www.happydomain.org`](https://www.happydomain.org/), or install it at home.
The source code is available on [Codeberg](https://codeberg.org/happyDomain/), [framagit](https://framagit.org/happyDomain/), [GitLab](https://gitlab.com/happyDomain/) or [GitHub](https://github.com/happyDomain/): you can consult it, copy it, give your opinion, report bugs or make modifications, as you wish.

![A domain dashboard in HappyDomain: a failing ping check, with the history of its measurements](https://www.happydomain.org/img/screenshots/checks-dashboard.webp)

---

## Join us on Matrix! 💬

We're building a community of users who want to regain control of their DNS zones.
[Join us!](https://matrix.to/#/#happyDNS:matrix.org)

You can also find out more about us by following [our blog](https://blog.happydomain.org/) and [our Mastodon account](https://floss.social/@happyDomain).
