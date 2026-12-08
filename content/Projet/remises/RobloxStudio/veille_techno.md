+++
title = "Veille technologique"
weight = 1
+++

<!-- Structure basée sur les exigences minimales de l'énoncé. -->

## 1. Requête initiale

- **Outil :** Claude Opus 5.5 (`claude-opus-5-5`, Anthropic), utilisé via l'extension Claude Code pour VS Code
- **Mode :** recherche web activée (outil WebSearch), pas de Deep Research
- **Date :** 8 décembre 2026
- **Prompt :**

```text
Je veux comprendre comment fonctionne Roblox Studio (architecture, langage,
modèle client-serveur) et le comparer à Unity et Unreal Engine en termes de
simplicité. Quelles sont les sources fiables et les concepts clés ? Cite tes sources.
```

**Réponse obtenue (résumé) :**

- **Architecture :** un jeu Roblox (« place ») est une hiérarchie d'objets appelée *data model*. Les conteneurs ont des comportements de réplication différents : `ServerScriptService` et `ServerStorage` restent sur le serveur, `ReplicatedStorage` est partagé avec les clients. ([Data model](https://create.roblox.com/docs/projects/data-model))
- **Client-serveur :** tous les jeux sont multijoueurs par défaut, et le serveur est l'autorité sur l'état du jeu. Un `Script` roule sur le serveur, un `LocalScript` sur le client, un `ModuleScript` des deux côtés. Les changements faits par un client ne sont pas répliqués au serveur. La communication passe par des `RemoteEvent` et `RemoteFunction`, qui ne sont pas sécurisés par défaut. ([Client-server runtime](https://create.roblox.com/docs/projects/client-server), [Onboarding](https://create.roblox.com/docs/onboarding/developers))
- **Langage :** Luau, dérivé de Lua 5.1, à typage graduel, open source (licence MIT) depuis novembre 2021. Il est aussi utilisé hors Roblox (ex. Alan Wake 2, Warframe). ([Wikipédia](https://en.wikipedia.org/wiki/Luau_(programming_language)), [luau.org](https://luau.org/2021/11/03/luau-goes-open-source.html))
- **Comparaison :** Roblox Studio est présenté comme le plus simple pour débuter (gratuit, physique et multijoueur intégrés, publication en un clic), mais on ne publie que sur la plateforme Roblox. Unity (C#) est l'entre-deux, et Unreal (C++ / Blueprints, 25 à 100 Go d'installation) est le plus exigeant. ([nilo.io](https://www.nilo.io/articles/roblox-studio-vs-beginner-engines), [tech-insider](https://tech-insider.org/roblox-studio-vs-unity-vs-godot-2026/), [Roblox for Unreal developers](https://create.roblox.com/docs/unreal))
- **Économie :** 10 000 Robux = 38 $ US via le DevEx. Les créateurs ont touché environ 1,7 milliard $ sur 12 mois, mais la médiane est d'environ 1 500 $ par an. ([Earning on Roblox](https://create.roblox.com/docs/production/earning-on-roblox), [TechSpot](https://www.techspot.com/news/113855-roblox-top-creators-making-65-million-year-while.html))
- **IA dans Studio (2026) :** Roblox Assistant est devenu agentique (Planning Mode, génération de maillages) et Studio intègre un serveur MCP qui permet d'y connecter Claude ou d'autres clients. ([Roblox Studio going agentic](https://about.roblox.com/newsroom/2026/04/roblox-studio-going-agentic), [Studio MCP server](https://create.roblox.com/docs/studio/mcp))

## 2. Discussion de la réponse

<!-- Est-elle complète? Qu'est-ce qui manque? Une page web existante couvre-t-elle déjà le sujet? -->

## 3. Audit des citations

| Source citée par le LLM | Existe? | Fidèlement résumée? | Commentaire |
|---|---|---|---|
| | | | |

## 4. Comparaison méthodologique

<!-- Comparer avec une recherche manuelle (moteur de recherche) ou un second modèle. -->

## 5. Source pivot

<!-- La référence de fond qui reprend le mieux la synthèse, et pourquoi. -->

## 6. Corpus retenu pour les notes de cours

<!-- Sources trouvées et vérifiées (existent, 2026-12-08). Reformule la colonne « Pourquoi » avec tes mots. -->

| Source | Type | Pourquoi retenue |
|---|---|---|
| [Data model](https://create.roblox.com/docs/projects/data-model) – Roblox Creator Hub | Doc officielle | Hiérarchie des objets (Workspace, ReplicatedStorage, ServerScriptService…) |
| [Client-server runtime](https://create.roblox.com/docs/projects/client-server) – Roblox Creator Hub | Doc officielle | Modèle client-serveur, réplication, Script / LocalScript / ModuleScript |
| [Onboarding for developers](https://create.roblox.com/docs/onboarding/developers) – Roblox Creator Hub | Doc officielle | Vue d'ensemble pour développeurs, avertit que les RemoteEvents ne sont pas sécurisés par défaut |
| [Roblox for Unreal developers](https://create.roblox.com/docs/unreal) – Roblox Creator Hub | Doc officielle | Correspondance des concepts Unreal ↔ Roblox (base de la comparaison) |
| [Luau](https://luau.org/) et [dépôt GitHub](https://github.com/luau-lang/luau) | Doc officielle / code source | Langage dérivé de Lua 5.1, typage graduel, open source (MIT) depuis 2021 |
| [Luau Goes Open-Source](https://luau.org/2021/11/03/luau-goes-open-source.html) | Annonce officielle | Historique du langage |
| [Earning on Roblox](https://create.roblox.com/docs/production/earning-on-roblox) – Roblox Creator Hub | Doc officielle | Monétisation, taux DevEx (10 000 Robux = 38 $ US) |
| [Annonce hausse DevEx de 42 %](https://about.roblox.com/newsroom/2026/04/roblox-fuels-high-fidelity-games-over-18-players-increases-qualifying-devex-rate-42) – Roblox Newsroom, avril 2026 | Communiqué officiel | Évolution récente du modèle économique |
| [Top creators making 65 million a year](https://www.techspot.com/news/113855-roblox-top-creators-making-65-million-year-while.html) – TechSpot | Presse | Revenus concentrés : la médiane des créateurs est d'environ 1 500 $ par an |
| [Connect to the Roblox Studio MCP server](https://create.roblox.com/docs/studio/mcp) – Roblox Creator Hub | Doc officielle | Connecter un LLM externe (Claude, etc.) à Studio |
| [Roblox Studio going agentic](https://about.roblox.com/newsroom/2026/04/roblox-studio-going-agentic) – Roblox Newsroom, avril 2026 | Communiqué officiel | Aspect émergent : Assistant agentique, 44 % des 1000 meilleurs créateurs utilisent l'IA |
| Documentation [Unity](https://docs.unity3d.com/) et [Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine) | Doc officielle | Points de comparaison (langage, installation, plateformes) |

> [!warning] Sources écartées
> Des articles comme [nilo.io](https://www.nilo.io/articles/roblox-studio-vs-beginner-engines) ou [tech-insider.org](https://tech-insider.org/roblox-studio-vs-unity-vs-godot-2026/) sortent en premier sur Google pour « Roblox vs Unity vs Unreal », mais ce sont des articles de blogue commerciaux ou optimisés pour le référencement, avec des chiffres non sourcés (ex. prix de Unity Pro). → à vérifier contre les sources officielles.

## 7. Suivre l'évolution du sujet

| Source | Type | Commentaire |
|---|---|---|
| [Roblox DevForum](https://devforum.roblox.com/) | Forum officiel de la communauté | Annonces des ingénieurs Roblox, débats entre développeurs |
| [Chaîne YouTube Roblox](https://www.youtube.com/@Roblox) | Officielle | Conférences RDC (Roblox Developers Conference) |
| [Luau RFCs](https://github.com/luau-lang/rfcs) | GitHub | Évolution du langage, processus public |
| [Fil DevForum : YouTubers recommandés](https://devforum.roblox.com/t/any-good-roblox-scripting-youtubers-that-explain-advance-apis-and-stuff/452984) | Forum | Recommandations de la communauté (avec mises en garde contre les tutos de mauvaise qualité) |
| Chaînes de tutoriels : TheDevKing, AlvinBlox, GnomeCode | YouTube (créateurs indépendants) | Souvent recommandées ; vérifier la date des vidéos (code obsolète : `wait()` au lieu de `task.wait()`) |
