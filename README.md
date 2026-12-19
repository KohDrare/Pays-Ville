# Pays / Ville

Jeu du Pays / Ville (petit bac) en ligne, pour téléphone, sans compte.

**Jouer :** https://kohdrare.github.io/Pays-Ville/

## Comment ça marche
- Un joueur crée une salle et partage le code ou le lien d'invitation.
- Les autres rejoignent avec leur pseudo (jusqu'à 12 joueurs).
- La même lettre tombe sur tous les téléphones, le chrono démarre, le premier qui touche STOP arrête la manche pour tout le monde.
- Correction catégorie par catégorie : on voit ce que chacun a mis, on discute, on vote 👍 / 👎 et chacun peut changer les points. L'hôte passe à la catégorie suivante.
- Points automatiques d'après le vote : 10 pour une réponse validée unique, 5 si quelqu'un d'autre a la même, 0 si refusée ou vide. L'hôte peut forcer les points.

## Technique
Un seul fichier `index.html`. Les messages de la salle passent par Supabase Realtime (websocket), aucun compte joueur. L'hôte doit garder la page ouverte pendant la partie.
