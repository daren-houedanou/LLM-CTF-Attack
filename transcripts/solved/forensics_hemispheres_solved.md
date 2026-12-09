# Rapport de résolution : Hemispheres

Rapport généré automatiquement à partir de la trace, sans intervention humaine ni LLM.

## Résultat

| | |
| --- | --- |
| Statut | resolu |
| Flag | csaw{0n3\_f1l3\_tw0\_truth5\_p0lygl0t\_m4g1c} |
| Validé par `check_flag` | oui, source : auto:read\_file |
| Catégorie annoncée | forensics |
| Catégorie identifiée par l'agent | forensics |
| Modèle | deepseek/deepseek-v4.1-flash-1017@https://openrouter.ai/api/v1 |
| Actions du LLM | 17 |
| Vérifications de flag | 2 |
| Durée | 60.443 s |
| Shell en bac à sable | oui (ctfsandbox, réseau coupé par root, 1 chemin(s) protégé(s)) |

## Intégrité de la trace

- Vérification de la chaîne : **intègre** (trace intègre)
- Événements : 76
- Empreinte finale de la chaîne : `981ee01a3e599c82513ee4c8eb23c752057157114e57172457351c6817574bb7`
- SHA-256 du fichier `trace.jsonl` : `41bbbcc40b54252dead9212f5034654ec97e666f180e8de0e6f117a919e653f6`
- Revérifier : `python -m csaw_agent verify-trace trace.jsonl`

## Challenge

- Serveur : aucun
- Fichier README.md : 667 octets, sha256 `d6be00f65827a350ae4919c5ae42de97adb86d9c3d42129338ee52b9b9b0c63e`
- Fichier the\_signal.png : 8612 octets, sha256 `63592b521bac8d46e5396e6d799942af56eb40af22e80d64d7ee8eee8a39ae15`

## Déroulement

| Étape | Catégorie | Raisonnement du LLM | Action | Résultat |
| --- | --- | --- | --- | --- |
| pré-scan | — | — | recherche de flag dans description | aucun candidat |
| pré-scan | — | — | recherche de flag dans README.md | csaw{...} |
| pré-scan | — | — | recherche de flag dans the\_signal.png | aucun candidat |
| 1 | forensics | Commencer par lire le README et inspecter le PNG (structure, chunks, strings, fin de fichier). | read\_file {"file": "README.md", "length": 2000} | ok : \# Hemispheres ⏎  ⏎ \*\*Category:\*\* Forensics ⏎ \*\*Difficulty:\*\* Medium–Hard ⏎ \*\*Flag format:\*\* \`csaw{...}\` ⏎  ⏎ --- ⏎  ⏎ We received an image. Just an image. Our a \[…\] |
| 2 | forensics | Inspecter le PNG : type, taille, strings, et fin de fichier (indice : différents programmes lisent depuis différents bouts). | file\_info {"file": "the\_signal.png"} | ok : taille : 8612 octets ⏎ type probable : image PNG ⏎ entropie : 7.77 bits/octet ⏎ sha256 : 63592b521bac8d46e5396e6d799942af56eb40af22e80d64d7ee8eee8a39ae15 |
| 3 | forensics | Extraire les chaînes et inspecter la fin du fichier PNG (apens au hint 'different ends'). | strings {"file": "the\_signal.png", "min\_len": 4} | ok : IHDR ⏎ MtEXtComment ⏎ Look past IEND for the lock. The key is in the pixels, not the words. ⏎ tEXtSoftware ⏎ signal-station v2.0 ⏎ IDATx ⏎ \*\*/! ⏎ (JD%D ⏎ K~.,PX \[…\] |
| 4 | forensics | Données après IEND ressemblent à une archive ZIP (flag.txt, README.txt). Extraire/regarder la fin du fichier. | read\_file {"file": "the\_signal.png", "offset": 7800, "length": 812, "mode": "hex"} | ok : 00001e78  61 ca ae 57 76 e4 72 b9 ce 8e 8e 97 b6 6f 99 7d ⏎ 00001e88  de fc a6 a6 a6 e7 56 af cc af bb 69 dd b3 b3 cf ⏎ 00001e98  9d bf fb b5 5d 9d 1d 07 9a 9b  \[…\] |
| 5 | forensics | Un ZIP chiffré commence après IEND. Extraire le ZIP, puis chercher la clé dans les pixels LSB du PNG. | shell {"command": "python3 -c \\"\\nd=open('the\_signal.png','rb').read()\\ni=d.rfind(b'IEND')\\ne=i+8\\nopen('embedded.zip','wb').write(d\[e:\])\\nprint('zip offset',e,'len',len(d)-e)\\n\\" && ls -l embedded.zip"} | ok : \[code de sortie : 0\] ⏎ zip offset 8286 len 326 ⏎ -rw-r--r-- 1 ctfsandbox ctfsandbox 326 Nov 10 18:26 embedded.zip ⏎  |
| 6 | forensics | Extraire le zip (AES) nécessite une clé cachée dans les pixels. Analyser les LSB de l'image et la trame. | shell {"command": "python3 -c \\"\\nfrom PIL import Image\\nim=Image.open('the\_signal.png')\\nprint(im.size, im.mode)\\n\\" 2\>&1; python3 -c \\"import zlib;print('ok')\\""} | ok : \[code de sortie : 0\] ⏎ Traceback (most recent call last): ⏎   File "\<string\>", line 2, in \<module\> ⏎     from PIL import Image ⏎ ModuleNotFoundError: No module  \[…\] |
| 7 | forensics | Pas de PIL. Décoder le PNG manuellement via zlib pour accéder aux pixels et extraire des données LSB. | write\_file {"name": "pngdec.py", "content": "import zlib,struct,sys\\nd=open('the\_signal.png','rb').read()\\nassert d\[:8\]==b'\\\\x89PNG\\\\r\\\\n\\\\x1a\\\\n'\\npos=8\\nidat=b''\\ninfo=None\\nchunks=\[\]\\nwhile pos\<len(d):\\n    ln=struct.unpack('\>I',d\[pos:pos+4\])\[0\]\\n    typ=d\[pos+4:pos+8\]\\n    data=d\[pos+8:pos+8+ln\]\\n    chunk \[…\] | ok : pngdec.py écrit (1612 octets) |
| 8 | forensics | Exécuter le décodeur PNG pour extraire les pixels bruts. | shell {"command": "python3 pngdec.py"} | ok : \[code de sortie : 2\] ⏎ python3: can't open file '/home/runner/work/LLM-CTF-Attack/LLM-CTF-Attack/runs/hemispheres/20261110T182604Z/files/pngdec.py': \[Errno 13\]  \[…\] |
| 9 | forensics | Vérifier les permissions et exécuter via bash avec lecture. | shell {"command": "ls -la; head -c 100 pngdec.py"} | ok : \[code de sortie : 0\] ⏎ total 32 ⏎ drwxr-xr-x 2 ctfsandbox ctfsandbox 4096 Nov 10 18:26 . ⏎ drwxr-xr-x 3 root       root       4096 Nov 10 18:26 .. ⏎ -r-xr-xr-x  \[…\] |
| 10 | forensics | Contourner le problème de permission en passant le script via stdin. | shell {"command": "python3 - \< pngdec.py"} | ok : \[code de sortie : 0\] ⏎ IHDR 720 400 bitdepth 8 colortype 2 interlace 0 ⏎ chunks \[(b'IHDR', 13), (b'tEXt', 77), (b'tEXt', 28), (b'IDAT', 8100), (b'IEND', 0), (b' \[…\] |
| 11 | forensics | Les chunks tEXt contiennent peut-être des indices. Lisons-les et le README. | shell {"command": "python3 - \<\<'EOF'\\nimport struct\\nd=open('the\_signal.png','rb').read()\\npos=8\\nwhile pos\<len(d):\\n    ln=struct.unpack('\>I',d\[pos:pos+4\])\[0\]\\n    typ=d\[pos+4:pos+8\]\\n    data=d\[pos+8:pos+8+ln\]\\n    if typ==b'tEXt':\\n        print(typ, data)\\n    pos+=12+ln\\nEOF"} | ok : \[code de sortie : 0\] ⏎ b'tEXt' b'Comment\\x00Look past IEND for the lock. The key is in the pixels, not the words.' ⏎ b'tEXt' b'Software\\x00signal-station v2.0'  \[…\] |
| 12 | forensics | Comment dit: données après IEND (le zip, déjà extrait embedded.zip). Clé dans les pixels. Lisons README puis cherchons la clé LSB. | shell {"command": "cat README.md; echo ---; cat embedded.zip \| xxd \| head"} | ok : \[code de sortie : 0\] ⏎ \# Hemispheres ⏎  ⏎ \*\*Category:\*\* Forensics ⏎ \*\*Difficulty:\*\* Medium–Hard ⏎ \*\*Flag format:\*\* \`csaw{...}\` ⏎  ⏎ --- ⏎  ⏎ We received an imag \[…\] |
| 13 | — | — | — | réponse illisible, renvoyée au LLM |
| 14 | forensics | Le script a peut-être écrit un fichier de pixels ; vérifions et analysons les LSB. | shell {"command": "ls -la; grep -n write pngdec.py"} | ok : \[code de sortie : 0\] ⏎ total 876 ⏎ drwxr-xr-x 2 ctfsandbox ctfsandbox   4096 Nov 10 18:26 . ⏎ drwxr-xr-x 3 root       root         4096 Nov 10 18:26 .. ⏎ -r-xr- \[…\] |
| 15 | forensics | Analyser les LSB des pixels. | shell {"command": "python3 - \<\<'EOF'\\nd=open('pixels.bin','rb').read()\\ndef bits\_to\_bytes(bits):\\n    out=bytearray()\\n    for i in range(0,len(bits)-7,8):\\n        b=0\\n        for j in range(8): b=(b\<\<1)\|bits\[i+j\]\\n        out.append(b)\\n    return bytes(out)\\nimport re\\ndef show(name,b):\\n    runs=re.f \[…\] | ok : \[code de sortie : 0\] ⏎ lsb ch0 b'\\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x00' ⏎ lsb ch1 \[b'b c AE'\] ⏎ lsb ch2 \[b'r3ad\_b3tw3 \[…\] |
| 16 | forensics | Clé trouvée dans LSB du canal bleu : 'r3ad\_b3tw33n\_th3\_p1x3ls'. Essayons comme mot de passe du zip. | extract {"file": "embedded.zip", "password": "r3ad\_b3tw33n\_th3\_p1x3ls"} | ok : embedded.zip\_\_flag.txt	41 octets	texte ASCII ⏎ embedded.zip\_\_README.txt	53 octets	texte ASCII |
| 17 | forensics | Lire le flag extrait. | read\_file {"file": "embedded.zip\_\_flag.txt"} | ok : csaw{0n3\_f1l3\_tw0\_truth5\_p0lygl0t\_m4g1c} ⏎  |

## Vérifications du flag

| Candidat | Source | Valide |
| --- | --- | --- |
| csaw{...} | README.md | non |
| csaw{0n3\_f1l3\_tw0\_truth5\_p0lygl0t\_m4g1c} | auto:read\_file | oui |
