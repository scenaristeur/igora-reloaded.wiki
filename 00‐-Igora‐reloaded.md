# Igora-reloaded

L'émergence récente des outils d'Intelligence Artificielle Générative apporte d'énormes possibilités et opportunités, mais aussi de nombreuses questions et interrogations. 
La première question étant pour beaucoup la sécurité des informations que l'on fournit à ces outils. 

Dans cet objectif, [Igora-reloaded](https://github.com/scenaristeur/igora-reloaded) s'inspire du projet [Igora](https://github.com/scenaristeur/igora) pour mettre à disposition des employés d'une organisation, des Larges Modèles de Langages (LLM qui sont au cœur de l'ia générative) au sein de cette organisation en utilisant des outils OpenSource.

Techniquement, l’élément principal d'Igora-reloaded et un serveur API, pouvant être appelé par les différentes applications métier de l'organisation. 
Cette API prend en charge l'identification/authentification de l'utilisateur, et son contexte d'utilisation, pour lui fournir le service approprié (stockage de l'historique des interactions, appel à des équipes d'agents intelligents,...). Derrière ce serveur API, plusieurs LLM sont disponibles en fonction du besoin de l'employé : génération de texte, traduction, résumé, analyse, rapport, recherche dans les documents de l'organisation et synthèse...

Continuons la visite, commençons par jeter un oeil sur [L'emergence-des-LLM](https://github.com/scenaristeur/igora-reloaded/wiki/01%E2%80%90-L'emergence-des-LLM-(Large-Mod%C3%A8le-de-Langage))