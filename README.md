# Comptes & Chips

Application **100 % locale et chiffrée** pour suivre :
- 💸 ce que **je dois** (dettes),
- 💰 ce qu'**on me doit** (créances),
- 🎰 le nombre de **chips restants** (avec historique des mouvements).
- 💶 les **remboursements** : par personne, combien j'ai rendu et combien on m'a rendu (partiel ou total).
- 📊 un onglet **Bilan** : graphique des 6 derniers mois (récupérés / écoulés), argent reçu ce mois-ci,
  et calculateur de **bénéfice réel** (prix d'acquisition, prix de revente, % de frais à déduire).
- ✏️ le mot « chips » est **renommable** dans Réglages (jetons, cartes, etc.).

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
- **Chips** : bouton **+** pour ajouter (＋) ou retirer (−) des chips, avec note et montant
  d'argent encaissé/dépensé (optionnel). Le solde après chaque mouvement est affiché.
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
