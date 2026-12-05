# lrtfinance · le patrimoine du foyer, clair et joli

lrtfinance est une petite application web pour suivre le patrimoine d'un foyer : comptes et livrets,
assurance vie, bourse, crypto, immobilier et crédits, budget du mois, virements à faire (avec votre
règle de partage, par exemple 30 % / 70 %), analyse de la diversification (familles, pays, secteurs)
et projections.

**Essayer :** ouvrez le lien de la page (GitHub Pages), puis touchez « Découvrir avec un exemple » :
une visite guidée de 2 minutes présente chaque onglet. Sur téléphone, ajoutez la page à l'écran
d'accueil pour l'utiliser comme une application.

## Vos données
- Tout reste **dans votre navigateur, sur votre appareil**. Seul le bouton « Mettre à jour les cours » interroge
  Yahoo Bourse (via un relais public) et CoinGecko : il n'envoie que les codes ISIN / symboles, jamais vos montants.
- Les données enregistrées avec l'ancienne version (Bloom) sont reprises automatiquement.
- Pour changer d'appareil ou garder une copie : Réglages › Exporter, puis Importer sur l'autre appareil.
- lrtfinance ne donne pas de conseil en investissement : les analyses et projections reposent sur vos
  chiffres et vos hypothèses. Les répartitions géographiques et sectorielles des ETF sont des ordres de grandeur.

## Tests (pour les développeurs)
- `node --test tests/logic.test.js` : le moteur de calcul (prêts, budget, virements, cours…).
- `node tests/e2e.js && node tests/e2e-flows.js` : parcours complets dans Chrome (Playwright).

## Retours
Une idée, un bug ? Ouvrez une « issue » sur ce dépôt ou écrivez à la personne qui vous a partagé le lien.
