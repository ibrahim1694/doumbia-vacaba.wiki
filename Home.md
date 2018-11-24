I.****	PRESENTATION DE DOCKER********

Docker est un projet Open-Source, distribué en tant que tel depuis mars 2013. A l'heure actuelle, Docker c'est plus de 13 500 forks et 1 700 contributeurs sur leur page Github. Autant dire qu'en quelques années, le projet a gagné en popularité jusqu'à même son intégration native sur certains systèmes, par exemple, les NAS de la marque Synology.
Avant de parler de Docker, nous devons définir la notion de Conteneurs.
Un conteneur, en informatique, est un ensemble de processus qui sont isolés du reste du système hôte. Le conteneur s'exécute à partir d'une image contenant tous les fichiers nécessaires à son exécution (dépendances par exemple). Ainsi, de cette manière, le conteneur propose une solution portable permettant une exécution d'application fiable entre plusieurs machines. De cette manière, en transférant le code et son environnement, la situation du code se lançant à merveille sur notre ordinateur personnel, mais qui ne fonctionne plus sur l'ordinateur d'un autre individu n'a plus lieu d'être.
L'un des autres aspects intéressants des conteneurs est leur isolation. En effet, les conteneurs sont isolés via l'OS, ils partagent le même noyau, mais sont complètement indépendants les uns des autres. Via différents outils les conteneurs vont permettre leur isolation, allocation des ressources... :
Les Namespaces vont avoir pour but d'isoler les processus, pour que chaque conteneur n'ait accès qu'à leurs process. Cette isolation va concerner aussi le réseau, car le conteneur va posséder sa propre interface réseau, ainsi que les mounts (pour isoler chaque filesystem). Cette isolation via namespace concerne donc chaque ressource qui va être partagée entre le système hôte et le conteneur et permet son isolation. Les groupes de contrôles vont avoir pour but de gérer et contrôler les accès aux ressources, mais aussi de mesurer l'empreinte en consommation des conteneurs présents.
Comme vu juste au-dessus, les conteneurs n'embarquent pas d'OS à proprement parlé, ce qui fait qu'ils sont très légers, là ou une Machine virtuelle classique va virtualiser l'OS, ses pilotes, des phériphériques... et enfin l'application, le conteneur lui va se contenter du minimum pour fonctionner en se basant sur les ressources déjà existantes de l'OS hôte.
Ces Vm "light" ouvrent de nouvelles portes et donnent un nouveau regard sur la virtualisation en entreprise. Prenons par exemple le cas d'une entreprise développant des logiciels. Pour lancer une phase de test de son produit, elle doit mettre en place plusieurs environnements qui pourraient montrer des bugs inconnus. A ce moment-là que va-t-elle choisir ? Utiliser 10-100-1000 machines virtuelles ? Cela serait extrêment coûteux et très gourmand en ressources, c'est dans ce genre de situation que les conteneurs semblent en tout point disposés à réaliser ce genre de tests de manière bien plus optimale.
La philosophie de Docker est "Build, Ship, and Run Any App, Anywhere", cette phrase résume à elle seule tout l'intérêt et le fonctionnement de Docker. Via cette technologie, vous allez pouvoir développer votre application dans un conteneur Docker en utilisant la distribution et les outils de votre choix. Par la suite, vous allez pouvoir envoyer votre conteneur où vous le souhaitez que ce soit une personne ou une entité physique ou bien un cloud. Par la suite, vous allez pouvoir lancer votre application avec une certaine liberté d'action (gestion jusqu'à 1000 noeuds, update rapide sans latence...).
Docker est donc ce que l'on va appeler un "Hyperviseur" de conteneurs, grâce à lui vous allez pouvoir gérer et déployer facilement vos conteneurs, mais il ne s'arrête pas là.
L'architecture de Docker est divisée en trois parties :
•	Docker_Client
•	Docker_Host
•	Registry
Le Docker_Host contient le Daemon (processus) de Docker. C'est via celui-ci que nous allons pouvoir instancier un conteneur à partir d'une image système (de type Ubuntu par exemple).
Docker_Client est une application en lignes de commande qui vont permettre une communication entre l'utilisateur et le daemon présent dans le Docker_Host.
Registry est un serveur permettant l'envoi, le stockage, et la récuperation de vos images Docker stockées dans un registre privé. Nous y trouvons aussi le Docker hub, qui met à disposition des images prêtes à l'emploi, qu'elles soient vierges ou pour une utilisation spécifique (une fresh install d'Ubuntu ou le même système avec un serveur Nginx préconfiguré) dans un registre public.

 
**II.	LES AVANTAGES**

Nous avons plusieurs avantages à l’utilisation de Docker dans les domaines du Web mais aussi de l’IT. Les services IT proposent de plus en plus de services orientés web, les conteneurs pourraient être un élément clef pour accélérer leurs transitions vers le cloud.
Contrairement à un serveur virtuel sous Linux, le conteneur n’a besoin que de quelques centaines Mo de disques. L’empreinte mémoire est aussi réduite, car nous n’avons que de la mémoire utilisée pour l’application (pas de couche OS). Il est ainsi plus rapide à démarrer mais aussi à déplacer d’une machine à une autre.
Après la récupération d’un Template, qui se fait en une commande, il suffit d’une autre commande pour exécuter le conteneur, celui-ci démarre en quelques secondes. On peut ajouter des paramètres lors du démarrage qui seront transmis au conteneur. On va par exemple spécifier l’accès à la base de données ou d’autres paramètres d’automatisation.
L’idéal reste la mise en place d’une gestion de configuration, grâce à elle, vos conteneurs seront autonomes. On gère ses conteneurs comme on gère un package logiciel, cette facilité permet au développeur de pouvoir provisionner les environnements qui sont déployés en production par exemple sans 
Il y a peu de formats d’enveloppes virtuelles qui soient nativement multi-cloud. Il est toujours compliqué de récupérer sur sa ferme VMware son POC fait sur AWS, ou encore migrer sa machine virtuelle Openstack sur une Ressource Group Azure…
Avec Docker, vous pouvez, en quelques secondes, déployer votre test fait en local sur votre poste, en production sur la très grande majorité des Clouds (pour ne pas dire tous).
Les nouvelles applications métiers, sites Web et nouvelles applications IT, se composent maintenant de micro-services, à l’inverse d’une application contenue dans un seul serveur et une seule application.
On va trouver des serveurs HTTP, des serveurs de cache, des répartiteurs de charge, des bases de données clés/valeurs, moteur d’API en nodejs….
Cette tendance répond à plusieurs objectifs :
•	Améliorer l’élasticité d’une application,
•	Augmenter la performance, chaque brique a un usage précis, dans laquelle elle est optimisée,
•	L’architecture logicielle est aussi orientée microservices, le déploiement en continu est facilité car on n’impacte pas tout le code de l’application lors d’une modification, mais un seul module par exemple.
Bref on fonctionne de manière modulaire, l’application n’est plus monolithique et cela apporte de la flexibilité et réduit les risques.
Docker facilite grandement ce mode de fonctionnement, que cela soit dans le déploiement et le maintien en condition opérationnelle des briques de l’application, que pour le déploiement et le développement. Chaque microservice de l’application pourra être packagé dans un conteneur.

II.****	LES INCONVENIENTS****

Même si Docker apporte beaucoup d’autonomie, les situations sont nombreuses dans lesquelles le besoin d’accompagnement par un prestataire d’infrastructures spécialisé se fera sentir :
•	Dans le cas où le développeur n’a pas d’équipe infrastructures, il doit se débrouiller seul pour déployer sur une plateforme publique, et cela peut être moins simple que cela ne semble,
•	Passé le cap du développement, on doit souvent sortir de l’environnement de conteneur pour revenir dans un environnement plus classique de production (IaaS, machine virtuelle, etc…).
•	Enfin les équipes infrastructures internes d’une entreprise peuvent proposer ce type de service à leurs développeurs, mais rechercheront un accompagnement externe pour la phase de production




****CONCLUSION****
Avec une prise en main rapide et une efficacité redoutable, nombreux sont ceux qui développent et testent à l’intérieur d’un conteneur Docker. Le développeur peut rapidement et facilement disposer des environnements de développement sans demander le déploiement de VM à son prestataire ou son équipe d’infrastructures. Il est plus autonome.
