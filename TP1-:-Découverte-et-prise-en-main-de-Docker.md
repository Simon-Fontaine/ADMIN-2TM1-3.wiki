---

**Noms des auteurs :**  BRAZIER Antoine, DREWNOWSKA Patrycja, FONTAINE Simon

**Date de réalisation :** 19/3/2025

---

## 1. Premier container

### 1.1. Hello World 

La commande `docker run hello-world` permet de vérifier si Docker fonctionne correctement. À la suite de cette commande, un message s'affiche nous indiquant que l'installation de Docker est réussie. On peut également voir, avec la commande `docker ps -a`, qu'un nouveau conteneur a été créé à partir de l'image `hello-world`.

### 1.2.  Observer un container

Afin de trouver toutes les informations sur le conteneur que nous venons de créer, on va faire la commande `docker container ls -a`. Cette commande permet de lister tous les conteneurs qui se trouvent sur notre machine, qu'ils soient allumés ou arrêtés. Voici à quoi ressemble notre conteneur :

![image](https://github.com/user-attachments/assets/0ef83e30-ea42-4bb8-a62a-abb965615779)

1. L'identifiant d'un container se trouve dans la première colonne : **CONTAINER ID**. 
> Ici l'identifiant de notre conteneur est **6b04e9e2af72**.

2. Le nom d'un conteneur se trouve dans la dernière colonne : **NAMES**. Il est possible de définir soi-même le nom du conteneur en utilisant le paramètre `--name nom_du_conteneur` lors de sa création.
> Ici le nom de notre container est **thirsty_kalam**.

3. La colonne **STATUS** nous permet de voir l'état du conteneur, c'est-à-dire si il est en cours d'exécution, arrêté,...
> Ici nous avons '**Exited (0) 5 minutes ago**', ce qui signifie que le container a été arrêté il y a 5 minutes.

4. La colonne **IMAGE** nous permet de voir le nom de l'image qui a permis de créer le conteneur.
> Ici l'image qui a permis de créer notre conteneur est : **hello-world**.

5. Dans la colonne **COMMAND** on retrouve la commande exécutée par le conteneur lorsqu'il est lancé.
> Ici la commande est '**/hello**'.

6. Il est possible de voir les mêmes informations sur Docker Desktop. 
<img width="1096" alt="image" src="https://github.com/user-attachments/assets/0aca3484-6867-483c-951b-0113d6ff2f7e" />


### 1.3. Les images 

Après avoir fais la commande `docker image ls` on obtiens la liste de toutes les images qu'on a sur notre machine. 

<img width="493" alt="image" src="https://github.com/user-attachments/assets/3d5ae4f0-1e77-4e17-a861-b266bb3502d2" />


Quelles informations voyez-vous? Quel est le lien avec ce que vous avez observé auparavant?
Comparez l’output de cette commande avec la vue correspondante de l’interface graphique.
Essayez de trouver la commande qui vous permettra de supprimer cette image. C’est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l’espace sur le disque!

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? 
2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  
3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! 

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 
2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 
3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 
4. Avec quel utilisateur êtes-vous loggé? 
5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 
2.  Votre container a-t'il des **ports** ouverts?  


### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 


## 3. Construire des images

### 3.1. Figer un container 


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python