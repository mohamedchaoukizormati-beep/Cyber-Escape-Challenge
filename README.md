# 🛡️ TerraPulse — Cyber Escape Challenge

> **Nuit de l'Info** · Défi *Cyber Escape Challenge* · Hub **SupNum** (Institut Supérieur du Numérique)

**TerraPulse** est un observatoire fictif du climat et de la résilience énergétique. Une cyberattaque vient de frapper son infrastructure : à vous d'intervenir depuis le **SOC (Security Operations Center)** pour résoudre des énigmes de cybersécurité et rétablir les systèmes avant la fin du compte à rebours.

Le projet est une application web **100 % front-end**, contenue dans un seul fichier HTML, dans laquelle le *Cyber Escape Challenge* est intégré comme une section à part entière de l'application principale.

---

## 🎮 Le jeu en bref

- ⏱️ **4 min 30** pour sécuriser l'infrastructure
- 🛡️ **3 boucliers** d'intégrité du pare-feu : chaque mauvaise réponse en détruit un
- 🔐 **3 énigmes** par mission, à résoudre en cliquant sur les baies serveurs de la salle de contrôle 2D
- 💡 **2 indices progressifs** par énigme
- 🔄 **3 scénarios** rejouables, tirés l'un après l'autre via le bouton *Nouveau Défi*

### Les scénarios

| Scénario | Thème | Catégories d'énigmes |
|---|---|---|
| **A — Opération Barrage Hydro-Nord** | Énergie hydraulique | Web security · Analyse réseau (PCAP) · Cryptographie (César) |
| **B — Alerte Orbitale Satellite Solis-9** | Satellite climatique | Forensics (logs & hexadécimal) · Reverse engineering · Cryptographie (XOR) |
| **C — Sabotage du Parc Éolien Offshore** | Éolien offshore | Web security (JWT) · Analyse réseau (DNS) · Reverse engineering & logique |

### Outils intégrés

Chaque énigme s'accompagne d'outils interactifs pour analyser les indices : décodeur Base64, convertisseur Hex → ASCII, déchiffrement César avec curseur, décodeur XOR, testeur de logique de PIN, inspecteur de paquets réseau.

---

## 🔗 Lien avec l'application principale

Le défi n'est pas isolé : il est **connecté en temps réel** au tableau de bord TerraPulse.

- L'onglet **Tableau de Bord & Réseau** affiche l'état des sous-systèmes (capteurs, passerelle API, télémétrie réseau, contrôleur central) et une alerte d'intrusion.
- Chaque énigme résolue dans l'onglet **Cyber Escape Challenge** rétablit **en direct** un sous-système sur le tableau de bord.
- Une fois les 3 énigmes résolues, l'infrastructure est entièrement restaurée.

---

## ✨ Fonctionnalités techniques

- **Salle de contrôle en 2D** dessinée sur `<canvas>` (60 FPS) : baies serveurs interactives, paquets de données animés, drone de sécurité autonome, particules de célébration
- **Journal SOC** en direct qui retrace les actions du joueur
- **Effets sonores** générés avec la **Web Audio API** (aucun fichier audio externe), avec bouton pour couper le son
- **Notifications (toasts)**, animations et interface « cyber » en mode sombre
- **Responsive** : utilisable sur ordinateur et sur mobile
- Écrans de **victoire** et de **défaite** (temps écoulé ou pare-feu à 0)

---

## 🧰 Technologies

- HTML5 / CSS3 / JavaScript (vanilla, sans framework ni build)
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- Canvas 2D API
- Web Audio API
- Polices Google Fonts : *Inter*, *Space Grotesk*, *JetBrains Mono*

---

## 🚀 Lancer le projet

Aucune installation nécessaire.

```bash
# 1. Cloner le dépôt
git clone <URL-DU-DÉPÔT>
cd <NOM-DU-DÉPÔT>

# 2. Ouvrir le fichier dans un navigateur
open Cyber_Escape_Challenge.html      # macOS
xdg-open Cyber_Escape_Challenge.html  # Linux
start Cyber_Escape_Challenge.html     # Windows
```

Vous pouvez aussi simplement double-cliquer sur `Cyber_Escape_Challenge.html`.

> ⚠️ Une **connexion Internet** est requise pour charger Tailwind CSS et les polices depuis leurs CDN.

### Déploiement sur GitHub Pages (optionnel)

1. Renommer `Cyber_Escape_Challenge.html` en `index.html`
2. Dans **Settings → Pages**, choisir la branche `main` et le dossier `/ (root)`
3. Le jeu sera accessible à l'adresse `https://<utilisateur>.github.io/<dépôt>/`

---

## 🕹️ Comment jouer

1. Ouvrez l'onglet **Cyber Escape Challenge**.
2. Lisez le briefing de la mission.
3. Cliquez sur une baie serveur marquée **[!] PIRATÉ** pour ouvrir son énigme.
4. Utilisez les outils intégrés (et les indices si besoin) pour trouver la réponse.
5. Validez : une bonne réponse sécurise la baie, une mauvaise coûte un bouclier.
6. Sécurisez les 3 baies avant la fin du temps pour gagner !

---

## 📁 Structure du projet

```
.
├── Cyber_Escape_Challenge.html   # Application complète (HTML + CSS + JS)
└── README.md
```

---

## 👥 Équipe

Projet réalisé dans le cadre de la **Nuit de l'Info** — hub **SupNum**.

- _Nom 1_
- _Nom 2_
- _Nom 3_

---

## 📄 Licence

Projet réalisé à des fins pédagogiques et de démonstration. Ajoutez ici la licence de votre choix (ex. MIT).
