# Page Tournée de Co'Pro

Page ouverte sur le téléphone par le QR code « Waze » de Co'Pro. Elle enchaîne
les arrêts de la tournée : un bouton Waze par arrêt, l'avancement, puis le
retour.

- Les arrêts sont dans le lien, après le `#`. Cette partie du lien n'est jamais
  envoyée au serveur : la page ne contient aucune donnée client et n'en reçoit
  aucune. Seul l'avancement de la tournée est gardé sur le téléphone.
- Adresse : https://fakegod1803.github.io/copro-tournee/
- Format du lien :
  `#t=<jour>&s=<nom>~<lat>,<lng>~<hhmm>;…&a=<lat>,<lng>&an=<lieu d'arrivée>&f=<hhmm>`

Cette page est une copie de celle de Co'Pro : on la modifie là-bas, puis on la
recopie ici.
