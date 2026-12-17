# Basalte : un labo d'IA locale à la maison

Basalte est un projet perso. L'idée : faire tourner une équipe d'agents IA sur ses propres PC, sans IA payante ni cloud, et leur faire faire du vrai travail (chercher des offres d'emploi, écrire, coder, surveiller les machines), pendant que le fondateur les suit, leur parle et valide ce qui est sensible.

![La Ruche de Basalte Lab](https://github.com/sfrayan/basalte-lab/raw/main/lab/da/png/planche-basalte-lab.png)

## Les machines

| Machine | Carte graphique | Rôle |
|---|---|---|
| **PC-NVIDIA** | RTX 3060, 12 Go | Toujours allumé. Fait tourner le modèle principal (Ollama), les 9 agents Hermes, la Salle, le contrôleur et l'Atelier |
| **PC-AMD** | RX 6700 XT, 12 Go | Le PC du fondateur. Prête sa carte quand il ne joue pas, et fait tourner Job Hunter |
| **Portable** | RTX 2060, 6 Go | Prévu pour suivre tout le reste (l'Atelier) |

## Comment les parties s'emboîtent

```mermaid
flowchart LR
  F([Fondateur]) -- écrit --> D[Discord : Basalte Lab]
  F -- parle --> S[Salle vocale]
  F -- suit et valide --> A[Atelier :11600]
  D --> H[9 agents Hermes : la Ruche]
  S --> H
  A -- lit / hermes kanban --> H
  H -- demandes d'IA --> C[Contrôleur :11500]
  S -- demandes d'IA --> C
  C --> N[(Ollama PC-NVIDIA)]
  C -- quand il est prêté --> M[(Ollama ou llama.cpp PC-AMD)]
  N <-. fusion RPC .-> M
  H -- lecture seule --> J[Job Hunter sur PC-AMD]
```

- Les **agents** (`basalte-lab`) reçoivent le travail sur Discord ou par l'Atelier, se le répartissent sur un tableau de cartes (le kanban de Hermes) et rendent compte.
- La **Salle** (`basalte-salle`) les fait venir en vocal et transforme les décisions en cartes.
- Le **contrôleur** (`basalte-cluster`) reçoit toutes les demandes d'IA et les envoie à la bonne carte graphique, ou aux deux à la fois.
- L'**Atelier** (`basalte-atelier`) montre ce que fait chaque agent, pour de vrai.
- Les **outils** (`basalte-outils`) installent, sauvegardent et déploient le tout.

## Les dépôts

| Dépôt | Ce que c'est |
|---|---|
| [basalte-lab](https://github.com/sfrayan/basalte-lab) | La Ruche : 9 agents Hermes, chacun son bot Discord, son métier et son caractère |
| [basalte-salle](https://github.com/sfrayan/basalte-salle) | La Salle : réunions vocales avec les agents sur Discord |
| [basalte-cluster](https://github.com/sfrayan/basalte-cluster) | Le contrôleur d'IA : relais, page de contrôle, secours, mode jeu, fusion des 2 cartes |
| [basalte-atelier](https://github.com/sfrayan/basalte-atelier) | L'Atelier : le poste de travail pour suivre et piloter les agents |
| [basalte-outils](https://github.com/sfrayan/basalte-outils) | Les outils autour : accès à distance, installation, sauvegarde, déploiement |
| [jobhunter](https://github.com/sfrayan/jobhunter) | Job Hunter : l'appli de recherche d'emploi, projet à part |

## Historique

| Date | Étape |
|---|---|
| 15/12/2026 | Job Hunter devient public. PC-NVIDIA devient un « employé IA » (Hermes + Discord + tâches planifiées), puis une petite équipe de 4 profils |
| 16/12/2026 | Le serveur Discord d'entreprise et la Ruche : 9 agents, 9 bots, chacun son caractère. Premières réunions vocales. Audit complet du projet |
| 17/12/2026 | Le contrôleur à deux PC : relais, secours, mode jeu automatique, file à priorités, puis fusion des deux cartes avec llama.cpp (62 jetons/s). L'Atelier. Des agents qui agissent sans demander la permission. Publication en dépôts séparés |
| 17/12/2026 | Le projet, qui s'appelait d'abord « Odysseus », prend le nom **Basalte** pour ne pas être confondu avec une autre application |

## Par où commencer

1. Installer Ollama et Hermes ([basalte-outils](https://github.com/sfrayan/basalte-outils)).
2. Monter la Ruche ([basalte-lab](https://github.com/sfrayan/basalte-lab)).
3. Ajouter, si tu veux, la voix ([basalte-salle](https://github.com/sfrayan/basalte-salle)), le second PC ([basalte-cluster](https://github.com/sfrayan/basalte-cluster)) et la page de suivi ([basalte-atelier](https://github.com/sfrayan/basalte-atelier)).

## Les principes

- **Tout en local.** Pas d'IA payante, pas de cloud. La seule exception assumée : les voix de la Salle (Microsoft Edge).
- **Rien de secret dans les dépôts.** Les tokens Discord, les codes et les adresses de la maison restent sur les PC.
- **Les agents avancent seuls**, mais demandent l'accord écrit avant ce qui ne se rattrape pas ou sort de la maison (envoyer, supprimer, payer, installer, changer un réglage).

## Licence

MIT
