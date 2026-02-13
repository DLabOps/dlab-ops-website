# D-Lab Ops - Site Web v2.0 🚀

Design moderne et pop avec les nouveaux tarifs !

## 📁 Contenu

- `index.html` - Site web complet (design pop moderne)
- `images/LOGO_2.png` - Logo D-Lab Ops
- `netlify.toml` - Configuration Netlify

## ✨ Nouveautés v2.0

### 🎨 Design
- Palette de couleurs vibrantes et modernes (bleu électrique, rose hot, violet cyber, vert néon)
- Typographie distinctive (Syne, Space Grotesk, Plus Jakarta Sans)
- Animations fluides et percutantes
- Effets de glow et dégradés dynamiques
- Layout moderne avec grilles asymétriques

### 💰 Nouveaux packs tarifaires

**Pack Essentiel - 750€**
- Brand board complet
- Site 5 pages responsive + SEO
- 8 posts réseaux sociaux
- Hébergement 3 mois
- Formation + Support 3 mois

**Pack Premium - 1450€** ⭐ LE PLUS POPULAIRE
- Tout le Pack Essentiel
- Site 8 pages + blog + 3 articles SEO
- 16 posts réseaux (2 mois)
- 3 newsletters
- Ebook premium
- 3 présentations PPT
- Hébergement 6 mois + Support prioritaire

**Pack Accompagnement - 250€/mois** (sans engagement)
- 8 posts réseaux / mois
- 1 newsletter mensuelle
- 2 visuels événementiels
- 1 ebook au besoin
- ⚠️ Sans création de site

**Refonte - 1600€+**
- Audit complet + nouveau design + migration + SEO + formation

## 🚀 Déploiement sur GitHub + Netlify

### Étape 1 : Créer le repository GitHub

1. **Sur GitHub** (vous y êtes déjà !) :
   - Cliquez sur **"+"** en haut à droite > **"New repository"**
   - Nom : `dlab-ops-website`
   - Visibilité : **Public**
   - ✅ Cochez **"Add a README file"**
   - Cliquez sur **"Create repository"**

### Étape 2 : Upload les fichiers

1. Dans votre nouveau repo, cliquez sur **"Add file"** > **"Upload files"**
2. Glissez-déposez **TOUT le contenu** de ce dossier :
   - `index.html`
   - Le dossier `images/` avec le logo dedans
   - `netlify.toml`
   - `README.md` (ce fichier)
3. Message du commit : "🎨 Nouveau design pop moderne v2.0"
4. Cliquez sur **"Commit changes"**

### Étape 3 : Connecter à Netlify

1. **Sur Netlify** (https://app.netlify.com) :
   - Vous avez déjà connecté GitHub ✅
   - Cliquez sur **"Add new site"** > **"Import an existing project"**
   - Choisissez **"GitHub"**
   - Sélectionnez votre repository **dlab-ops-website**
   - Laissez les paramètres par défaut
   - Cliquez sur **"Deploy site"**

2. **Attendez 30-60 secondes** ⏳

3. **Votre site est en ligne !** 🎉

### Étape 4 : Personnaliser l'URL

1. Dans Netlify, cliquez sur **"Site settings"**
2. **"Domain management"** > **"Options"** > **"Edit site name"**
3. Changez en : `dlab-ops` (si disponible)
4. Votre URL finale : `https://dlab-ops.netlify.app`

## ✏️ Modifications à faire AVANT de déployer

Ouvrez `index.html` et modifiez :

### 1. Vos coordonnées (lignes ~1150-1165)
```html
<!-- Ligne ~1153 : Email -->
contact@dlab-ops.fr

<!-- Ligne ~1160 : Téléphone -->
+33 6 XX XX XX XX
```

### 2. Les réseaux sociaux (lignes ~1320-1323)
Remplacez les `#` par vos vrais liens :
```html
<a href="https://facebook.com/votreprofil" class="social-link">📘</a>
<a href="https://instagram.com/votreprofil" class="social-link">📸</a>
<a href="https://linkedin.com/in/votreprofil" class="social-link">💼</a>
<a href="https://twitter.com/votreprofil" class="social-link">🐦</a>
```

## 🎨 Personnalisation des couleurs

Les couleurs sont définies au début du CSS (lignes 14-24) :

```css
--electric-blue: #00D4FF;    /* Bleu électrique */
--hot-pink: #FF2E97;         /* Rose hot */
--cyber-purple: #9D4EDD;     /* Violet cyber */
--neon-green: #00FF88;       /* Vert néon */
--sunset-orange: #FF6B35;    /* Orange sunset */
```

Vous pouvez les modifier selon vos préférences !

## 📧 Formulaire de contact

Le formulaire est configuré pour Netlify Forms (gratuit).

Après déploiement :
1. Allez dans votre dashboard Netlify
2. Section **"Forms"**
3. Tous les messages s'affichent ici
4. Configurez les notifications email dans **Settings** > **Forms** > **Form notifications**

## 🔄 Mettre à jour le site

**Méthode facile avec GitHub :**

1. Sur GitHub, cliquez sur le fichier `index.html`
2. Cliquez sur l'icône **crayon** (Edit)
3. Faites vos modifications
4. Cliquez sur **"Commit changes"**
5. Le site se met à jour automatiquement en 30 secondes ! ✨

## 🆘 Problèmes courants

**Le logo ne s'affiche pas**
- Vérifiez que le fichier est bien dans `images/LOGO_2.png`
- Vérifiez le chemin dans index.html : `images/LOGO_2.png`

**Les couleurs ne me plaisent pas**
- Modifiez les variables CSS au début du fichier
- Ou demandez-moi de créer une autre version !

**Le formulaire ne fonctionne pas**
- Vérifiez que `data-netlify="true"` est présent dans la balise `<form>`
- Activez les notifications dans Netlify

## 💡 Prochaines étapes

1. ✅ Déployer sur Netlify
2. ✅ Modifier vos coordonnées
3. ✅ Tester le formulaire
4. ✅ Connecter votre domaine (optionnel)
5. ✅ Ajouter Google Analytics (optionnel)

---

**Créé avec 💙 par D-Lab Ops**

Des questions ? Revenez vers moi ! 😊
