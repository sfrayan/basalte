![Basalte](assets/banniere.png)

<p align="center"><img alt="Licence MIT" src="https://img.shields.io/badge/licence-MIT-386BFF"> <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-00D9FF"> <img alt="Python" src="https://img.shields.io/badge/Python-3.11%2B-925CFF"> <img alt="IA 100 % locale" src="https://img.shields.io/badge/IA-100%25%20locale-111B2B"></p>

<p align="center"><b>Un labo d'IA locale à la maison : neuf agents qui travaillent ensemble sur deux PC, sans cloud ni abonnement.</b></p>

---

## Sommaire
- [Ce que c'est](#ce-que-cest)
- [En images](#en-images)
- [Comment les parties s'emboîtent](#comment-les-parties-semboîtent)
- [Les dépôts](#les-dépôts)
- [Par où commencer](#par-où-commencer)
- [Documentation](#documentation)
- [Les principes](#les-principes)

## Ce que c'est

Basalte est un projet perso : faire tourner une **équipe d'agents IA** sur ses propres PC et leur faire faire du vrai travail (chercher des offres d'emploi, écrire, coder, surveiller les machines), pendant que le fondateur les suit, leur parle et valide ce qui est sensible.

- 🐝 **Neuf agents** avec chacun un métier, un caractère et son bot Discord : Nestor, Mentor, Athéna, Héphaïstos, Argos, Talos, Dédale, Calliope, Tirésias.
- 🎙️ **On leur parle de vive voix** sur Discord, et ils se parlent entre eux.
- ⚡ **Deux cartes graphiques** (NVIDIA et AMD) répondent aux agents en même temps, et le PC de jeu rend la sienne dès qu'une partie commence.
- 🛠️ **Un poste de travail** web pour voir ce que fait chaque agent, à la seconde près.
- 🔒 **Tout reste à la maison** : modèles locaux (Ollama, llama.cpp), rien de payant.

## En images

| La Ruche | L'Atelier | Le contrôleur |
|---|---|---|
| ![La Ruche](assets/la-ruche.png) | ![L'Atelier](assets/atelier.png) | ![Le contrôleur](assets/page-de-controle.png) |

## Comment les parties s'emboîtent

```mermaid
flowchart LR
  F([Fondateur]) -- écrit --> D[Discord : Basalte Lab]
  F -- parle --> S[Salle vocale]
  F -- suit et valide --> A[Atelier :11600]
  D --> H[9 agents Hermes]
  S --> H
  A -- lit / pilote --> H
  H -- demandes d'IA --> C[Contrôleur :11500]
  S -- voix, priorité 0 --> C
  C --> N[(llama.cpp · RTX 3060<br/>PC-NVIDIA · 4 places)]
  C -- quand il est prêté --> M[(llama.cpp · RX 6700 XT<br/>PC-AMD · 3 places)]
```

Le détail (machines, dossiers, ports) est dans [docs/architecture.md](docs/architecture.md).

## Les dépôts

| | Dépôt | Ce que c'est |
|---|---|---|
| 🐝 | [basalte-lab](https://github.com/sfrayan/basalte-lab) | La Ruche : 9 agents Hermes, chacun son bot Discord, son métier et son caractère |
| 🎙️ | [basalte-salle](https://github.com/sfrayan/basalte-salle) | La Salle : réunions vocales avec les agents, et apartés entre eux |
| ⚡ | [basalte-cluster](https://github.com/sfrayan/basalte-cluster) | Le contrôleur : les deux PC en même temps, file à priorités, mode jeu, fusion |
| 🛠️ | [basalte-atelier](https://github.com/sfrayan/basalte-atelier) | L'Atelier : salons façon Discord, colonnade, parole directe, dictée, application installable |
| 🧰 | [basalte-outils](https://github.com/sfrayan/basalte-outils) | Installation de Hermes, accès à distance, sauvegarde, déploiement |
| 💼 | [jobhunter](https://github.com/sfrayan/jobhunter) | Job Hunter, l'appli de recherche d'emploi (projet à part) |

## Par où commencer

1. **Installer Ollama et Hermes** : [basalte-outils](https://github.com/sfrayan/basalte-outils/blob/main/docs/installation-hermes.md).
2. **Monter la Ruche** : [basalte-lab](https://github.com/sfrayan/basalte-lab/blob/main/docs/installation.md).
3. **Ajouter ce que tu veux** : la voix ([basalte-salle](https://github.com/sfrayan/basalte-salle)), le second PC ([basalte-cluster](https://github.com/sfrayan/basalte-cluster)), le suivi ([basalte-atelier](https://github.com/sfrayan/basalte-atelier)).

## Documentation

| Page | Contenu |
|---|---|
| [Architecture](docs/architecture.md) | Qui parle à qui, où tourne quoi, les ports |
| [Matériel](docs/materiel.md) | Les trois machines, les mesures, les limites |
| [Historique](docs/historique.md) | Du premier « employé IA » à la Ruche, jour par jour |
| [Sécurité et vie privée](docs/securite-et-vie-privee.md) | Ce que les agents ont le droit de faire, ce qui reste à la maison |
| [Glossaire](docs/glossaire.md) | Agent, âme, carte, aparté, fusion… |

## Les principes

- **Tout en local.** Pas d'IA payante, pas de cloud. Seule exception assumée : les voix de la Salle (Microsoft Edge).
- **Des agents qui avancent seuls**, mais qui demandent l'accord écrit avant ce qui ne se rattrape pas ou sort de la maison.
- **Rien de secret dans les dépôts.** Ce sont des copies nettoyées du code qui tourne à la maison.


## Licence

[MIT](LICENSE)
