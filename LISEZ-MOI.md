# Kalima – application Android

## Obtenir l'APK (sans rien installer)
1. Crée un compte gratuit sur github.com.
2. Clique sur « + » puis « New repository », nomme-le `kalima`, puis « Create repository ».
3. Clique sur « uploading an existing file », puis glisse TOUT le contenu de ce dossier
   (y compris le dossier `.github`). Clique sur « Commit changes ».
4. Ouvre l'onglet « Actions » : la construction démarre toute seule (environ 5 minutes).
5. Quand le rond devient vert, clique dessus, puis télécharge « Kalima-APK » en bas de la page.
6. Dézippe et copie `Kalima.apk` sur ton téléphone, puis ouvre-le
   (autorise « Installer des applications inconnues »).

## Autre méthode : Android Studio
`npm install` → `npx cap add android` → `npx @capacitor/assets generate --android` → `npx cap sync android` → `npx cap open android` → Build > Build APK.

## Modifier l'application
Tout est dans `www/index.html` (histoires, dictionnaire, couleurs).
