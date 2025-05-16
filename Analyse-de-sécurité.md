# Analyse de sécurité

---

**Noms des auteurs :**  BRAZIER Antoine, DREWNOWSKA Patrycja, FONTAINE Simon

**Date de réalisation :** 16/4/2025

---

## 1. Introduction

Dans le cadre du cours d'Administration Systèmes et Réseaux II, nous avons déployé plusieurs services sur nos VPS pour l'entreprise WoodyToys. Pour cette analyse de sécurité nous allons donc évaluer la sécurité de l'ensemble des services que nous avons mis en place.

Lors de cette analyse nous allons nous pencher sur les éléments suivants :

* Les hôtes Docker (VPS)
* Le service DNS
* Le service Web
* Le service Mail

Dans cette analyse nous allons donc identifier les menaces potentielles, évaluer les risques de ces menaces, et proposer des contre-mesures adaptées.

## 2. Schéma réseau

![Schéma du réseau WoodyToys](https://github.com/user-attachments/assets/5540110f-d72a-44d5-bc3c-c18abf311ef2)

### Nos choix techniques et leurs raisons

L'infrastructure de WoodyToys est organisée autour de plusieurs serveurs VPS, chacun ayant un rôle bien défini.

#### Un DNS secondaire sur un serveur séparé

Nous avons choisi d'installer notre second serveur DNS sur un VPS différent. Ce choix assure la continuité du service de résolution de noms : si le serveur DNS principal rencontre un problème, le serveur secondaire prend le relais, permettant aux utilisateurs d'accéder quand même à nos services. Cette redondance s'appuie sur les bonnes pratiques courantes et nous protège aussi contre des attaques ciblées qui n'affecteraient qu'un seul serveur DNS.

#### Isolation de la base de données

Notre base de données fonctionne dans un réseau Docker spécifique et n'est accessible que par le service PHP. Cette isolation renforce la sécurité : même si le serveur web est compromis, un attaquant ne pourra pas accéder directement à la base de données. De plus, l'utilisateur de la base a des droits limités (par exemple, accès en lecture seule pour certaines tâches), ce qui diminue encore les risques.

#### Séparation des services web

Le serveur web (Nginx) et le service PHP sont gérés de façon séparée. Cette organisation permet d'appliquer des règles de sécurité adaptées à chaque service. Le serveur web, qui est exposé à Internet, bénéficie de restrictions strictes, tandis que PHP, qui dialogue avec la base de données, reste protégé dans un environnement plus fermé. Cette approche facilite également la maintenance.

#### Le rôle du troisième serveur

Le troisième VPS sert de serveur de secours et de renfort. Il ajoute de la capacité en cas de besoin et permet de tester des modifications avant de les appliquer à l'ensemble de l'infrastructure. Cette flexibilité est importante pour garantir la fiabilité du service tout en continuant à améliorer notre système.

Grâce à cette organisation, chaque serveur joue un rôle précis, ce qui améliore la sécurité sans nuire à la disponibilité de nos services. Cette structure cohérente permet à WoodyToys de rester performant et résistant face aux différents risques.

## 3. Identification des biens

Bien identifier les biens à protéger est essentiel pour organiser efficacement la sécurité de notre infrastructure. Pour WoodyToys, nous distinguons trois grandes catégories de biens.

### 3.1 Biens physiques et matériels

Notre infrastructure repose principalement sur trois serveurs VPS hébergés chez OVH. Même s'ils sont virtuels, ces serveurs représentent la base matérielle de nos systèmes. La sécurité physique est principalement assurée par OVH, mais nous restons responsables de leur bonne configuration et gestion.

L'infrastructure réseau, également gérée par OVH, comprend les connexions, les routeurs et d'autres équipements indispensables aux échanges entre nos serveurs et l'extérieur. Un incident sur ces équipements pourrait avoir des conséquences sur l'ensemble de nos services.

### 3.2 Biens logiques

Les biens logiques correspondent à l'ensemble des éléments fonctionnels nécessaires au bon fonctionnement de notre infrastructure. On les distingue en deux sous-catégories.

#### 3.2.1 Systèmes et services

Tous nos services reposent sur le système d'exploitation Debian. À partir de cette base, nous utilisons BIND9 pour le DNS, NGINX et PHP pour le web, MariaDB pour la gestion des bases de données, ainsi que Docker-mailserver pour les emails.

La gestion de ces services se fait principalement via Docker Engine, ce qui facilite leur déploiement et leur maintenance. Pour renforcer la sécurité, nous utilisons le pare-feu UFW et l'outil Fail2Ban, qui bloque automatiquement les tentatives d'intrusion répétées.

Tous ces composants étant interdépendants, une défaillance de l'un peut affecter les autres. C'est pourquoi une protection globale est nécessaire.

#### 3.2.2 Données

Notre infrastructure gère différents types de données importantes : zones DNS et clés DNSSEC, contenus du site web et du blog, informations des bases de données produits, emails, certificats et clés de sécurité, fichiers de configuration, journaux système et sauvegardes régulières.

Chaque type de données demande une attention particulière selon son niveau de sensibilité et d'importance pour nos services.

### 3.3 Biens immatériels

Enfin, au-delà des aspects techniques, notre infrastructure soutient aussi des biens immatériels essentiels. Il s'agit notamment de la réputation de l'entreprise, fortement liée à la fiabilité de nos services. La confiance de nos clients peut être mise à mal en cas de fuite de données ou d'indisponibilité prolongée. Le respect des règles, comme le RGPD, est également essentiel pour éviter toute sanction. Enfin, assurer la disponibilité continue de nos services est primordial pour la bonne marche de l'entreprise.

Cette identification des biens sert de base à l'analyse des risques et à la définition des mesures de protection adaptées, que nous aborderons dans la suite du document.

## 4. Vulnérabilités et menaces

### 4.1 VPS et Docker
#### 4.1.1 Confidentialité
- Accès SSH mal sécurisé (authentification par mot de passe)
- Pare-feu mal configuré
- Fuite de secrets Docker et variables d'environnement
- Vulnérabilités du daemon Docker

#### 4.1.2 Intégrité
- Systèmes non mis à jour
- Images Docker non fiables ou non vérifiées
- Configurations système non protégées

#### 4.1.3 Disponibilité
- Ressources insuffisantes (CPU, RAM, disque)
- Attaques DDoS
- Défaillance matérielle OVH
- Problèmes de réseau Docker

### 4.2 Service DNS
#### 4.2.1 Confidentialité
- Transferts de zone non autorisés
- Fuites d'informations dans les enregistrements

#### 4.2.2 Intégrité
- DNS cache poisoning
- Compromission des clés DNSSEC
- Modification non autorisée des zones DNS

#### 4.2.3 Disponibilité
- Attaques DoS sur le service DNS
- Défaillance de synchronisation entre primaire et secondaire
- Expiration des signatures DNSSEC

### 4.3 Service Web
#### 4.3.1 Confidentialité
- Certificats TLS mal configurés
- Fuites de données via les erreurs ou en-têtes
- Accès non autorisé à la base de données

#### 4.3.2 Intégrité
- Injections SQL
- Vulnérabilités XSS et CSRF
- Problèmes de renouvellement des certificats

#### 4.3.3 Disponibilité
- Attaques DDoS
- Épuisement des ressources
- Problèmes de mise à l'échelle lors de pics de trafic

### 4.4 Service Mail
#### 4.4.1 Confidentialité
- Interception d'emails non chiffrés
- Accès non autorisé aux comptes
- Fuites d'informations dans les en-têtes

#### 4.4.2 Intégrité
- Usurpation d'identité (email spoofing)
- Configuration incorrecte SPF/DKIM/DMARC
- Altération des messages en transit

#### 4.4.3 Disponibilité
- Blacklistage des IPs
- Saturation par spam
- Problèmes de persistance des données dans Docker

### 4.5 Docker Swarm
#### 4.5.1 Risques principaux
- Exposition des tokens d'authentification
- Perte du quorum entre managers
- Problèmes de failover entre nœuds
- Échec de déploiement des mises à jour



## 5. Analyse des risques

|   | Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
|--------|--------|--------|--------|-------|--------|
| 1 | Accès au VPS pas autorisé | Moyenne | Fort | Fort | Sécurisation de l'accès SSH |
| 2 | Exploitation d'une faille de sécurité | Forte | Fort | Fort | Sécurisation du système avec un pare-feu et avec Fail2Ban | 
| 3 | Attaques DDoS | Moyenne | Moyen | Fort | Firewall, fail2ban |
| 4 | Panne matérielle | Faible | Fort | Moyen | Backups réguliers |
| 5 | Service DNS indisponible | Moyenne | Moyen | Moyen | Utilisation de serveurs DNS secondaire |
| 6 | Fuite des données web | Forte | Moyen | Moyen | Chiffrement (SSL/TLS) |
| 7 | Injections SQL | Moyenne | Faible | Moyenne | Filtrage des entrées |
| 8 | Service web indisponible | Moyenne | Moyen | Moyen | Monitoring |
| 9 | Interception d'email | Moyenne | Faible | Faible | TLS | 
| 10 | Usurpation d'identité par mail | Moyenne | Moyenne | Moyenne | SPF, DKIM et DMARC | 
| 11 | Service mail indisponible | Moyenne | Faible | Faible | Monitoring mail|



## 6. Contre-mesures


Pour chaque menace que nous avons identifiée dans le tableau ci-dessus, nous allons proposer des contre-mesures : 

### 1. Sécurisation de l'accès SSH

Pour pouvoir contrer les menaces liées à l'accès non autorisé à nos VPS il est important de sécuriser l'accès SSH. Pour faire cela nous avons déjà implémenté plusieurs mesures telles que l'authentification par clé SSH au lieu d'utiliser un mot de passe, le changement du port SSH qui est utilisé par défaut et la désactivation de la connexion SSH en root.


Concernant les contre-mesures que nous n'avons pas encore implémentées, nous avons pensé à l'utilisation d'un bastion host pour accéder aux serveurs de manière plus sécurisée.



### 2. Sécurisation du système avec un pare-feu et avec Fail2Ban


Pour contrer les menaces liées à l'exploitation des failles de sécurité, nous avons déjà configuré un pare-feu UFW, activé les mises à jour automatiques des systèmes et installé Fail2Ban pour contrer les attaques par brute force. 


Pour les contre-mesures que nous avons pas encore implémentées, nous avons pensé à effectuer régulièrement une analyses des fichiers de logs pour détecter d'éventuels comportements inhabituels, des tentatives d'intrusion et des erreurs.


### 3. Firewall, fail2ban 

Afin d'éviter les attaques DDoS, nous avons mis en place un pare-feu et nous utilisons Fail2Ban comme expliqué au point précédent.


### 4. Backups réguliers

Pour faire face aux pannes matérielles, nous effectuons des sauvegardes régulières de la base de données afin de limiter les dégâts en cas de perte du matériel.


Une autre contre-mesure que nous pourrions mettre en place serait de répliquer les services sur tous les VPS. Ainsi, si le VPS principal tombe en panne, les autres VPS vont pouvoir prendre le relais et les services pourront continuer de tourner. 

Il serait également utile de sauvegarder les fichiers de configuration Docker afin de pouvoir facilement et rapidement recréer tout notre réseau en cas de besoin.


### 5. Utilisation de serveurs DNS secondaires 

Nous avons mis en place un serveur DNS secondaire afin de pouvoir assurer la résolution des noms, même si le DNS primaire ne fonctionne plus.


### 6. Chiffrement (SSL/TLS)

Nous utilisons un certificat SSL/TLS Let's Encrypt qui chiffre les communications entre le client et le serveur. Cela permet d'empêcher l'interception ou la modification des données par n'importe qui. De plus, nous utilisons le protocole HTTPS afin de protéger les échanges de données entre le navigateur web et le serveur web. 


### 7. Filtrage des entrées


Pour se protéger des attaques d'injection SQL, la principale contre mesure est de filtrer les entrées. Cela permet d'éviter que du code SQL malveillant soit injecté dans une URL ou un formulaire par exemple.

Il est également possible de limiter les droits d'accès aux utilisateurs pour interagir avec la base de données. Seul les utilisateurs autorisés peuvent ainsi interagir avec la base de données ce qui renforce la sécurité.



### 8. Monitoring web et monitoring mail


Afin d'être informés rapidement en cas de panne ou anomalie qui se trouvent sur le service web et mail, il est intéressant de mettre en place un système de monitoring. Il existe plusieurs outils qui peuvent être utilisés pour cela, comme par exemple **Prometheus**.


### 9. TLS

L'implémentation du TLS (Transport Layer Security) permet grâce au chiffrement de sécuriser les échanges d'e-mails. Les données sont chiffrées pendant le transport et donc même si quelqu'un intercepte un message, il lui sera impossible de le lire ou de le modifier.


### 10. SPF, DKIM et DMARC

* **SPF (Sender Policy Framework)** permet de spécifier quels serveurs sont autorisés à envoyer des e-mails pour notre nom de domaine.

* **DKIM (DomainKeys Identified Mail)** fait en sorte que chaque e-mail envoyé est signé avec une signature sécurisée. Le serveur qui reçoit l'e-mail peut vérifier cette signature pour s'assurer que le message n'a pas été modifié et qu'il vient bien de notre domaine.

* **DMARC (Domain-based Message Authentication**, Reporting & Conformance) permet de combiner SPF et DKIM pour plus de sécurité. Permet de dire aux autres serveurs comment gérer les e-mails suspects, par exemple les mettre dans les spams, les accepter ou les rejeter.


### Validation et suivi des contre-mesures:

Pour s'assurer que les contre-mesures fonctionnent correctement et efficacement, il est important de les tester au moment du déploiement et de faire un suivi régulier. 

Lorsque nous avons **sécurisé l'accès SSH** on a vérifié que la connexion par mot de passe était bien désactivée et qu'il était uniquement possible de se connecter aux VPS avec une clé autorisée. 

Pour vérifier le bon fonctionnement du **Fail2Ban** nous avons tenté plusieurs connexions ratées et grace au Fail2Ban la connexion ne s'est pas faite et l'adresse ip a été bannie. Nous avons également vérifié que seuls les ports nécaissaires étaient ouverts dans la configuration de notre pare-feu.  

Pour **SPF, DKIM et DMARC** nous avons utilisé des outils adapté comme **mxtoolbox** et **dkimvalidator** pour vérifier qu'ils fonctionnent correctement. Afin de vérifier que les spams fonctionne bien nous avons volontairement envoyé un mail considéré comme un spam et il a bieb été placé dans le dossier des spams.

Pour vérifier le bon fonctionnement des certificat SSL/TLS, il suffi de simplement se rendre sur notre site web et vérifier que la connexion se fait bien en HTTPS et plus en HTTP. Il est également intéressant de surveiller régulièrement la date d'expiration des certificats afin de les renouveller à temps.


Pour assurer le bon fonctionnement de ces contre-mesures à long terme, il est nécessaire de vérifier certaines d'entre elles régulièrement. Par exemple, pour les backups, il serait intéressant de vérifier tous les 1 ou 2 mois si les sauvegardes se font toujours correctement et qu'elles sont utilisables. 

Si un jours nous metton en place des outils de monitoring comme par exemple Prometheus, il sera également interessant de vérifier régulièrement le tableau de bord et de mettre des alertes qui nous préviennent rapidement des problèmes sur notre réseau.



## 7. Gestion des risques résiduels

Malgré les contre-mesures mises en place, certains risques persistent. Nous détaillons ici les procédures de détection, réaction et récupération face à ces risques résiduels.

### 7.1 Procédures de détection

#### 7.1.1 Surveillance des infrastructures

Pour l'ensemble de nos VPS et du service DNS, nous avons pensé à mettre en place un outil de monitoring/supervision (comme LogicMonitor) ayant pour objectif de garantir la disponibilité des services et de détecter les dysfonctionnements matériels (utilisation CPU, RAM, disque, trafic réseau). Et de mettre en place un suivi des logs (via OVHcloud qui fournit des logs Web, erreur, CGI, out, et Cron) pour objectif d'assurer la traçabilité des actions et de déterminer les causes de problèmes éventuels.

#### 7.1.2 Détection d'intrusion

Pour l'ensemble de nos VPS et services (DNS, Web, Mail), nous avons pensé à effectuer une analyse comportementale pour détecter les activités suspectes (utilisation des logs) et la vérification d'intégrité des fichiers critiques via la signature électronique.
 
### 7.2 Procédures de réaction

#### 7.2.1 Plan d'intervention en cas d'incident (IRP)

Pour l'ensemble de nos VPS et services (DNS, Web, Mail), nous avons pensé à effectuer des procédures documentées détaillant les étapes à suivre et mettre en place des formations et des sensibilisations obligatoires tous les 6 mois.
Pour les procédures, nous trouverons une liste des personnes à contacter selon la gravité et l'incident du problème, mais aussi les démarches à suivre selon les incidents.

#### 7.2.2 Analyse et remédiation

Pour l'ensemble de nos VPS et services (DNS, Web, Mail), nous avons pensé à effectuer des analyses pour déterminer la cause et l'étendue de l'incident. Et de rédiger des documentations détaillées sur les incidents passés pour amélioration future.

### 7.3 Procédures de récupération

#### 7.3.1 Restauration des données

Pour les VPS ; premièrement, le RPO (Recovery Point Objective), nous pensions avoir besoin de 12 heures maximum. Car notre projet n'est pas aussi grand qu'un projet d'entreprise et que nous sommes étudiants, donc nous ne sommes pas toujours disponibles. Deuxièmement, des procédures documentées de restauration des sauvegardes de la base de données. Enfin une vérification de l'intégrité des données restaurées.

#### 7.3.2 Réactivation des services

Pour les services (DNS, Web, Mail) ; premièrement pour RTO (Recovery Time Objective), nous pensions pour les services suivants : DNS (facilité par le DNS secondaire déjà en place), Web et Mail seront réactivés en 2 heures maximum. Deuxièmement, des procédures de redémarrage progressif des services et enfin une validation des fonctionnalités avant remise en production.


#### 7.3.3 Communication de crise

Nous avons pensé à mettre en place un plan de communication interne et externe dans le but d'avoir un plan d'action pour éviter la panique qui sera accompagné par des procédures documentées décrivant les étapes à suivre en cas d'incident.

## 8. Amélioration continue

Pour maintenir un niveau de sécurité adéquat dans le temps, un processus d'amélioration continue est nécessaire.

### 8.1 Veille technologique

Pour l'ensemble de nos VPS et services (DNS, Web, Mail), nous avons pensé à mettre en place un suivi des vulnérabilités et correctifs pour tous les logiciels utilisés, puis surveillance des nouvelles menaces émergentes et de la documentation sur les anciennes et nouvelles technologies afin de maintenir nos systèmes à jour.

### 8.2 Tests et audits réguliers

Pour l'ensemble de nos VPS et services (DNS, Web, Mail), nous avons pensé à mettre en place des audits de configuration semestriels, des tests de restauration automatisés des sauvegardes (trimestriels) et des exercices de simulation d'incident. Afin d'avoir une évolution des systèmes de sécurité et d'être préparé en cas de panne.

### 8.3 Révision de la politique de sécurité

Pour l'ensemble de nos VPS et services (DNS, Web, Mail), nous avons pensé à mettre en place des rendez-vous pour les exigences de sécurité tous les 6 mois, la réévaluation des risques à chaque changement majeur d'infrastructure et d'adaptation des contre-mesures en fonction de l'évolution des menaces.

### 8.4 Documentation et formation

Pour l'ensemble de nos VPS et services, nous avons pensé à mettre en place une mise à jour régulière des procédures, ainsi que des formations continues pour des administrateurs systèmes et une sensibilisation des utilisateurs aux bonnes pratiques de sécurité.

## 9. Conclusion

Cette analyse a permis d'identifier les principales vulnérabilités et menaces pesant sur l'infrastructure WoodyToys, avec ses trois VPS hébergeant les services DNS, Web et Mail en cluster Docker Swarm. Nous avons mis en place plusieurs contre-mesures essentielles selon des priorités de risque, notamment la sécurisation SSH, les pare-feu UFW, Fail2Ban, un DNS secondaire et le chiffrement TLS.

Pour pallier les risques résiduels, mise en place de procédures de détection, réaction et récupération face aux risques résiduels, avec des objectifs définis de RPO/RTO.
Pour les axes d'amélioration en continu en faisant de la veille technologique et des audits réguliers.

La sécurité étant un processus dynamique, notre approche proactive permettra d'adapter nos défenses à l'évolution des menaces pour garantir la résilience de l'infrastructure WoodyToys.

> [!NOTE]
>
> ## Note sur l'utilisation des LLM
>
> **Simon Fontaine** : Pour ce travail, j'ai utilisé l'aide de modèles d'intelligence artificielle (LLM) pour la correction orthographique, la reformulation de certains passages et la mise en page du texte. Le contenu technique provient cependant de mes propres recherches et de mon travail.
>
> **Patrycja Drewnowska** : J'ai utilisé des LLM pour m'aider à corriger les fautes d'orthographe, de syntaxe et pour m'aider à reformuler certaines phrases afin de rendre le texte plus fluide.
>
>**Antoine Brazier** : Pour ce travail, j'ai utilisé des LLM dans le but de corriger mes fautes d'orthographe.
