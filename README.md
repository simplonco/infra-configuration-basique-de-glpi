---
title: "Configuration basique de GLPI"
description: "Familiarise-toi avec l'outil de ticketing GLPI : utilisateurs, profils, entités, lieux, catégories et champs obligatoires"
show_toc: true
---

## Introduction

Dans cette ressource, tu vas t'initier à la configuration basique de l'outil GLPI.  
GLPI est une application web distribuée sous licence [GPL](https://fr.wikipedia.org/wiki/Licence_publique_g%C3%A9n%C3%A9rale_GNU) qui aide les entreprises à gérer leur système d'information.  
En tant que logiciel de gestion des services informatique ([ITSM](https://fr.wikipedia.org/wiki/Gestion_des_services_informatiques) - Information Technology Service Management), les principales caractéristiques de GLPI sont les suivantes :

* **Helpdesk**
    - Gestion des incidents, des demandes, des problèmes, des changements
    - Gestion des [SLA](https://fr.wikipedia.org/wiki/Service-level_agreement)
    - Base de connaissances
    - Sondage sur la satisfaction client
    - Tableau de bord
    - ...
* [**CMDB**](https://fr.wikipedia.org/wiki/Configuration_management_database)
    - Inventaire
    - Analyse d'impact
    - Gestion des licences, logiciels, racks
    - Cycle de vie des actifs
    - ...
* **Gestion de projet**
    - Kanban
    - GANTT
    - Gestion d'équipe
    - ...
* **Gestion administrative et financière**
    - Gestion budgétaire
    - Gestion des fournisseurs et des contacts
    - Gestion des contrats
    - ...

---

![](images/logo-glpi.png)

---

## 🤓 Objectifs

- ✅ Configurer les utilisateurs, les groupes et mettre en place les habilitations
- ✅ Créer des entités et des lieux
- ✅ Créer des catégories d'incidents et de demandes
- ✅ Configurer les champs obligatoires lors de la saisie d'un ticket

## 🧳 Pré-requis

Pour cette ressource tu as besoin d'un serveur GLPI fonctionnel tournant sous Debian ou Ubuntu.

Cette ressource a été réalisée avec GLPI 10.0. La ressource d'installation ci-dessous installe la version 10.0.10, qui convient. Avec une version plus récente (GLPI 11), certains menus ou libellés peuvent être légèrement différents.
{:.alert-info}

Tu peux te référer à la ressource suivante pour installer un serveur GLPI :

[Voir la ressource "Installation d'un serveur Glpi"](https://simplonco.github.io/infra-installation-d-un-serveur-glpi/)

---

## 😎 Avant de commencer

**Documentation**

Tu trouveras toute la documentation nécessaire à la configuration d'un serveur GLPI directement sur le site officiel, dans la partie **Documentation**, plus précisément dans la partie **Modules** de la **documentation utilisateur**.

[https://glpi-user-documentation.readthedocs.io/fr/master/index.html](https://glpi-user-documentation.readthedocs.io/fr/master/index.html)
{:.alert-info}

---

## 👯 Utilisateurs, groupes et habilitations

### Les comptes utilisateurs par défaut de GLPI

Lors de l’installation de GLPI, plusieurs **comptes et mots de passe associés** sont créés **par défaut**.

| Compte pré-créé | Login | Mot de passe |
|---|---|---|
|Compte administrateur|glpi|glpi|
|Compte tech|tech|tech|
|Compte normal|normal|normal|
|Compte postonly|post-only|postonly|

Il est possible et fortement conseillé en production de modifier les mots de passe par défaut de ces quatre comptes et d'ajouter selon les besoins de nouveaux comptes utilisateurs via le menu **Administration > Utilisateurs**.

Cet ajout de nouveaux comptes utilisateurs peut se faire par importation de comptes existants dans l’annuaire de l’organisation. L’annuaire Microsoft **Active Directory** peut être utilisé.

### Les profils des comptes utilisateurs

Un **profil** est une **liste d’habilitations**, définissant pour chaque fonction de l’application, l’autorisation de l’utiliser ou pas. Cela permet de définir des catégories d’usage (cas d’utilisation) de GLPI que tu attribues ensuite à chaque utilisateur sur une ou plusieurs entités.

Il est possible de créer de nouveaux profils, de modifier les profils par défaut, ou de les supprimer permettant ainsi une **gestion extrêmement fine et flexible des droits d'accès**.

Les quatre comptes prédéfinis disposent des profils suivants :

- **glpi** : profil **Super-Admin**
- **normal** : profil **Observer**
- **post-only** : profil **Self-Service**
- **tech** : profil **Technician**

La gestion des profils se fait à partir du menu **Administration > Profils** et nécessite d’avoir un profil super-admin. Tu dois donc être connecté avec le profil **super-admin** (comme le compte **glpi** natif par exemple).

Un profil est attribué à un ou plusieurs utilisateurs sur une entité. C’est de cette manière que sont définies les habilitations.

On ne peut pas attribuer de profil à un groupe comme on pourrait le faire à travers un serveur Active Directory par exemple (dans l'AD : chaque objet utilisateur qui est dans un groupe dispose des droits attribués au groupe).  
Dans GLPI il y a des Groupes, et des Profils.

* Les Groupes gèrent seulement ce que peuvent faire les personnes dans les tickets, c'est une entité de gestion des tickets : groupe helpdesk, groupe N2, groupe DBA ...
* Les Profils gèrent les droits sur Glpi : profil admin, technicien, simple utilisateur ...

Il est possible d’**associer plusieurs profils à un utilisateur** selon les différents rôles qu’il a dans l’organisation. Dans GLPI il faudra basculer entre les profils pour bénéficier des droits nécessaires. Tu peux basculer entre les profils en cliquant sur le petit chevron dans le coin supérieur droit, puis en cliquant sur ton profil de compte.
{:.alert-info}

### Les groupes d'utilisateurs

La **création de groupes sous GLPI** permet par exemple de regrouper tous les utilisateurs d'un même service, et simplifiera notamment les paramétrages de notifications par mail ou encore la création des responsabilités concernant les équipements inventoriés.

De plus, il est également possible de **définir un ensemble de règles** chargées de réaliser des actions automatiquement. Par exemple, tous les clients GLPI appartenant au groupe “entreprises prioritaires” émettront automatiquement des tickets d'incidents avec une priorité maximale.

→ La création de groupes se fait à partir du **menu Administration > groupes** puis en cliquant sur l’icône **+**  
→ Saisis les informations du groupe et à minima son **nom** et une **description**. Puis clique sur le bouton **Ajouter**  
→ Après la création du groupe, tu pourras y inclure les utilisateurs

---

## 📌 Entités et lieux

Les entités ont un rôle important dans GLPI en permettant de placer géographiquement les éléments de l’inventaire (matériels, utilisateurs). Ce sont des sous-ensembles de la structure gérée par GLPI et se présentent sous la forme d’un découpage arborescent afin de représenter au mieux la réalité (par exemple : Bâtiment/Étage ou bien Pays/Région/ville). Ce découpage permet également de gérer les droits donnés aux utilisateurs en restreignant la configuration et la visibilité pour chaque utilisateur à une ou plusieurs branches de cette arborescence.  
Pour affiner ensuite la localisation des équipements, on définit les lieux où ils se trouvent.  
Par exemple, on ne pourra pas rattacher un ordinateur à un commutateur s’ils ne sont pas dans un même lieu. Quand un technicien doit intervenir sur une machine, il doit savoir exactement où elle se trouve et éventuellement à quel port du commutateur elle est connectée.

### Créer une arborescence d'entité

Les entités de premier niveau sont celles directement placées sous l’entité racine. C’est à partir de cette entité racine que tu peux créer ton arborescence d’entités. Pour cela il est nécessaire de savoir quelle arborescence tu souhaites obtenir.

Par exemple tu peux gérer les villes et les bâtiments, comme des entités.  
Par contre les étages et les bureaux, qui sont à un niveau de détail plus élevé, seront gérés comme des lieux pour permettre de situer précisément les éléments d’inventaires.

Configuration de l'entité racine :  
→ Clique sur le menu **Administration** puis sélectionne **Entités**.  
→ Clique sur **Entité racine** pour ouvrir une fenêtre te permettant de modifier son nom.  
→ Valide

Création d'une entité comme enfant de l'entité racine :

→ Clique sur **+ Ajouter** qui se trouve dans le bandeau supérieur, saisis le nom dans le champ approprié **Nom** et sélectionne ton entité racine dans le champ "**Comme enfant de**" afin de créer une arborescence d'entité.

### Création de l'arborescence des lieux

Pour créer un lieu dans une entité, il te faut sélectionner l'entité en premier lieu, car la possibilité de choisir l'entité n'est pas proposée lors de la création du lieu et tu créerais ton lieu dans l'entité racine automatiquement.
{:.alert-warning}

**Pour "travailler" dans l'entité de ton choix, il faut te rendre dans le coin supérieur droit, déployer le menu déroulant où se trouve ton habilitation. Tu verras un sous-menu te proposant de sélectionner la sous-entité.**

→ Après avoir **sélectionné ta sous-entité**, rends-toi dans le menu **Configuration** puis **Intitulés**, effectue une recherche du mot clé **lieu**.  
→ Après avoir cliqué sur **+ Ajouter** dans le bandeau supérieur, tu pourras ajouter ton lieu. Enregistre la modification.

Pour créer l'arborescence des lieux, tu effectues la même manipulation mais n'oublie pas de modifier le champ "**Comme enfant de**" lors de sa création pour créer un lieu appartenant à un lieu de hiérarchie supérieure.

Depuis une entité de niveau supérieur, tu ne pourras pas voir les lieux appartenant aux sous-entités. Même règle depuis une sous-entité A qui n'aura pas accès aux ressources de la sous-entité B.  
Les entités sont donc à manipuler avec précaution !!!
{:.alert-warning}

Voilà, tu sais à présent créer une arborescence d'entité et de lieu.

---

## 🔖 Les catégories

Avant tout, commençons par nous poser les questions les plus fondamentales :

- Pourquoi se préoccuper de la catégorisation des incidents et des demandes ?
- As-tu vraiment besoin de ces informations ?
- Ne peux-tu pas juste enregistrer un ticket et en rester là ?

La catégorisation des incidents a deux objectifs principaux : **l'acheminement** ou le **rapport**.

La catégorisation te permet d'**acheminer rapidement un ticket vers l'équipe compétente**. Dans la plupart des cas, il s'agit d'un processus manuel, mais dans certains cas, il est automatisé sur la base de mots déclencheurs.

Les catégories peuvent aussi t'aider pour l'**analyse des causes profondes**. Tu obtiens ainsi un aperçu de la **nature des incidents récurrents**, ce qui te permet de résoudre des problèmes sous-jacents, de générer des éléments de connaissances pertinents ou d'automatiser des processus tels que la réinitialisation des mots de passe.

Concrètement, lorsqu'un utilisateur ou un collaborateur va créer un ticket de demande ou d'incident, il pourra sélectionner la catégorie de ticket parmi celles que tu auras prédéfinies.

### Comment organiser ses catégories ?

Chaque entreprise va créer sa propre organisation, il est toutefois considéré comme une bonne pratique de fonder les catégories sur les services et symptômes.

La catégorie principale ou de niveau 1 concerne les services que l'entreprise fournit, par exemple "**e-mail**", "**lieu de travail**" ou "**arrivée/départ d'un employé**". Pour chaque catégorie, tu répertories les symptômes liés à ces services, comme "**e-mail bloqué**", "**demander un article pour le lieu de travail**" ou "**nouvelle embauche**".

> **Conseils**
> 1. Ne rends pas tes sous-catégories trop spécifiques car lorsque les utilisateurs renseignent un ticket, ils ne connaissent pas forcément la cause de l'incident, comment pourraient-ils choisir entre "*serveur de messagerie injoignable*" et "*bug client messagerie*" ? Ne vaut-il pas mieux renseigner simplement une catégorie "*e-mail*" ?
> 2. Ne commence pas à créer des niveaux de catégories, puis des sous-niveaux, et encore des sous-niveaux etc... Si l'arborescence est trop complexe, tes utilisateurs risquent de perdre du temps à naviguer et trouver le bon item. Je te conseille de **limiter les niveaux à 2 ou 3**, ou du moins, à n'en créer pas **plus que nécessaire**. Facile à dire, mais dans la pratique ... à toi de voir. 😜
> 3. N'indique pas les objets dans tes catégories. Par exemple, l'objet "pc portable" n'a rien à faire ici. Il est préférable que le type de matériel soit mentionné dans le ticket lui-même, ou bien tu peux aussi lier un objet à un ticket.
> 4. Ne crée pas de catégorie correspondant au département ou à l'équipe. Le problème est que, lorsqu'on enregistre un ticket, souvent on ne sait pas qui le traitera.
> 5. Essaie de limiter le nombre de catégories. Base-toi sur le principe de 7X7. 7 catégories et 7 sous-catégories par catégorie. Cette recommandation est à adapter bien entendu.
> 6. Crée une catégorie "**Autre**". Si les utilisateurs ne savent pas exactement quelle catégorie renseigner lors de la création d'un ticket, ils seront forcés d'utiliser une catégorie non appropriée si tu n'as pas cette catégorie magique. De plus, si cette catégorie "Autre" est toujours remplie, cela te donnera des informations utiles à l'amélioration de tes catégories.

### Création des catégories dans GLPI

Même procédé que pour l'intitulé **Lieu** :

→ Tu te rends dans le menu **Configuration** puis **Intitulés** et tu effectues une recherche sur le mot clé **Catégorie**.  
→ Sélectionne **Catégorie ITIL** et crée tes catégories et sous-catégories.

À présent les catégories n'ont plus de secret pour toi.

---

## 📋 Les champs obligatoires lors de la saisie d'un ticket

Rendre certains champs obligatoires lors de la création d'un ticket d'incident dans un système comme GLPI présente plusieurs avantages :

1. **Information complète :** En rendant certains champs obligatoires, tu t'assures que les utilisateurs fournissent des informations complètes et pertinentes lors de la création du ticket. Cela évite des retours en arrière ultérieurs pour obtenir des détails manquants.
2. **Facilitation du traitement :** Les informations obligatoires permettent à l'équipe de support d'avoir une compréhension claire et immédiate de la nature de l'incident. Cela facilite le processus de tri et d'assignation du ticket vers les équipes appropriées pour une résolution plus rapide.
3. **Catégorisation et priorisation :** Les champs obligatoires peuvent inclure des informations de catégorisation telles que le type d'incident, la priorité, etc. Cela permet une gestion efficace des tickets en attribuant automatiquement des niveaux de priorité en fonction de la nature du problème signalé.
4. **Rapports et analyse :** La collecte d'informations complètes à chaque création de ticket permet la génération de rapports précis et une analyse plus approfondie des tendances d'incidents. Cela aide à identifier les domaines problématiques récurrents et à mettre en place des solutions préventives.

Il est essentiel de trouver un équilibre, car trop de champs obligatoires peuvent être perçus comme fastidieux pour les utilisateurs. Il est recommandé de déterminer les champs essentiels en fonction des besoins spécifiques de l'entreprise.

Par défaut, seul le champ **Description** est obligatoire, ce qui est insuffisant.  
Comme champs obligatoires dans GLPI, on pourrait envisager que l'ensemble de champs suivants est un minimum :

* Demandeur
* Catégorie
* Lieu
* Date d'ouverture
* Type (Incident ou demande)
* Titre
* Description

Et toi, qu'en penses-tu ?

### Configurer les champs obligatoires

→ La configuration des champs obligatoires sur GLPI se fait dans l'onglet **Assistance** puis **Tickets**.  
→ Dans le bandeau supérieur, clique sur **Gabarits**.  
→ Tu peux alors modifier le gabarit par défaut, ou alors créer un nouveau gabarit.  
→ Sélectionne le gabarit par défaut puis le menu **Champs obligatoires**.  
→ Dans la fenêtre centrale, il y a un champ accompagné d'un chevron. En cliquant dessus, tu peux choisir le champ obligatoire à rajouter puis valider.

Les champs obligatoires, c'est obligatoire de les configurer !!!

---

## ☝️ Résumé

Dans cette ressource tu as pu te familiariser avec une configuration basique de GLPI. Bien entendu, ce logiciel est très puissant et tu pourras aller très loin dans la granularité des configurations afin que ton service corresponde à l'architecture et aux besoins de ton entreprise.  
Dans cette ressource sur GLPI, nous avons exploré la configuration basique de cet outil de gestion des services informatiques (ITSM). GLPI offre une gestion multi-entité, un support multilingue, des fonctionnalités d'inventaire, la gestion de tickets et requêtes, la gestion des problèmes et des changements, ainsi que des fonctionnalités de gestion administratives et financières conformes à ITIL.

Nous avons abordé la configuration des utilisateurs, des groupes et des habilitations, soulignant l'importance des profils et des groupes pour organiser les utilisateurs. Ensuite, nous avons exploré la création d'entités et de lieux pour organiser géographiquement les éléments de l'inventaire. La catégorisation des incidents et des demandes a été présentée comme un moyen d'acheminer et d'analyser efficacement les tickets. Enfin, nous avons discuté de la configuration des champs obligatoires lors de la saisie d'un ticket pour garantir des informations complètes et faciliter le traitement.

---

## 📝 Quiz

{% capture quiz_data %}
[{"question": "Qu'est-ce que GLPI ?", "options": ["Un outil pour créer des scripts", "Un outil de gestion des services informatiques (ITSM)", "Une plateforme de communication d'équipe"], "correct": 1}, {"question": "Qu'est-ce qu'un profil dans GLPI, et quelle est sa relation avec les habilitations ?", "options": ["Un profil est une liste d'habilitations définissant les droits d'accès", "Un profil est un groupe d'utilisateurs, et il n'a pas de lien avec les habilitations", "Un profil est un type de compte utilisateur avec des privilèges spécifiques"], "correct": 0}, {"question": "Comment bascule-t-on entre différents profils dans GLPI ?", "options": ["En cliquant sur l'icône de profil", "En utilisant le menu Profils", "En changeant le mot de passe"], "correct": 0}, {"question": "Quelle est la différence entre une entité et un lieu dans GLPI ?", "options": ["Les entités gèrent les utilisateurs, les lieux gèrent les équipements", "Les entités sont utilisées pour la gestion administrative, les lieux pour la localisation", "Il n'y a pas de différence, les termes sont interchangeables"], "correct": 1}, {"question": "Quels sont les objectifs principaux de la catégorisation des incidents ?", "options": ["Générer plus de rapports", "Faciliter l'acheminement vers l'équipe compétente et analyser les causes profondes", "Augmenter la complexité des tickets"], "correct": 1}, {"question": "Comment recommande-t-on d'organiser les catégories dans GLPI ?", "options": ["En créant de nombreux niveaux de catégories et sous-catégories", "En limitant le nombre de catégories à 10", "En basant les catégories sur les services et symptômes"], "correct": 2}, {"question": "Pourquoi rendre certains champs obligatoires lors de la saisie d'un ticket dans GLPI ?", "options": ["Pour rendre le processus plus lent", "Pour assurer des informations complètes et pertinentes", "Pour décourager les utilisateurs de créer des tickets"], "correct": 1}, {"question": "Quels sont les champs recommandés comme minimum obligatoire lors de la création d'un ticket dans GLPI ?", "options": ["Type, Priorité, Lieu, Profil, Catégorie, Description, Date d'ouverture", "Demandeur, Catégorie, Lieu, Date d'ouverture, Type, Titre, Description", "Nom, Email, Description, Lieu, Date de clôture, Priorité, Catégorie"], "correct": 1}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

---

## 💪 Challenge

### Entités et lieux - Étape 1

Traduis l’organisation d’une entreprise située à Paris et qui possède deux bâtiments en une arborescence de lieux conforme au schéma ci-dessous.

**La ville remplace l'entité racine. Les bâtiments, les étages et les bureaux seront des lieux.**

Voici l’arborescence qui représente ces bâtiments :

![](images/arborescence-lieux.png)

### Catégories - Étape 2

Crée l'arborescence de catégories suivante :

![](images/arborescence-categories.png)

### Ticket et champs obligatoires - Étape 3

Crée un ticket et observe les champs marqués d'un astérisque (\*).

Configure un gabarit de ticket pour rendre les champs ci-dessous obligatoires :

* Demandeur
* Catégorie
* Lieu
* Date d'ouverture
* Type (Incident ou demande)
* Titre

### Utilisateurs, groupes, profils - Étape 4

Placer un utilisateur dans un lieu ne peut pas s'effectuer à la création dudit utilisateur, cela se fait en 2 étapes :

1. Crée l'utilisateur
2. Clique sur l'utilisateur pour gérer ses informations et caractéristiques

* Crée un groupe nommé **Support N1** et un groupe nommé **DSI**.
* Attribue le profil **Technician** aux membres du groupe **Support N1** et le profil **Admin** aux membres du groupe **DSI** (un profil s'attribue à un utilisateur, pas à un groupe).
* Puis crée 2 utilisateurs **Tech01** et **Admin01** que tu placeras respectivement dans les groupes **Support N1** et **DSI**.
* L'utilisateur **Tech01** est situé dans le **Bureau1** du **BatimentA**.
* L'utilisateur **Admin01** quant à lui, est installé dans le **Bureau2** de ce même bâtiment.
* Crée un compte **User01** et attribue-lui le profil **Self-Service**. **User01** travaille dans le **BatimentB**.

Connecte-toi avec l'utilisateur **Tech01** et découvre son environnement et ses possibilités.

Pareil pour les comptes **Admin01** et **User01**.

### Étape finale - Étape 5

→ Depuis l'utilisateur **User01**, crée un ticket de type **Incident** que tu nommeras **Ticket 01 test**.  
→ Remplis les champs obligatoires, et sélectionne la catégorie **Test Ticket** puis **soumets ta demande**.  
→ Retourne à l'accueil, tu pourras voir dans le **Dashboard de User01** l'état et le nombre de tickets. Le ticket est dans l'état **Nouveau**.  
→ Déconnecte-toi et reconnecte-toi avec l'utilisateur **Tech01**.  
→ Dans le menu **Assistance** > **Tickets** tu verras le ticket créé par **User01**. Clique dessus pour l'ouvrir et scrolle un peu pour trouver le champ **Attribué à**.  
→ Clique sur le petit personnage à côté du champ (M'associer). Remarque qu'en tant que **technicien**, tu ne peux pas attribuer les tickets à quelqu'un d'autre que toi.  
→ Déconnecte-toi à nouveau pour te reconnecter en tant que **User01**.  
→ Dans ton **Dashboard** remarque que le ticket est passé de l'état **Nouveau** à l'état **En cours (Attribué)**. Clique sur **En cours (Attribué)** pour ouvrir la liste de tes tickets puis clique sur le ticket de **User01**.

### 🧐 Critères de réussite

Ton ticket est conforme aux attentes si :

- Titre du ticket = **Ticket 01 test**
- Demandeur = **User01**
- Attribué à = **Tech01**
- Catégorie = **GLPI > Test Ticket**
