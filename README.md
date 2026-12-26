# Qaṣâ’id des Cheikhs : les voix

Ce dépôt fait entendre, vers par vers, les qaṣâ’id de l’application [TURÂTH](https://github.com/bayeousmane1/turath). L’application n’en embarque aucune : elle demande ici le vers que l’on touche, et le garde pour l’écouter sans Internet.

| Fichier | Contenu |
|---|---|
| `catalogue.json` | La liste des qaṣâ’id : titre, cheikh, voix, durées, poids réels et empreintes |
| `qasaid/` | Une fiche par qaṣîda : son texte et sa source, puis, pour chaque voix, ses repères, sa source et l’accord de diffusion |
| `voix/` | Un enregistrement par voix, coupé aux débuts de vers |
| `.github/workflows/atelier.yml` | L’atelier : une machine de GitHub cale les voix envoyées depuis l’application, les rend à écouter, puis publie ce que l’oreille a accepté |

Les entrées « Le jardin au matin » et « La barque du pêcheur » sont un jeu d’essai : textes d’essai et sons de synthèse. Elles servent à vérifier un appareil, et ne sont ni des qaṣâ’id ni des récitations.

Le nom de chaque fichier porte l’empreinte de son contenu, et l’application refuse ce qui ne lui correspond pas : rien ne se modifie à la main. L’outil qui prépare et contrôle ces fichiers est décrit dans [docs/QASAID.md](https://github.com/bayeousmane1/turath/blob/atelier-0.9/docs/QASAID.md). L’atelier a son guide : [docs/ATELIER.md](https://github.com/bayeousmane1/turath/blob/atelier-0.9/docs/ATELIER.md).

Chaque enregistrement est publié avec l’accord indiqué dans sa fiche, pour l’écoute dans TURÂTH. Pour tout autre usage, demande-le aux personnes concernées.
