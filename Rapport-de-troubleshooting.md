
# 1. Bug report

## Description du bug:


 Nous avons rencontré ce problème au TP 4 lors de la configuration du DNS.

### Résultat attendu:

Après avoir créé et lancé le conteneur DNS avec la commande : `docker run -d --name=dns \
  -p 53:53/udp -p 53:53/tcp \
  --mount type=bind,source=$(pwd)/config/named.conf,target=/etc/bind/named.conf \
  --mount type=bind,source=$(pwd)/zone/m1-3.zone,target=/etc/bind/m1-3.zone \
  internetsystemsconsortium/bind9:9.18`, le résultat attendu est que le conteneur Docker Bind9 (DNS) devrait démarrer sans erreur et écouter sur le port 53 (TCP/UDP) : 

![Image](https://github.com/user-attachments/assets/36f423fb-c27b-4907-ac8c-c3b1ec3e2a54)


### Résultat obtenu:

Mais lorsque nous avons essayé de créer le conteneur DNS, le conteneur ne démarre pas et renvoie une erreur indiquant qu'il est impossible de se lier au port 53 : 

![Image](https://github.com/user-attachments/assets/898326b2-298d-49ec-b1a3-f318e5f24f72)

Cette erreur nous dis que le port 53 est déjà utilisé.

## Début d'analyse du problème

Afin de vérifier d'où exactement provient notre erreur, on va tout d'abord vérifier les ports de notre VPS avec la commande `sudo netstat -tulnp | grep :53`. 

On peu voir que le port 53 est déjà utilisé par le processus systemd-resolved : 

![Image](https://github.com/user-attachments/assets/a3c99265-d452-4e0d-bda5-a4db4e1a8255)


Systemd-resolved est déjà en train d’écouter sur le port 53, ce qui explique pourquoi le conteneur DNS ne veux pas démarer sur le port 53.


## Description du système

![Image](https://github.com/user-attachments/assets/f63fccab-fbf2-4955-9d47-05fdeba19574)

Le problème se trouve sur DNS primaire (54.36.181.87). 


Les fichiers de configurations se trouvent [ici](https://github.com/Simon-Fontaine/ADMIN-2TM1-3/tree/main/TP4).


## Les étapes pour reproduire le bug


Afin de reproduire ce bug il sufit de supprimer le conteneur DNS avec la commande `docker rm <nom_du_conteneur_dns>`  et ensuite réactiver `systemd-resolved` sur le port 53.


# 2. Analyse du problème


# 3. Explication du problème 

Le conteneur DNS n'avait pas à être démarré.

Le problème était dû à l'association entre le conteneur et le port 53. Car le port 53 était déjà utilisé par le service nommé "Systemd-resolved", c'est pour cette raison que le conteneur DNS ne pouvait pas démarrer.

# 4. Correction du bug

# 5. Validation