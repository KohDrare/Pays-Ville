# Petit Bac entre potes

Jeu du Petit Bac (« pays ville ») en ligne, pour téléphone, sans compte.

**Jouer :** https://kohdrare.github.io/Pays-Ville/

## Comment ça marche
- Un joueur crée une salle et partage le code ou le lien d'invitation.
- Les autres rejoignent avec leur pseudo (jusqu'à 12 joueurs).
- La même lettre tombe sur tous les téléphones, le chrono démarre, le premier qui touche STOP arrête la manche pour tout le monde.
- Les réponses de chacun s'affichent quelques secondes (10 s par défaut), puis le classement avec les points gagnés et les montées/descentes.
- Points automatiques : 10 pour une réponse unique, 5 si quelqu'un a mis la même chose, 0 si faux ou vide. L'hôte peut corriger en touchant un badge.

## Technique
Un seul fichier `index.html`. Les téléphones se connectent en pair à pair (WebRTC via PeerJS) : pas de serveur à héberger, pas de compte. L'hôte doit garder la page ouverte pendant la partie.
