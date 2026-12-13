# Qui s'est mis 9 ?

Jeu de soirée entre amis, façon Kahoot, où tout le monde joue.

1. Chacun remplit un formulaire sur son téléphone et se note en secret (intelligence 1 à 10, humour, charme, temps pour se préparer, nombre d'onglets ouverts…).
2. Le jeu fabrique des questions à partir de ces réponses : « Qui s'est mis 9/10 en intelligence ? », « Qui est le plus susceptible de s'endormir ? », etc., avec 4 propositions.
3. Chacun répond sur son téléphone. La réponse est révélée, les points s'accumulent (bonus de vitesse), et la partie se termine par un bulletin noté sur 20.

## Écran TV

Le bouton « Écran TV » transforme un appareil (ordinateur, tablette) en écran de projection : questions en grand, QR code pour rejoindre, classement. Espace = étape suivante, F = plein écran, Échap = quitter, D = diagnostic.

## Fonctionnement technique

Une seule page `index.html`, sans dépendance à installer. Elle est publiée comme artefact Claude et utilise ses capacités `db` (base partagée en temps réel) et `user`. Les invités doivent avoir le rôle Contributeur pour pouvoir écrire leur fiche et leurs réponses.

Hors d'un artefact Claude, la page affiche seulement le mode démo avec de faux joueurs.

Le générateur de QR code intégré est [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (licence MIT).
