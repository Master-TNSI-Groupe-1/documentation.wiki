# Flux de populations – Alertes et conseils

## Objectif

Le projet de groupe a pour but d'expérimenter la gestion de projet et d'appliquer les connaissances acquises dans
les différents modules en manipulant des outils NTIC. Le but est ici d’expérimenter des organisation réseaux et
logicielles offrant la possibilité d’utiliser des services dans un cadre mobile et en absence d’infrastructure.

## Organisation

Les promotions de M2 TNSI FI et FA formeront trois équipes et collaboreront à un objectif commun en mettant
en oeuvre les acquis de la formation.
* Equipe 1 : M2 TNSI FI gr TP1+ gr TP2
* Equipe 2 : M2 TNSI FA gr TP 1
* Equipe 3 : M2 TNSI FA gr TP 2

Le sujet de projet est présenté sous la forme d'un appel d'offre auquel l’équipe doit répondre. Chaque étudiant
prendra un rôle précis dans l'équipe (Chef de projet, Architecte, Administrateur Bases de Données, Intégrateur,
Développeur, Testeur, Expert, Consultant, Ingénieur sécurité, Documentaliste, etc.).

## Sujet

Le sujet pour l'année 2019/2020 est de réaliser une application permettant de rendre compte des flux de personnes
dans un environnement géographique défini.

## Outils

Les plateformes libres seront privilégiées sauf s’il existe seulement des solutions propriétaires, ou bien que ces
dernières soient beaucoup plus adaptées.

## Calendrier
- Le projet de groupe se déroule sur 2 semaines.

- La réunion de démarrage ("Kick-off meeting") a lieu le premier jour (1/2 journée) de la mise en place du projet).
-- Affectation des rôles (Désignation du chef de projet)
-- Répartition des expertises
--- Les experts devront nous informer dès que possible du matériel nécessaire à leur travail.
-- Elaboration d'un calendrier
--- Prévoir des réunions d'équipe pour suivre et valider les grandes lignes de la conception de votre projet et les tâches à réaliser.

- Réalisation du projet
-- Un dossier rédigé (en pdf) devra être remis le 20 décembre 16h (dépôt Moodle fermé à 16h01). Ce dossier contiendra la documentation technique du projet (manuel d'utilisation, d'administration, d'installation, rapport de bugs, de failles de sécurité, plaquette publicitaire …) et la documentation liée à la gestion à votre projet (sans oublier un lien vers le GIT du projet). Le chef de projet rendra un rapport sur la gestion du projet et l'équipe de développement. Ce dossier figera les fonctionnalités prévues pour l’application.
Les fonctionnalités présentées dans le rapport devront être fonctionnelles le jour de la démo.
Une présentation sera organisée en fin de première semaine de la rentrée (8 ou 9 janvier 2020). La démo aura lieu après la soutenance.

## Conseils

- N’attendez pas la veille de la soutenance pour intégrer et tester les différents modules de vos réalisations.
- N’attendez pas le dernier moment pour réserver et emprunter les ouvrages intéressants pour votre projet à la
BU.
- Décomposez votre projet en tâches, affectez-y des priorités par degré d'importance.
- Contrôlez l'avancement de chacune de ces tâches. Gérez les priorités ! (C’est le rôle du chef de projet)
- Rédigez les documents à rendre tout au long du projet.
- Faites un point chaque fin de journée (voire chaque demi-journée)
- Ne négligez pas la sécurité du système
- Programmez modulaire, quels que soient les langages


# Appel d'offre

En règle générale, dans un lieu public, pour optimiser l’énergie (lumières, chauffage, etc.), pour garantir une sécurité des personnes, pour monitorer les actions menées, il est intéressant de pouvoir se rendre compte des personnes présentes et mouvements généraux s’opérant dans la zone d’intérêt.
L’idée est donc ici dans un premier temps de fournir une application permettant collecter les informations concernant les personnes présentes, leurs mouvements, si possible leurs activités. Prenez comme exemple les étudiants présents sur un campus universitaire, disposant tous de smartphones. Votre solution pourra adresser cet exemple mais vous devez prévoir une architecture assez flexible et évolutive pour que votre solution puisse adresser un autre environnement (lycée, centre-ville, festival, musée, etc.).

A partir des données collectées, vous pouvez mettre en place des aides plus ou moins évoluées pour les usagers et plus ou moins ciblées en fonctions des préférences. Par exemple identifier une file d’attente trop longue au RU, un cours annulé, un événement intéressant (regroupement de personnes), détecter un problème (début d’incendie avec un mouvement de reculs de plusieurs usagers).

L’application offrira les fonctionnalités suivantes :
- Les utilisateurs pourront se connecter et être identifiés pour avoir un aperçu des informations sur la zone.
- La possibilité de s’abonner à des types d’évènements intéressant (pas besoin de notifier du monde au RU si l’utilisateur ne compte pas y manger)
- Pouvoir notifier des différents évènements au moment opportun.
- S’appuyer également sur des données complémentaires autres que les smartphones (capteurs) pour affiner les informations disponibles.
- Permettre une supervision (web, mobile, tv) pour les responsables du site.
- Attention à la partie consommation d’énergie pour les services mobiles.
- Identifier, voir prévoir, des comportements nécessitants alertes ou réaction de la sécurité. Vous serez force de
proposition pour cette partie afin de vous différencier des projets concurrents.

## Matériels disponibles pouvant être intégrés à la démo :

- Capteurs z-waves (mouvement, température, humidité, etc.) + Raspberry Pi 3b+
- Apple TV
- Amazon Echo
- Autres en fonction des besoins et des disponibilités (tablettes, capteurs, casque de RV)



# Conception gestion des deux points d'entrée de données GPS/Capteur.

Conception qui répond a la problématique : 

Comment faisons nous si l'utilisateur à la géolocalisation activé et que le lieu dans lequel l'utilisateur entre possède un capteur. Pour ne pas incrémenté le flux instantanée du lieu de 2 mais de 1.


## DÉBUT PROCÉDURE

### ACTION APP MOBILE 

L'utilisateur s'abonne au flux de détection de changement de géolocalisation.
Lorsque l'on detect un changement de géolocalisation, on indique via les websocket (pour limiter la consommation d'énergie que provoquerais le pull request) notre position actuelle au serveur WEB SOCKET.

###  ACTION SERVER WEB SOCKET 
Le serveur reçoit cette géolocalisation & les infos concernant l'émetteur.
- Nous faisons un GET de tous les lieus de la BDD.
-- # Voir avec le gestionnaire BDD si on ne peut pas optimiser l'instruction ci-dessus avec une procédure stocké.

- On les parcours tous.
  - On récupère la zone de géolocalisation appartenant au lieux courant
  - On regarde si notre géolocalisation (fournis par l'utilisateur) est comprise dans la zone de geolocalisation fournis par le lieux courant. (voir #GEOPOS_ALGO)

  - Si notre position est a l'interieur de cette zone. 
    - Si le lieu detecté ne contiens pas de CAPTEUR
         - on incrémente le compteur instantané.
         - on sauvegarde la présence de l'utilisateur X dans le lieu Y dans un mapping local
    - Si la localisation détecte contiens un CAPTEUR
         - on incrémente PAS le compteur instantané -> on le laisse l'utilisateur ce diriger vers le CAPTEUR

  - Si notre position est à l'extérieur de la zone
    - On regarde si l'utilisateur est sauvegardé dans le mapping local 
    - Si l'utilisateur est présent dans le mapping local 
       - On récupère le lieu.
       - On décrémente le compteur instantané.
       - On supprime du mapping local l'utilisateur.

## FIN PROCEDURE

