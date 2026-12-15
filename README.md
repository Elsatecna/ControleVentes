# Contrôle de dossier de vente – prototype de démonstration

Prototype Atecna : une page web qui contrôle les pièces d'un dossier de vente de maison (présence, validité, cohérence) et prépare le mail de relance, à l'aide de Claude.

## Utilisation

1. Ouvrir la page publiée (GitHub Pages).
2. Cliquer sur « Préférences » (en haut à droite) et y renseigner une clé API Anthropic. Elle peut être mémorisée dans le navigateur et n'est envoyée qu'à l'API d'Anthropic.
3. Renseigner le dossier (type de bien, adresse, dates du compromis et de l'acte).
4. Déposer les pièces en PDF, puis cliquer sur « Contrôler le dossier ».

## Mode démonstration

Avec les 12 pièces du dossier fictif de démonstration (reconnues à leur taille), la page affiche le résultat enregistré d'une analyse réelle de Claude, sans clé API ni appel au réseau. Avec d'autres pièces, l'analyse réelle se lance si une clé est renseignée dans les Préférences.

## Limites du prototype

- Uniquement des PDF contenant du texte : les documents scannés ne sont pas lus.
- Check-list et consignes en version proto, à valider par l'étude avant tout usage réel.
- À utiliser uniquement avec des dossiers fictifs ou anonymisés.
- Ne jamais écrire de clé API dans le code de ce dépôt.

## Contenu

- `index.html` : la page complète. La check-list et les consignes de l'assistant y sont intégrées.
