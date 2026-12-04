# ManHunt — Cache-Cache GPS Grandeur Nature

**ManHunt** est une application mobile multijoueur temps réel basée sur la géolocalisation GPS, conçue pour organiser des parties de cache-cache géantes en extérieur.

<p align="center">
  <img src="./frontend/assets/logo.svg" width="160" alt="Logo ManHunt" />
</p>

---

## 📲 Téléchargements & Installation

### 📱 Android & iPhone via QR Code Permanent (Expo Go — Gratuit, sans PC allumé)
Le même **QR Code permanent** fonctionne à la fois sur **Android** et **iPhone (iOS)** grâce à Expo EAS Update :

1. **Installez l'application gratuite Expo Go** sur votre téléphone :
   - **Android :** sur le [Google Play Store](https://play.google.com/store/apps/details?id=host.exp.exponent)
   - **iPhone (iOS) :** sur l'[App Store](https://apps.apple.com/app/expo-go/id982107779)
2. **Ouvrez le lien permanent Expo** pour afficher le QR Code :
   - **Page Expo (avec QR Code) :** https://expo.dev/accounts/xenon99o9/projects/manhunt/updates/c0f635a7-1deb-44f8-9938-4d4c0bfbe104
   - **Lien direct Expo Go :** https://expo.dev/preview/update?message=ManHunt%20v2.1.0&updateRuntimeVersion=exposdk%3A50.0.0&createdAt=2026-12-04T16%3A08%3A37.812Z&slug=exp&projectId=ce0eb4f8-3030-43ac-8f1a-b558e7d781a6&group=c0f635a7-1deb-44f8-9938-4d4c0bfbe104
3. **Scannez le QR Code :**
   - **Sur Android :** ouvrez l'app **Expo Go** et appuyez sur **« Scan QR Code »**.
   - **Sur iPhone :** ouvrez l'app **Appareil photo** de l'iPhone, visez le QR Code et appuyez sur **« Ouvrir dans Expo Go »**.
4. **Permissions GPS :** acceptez la géolocalisation lorsque l'application vous le demande.

> ⚠️ **Note sur Expo Go & SDK :** Le projet utilise **Expo SDK 50**. Si la version d'Expo Go installée sur votre téléphone est plus récente et refuse le SDK 50, utilisez l'APK autonome sur Android (ci-dessous) ou lancez en local avec `npx expo start --tunnel`.

---

### 🤖 Android (APK Autonome — sans Expo Go)
1. Rendez-vous sur la page **[GitHub Releases](../../releases)** et téléchargez le fichier `.apk` de la dernière version (ou depuis le build EAS associé).
2. Ouvrez le fichier sur votre téléphone Android et autorisez l'installation d'applications issues de sources inconnues dans les paramètres de votre navigateur/gestionnaire de fichiers.
3. Accordez les permissions de géolocalisation (**Toujours autoriser**) pour que le suivi GPS fonctionne écran verrouillé.

---

### 💻 Option Locale (Serveur de développement)
Si vous souhaitez lancer l'application en local depuis le code source :
```bash
cd frontend
npm install
npx expo start --tunnel
```
*(Astuce : si votre téléphone et votre ordinateur sont sur le **même réseau Wi-Fi**, vous pouvez simplement lancer `npx expo start` sans `--tunnel`.)*

---

## 🛠️ Générer les exécutables (Build Expo EAS)

Si vous souhaitez builder vous-même le fichier `.apk` pour Android (ou `.ipa` pour iOS avec un compte Apple Developer) :

```bash
# 1. Se positionner dans le dossier frontend
cd frontend

# 2. Builder l'APK Android (Distribution directe)
npx eas-cli build --platform android --profile preview

# 3. Builder l'IPA iOS (nécessite un compte Apple Developer Program actif)
npx eas-cli build --platform ios --profile preview
```

---

## 📋 Règles du Jeu & Modes

1. **Rejoindre une partie :** Un hôte crée une Room et partage le code d'accès unique à 6 lettres (ex: `AMONGU`).
2. **Modes de jeu :**
   - **Mode Timer (Classique) :** Les Chassés doivent survivre jusqu'à la fin du chrono global. Un Chassé capturé passe en mode Spectateur.
   - **Mode Infecté :** Tout Chassé capturé devient Chasseur à son tour jusqu'à ce qu'il n'y ait plus aucun survivant.
3. **Attribution des rôles :** Aléatoire, définie par l'Hôte ou Libre.
4. **Chrono d'avance (Head Start) :** Au lancement, les Chassés disposent d'un temps d'avance paramétrable avant le 1er ping GPS.
5. **Révélation périodique (Pings GPS) :** À intervalle régulier (configurable, avec option de **flou GPS**, **alerte de proximité** et **Sprint Final**), le serveur capture un snapshot des positions des joueurs et le diffuse sur la carte **OpenStreetMap**.
6. **Prise de Risque :** Un Chassé peut activer une Prise de Risque (révèle sa position exacte immédiatement) pour gagner un bonus de points s'il survit pendant la durée configurée.
7. **Suivi GPS en arrière-plan :** L'application transmet la position même lorsque l'écran est verrouillé (`expo-location` + `TaskManager`).

---

## 🏗️ Architecture Technique

- **Backend (Python 3.11 / FastAPI v3.2.0) :**
  - **Stockage 100% RAM :** Aucune base de données. Toutes les rooms, scores et positions sont stockés en mémoire vive avec nettoyage automatique des rooms vides.
  - **Communication temps réel :** WebSockets natifs (`/ws/{room_code}/{player_id}/{role}`) avec pings de maintien, délai de grâce de 5 min en cas de micro-coupure et fallback HTTP (`/api/rooms/{room_code}/location`).
  - **Boucle de jeu asynchrone (`asyncio`) :** Tick toutes les secondes pour gérer les phases (`HEAD_START`, `HUNTING`), les pings GPS, les alertes de proximité et les scores.
- **Frontend (React Native / Expo SDK 50 / TypeScript) :**
  - **Cartographie :** Moteur slippy map **OpenStreetMap** (`MapViewComponent.tsx`).
  - **GPS Arrière-plan :** `expo-location` et `expo-task-manager` configurés pour fonctionner écran verrouillé.

---

## 🚀 Démarrage Rapide en Local

### 1. Démarrer le Backend FastAPI

```bash
cd backend

# Créer et activer l'environnement virtuel (optionnel)
python3 -m venv venv
source venv/bin/activate  # Sur Windows: venv\Scripts\activate

# Installer les dépendances
pip install -r requirements.txt

# Lancer le serveur uvicorn
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```
*(Le backend sera accessible sur `http://localhost:8000` et les WebSockets sur `ws://localhost:8000/ws/...`)*

### 2. Démarrer le Frontend Expo

```bash
cd frontend

# Installer les dépendances Node.js
npm install

# Lancer Expo Dev Server (avec QR Code)
npx expo start --tunnel
```
*Scannez le QR Code affiché dans le terminal avec l'application Expo Go (Android) ou l'Appareil photo (iPhone → Expo Go).*

---

## 🌐 Guide de Déploiement Backend

### Option A : Déploiement Gratuit sur Render.com

1. Créez un **Web Service** sur Render.com et connectez votre dépôt GitHub `ManHunt`.
2. Sélectionnez le Runtime **Docker** (détecte automatiquement `backend/Dockerfile`).
3. Dans l'application mobile Expo, renseignez l'URL générée par Render (ex: `https://votre-app.onrender.com`).

### Option B : Déploiement sur Serveur Loué (VPS / GCP / Hetzner / OVH)

```bash
# 1. Installer Docker sur le serveur Linux
sudo apt update && sudo apt install -y docker.io git
sudo systemctl start docker && sudo systemctl enable docker

# 2. Cloner et builder le conteneur
git clone https://github.com/Xenon99o9/ManHunt.git
cd ManHunt/backend
docker build -t manhunt-backend .

# 3. Exécuter en arrière-plan
docker run -d --name manhunt-server -p 8000:8000 --restart always manhunt-backend
```

---

## 📂 Structure du Projet

```text
manHunt/
├── README.md                  # Documentation du projet et guides d'installation
├── .gitignore                 # Exclusion des fichiers temporaires/sensibles
├── backend/
│   ├── Dockerfile             # Configuration Docker pour déploiement
│   ├── requirements.txt       # Dépendances Python (FastAPI, Uvicorn, WebSockets)
│   └── app/
│       └── main.py            # API FastAPI, WebSockets & Boucle de jeu temps réel
└── frontend/
    ├── app.json               # Config Expo & Permissions GPS arrière-plan
    ├── eas.json               # Profils de build Expo EAS
    ├── package.json
    ├── App.tsx                # Entrée principale React Native
    └── src/
        ├── components/        # MapViewComponent (OSM), TimerDisplay, DurationInput
        ├── context/           # GameContext (Gestion d'état et WS)
        ├── screens/           # LobbyScreen et GameScreen
        ├── services/          # WebSocket & Background Location (TaskManager)
        └── types/             # Types TypeScript (Room, Player, WSMessage)
```
