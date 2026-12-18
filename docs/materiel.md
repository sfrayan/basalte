# Le matériel

| | PC-NVIDIA | PC-AMD | Portable |
|---|---|---|---|
| Rôle | Serveur de l'IA, toujours allumé | PC du fondateur, jeux, Job Hunter, aide l'IA quand il est libre | Suivi (Atelier) |
| Carte graphique | NVIDIA RTX 3060, 12 Go | AMD RX 6700 XT, 12 Go | NVIDIA RTX 2060, 6 Go |
| Mémoire vive | 16 Go | 32 Go | — |
| Système | Windows Famille | Windows | Windows |
| Pilote IA | CUDA | Vulkan (ROCm refusé par le pilote) | — |
| Accès | SSH par clé et RustDesk depuis PC-AMD | Poste du fondateur | — |

## Ce qu'on a mesuré

| Mesure | Résultat |
|---|---|
| Réseau entre les deux PC | 104 Mo/s, 1,3 ms de réponse de l'API |
| qwen3.5:9b sur la RX 6700 XT (Vulkan) | 18,7 jetons/s en écriture, 420 à 935 en lecture |
| qwen4 55B (IQ3) sur la RX 6700 XT seule | 22 jetons/s |
| qwen3.5 9B, les deux cartes en même temps (mode travail, 6 demandes) | 97 jetons/s au total |
| qwen4 55B sur les deux cartes (llama.cpp RPC) | 62 jetons/s au banc d'essai, 35 en vrai par le relais avec 64K de contexte |
| Réponse vocale de la Salle | 4 à 8 s après la fin de la phrase |

## Ce qu'on sait des limites

- 16 Go de mémoire vive sur PC-NVIDIA, c'est juste : le modèle, Whisper et Hermes frôlent la limite. Le fichier d'échange a été fixé à 24 à 40 Go.
- Le goulot, c'est la taille de ce que Hermes envoie à chaque tour (20 000 à 48 000 jetons). Le cache par agent et l'allègement des agents le réduisent.
- PC-AMD s'est éteint net deux fois sous longue charge graphique : il faut baisser la limite de puissance de la carte avant de lui confier des heures de calcul.
