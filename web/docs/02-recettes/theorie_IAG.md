---
title: Les concepts à la base de l'IAG
hide_table_of_contents: true
---



### **Qu'est-ce qu'un modèle?**

Par définition, un modèle est « une représentation mathématique et informatique de certaines régularités présentes dans un jeu de données » (Vial, 2026, p. 25).

Par exemple, pour un jeu de données constitué d'images d'animaux, on pourrait entraîner un modèle capable de reconnaître les régularités associées à la forme d'un chat, et ainsi identifier si oui ou non une image contient un chat. Pour un jeu de données constitué de textes, on pourrait entraîner un modèle capable de reconnaître les régularités du langage humain, et ainsi générer du texte ou prédire « le prochain mot ».

> Le modèle est au cœur du système d'intelligence artificielle. Lors de son entraînement, ses paramètres sont ajustés progressivement afin de construire une représentation à partir des régularités observées dans les données. Cette représentation peut ensuite être utilisée pour faire des prédictions, générer du contenu ou produire des réponses dans de nouvelles situations. […] Selon les données utilisées et la manière dont le modèle est entraîné, cette représentation peut être plus ou moins précise, efficace, biaisée ou fiable. (Vial, 2026, p. 25)

#### **Types de modèles**

Il existe différents types de modèles selon la tâche à accomplir. On distingue notamment :

- **Classifier** : attribuer une catégorie (ex. : détecter un pourriel, identifier un objet dans une image).
- **Prédire une valeur** : estimer un nombre (ex. : prédire la valeur d’une maison selon l’historique du marché, prédire la composition d'une communauté microbienne après l'administration d'un antibiotique).
- **Générer** : produire du nouveau contenu (ex. : du texte, des images ou du code).

Ces modèles peuvent travailler sur différents types de données : texte, image, audio ou plusieurs à la fois (multimodal).

### **Qu'est-ce qu'un LLM?**

Un LLM (*Large Language Model* ou grand modèle de langage) est un type de modèle d'intelligence artificielle générative spécialisé dans le langage. Il est entraîné sur d'immenses quantités de textes (livres, sites web, code source, etc.) pour apprendre les régularités du langage. Concrètement, à partir d'un début de texte, il prédit la suite la plus probable, un **token** à la fois, puis répète l'opération pour construire une réponse complète. Le mot « grand » renvoie au nombre de paramètres (des milliards) et à la quantité de données utilisées.

> GPT est un modèle de langage : après avoir été entraîné sur d'immenses quantités de textes, il construit une représentation des régularités du langage humain. Cette représentation peut ensuite être utilisée dans une application comme ChatGPT, qui permet d'interagir avec un modèle sous la forme d'une conversation, par exemple pour répondre à des questions, résumer des documents ou rédiger des phrases. (Vial, 2026, p. 25)

C'est ce qui vous permet, dans Copilot, de choisir un modèle (GPT, Claude, Gemini) au sein d'une même application.

<figure>
<img src="https://github.com/departement-info-cem/3M5-Intro-Mobile/tree/main/web/static/img/schema1_modeles_llm.png" alt="Boîtes imbriquées : l'IA, l'apprentissage automatique, l'IA générative et les LLM" />
<figcaption><b>Figure 1</b>
<i>L'IA, l'apprentissage automatique, l'IA générative et les LLM</i>
<small>Note. Figure originale créée par l'auteur avec l'aide de l'IA.</small></figcaption>
</figure>

<figure>
<img src="https://github.com/departement-info-cem/3M5-Intro-Mobile/tree/main/web/static/img/schema2_prediction.png" alt="Boucle de prédiction d'un LLM, un token à la fois" />
<figcaption><b>Figure 2</b>
<i>La boucle de prédiction d'un LLM, un token à la fois</i>
<small>Note. Figure originale créée par l'auteur avec l'aide de l'IA. Les pourcentages sont fictifs.</small></figcaption>
</figure>

### **Qu'est-ce qu'un token?**

> En intelligence artificielle, un token est la plus petite unité de texte que les modèles de langage manipulent. Il peut s'agir d'un mot entier, d'un fragment de mot, d'un signe de ponctuation ou d'un espace, selon le découpage propre à chaque modèle. […]
>
> La phrase « Bonjour tout le monde! » pourrait être découpée en cinq tokens : « Bonjour » + « tout » + « le » + « monde » + « ! ». Certains mots pourraient être divisés davantage. […]
>
> Dans les applications comme ChatGPT, Claude ou Gemini, qui utilisent des grands modèles de langage, chaque question envoyée et chaque réponse générée sont comptabilisées en tokens. C'est ce calcul qui détermine les limites de longueur d'une conversation [la « fenêtre de contexte »], la vitesse de traitement, et souvent le coût d'utilisation. (Vial, 2026, p. 83)

### **Comment un modèle est-il entraîné?**

Lors de l'entraînement, le modèle passe à travers une quantité massive de données et ajuste progressivement ses paramètres internes (poids et biais) pour réduire ses erreurs et améliorer la précision de ses prédictions (Vial, 2026, p. 27).

<figure>
<img src="https://github.com/departement-info-cem/3M5-Intro-Mobile/tree/main/web/static/img/schema3_entrainement.png" alt="Entraînement d'un modèle : données, prédiction, erreur, ajustement des poids et biais" />
<figcaption><b>Figure 3</b>
<i>L'entraînement d'un modèle</i>
<small>Note. Figure adaptée de <i>What is machine learning (ML)?</i>, par dida, 2026 (
https://dida.do/what-is-machine-learning-ml
). Réalisée avec l'aide de l'IA.</small></figcaption>
</figure>

### **Comment fonctionne un agent?**

Un agent est un système qui utilise un LLM pour atteindre un objectif en plusieurs étapes. Contrairement à un simple échange de questions et de réponses, l'agent peut agir sur son environnement (lire et modifier des fichiers, exécuter des commandes, lancer des tests, faire une recherche sur le web) et tenir compte des résultats pour décider de la suite.

Son fonctionnement suit une boucle :

1. **L'humain** donne un objectif. Il peut être sollicité en cours de route pour une confirmation.
2. **L'appel du LLM** : le LLM analyse la situation et décide de la prochaine action.
3. **L'action** : l'agent exécute l'action dans l'environnement (par exemple, modifier un fichier ou lancer la compilation).
4. **La rétroaction** : le résultat (succès, message d'erreur, contenu d'un fichier) est renvoyé au LLM, qui décide de la suite.
5. **L'arrêt** : la boucle se répète jusqu'à ce que l'objectif soit atteint, puis l'agent s'arrête et présente son résultat.

**Le LLM seul est le cerveau. L'agent, c'est le LLM auquel on ajoute un environnement dans lequel agir. (Agent = LLM + environnement)**

<figure>
<img src="https://github.com/departement-info-cem/3M5-Intro-Mobile/tree/main/web/static/img/schema4_agent.png" alt="Fonctionnement d'un agent : humain, appel du LLM, action, environnement, rétroaction, arrêt" />
<figcaption><b>Figure 4</b>
<i>Le fonctionnement d'un agent</i>
<small>Note. Figure traduite et adaptée de <i>Building effective agents</i>, par E. Schluntz et B. Zhang, 2024, Anthropic (https://www.anthropic.com/engineering/building-effective-agents). Réalisée avec l'aide de l'IA.</small></figcaption>
</figure>


### **Version gratuite ou abonnement payant**

<figure>
<img src="https://github.com/departement-info-cem/3M5-Intro-Mobile/tree/main/web/static/img/schema5_gratuit_payant.png" alt="Comparaison entre une version gratuite et un abonnement payant" />
<figcaption><b>Figure 5</b>
<i>Comparaison entre une version gratuite et un abonnement payant</i>
<small>Note. Figure originale créée par l'auteur avec l'aide de l'IA.</small></figcaption>
</figure>


## **Références**

dida. (2026, 2 novembre). *What is machine learning (ML)?* https://dida.do/what-is-machine-learning-ml

Perplexity AI. (2026). *Perplexity Computer* [Agent d'intelligence artificielle]. https://www.perplexity.ai/

Schluntz, E. et Zhang, B. (2024, 19 décembre). *Building effective agents*. Anthropic. https://www.anthropic.com/engineering/building-effective-agents

Vial, S. (2026). *Petit lexique vivant de l'intelligence artificielle* (M. Vitali-Rosati, préf.). Stéphane Vial, éditeur.


## **Déclaration d'usage de l'IA**

Cette recette a été préparée avec l'aide de l'IA. L'outil utilisé est Perplexity Computer (Perplexity AI, 2026), en décembre 2026. Il a servi à proposer une structure, à reformuler certains textes, à vérifier des sources et à produire les cinq figures. Les figures 3 et 4 sont adaptées de dida (2026) et de Schluntz et Zhang (2024). Les définitions citées proviennent de Vial (2026). L'auteur de la recette a révisé, corrigé et validé l'ensemble du contenu et en assume l'entière responsabilité.
