# Accueil Projet Gallus 
Le projet Gallus a pour objectif le développement et le maintient d'un poste de travail windows 11 durci et conforme aux recommendations de l'ANSSI. 
Gallus se distingue en 3 versions : 
* Standard : Le poste est conforme avec les recommandations standard du 'Guide d'Hygiène Informatique' (GHI) de l'ANSSI. Cette version est opensource.
* Renforcé : Le poste est conforme avec les recommandations standard + renforcé du GHI. Cette version n'est pas opensource.
* Diffusion Restreinte [DR]: Le poste est conforme avec l'Instruction Interministérielle Relative à la Protection des Systèmes d'Information Sensibles voir [II901](https://www.legifrance.gouv.fr/download/file/pdf/cir_39217/CIRC). Cette version n'est pas opensource.

## Référentiels

Le projet se base sur les référentiels suivants :

* Poste standard + renforcé [Guide d'Hygiène Informatique](https://messervices.cyber.gouv.fr/guides/guide-dhygiene-informatique) version 2 de septembre 2017 (20170901-1756)
* Poste DR [II901](https://www.legifrance.gouv.fr/download/file/pdf/cir_39217/CIRC) en date du 28/01/2015 - 901/SGDSN/ANSSI

Ainsi que sur l'ensemble du corpus documentaire en annexe de l'ensemble de ces documents. De manière non exhaustive :

* [Guide IPSec](https://messervices.cyber.gouv.fr/documents-guides/NT_IPsec.pdf)
* [Guide SSH](https://messervices.cyber.gouv.fr/guides/usage-securise-dopenssh)
* [Guide TLS](https://messervices.cyber.gouv.fr/documents-guides/anssi-guide-recommandations_de_securite_relatives_a_tls-v1.2.pdf)
* [Guide de bonnes pratiques cryptographiques](https://messervices.cyber.gouv.fr/guides/mecanismes-cryptographiques)
* [Guide d'homologation](https://www.justice.gouv.fr/sites/default/files/2025-03/Guide-homologation_V2.pdf)

## Fonctionnement 

### Windows Hardening
Le projet fonctionne grâce à Windows Hardening pour l'audit de la configuration et pour le durcissement de Windows 11. Windows Hardening est un outil open source permettant de durcir des postes via des fichiers de configuration, ainsi que la réalisation d'audits via ces mêmes fichiers.

### Autounattend.xml
Le fichier autounattend.xml est un script de configuration automatisée qui permet d'installer et de personnaliser Windows sans intervention humaine en pré-remplissant les choix de langue, les paramètres régionaux et les comptes d'utilisateurs. De plus, il orchestre le lancement automatique de la configuration et du déploiement de Gallus dès la fin de l'installation du système.

### ADK / ADK WinPE
Le Windows ADK (Assessment and Deployment Kit) est la suite d'outils officiels de Microsoft permettant de personnaliser, d'évaluer et de déployer en masse des systèmes d'exploitation Windows. Il intègre notamment WinPE, un environnement préinstallé léger et minimaliste qui sert de système d'exploitation de maintenance pour lancer le déploiement et capturer les images sur les machines cibles.


### DISM
DISM (Deployment Image Servicing and Management) est un outil en ligne de commande permettant de préparer, modifier et réparer les images système Windows avant ou pendant leur déploiement.


