# MétrOHNome : publier et installer l'application

Ce dossier est la version finale (celle de tes captures d'écran) : métronome à balancier, accordeur par instrument, logo OHN.

## 1. Publier sur GitHub Pages (adresse en .github.io, gratuite)
1. Crée un compte gratuit sur github.com, puis un dépôt **public** (« New repository »), par exemple `metrohnome`.
2. « Add file » > « Upload files » : glisse **tous les fichiers et le dossier `screenshots`** de ce dossier (index.html, style.css, manifest.webmanifest, sw.js, les icônes png, screenshots). « Commit changes ».
3. « Settings » > « Pages » > Branch `main`, dossier `/ (root)` > « Save ».
4. Après 1 à 2 minutes : `https://ton-compte.github.io/metrohnome/`.

## 2. Installer sur le téléphone
- Android (Chrome) : bandeau « Installer », ou menu ⋮ > « Installer l'application ».
- iPhone (Safari) : Partager > « Sur l'écran d'accueil ».
Le site doit être en https (c'est le cas sur github.io) : sinon le micro est refusé.

## 3. Avoir l'adresse MetrOHNome.io (nom de domaine à toi)
Le nom `metrohnome.io` n'existe pas encore pour toi : il faut l'acheter (environ 40 à 60 € par an) chez un registraire (OVH, Gandi, Namecheap…), s'il est libre.
1. Dans « Settings » > « Pages » > « Custom domain », saisis `metrohnome.io`. GitHub crée alors lui-même le fichier CNAME.
   (Le fichier `CNAME-optionnel.txt` de ce dossier contient ce nom : ne le renomme en `CNAME` et ne l'envoie qu'une fois le domaine acheté, sinon le site devient inaccessible.)
2. Chez le registraire, ajoute ces enregistrements DNS :
   - quatre enregistrements A pour `@` : 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - un enregistrement CNAME pour `www` vers `ton-compte.github.io`
3. Attends la propagation (quelques minutes à quelques heures), puis coche « Enforce HTTPS ».

## 4. Mettre à jour
Remplace les fichiers dans le dépôt. Les téléphones récupèrent la nouvelle version à la deuxième ouverture.
