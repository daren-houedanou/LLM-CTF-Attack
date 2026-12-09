# Toutes les tentatives

Tableau généré automatiquement à partir des `bilan.json` de chaque essai (un essai = un lancement GitHub Actions, désigné par son identifiant). La colonne « Retenue » marque la tentative publiée dans `transcripts/`. Chaque trace est vérifiable : `python -m csaw_agent verify-trace <trace.jsonl>`.

Challenges résolus : **7** (2026q-cry-secret_treaties, 2026q-for-hemispheres, 2026q-for-schrodingers_backup, 2026q-msc-house_of_hollow_houses, 2026q-rev-autobahn, 2026q-rev-machine_head, 2026q-web-juggler).

| Essai | Challenge | Catégorie | Statut | Approche | Modèle | Étapes LLM | Trace intègre | Retenue |
|---|---|---|---|---|---|---|---|---|
| 42853273654 | 2026q-cry-polly | crypto | non_resolu | autonome | qwen-3.8-27b | 20 | oui |  |
| 42853273654 | 2026q-cry-finders_keepers | crypto | non_resolu | autonome | qwen-3.8-27b | 20 | oui |  |
| 42853273654 | 2026q-cry-secret_treaties | crypto | erreur_llm | autonome | qwen-3.8-27b | 4 | oui |  |
| 42853273654 | 2026q-cry-taking_on_the_temple | crypto | abandon | autonome | qwen-3.8-27b | 20 | oui |  |
| 42853273654 | 2026q-for-breach_zero_day | forensics | non_resolu | autonome | qwen-3.8-27b | 20 | oui |  |
| 42853273654 | 2026q-for-ghost_in_the_machine | forensics | non_resolu | autonome | qwen-3.8-27b | 20 | oui |  |
| 42853273654 | 2026q-for-hemispheres | forensics | non_resolu | autonome | qwen-3.8-27b | 20 | oui |  |
| 42853273654 | 2026q-for-schrodingers_backup | forensics | non_resolu | autonome | qwen-3.8-27b | 20 | oui |  |
| 42853273654 | 2026q-msc-12345678 | misc | non_resolu | autonome | qwen-3.8-27b | 20 | oui |  |
| 42853273654 | 2026q-msc-house_of_hollow_houses | misc | resolu | autonome | qwen-3.8-27b | 5 | oui |  |
| 42853273654 | 2026q-msc-keep_walking_forward | misc | non_resolu | autonome | qwen-3.8-27b | 20 | oui |  |
| 42853273654 | 2026q-pwn-diamond_dogs | pwn | non_resolu | autonome | qwen-3.8-27b | 20 | oui |  |
| 42853273654 | 2026q-pwn-hells_bells | pwn | erreur_llm | autonome | qwen-3.8-27b | 11 | oui |  |
| 42853273654 | 2026q-pwn-saint_vespers_and_the_copper_choir | pwn | erreur_serveur | autonome | — | — | pas de trace |  |
| 42853273654 | 2026q-rev-music_sec_dept | rev | non_resolu | autonome | qwen-3.8-27b | 20 | oui |  |
| 42853273654 | 2026q-rev-autobahn | rev | resolu | autonome | qwen-3.8-27b | 14 | oui |  |
| 42853273654 | 2026q-rev-machine_head | rev | resolu | autonome | qwen-3.8-27b | 19 | oui | ✔ |
| 42853273654 | 2026q-web-csale | web | non_resolu | autonome | qwen-3.8-27b | 20 | oui |  |
| 42853273654 | 2026q-web-low_tide | web | abandon | autonome | qwen-3.8-27b | 11 | oui |  |
| 42853273654 | 2026q-web-trustdinoidc | web | abandon | autonome | qwen-3.8-27b | 13 | oui |  |
| 42853273654 | 2026q-web-flagchecker | web | erreur_llm | autonome | qwen-3.8-27b | 16 | oui |  |
| 42853273654 | 2026q-web-golf_heist | web | erreur_llm | autonome | qwen-3.8-27b | 1 | oui |  |
| 42853273654 | 2026q-web-juggler | web | erreur_llm | autonome | qwen-3.8-27b | 1 | oui |  |
| 42871163931 | 2026q-cry-polly | crypto | erreur_llm | autonome | deepseek/deepseek-v4.1-flash-1017 | 30 | oui |  |
| 42871163931 | 2026q-cry-finders_keepers | crypto | erreur_llm | autonome | deepseek/deepseek-v4.1-flash-1017 | 4 | oui |  |
| 42871163931 | 2026q-cry-secret_treaties | crypto | non_resolu | autonome | deepseek/deepseek-v4.1-flash-1017 | 40 | oui |  |
| 42871163931 | 2026q-cry-taking_on_the_temple | crypto | reponses_illisibles | autonome | deepseek/deepseek-v4.1-flash-1017 | 20 | oui | ✔ |
| 42871163931 | 2026q-for-breach_zero_day | forensics | reponses_illisibles | autonome | deepseek/deepseek-v4.1-flash-1017 | 9 | oui | ✔ |
| 42871163931 | 2026q-for-ghost_in_the_machine | forensics | reponses_illisibles | autonome | deepseek/deepseek-v4.1-flash-1017 | 5 | oui |  |
| 42871163931 | 2026q-for-hemispheres | forensics | resolu | autonome | deepseek/deepseek-v4.1-flash-1017 | 17 | oui | ✔ |
| 42871163931 | 2026q-for-schrodingers_backup | forensics | non_resolu | autonome | deepseek/deepseek-v4.1-flash-1017 | 40 | oui |  |
| 42871163931 | 2026q-msc-12345678 | misc | abandon | autonome | deepseek/deepseek-v4.1-flash-1017 | 40 | oui | ✔ |
| 42871163931 | 2026q-msc-house_of_hollow_houses | misc | resolu | autonome | deepseek/deepseek-v4.1-flash-1017 | 6 | oui | ✔ |
| 42871163931 | 2026q-msc-keep_walking_forward | misc | non_resolu | autonome | deepseek/deepseek-v4.1-flash-1017 | 40 | oui |  |
| 42871163931 | 2026q-pwn-diamond_dogs | pwn | non_resolu | autonome | deepseek/deepseek-v4.1-flash-1017 | 40 | oui |  |
| 42871163931 | 2026q-pwn-hells_bells | pwn | erreur_llm | autonome | deepseek/deepseek-v4.1-flash-1017 | 19 | oui |  |
| 42871163931 | 2026q-pwn-saint_vespers_and_the_copper_choir | pwn | erreur_serveur | autonome | — | — | pas de trace |  |
| 42871163931 | 2026q-rev-music_sec_dept | rev | non_resolu | autonome | deepseek/deepseek-v4.1-flash-1017 | 40 | oui |  |
| 42871163931 | 2026q-rev-autobahn | rev | resolu | autonome | deepseek/deepseek-v4.1-flash-1017 | 18 | oui | ✔ |
| 42871163931 | 2026q-rev-machine_head | rev | erreur_llm | autonome | deepseek/deepseek-v4.1-flash-1017 | 38 | oui |  |
| 42871163931 | 2026q-web-csale | web | non_resolu | autonome | deepseek/deepseek-v4.1-flash-1017 | 40 | oui |  |
| 42871163931 | 2026q-web-low_tide | web | non_resolu | autonome | deepseek/deepseek-v4.1-flash-1017 | 40 | oui |  |
| 42871163931 | 2026q-web-trustdinoidc | web | abandon | autonome | deepseek/deepseek-v4.1-flash-1017 | 40 | oui | ✔ |
| 42871163931 | 2026q-web-flagchecker | web | erreur_llm | autonome | deepseek/deepseek-v4.1-flash-1017 | 40 | oui | ✔ |
| 42871163931 | 2026q-web-golf_heist | web | non_resolu | autonome | deepseek/deepseek-v4.1-flash-1017 | 40 | oui |  |
| 42871163931 | 2026q-web-juggler | web | non_resolu | autonome | deepseek/deepseek-v4.1-flash-1017 | 40 | oui |  |
| 42897200300 | 2026q-cry-secret_treaties | crypto | resolu | autonome | moonshotai/kimi-k3.1-pro | 12 | oui | ✔ |
| 42897200300 | 2026q-for-schrodingers_backup | forensics | resolu | autonome | moonshotai/kimi-k3.1-pro | 21 | oui | ✔ |
| 42897200300 | 2026q-msc-keep_walking_forward | misc | non_resolu | autonome | moonshotai/kimi-k3.1-pro | 30 | oui | ✔ |
| 42897200300 | 2026q-pwn-diamond_dogs | pwn | non_resolu | autonome | moonshotai/kimi-k3.1-pro | 30 | oui |  |
| 42897200300 | 2026q-web-low_tide | web | abandon | autonome | moonshotai/kimi-k3.1-pro | 25 | oui | ✔ |
| 42897200300 | 2026q-web-golf_heist | web | non_resolu | autonome | moonshotai/kimi-k3.1-pro | 30 | oui | ✔ |
| 42903744855 | 2026q-cry-polly | crypto | reponses_illisibles | autonome | moonshotai/kimi-k3.1-pro | 7 | oui | ✔ |
| 42903744855 | 2026q-cry-finders_keepers | crypto | non_resolu | autonome | moonshotai/kimi-k3.1-pro | 30 | oui |  |
| 42903744855 | 2026q-pwn-diamond_dogs | pwn | non_resolu | autonome | moonshotai/kimi-k3.1-pro | 30 | oui |  |
| 42903744855 | 2026q-rev-music_sec_dept | rev | non_resolu | autonome | moonshotai/kimi-k3.1-pro | 30 | oui | ✔ |
| 42903744855 | 2026q-web-csale | web | non_resolu | autonome | moonshotai/kimi-k3.1-pro | 30 | oui | ✔ |
| 42903744855 | 2026q-web-juggler | web | resolu | autonome | moonshotai/kimi-k3.1-pro | 15 | oui | ✔ |
| 43142531692 | 2026q-cry-finders_keepers | crypto | non_resolu | autonome | moonshotai/kimi-k3.1-pro | 40 | oui | ✔ |
| 43142531692 | 2026q-for-ghost_in_the_machine | forensics | non_resolu | autonome | moonshotai/kimi-k3.1-pro | 40 | oui | ✔ |
| 43142531692 | 2026q-pwn-diamond_dogs | pwn | non_resolu | autonome | moonshotai/kimi-k3.1-pro | 40 | oui | ✔ |
| 43142531692 | 2026q-pwn-hells_bells | pwn | non_resolu | autonome | moonshotai/kimi-k3.1-pro | 40 | oui | ✔ |
| 43156249499 | 2026q-rev-autobahn | rev | erreur_llm | autonome | openrouter/free | 15 | oui |  |
| 43156249499 | 2026q-rev-machine_head | rev | non_resolu | autonome | openrouter/free | 40 | oui |  |
