# Site Studio Peinture — Projet complet

Site vitrine haut de gamme pour studio de peinture décorative.
Deux pages HTML auto-suffisantes, design rose/aurora, animations scroll,
composants React interactifs.

---

## 📁 Contenu du dossier

```
site-peintre-studio/
├── index.html         # Page d'accueil complète
├── devis.html         # Page formulaire de devis
├── vercel.json        # Config Vercel (URLs propres + cache + sécurité)
├── robots.txt         # SEO basics
├── README.md          # Ce fichier
└── assets/
    └── favicon.svg    # Favicon rose assorti
```

---

## 🎨 Design inclus dans les fichiers

Tout le design est **inline dans chaque fichier HTML** (styles + scripts),
ce qui garantit qu'aucune ressource n'est oubliée au déploiement :

### Design system partagé (les 2 pages)
- **Typographies** : Fraunces (serif display) + Inter (sans-serif), chargées
  via Google Fonts
- **Palette rose** : du rose-50 (#fdf2f8) au rose-900 (#831843), plus une
  couleur "ink" #1a0a14 pour les textes sombres et "bg" #fbf7f4 pour le fond
  crème
- **Aurora animée** : 4 vagues roses qui dansent (keyframes aurora1-4) —
  utilisée en fond des sections sombres
- **Kicker** : petites capitales rose-700, letter-spacing 0.28em
- **Nav fixée** dark glass avec backdrop-filter blur
- **Favicon** rose custom (goutte de peinture stylisée)

### Page d'accueil — composants inclus
- Hero animé avec titre rotatif (5 adjectifs qui s'enchaînent en spring
  animation via Framer Motion)
- Bannière collaborations défilante (CSS marquee infinie, 8 marques fictives)
- Section "Problème / Empathie" avec 4 pain points
- 3 sections sticky aurora rose (Hero, Démarche, Réalisations) bornées
  par des conteneurs `.scene` pour un scroll propre
- 3 sections cream qui glissent par-dessus (Bannière, Prestations, À propos)
  avec coins arrondis + ombre projetée
- 6 cards Prestations en "realism cards" : blanches avec bordure rose fine,
  au hover la bordure devient un halo lumineux + blob rose animé
- Carousel 3D des réalisations (6 projets, photos Unsplash, pile d'images
  en perspective, animation word-by-word blur des descriptions)
- FAQ à 3 questions (accordion)
- CTA final avec gros bouton dégradé rose pointant vers `devis.html`

### Page devis — composants inclus
- Hero aurora rose compact
- Formulaire en 2 colonnes :
  - Gauche : 4 arguments numérotés + mention confidentialité
  - Droite : formulaire enrichi (radio cards type de demandeur, infos
    contact, select prestation / surface / délai, textarea message)
- Ecran de succès avec icône check après soumission

### Interactivité
- Deux composants **React 18 + Framer Motion** (hero + carousel), chargés
  via `esm.sh` (aucune dépendance à installer)
- Smooth scroll, ancres, transitions CSS, hover effects, animations sticky

---

## 🚀 Déploiement Vercel en 3 étapes

### Méthode rapide — Drag & drop
1. Va sur [vercel.com](https://vercel.com) (inscription gratuite)
2. **"Add New → Project"**
3. Glisse ce dossier dans la zone de drop, clique sur **"Deploy"**
4. En 10 secondes ton site est en ligne sur `votre-projet.vercel.app`

### Alternative — Vercel CLI
```bash
npm install -g vercel
cd site-peintre-studio
vercel         # premier déploiement (staging)
vercel --prod  # déploiement production
```

### Alternative — GitHub + Vercel auto-deploy
Push ce dossier sur GitHub, connecte le repo dans Vercel. Chaque push
redéploie automatiquement.

---

## 🔗 URLs après déploiement

- `/` → page d'accueil (`index.html`)
- `/devis` → formulaire de devis (`devis.html`)

Les URLs sont propres sans extension `.html` grâce à `"cleanUrls": true`
dans `vercel.json`.

---

## 🌐 Domaine personnalisé

Dans le dashboard Vercel du projet : **Settings → Domains → Add**.
Entre ton domaine (ex: `monstudio.fr`). Vercel te donne les
enregistrements DNS à ajouter chez ton registrar (Namecheap, OVH,
Gandi, etc.). Propagation : 5-30 minutes généralement.

---

## ✏️ Placeholders à remplacer avant publication

Cherche et remplace dans les deux fichiers HTML :

| Placeholder | À remplacer par |
|---|---|
| `[NOM STUDIO]` / `[Nom Studio]` | Nom de ton entreprise |
| Noms fictifs bannière (Maison Lacroix, Studio Varenne, Atelier Brun, Galerie Odette, Hôtel Vermont, Villa Malesherbes, Revue d'Intérieurs, Architectes & Cie) | Vrais partenaires ou à supprimer |
| Carousel réalisations (noms de projets + descriptions) | Tes vrais projets |
| URLs Unsplash des photos projets | Tes vraies photos (hébergées sur Vercel ou Cloudinary) |

---

## 📬 Brancher le formulaire devis

Le formulaire de `devis.html` affiche un écran de succès côté client
mais **n'envoie rien actuellement**. Trois options pour le rendre
fonctionnel :

### A. Formspree (le plus rapide, recommandé)
Gratuit jusqu'à 50 soumissions / mois.
1. Inscription sur [formspree.io](https://formspree.io)
2. Créer un formulaire, récupérer l'URL d'action
3. Dans `devis.html`, remplace la ligne du `<form>` par :
   ```html
   <form action="https://formspree.io/f/TON_ID" method="POST"
         class="md:col-span-8 space-y-6">
   ```
4. Retire le `onsubmit="..."` du form
5. Formspree envoie chaque soumission à ton email

### B. Vercel Serverless Functions (gratuit, plus technique)
Crée un dossier `api/` avec `api/devis.js` qui reçoit le POST et envoie
un email via Resend, SendGrid ou Postmark. Voir la
[doc Vercel Functions](https://vercel.com/docs/functions).

### C. Alternatives
- [Getform.io](https://getform.io)
- [Netlify Forms](https://www.netlify.com/products/forms/)
- Ton propre backend Node/PHP/Python

---

## 🛠️ Dépendances externes (chargées via CDN au runtime)

Aucune installation locale nécessaire, tout vient de CDN publics :

- **Tailwind CSS** → `cdn.tailwindcss.com`
- **Google Fonts** → Fraunces + Inter
- **React 18** + **Framer Motion 11** + **htm 3** → via `esm.sh`
- **Photos Unsplash** → `images.unsplash.com`

Si tu veux un site 100% offline-ready (sans dépendre de CDN), il
faudrait passer à un build Vite ou Astro qui bundle tout localement.
Dis-le moi si tu veux que je te prépare cette version.

---

## 🎯 Check-list avant mise en ligne

- [ ] Remplacer tous les `[Nom Studio]` par le vrai nom
- [ ] Remplacer les noms fictifs de partenaires
- [ ] Remplacer les témoignages / projets du carousel par de vraies données
- [ ] Remplacer les photos Unsplash par tes vraies photos projets
- [ ] Brancher le formulaire devis (Formspree ou équivalent)
- [ ] Ajouter le numéro de téléphone réel si besoin (actuellement `#` placeholder)
- [ ] Rédiger une vraie page "Conditions générales" (lien en bas de footer)
- [ ] Ajouter Google Analytics / Plausible si besoin de tracking
- [ ] Vérifier que le domaine est bien configuré dans Vercel

---

## 📄 Crédits

- Photos : Unsplash (licence libre)
- Fonts : Google Fonts (Open Font License)
- Composants React : adaptés de templates shadcn / 21st.dev
- Code du site : libre usage pour le projet
