<div align="center">
  <img src="assets/briefly.png" alt="Icône de Briefly" width="100">
  <h1>Briefly</h1>
  <p><strong>Vos sources. L’essentiel.</strong></p>
  <p>Un lecteur d’actualités mobile avec résumés IA sur l’appareil ou en ligne, conçu pour les téléphones et les tablettes.</p>
  <p><strong>Bêta Android</strong> · React Native · Expo · TypeScript · Gemini Nano</p>
  <p>
    <a href="https://briefly.andrea-beyer.fr/">Site officiel</a> ·
    <a href="https://github.com/AndreaBeyer/briefly-website/releases">Télécharger la bêta</a> ·
    <a href="README.md">🇬🇧 English</a>
  </p>
</div>

---

## Le projet

Briefly réunit Google News, Feedly, Inoreader et YouTube dans un même environnement de lecture. L'idée : retrouver ses sources habituelles, lire à son rythme et résumer les contenus de son choix, sans créer un compte supplémentaire.

| Fonctionnalité | Ce qu'elle apporte |
| --- | --- |
| Lecteur unifié | Navigateurs intégrés, navigation, sessions des fournisseurs et partage de liens. |
| IA locale | Gemini Nano résume le texte des articles sur les appareils Android compatibles, sans clé API. |
| IA en ligne | Gemini API facultative avec une clé personnelle. Bascule pendant un résumé local trop long après confirmation explicite, sans changer le moteur préféré. |
| Bibliothèque personnelle | Favoris, texte capturé et résumés conservés sur l'appareil. |
| Vidéos | Lecture YouTube, SponsorBlock et DeArrow optionnels ; résumés lorsqu’une transcription accessible est disponible. |
| Accessibilité et design | Thèmes clair, sombre et système, 16 langues, interface adaptée aux téléphones et tablettes. |

## Architecture technique

- **Mobile :** React Native, Expo SDK 58, TypeScript et Expo Router.
- **Intégration native :** pont WebView Android, Gemini Nano embarqué via Expo AI, maintien natif de l'écran allumé pendant les générations locales longues.
- **Données :** SQLite pour les paramètres et favoris locaux ; SecureStore pour la clé Gemini facultative.
- **Fiabilité :** consentement explicite avant transmission en ligne, annulation de la génération locale, gestion du relais pour empêcher une réponse tardive d'écraser celle du moteur choisi.
- **Qualité :** 39 tests automatisés couvrant notamment les bascules local/en ligne, les langues, les filtres et les fonctions YouTube ; vérification TypeScript, lint (aucune erreur) et compilation Android signée. Validation manuelle sur Galaxy Z Fold7.

L'application ne nécessite aucun serveur Briefly. Les fournisseurs de contenus et les services d'IA en ligne conservent leurs propres disponibilités, comptes, conditions et limites.

## Essayer la bêta Android

1. Ouvrez [la dernière préversion](https://github.com/AndreaBeyer/briefly-website/releases).
2. Téléchargez l'APK Android signé (ARM64 et x86-64, Android 8.0+).
3. Ouvrez-le sur votre appareil. Android peut demander d'autoriser l'installation depuis l'application utilisée pour le téléchargement.
4. Choisissez le moteur de résumé dans les paramètres. Gemini Nano nécessite un appareil compatible ; les résumés en ligne nécessitent une clé API Gemini personnelle et l'acceptation des conditions applicables.

Il s'agit d'une **préversion**, non distribuée sur Google Play. Ne l'installez que si vous souhaitez tester l'application. La mise à jour d'une installation existante n'est possible que si le certificat de signature correspond.

## À propos de ce dépôt

Ce dépôt public contient le site de présentation de Briefly, sa documentation et les APK de bêta. Le code source mobile reste privé. L'APK est distribué pour évaluation ; les archives de sources générées par GitHub contiennent uniquement le site, pas l'application mobile.

Projet personnel de développement mobile réalisé par [Andréa Beyer](https://andrea-beyer.fr/). Les retours sont les bienvenus.

[Politique de confidentialité](https://briefly.andrea-beyer.fr/privacy-policy.html) · [Conditions d'utilisation](https://briefly.andrea-beyer.fr/terms.html)
