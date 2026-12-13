# Texte oral — « Ontology Generation using Large Language Models »

Lippolis, Saeedizade, Keskisärkkä, Zuppiroli, Ceriani, Gangemi, Blomqvist, Nuzzolese — ESWC 2025.

- **Durée visée** : environ 14 min 40 s, démo comprise, ce qui laisse une marge sur les 15 minutes.
- **Répartition** : l’orateur **A** (Lucas Lamiss) présente le contexte et la solution, puis les forces, les limites et la conclusion. L’orateur **B** (Bastien Teisseire) présente l'état de l'art, les résultats et la lecture critique sous l'angle des cours. La démo se fait à deux.
- **Rythme** : environ 130 à 140 mots par minute. Le temps cumulé est indiqué entre crochets.
- *En italique* : les gestes et indications de scène.
- **Si l'on prend du retard** : la slide 9 peut se réduire à sa dernière phrase et l'étape 4 de la démo peut être sautée, ce qui fait gagner environ 1 minute.

---

## Partie 1 — Problématique (A, ≈ 2 min 35)

### Slide 1 · Titre — A · 0:30 [0:30]

Bonjour à tous. Nous allons vous présenter *Ontology Generation using Large Language Models*, publié à l'ESWC 2025.

Les auteurs sont les équipes de Bologne, avec Gangemi et Nuzzolese, et de Linköping, avec Eva Blomqvist : ce sont eux qui ont proposé eXtreme Design et les Ontology Design Patterns vus en cours.

Leur question : un LLM peut-il écrire un brouillon d'ontologie OWL à partir de user stories et de questions de compétence ?

### Slide 2 · Plan — A · 0:15 [0:45]

Nous verrons la problématique, la solution, le positionnement, les résultats et notre regard critique, puis une courte démo sur les ontologies que les auteurs ont publiées.

### Slide 3 · Problématique — A · 0:40 [1:25]

Concevoir une ontologie coûte cher. Il faut connaître le domaine et savoir modéliser en OWL. Les méthodologies vues en cours, Methontology, NeOn, eXtreme Design ou LOT, encadrent le travail mais ne l'automatisent pas. Tout reste essentiellement manuel, et créer, relire et valider des axiomes est long et cognitivement coûteux.

*(montrer l'encadré sombre)* L'hypothèse des auteurs : un LLM bien guidé peut produire un **brouillon** qui fait gagner du temps, sans remplacer l'ontologue. Ils se limitent volontairement au prompt engineering, sans fine-tuning : c'est simple à mettre en place et facile à faire évoluer.

### Slide 4 · Notions — A · 0:50 [2:15]

Trois notions pour la suite.

La **user story** est un récit du domaine : « Fabio Bianchi est un acteur italien employé au théâtre depuis mai 2004. »

La **question de compétence**, ou CQ, est une question à laquelle l'ontologie doit répondre : « Quand tel acteur a-t-il commencé à travailler pour tel théâtre ? »

La **CQ verification** : une CQ est dite modélisée si l'on peut écrire la requête SPARQL qui y répond. *(montrer le code)* Ici, il faut une classe Employment et deux propriétés. Retenez que ce critère vérifie la présence du vocabulaire, pas la qualité de la modélisation.

Enfin, la catégorie de CQ la plus fréquente est la « réification » : des relations n-aires, souvent datées.

### Slide 5 · Questions de recherche — A · 0:20 [2:35]

Trois questions : jusqu'où un LLM satisfait-il les exigences ? Comment évaluer une ontologie générée ? Quelles sont ses forces et faiblesses typiques ? La deuxième contient selon nous à la fois l'apport le plus intéressant et le point le plus discutable de l'article.

---

## Partie 2 — Solution (A, ≈ 2 min 25)

### Slide 6 · Deux techniques — A · 1:10 [3:45]

Les deux techniques de prompting traitent **une CQ à la fois**.

*(bande bleue)* **Memoryless CQbyCQ** reprend la technique CQbyCQ de l'ESWC 2024, sans mémoire. Pour chaque CQ, le modèle reçoit la story et la question, avec un persona d'ontologue, des rappels sur la syntaxe Turtle et une liste de pièges à éviter, mais il ne voit ni les autres CQ ni l'ontologie déjà construite. On fusionne les fichiers à la fin. Le contexte est réduit d'environ 60 %, car selon les auteurs un contexte long distrait le modèle, et de petits chevauchements entre fichiers se corrigent plus facilement que des incohérences.

*(bande orange)* **Ontogenia** combine un prompting *métacognitif* (le modèle doit comprendre, critiquer et évaluer sa confiance) avec eXtreme Design : le prompt contient des Ontology Design Patterns, et l'ontologie produite à l'étape *i* est réinjectée à l'étape *i+1*. La procédure compte neuf étapes, de l'analyse de la CQ jusqu'au test avec des individus.

### Slide 7 · Comparaison — A · 0:35 [4:20]

Ce tableau résume ce qui distingue les deux prompts : la mémoire, la stratégie, l'injection de patrons, la demande de labels et de propriétés inverses, la liste de pièges et le traitement des relations n-aires.

*(montrer la phrase en bas)* Première remarque critique : les deux prompts diffèrent sur six dimensions à la fois, sans étude d'ablation. Quand Ontogenia fait mieux, on ne sait pas si c'est grâce à la mémoire, aux patrons ou à la métacognition.

### Slide 8 · Modes de génération — A · 0:40 [5:00]

Deux modes sont testés. En **génération indépendante**, chaque CQ produit son module, sur tout le jeu de données, mais avec GPT-4 seulement. En **génération incrémentale**, une story produit une seule ontologie, avec trois modèles, GPT-4, o1-preview et Llama 3.1 405B, mais sur trois stories seulement : hôpital, musique et théâtre, soit 45 CQ.

Deux mesures à retenir : un **élément superflu** est une classe ou une propriété qu'aucune requête de test n'utilise, et un **problème mineur** signifie qu'il ne manque qu'une propriété.

Bastien, à toi.

---

## Partie 3 — État de l'art (B, ≈ 40 s)

### Slide 9 · Positionnement — B · 0:40 [5:40]

Merci. Côté méthodologie, l'article s'inscrit logiquement dans la lignée d'eXtreme Design. Côté LLM, les travaux précédents traitent soit des sous-tâches, comme LLMs4OL qui extrait des relations sans construire d'ontologie, soit un seul cas d'étude, comme NeOn-GPT. Les vrais prédécesseurs sont ceux des auteurs eux-mêmes : CQbyCQ et le poster Ontogenia. L'évaluation reprend les critères de Rebboud et al.

La contribution est triple : deux prompts améliorés, un jeu de données de modules minimaux et une évaluation sur plusieurs angles. C'est une consolidation, pas une rupture.

---

## Partie 4 — Évaluation (B, ≈ 3 min 10)

### Slide 10 · Protocole — B · 0:50 [6:30]

Le jeu de données compte dix ontologies, cent CQ et vingt-neuf stories, issues de quatre projets européens réels, comme Polifonia, et d'un cours de master. Pour chaque CQ, un module minimal sert de référence. 62 % des CQ relèvent de la réification.

Quatre angles d'évaluation : la proportion de CQ modélisées, les pitfalls critiques détectés par OOPS!, le taux d'éléments superflus et l'avis de deux experts, qui ont corrigé les ontologies comme des copies d'étudiants. Attention : les trois derniers ne portent que sur la génération incrémentale, donc sur 45 CQ. La référence humaine, ce sont des étudiants novices, dans la première et la dernière version de leur rendu.

### Slide 11 · Couverture des CQ — B · 0:45 [7:15]

Le résultat principal : *(montrer la barre noire)* o1-preview avec Ontogenia modélise **les 45 CQ**. Toutes les combinaisons avec les nouveaux prompts dépassent la version finale des étudiants, à 0,83, alors que ces étudiants avaient eu un retour de l'enseignant. Et Memoryless bat l'ancien CQbyCQ : 0,93 contre 0,73 avec GPT-4. Pour les auteurs, c'est la preuve que raccourcir le contexte aide le modèle.

En génération indépendante, avec GPT-4 sur tout le jeu, on obtient 0,91 et 0,84, mais les scores tombent à 0 et 0,66 sur les CQ complexes.

Rappel : « modélisée » veut seulement dire qu'on peut écrire la requête SPARQL.

### Slide 12 · OOPS! — B · 0:35 [7:50]

Avec OOPS!, le pitfall critique le plus fréquent est **P19 : plusieurs domaines ou portées** pour une même propriété.

C'est une notion du cours : deux rdfs:domain ne veulent pas dire « l'un ou l'autre » mais **« les deux à la fois »**, comme une intersection. Cela produit des inférences non voulues, voire une incohérence.

Llama cumule le plus de pitfalls, o1 avec Memoryless en a le moins. *(pointer la dernière colonne)* Retenez le 0 en face de P19 pour Ontogenia avec o1 : nous y reviendrons.

### Slide 13 · Éléments superflus — B · 0:25 [8:15]

Sur les éléments superflus, le classement s'inverse : l'ancien CQbyCQ est le plus concis, et Llama atteint environ 40 % d'éléments superflus, par exemple *employedSince* et *employmentStartDate* pour la même CQ. Les auteurs reconnaissent que cette mesure pénalise aussi les taxonomies, et répondent qu'un élément de trop se supprime plus facilement qu'un élément manquant se rajoute.

### Slide 14 · Experts — B · 0:35 [8:50]

Enfin, deux ingénieurs de la connaissance ont corrigé les sorties de Llama et d'o1. Leur jugement « adéquat » est plus exigeant que « modélisé » : il tient compte de l'utilisabilité et du nommage. o1 avec Ontogenia obtient 1,0 sur deux stories ; Llama reste autour de 0,6, avec un nommage incohérent et des cycles dans la taxonomie. *(pointer l'encadré orange)* Mais selon eux, **tous les fichiers sans exception** ont des domaines et des portées incorrects. C'est notre transition vers la critique.

---

## Partie 5 — Regard critique (B, A puis B, ≈ 3 min 15)

### Slide 15 · Phrase clé — B · 0:15 [9:05]

*(laisser lire, puis)* Pouvoir écrire la requête SPARQL ne garantit pas une ontologie OWL utilisable. La métrique principale est lexicale : elle ne dit rien de ce qu'un raisonneur fera de l'ontologie.

### Slide 16 · Forces — A · 0:30 [9:35]

Soyons justes avec l'article. Il s'appuie sur une vraie méthodologie, eXtreme Design, avec des CQ testables. Il fournit un jeu de données réutilisable et protégé contre la fuite, montre que les angles d'évaluation se contredisent, et publie toutes ses sorties, ce qui nous a permis de le vérifier. Sa conclusion reste mesurée : un copilote, pas un remplaçant.

### Slide 17 · Limites méthodologiques — A · 0:50 [10:25]

Côté méthode, nos réserves principales. L'**échelle** : 45 CQ issues d'un cours de 2008. Une **seule exécution** par configuration, sans variance ni test statistique, alors que les LLM sont stochastiques ; l'article écrit pourtant « significantly ». **Pas d'ablation**, comme on l'a vu. Un critère « modélisée » **tolérant**, appliqué à la main par l'équipe. Une **référence humaine faible** : des novices, et le gain de temps, pourtant l'argument du copilote, n'est jamais mesuré. Enfin, la **fuite** : les stories sont en ligne depuis 2008, et le script de génération n'est pas publié, pas plus que le fichier de patrons qu'il référence.

Bastien, la lecture sous l'angle de nos cours.

### Slide 18 · Lecture RC et Web sémantique — B · 1:05 [11:30]

Sur les six cartes, quatre points comptent le plus.

**La sémantique.** Fusionner les fragments revient à faire une union de graphes RDF. Comme les domaines s'intersectent, P19 apparaît mécaniquement dès que deux CQ redéclarent la même propriété.

**Le profil OWL 2 DL.** xsd:date et xsd:gYear ne font pas partie de la datatype map d'OWL 2, et une propriété transitive ne peut pas porter de cardinalité. Ces ontologies sortent d'OWL 2 DL.

**La terminologie.** Leur « réification » est en fait le motif de relation n-aire du W3C, pas rdf:Statement ni RDF-star.

**Le raisonneur.** L'évaluation n'en utilise aucun : ni test de cohérence, ni recherche de classes insatisfiables, ni test SHACL sur des données. De plus, seuls 3 fichiers sur 18 réutilisent un vocabulaire externe comme OWL-Time : tout le reste est en example.org.

La piste naturelle : renvoyer au LLM le diagnostic du raisonneur, d'OOPS! ou de SHACL, pour qu'il corrige son ontologie.

### Slide 19 · Nos vérifications — B · 0:35 [12:05]

Nous avons repassé les 18 ontologies publiées. *(une carte à la fois)* Trois ne sont même pas du Turtle valide. Quatorze des quinze autres ont au moins un P19. Une seule est acceptée par HermiT. Et pour Théâtre avec Ontogenia et o1, le rapport OOPS! publié liste **4** cas de P19, alors que le Tableau 1 affiche **0**. C'est probablement une erreur de report.

*(montrer le code)* Dans l'ontologie classée première, hasStartDate a trois domaines et trois portées incompatibles. Passons à la démo.

---

## Partie 6 — Démo (A au clavier, B commente, ≈ 2 min)

### Slide 20 · Démo — 2:00 [14:05]

*Préparation avant la séance : un terminal ouvert dans `demo/`, police agrandie, `pip install -r requirements.txt` déjà fait, et la commande déjà lancée une fois pour vérifier que Java répond.*

**A** *(tape `python demo.py`)*

**Étape 1, ≈ 15 s.**
**B** : « rdflib charge les 18 fichiers. Trois sont refusés : *Prefix owl: not bound*. Le LLM a oublié ses préfixes. »

*(Entrée)*

**Étape 2, ≈ 40 s.**
**B** : « La requête SPARQL qui détecte P19 regroupe par propriété et garde celles qui ont plus d'un domaine, avec GROUP BY et HAVING. *(montrer le tableau)* La colonne P19 est presque partout positive. Dernière colonne, HermiT : un seul fichier accepté, les autres sont refusés pour des types de données hors OWL 2 ou une cardinalité sur une propriété non simple. »

*(Entrée)*

**Étape 3, ≈ 40 s.**
**B** : « On ajoute un seul fait : le contrat de Fabio commence le 1er mai 2004. *(Entrée)* Avec la règle rdfs2, le contrat devient aussi une TimePeriod et un TimeInterval. *(Entrée)* HermiT refuse le fichier tel quel ; après quelques réparations à la main, il est cohérent. »

*(Entrée)*

**Étape 4, ≈ 25 s** *(à sauter en cas de retard)*.
**B** : « Enfin, la CQ verification de l'article : la requête de la CQ13 renvoie bien Fabio, le théâtre et la date. La CQ11, elle, est modélisée deux fois dans le même fichier : c'est un élément superflu. »

**Plan B** si Java ou le script échoue : rester sur la slide 19, qui reprend exactement ces sorties, et dire : « Les résultats que nous allions montrer sont ceux-ci. »

### Slide 21 · Conclusion — A · 0:35 [14:40]

Pour conclure : selon l'article, un LLM récent bien guidé fait au moins aussi bien qu'un novice, et un seul critère d'évaluation ne suffit pas.

Notre lecture : la couverture des CQ mesure le **vocabulaire**, pas la **logique**. Il faut ajouter un raisonneur, un contrôle du profil OWL 2 et des tests sur des données. L'outil est utile pour démarrer, à condition de garder l'ontologue dans la boucle.

Merci de votre attention, nous prenons vos questions.

---

## Préparation aux questions

**« Pourquoi HermiT refuse-t-il xsd:date ? C'est pourtant un type XSD courant. »**
La datatype map d'OWL 2 (Structural Specification, § 4) inclut xsd:dateTime et xsd:dateTimeStamp, mais pas xsd:date, xsd:time ni xsd:gYear. Protégé accepte ces types, mais un raisonneur OWL 2 DL strict les rejette. On peut le reprocher en partie au prompt lui-même : Memoryless CQbyCQ cite explicitement xsd:date et xsd:time comme exemples.

**« Vous dites que le Tableau 1 est faux : en êtes-vous sûrs ? »**
Nous disons qu'il y a une incohérence. Le rapport OOPS! publié dans leur dépôt, `theatre_ontogenia_o1_preview.ttl.pdf`, liste 4 cas de P19 (during, hasLocation, hasStartDate, hasEndDate). Le Tableau 1 indique 0 pour cette colonne, cumulée sur les trois stories. Notre requête SPARQL trouve elle aussi 4 cas. L'explication la plus probable est une erreur de recopie.

**« Plusieurs domaines, est-ce vraiment une erreur ? »**
Pas toujours en théorie : c'est voulu quand on cherche réellement l'intersection. Ici, c'est un artefact de la fusion, puisque chaque CQ a redéclaré la propriété avec son propre domaine. Le résultat est qu'un contrat de travail est inféré comme une période. Les portées xsd:date, xsd:dateTime et xsd:gYear ont en plus des espaces de valeurs disjoints : aucune valeur ne peut les satisfaire toutes.

**« Quelle est la différence entre réification et relation n-aire ? »**
La réification RDF décrit un triplet : rdf:Statement avec rdf:subject, rdf:predicate et rdf:object, ou aujourd'hui RDF-star. La relation n-aire introduit une classe pivot, par exemple Employment, reliée à chaque participant : c'est la note W3C « Defining N-ary Relations on the Semantic Web » et le patron Situation ou time-indexed participation. Les auteurs font la seconde mais l'appellent « réification ».

**« Pourquoi ne pas avoir relancé la génération vous-mêmes ? »**
Le dépôt ne fournit que les prompts : le fichier `patterns.csv` des ODP et le script d'orchestration ne sont pas publiés, et o1-preview n'est plus disponible. Notre script propose un mode `--live` qui rejoue le prompt Memoryless sur une CQ avec un modèle actuel. Mais une seule exécution sur un autre modèle ne serait pas comparable aux chiffres de l'article.

**« Que proposeriez-vous pour améliorer l'approche ? »**
Trois choses. (1) Intégrer un raisonneur et OOPS! dans la boucle : le LLM reçoit les erreurs et corrige son ontologie. (2) Ajouter au prompt des vocabulaires à réutiliser, comme OWL-Time ou FOAF, et faire la fusion au niveau sémantique (alignement, réutilisation des propriétés existantes) plutôt qu'une concaténation de fichiers. (3) Exécuter chaque configuration plusieurs fois, avec des tests statistiques et une ablation des ingrédients des prompts.

**« Est-ce que ça marche avec des modèles ouverts ? »**
D'après l'article, pas encore : Llama 3.1 405B obtient une couverture proche de celle de GPT-4, mais avec environ 40 % d'éléments superflus et les pires notes des experts. Les auteurs concluent qu'un copilote fondé sur un modèle ouvert n'est pas encore réaliste.
