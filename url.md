# TP de Développement Web
**Par : Yassine MALAL**

---

## TP 1 : Exploration avec les DevTools

- Le code de statut est **200**

### Headers de la requête

| Clé (Header) | Valeur |
|---|---|
| :authority | httpbin.org |
| :method | GET |
| :path | /get |
| :scheme | https |
| accept | text/html, application/xhtml+xml, application/xml;q=0.9, image/avif, image/webp, image/apng, */*;q=0.8 |
| accept-encoding | gzip, deflate, br, zstd |
| accept-language | en, fr-FR;q=0.9, fr;q=0.8, en-US;q=0.7, ar;q=0.6 |
| cache-control | max-age=0 |
| priority | u=0, i |
| sec-ch-ua | "Google Chrome";v="147", "Not.A/Brand";v="8", "Chromium";v="147" |
| sec-ch-ua-mobile | ?0 |
| sec-ch-ua-platform | "Linux" |
| sec-fetch-dest | document |
| sec-fetch-mode | navigate |
| sec-fetch-site | none |
| sec-fetch-user | ?1 |
| upgrade-insecure-requests | 1 |
| user-agent | Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 Chrome/147.0.0.0 Safari/537.36 |

- **Content-type** : `application/json`

---

### Observer les codes de statut

| URL | Code | Description |
|---|---|---|
| https://httpbin.org/status/200 | 200 | OK |
| https://httpbin.org/status/404 | 404 | Not Found |
| https://httpbin.org/status/500 | 500 | Problème serveur |
| https://httpbin.org/redirect/3 | 3xx | Redirection enchaînée : 3 → 2 → 1 → get |

---

### Exercice

| URL | Méthode | Code | Content-Type |
|---|---|---|---|
| httpbin.org/get | GET | 200 OK | application/json |
| httpbin.org/post | GET | 405 Method Not Allowed | application/json |
| httpbin.org/status/201 | POST | 201 Created | application/json |

---

## TP 2 : Maîtrise de cURL

### Requête GET simple

```bash
curl https://httpbin.org/get
```

**Réponse :**
```json
{
  "args": {},
  "headers": {
    "Accept": "*/*",
    "Host": "httpbin.org",
    "User-Agent": "curl/8.19.0",
    "X-Amzn-Trace-Id": "Root=1-69f05a0c-15442dd866ff30f5257852c2"
  },
  "origin": "105.77.201.65",
  "url": "https://httpbin.org/get"
}
```

---

### Avec `-i` (headers + réponse)

```bash
curl -i https://httpbin.org/get
```

**Réponse :**
```
HTTP/2 200
date: Tue, 28 Apr 2026 06:57:49 GMT
content-type: application/json
content-length: 255
server: gunicorn/19.9.0
access-control-allow-origin: *
access-control-allow-credentials: true

{
  "args": {},
  "headers": { ... },
  "origin": "105.77.201.65",
  "url": "https://httpbin.org/get"
}
```

---

### Avec `-v` (mode verbose)

```bash
curl -v https://httpbin.org/get
```

> Affiche toute la négociation TLS, les détails de connexion, les certificats, etc.

---

### Différence entre `-i` et `-v`

- **`-i`** : affiche les **headers** de la réponse avec le corps de la réponse.
- **`-v`** : affiche le mode **verbose** avec tous les détails pour déboguer la requête (TLS, connexion, etc.).

---

### Exercice avancé

```bash
# POST simple
curl -X POST https://httpbin.org/post

# POST avec Content-Type
curl -X POST -H "Content-Type: application/json" https://httpbin.org/post

# POST avec header personnalisé
curl -X POST \
  -H "X-Custom-Header: MonHeader" \
  -H "Content-Type: application/json" \
  https://httpbin.org/post

# POST avec données JSON
curl -X POST \
  -H "X-Custom-Header: MonHeader" \
  -H "Content-Type: application/json" \
  -d '{"action": "test", "value": 42}' \
  https://httpbin.org/post
```

**Réponse avec `-i` :**
```
HTTP/2 200
date: Tue, 28 Apr 2026 07:46:38 GMT
content-type: application/json
...

{
  "json": {
    "action": "test",
    "value": 42
  },
  "origin": "196.70.252.214",
  "url": "https://httpbin.org/post"
}
```

---

## TP 3 : API REST avec JavaScript

### Exercice pratique — `fetchWithRetry`

```js
async function fetchWithRetry(url, options = {}, maxRetries = 3) {
  let attempt = 0;

  while (attempt <= maxRetries) {
    try {
      const response = await fetch(url, options);

      // Check if it's a server error (5xx)
      if (response.status >= 500 && response.status < 600) {
        throw new Error(`Server error: ${response.status}`);
      }

      // Success → return response
      return response;

    } catch (error) {
      attempt++;

      // If we reached max retries → throw error
      if (attempt > maxRetries) {
        throw new Error(`Failed after ${maxRetries} retries: ${error.message}`);
      }

      console.log(`Retry ${attempt}/${maxRetries}...`);

      // Wait 1 second before retrying
      await new Promise(resolve => setTimeout(resolve, 1000));
    }
  }
}
```

---

## TP 4 : Analyse des Headers de Sécurité

### Tableau de synthèse

| Header | Protège contre | Idée |
|---|---|---|
| HSTS | MITM | Force HTTPS |
| X-Frame-Options | Clickjacking | Block iframes |
| X-Content-Type-Options | MIME attacks | No guessing |
| CSP | XSS | Control resources |
| Referrer-Policy | Data leaks | Limit referrer |

---

### Exercice — Comparaison de sites

| Site | HSTS | X-Frame | CSP | Note |
|---|---|---|---|---|
| github.com | max-age=31536000; includeSubdomains; preload | deny | default-src 'none'; base-uri 'self'; child-src github.github... | A |
| google.com | max-age=31536000 | SAMEORIGIN | Présent (whitelist) | C |
| webdesign-essa.com | ❌ Absent | ❌ Absent | ❌ Absent | F |

---

## TP 5 : Cache HTTP

### Exercice récapitulatif

#### 1. Différence entre `no-store` et `no-cache`

**`no-store`** — *"Ne garde rien"* (mode paranoïaque)
- Le navigateur et les proxys **n'ont pas le droit** d'enregistrer une copie du fichier.
- Chaque requête re-télécharge entièrement la page.
- Usage : données ultra-sensibles (banque, infos personnelles).

**`no-cache`** — *"Vérifie avant d'utiliser"*
- Le navigateur **enregistre** le fichier, mais **demande au serveur** avant de l'utiliser.
- Si le serveur répond `304 Not Modified` → utilise la copie locale.
- Si le serveur répond `200 OK` → télécharge la nouvelle version.
- Usage : fichiers qui changent souvent mais dont on veut éviter un re-téléchargement inutile.

---

#### 2. Pourquoi POST n'est pas idempotent ?

Chaque requête POST est censée **créer une nouvelle ressource**.

- **1er clic (POST)** → Le serveur crée une commande et débite 50€.
- **2ème clic (POST)** → Le serveur crée une **deuxième** commande et débite à nouveau 50€.

---

#### 3. Code 301 — Moved Permanently

Lorsqu'un serveur renvoie un `301`, il indique que la ressource a été **déplacée de façon définitive** vers une nouvelle adresse. Le client doit mettre à jour son lien et ne plus utiliser l'ancienne URL.

---

#### 4. Différence entre `Origin` et `Referer`

- **`Referer`** : donne l'URL **complète** de la page précédente.
- **`Origin`** : indique uniquement le **protocole + domaine + port**.

```
Origin: https://mon-site.com
```

---

#### 5. L'attribut `HttpOnly` sur les cookies

**Sans `HttpOnly`** :
- JavaScript peut accéder aux cookies via `document.cookie`.
- Un script malveillant injecté (XSS) peut voler le `session_id` et l'envoyer à un serveur pirate → **vol de session**.

**Avec `HttpOnly`** :
- Le navigateur **interdit** à JavaScript d'accéder au cookie.
- `document.cookie` ne retourne rien pour ce cookie.
- Le cookie reste accessible **uniquement** lors des échanges HTTP avec le serveur.

---

*Fin de TP*