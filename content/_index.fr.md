---
date: 2020-11-23T12:59:49+01:00
title: HappyDomain
description: "L'interface des noms de domaine."
author: nemunaire
type: home
---

HappyDomain réunit tous vos noms de domaine dans une seule interface, quel que soit leur hébergeur, et veille sur eux pour vous.
Nous l'avons construit pour donner des superpouvoirs aux équipes opérationnelles : toute la puissance du DNS, sans devoir lire chaque nouvelle RFC, en restant concentré sur le besoin.

Voici les principales fonctionnalités d'HappyDomain :

- **Tous vos domaines au même endroit** : plus de 55 [hébergeurs et serveurs faisant autorité]({{% relref "/pages/provider-list" %}}), ou [n'importe quel domaine public à surveiller en lecture seule]({{% relref "/pages/monitor-external-domain" %}}).
- **Une zone pensée par [services]({{% relref "/pages/services" %}})** : e-mails, site web, délégation, vérifications de domaine, ... avec des formulaires clairs qui [signalent les erreurs]({{% relref "/pages/compliance" %}}) (SPF, DKIM, DMARC, ...) avant publication.
- **Des changements maîtrisés** : [visualisez le détail des modifications et choisissez celles à appliquer]({{% relref "/pages/publish-changes" %}}), puis revenez à un état antérieur depuis [l'historique]({{% relref "/pages/domain-history" %}}).
- **Une surveillance continue** : une quarantaine de [vérifications automatiques]({{% relref "/reference/checkers" %}}) (expiration, DNSSEC, TLS, e-mails, ping, ...), un [tableau de bord]({{% relref "/pages/checks" %}}) qui montre ce qui demande votre attention, et l'historique de chaque mesure.
- **Des [alertes]({{% relref "/pages/notifications" %}})** par e-mail, webhook ou UnifiedPush dès qu'une vérification change d'état.
- **Une [liste de surveillance]({{% relref "/pages/domain-availability" %}})** pour suivre le cycle de vie d'un domaine qui ne vous appartient pas encore, ainsi que des outils d'inspection ([WHOIS/RDAP]({{% relref "/pages/domain-availability#recherche-whois" %}}), [résolveur DNS]({{% relref "/pages/domain-availability#résolveur-dns" %}})).
- **Des [modèles de zone]({{% relref "/pages/zone-templates" %}})** pour configurer un nouveau domaine en quelques clics.
- **L'hébergement des [fichiers annexes]({{% relref "/pages/hosted-files" %}})** : politique MTA-STS, logo BIMI, configuration automatique des clients de messagerie.
- **Vos secrets sous votre contrôle** : identifiants chiffrés dans le [coffre de votre choix]({{% relref "/pages/keystores" %}}) (phrase de passe, HashiCorp Vault, ...).
- **Ouvert et automatisable** : [import/export au format BIND]({{% relref "/pages/import-export" %}}), [journal d'audit]({{% relref "/pages/domain-logs" %}}) et [API REST]({{% relref "/pages/api-keys" %}}).

Nous sommes un projet libre : vous pouvez utiliser l'interface officielle disponible sur [`www.happydomain.org`](https://www.happydomain.org/), ou bien l'installer chez vous.
Le code source est disponible sur [Codeberg](https://codeberg.org/happyDomain/), [framagit](https://framagit.org/happyDomain/), [GitLab](https://gitlab.com/happyDomain/) ou encore [GitHub](https://github.com/happyDomain/) : vous pouvez le consulter, le copier, donner votre avis, rapporter des bugs ou y apporter des modifications, à votre guise.

![Le tableau de bord d'un domaine dans HappyDomain : une vérification de ping en échec, avec l'historique de ses mesures](https://www.happydomain.org/img/screenshots/checks-dashboard.webp)

---

## Rejoignez-nous sur Matrix ! 💬

Nous construisons une communauté d'utilisateurs voulant reprendre le contrôle sur leur zones DNS.
[Rejoignez-nous !](https://matrix.to/#/#happyDNS:matrix.org)

Vous pouvez aussi en apprendre plus sur nous en suivant [notre blog](https://blog.happydomain.org/) et [notre compte Mastodon](https://floss.social/@happyDomain).
