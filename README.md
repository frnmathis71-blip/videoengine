# videoengine

Bibliothèque de prompts et de fiches pour produire des vidéos courtes générées par IA (TikTok, YouTube Shorts, Instagram Reels).

## Organisation

| Dossier | Contenu |
|---|---|
| `prompts/` | Les prompts réutilisables, numérotés dans l'ordre du flux de travail |
| `analyses/` | Une fiche par vidéo virale analysée |
| `catalogue-formats.md` | Les familles de formats viraux : définition, signes de reconnaissance, structure, style de prompt |
| `productions/` | Un plan de production par nouvelle vidéo : `AAAA-MM-JJ_nom-court.md` |

## Flux de travail

1. **Analyser** une vidéo de référence : [`prompts/01-analyse-video-virale.md`](prompts/01-analyse-video-virale.md) + la vidéo et ses stats → fiche dans `analyses/`.
2. **Créer** une nouvelle vidéo : [`prompts/02-plan-creation-video.md`](prompts/02-plan-creation-video.md) + une ou plusieurs fiches d'analyse → plan dans `productions/`.
