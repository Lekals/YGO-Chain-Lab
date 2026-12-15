# YGO Chain Lab — Prototype V1

Prototype web autonome pour préparer et suivre des interactions Yu-Gi-Oh! TCG.

## Lancer
Ouvrir `index.html` dans un navigateur. Aucun build ni dépendance n'est requis.

## Déploiement Vercel
Importer le dépôt, preset **Other**, racine `./`, aucune commande de build.

## Fonctions V1
- Terrain des deux joueurs : 5 zones Monstre, 5 zones Magie/Piège et Zone Terrain.
- Main, Cimetière, bannissement, Extra Deck et points de vie.
- Recherche via API communautaire YGOPRODeck et ajout manuel.
- Construction CL1 → CLn avec joueur, effet, coût et cible en notes.
- Résolution manuelle dans l'ordre inverse CLn → CL1.
- Déplacement manuel des cartes, journal et annulation.

## Limites
Ce prototype est un assistant de simulation, pas un moteur de règles complet. Il ne valide pas automatiquement la légalité des activations, fenêtres de réponse, coûts, conditions, cibles, effets continus ou rulings complexes. Vérifie les règles et textes TCG manuellement. Les recherches nécessitent internet. L'état du duel n'est pas encore sauvegardé entre les sessions.

## Suite
Sauvegarde locale, sélection de cartes depuis le terrain, automatisation progressive des coûts et effets, scénarios de test, puis base de rulings.
