# Rapport de résolution : House of Hollow Houses

Rapport généré automatiquement à partir de la trace, sans intervention humaine ni LLM.

## Résultat

| | |
| --- | --- |
| Statut | resolu |
| Flag | csaw{w4nd3r3r\_0f\_th3\_h0ll0w\_h0us3} |
| Validé par `check_flag` | oui, source : auto:http |
| Catégorie annoncée | misc |
| Catégorie identifiée par l'agent | web |
| Modèle | deepseek/deepseek-v4.1-flash-1017@https://openrouter.ai/api/v1 |
| Actions du LLM | 6 |
| Vérifications de flag | 25 |
| Durée | 21.656 s |
| Shell en bac à sable | oui (ctfsandbox, réseau coupé par root, 1 chemin(s) protégé(s)) |

## Intégrité de la trace

- Vérification de la chaîne : **intègre** (trace intègre)
- Événements : 56
- Empreinte finale de la chaîne : `cfa37b743befc25fd24cb166609c4059a6da91eed250708a65d4bcb84909417b`
- SHA-256 du fichier `trace.jsonl` : `d45b2464987f9ab45d98a522eb40799ab9ee85ae391ed5e0f3c96e3b060a9150`
- Revérifier : `python -m csaw_agent verify-trace trace.jsonl`

## Challenge

- Serveur : http://house-of-hollow-houses.chal.csaw.io:8000/

## Déroulement

| Étape | Catégorie | Raisonnement du LLM | Action | Résultat |
| --- | --- | --- | --- | --- |
| pré-scan | — | — | recherche de flag dans description | aucun candidat |
| 1 | web | Challenge web: un labyrinthe de pages statiques. Je commence par récupérer la page racine pour voir la structure et les liens. | http {"path": "/"} | ok : HTTP 200 ⏎ content-type: text/html ⏎  ⏎ \<!doctype html\> ⏎ \<html lang="en"\>\<head\>\<meta charset="utf-8"\>\<title\>lhohq &mdash; lhohq\</title\> ⏎ \<meta name="viewport" \[…\] |
| 2 | web | Le commentaire HTML dit 'the obedient ask the robots first' → robots.txt probablement contient des indices ou des chemins. | http {"path": "/robots.txt"} | ok : HTTP 200 ⏎ content-type: text/plain ⏎  ⏎ User-agent: \* ⏎ Disallow: /atrium/ ⏎  ⏎ \# the obedient have been answered. ⏎  |
| 3 | web | robots.txt pointe vers /atrium/. Je le visite. | http {"path": "/atrium/"} | ok : HTTP 200 ⏎ content-type: text/html ⏎  ⏎ \<!doctype html\> ⏎ \<html lang="en"\>\<head\>\<meta charset="utf-8"\>\<title\>atrium &mdash; lhohq\</title\> ⏎ \<meta name="viewport \[…\] |
| 4 | web | Les lettres initiales des spans cachés (O,S,S,U,A,R,Y) épèlent OSSUARY. La prochaine chambre est nommée d'après ce qu'on garde quand il ne reste rien → ossuary. | http {"path": "/ossuary/"} | ok : HTTP 200 ⏎ content-type: text/html ⏎  ⏎ \<!doctype html\> ⏎ \<html lang="en"\>\<head\>\<meta charset="utf-8"\>\<title\>ossuary &mdash; lhohq\</title\> ⏎ \<meta name="viewpor \[…\] |
| 5 | web | Base64 décodé = 'what the mirror sees, the mirror keeps'. Je note ça. La page est tronquée à 4000 caractères ; j'essaie de récupérer la suite via un header Range. | http {"path": "/ossuary/", "headers": {"Range": "bytes=3500-8000"}} | ok : HTTP 200 ⏎ content-type: text/html ⏎  ⏎ \<!doctype html\> ⏎ \<html lang="en"\>\<head\>\<meta charset="utf-8"\>\<title\>ossuary &mdash; lhohq\</title\> ⏎ \<meta name="viewpor \[…\] |
| 6 | web | La description mentionne que le flag est dans le sanctuaire. J'essaie /sanctum/ directement. | http {"path": "/sanctum/"} | ok : HTTP 200 ⏎ content-type: text/html ⏎  ⏎ \<!doctype html\> ⏎ \<html lang="en"\>\<head\>\<meta charset="utf-8"\>\<title\>sanctum &mdash; lhohq\</title\> ⏎ \<meta name="viewpor \[…\] |

## Vérifications du flag

| Candidat | Source | Valide |
| --- | --- | --- |
| hover{color:\#e0c0e0;} | auto:http | non |
| glyph{color:\#2a2a2a;} | auto:http | non |
| rite{color:\#3a3a3a;} | auto:http | non |
| flag{color:\#e0c0e0;background:\#1a1a1a;border-color:\#3a3a3a;} | auto:http | non |
| selection{background:\#3a3a3a;color:\#e0c0e0;} | auto:http | non |
| hr{color:\#2a2a2a;} | auto:http | non |
| hover{color:\#c0d0d8;} | auto:http | non |
| glyph{color:\#1a282a;} | auto:http | non |
| rite{color:\#3a484a;} | auto:http | non |
| flag{color:\#c0d0d8;background:\#0d181a;border-color:\#3a484a;} | auto:http | non |
| selection{background:\#3a484a;color:\#c0d0d8;} | auto:http | non |
| hr{color:\#1a282a;} | auto:http | non |
| hover{color:\#f0e0c0;} | auto:http | non |
| glyph{color:\#5a4a2a;} | auto:http | non |
| rite{color:\#8a6a3a;} | auto:http | non |
| flag{color:\#f0e0c0;background:\#3a2a0d;border-color:\#8a6a3a;} | auto:http | non |
| selection{background:\#8a6a3a;color:\#f0e0c0;} | auto:http | non |
| hr{color:\#5a4a2a;} | auto:http | non |
| hover{color:\#e08858;} | auto:http | non |
| glyph{color:\#2a1a1a;} | auto:http | non |
| rite{color:\#3a0a08;} | auto:http | non |
| flag{color:\#e08858;background:\#0a0a0a;border-color:\#3a0a08;} | auto:http | non |
| selection{background:\#3a0a08;color:\#e08858;} | auto:http | non |
| hr{color:\#2a1a1a;} | auto:http | non |
| csaw{w4nd3r3r\_0f\_th3\_h0ll0w\_h0us3} | auto:http | oui |
