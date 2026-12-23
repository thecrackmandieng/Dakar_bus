# Dakar Bus : API

API de suivi de bus en temps réel : position GPS et comptage des passagers, à partir d'un module ESP32 relié par port série.

## Fonctionnement

1. L'ESP32 envoie la position GPS et les passages détectés par deux capteurs à l'entrée du bus.
2. Le serveur lit le port série et enregistre les positions fiables dans PostgreSQL.
3. Les clients reçoivent la télémétrie en direct par Server-Sent Events, sur `/api/realtime/stream`.

## Fonctionnalités

- Gestion des bus, lignes, stations, trajets, utilisateurs et rôles
- Affectation d'un module GPS à un bus
- Comptage des passagers et remise à zéro du compteur
- Alertes, dont une vue des surcharges
- Code de connexion à usage unique par e-mail (SMTP) ou SMS (Twilio)

## Technique

Node.js, Express, PostgreSQL, SerialPort, Nodemailer

## Lancer le projet

Prérequis : Node.js et une base PostgreSQL contenant déjà le schéma principal. La migration fournie ajoute seulement la table `modules_gps`.

```bash
npm ci
cp .env.example .env   # puis renseigner les valeurs
npm run migrate
npm run dev
```

L'état du service est disponible sur http://localhost:3000/api/health.

## Limites connues

- Les routes ne vérifient pas encore l'identité de l'appelant : ne pas exposer l'API publiquement en l'état.
- Les codes à usage unique sont gardés en mémoire et perdus au redémarrage.
