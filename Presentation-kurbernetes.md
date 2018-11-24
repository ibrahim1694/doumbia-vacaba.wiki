I.	****PRESENTATION DE KUBERNETES****

Kubernetes est un orchestrateur open source permettant de déployer et de gérer des applications conteneurisées à grande échelle. Kubernetes a été développé à l'origine par Google, sur la base des connaissances acquises par Borg et Omega Projects, que Google utilise pour déployer et redimensionner ses applications internes (par exemple: GMail, YouTube, etc.).

II.	****LES AVANTAGES****

Alors, que fait Kubernetes? En termes simples, il fournit les outils nécessaires à la création et au déploiement d’applications distribuées fiables et évolutives. Pour élaborer davantage, dans les architectures modernes, un grand nombre de services sont fournis sur le réseau via des API. Celles-ci sont livrées via des systèmes de distribution s'exécutant sur plusieurs serveurs et des configurations dans différents emplacements, toutes coordonnant leurs actions via une communication réseau. Finis les jours où nous déployions simplement une application sur une seule machine virtuelle et dirigions un DNS vers celle-ci. La charge est équilibrée et l'évolutivité horizontale est obtenue en rendant les systèmes distribués comme ceux-ci. Nous utilisons quotidiennement ces API exposées, partout dans le monde, ces systèmes devraient être extrêmement fiables et disponibles, c'est-à-dire; ils ne peuvent pas échouer et ne devraient avoir aucun temps d'arrêt. Étant donné que ces services sont accessibles partout dans le monde, ils devraient également être évolutifs, sans refonte radicale du système existant. Kubernetes fournit des services pertinents pour réaliser tout cela pour votre application conteneurisée.
Discutons des principaux avantages de l’utilisation de conteneurs et d’une plate-forme d’orchestration de conteneurs telle que Kubernetes.

1.	****Rapidité****

La vitesse à laquelle vous mettez constamment à jour votre application et déployez ses nouvelles fonctionnalités pour les utilisateurs. De retour dans la journée, pour mettre à jour un logiciel ou pour déployer un nouveau déploiement, il y avait beaucoup de temps morts et était généralement pris à minuit ou le week-end lorsque le trafic utilisateur était minimal. Toutefois, vous devez noter que lors du déploiement continu de nouvelles fonctionnalités avec un temps d'arrêt, la vélocité n’augmente pas. L'objectif est de mettre à jour l'application sans interruption, car les utilisateurs s'attendent à un temps de disponibilité constant. Par conséquent, la vélocité se mesure au nombre de fonctionnalités que vous pouvez expédier par heure tout en maintenant un service hautement disponible.
Les concepts de base de Kubernetes permettant une vitesse élevée sont l’immuabilité, la configuration déclarative et les systèmes d’auto-guérison, décrits ci-dessous.

****2.	-Immutabilité****

Containers et Kubernetes encouragent les développeurs à construire des systèmes distribués respectant les principes d'infrastructure immuable. Dans une infrastructure immuable, un artefact créé ne sera pas modifié lors des modifications apportées par l'utilisateur.
La manière traditionnelle de faire des choses avec une infrastructure modifiable consistait à permettre aux modifications d’être apportées par-dessus des objets existants en tant que mises à jour incrémentielles. Par conséquent, l'état actuel de l'infrastructure ne peut pas être représenté sous la forme d'un artefact unique, mais plutôt d'une accumulation de mises à jour et de modifications incrémentielles de cet artefact.
Pour mettre à jour une application de manière traditionnelle, connectez-vous à un ordinateur virtuel ou à un conteneur existant, téléchargez les derniers fichiers binaires de votre application, supprimez le serveur, puis redémarrez-le. En cas de problème, avec plusieurs mises à jour, vous ne pouvez pas enregistrer le nombre de mises à jour que vous avez déployées et à quel moment les erreurs ont commencé à se produire.
Dans une infrastructure immuable, si vous souhaitez mettre à jour votre application, vous créez simplement une nouvelle image de conteneur avec une nouvelle balise et vous la déployez, ce qui tue l'ancien conteneur avec l'ancienne version d'image. De cette façon, vous avez toujours un enregistrement d'artefact de ce que vous avez fait et s'il y avait une erreur dans votre nouvelle image, vous pouvez facilement revenir à l'image précédente.

****3.	Configuration déclarative****

Tout dans kubernetes est un objet de configuration déclaratif qui représente l'état souhaité du système. Il s'agit d'une alternative à la configuration impérative traditionnelle, dans laquelle l'état du système est défini par l'exécution d'une série d'instructions plutôt que par une déclaration de l'état souhaité du système.

Un exemple pour expliquer ce qui précède est simplement, considérons une tâche consistant à exécuter 3 réplicas d’un logiciel. Avec une configuration impérative, ce serait «exécuter A, exécuter B, exécuter C», alors que dans la configuration déclarative, il s'agirait simplement de «répliques = 3».

La configuration déclarative permet à l'utilisateur de décrire exactement l'état du système et est beaucoup moins sujet aux erreurs. Les outils de développement traditionnels tels que le contrôle de source, les tests unitaires, etc. peuvent être utilisés avec des configurations déclaratives de manière impossible avec des configurations impératives. Cela rend les retours en arrière assez faciles pour les kubernetes, ce qui est impossible avec les configurations impératives. Les systèmes impératifs décrivent en gros comment aller du point A au point B, mais incluent rarement des instructions inverses pour vous récupérer.

****4.	Systèmes d'auto-guérison****

Lorsque kubernetes reçoit une configuration d'état souhaitée, il ne prend pas simplement des actions pour faire en sorte que l'état actuel corresponde à l'état souhaité en une seule fois, mais il effectue en permanence des actions pour s'assurer qu'il le reste au fil du temps.

Par exemple, si vous affirmez l’état souhaité de 3 répliques d’une application donnée, kubernetes ne créera pas seulement 3 répliques, mais garantira en permanence l’existence de 3 répliques exactement. Si vous en détruisez manuellement un, kubernetes en remettra un pour qu'il corresponde à l'état souhaité.

**5.	Services de mise à l'échelle**

mesure que le produit se développe, vous devez faire évoluer votre logiciel et les équipes qui y travaillent. Kubernetes réalise l'évolutivité en privilégiant les architectures découplées.

****6.	Découplage****

Dans une architecture découplée, chaque composant est séparé des autres composants par des API définies et des équilibreurs de charge de service. Les API fournissent un tampon entre l'implémenteur et le consommateur, et les équilibreurs de charge fournissent un tampon entre les instances en cours d'exécution de chaque service. Le découplage des composants via des équilibreurs de charge facilite la mise à l'échelle des programmes composant votre service, car il est possible d'augmenter la taille du programme sans ajuster ni reconfigurer les autres couches de votre service.

****II.LES INCONVENIENTS****

Initialisation du travail avec Kubernetes
Lorsque nous avons découvert la technologie Kubernetes et commencé à parcourir sa documentation, il s’est avéré qu’elle n’était pas très conviviale. La communauté Internet n’a pas semblé très optimiste quant à la façon dont l’utilisation était expliquée et, en parcourant les fichiers, il semblait parfois assez compliqué d’aller de l’avant.

****1.	Incompatibilité avec certaines tâches****

Thomas Bittman fait remarquer que les conteneurs, bien que polyvalents, sont loin de pouvoir remplacer tous les déploiements de machines virtuelles (VM) existants. En effet, tout comme d'anciennes applications se prêtaient mieux à des déploiements physiques aux premiers temps de la virtualisation, certaines applications ne conviennent pas du tout à une virtualisation en conteneurs.
Par exemple, les conteneurs sont la solution idéale pour le développement d'applications de type microservice. Cette approche permet de configurer des applications plus complexes à partir de composants élémentaires, chacun de ces composants étant déployé dans un conteneur et les conteneurs constitutifs étant reliés entre eux pour former l'application complète.
Pour faire évoluer les fonctionnalités de l'application, il suffit alors de déployer de nouveaux conteneurs renfermant les composants appropriés au lieu de créer entièrement de nouvelles itérations de l'application.
Cependant, certaines applications ne peuvent fonctionner que de façon monolithique. Ainsi conçues, elles sont difficilement compatibles avec des avantages tels que l'évolutivité ou le déploiement rapide. Dans ces cas-là, les conteneurs ne font que rigidifier encore la charge de travail.
La meilleure méthode consiste souvent à faire des essais pour voir quelles applications existantes peuvent bénéficier d'une conteneurisation. Les nouveaux modèles de développement d'applications en tireront sans doute parti. En revanche, les applications qui ne se prêtent pas à cette transformation pourront toujours s'exécuter comme des VM entièrement fonctionnelles adossées à un hyperviseur conventionnel.
Comme l'indique un architecte informatique d'une grande compagnie d'assurance, « Les conteneurs sont intéressants, mais notre équipe informatique aurait pas mal de retard à rattraper pour apprendre à s'en servir correctement. »

****2.	Problème des dépendances****

Les VM classiques sont extrêmement autonomes, chacune comprenant un système d'exploitation (OS) unique, des pilotes et des composants d'application. Elles peuvent également migrer vers n'importe quel autre système du moment qu'un hyperviseur approprié est disponible.
De leur côté, les conteneurs s'exécutent sur un OS et partagent la majeure partie du noyau sous-jacent ainsi qu'un grand nombre de fichiers binaires et de bibliothèques. D'après Bittman, les dépendances imposées aux conteneurs peuvent limiter la portabilité entre serveurs.
Par exemple, les conteneurs Linux sous Docker ne peuvent pas être exécutés sur les versions actuelles de Windows Server.
La réponse est plus un constat qu'une véritable solution : les conteneurs peuvent être créés et multipliés en quelques secondes, tandis que les systèmes d'exploitation évoluent pour créer des variantes « micro » ou « nano » capables d'offrir une formidable stabilité et des redémarrages extrêmement rapides.
Au niveau natif, les conteneurs sont plus disponibles dans ces environnements et il est toujours possible de les déplacer ou d'en supprimer tant que d'autres serveurs sont disponible dans le Datacenter.




****CONCLUSION****

Grâce à ces principes, Kubernetes est plus robuste, extensible, portable et facile à migrer. C'est pourquoi Kubernetes est en train de devenir rapidement la norme du secteur pour le déploiement de charges de travail sur des systèmes distribués.
Le Sommet Open Source connecte l’écosystème Open Source sous un même toit. Il couvre les technologies open source de base; aide les leaders d'écosystème à naviguer dans la transformation open source avec le sommet sur la diversité et l'autonomisation et suit les activités et la conformité; et explore les dernières technologies et les dernières tendances concernant l'open source, y compris la mise en réseau, l'informatique en nuage, l'informatique de pointe, l'IA et bien plus encore. C'est une opportunité extraordinaire pour la pollinisation croisée entre les développeurs, administrateurs système, les professionnels de Dev OPS et les architectes informatiques qui dirigent l'avenir de la technologie.
