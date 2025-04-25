---

**Noms des auteurs :**  BRAZIER Antoine, DREWNOWSKA Patrycja, FONTAINE Simon

**Date de réalisation :** 24/4/2025

---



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


La solution pour corriger ce bug est donc de désactiver le service **systemd-resolved** qui utilise le port 53. Pour faire cela, on va d'abord arrêter ce service avec cette commande : 

![Capture d'écran 2025-04-25 082744](https://github.com/user-attachments/assets/be8546e6-796d-440c-a8ee-7320d6c87928)


Ensuite il faut désactiver le service **systemd-resolved** pour qu'il ne redémarre plus automatiquement : 

![Capture d'écran 2025-04-25 082758](https://github.com/user-attachments/assets/93a1b98d-d3db-45dd-a71a-84245ec7c719)

Pour vérifier que le **service systemd-resolved** a bien été désactivé on peu faire la commande `sudo systemctl stop systemd-resolved` et voici le résultat : 

![Capture d'écran 2025-04-25 083700](https://github.com/user-attachments/assets/7c5c2640-d732-444f-9d11-a7240f5e030c)

Et on peu voir que le service a bien été désactivé.

On peu ensuite vérifier si le port 53 est disponible en exécutant la commande `sudo netstat -tulnp | grep :53`, et vu que rien n'est retourné, cela veut dire que le port 53 est disponible et peut être utilisé pour notre DNS. 

![Capture d'écran 2025-04-25 084124](https://github.com/user-attachments/assets/f2d7eaba-efd8-43b6-a176-88955f9a5d52)




# 5. Validation


Comme on l'a vu dans l'étape précédente, le service **systemd-resolved** a bien été désactivé et le port 53 est libre. On peut donc maintenant essayer à nouveau de lancer le conteneur DNS sur le port 53 :


![image](https://github.com/user-attachments/assets/5bf5251e-0623-4ea0-bc6b-298d30080b19)

On peut ensuite vérifier que le conteneur a bien été lancé sur le port 53 avec la commande `docker ps`. En regardant le résultat, on peut voir que le conteneur a bien été créé sur le port 53 :


![image2](https://github.com/user-attachments/assets/df37fe5f-2b50-4e60-b4ea-4b88cf6e197c)
