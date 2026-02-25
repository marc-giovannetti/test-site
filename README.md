# Site Web de Recherche - Guide de Déploiement sur GitHub Pages

Ce guide vous explique comment mettre en ligne votre site web académique gratuitement sur GitHub Pages.

## 📋 Contenu du site

Votre site contient les pages suivantes :
- **index.html** : Page d'accueil avec biographie et publications récentes
- **publications.html** : Liste complète de vos publications
- **projets.html** : Vos projets de recherche
- **enseignement.html** : Vos cours et encadrements
- **blog.html** : Articles de blog
- **contact.html** : Informations de contact
- **style.css** : Feuille de style (design épuré)

## 🚀 Étapes pour mettre le site en ligne

### Étape 1 : Créer un nouveau dépôt sur GitHub

1. Connectez-vous à votre compte GitHub : https://github.com
2. Cliquez sur le bouton vert **"New"** (ou le **"+"** en haut à droite > New repository)
3. Nommez votre dépôt : **`votrenom.github.io`**
   - ⚠️ Important : Remplacez "votrenom" par votre nom d'utilisateur GitHub exact
   - Exemple : si votre nom d'utilisateur est "jdupont", nommez-le `jdupont.github.io`
4. Laissez le dépôt **Public**
5. **Ne cochez PAS** "Add a README file" (nous en avons déjà un)
6. Cliquez sur **"Create repository"**

### Étape 2 : Uploader les fichiers

#### Option A : Via l'interface web GitHub (plus simple)

1. Sur la page de votre nouveau dépôt, cliquez sur **"uploading an existing file"**
2. Glissez-déposez TOUS les fichiers de ce dossier :
   - index.html
   - publications.html
   - projets.html
   - enseignement.html
   - blog.html
   - contact.html
   - style.css
   - README.md (ce fichier)
3. Ajoutez un message de commit : "Initial commit - Site web"
4. Cliquez sur **"Commit changes"**

#### Option B : Via Git en ligne de commande (si vous êtes à l'aise avec Git)

```bash
# Dans le dossier contenant vos fichiers, exécutez :
git init
git add .
git commit -m "Initial commit - Site web"
git branch -M main
git remote add origin https://github.com/VOTRENOM/votrenom.github.io.git
git push -u origin main
```

### Étape 3 : Activer GitHub Pages

1. Dans votre dépôt, allez dans **Settings** (Paramètres)
2. Dans le menu de gauche, cliquez sur **Pages**
3. Sous "Source", sélectionnez :
   - Branch : **main**
   - Folder : **/ (root)**
4. Cliquez sur **Save**
5. GitHub affichera l'URL de votre site : `https://votrenom.github.io`

⏱️ Le site sera disponible dans 1-2 minutes !

## ✏️ Personnaliser votre site

### 1. Modifier les informations personnelles

Ouvrez chaque fichier HTML et remplacez :

**Dans tous les fichiers :**
- `Votre Nom` → Votre nom complet
- `votre.email@institution.fr` → Votre email
- `[Votre institution]` → Le nom de votre université/laboratoire

**Dans index.html :**
- Ajoutez votre vraie photo de profil (voir section suivante)
- Remplacez `[Domaine 1] · [Domaine 2]` par vos domaines de recherche
- Réécrivez la section "À propos" avec votre biographie
- Ajoutez vos vraies publications récentes

**Dans publications.html :**
- Ajoutez vos publications réelles avec liens PDF/DOI
- Organisez par catégories (articles, working papers, etc.)

**Dans projets.html :**
- Décrivez vos projets de recherche en cours et terminés
- Ajoutez les financements et collaborateurs

**Dans enseignement.html :**
- Listez vos cours actuels et passés
- Ajoutez vos doctorants et encadrements

**Dans contact.html :**
- Mettez à jour toutes vos coordonnées
- Ajoutez vos liens de réseaux sociaux académiques

### 2. Ajouter votre photo de profil

1. Préparez une photo professionnelle carrée (recommandé : 400x400 pixels)
2. Nommez-la **`profile.jpg`** (ou `.png`)
3. Uploadez-la dans votre dépôt GitHub (même dossier que les fichiers HTML)
4. Votre photo apparaîtra automatiquement sur la page d'accueil

### 3. Modifier les couleurs (optionnel)

Dans le fichier `style.css`, vous pouvez changer les couleurs principales :
- Ligne 60 : `color: #0066cc;` → Couleur des liens
- Ligne 146 : `border-left: 3px solid #0066cc;` → Bordure des publications

### 4. Mettre à jour le site

Chaque fois que vous modifiez un fichier :

1. Dans GitHub, naviguez vers le fichier
2. Cliquez sur l'icône crayon (Edit)
3. Faites vos modifications
4. En bas, cliquez sur **"Commit changes"**
5. Le site se mettra à jour automatiquement en 1-2 minutes

## 📱 Fonctionnalités

✅ Design responsive (adapté mobile/tablette/ordinateur)
✅ Navigation simple et intuitive
✅ Style professionnel et épuré
✅ Structure claire pour présenter votre recherche
✅ Facile à mettre à jour (juste éditer les fichiers HTML)

## 🎨 Personnalisation avancée (optionnel)

### Ajouter Google Analytics

1. Créez un compte Google Analytics
2. Obtenez votre code de suivi
3. Ajoutez-le dans le `<head>` de chaque page HTML

### Ajouter un domaine personnalisé

Si vous avez un nom de domaine (ex: `votrenoм.com`) :

1. Dans les paramètres de votre DNS, ajoutez un CNAME pointant vers `votrenom.github.io`
2. Dans GitHub Pages Settings, ajoutez votre domaine personnalisé

### Optimiser pour les moteurs de recherche (SEO)

Dans chaque page HTML, ajoutez dans le `<head>` :

```html
<meta name="description" content="Description de votre recherche">
<meta name="keywords" content="vos, mots, clés, recherche">
<meta name="author" content="Votre Nom">
```

## ❓ FAQ

**Q : Mon site n'apparaît pas après quelques minutes ?**
R : Vérifiez que le dépôt s'appelle exactement `votrenom.github.io` et que GitHub Pages est activé.

**Q : Puis-je utiliser un nom de dépôt différent ?**
R : Oui, mais l'URL sera `votrenom.github.io/nomdudepot`. Pour avoir `votrenom.github.io` directement, le dépôt doit avoir ce nom exact.

**Q : Comment ajouter des PDF de mes publications ?**
R : Uploadez les fichiers PDF dans votre dépôt GitHub, puis créez des liens : `<a href="article.pdf">PDF</a>`

**Q : Puis-je ajouter une section supplémentaire ?**
R : Oui ! Créez un nouveau fichier HTML (ex: `media.html`) en copiant la structure d'une page existante.

**Q : Le site est-il vraiment gratuit ?**
R : Oui, 100% gratuit avec GitHub Pages, sans limites de bande passante.

## 🆘 Besoin d'aide ?

- Documentation GitHub Pages : https://docs.github.com/pages
- Pour des questions HTML/CSS : https://www.w3schools.com
- Forum Stack Overflow : https://stackoverflow.com

## 📝 Checklist avant publication

- [ ] J'ai remplacé tous les textes d'exemple par mes informations
- [ ] J'ai ajouté ma photo de profil
- [ ] J'ai mis à jour mes publications
- [ ] J'ai vérifié tous les liens
- [ ] J'ai testé le site sur mobile
- [ ] J'ai partagé l'URL avec des collègues pour feedback

---

**Félicitations ! Votre site web académique est maintenant en ligne ! 🎉**

N'oubliez pas de mettre à jour régulièrement vos publications et projets.
