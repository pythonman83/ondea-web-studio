# Ondea Studio — Site vitrine

> Agence web & mobile artisanale à Draguignan (Var).
> Développement, design et cybersécurité en symbiose avec le client.

**Site en production :** [https://ondea-web-studio.netlify.app](https://ondea-web-studio.netlify.app)
**Auteur :** Jean-Claude Lugo — Ondea Web Studio

---

## 📖 Présentation

Site vitrine mono-page (SPA statique) présentant les services, réalisations, tarifs et coordonnées de l'agence **Ondea Studio**. Conçu selon le système de design maison **« Obsidienne & Or »** : palette sombre luxueuse, accents dorés, typographie éditoriale (Playfair Display + Atkinson Hyperlegible + JetBrains Mono).

### Principes de fabrication

- **Un seul fichier HTML** — CSS et JavaScript inclus, aucune étape de build.
- **CDN uniquement** pour les dépendances externes (Google Fonts, Bootstrap Icons).
- **Accessibilité WCAG AA/AAA** — contrastes vérifiés, tailles de police ≥ 1,05 rem, navigation clavier, `prefers-reduced-motion`, `aria-*`.
- **SEO complet** — canonical, Open Graph, Twitter Card, JSON-LD (`ProfessionalService`).
- **Thème clair / sombre** persistant (localStorage).
- **PWA légère** — manifest et icônes inline en data-URI.

---

## 📁 Structure du dépôt

```
.
├── index.html      # Page vitrine complète (HTML + CSS + JS inline)
├── robots.txt      # Directives d'indexation + opt-out crawlers IA
├── sitemap.xml     # Plan du site (URL canonique + ancres)
└── README.md       # Ce fichier
```

> **Note** — L'image `og-cover.jpg` (1200×630) référencée dans les balises Open Graph doit être ajoutée à la racine du dépôt avant la mise en ligne. À défaut, les partages sur les réseaux sociaux afficheront une vignette vide.

---

## 🚀 Déploiement — Cloudflare Pages via GitHub

### 1. Créer le dépôt GitHub

```bash
git init
git add .
git commit -m "Initial commit — Ondea Studio site vitrine"
git branch -M main
git remote add origin https://github.com/pythonman83/ondea-web-studio.git
git push -u origin main
```

### 2. Connecter Cloudflare Pages

1. Se connecter au tableau de bord Cloudflare → **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**.
2. Autoriser Cloudflare à accéder au dépôt GitHub `pythonman83/ondea-web-studio`.
3. Configurer le projet :

| Paramètre                    | Valeur                       |
|------------------------------|------------------------------|
| **Project name**             | `ondea-studio`               |
| **Production branch**        | `main`                       |
| **Framework preset**         | *None* (site statique)       |
| **Build command**            | *(laisser vide)*             |
| **Build output directory**   | `/` *(racine du dépôt)*      |
| **Root directory**           | `/`                          |

4. Cliquer sur **Save and Deploy**. Le site est publié sous `https://ondea-web-studio.netlify.app` en 30 à 60 secondes.

### 3. Attacher le domaine `ondea-studio.fr`

1. Dans le projet Pages → onglet **Custom domains** → **Set up a custom domain**.
2. Saisir `ondea-studio.fr` (apex) puis répéter pour `www.ondea-studio.fr`.
3. Si le domaine est déjà géré chez Cloudflare : les enregistrements DNS (CNAME) sont créés automatiquement.
4. Sinon, ajouter chez le registrar :
   - `CNAME  www  →  ondea-studio.pages.dev`
   - Enregistrement apex : `CNAME @  →  ondea-studio.pages.dev` (via CNAME flattening Cloudflare) ou `A` pointant vers les IP Cloudflare Pages.
5. Attendre la propagation DNS (généralement < 5 min chez Cloudflare) puis vérifier que le certificat TLS est émis (statut *Active*).

### 4. Vérifications post-déploiement

- ✅ `https://ondea-studio.fr/` → redirection HTTPS active
- ✅ `https://ondea-studio.fr/robots.txt` → accessible
- ✅ `https://ondea-studio.fr/sitemap.xml` → accessible
- ✅ Soumettre le sitemap à [Google Search Console](https://search.google.com/search-console) et [Bing Webmaster Tools](https://www.bing.com/webmasters).

---

## 🔧 Développement local

Aucun outil de build requis. Pour prévisualiser le site :

```bash
# Python 3
python3 -m http.server 8080

# ou Node.js
npx serve .
```

Puis ouvrir <http://localhost:8080>.

---

## 🤖 Politique d'indexation

Le fichier `robots.txt` **autorise** les moteurs de recherche classiques (Googlebot, Bingbot, DuckDuckBot…) et **bloque** par défaut les crawlers d'entraînement des grands modèles de langage (GPTBot, ClaudeBot, Google-Extended, CCBot, PerplexityBot, Bytespider, Applebot-Extended, etc.).

Pour autoriser l'entraînement des LLM, supprimer les blocs `Disallow: /` correspondants dans `robots.txt`.

---

## 📝 Modifier le site

- **Contenu / textes** → éditer les sections dans `index.html` (sections repérables par leur `id` : `#accueil`, `#apropos`, `#expertise`, `#realisations`, `#tarification`, `#contact`).
- **Couleurs / typographies** → variables CSS dans `:root` (section « tokens » en tête du `<style>`).
- **Métadonnées SEO** → balises `<meta>` et bloc JSON-LD dans `<head>`.
- **Ajout d'une page** → penser à mettre à jour `sitemap.xml`.

Après chaque `git push` sur `main`, Cloudflare Pages redéploie automatiquement le site en moins d'une minute.

---

## 📜 Licence

© 2026 Jean-Claude Lugo — Ondea Studio. Tous droits réservés.
Code source et contenu propriétaires. Toute reproduction, même partielle, est soumise à autorisation écrite préalable.

---

## 📬 Contact

- **Web** : [https://ondea-web-studio.netlify.app](https://ondea-web-studio.netlify.app)
- **GitHub** : [@pythonman83](https://github.com/pythonman83)
- **Gumroad** : [ljcwhisper8.gumroad.com](https://ljcwhisper8.gumroad.com)
- **Adresse** : 90 avenue du 15e Corps d'Armée, 83300 Draguignan, France
