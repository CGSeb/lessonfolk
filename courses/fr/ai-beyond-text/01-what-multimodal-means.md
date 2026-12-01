---
id: ai-beyond-text/01-what-multimodal-means
title: "Au-delà du texte : ce qu’est une IA multimodale"
level: beginner
estimatedMinutes: 15
objectives:
  - Expliquer simplement ce que veut dire une IA « multimodale »
  - Distinguer ce qu’un outil d’IA peut recevoir de ce qu’il peut produire
  - Reconnaître que les forces et les faiblesses du texte valent aussi pour l’image, le son et la vidéo
prerequisites: []
---

## Key ideas
1. **Une « modalité » est un type d’information** : texte, image, son (parole, musique) et
   vidéo. Un outil d’IA est dit *multimodal* quand il sait travailler avec plusieurs d’entre
   elles, par exemple lire une photo et répondre par écrit, ou transformer ce que vous dites à
   voix haute en résumé écrit.
2. **Ce qui entre n’est pas ce qui sort.** Certains outils *comprennent* une modalité (ils
   savent lire une photo, écouter un enregistrement), d’autres la *génèrent* (ils fabriquent une
   image, une voix, un clip vidéo), et certains font les deux. Un assistant qui décrit votre
   photo ne sait pas forcément en dessiner une, et un générateur d’images ne sait pas forcément
   répondre à des questions. Regardez ce que votre outil accepte et ce qu’il peut rendre.
3. **Sous le capot, c’est la même idée que pour le texte.** Le modèle a appris des motifs à
   partir d’un très grand nombre d’exemples : des images avec leur légende, des enregistrements
   avec leur transcription, des vidéos avec leur description. Il prédit ensuite ce qui
   correspond à votre demande. Il ne « voit » pas et n’« entend » pas comme une personne : il
   reconnaît des motifs appris.
4. **Les mêmes réflexes s’appliquent donc.** Un modèle multimodal peut se tromper avec
   assurance, comme un modèle de texte (vu dans Utiliser l’IA en toute sécurité et avec
   discernement) : il peut mal lire un panneau sur une photo, mal entendre un nom ou dessiner un
   détail que personne n’a demandé. Une demande claire marche toujours mieux qu’une demande vague
   (vu dans Les bases du prompting), et tout ce qui compte mérite encore d’être vérifié.
5. **Souvent, plusieurs outils travaillent ensemble.** Un « assistant vocal » peut transformer
   votre voix en texte, envoyer ce texte à un modèle de langage, puis lire la réponse avec une
   voix de synthèse. Un assistant de chat peut confier votre demande d’image à un modèle d’images
   distinct. Le savoir aide à deviner d’où vient une erreur : un mot mal entendu, une demande mal
   comprise ou un dessin raté.

## Teaching notes
- Commencez par demander à l’apprenant quelles fonctions d’IA hors texte il a déjà croisées :
  la recherche dans ses photos, les sous-titres automatiques, un assistant vocal, une image
  faite par l’IA, un bouton « décrire cette image ». Construisez la leçon sur ses exemples.
- Analogie qui marche : un traducteur qui lit plusieurs langues mais n’en écrit qu’une.
  Comprendre une modalité et la produire sont deux compétences différentes : un outil peut avoir
  l’une sans l’autre.
- Idée reçue fréquente : « s’il décrit ma photo, il voit ce que je vois ». Il lit des motifs,
  et il peut manquer ou inventer des détails, surtout les petits textes, les comptages et les
  positions (leçon 2).
- Idée reçue fréquente : « les images et les voix de l’IA sont des enregistrements de quelque
  chose de réel ». Ce sont des prédictions : de nouvelles images et de nouveaux sons qui
  correspondent à la demande, d’où le fait qu’ils peuvent paraître vrais tout en étant faux.
- Avec un apprenant expérimenté, passez vite sur les idées 1 à 3 et consacrez le temps à
  l’idée 5 : demandez-lui d’où pourrait venir la mauvaise réponse d’un assistant vocal.
- Restez indépendant des outils : les fonctions et les noms changent vite. Dites « votre
  assistant » ou « un générateur d’images » plutôt que de nommer un produit.

## Check your understanding
1. Avec vos mots, que veut dire « multimodal » pour un outil d’IA ?
   Good answer: il sait travailler avec plus d’un type d’information (texte, image, son, vidéo), par exemple lire une image ou écouter de la parole, pas seulement du texte.
2. Un ami vous dit : « Mon assistant a parfaitement décrit ma photo de vacances, il pourra sûrement me faire une affiche aussi. » Que lui répondez-vous ?
   Good answer: comprendre des images et en générer sont deux capacités différentes ; un outil peut avoir l’une sans l’autre, donc il faut vérifier si son outil sait générer des images.
3. Pourquoi faut-il quand même vérifier ce qu’une IA multimodale vous dit d’une image ou d’un enregistrement ?
   Good answer: elle prédit à partir de motifs appris et ne voit ni n’entend comme une personne, donc elle peut se tromper avec assurance, en lisant mal ou en inventant des détails, comme un modèle de texte.
4. Vous demandez à un assistant vocal « À quelle heure est mon vol pour Lyon ? » et il vous répond à propos d’un vol pour Lille. Citez deux endroits de la chaîne où l’erreur a pu se produire.
   Good answer: deux parmi : l’étape de transcription a mal entendu « Lyon » ; le modèle de langage a mal compris ou cherché la mauvaise information ; l’information qu’il a utilisée était fausse. Mentionne que plusieurs outils sont enchaînés.

## Completion criteria
L’apprenant a répondu correctement aux questions 1, 2 et 4 (avec de l’aide si besoin), et à la
question 3 il explique que le modèle prédit à partir de motifs et peut se tromper.

## Going further
- Les sous-titres automatiques et la description d’images comme outils d’accessibilité :
  comment les personnes malvoyantes ou malentendantes se servent de l’IA multimodale au
  quotidien.
