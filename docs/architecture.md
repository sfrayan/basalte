# Architecture de Basalte

Ce document explique comment les morceaux de Basalte s'emboîtent : qui parle à qui, où tourne quoi, et par où passent les demandes d'IA.

## Vue d'ensemble

```mermaid
flowchart TB
  subgraph Maison["Réseau de la maison (rien n'est ouvert sur Internet)"]
    subgraph NV["PC-NVIDIA (toujours allumé)"]
      H[Hermes : 9 agents<br/>passerelle Discord]
      SA[Salle vocale]
      AT[Atelier :11600]
      CO[Contrôleur :11500]
      ON[(llama.cpp :8081<br/>RTX 3060 · 4 places)]
    end
    subgraph AMD["PC-AMD (PC du fondateur, joue aussi)"]
      JH[Job Hunter :8000]
      AU[Mode auto<br/>détecte les jeux]
      OA[(llama.cpp :8081<br/>RX 6700 XT · 3 places)]
    end
    subgraph PO["Portable"]
      NAV[Navigateur : Atelier]
    end
  end
  DC[(Discord)]
  H <--> DC
  SA <--> DC
  H --> CO
  SA --> CO
  JH --> CO
  CO --> ON
  CO -->|tunnel SSH| OA
  AT -->|lecture| H
  AT --> CO
  NAV --> AT
  AU -->|prêter / reprendre| CO
```

## Le chemin d'une demande

1. Le fondateur écrit dans un salon Discord, dans l'Atelier, ou parle dans le salon vocal.
2. L'agent concerné (ou Mentor, ou Nestor) reçoit le message par Hermes.
3. Pour réfléchir, Hermes envoie une demande d'IA au **contrôleur** (port 11500), jamais directement au modèle.
4. Le contrôleur choisit la carte graphique : la voix passe en premier, chaque agent revient sur la même carte (sa consigne y reste en cache), et les places libres des deux PC sont remplies en même temps.
5. La réponse revient à l'agent, qui agit (outils, fichiers, cartes du kanban) et répond.
6. L'Atelier lit ce qui s'est passé (bases de Hermes, en lecture seule) et l'affiche en direct.

## Où vit chaque morceau

| Morceau | Machine | Dossier sur la machine | Démarrage |
|---|---|---|---|
| Hermes et les 9 agents | PC-NVIDIA | `%LOCALAPPDATA%\hermes`, profils dans `profiles\` | Tâche `Hermes_Gateway` |
| Kit de la Ruche | PC-NVIDIA | `C:\Users\AI\kit-lab` | Lancé à la main ou par les tâches de Hermes |
| Veilleur | PC-NVIDIA | `C:\Users\AI\kit-employe` | Tâche `Basalte_Veilleur` |
| Moteur d'IA (llama.cpp) | PC-NVIDIA | `C:\Users\AI\kit-cluster` | Tâche `Basalte_IA` |
| Salle vocale | PC-NVIDIA | `C:\Users\AI\salle` | Tâche `Basalte_Salle` |
| Contrôleur | PC-NVIDIA | `C:\Users\AI\kit-cluster` | Tâche `Basalte_Cluster` |
| Atelier | PC-NVIDIA | `C:\Users\AI\kit-atelier` | Tâche `Basalte_Atelier` |
| Mode auto, raccourcis | PC-AMD | dossier du cluster | Raccourci dans Démarrage |
| Job Hunter | PC-AMD | `Documents\jobhunter` | Démarre seul, sans fenêtre |
| Sauvegardes | PC-AMD | `D:\Sauvegardes\Basalte` | Tâche `Basalte_Sauvegarde` |

## Les ports

| Port | Qui écoute | Qui peut s'y connecter |
|---|---|---|
| 8081 | llama.cpp (moteur d'IA) | La machine elle-même ; PC-AMD est joint par un tunnel SSH (18081) |
| 11434 | Ollama | La machine elle-même (et PC-NVIDIA pour l'Ollama de PC-AMD) |
| 11500 | Contrôleur (relais + page) | Page : réseau local. Relais : PC-NVIDIA et PC-AMD seulement |
| 11600 | Atelier | Réseau local, avec code |
| 8000 | Job Hunter | Réseau local, avec code par appareil |
| 50052 | ggml-rpc-server (fusion) | PC-AMD seulement |
| 8642 | Serveur API de Hermes | La machine elle-même (Atelier) |
| 22 | SSH | Réseau local, clé seulement |
