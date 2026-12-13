# Qui s'est mis 9 ?

Jeu de soirée entre amis, façon Kahoot, où tout le monde joue.

1. Chacun remplit un formulaire sur son téléphone et se note en secret (intelligence 1 à 10, humour, charme, temps pour se préparer, nombre d'onglets ouverts…).
2. Le jeu fabrique des questions à partir de ces réponses : « Qui s'est mis 9/10 en intelligence ? », « Qui est le plus susceptible de s'endormir ? », etc., avec 4 propositions.
3. Chacun répond sur son téléphone. La réponse est révélée, les points s'accumulent (bonus de vitesse), et la partie se termine par un bulletin noté sur 20.

## Écran TV

Le bouton « Écran TV » transforme un appareil (ordinateur, tablette) en écran de projection : questions en grand, QR code pour rejoindre, classement. Espace = étape suivante, F = plein écran, Échap = quitter, D = diagnostic.

## Jouer depuis GitHub Pages (sans compte pour les joueurs)

Les joueurs n'ont rien à installer ni aucun compte à créer : ils scannent le QR code et jouent dans leur navigateur.

1. **Base Firebase** (gratuite) : console.firebase.google.com, créer un projet, puis *Realtime Database*, créer la base (région Belgique), onglet *Règles* :
   ```json
   {"rules": {"qsm9": {".read": true, ".write": true}}}
   ```
2. **GitHub Pages** : Settings, Pages, branche `main`, dossier `/ (root)`. Le site est alors sur `https://rroffi.github.io/jeu/`.
3. **Adresse de la base** : la mettre dans la constante `WEB_DB` en haut du script de `index.html`, ou l'ajouter à l'adresse de la page avec `?db=https://xxxx.firebasedatabase.app`.
4. **Organisateur** : ouvrir `https://rroffi.github.io/jeu/#maitre` sur l'ordinateur (le navigateur s'en souvient), cliquer sur *Écran TV*, caster l'onglet avec Google Cast. Les amis scannent le QR code, remplissent leur fiche, l'organisateur lance la partie une seule fois et les questions s'enchaînent toutes seules (réglable dans le salon, touche P = pause).

Le mode TV ne demande aucun clic de l'organisateur une fois la partie lancée : la question passe à la révélation quand tout le monde a répondu (ou que le temps est écoulé), puis à la suivante après quelques secondes.

## Fonctionnement technique

Une seule page `index.html`, sans dépendance à installer. Deux modes :

- **Site web** : base Firebase Realtime Database lue et écrite en REST, avec le flux d'événements du navigateur (`EventSource`) pour le temps réel. Une relecture de secours toutes les 5 s (1,5 s si le flux est bloqué) rattrape les mises à jour manquées.
- **Artefact Claude** : utilise les capacités `db` et `user` de l'artefact (les invités doivent alors avoir un compte Claude et le rôle Contributeur).

Sans base configurée ni artefact, la page propose seulement le mode démo avec de faux joueurs.

Les règles ci-dessus laissent la base ouverte en lecture et écriture sur le dossier `qsm9` : c'est suffisant pour une soirée, à supprimer ensuite.

Le générateur de QR code intégré est [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (licence MIT).
