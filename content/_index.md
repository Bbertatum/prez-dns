+++
title = "Le DNS - De la théorie à la pratique"
outputs = ["Reveal"]
[reveal_hugo]
  theme = "night"
  slide_number = true
  progress = true
  transition = "slide"
  width = 1280
  height = 720
  margin = 0.04
  min_scale = 0.2
  max_scale = 2.0
+++

<style>
.reveal section { font-size: 0.82em; }
.reveal pre { font-size: 0.75em !important; }
.reveal table { font-size: 0.82em; }
.reveal h1 { font-size: 1.8em; }
.reveal h2 { font-size: 1.2em; }
</style>

# 🌐 Le DNS
## Domain Name System

**De la théorie à la pratique**

*Administration · Zones · Architecture technique · Cas d'usage*

---

## Sommaire

1. 📋 Aspects administratifs & Registrar
2. 🗂️ Gestion distribuée d'une zone DNS
3. ⚙️ Architecture technique
4. 📝 Types d'enregistrements
5. 🔒 Sécurité (DNSSEC, DoH, DoT)
6. 🏗️ DNS public, privé & délégation
7. ☸️ DNS dans Kubernetes & Reverse Proxy
8. 🔐 Certificats SSL & DNS
9. ✅ Vérifications DNS (SPF, DKIM, ACME…)
10. 🛠️ Outils de diagnostic

---

{{% section %}}

# 📋 Aspects Administratifs

## Le cycle de vie d'un nom de domaine

---

## Les acteurs du système

| Acteur | Rôle | Exemple |
|--------|------|---------|
| **ICANN** | Coordination mondiale, gestion des [TLD](https://en.wikipedia.org/wiki/Top-level_domain) | ICANN |
| **Registre** | Gère un TLD (.fr, .com, .org) | [AFNIC](https://fr.wikipedia.org/wiki/Association_fran%C3%A7aise_pour_le_nommage_Internet_en_coop%C3%A9ration), [Verisign](https://fr.wikipedia.org/wiki/Verisign), [PIR](https://fr.wikipedia.org/wiki/Public_Interest_Registry) |
| **Registrar** | Revendeur agréé, interface avec le registre | OVH, Gandi, etc.. |
| **Registrant** | Propriétaire du nom de domaine | Humans, Particulier, etc |

---

## ICANN & la hiérarchie

```
ICANN
  └── Registres (Verisign → .com, AFNIC → .fr)
        └── Registrars (OVH, Gandi, Cloudflare...)
              └── Registrants (vous)
```

- **ICANN** délègue la gestion des TLD aux registres
- Les registres accrèdent les registrars
- Les registrars vendent les domaines aux particuliers/entreprises

---

## Le Registrar

**Rôle principal** : Interface entre le propriétaire du domaine et le registre

**Services fournis :**
- Enregistrement / renouvellement du domaine
- Gestion des contacts (Whois)
- Gestion des serveurs DNS
- Transfert de domaine (code EPP/AuthCode)
- Protection de la vie privée (Privacy/WHOIS)

**Exemples :** OVH, Gandi, Namecheap, Cloudflare Registrar

---

## Cycle de vie d'un domaine

```
Disponible → Enregistré → Actif → Expiré → Grâce → Supprimé
                                     ↑
                               Renouvellement
```

| Phase | Durée | Action possible |
|-------|-------|----------------|
| **Actif** | 1-10 ans | Utilisation normale |
| **Grâce** | ~30 jours | Renouvellement sans surcoût |
| **Rachat** | ~30 jours | Renouvellement avec surcoût |
| **Pendingdelete** | 5 jours | Aucune |
| **Disponible** | — | Réenregistrement libre |

---

## Transfert de domaine

**Conditions requises :**
- Domaine actif depuis plus de 60 jours
- Pas de verrou de transfert actif
- Code EPP / AuthCode fourni par le registrar actuel

```
Registrant → Demande AuthCode → Registrar actuel
           → Initie transfert → Nouveau Registrar
           → Confirmation     → Transfert effectif (5-7 jours)
```

**Principaux verrous EPP :**
- `clientTransferProhibited` → protège contre les transferts non autorisés
- `clientDeleteProhibited` → protège contre la suppression accidentelle

{{% /section %}}

---

{{% section %}}

# 🗂️ Gestion Distribuée d'une Zone DNS

---

## Qu'est-ce qu'une zone DNS ?

* Une **zone DNS** est le fichier de configuration du nom de domaine.
* Elle peut définir tout ou une partie du nom de domaine (c.f délégation)

```
.
└── com.
    └── example.com.          ← Zone gérée par vos serveurs NS
        ├── www
        ├── mail
        ├── api
        └── sub.example.com.  ← Peut être une zone déléguée
```

---

## Serveurs Autoritaires

**Serveur primaire (Primary)**
- Contient le fichier de zone original
- Seul à pouvoir être modifié directement
- Notifie les secondaires lors de changements

**Serveur secondaire (Secondary)**
- Copie synchronisée du primaire
- Répond aux requêtes de la même façon
- Synchronisation via **AXFR** (transfert complet) ou **IXFR** (incrémental)

---

## L'enregistrement SOA

**Start of Authority** — définit les paramètres essentiels de la zone

```dns
humansconnexion.com.    10799   IN      SOA     ns1.gandi.net. hostmaster.gandi.net. 1773878400 10800 3600 604800 10800
    1773878400  ; Serial   (YYYYMMDDNN) — incrémenté à chaque modif
    10800       ; Refresh  — fréquence de vérif des secondaires
    3600        ; Retry    — délai si le refresh échoue
    604800      ; Expire   — durée avant arrêt du secondaire
    10800       ; Negative TTL — durée de cache des réponses "inexistant"
)
```
* Le nom de domaine : exemple.com
* Le serveur DNS autoritaire sur la zone : ns1.gandi.net.
* L'adresse mail liée au domaine hostmaster@gandi.net
* Tous les temps sont exprimés en secondes

---

## La délégation de zone

Permet de confier une sous-zone à d'autres serveurs NS

```dns
; Dans la zone example.com
sub.example.com.  IN  NS  ns1.sub.example.com.
sub.example.com.  IN  NS  ns2.sub.example.com.

; Glue records — obligatoires pour éviter la dépendance circulaire
ns1.sub.example.com.  IN  A  192.0.2.1
ns2.sub.example.com.  IN  A  192.0.2.2
```
* On défini des **glue records** chez le registrar autrement, la résolution boucle indéfiniment
* Cette opération est faite de manière transparente

---

## TTL - Time To Live

Le TTL définit combien de temps un enregistrement est conservé en cache

```dns
; TTL court = propagation rapide mais plus de requêtes
www.example.com.  300   IN  A  192.0.2.10   ; 5 minutes

; TTL long = moins de requêtes, changements plus lents
mail.example.com. 86400 IN  A  192.0.2.20   ; 24 heures
```

**Bonnes pratiques :**
- TTL habituel : **3600** (1h) à **86400** (24h)
- Avant une migration : descendre à **300** (5 min) 24h à l'avance
- Après migration : remonter le TTL

* Ne pas avoir un TTL trop bas permet d'être tolérant aux pannes mondiales et attaques
* Avoir un TTL trop haut complique les changements (temps de propagation long...)


{{% /section %}}

---

{{% section %}}

# ⚙️ Architecture Technique DNS

---

## La hiérarchie DNS

```
                    . (racine)
                   / \
                com   fr   net   org ...
                /         \
         example.com     afnic.fr
              /
          www.example.com
```

* [13 clusters de serveurs racine**](https://en.wikipedia.org/wiki/Root_name_server) (a.root-servers.net → m.root-servers.net)
* Gérés par 12 organisations différentes dans le monde (ICANN, Verisign, NASA…)

---

## Les types de serveurs DNS

| Type | Rôle |
|------|------|
| **Racine (Root)** | Point de départ, orientent vers les serveurs TLD |
| **TLD** | Orientent vers les NS des domaines (.com, .fr…) |
| **Autoritaire** | Détient la réponse définitive pour une zone |
| **Récursif/Résolveur** | Interroge la chaîne pour le compte du client |
| **Forwarder** | Redirige les requêtes vers un autre résolveur |

---

## Le processus de résolution

```
Client → Résolveur → Racine  → "Demande aux serveurs .com"
                  → TLD      → "Demande aux NS de example.com"
                  → Auth NS  → "L'IP est 192.0.2.1" ✓
       ← IP ←─────────────────────────────────────────
```

1. Le **résolveur** interroge la racine
2. La racine renvoie vers le **TLD**
3. Le TLD renvoie vers le **NS autoritaire**
4. Le NS donne la **réponse finale**
5. Le résolveur **met en cache** et répond au client

---

## Résolution récursive vs itérative

**Récursive** — entre client et résolveur
- Le résolveur fait tout le travail à la place du client
- Le client attend la réponse finale

**Itérative** — entre résolveurs et serveurs
- Chaque serveur répond "adresse-toi à celui-là"
- Le résolveur cumule les réponses pas à pas
- C'est le mode standard entre serveurs DNS

---

## Le cache DNS

Le cache évite de répéter les mêmes requêtes

```bash
# Vider le cache (Linux — systemd-resolved)
resolvectl flush-caches

# Vider le cache (macOS)
dscacheutil -flushcache

# Statistiques du cache (BIND)
rndc stats && grep cache /var/named/data/named_stats.txt
```

**Negative caching** : les réponses "domaine inexistant" (NXDOMAIN) sont aussi mises en cache, pendant la durée du TTL minimum du SOA

{{% /section %}}

---

{{% section %}}

# 📝 Types d'Enregistrements DNS

---

## Enregistrements essentiels

| Type | Usage |
|------|-------|
| **A** | Nom → IPv4 : `example.com. IN A 192.0.2.1` |
| **AAAA** | Nom → IPv6 : `example.com. IN AAAA 2001:db8::1` |
| **CNAME** | Alias : `www IN CNAME example.com.` |
| **NS** | Serveurs de noms autoritaires de la zone |
| **MX** | Serveurs de réception des emails |
| **TXT** | Texte libre (SPF, DKIM, vérifications tierces…) |
| **SOA** | Paramètres essentiels de la zone |
| **PTR** | Résolution inverse : IP → nom |

---

## MX - Mail Exchange

* Ici on pointera le ou les serveurs de **réception** associés au domaine

```dns
; Priorité basse = serveur préféré
humansconnexion.com.    1456    IN      MX      10 vade-mx-fr02.hornetsecurity.com.
humansconnexion.com.    1456    IN      MX      20 vade-mx-eu-fallback01.hornetsecurity.com.
humansconnexion.com.    1456    IN      MX      10 vade-mx-fr01.hornetsecurity.com.
humansconnexion.com.    1456    IN      MX      20 vade-mx-eu-fallback02.hornetsecurity.com.

vade-mx-fr02.hornetsecurity.com has address 94.100.138.100
vade-mx-eu-fallback01.hornetsecurity.com has address 94.100.132.8

```

⚠️ **Un MX ne peut jamais pointer vers un CNAME** — toujours vers un nom ayant un enregistrement A

---

## TXT — Texte 

* L'enregistrement TXT est là pour porter du texte
* Généralement utilisé pour vérifier pour vérifier des information
* Pour la messagerie on retrouve le SPF, DKIM, et DMARC :

**SPF** — quels serveurs ont le droit d'envoyer des emails pour ce domaine
```dns
example.com. IN TXT "v=spf1 mx a ip4:192.0.2.0/24 ~all"
```

**DKIM** — signature cryptographique apposée par le serveur d'envoi
```dns
dkim._domainkey.example.com. IN TXT "v=DKIM1; k=rsa; p=MIGf..."
```

**DMARC** — politique globale et rapports d'authentification email
```dns
_dmarc.example.com. IN TXT "v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com"
```

---

## SRV - Service Records

Permettent de publier l'adresse d'un service dans le DNS

```dns
; _service._protocole.domaine TTL IN SRV priorité poids port cible
_sip._tcp.example.com.  IN  SRV  10  20  5060  sip.example.com.
_xmpp._tcp.example.com. IN  SRV   5   0  5222  xmpp.example.com.
```

Utilisé par : SIP (téléphonie), XMPP, Office 365, Kubernetes…

---

## CNAME - nom

Contourne l'impossibilité d'utiliser un CNAME à la racine du domaine (`@`)
* On fait correspondre un nom à un autre nom

```dns
prez-dns.fit.hcde.fr.   60      IN      CNAME   fit.hcde.fr.
fit.hcde.fr has address 82.96.139.100
```

La résolution est effectuée côté serveur autoritaire, le client reçoit une adresse IP

{{% /section %}}

---

{{% section %}}

# 🔒 Sécurité DNS

## DNSSEC, DoH, DoT

---

## Les menaces DNS

| Menace | Description |
|--------|-------------|
| **Cache poisoning** | Injection de fausses réponses dans le cache d'un résolveur |
| **DNS hijacking** | Redirection vers de faux serveurs DNS |
| **DNS amplification** | Utilisation du DNS pour amplifier des attaques DDoS |
| **Man-in-the-middle** | Interception et modification des requêtes en transit |
| **Typosquatting** | Enregistrement de noms similaires à des marques connues |

---

## DNSSEC

**DNS Security Extensions** — signe cryptographiquement les enregistrements DNS

```dns
example.com.  IN  DNSKEY  257 3 13 <clé publique KSK>
example.com.  IN  DNSKEY  256 3 13 <clé publique ZSK>
example.com.  IN  RRSIG   A 13 2 3600 <signature>
example.com.  IN  DS      12345 13 2 <hash>
```

**Chaîne de confiance :**
```
Racine (.) → .com → example.com → www.example.com
  KSK/ZSK     DS       DS             RRSIG
```

---

## DNS over HTTPS (DoH) & DNS over TLS (DoT)

Chiffrent les requêtes DNS pour éviter l'espionnage et la manipulation

```bash
# Test DoH
curl -H 'accept: application/dns-json' \
  'https://cloudflare-dns.com/dns-query?name=example.com&type=A'

# Test DoT (kdig)
kdig -d @1.1.1.1 +tls example.com
```

| | DoH | DoT |
|-|-----|-----|
| **Port** | 443 (HTTPS) | 853 |
| **Filtrage réseau** | Difficile | Possible |
| **Performances** | Légèrement inférieures | Meilleures |
| **Usage** | Navigateurs, clients | Résolveurs systèmes |

{{% /section %}}

---

{{% section %}}

# 🏗️ DNS Public, Privé & Délégation

## Cas d'usage concrets

---

## DNS Public vs DNS Privé

```
Internet                         LAN / VPN
─────────────────────────────    ──────────────────────────────
ns1.example.com (autoritaire)    bind/unbound/coredns (interne)
  example.com → 203.0.113.10       example.com → 10.0.0.10
  api.example.com → 203.0.113.11   api.example.com → 10.0.1.5
                                   db.internal    → 10.0.2.20
```

**Split-horizon DNS** : même nom de domaine, réponses différentes selon que la requête vient d'Internet ou du réseau interne

* La bonne pratique pour s'y retrouver consiste à utiliser un sous domaine et y associer les ressources privées 
* On sépare alors nettement ce qui relève du public et du privé.

---

## Délégation vers un DNS interne

**Cas typique** : `internal.example.com` délégué vers des serveurs NS privés

```dns
; Zone publique example.com — délégation de la sous-zone
internal.example.com.  IN  NS  ns1.internal.example.com.
internal.example.com.  IN  NS  ns2.internal.example.com.

; Glue records — IPs joignables depuis Internet (ou VPN)
ns1.internal.example.com.  IN  A  203.0.113.50
ns2.internal.example.com.  IN  A  203.0.113.51
```

```dns
; Zone privée (sur les NS internes)
app1.internal.example.com.  IN  A  10.0.1.10
db1.internal.example.com.   IN  A  10.0.2.10
```

---

## DNS Search Domain

Permet d'utiliser des noms courts sur le réseau interne

```bash
# /etc/resolv.conf
nameserver 10.0.0.53
search internal.example.com example.com

# La résolution courte devient possible :
ping app1    # résout automatiquement app1.internal.example.com
ping db1     # résout automatiquement db1.internal.example.com
```

```bash
# Avec systemd-resolved
resolvectl domain eth0 internal.example.com
resolvectl dns eth0 10.0.0.53
```

---

## Reverse DNS (PTR)

* La résolution inverse permet de retrouver un nom à partir d'une adresse IP

```bash
host 82.96.139.100
Host 100.139.96.82.in-addr.arpa. not found: 3(NXDOMAIN)

host 185.31.40.153
153.40.31.185.in-addr.arpa domain name pointer dtxw01.alwaysdata.net.
```

* La présence de PTR est fortement utile pour valider circulairement l'appartenance des ressources
* C'est particulièrement utilisé pour la messagerie et valider les emmeteurs
* Les zones inversées sont gérée par les organisations qui disposent des IP 
  * FreePro pour le 1er exemple
  * Alwaysdata pour le second


{{% /section %}}

---

{{% section %}}

# ☸️ DNS dans Kubernetes & Reverse Proxy

---

## DNS dans Kubernetes

Kubernetes intègre son propre serveur DNS (**CoreDNS**) qui résout automatiquement les services du cluster

```
Service: my-service.my-namespace.svc.cluster.local
         ──────── ──────────── ─── ──────────────
         nom      namespace    svc  domaine cluster
```

```bash
# Depuis un pod — différentes façons d'appeler le même service
curl http://my-service                              # même namespace
curl http://my-service.other-ns                    # autre namespace
curl http://my-service.other-ns.svc.cluster.local  # FQDN complet
```

---

## CoreDNS — Configuration

```yaml
# ConfigMap coredns (kube-system)
data:
  Corefile: |
    .:53 {
        errors
        health
        kubernetes cluster.local in-addr.arpa ip6.arpa {
            pods insecure
            fallthrough in-addr.arpa ip6.arpa
        }
        forward . 8.8.8.8 1.1.1.1   # résolution DNS externe
        cache 30
        loop
        reload
        loadbalance
    }
```

---

## DNS avec un Reverse Proxy

```
Internet → example.com (A → IP du reverse proxy)
                │
                ▼
  Reverse Proxy  (HAProxy / Traefik / Nginx / Caddy)
  ┌──────────────────────────────────────────┐
  │ app.example.com   → serveur app  :8080   │
  │ api.example.com   → serveur api  :3000   │
  │ admin.example.com → serveur admin:8888   │
  └──────────────────────────────────────────┘
                │
          Réseau interne
```

Un seul point d'entrée public, plusieurs applications desservies selon le nom de domaine


{{% /section %}}

---

{{% section %}}

# 🔐 Certificats SSL & DNS

---

## Le lien SSL ↔ DNS

Un certificat SSL est toujours associé à un **nom de domaine** (CN ou SAN)

```
Certificat pour : example.com
                  www.example.com
                  api.example.com
                  *.example.com     ← wildcard (tous les sous-domaines)
```

**La validation repose sur le DNS :**
- Le nom dans le certificat doit correspondre **exactement** à l'URL
- L'autorité de certification vérifie que vous contrôlez le domaine
- Via DNS (challenge DNS-01) ou HTTP (challenge HTTP-01) ou HTTP+Mail

---

## Types de certificats SSL

| Type | Validation | Usage typique |
|------|-----------|---------------|
| **DV** (Domain Validation) | Contrôle du domaine uniquement | Sites standards, auto-hébergement |
| **OV** (Organization Validation) | DV + vérification de l'entreprise | Sites professionnels |
| **EV** (Extended Validation) | OV + vérification renforcée | Banques, e-commerce |
| **Wildcard** | `*.example.com` | Couvre tous les sous-domaines |
| **Multi-SAN** | Plusieurs domaines dans un seul certificat | Infrastructure complexe |

---

## Let's Encrypt & ACME

- **Let's Encrypt** est une autorité de certification délivrant des certificats SSL **gratuits et automatisés**
- Les certificats sont valides **90 jours** et se renouvellent automatiquement
- Le protocole **ACME** (RFC 8555) standardise cette automatisation
- Deux méthodes de validation : **HTTP-01** et **DNS-01**

```
Client ACME                    Let's Encrypt
    │── Demande certificat ──────────→│
    │←── Challenge (HTTP ou DNS) ─────│
    │── Répond au challenge ──────────→│
    │←── Certificat signé ────────────│
```

---

## Challenge HTTP-01

Let's Encrypt place un fichier à une URL précise et vérifie qu'il est accessible

```
Vérification : http://example.com/.well-known/acme-challenge/<token>

DNS requis :
example.com.  IN  A  203.0.113.10  ← doit pointer sur votre serveur
```

```bash
certbot certonly --webroot \
  -w /var/www/html \
  -d example.com -d www.example.com
```

❌ **Ne fonctionne pas** pour les certificats wildcard (`*.example.com`)

---

## Challenge DNS-01

Let's Encrypt vérifie un enregistrement TXT dans votre zone DNS

```dns
_acme-challenge.example.com.  IN  TXT  "<token fourni par Let's Encrypt>"
```

```bash
# Automatique avec plugin OVH
certbot certonly \
  --dns-ovh \
  --dns-ovh-credentials ~/.secrets/ovh.ini \
  -d "*.example.com" -d example.com
```

✅ **Seule méthode possible** pour les wildcard — le TXT est créé et supprimé automatiquement à chaque renouvellement


{{% /section %}}

---

{{% section %}}

# ✅ Vérifications DNS

---

## Vérifications DNS courantes

Ces enregistrements TXT sont souvent demandés pour prouver la propriété d'un domaine

```dns
; Google Search Console
example.com.  IN  TXT  "google-site-verification=abc123..."

; Microsoft / Office 365
example.com.  IN  TXT  "MS=ms12345678"

; Routage email Mailgun
email.example.com.  IN  CNAME  mailgun.org.

; Atlassian / Jira / Confluence
example.com.  IN  TXT  "atlassian-domain-verification=..."
```

## BIMI · SPF · DKIM · DMARC

---

## BIMI - Brand Indicators for Message Identification

Affiche le logo de l'organisation directement dans les clients mail (Gmail, Apple Mail…)

```dns
default._bimi.example.com.  IN  TXT  (
  "v=BIMI1; "
  "l=https://example.com/logo.svg; "
  "a=https://example.com/vmc.pem"
)
```

**Prérequis :**
- DMARC avec `p=quarantine` ou `p=reject`
- Logo au format SVG Tiny PS
- VMC (Verified Mark Certificate) pour Gmail et Apple Mail
---

## SPF - Sender Policy Framework

Définit quels serveurs sont autorisés à envoyer des emails au nom du domaine — vérifié par les serveurs destinataires

```dns
example.com.  IN  TXT  "v=spf1 mx a ip4:203.0.113.0/24 include:_spf.google.com ~all"
```

| Mécanisme | Signification |
|-----------|--------------|
| `mx` | Les serveurs MX du domaine sont autorisés |
| `a` | L'IP du domaine est autorisée |
| `ip4:` | Plage IPv4 autorisée |
| `include:` | Inclure la politique SPF d'un autre domaine |
| `~all` | Softfail : marquer les autres comme suspects |
| `-all` | Fail : rejeter les autres |

---

## DKIM - DomainKeys Identified Mail

Le serveur d'envoi signe chaque email avec une clé privée — le destinataire vérifie avec la clé publique publiée dans le DNS

```dns
; sélecteur._domainkey.domaine
mail._domainkey.example.com.  IN  TXT  (
  "v=DKIM1; k=rsa; "
  "p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQC5N3..."
)
```

```bash
# Vérifier DKIM
dig mail._domainkey.example.com TXT

# Générer une paire de clés (OpenDKIM)
opendkim-genkey -t -s mail -d example.com
# → mail.private  (clé privée → sur le serveur d'envoi)
# → mail.txt      (enregistrement TXT → à publier dans le DNS)
```

---

## DMARC - Domain-based Message Authentication

Définit la politique globale (que faire si SPF ou DKIM échouent) et permet de recevoir des rapports

```dns
_dmarc.example.com.  IN  TXT  (
  "v=DMARC1; "
  "p=quarantine; "      ; none (surveiller) | quarantine | reject
  "sp=reject; "         ; politique pour les sous-domaines
  "pct=100; "           ; % des emails concernés
  "rua=mailto:dmarc-agg@example.com; "  ; rapports agrégés
  "ruf=mailto:dmarc-fail@example.com"   ; rapports sur les échecs
)
```

```bash
dig _dmarc.example.com TXT
```

---

## Checklist DNS — vérification rapide

```bash
# SPF
dig example.com TXT | grep spf

# DKIM (remplacer 'mail' par votre sélecteur)
dig mail._domainkey.example.com TXT

# DMARC
dig _dmarc.example.com TXT

# Serveurs mail
dig example.com MX

# Restriction CA
dig example.com CAA

# Propagation sur plusieurs résolveurs
for ns in 8.8.8.8 1.1.1.1 9.9.9.9; do
  echo "=== $ns ===" && dig @$ns example.com A +short
done
```

---

## Outils de vérification en ligne

| Outil | Ce qu'il vérifie |
|-------|-----------------|
| **mxtoolbox.com** | SPF, MX, blacklists, DKIM |
| **dkimvalidator.com** | DKIM (via envoi d'un email test) |
| **dmarcian.com** | Politique DMARC et rapports |
| **mail-tester.com** | Score global SPF/DKIM/DMARC |
| **crt.sh** | CT Logs — certificats émis |
| **ssllabs.com** | Audit SSL/TLS complet |
| **hardenize.com** | Audit email + web en un seul rapport |

{{% /section %}}

---

{{% section %}}

# 🛠️ Outils de Diagnostic

---

## Whois & RDAP

**Whois** : base de données publique recensant les propriétaires de domaines

```bash
whois example.com
```

**RDAP** : successeur moderne, format structuré (JSON)
```bash
curl https://rdap.verisign.com/com/v1/domain/example.com
```

⚠️ **RGPD** : depuis 2018, les données personnelles sont masquées pour les particuliers

---

## dig — L'outil de référence

```bash
# Requête simple
dig example.com

# Type spécifique
dig example.com MX
dig example.com AAAA

# Interroger un serveur précis
dig @8.8.8.8 example.com

# Trace complète depuis la racine
dig +trace example.com

# Réponse courte (juste l'IP)
dig +short example.com

# Vérification DNSSEC
dig +dnssec example.com DNSKEY
```

---

## nslookup & host

```bash
# nslookup — mode interactif
nslookup
> server 1.1.1.1
> example.com
> set type=MX
> example.com

# host — simple et rapide
host example.com
host -t MX example.com
host 192.0.2.1        # résolution inverse
```

---

## resolvectl (systemd-resolved)

```bash
# Statut du résolveur système
resolvectl status

# Résoudre un nom
resolvectl query example.com

# Statistiques du cache
resolvectl statistics

# Vider le cache
resolvectl flush-caches

# DNS configuré par interface
resolvectl dns eth0
```

---

## Vérification de zone complète

```bash
# Vérifier la cohérence d'un fichier de zone (BIND)
named-checkzone example.com /etc/bind/db.example.com

# Vérifier la configuration BIND
named-checkconf

# Transfert de zone complet (si autorisé)
dig @ns1.example.com example.com AXFR

# Validation DNSSEC
delv @8.8.8.8 example.com A +rtrace
```

---

## Outils en ligne utiles

| Outil | Usage |
|-------|-------|
| **dnsviz.net** | Visualisation graphique de la chaîne DNSSEC |
| **mxtoolbox.com** | Diagnostic MX, SPF, DKIM, blacklists |
| **intodns.com** | Audit complet d'une zone DNS |
| **dnschecker.org** | Vérification de propagation mondiale |
| **whatsmydns.net** | Suivi de propagation par pays |
| **dig.pm** | Interface web pour dig |

{{% /section %}}

---


# 🙏 Merci

**Questions ?**

```bash
dig +short any questions.dns
```

*Présentation générée avec Hugo + reveal-hugo*

