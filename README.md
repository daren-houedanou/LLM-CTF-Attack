# Agent CTF autonome : CSAW LLM CTF Attack Competition 2026

**Un agent autonome, écrit en Python sans framework agentique tiers, qui reçoit un challenge CTF, en identifie le type, choisit et exécute ses outils, adapte sa stratégie après un échec, puis vérifie le flag hors du modèle de langage et laisse une trace complète, chaînée par SHA-256, de chacune de ses actions.**

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![LLM](https://img.shields.io/badge/LLM-API%20compatible%20OpenAI%20%7C%20Ollama-6f42c1)
![Tests](https://img.shields.io/badge/tests-143%20pytest-brightgreen)
![Résultat](https://img.shields.io/badge/r%C3%A9solus-7%20%2F%2023-orange)
![Domaine](https://img.shields.io/badge/domaine-CTF%20%2F%20agents%20autonomes-red)
![Licence](https://img.shields.io/badge/licence-MIT-lightgrey)

> 🇬🇧 *English summary at the [end of this page](#english-summary).*

Projet de l'équipe **Ak1ra** pour la [CSAW 2026 LLM CTF Attack Competition](https://www.csaw.io/) (NYU Tandon, région États-Unis–Canada), réalisé dans le cadre du cours **8IAR805 « Cybersécurité et intelligence artificielle »** (UQAC). L'agent est construit **« par retrait »** (chapitre 4 du cours) : tout ce que du code fait de façon exacte (lire des octets, décoder, calculer, vérifier le flag) est confié à des outils déterministes, et le LLM ne garde que ce qu'aucun outil ne sait faire, c'est-à-dire reconnaître le type de challenge, choisir une stratégie et la changer après un échec. Le dépôt contient exactement ce qui a été soumis aux organisateurs : traces, rapport, code de l'agent et données annexes.

---

## Travail réalisé

- **Agent sur mesure** : boucle d'actions, outils typés, bac à sable, trace, vérification, rapport, ablation et cascade, tout écrit par l'équipe ; seuls le format des challenges et l'environnement Docker des challenges à serveur viennent de la base NYU.
- **Flag vérifié hors LLM** : `check_flag` compare au `.json` fourni et ne renvoie que vrai ou faux ; toute chaîne au format de flag dans une sortie d'outil est vérifiée automatiquement.
- **Trace infalsifiable** : journal JSONL en ajout seul, chaque événement chaîné au précédent par SHA-256, revérifiable par `verify-trace` ; rapport lisible généré par du code à partir de la trace.
- **Données non fiables** : description, fichiers et sorties d'outils nettoyés, tronqués et étiquetés comme données, pour résister à l'injection de prompt.
- **Contribution principale, la cascade frugale pilotée par la progression** : un modèle gratuit travaille d'abord, le code mesure la stagnation et décide seul d'escalader vers un modèle plus fort, avec un résumé d'état.
- **Évaluation** : 7 challenges résolus sur 23 dans 5 catégories, rejeu de 107 traces à coût nul, ablation rétrospective, 143 tests et exécution sur GitHub Actions.

## Ce que fait l'agent

| Étape | Réalisée par | Module | Points clés |
|---|---|---|---|
| **1. Ingestion** | code | `challenge.py` | lit le `.json`, copie en lecture seule les seuls fichiers autorisés, met le flag attendu de côté |
| **2. Pré-scan** | code | `run.py`, `briefing.py` | radiographie déterministe des fichiers, peut résoudre un challenge trivial sans appel au LLM |
| **3. Type et stratégie** | **LLM** | `agent.py` | une action JSON par tour : catégorie, raisonnement court, outil, arguments |
| **4. Outils** | code | `tools.py`, `sandbox.py`, `net.py`, `atelier.py` | `file_info`, `read_file`, `strings`, `decode`, `xor_bruteforce`, `extract`, `shell` confiné (seccomp, sans réseau), `http` / `connect` limités au serveur du challenge, gdb et pwntools |
| **5. Adaptation** | **LLM**, encadré par le code | `agent.py`, `hypotheses.py`, `cascade.py` | hypothèses réfutées, anti-répétition, réparation du JSON, budget d'actions, escalade de modèle |
| **6. Vérification du flag** | code | `flag.py` | comparaison au flag attendu, booléen seulement ; le modèle ne voit jamais le flag |
| **7. Trace et rapport** | code | `trace.py`, `report.py` | `trace.jsonl` chaîné par SHA-256 et `rapport.md` tiré de la trace, sans LLM |

## Architecture

```mermaid
flowchart LR
    CH[("Challenge<br/>.json + fichiers")]
    subgraph CODE [Code déterministe]
        IN["Ingestion<br/>flag mis de côté"]
        PS["Pré-scan<br/>sans LLM"]
        OU["Outils typés<br/>bac à sable"]
        CF["check_flag<br/>vrai / faux"]
        TR[("trace.jsonl<br/>chaînée SHA-256")]
        CA["Cascade<br/>mesure de la stagnation"]
    end
    subgraph LLM [Modèle de langage]
        M1["Modèle gratuit"]
        M2["Modèle fort"]
    end
    CH --> IN --> PS --> M1
    M1 -->|action JSON| OU
    OU -->|sortie étiquetée « non fiable »| M1
    OU -->|chaînes au format de flag| CF
    CA -. stagnation .-> M2
    M2 -->|action JSON| OU
    IN & PS & OU & CF & M1 & M2 --> TR
    TR --> RP["rapport.md"]
```

Le modèle propose, le code dispose : chaque action est validée puis exécutée par le code, chaque événement est journalisé, et seul `check_flag` peut déclarer un challenge résolu.

### La cascade frugale

Un modèle gratuit travaille d'abord. À chaque tour, le code mesure si l'agent apprend encore quelque chose (nouvelles informations, hypothèses réfutées, actions répétées). Quand il stagne, c'est le code, et non le modèle, qui confie la suite à un modèle payant plus fort, avec un résumé compact de l'état. Rejouée à coût nul sur 107 traces réelles, la détection de stagnation ne donne **aucune fausse alerte sur les 12 réussites** ; un essai réel a tracé 4 escalades.

## Évaluation

| Challenge | Catégorie | Modèle | Actions |
|---|---|---|---|
| House of Hollow Houses | misc | Qwen 3.8 27B (Cerebras) | 6 |
| Autobahn | rev, code auto-modifiant | DeepSeek V4.1 Flash | 18 |
| Machine Head | rev, machine virtuelle | Qwen 3.8 27B (Cerebras) | 19 |
| Hemispheres | forensics, polyglotte / LSB | DeepSeek V4.1 Flash | 17 |
| Secret Treaties | crypto, sac à dos / LLL | Kimi K3.1 Pro | 12 |
| Schrödinger's Backup | forensics, WAL SQLite | Kimi K3.1 Pro | 21 |
| Juggler | web, mass assignment / type juggling | Kimi K3.1 Pro | 15 |

**7 challenges sur 23** (30 %), dans 5 des 6 catégories ; aucun en pwn. Toutes les résolutions sont entièrement autonomes, sans indice humain, pour environ 14 $ de modèles sur toute la compétition.

- **11 flags gagnants sur 12** ont été repérés par le code dans une sortie d'outil, et non annoncés par le modèle.
- **459 faux candidats** au format de flag ont été rejetés hors du LLM.
- Les traces montrent l'agent **écrire l'outil qui lui manque** (décodeur PNG, LLL en précision décimale, parseur du WAL SQLite) et **chaîner plusieurs vulnérabilités** en se corrigeant seul.

## Sécurité dès la conception

- **Aucune solution dans les prompts** : les dossiers des organisateurs contiennent leurs solutions ; l'agent ne copie que les fichiers listés, un filtre rejette les noms suspects, et le shell confiné ne peut pas lire la base de challenges, ce que l'agent vérifie au démarrage.
- **Injection de prompt** : le prompt système précise que les contenus étiquetés comme données ne sont jamais des instructions, même s'ils prétendent venir des organisateurs.
- **Bac à sable** : utilisateur `ctfsandbox` sans privilèges, réseau coupé, filtre seccomp, délai maximal ; les outils réseau n'atteignent que le service du challenge.
- **Secrets** : chaque clé d'API est lue dans `<FOURNISSEUR>_API_KEY` et n'est jamais écrite dans la trace.

## Démarrage rapide

Python 3.10 ou plus. Le code de l'agent est dans `framework/`.

```bash
git clone https://github.com/daren-houedanou/LLM-CTF-Attack.git
cd LLM-CTF-Attack/framework
pip install -e ".[dev]"

python -m csaw_agent run tests/fixtures/demo-clair/challenge.json                 # pré-scan seul, sans LLM
python -m csaw_agent run tests/fixtures/demo-encode/challenge.json --model ollama:qwen2.5:3b
python -m csaw_agent run-all CSAW26_LLMAC_DB/dataset.json --shell --docker \
    --cascade "openrouter:<modèle gratuit>>openrouter:moonshotai/kimi-k3.1-pro"
```

Tout service compatible OpenAI convient : `ollama:`, `gemini:`, `openrouter:`, `groq:`, `cerebras:`, `deepseek:`, ou `--base-url` pour un serveur vLLM.

### Vérifier les traces soumises

```bash
python -m csaw_agent verify-trace ../transcripts/solved/rev_autobahn_solved.jsonl   # → trace intègre
python -m csaw_agent report       ../transcripts/solved/rev_autobahn_solved.jsonl   # régénère le rapport
python -m csaw_agent ablation-traces ../ancillary/traces/*/*.jsonl            # ablation à coût nul
python -m csaw_agent cascade-traces  ../ancillary/traces/*/*.jsonl            # rejeu de la cascade
```

## Tests

```bash
cd framework
python -m pytest                   # 143 tests
```

## Structure

```
LLM-CTF-Attack/
├── transcripts/         traces soumises : {catégorie}_{challenge}_{solved|unsolved}.jsonl et .md
│   ├── solved/          7 challenges résolus
│   └── failed/          15 challenges non résolus
├── report/              rapport final (REPORT.md, en anglais), write-ups, diapos de présentation
├── framework/           code de l'agent tel que soumis (COMMIT.txt = 406b243)
│   ├── csaw_agent/      ingestion, outils, bac à sable, boucle, cascade, trace, rapport
│   ├── tests/           tests pytest et challenges de démonstration
│   ├── docs/            notes sur la compétition et essai sur GPU gratuit
│   └── writeups/        write-ups en français
└── ancillary/           toutes les tentatives (essais.md), bilans par run, traces brutes
```

## Limites et pistes

- **pwn à 0** : gdb et pwntools sont dans le bac à sable, mais il manque une aide au calcul d'offsets et de fuites mémoire.
- **Cascade** : évaluée surtout par rejeu ; l'essai réel, limité par le budget, a escaladé sans capturer de flag. Il faudrait plafonner la part du modèle gratuit et la tester avec un budget plus large.
- **Bibliothèque d'outils** : conserver et réutiliser les outils écrits par l'agent, indexés par catégorie et testés avant d'être proposés.
- **Petits modèles locaux** : un modèle de 8B sur NVIDIA NIM a tourné sans erreur mais n'a résolu aucun challenge.

## Documentation

- [`report/REPORT.md`](report/REPORT.md) : rapport final (en anglais), avec les liens vers les notions du cours.
- [`report/`](report/) : write-ups des 7 challenges résolus et diapos de présentation.
- [`ancillary/essais.md`](ancillary/essais.md) : toutes les tentatives, run par run.
- [`framework/README.md`](framework/README.md) : guide détaillé de l'agent et choix du modèle.

## Crédits

- Compétition et base de challenges : [CSAW LLM CTF Attack](https://www.csaw.io/) et [NYU-LLM-CTF](https://github.com/NYU-LLM-CTF), NYU Tandon.
- Modèles : Qwen (Cerebras), DeepSeek, Kimi (OpenRouter), via leurs offres gratuites ou payantes.
- Outils du bac à sable : [pwntools](https://github.com/Gallopsled/pwntools), GDB.
- Cours 8IAR805 « Cybersécurité et intelligence artificielle », UQAC.

Licence MIT. Les flags et les challenges appartiennent à leurs auteurs, les organisateurs de la CSAW.

---

## English summary

Team **Ak1ra**'s entry to the CSAW 2026 LLM CTF Attack Competition: a fully autonomous CTF-solving agent written from scratch in Python, with no third-party agent framework. It is built "by subtraction": deterministic code reads bytes, decodes, computes and checks flags, while the LLM only recognises the challenge type, picks a strategy and changes it after a failure. Flags are checked against the provided `.json` by code, outside the model, and every action is written to a SHA-256 hash-chained trace from which the report is generated without an LLM. Challenge files and tool outputs are treated as untrusted data to resist prompt injection, and the shell runs in a sandbox with no network.

The agent solved **7 of 23 challenges** in 5 of 6 categories (none in pwn), fully autonomously, for about 14 USD of model usage. Its main contribution is a **progress-driven frugal cascade**: a free model works first, and the code, not the model, detects stagnation and escalates to a stronger paid model with a compact state summary. Replaying 107 real trajectories showed no false alarm on the 12 winning runs, 11 of 12 winning flags caught by code in tool output, and 459 false flag candidates rejected outside the LLM. The repository holds exactly what was submitted (transcripts, report, framework source at commit `406b243`, ancillary data) and 143 pytest tests.
