# Déploiement sur GitHub Pages — Northflare

Le site vitrine prêt pour la production est packagé dans le dossier `docs/`.

## Contenu du package (`docs/`)
- `docs/index.html` : site vitrine autonome (CSS, tokens, JS, logos d'applis et favicon SVG inlinés, métadonnées Open Graph).
- `docs/en/index.html` & `docs/fr/index.html` : points d'entrée `/en` et `/fr` redirigeant vers la langue demandée.
- `docs/404.html` : gestion automatique de `/EN`, `/FR` (insensible à la casse) et des routes inconnues.
- `docs/brand-book/index.html` & `docs/BRAND_GUIDELINES.md` : Brand Book et charte graphique liés depuis le pied de page.
- `docs/CNAME`, `docs/.nojekyll`, `docs/robots.txt`, `docs/sitemap.xml`.

---

## Option A — Déploiement direct depuis la branche (le plus simple)
1. Poussez ce dépôt sur GitHub (branche `main`).
2. Allez dans **Settings → Pages**.
3. Dans **Build and deployment**, sélectionnez :
   - **Source** : `Deploy from a branch`
   - **Branch** : `main` et dossier `/docs`
4. Cliquez sur **Save**.

## Option B — Déploiement via GitHub Actions (inclus)
Le workflow `.github/workflows/deploy-pages.yml` déploie automatiquement `./docs` à chaque push sur `main`.
1. Allez dans **Settings → Pages**.
2. Dans **Build and deployment**, sélectionnez **Source** : `GitHub Actions`.

---

## Configuration des domaines (`northflare.fr` & `northflare.eu`)

### 1. Domaine principal `northflare.fr` (via `docs/CNAME`)
Chez votre registrar DNS, configurez pour `northflare.fr` :
- **4 enregistrements `A`** (apex `@`) :
  - `185.199.108.153`
  - `185.199.109.153`
  - `185.199.110.153`
  - `185.199.111.153`
- **1 enregistrement `CNAME`** pour `www` → `<votre-user>.github.io.`
- Activez **Enforce HTTPS** dans **Settings → Pages** une fois le DNS propagé.

### 2. Domaine `northflare.eu`
GitHub Pages n'accepte qu'un seul domaine personnalisé (`CNAME`) par dépôt. Deux options simples :
- **Option 1 (Redirection registrar)** : rediriger `northflare.eu` vers `https://northflare.fr/en/` (le site s'affichera directement en anglais).
- **Option 2 (Cloudflare Pages ou second dépôt miroir)** : pointer `northflare.eu` sur un second dépôt contenant le même dossier `docs/` avec `northflare.eu` dans `CNAME` (le script détecte automatiquement `.eu` et affiche la version anglaise par défaut ainsi que les liens `northflare.eu/vaix-studio` et `northflare.eu/lorekeeper`).
