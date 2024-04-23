Loin de nous l'idée de vouloir masquer les travaux des différents chercheurs qui nous ont permis d'en arriver, là aujourd'hui, mais pour rester simple et concis, nous allons démarrer cette petite histoire de l'émergence des LLM, par la mise à disposition par OpenAi de [ChatGPT](https://fr.wikipedia.org/wiki/OpenAI#ChatGPT) en novembre 2022. 

C'est la première fois que la plupart d'entre nous a entendu parler de [Modèle de Langage](https://fr.wikipedia.org/wiki/Mod%C3%A8le_de_langage) ou LLM.
 
On a alors pu pour la première fois discuter avec une "intelligence artificielle". 

Entre guillemets, évidemment car l'outil mis à notre disposition peut nous apparaître effectivement "intelligent", et sous certains aspects donner l'illusion que l'on est en présence d'une intelligence qui "réfléchit" ou "pense", mais ce n'est pas le cas. 

Cette vidéo de [Science Etonnante](https://www.youtube.com/watch?v=CsQNF9s78Nc) permet de faire la clarté sur la manière dont une intelligence artificielle comprend notre langage.

Ce qui se cache derrière, ce sont en fait des probabilités statistiques. Le rôle d'un modèle de langage (ou LLM) est de prédire statistiquement le mot le plus probable qui vient à la suite d'une suite déjà connue de mots. 

Pour ce faire, le modèle de langage a été "alimenté" ou "entrainé" avec des milliards de documents, et sources différentes, pages internet... Et c'est ce qui va déterminer les "compétences du modèle".
Par exemple, on trouve aujourd'hui (23/04/2024) 617 331 modèles sur HuggingFace qui héberge des modèles opensource ainsi que des datasets ( jeux de données pour les entrainer). Ces modèles peuvent être utiliser pour générer des images, reconnaître des voix dans une conversation, mais restons concentrés sur [les LLM qui permettent de générer du texte](https://huggingface.co/models?pipeline_tag=text-generation&sort=trending) il s sont déjà plus de 83000 !

Soyez indulgents ! Ne m'en veuillez pas s'il m'arrive parfois de divaguer, ce domaine est tellement frétillant, et en expansion tellement vertigineuse, qu'il est difficile de garder les pieds sur Terre et d'y voir clair, et comme déjà évoqué dans [ce cours d'introduction sur Igora](https://scenaristeur.github.io/igora/docs/Cours/introduction), les informations sont très volatiles, ce qui est vrai aujourd'hui, ne le sera peut être plus ou sera remplacer dans 3 mois... Pour preuve, Llama3 (de Meta) que je n'ai pas encore testé qui est sorti il y a moins d'une semaine https://www.lebigdata.fr/meta-llama-3 ... Et chaque nouveau modèle prétend écraser les compétences de ceux déjà en place... 


# LLM OpenSource : Llama
Mais avant d'explorer Llama3, revenons sur [Llama](https://fr.wikipedia.org/wiki/LLaMA) que Meta (anciennement Facebook) a choisit de mettre à disposition de manière OpenSource ou presque, pour permettre d'utiliser un LLM indépendamment d'OpenAi qui propose un service payant et peu transparent.

Jusqu'alors, pour utiliser un llm ou une ia (vous avez maintenant capté la nuance), on pouvait soit chatter avec ChatGPT, soit utiliser [l'API d'OpenAI](https://openai.com/blog/openai-api/) (payante) , pour intégrer un ChatGTP dans une application.

La mise a disposition de Llama en Opensource a vu émerger concomitamment, la création d'outils tels que [llama-cpp](https://github.com/ggerganov/llama.cpp) pour permettre l'utilisation d'inférence (c'est le terme employé) de LLM. 

Dans la foulée, d'autres outils, avec chacun leur spécificité ont permis d'utiliser des LLM en local : LocalAI, Ollama, FastLLM, LLMSTudio...
Cette technologie devient accessible à tout le monde, et contrairement à l'entrainement qui nécessite encore l'utilisation de carte graphique puissante (GPU), l'inférence (utilisation des LLM) peut très bien se dérouler, sur un ordinateur grand public pour un prix raisonnable.
Et nous allons voir comment dans le prochain chapitre. 

Pour continuer à explorer l'intelligence artificielle des LLMs, et comprendre comment chacun peut l'utiliser, attaquons nous au chapitre suivant qui sera un peu plus technique, mais totalement abordable : 
[02- Un LLM en local](https://github.com/scenaristeur/igora-reloaded/wiki/02%E2%80%90-Un-LLM-en-local)












