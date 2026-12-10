# Comptes & Chips

Application **100 % locale et chiffrée** derrière une façade « Atelier Déco » :
l'app s'ouvre sur une fausse app de décoration. **Tapez 5 fois sur le logo 🛋️ (en moins
de 3 secondes)** pour faire apparaître l'écran de verrouillage, puis déverrouillez avec
**Face ID** ou votre code. Thème clair ou sombre au choix (bouton ☀️/🌙). Interface
« liquid glass » translucide façon app native iOS.
- 💸 ce que **je dois** (dettes),
- 💰 ce qu'**on me doit** (créances),
- 🎰 le nombre de **chips restants** (avec historique des mouvements).
- 💶 les **remboursements** : par personne, combien j'ai rendu et combien on m'a rendu (partiel ou total).
- 🧮 un onglet **Calc** : calculatrice simple (＋ − × ÷, %, ±), sans historique.
- 💳 les **dettes et créances acceptent plusieurs devises** (€, chips, soda…) : chaque
  entrée a sa devise, les remboursements se déduisent dans cette devise et les totaux
  sont affichés par devise (ex. « 680,00 € · 15 chips »).
- ➕ les mouvements de chips acceptent **plusieurs devises en une fois** (ex. +20 chips
  et +15 soda en un seul enregistrement), créées à l'infini.
- 📊 un onglet **Bilan** : graphique des 6 derniers mois (récupérés / écoulés), argent reçu ce mois-ci,
  et calculateur de **bénéfice réel** (prix d'acquisition, prix de revente, % de frais à déduire).
- 🔓 **Face ID / Touch ID** (optionnel) : dans Réglages, « Activer Face ID » crée une clé
  d'accès protégée par la biométrie ; un bouton « Déverrouiller avec Face ID » apparaît
  alors sur l'écran de verrouillage. Le code reste toujours la solution de secours.
  Requis : iOS 18+, Safari ou l'app installée, iCloud Keychain activé.
- ✏️ les **devises sont multiples** : chaque mouvement porte une personne et une devise
  (jetons, tickets…). Soldes par personne et par devise, filtre par personne, et un
  filtre de devise dans le Bilan. Le nom par défaut reste modifiable dans Réglages.

Aucune donnée ne quitte l'appareil : tout est chiffré en **AES-256-GCM** avec une clé
dérivée de votre code (PBKDF2, 310 000 itérations) et stockée dans le navigateur.
Le code n'est jamais enregistré — seul son dérivé de vérification l'est. Impossible
d'ouvrir l'app sans le code, et elle se verrouille automatiquement dès qu'on la quitte.

## Installation sur iPhone / iPad

1. Ouvrez l'URL de l'app (GitHub Pages) dans **Safari**.
2. Appuyez sur le bouton **Partager** (carré avec flèche) → **Sur l'écran d'accueil** → **Ajouter**.
3. Lancez l'app depuis l'icône : elle s'ouvre en plein écran, sans barre Safari, et
   **fonctionne hors ligne** (service worker de cache inclus).
4. Au premier lancement, définissez votre code (4 caractères minimum).

## Utilisation

- **Je dois / On me doit** : bouton **+** pour ajouter une entrée (nom, montant, note).
  Le bouton **💶** enregistre un remboursement partiel (« j'ai rendu » / « on m'a rendu »),
  **✓** marque la dette comme entièrement réglée, **🗑** supprime.
  Un résumé **Par personne** affiche pour chaque nom le total rendu/reçu et ce qui reste.
- **Chips** : bouton **+** pour ajouter (＋) ou retirer (−) : choisissez la **personne** et la
  **devise**, avec note et montant d'argent encaissé/dépensé (optionnel). La carte
  « Par personne et devise » résume tous les soldes, et un filtre affiche une seule personne.
- **Bilan** : statistiques du mois, graphique sur 6 mois et calculateur de bénéfice réel
  (recette − coût − pourcentage de frais). Les paramètres du calcul sont mémorisés.
- **Réglages** : changer le code, exporter/importer une sauvegarde chiffrée
  (presse-papiers), tout effacer.

## Fichiers

- `index.html` — l'application complète (UI + chiffrement).
- `sw.js` — cache hors ligne (service worker).
- `icon.png` — icône de l'écran d'accueil.

## Limites connues

- Les données vivent dans le stockage du navigateur de l'appareil (par appareil).
  Utilisez **Exporter / Importer** pour transférer entre iPhone et iPad.
- Si vous oubliez le code, les données sont irrécupérables (c'est le but du chiffrement).
- Le chiffrement exige un contexte sécurisé (HTTPS) : servez l'app via GitHub Pages
  ou tout serveur HTTPS local ; `file://` ne permet pas d'utiliser WebCrypto.
