[[Image:]]<div style="text-align:right;"><span style="color:#000080;">Session 2015</span></div>










<div style="text-align:center;color:#280099;"></div>

<div style="text-align:center;color:#280099;"><u>'''''Automate cellulaire'''''</u></div>

<div style="text-align:center;color:#280099;"><u>'''''et'''''</u></div>

<div style="text-align:center;color:#280099;"><u>'''''simulation de feux de forÃªts'''''</u></div>


<div style="color:#280099;">[[Image:|top]]</div>

<div style="color:#280099;">'''DAVID''' Florian</div>

<div style="color:#280099;">'''RAYER''' Ugo</div>


<div style="color:#280099;">''sous la direction de&nbsp;:''</div>


<div style="color:#280099;">'''LARDEUX''' FrÃ©dÃ©ric</div><div style="color:#280099;"></div><div style="color:#280099;"></div>__NOTOC__
== <div style="text-align:center;color:#000080;"><u>'''Table des matiÃ¨res'''</u></div>


 ==

[[#RefHeading6391714060987|Introduction gÃ©nÃ©rale]][[#RefHeading6391714060987|3]]


[[#RefHeading6411714060987|Contexte professionnel]][[#RefHeading6411714060987|3]]


:[[#RefHeading6431714060987|PrÃ©sentation du projet]][[#RefHeading6431714060987|3]]


:[[#RefHeading6451714060987|Objectifs]][[#RefHeading6451714060987|3]]


[[#RefHeading6471714060987|Environnement de travail]][[#RefHeading6471714060987|4]]


:[[#RefHeading6491714060987|Langages et librairies]][[#RefHeading6491714060987|4]]


:[[#RefHeading6511714060987|Outils]][[#RefHeading6511714060987|5]]


[[#RefHeading6531714060987|DÃ©marche]][[#RefHeading6531714060987|5]]


:[[#RefHeading6551714060987|PrÃ©sentation de l'automate]][[#RefHeading6551714060987|5]]


:[[#RefHeading6591714060987|SpÃ©cialisation des arbres et bosquets]][[#RefHeading6591714060987|7]]


:[[#RefHeading6611714060987|ImplÃ©mentation du vent]][[#RefHeading6611714060987|8]]


:[[#RefHeading6631714060987|Coupure et retardateur]][[#RefHeading6631714060987|10]]


:[[#RefHeading6651714060987|Persistence des rÃ©sultats]][[#RefHeading6651714060987|11]]


[[#RefHeading6671714060987|ProcÃ©dure d'installation et prÃ©-requis]][[#RefHeading6671714060987|12]]


:[[#RefHeading6691714060987|ProcÃ©dure pour Unix]][[#RefHeading6691714060987|12]]


:[[#RefHeading6711714060987|ProcÃ©dure pour Windows]][[#RefHeading6711714060987|13]]


[[#RefHeading10101714060987|Conclusion]][[#RefHeading10101714060987|13]]


[[#RefHeading6751714060987|Sitographie]][[#RefHeading6751714060987|14]]<div style="color:#000080;"></div>

= {{anchor|RefHeading6391714060987}} Introduction gÃ©nÃ©rale =

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Dans le cadre de notre Licence mention Informatique nous avons eu pour charge de rÃ©aliser un projet tuteurÃ© afin de valider l'ensemble des connaissances acquises durant nos annÃ©es de formation.</div>


<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Nous tenons Ã  remercier l'ensemble des personnes qui ont participÃ©, de prÃ¨s ou de loin, Ã  la rÃ©alisation de ce projet. Des remerciements particuliers s'imposent Ã  M. Lardeux, notre professeur rÃ©fÃ©rent, qui a su nous accompagner tout au long de ces huit semaines. Nous tenons Ã©galement Ã  remercier M. Barichard, autant pour ses conseils techniques que ses remarques judicieuses. Enfin, nous souhaitons remercier les camarades avec qui nous avons partagÃ© notre espace de travail pendant la durÃ©e du projet.</div>


= {{anchor|RefHeading6411714060987}} Contexte professionnel =

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">L'UnitÃ© de Formation et de Recherche Sciences de l'UniversitÃ© d'Angers, basÃ©e sur le site de Belle-Beille, regroupe une large variÃ©tÃ© de disciplines au sein de diffÃ©rents laboratoires. Au cours de ce projet disciplinaire, nous avons eu accÃ¨s au bÃ¢timent informatique du site afin de disposer de l'ensemble des Ã©quipements nÃ©cessaires Ã  la rÃ©alisation d'un automate cellulaire pour la gestion des feux de forÃªts. </div>


== {{anchor|RefHeading6431714060987}} PrÃ©sentation du projet ==

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">L'objet principal de cette Ã©tude est de simuler et d'analyser, par le biais d'un automate cellulaire, la propagation de feux de forÃªts. Des solutions professionnelles existants dÃ©jÃ , l'objectif ici est de repartir d'un automate de base et de l'amÃ©liorer afin d'y intÃ©grer un ensemble de paramÃ¨tres que nous dÃ©taillerons par la suite tout en conservant une Ã©volutivitÃ© simple et une haute performance.</div>


== {{anchor|RefHeading6451714060987}} Objectifs ==

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Le projet peut se dÃ©couper en plusieurs objectifs complÃ©mentaires mais non supplÃ©mentaires. Ainsi, Ã  chaque objectif rempli nous devrons disposer d'une nouvelle version fonctionnelle de notre application. L'objectif final Ã©tant de simuler un incendie par le biais d'un automate cellulaire, la premiÃ¨re chose Ã  faire est donc de dÃ©finir notre automate et de nous assurer de sa performance et de sa stabilitÃ©. </div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Ensuite, afin de pouvoir visualiser une simulation et d'y interagir, il serait intÃ©ressant de disposer d'une interface graphique dans le but de pouvoir perturber l'Ã©volution en temps rÃ©el d'un incendie.</div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">De plus, pour pouvoir effectuer des simulations sur des donnÃ©es rÃ©elles, il est demandÃ© de rÃ©flÃ©chir Ã  un systÃ¨me permettant d'intÃ©grer des donnÃ©es cartographiques pour gÃ©nÃ©rer des matrices de simulation.</div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Enfin, si le temps accordÃ© le permet, rÃ©flÃ©chir Ã  une intelligence artificielle, ayant pour but la recherche de solutions permettant de contenir au mieux un incendie, serait un objectif apprÃ©ciable.</div>




= {{anchor|RefHeading6471714060987}} Environnement de travail =

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Afin de rÃ©aliser ce projet et Ã©galement de pouvoir disposer d'un outil personnel tout au long de l'annÃ©e, l'UniversitÃ© d'Angers a mis Ã  notre disposition un ordinateur personnel multiplate-formes&nbsp;: ''Linux Ubuntu 12.04'' et ''Windows 7''. Nous avons dÃ©cidÃ©, par habitude, de travailler sous la distribution libre avec diffÃ©rents outils dont le choix nous a Ã©tÃ© entiÃ¨rement laissÃ©.</div>


== {{anchor|RefHeading6491714060987}} Langages et librairies ==

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Un des buts premiers de notre automate cellulaire de simulation est d'Ãªtre performant. Recueillir un ensemble de solutions limitant les risques et faciliter la prise de dÃ©cision dans la lutte contre les incendies sont en effet des objectifs primordiaux. Afin de respecter cette contrainte, et car nous connaissions Ã©galement le langage, nous avons dÃ©cidÃ© de dÃ©velopper l'ensemble de notre application en C++, auquel nous avons ajoutÃ© deux librairies pour nos deux interfaces graphiques&nbsp;:</div>* ncurses&nbsp;: bibliothÃ¨que libre fournissant une API pour le dÃ©veloppement d'environnements en mode texte. Ayant utilisÃ© cette bibliothÃ¨que au cours de l'annÃ©e pour un prÃ©cÃ©dent projet, nous avons dÃ©cidÃ© de la rÃ©-utiliser pour tester les performances de notre moteur via une interface Ã©purÃ©e aux fonctionnalitÃ©s limitÃ©es.
* Qt&nbsp;: ensemble de librairies dÃ©veloppÃ©es en C++ offrant la possibilitÃ© de concevoir des interfaces graphiques complÃ¨tes et dÃ©taillÃ©es. DÃ©couvert antÃ©rieurement dans l'annÃ©e, il nous est apparu naturel d'utiliser cet ensemble, d'une part car notre moteur est basÃ© sur le mÃªme langage, et d'autre part pour en amÃ©liorer notre connaissance.



<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

== {{anchor|RefHeading6511714060987}} Outils ==



<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Peu d'outils auront donc Ã©tÃ© utilisÃ©s. En effet, seuls un environnement de dÃ©veloppement et un gestionnaire de versions auront Ã©tÃ© retenus comme nÃ©cessaires. </div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Pour l'Ã©criture de nos fichiers sources, nous aurions pu n'utiliser qu'un Ã©diteur de texte, mais nous avons dÃ©cidÃ©, par confort, d'employer un environnement de dÃ©veloppement. Notre choix s'est portÃ© sur ''KDevelop'' pour plusieurs raisons. Tout d'abord, nous connaissions son fonctionnement pour l'avoir utilisÃ© sur d'autres projets mais Ã©galement car il a Ã©tÃ© dÃ©veloppÃ© autour de l'''API Qt'' et possÃ¨de les extensions nÃ©cessaires pour un projet en collaboration. </div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Qui dit projet collaboratif dit gestionnaire de versions. En effet, il est trÃ¨s vite apparu obligatoire de pouvoir travailler sÃ©parÃ©ment pour diversifier l'accomplissement des multiples objectifs, mais Ã©galement conserver un seul dÃ©pÃ´t pour nos fichiers. Nous avons donc utilisÃ© le gestionnaire de version ''Git'' et hÃ©bergÃ© notre projet sur un dÃ©pÃ´t ''GitHub''.</div>




= {{anchor|RefHeading6531714060987}} DÃ©marche =

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Ce projet ayant Ã©tÃ© prÃ©sentÃ© de maniÃ¨re claire et prÃ©cise par M. Lardeux, il nous a Ã©tÃ© relativement simple de dÃ©terminer une ligne conductrice rÃ©partissant Ã©quitablement et efficacement les tÃ¢ches. Toutefois, il Ã©tait avant tout nÃ©cessaire de dÃ©finir notre propre automate reprenant les principes des exemples prÃ©-existants puis de le tester.</div>


== {{anchor|RefHeading6551714060987}} PrÃ©sentation de l'automate ==

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Un automate cellulaire correspond en une grille de cellules possÃ©dant un Ã©tat choisi parmi une liste finie Ã  un instant ''t'' et qui peut Ã©voluer au cours du temps. Il est ainsi indispensable de dÃ©finir Ã©galement une rÃ¨gle de transition s'appliquant Ã  chaque unitÃ© de temps Ã  l'intÃ©gralitÃ© de la matrice, et permettant d'obtenir l'ensemble des Ã©tats pour la grille Ã  l'instant ''t+1''.</div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Formellement, un automate se prÃ©sente sous la forme d'un quadruplet (''d, Q, V, Î´'') oÃ¹&nbsp;:</div>* ''d'' reprÃ©sente la dimension de l'automate, ''Z<sup>d</sup> ''reprÃ©sentant l'espace discret de dimension ''d''.
* ''Q ''reprÃ©sente l'ensemble fini d'Ã©tats que peut prendre une cellule.
* ''V'' symbolise le voisinage (sous-ensemble fini de ''Z<sup>d''</sup>).
* ''Î´&nbsp;: Q<sup>a''</sup> â†’ ''Q ''est sa rÃ¨gle locale de transition et ''a'' = ''|V| ''est l'aritÃ© de l'automate.



<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Nous avons donc dÃ©cidÃ© d'implÃ©menter un automate utilisant la mÃªme signature que celle d'automates existants et de comparer leur efficacitÃ© avant de complexifier le nÃ´tre. Ainsi, notre automate de base est de dimension 2 et possÃ¨de la liste d'Ã©tats possibles suivante&nbsp;: Â«&nbsp;Vide&nbsp;Â», Â«&nbsp;Arbre&nbsp;Â», Â«&nbsp;Feu&nbsp;Â» et Â«&nbsp;Cendre&nbsp;Â». Il utilise le voisinage de Moore (Von Neumann augmentÃ© de Nord-Est, Nord-Ouest, Sud-Est, Sud-Ouest) et utilise la fonction de transition pouvant Ãªtre dictÃ©e de la sorte&nbsp;: Â«&nbsp;Une cellule Ã  l'Ã©tat arbre Ã  l'instant ''t ''sera en Ã©tat Feu Ã  ''t+1'' si au moins un de ses voisins est Ã  l'Ã©tat Feu Ã  l'instant ''t.'' De plus, une cellule Ã  l'Ã©tat Feu Ã  l'instant ''t'' passera Ã  l'Ã©tat Cendre en ''t+1.&nbsp;Â»''</div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Enfin, pour dÃ©finir une configuration sur laquelle effectuer une simulation, nous avons dÃ©fini une rÃ¨gle probabiliste entre les deux Ã©tats initiaux Â«&nbsp;Vide&nbsp;Â» et Â«&nbsp;Arbre&nbsp;Â» oÃ¹ ''p ''est la probabilitÃ© qu'une cellule reÃ§oive l'Ã©tat Â«&nbsp;Arbre&nbsp;Â» et ''1-p ''l'Ã©tat Â«&nbsp;Vide&nbsp;Â».</div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Afin de valider le bon fonctionnement de notre automate, nous avons rÃ©alisÃ© des tests comparatifs entre notre automate et diffÃ©rents automates Ã©quivalents et dÃ©jÃ  Ã©prouvÃ©s. Toutefois, pour pouvoir qualifier le fonctionnement de notre automate, il Ã©tait nÃ©cessaire de dÃ©finir une variable visualisant les rÃ©sultats obtenus par notre simulateur et ceux avec lesquels nous avions validÃ© notre moteur. Ainsi, nous dÃ©finissons la notion de '''seuil de percolation''' comme Ã©tant la valeur critique approchÃ©e de la probabilitÃ© ''p, ''tel que l'incendie dÃ©clenchÃ© se gÃ©nÃ©ralise Ã  la quasi-totalitÃ© de l'espace discret Ã©tudiÃ©.</div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Pour un automate Ã©quivalent au nÃ´tre, les diffÃ©rents rÃ©sultats rÃ©coltÃ©s sur le Net montre un seuil de percolation atteint pour une probabilitÃ© ''p ''aux environs de 0,60 (image 1.1). AprÃ¨s l'Ã©laboration d'une interface graphique minimaliste via la librairie ncurses (image 1.2), nous avons rÃ©alisÃ© un jeu d'essais nous permettant de borner la valeur du seuil de percolation de notre automate entre 0,58 et 0,60. On constate donc que notre moteur est bien dÃ©fini et respecte les normes Ã©tablies pour ce type d'automate. </div>

[[Image:]]''1.1 ''<u>Approche du seuil de percolation sur automate prÃ©-existant</u>

<u>fsdfs</u>{{anchor|RefHeading9021714060987}} 

[[Image:|top]]P = 0,58P = 0,60

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">''1.2''<u>Approche du seuil de percolation sur notre automate</u></div>


== {{anchor|RefHeading6591714060987}} SpÃ©cialisation des arbres et bosquets ==



<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">La premiÃ¨re des choses qu'il nous est apparue nÃ©cessaire d'insÃ©rer dans notre application a Ã©tÃ© la spÃ©cialisation d'un arbre. En effet, afin de perfectionner notre simulation, le fait de pouvoir observer l'effet d'un feu sur diffÃ©rents types d'arbre s'est rÃ©vÃ©lÃ© essentiel. En ce sens, nous avons effectuÃ© de longues recherches pour recueillir des donnÃ©es sur la combustion de diffÃ©rentes essences de bois Â«&nbsp;vert&nbsp;Â» (non coupÃ©). Les donnÃ©es de ce type Ã©tant plutÃ´t rares, nous avons effectuÃ© un relevÃ© des donnÃ©es qui nous ont paru cohÃ©rentes, puis nous les avons rÃ©unies dans un fichier. </div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Suite Ã  cette collecte de donnÃ©es, nous avons Ã©galement dÃ©cidÃ© de prendre en compte le caractÃ¨re biologique d'un arbre. En effet, bien bien qu'appartenant Ã  une espÃ¨ce, l'arbre possÃ¨de des caractÃ¨res discrets liÃ©s Ã  son environnement de dÃ©veloppement. Ainsi, d'un cotÃ©, nous avons attribuÃ© alÃ©atoirement Ã  chaque cellule recevant l'Ã©tat Â«&nbsp;Arbre&nbsp;Â» une essence via la lecture de notre fichier. D'un autre cÃ´tÃ©, nous les avons dotÃ©es de diffÃ©rents caractÃ¨res discrets nous permettant, via un algorithme, de dÃ©finir un nombre de Â«&nbsp;points de vie&nbsp;Â» pour chaque arbre. Nous avons retenu ce systÃ¨me afin de pouvoir ajouter aisÃ©ment de nouvelles caractÃ©ristiques aux diffÃ©rents arbres et essences, mais Ã©galement dans l'idÃ©e d'implÃ©menter ultÃ©rieurement la notion de Â«&nbsp;feu&nbsp;Â». Celle-ci aurait pour but de dÃ©terminer un montant de point de vie Ã  retrancher Ã  un arbre en feu par unitÃ© de temps (en fonction des caractÃ¨res du feu qui sont Ã©galement importants dans le processus de combustion de la matiÃ¨re).</div>


<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">De plus, nous avons profitÃ© de cet ajout pour gÃ©rer la notion de bosquets. En effet, on constate qu'une zone forestiÃ¨re est souvent composÃ©e de quelques essences se rÃ©partissant l'espace disponible en se regroupant par petits groupes d'individus de la mÃªme espÃ¨ce. C'est la raison pour laquelle nous avons influencÃ© la crÃ©ation d'une configuration alÃ©atoire. Pour cela, nous avons ajoutÃ© une condition lors de la sÃ©lection d'une essence : les essences prÃ©sentes dans le voisinage de la cellule Ã  transformer influencent le tableau de pondÃ©ration utilisÃ©. On peut constater l'effet de cette fonctionnalitÃ© sur les images 1.3 et 1.4 prÃ©sentant deux matrices alÃ©atoires Ã  l'instant ''t<sub>0'' </sub>, avec une probabilitÃ© qu'une cellule soit un arbre de 1, l'une sans la notion de bosquets, l'autre avec.</div>

[[Image:|top]]'' 1.3''<u>Matrice 200*200&nbsp;; P = 1&nbsp;; Pas de bosquets</u>''1.4''<u>Matrice 200*200&nbsp;; P = 1&nbsp;; Avec bosquet</u>






== {{anchor|RefHeading6611714060987}} ImplÃ©mentation du vent ==

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">AprÃ¨s avoir dÃ©fini un ensemble de rÃ¨gles nous permettant d'obtenir une configuration personnalisÃ©e, il nous a semblÃ© important d'incorporer la notion de vent dans la fonction de transition de notre automate.</div>


<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">En effet, le vent, Ã©tant donnÃ© ses caractÃ©ristiques, est un des influents majeurs de la propagation d'un incendie au sein d'une zone forestiÃ¨re. C'est pourquoi nous avons implÃ©mentÃ© cette notion nous permettant de jouer sur la transition entre les instants ''t ''et ''t+1''. Ainsi, pour effectuer une transition, notre vent possÃ¨de Ã  l'instant ''t'' une orientation et une puissance. Nous utilisons ensuite ces variables pour dÃ©finir pour chaque cellule Ã  l'Ã©tat Â«&nbsp;Feu&nbsp;Â» un voisinage Ã  parcourir et sur lequel appliquer au besoin un changement d'Ã©tat.</div>


<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Toutefois, ce systÃ¨me nous a posÃ© de nombreux problÃ¨mes et reste Ã  perfectionner. En effet, les effets mÃ©tÃ©orologiques Ã©tant trÃ¨s compliquÃ©s Ã  simuler, nous avons simplifiÃ© le systÃ¨me pour n'appliquer qu'un seul vent Ã  l'ensemble de notre matrice. En rÃ©alitÃ©, et comme nous pouvons le constater sur l'image 1.5 (reprÃ©sentant la prÃ©vision du vent moyen sur 10 minutes Ã  10 mÃ¨tres du sol â€“ norme internationale pour l'anÃ©momÃ©trie), le vent s'applique sur des zones rÃ©duites avec une orientation et une puissance variant pour chacune de ces zones.</div>

<div style="margin-left:0cm;margin-right:0cm;">[[Image:]]<div style="margin-left:0cm;margin-right:0cm;"><u>''1.5 ''Carte des vents europÃ©ens (1grand trait = 10 noeuds, 1 petit trait = 5 noeuds)</u></div></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">De plus, nous avons rencontrÃ© quelques problÃ¨mes pour gÃ©rer l'application de la transition en fonction de l'orientation du vent. En effet, nous avons dÃ©veloppÃ© un ''Widget'' (composant graphique) personnalisÃ© qui nous permet de faire varier les paramÃ¨tres du vent. Toutefois, la liaison entre ce Widget et notre matrice s'est rÃ©vÃ©lÃ©e dÃ©licate pour plusieurs raisons. </div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">En premier lieu s'est prÃ©sentÃ© le problÃ¨me des repÃ¨res orthonormÃ©s diffÃ©rents entre le Widget et la matrice. En effet, comme nous pouvons le voir sur le schÃ©ma 1.6, nous avons utilisÃ© un cercle trigonomÃ©trique modifiÃ© (dans le but de placer le 0 au Nord) pour calculer la direction prise par le vent. En revanche, le repÃ¨re de notre matrice, prÃ©sentÃ© en 1.7, n'Ã©tant pas orientÃ© de la mÃªme maniÃ¨re que celui de notre cercle trigonomÃ©trique, nous avons dÃ» trouver une solution pour faire concorder les deux systÃ¨mes.</div>

<div style="text-align:center;">[[Image:|top]]<u>''1.6-1.7<span style="color:#000000;">PolaritÃ© des coordonnÃ©es d'un point en fonction du centre du repÃ¨re pour le Widget Â«&nbsp;vent&nbsp;Â» et notre matrice''</u></span></div>


<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Enfin, pour soustraire la notion d'angle Ã  l'utilisateur, nous avons utilisÃ© les Ã©vÃ©nements offerts par la classe ''QWidget'' de ''Qt'' pour proposer Ã  l'utilisateur de faire varier l'angle de direction du vent par un simple clic sur le-dit Widget.</div>


<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Bien que connaissant les limites de l'implÃ©mentation du vent, et afin d'aborder l'ensemble des objectifs du projet, nous avons dÃ» nous concentrer ensuite sur les derniers points Ã  aborder. Nous ne reviendrons pas en dÃ©tail sur le dÃ©veloppement de l'interface graphique dÃ©finitive, celui-ci s'Ã©tant effectuÃ© conjointement Ã  la crÃ©ation de l'ensemble des diffÃ©rents modules.</div>


== {{anchor|RefHeading6631714060987}} Coupure et retardateur ==

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">L'un des objectifs Ã  long terme de ce projet est de faciliter la prise de dÃ©cision en cas d'incendie par le biais de simulation et de recherche de solutions optimales. Dans cette optique, il Ã©tait important de pouvoir matÃ©rialiser les diffÃ©rentes interventions humaines possibles sur un feu. Nous avons donc dÃ©veloppÃ© un systÃ¨me permettant d'ajouter et d'effectuer trÃ¨s facilement une intervention, et parallÃ¨lement deux opÃ©rations de base&nbsp;: retardateur et coupure. <span style="color:#000000;">Avant de prÃ©senter notre systÃ¨me d'utilisation, nous exposerons notre modÃ©lisation des deux opÃ©rations de base que l'on peut effectuer sur notre automate. </span></div>

En premier lieu, nous avons implÃ©mentÃ© la notion de coupure. Dans la lutte contre les incendies, les coupures correspondent Ã  des dÃ©broussaillements effectuÃ©s sur des zones stratÃ©giques crÃ©ant des discontinuitÃ©s verticales et horizontales. Cela permet une intervention plus sÃ»re des forces humaines. Bien que n'Ã©tant pas un pare-feux Ã  proprement parlÃ©, nous avons choisi dans un premier temps de modÃ©liser cette fonctionnalitÃ© par la crÃ©ation d'un nouvel Ã©tat. Ainsi l'Ã©tat Â«&nbsp;CoupÃ©&nbsp;Â» est venu enrichir notre liste d'Ã©tats. Une cellule Ã  cet Ã©tat ne peut Ãªtre enflammÃ©e et bloque la transmission du feu. Les modifications du comportement de cet Ã©tat seront apportÃ©es ultÃ©rieurement.

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">En second lieu, nous avons modÃ©lisÃ© la notion de retardateur. Nous pouvons voir cette notion comme l'effet d'un dÃ©versement de matiÃ¨re (eau, sable, etc.) sur une zone impactant Ã  la fois la propagation mais Ã©galement la combustion d'un arbre. C'est pourquoi nous avons dÃ©cidÃ©, Ã  l'heure actuelle, sans tenir compte de donnÃ©es rÃ©elles, de retarder de moitiÃ© la transmission et la combustion d'un arbre. Nous avons intÃ©grÃ© un coefficient supplÃ©mentaire initialisÃ© Ã  1 et inclus dans les deux procÃ©dures. Il apparaÃ®t nÃ©cessaire d'effectuer maintenant la prÃ©sentation de la fonction de transition de notre automate entre l'instant ''t ''et ''t+1''.</div>

<div style="margin-left:1.401cm;margin-right:0cm;"><span style="background-color:transparent;">Ainsi, Ã  l'instant </span><span style="background-color:transparent;">''t''</span><span style="background-color:transparent;"> chaque cellule Ã  l'Ã©tat Â«&nbsp;Arbre&nbsp;Â», prÃ©sente dans le voisinage calculÃ© d'une cellule Ã  l'Ã©tat Â«&nbsp;Feu&nbsp;Â», subit l'influence de cette derniÃ¨re et subit un test d'inflammation. </span>Une probabilitÃ© prenant en compte le taux d'humiditÃ© courant de l'arbre est dÃ©finie. Plus cette probabilitÃ© est Ã©levÃ©e, plus un arbre a de risques de s'enflammer. S'il ne s'enflamme pas, le taux d'humiditÃ© de la cellule Â«&nbsp;Arbre&nbsp;Â» est rÃ©duit Ã  l'instant ''t+1''. Nous avons donc Ã  la fois rÃ©duit de moitiÃ© la probabilitÃ© qu'un arbre s'enflamme mais Ã©galement sa perte d'humiditÃ©. Pour ce qui est de la combustion d'une cellule Â«&nbsp;Feu&nbsp;Â» entre deux instants, nous avons simplement liÃ© la perte de points de vie Ã  notre coefficient, ce qui la rÃ©duit Ã©galement de moitiÃ©.</div>

<div style="margin-left:1.401cm;margin-right:0cm;">Enfin, le principe d'utilisation de ces opÃ©rations exploite le systÃ¨me de signaux et slots offert par les librairies ''Qt''. En effet, la configuration de notre moteur nous a permis d'utiliser ce systÃ¨me pour simplifier l'Ã©volutivitÃ© de notre application. Afin que les diffÃ©rentes opÃ©rations entre le moteur et l'interface graphique soient liÃ©es, nous avons mis en place une zone de sÃ©lection s'appliquant sur notre matrice et Ã©mettant, selon l'opÃ©ration choisie au sein d'une liste dÃ©roulante, un signal que capte notre matrice, et ce afin d'appliquer l'opÃ©ration Ã  l'ensemble des cellules devant Ãªtre affectÃ©es.</div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">De plus, nous avons dÃ©fini un fichier spÃ©cialisÃ© dans la dÃ©finition de macros utilisÃ©es comme signaux et expliquant, d'un point de vue technique, les diffÃ©rentes fonctions Ã  modifier pour implÃ©menter une nouvelle opÃ©ration.</div>


<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

== {{anchor|RefHeading6651714060987}} Persistence des rÃ©sultats ==

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Rappelons qu'un des enjeux majeurs de notre projet est de pouvoir faciliter la prise de dÃ©cision dans la lutte contre les incendies. Nous ne pouvions donc pas nous contenter de la possibilitÃ© d'effectuer une simulation sur une forÃªt alÃ©atoire. Nous avons donc dÃ©cidÃ© d'effectuer d'une part, la sauvegarde et le chargement d'une simulation&nbsp;; et d'autre part, la crÃ©ation d'un systÃ¨me de gÃ©nÃ©ration de configuration Ã  partir de l'importation d'un fichier image choisi par l'utilisateur.</div>


<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"> Pour des raisons de performances et de sÃ©curitÃ© des donnÃ©es, nous avons choisi de sauvegarder dans un fichier binaire l'Ã©tat courant d'une matrice afin de pouvoir la rÃ©utiliser ultÃ©rieurement. On conserve donc les dimensions de la matrice, les caractÃ©ristiques des diffÃ©rentes essences, la position de chaque arbre ainsi que ses caractÃ©ristiques et son Ã©tat. Cela permet donc de restaurer une forÃªt Ã  un instant ''t'' du dÃ©roulement de la simulation.</div>

<div style="margin-left:1.401cm;margin-right:0cm;">Toutefois, il est Ã©galement i<span style="color:#000000;">m</span>portant de pouvoir lancer un grand nombre d'exÃ©cutions sur une mÃªme configuration. C'est pourquoi, suivant les conseils de M. Lardeux, nous avons dÃ©cidÃ© de sauvegarder seulement la graine alÃ©atoire permettant la crÃ©ation de la forÃªt, et accessoirement quelques donnÃ©es servant aux comparaisons <span style="background-color:transparent;">statistiques</span> selon les paramÃ¨tres et actions de lâ€™utilisateur sur la forÃªt. Nous possÃ©dons donc deux systÃ¨mes de sauvegarde diffÃ©rents.</div>

<div style="margin-left:1.401cm;margin-right:0cm;">Enfin, nous avons mis en place un systÃ¨me d'importation d'images pour la gÃ©nÃ©ration de matrice. Pour ce faire, nous analysons les diffÃ©rentes intensitÃ©s de vert dans lâ€™image afin <span style="background-color:transparent;color:#000000;">dâ€™extrapoler </span>la position des arbres dans la matrice. Bien que conscients des limites de cette fonctionnalitÃ© (les zones herbeuses sont <span style="background-color:transparent;">considÃ©rÃ©es comme arbres, la densitÃ© des amas n'est pas respectÃ©e, certains objets peuvent Ãªtre analysÃ©s comme</span> des arbres sans l'Ãªtre...), nous avons dÃ©cidÃ© de nous contenter de ces rÃ©sultats et de revenir amÃ©liorer le systÃ¨me ultÃ©rieurement. </div>


= {{anchor|RefHeading6671714060987}} ProcÃ©dure d'installation et prÃ©-requis =

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Notre application allant Ãªtre mise Ã  disposition de professionnels des forces de lutte contre les incendies pour une phase de tests, il nous a semblÃ© important de rÃ©unir ici quelques conseils afin d'installer correctement l'ensemble des Ã©lÃ©ments nÃ©cessaires au bon fonctionnement de notre simulateur.</div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Etant dÃ©veloppÃ©e en C++ et en ''Qt'', notre application est aussi bien utilisable sous ''Unix'' que sous ''Windows''. Nous allons donc maintenant prÃ©senter les deux procÃ©dures d'installation pour chaque systÃ¨me d'exploitation.</div>


== {{anchor|RefHeading6691714060987}} ProcÃ©dure pour Unix ==

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Pour vÃ©rifier votre version de Qt, vous pouvez ouvrir un terminal et lancer la commande suivante&nbsp;:</div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">~$ qmake --version</div>


<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Si la version est infÃ©rieure Ã  4.8.1 ou si qmake n'est pas reconnu (donc non installÃ©), lancer la commande suivante pour installer les librairies Qt&nbsp;:</div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">sudo apt-get install libqt4-core libqt4-gui </div>


== {{anchor|RefHeading6711714060987}} ProcÃ©dure pour Windows ==

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">A l'heure oÃ¹ nous Ã©crivons ce rapport, la procÃ©dure d'installation de notre application n'est pas encore Ã©tablie pour un systÃ¨me d'exploitation Windows. En effet, la procÃ©dure de compilation et d'Ã©dition de lien est lÃ©gÃ¨rement plus compliquÃ© sur Windows que sur Linux. Ainsi, nous avons dÃ©cidÃ© de reporter la crÃ©ation d'un Ã©xecutable Ã  plus tard, le temps de revoir les diffÃ©rents Ã©lÃ©ments ainsi que d'effectuer les tests de validation pour cette procÃ©dure.</div>


<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

= {{anchor|RefHeading10101714060987}} Conclusion =

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Le motif initial de notre projet Ã©tait de simuler la propagation de feux de forÃªts dans l'optique plus gÃ©nÃ©rale de fournir Ã  un personnel qualifiÃ© un outil facilitant la prise de dÃ©cisions. Ainsi, comme nous avons pu le dÃ©tailler tout au long de ce rapport, nous avons tentÃ© d'apporter un certain nombre d'amÃ©liorations Ã  un automate de base. Nous nous sommes alors intÃ©ressÃ©s aux notions de spÃ©cialisation des espÃ¨ces et de bosquets, au problÃ¨me de l'implÃ©mentation du vent, Ã  la place des interventions humains et enfin Ã  la persistance des rÃ©sultats.</div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Toutefois, pressÃ©s par le temps, nous avons Ã©tÃ© confrontÃ©s Ã  un certain nombre de difficultÃ©s. En effet, nous n'avons pu rÃ©flÃ©chir Ã  la mise en place d'une intelligence artificielle comme nous l'avait suggÃ©rÃ©e M. Lardeux. Par ailleurs, la question du vent reste Ã  approfondir, notamment dans la gestion de sa zone d'effets. </div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Pour conclure, nous aurions souhaitÃ© aborder davantage de paramÃ¨tres. En effet, il nous semble important de pouvoir inclure des variables mÃ©tÃ©orologiques supplÃ©mentaires ou encore le relief du terrain. Enfin, notre dÃ©marche, nous le souhaitons, aboutira Ã  l'obtention d'informations sur les amÃ©liorations Ã  apporter Ã  notre application pour en amÃ©liorer la simulation. </div>


<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>



= RÃ©partition des tÃ¢chesÂ : =

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">Afin d'Ãªtre efficace, nous nous sommes rÃ©partis les tÃ¢ches de maniÃ¨re suivante&nbsp;:</div>

==== UgoÂ : ====

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">- Recherches thÃ©oriques</div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">- SpÃ©cialisation des arbres et bosquets</div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">- Agencement des composants graphiques et de leurs interactions</div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">- Ajout de la notion de coupure et retardateur</div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;">- Plan du rapport</div>


==== FlorianÂ : ====

<div style="margin-left:0cm;margin-right:0cm;">- CrÃ©ation du moteur</div>

- Optimisation de l'affichage et de la propagation du feu

- Chargements et sauvegardes.

- Analyse d'image

- Compilations


==== Travail communÂ : ====

- ImplÃ©mentation du vents

- Affichage de la forÃªt

- Analyse des rÃ©sultats

- Commentaires

- Nettoyage du code

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000000;margin-left:1.275cm;margin-right:0cm;"></div>

<div style="color:#000080;">Introduction</div>


<div style="color:#000080;margin-left:0cm;margin-right:0cm;">PrÃ©sentation de l'automate</div>


<div style="color:#000080;margin-left:0cm;margin-right:0cm;"></div>

<div style="color:#000080;margin-left:0cm;margin-right:0cm;">SpÃ©cialisation des arbres et bosquets</div>


<div style="color:#000080;margin-left:0cm;margin-right:0cm;"></div>

<div style="color:#000080;margin-left:0cm;margin-right:0cm;">Gestion du vent</div>


<div style="color:#000080;margin-left:0cm;margin-right:0cm;"></div>

<div style="color:#000080;margin-left:0cm;margin-right:0cm;">Coupures et retardateurs</div>


<div style="color:#000080;margin-left:0cm;margin-right:0cm;"></div>

<div style="color:#000080;margin-left:0cm;margin-right:0cm;">Sauvegarde et chargement</div>


<div style="color:#000080;margin-left:0cm;margin-right:0cm;"></div>

<div style="color:#000080;margin-left:0cm;margin-right:0cm;">Conclusion</div>


= {{anchor|RefHeading6751714060987}} Sitographie =

<div style="margin-left:0cm;margin-right:0cm;">Retardateur et coupure :</div>** [http://www.prevention-incendie-foret.com/dossier/feu-de-foret.php#.VWb51s_tlBc http://www.prevention-incendie-foret.com/dossier/feu-de-foret.php#.VWb51s_tlBc])
** http://www.dpfm.fr/phocadownload/COUPURES_COMBUSTIBLE/RCC02-1999_analyse_apres_incendie_de_six_coupures_de_combustible.pdf



<div style="margin-left:0cm;margin-right:0cm;">Gestion du vent&nbsp;: </div>* 
** http://www.cairn.info/zen.php?ID_ARTICLE=ETRU_177_0121
** <div style="color:#000000;">''www.interieur.gouv.fr/.../2013%20-%20Dossier_presse_FF_HD.pdf''</div>



<div style="margin-left:0cm;margin-right:0cm;"></div><div style="margin-left:0cm;margin-right:0cm;">Essences d'arbres&nbsp;et bois : </div>** [http://fr.wikipedia.org/wiki/Liste_des_essences_forestiÃ¨res_europÃ©ennes http://fr.wikipedia.org/wiki/Liste_des_essences_foresti%C3%A8res_europ%C3%A9ennes]
** http://www.cndb.org/?p=bois_et_eau<br/>


<div style="margin-left:0cm;margin-right:0cm;">Documentation technique&nbsp;:</div>** [http://doc.qt.io/qt-4.8/ http://doc.qt.io/qt-4.8/]
** http://www.cplusplus.com/reference