---
title: "Software Reuse"
layout: post
category: 'veille'
tags: methods
lang: french
ref: software-reuse
doi: 10.1145/130844.130856
link: https://dl.acm.org/doi/10.1145/130844.130856
---

🌱 La réutilisation est plus qu’un sujet de recherche : c’est un marronnier planté en 1968, qu’il serait imprudent de croire stérile près de 60 ans plus tard. En 1992, dans une synthèse du sujet qui a fait date, quatre piliers ont été identifiés :

- L’abstraction, essentielle car, sans « tirer de » (abstractio) la solution d’origine une solution plus générique, aucune réutilisation interne ou externe n’est possible. Cette réutilisation interne consiste parfois simplement à être capable de comprendre le code le lendemain. Sans abstraction solide, les trois autres piliers s’effritent. Une bonne abstraction réduit la distance cognitive, c’est-à-dire l’effort intellectuel nécessaire à sa compréhension puis à son adoption.
- La sélection, qui permet d’identifier les artefacts réutilisables et de les étiqueter afin de les faire correspondre à une classe de problèmes.
- La spécialisation, qui permet d’instancier une solution générique afin de répondre à un nouveau problème.
- L’intégration, qui consiste à faire interopérer le logiciel avec le module ou le snippet qu’il réutilise.

🧱 La première source de réutilisation de code n’est pas le copié-collé, mais l’utilisation de langages de haut niveau. Qu’est-ce qu’un langage de haut niveau ? C’est notamment l’encapsulation de patterns assembleur que devaient écrire les programmeurs de jadis. Le développeur contemporain ne réécrit plus ces mécanismes : il manipule des abstractions qui les encapsulent.

📋 La seconde est la plus évidente : la récupération de snippets. Ranger les LLM dans cette catégorie n’a rien d’abusif : ils pratiquent une forme élaborée de ce noble sport. Le principal inconvénient de la récupération est le manque de familiarité avec un morceau de code placé sous notre responsabilité. Ne pas connaître intimement le code source de son langage de programmation préféré est normal : cela n’empêche pas de l’utiliser, car nous n’avons pas la responsabilité de le maintenir. Un code récupéré et intégré in situ, lui, doit être maintenu. Ce qui est gagné en nombre de frappes au clavier compense-t-il ce qui est perdu en connaissance et donc en vélocité lors de la maintenance ? Cette question est centrale, LLM ou pas.

📦 La troisième forme a pris son envol avec Internet et les outils de gestion de paquets logiciels : ce sont les dépendances. Nous ne les maintenons pas, c’est un bon point. Toutefois, nous devons les intégrer, donc adapter notre code à une dépendance que nous avons peu de chances de faire évoluer selon nos besoins. C’est à prendre ou à laisser. Ensuite, il y a la confiance : la dépendance peut être vulnérable, changeante, voire buggée. Enfin, rien ne dit qu’elle ne dépend pas elle-même d’autres dépendances, avec tous les problèmes que cela pose.

🧪 Les quatre approches suivantes tentent de générer une application à partir de spécifications de haut niveau. Chacune vient « patcher » les limites de la précédente. Je laisse au lecteur le plaisir de les découvrir dans le papier, car il y a un réel intérêt historique. Ces approches survivent dans les outils low-code, aujourd'hui largement concurrencés par les LLM.

🏗️ Ce papier s'achève sur les architectures logicielles, qui marquent un changement de paradigme. L’architecture ne cherche pas à réutiliser des algorithmes ou des structures de données, mais à orchestrer des sous-systèmes spécialisés au sein d’un ensemble plus grand. Le sous-système n’est pas dupliqué pour en recycler les pièces : il est appelé par des utilisateurs très différents, dont il devient une dépendance. Il forme une boîte noire dont les utilisateurs ne connaissent que l’interface : c’est donc un module.

🤖 Les LLM, capables de produire à l’infini des variantes de code, sont-ils la prochaine étape de la réutilisation logicielle ? Ils semblent avoir hérité d’un peu de chacune des techniques présentées dans cet article, avec leurs avantages comme leurs inconvénients.

SOURCE

Krueger, Charles W. “Software Reuse.” ACM Computing Surveys 24, no. 2 (1992): 131–183. DOI:10.1145/130844.130856