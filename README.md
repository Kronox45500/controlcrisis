# controlcrisis

Contenu chiffré (AES-256-GCM, clé dérivée par PBKDF2-SHA256, 600 000 itérations).
Sans la clé, `game.enc` est illisible. Aucune clé ni aucun jeton n'est stocké dans ce dépôt.

Accès : https://kronox45500.github.io/controlcrisis/

- `index.html` : page de déverrouillage (déchiffrement dans le navigateur).
- `game.enc` : contenu chiffré.
- `tok.enc` (facultatif) : jeton d'accès pour les sauvegardes, chiffré avec la même clé.
- Réglages : ajouter `#options` à l'adresse.
- Branche `saves` : sauvegardes, chiffrées avec la même clé.
