# Publication App Store + TestFlight — étapes

Build : `app.voxa.interview`, team `BPVF8J7WLH`, version `1.0.0`.

## 1. App Store Connect (à faire dans le navigateur)

1. **Apps → + → New App** : plateformes iOS, Nom « Voxa », langue principale Français,
   Bundle ID `app.voxa.interview`, SKU libre (ex. `voxa-1.0`), accès complet.
2. **Prix et disponibilité** : gratuit, disponibilité dans tous les pays (ou sélection).
3. **Informations sur l’app** : catégorie « Productivité » (secondaire : « Utilitaires »),
   URL d’assistance : page publique du dépôt GitHub, âge : questionnaire ci-dessous.
4. **Confidentialité (nutrition label)** : « Data Not Collected » (aucune donnée collectée,
   voir `docs/privacy.html`). URL de la politique : page GitHub Pages du dépôt
   (activer GitHub Pages depuis le dossier `/docs` sur la branche par défaut,
   puis URL `https://gwidmer2002.github.io/voxa/privacy.html`).
5. **Âge** : répondre « Non » à toutes les questions sensibles (violence, sexe,
   jeux d’argent, réseaux sociaux, etc.) → 4+.
6. **Contenu** : description/sous-titre/mots-clés/promotionnel depuis `docs/appstore/*.txt`,
   nouveautés depuis `whats-new.txt`, notes de relecture depuis `REVIEW-NOTES.md`.
7. **Captures d’écran** : jeu 6,9" (1290×2796) — accueil, entretien démo, texte brut, réglages.
8. **Clé API (pour les envois en ligne de commande)** : Users and Access → Integrations →
   App Store Connect API → créer une clé (rôle App Manager), noter Key ID + Issuer ID,
   télécharger le fichier `.p8` une seule fois (à conserver hors dépôt).

## 2. Envoi du build

- Le build est produit en Release signée distribution, packagé en `.ipa`, validé puis
  envoyé avec `altool --upload-package` (clé API ci-dessus) ou via l’app Transporter.
- Dans App Store Connect, le build apparaît dans TestFlight après traitement (≈10–30 min)
  avec un e-mail de confirmation.

## 3. TestFlight (lien public)

1. Onglet **Testflight** → sélectionner le build → **External Testing** → créer un groupe.
2. Fournir les informations de relecture bêta (mêmes notes que `REVIEW-NOTES.md`,
   pas de compte de test nécessaire) → soumettre à la **Beta App Review**.
3. Après validation bêta : activer **Public Link** dans le groupe (nombre de testeurs
   au choix, jusqu’à 10 000). Le lien est alors librement partageable.

## 4. App Store

1. Dans la fiche de l’app, ajouter le même build (section Build de la version 1.0).
2. Vérifier prix gratuit, disponibilité, captures 6,9", classification 4+.
3. **Add for Review / Soumettre** ; suivi dans App Store Connect (email en cas de rejet,
   motifs et corrections dans le rapport de relecture).
