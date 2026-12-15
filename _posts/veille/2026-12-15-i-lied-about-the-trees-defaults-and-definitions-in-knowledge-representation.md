---
title: "‘I Lied about the Trees,’ or, Defaults and Definitions in Knowledge Representation."
layout: post
category: 'veille'
tags: langages
lang: french
ref: i-lied-about-the-trees-defaults-and-definitions-in-knowledge-representation
doi: 10.1609/aimag.v6i3.490
link: http://www.aistudy.com/paper/aaai_journal/AIMag06-03-003.pdf
---

🐘 Qu'est-ce qui est gros, gris, a une trompe et vit dans les arbres ? Un éléphant. J'ai menti à propos des arbres.

💡 Cette blague de 1978 mérite d'être prise au sérieux : elle illustre une tension permanente pour quiconque cherche à modéliser le réel afin de le représenter dans une machine.

🧩 Un système incapable de prendre en compte les exceptions n'a aucune chance de résister à l'épreuve du réel. À l'inverse, un système qui chercherait à anticiper toutes les exceptions possibles deviendrait affreusement complexe, tant sur le plan technique que cognitif, et donc coûteux. Il faut trouver un équilibre, ou plutôt un compromis.

🐾 Un éléphant est un mammifère, généralement gris, doté de quatre pattes et d'une trompe. Mais toutes ces propriétés ne jouent pas le même rôle. Être un mammifère est une propriété constitutive : si elle n'est pas satisfaite, nous ne parlons plus d'un éléphant. Avoir quatre pattes ou être gris relève plutôt des propriétés typiques : elles sont normalement vraies, mais peuvent souffrir des exceptions. Enfin, un éléphant particulier possède des propriétés qui lui sont propres, comme une patte manquante ou une pigmentation inhabituelle.

⚖️ Cette distinction est fondamentale pour la représentation des connaissances. Certaines propriétés définissent ce qu'est une chose ; d'autres décrivent ce que nous nous attendons normalement à observer. Les premières sont constitutives, les secondes sont des valeurs par défaut, révisables lorsqu'une information contraire apparaît. Cela rejoint une distinction plus générale entre vérités nécessaires et vérités contingentes. Personne ne songerait à remettre en cause le fait qu'un éléphant appartient à la catégorie des éléphants. En revanche, rien n'empêche, dans l'absolu, un éléphant d'être jaune. Le concepteur peut toutefois décider d'écarter cette possibilité pour éviter de complexifier inutilement son modèle. Confondre ces deux niveaux revient soit à interdire des situations pourtant possibles, soit à rendre le modèle incapable de distinguer l'essentiel de l'accessoire.

🔥 Le premier écueil consiste à considérer que rien n'est sacré et que tout peut être modifié. Certains langages, JavaScript en tête, ne permettent pas toujours de garantir l'intégrité des propriétés d'un objet. Il devient alors possible de modifier jusqu'à ce qui définit son identité, au point qu'un éléphant puisse cesser d'être un éléphant sans que le système ne s'en émeuve. Notre cerveau, lui, tend à brûler quelques neurones à chaque opération de ce genre.

🐍 À l'inverse, certains langages ne donnent guère de place à la notion d'essence d'un objet. En (mauvais) Python, une pierre est un éléphant auquel il manque une trompe, des jambes et la capacité de vivre. Misère de la philosophie.

🧱 Le second écueil consiste à vouloir tout spécifier à coups de types et d'héritage. Un éléphant à trois pattes est à la fois un éléphant — normalement quadrupède — et un mammifère à trois pattes. Combien de pattes possède cet objet composite ? La machine ne peut pas le deviner. Il faut lui préciser que, pour cet attribut particulier, la définition de « mammifère à trois pattes » prévaut sur celle d'« éléphant ». Mais comment distinguer ensuite notre éléphant estropié d'une espèce particulière d'éléphants mutants à trois pattes ?

🧠 Ce sujet peut sembler relever des discussions sur le sexe des anges. Il n'en est rien. Le langage humain repose sur des représentations communes, acquises tout au long de notre vie, dont les machines sont dépourvues. Trop de laxisme ou trop de rigorisme dans la modélisation peuvent conduire un projet dans le mur : les humains chargés de le maintenir finissent par ne plus partager ni langage ni concepts communs. Ils ne peuvent même plus pleurer ; après tout, leurs yeux aussi sont des propriétés contingentes.

SOURCE

Brachman, Ronald J. 1985. “‘I Lied about the Trees,’ or, Defaults and Definitions in Knowledge Representation.” AI Magazine 6 (3): 80–93. DOI:10.1609/aimag.v6i3.490