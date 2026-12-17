# Sécurité et vie privée

## Ce qui reste à la maison
- Tous les modèles d'IA tournent sur les PC. Aucune IA payante, aucun cloud.
- Exception assumée : le texte que disent les agents en vocal part chez Microsoft pour être lu (voix Edge gratuites).
- Les messages Discord passent par les serveurs de Discord : les agents n'y écrivent aucune donnée personnelle (adresse, téléphone, CV).

## Ce que les agents ont le droit de faire
- Seuls : lire, chercher, écrire dans leur bureau, coder dans un projet, se confier des cartes.
- Avec l'accord écrit du fondateur : envoyer quoi que ce soit hors de la maison, supprimer, dépenser, installer un logiciel, changer un réglage de Windows, d'Ollama, de Hermes ou de Discord.
- Jamais : contourner une action refusée, toucher aux rôles du serveur Discord, utiliser le mode « yolo » de Hermes.
- Seul Talos voit l'écran, et seulement dans une liste d'applis autorisées.

## Les accès
- SSH par clé uniquement, réseau local, mot de passe refusé.
- Les pages (contrôleur, Atelier, Job Hunter) n'écoutent que le réseau local, et les actions demandent un code. Seule l'empreinte du code est gardée.
- Les tokens des bots sont collés par le fondateur dans un script qui les écrit dans les `.env` de Hermes. Ils ne sont jamais montrés, ni recopiés, ni publiés.

## Ce qui n'est pas dans les dépôts publics
Tokens, codes et empreintes, fichiers `.env`, journaux, conversations, carnets des agents, identifiants Discord, adresses du réseau de la maison et données de recherche d'emploi. Les dépôts sont des copies nettoyées. Les vraies adresses sont remplacées par `192.168.1.10` (PC-NVIDIA) et `192.168.1.20` (PC-AMD).
