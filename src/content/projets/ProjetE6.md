---
title: Projet E6
publishDate: 2024-02-02
img: ../../assets/Projet-E6.png
img_alt: E6
description: |
  Voici, les services que j'ai mis en place dans cette infrastructure pour l'épreuve E6.
  
---
L'épreuve E6 du BTS SIO, options SISR et SLAM, est un projet réalisé en groupe qui consiste à concevoir, mettre en place et optimiser une solution informatique répondant aux besoins d'une entreprise.

Dans ce cadre, en tant qu'étudiant en SISR, j'ai participé à la mise en place de services tels que GLPI (gestion des ressources informatiques et du support technique) et iRedMail (solution de messagerie sécurisée) dans un serveur sous ProxMox.

> ### Fiche descriptive

| Rubrique | Détail |
|---|---|
| **Contexte** | La M2L (Maison des Ligues de Lorraine) souhaite centraliser ses services informatiques sur une infrastructure virtualisée. |
| **Besoin** | Héberger sur un même serveur un outil d'inventaire et de ticketing, ainsi qu'une messagerie interne et externe. |
| **Organisation** | Projet de groupe (option SISR), suivi des tâches sur GitHub Projects et planification avec un diagramme de Gantt. |
| **Environnement** | Hyperviseur Proxmox VE 8.2, machine virtuelle Debian 12 pour GLPI, machine virtuelle Ubuntu Server pour iRedMail. |
| **Ma contribution** | Installation de l'hyperviseur Proxmox, déploiement et configuration de GLPI (avec le plugin FusionInventory et la correction des alertes de sécurité), participation à l'installation du serveur iRedMail. |
| **Résultat** | Un serveur Proxmox qui héberge les services GLPI et iRedMail, accessibles depuis leurs interfaces web et documentés pas à pas. |
| **Compétences SISR** | Concevoir une solution d'infrastructure réseau ; installer, tester et déployer une solution d'infrastructure réseau ; exploiter, dépanner et superviser une infrastructure réseau. |

| Étape | Période |
|---|---|
| Installation de l'hyperviseur Proxmox VE 8.2 | du 30/09/24 au 14/10/24 |
| Déploiement de GLPI | du 28/10/24 au 04/11/24 |
| Déploiement du serveur de messagerie iRedMail | du 09/12/24 au 06/01/25 |

> ### Documents du projet

- <b><a href="https://github.com/users/flush286/projects/5/views/1"
target="_blank">Lien du projet</a>

- <a href="../../../assets/projet-de-groupe-github.png"
target="_blank">Gestion des Tâches</a></b>

- <b><a href="../../../assets/E6-diagramme-de-gantt.png"
target="_blank">Diagramme de Gantt</a></b>

- <b><a href="../../../assets/schéma-réseau.png"
target="_blank">Schéma réseau</a></b>
<!--
> ### Schéma Réseaux
<img
					width="1553"
					height="873"
					src="../../../assets/Services-réseaux.png"
					alt="Logo Windows Server AD"
				/>
<br>
-->

> ### ProxMox
<img
					width="1553"
					height="873"
					src="../../../assets/Proxmox-logo.png"
					alt="Logo Proxmox"
				/>
<b><a href="https://www.proxmox.com/en/"
target="_blank">Proxmox Virtual Environnement</a></b> est une plateforme de virtualisation libre basée sur l'hyperviseur Linux KVM, et offre aussi des conteneurs avec LXC.
<br>
(Source : <b><a href="https://fr.wikipedia.org/wiki/Proxmox_Virtual_Environnement"
target="_blank">Wikipédia</a></b>)

- <a href="../../../assets/documentation/Installation et configuration d’un hyperviseur avec Proxmox VE 8.2.pdf"
target="_blank">Installation et configuration d’un hyperviseur avec Proxmox VE 8.2</a>

<!--
> ### Windows Serveur
<img
					width="1553"
					height="873"
					src="../../../assets/Windows-server.jpg"
					alt="Logo Windows Server AD"
				/>
Active Directory est la mise en œuvre par Microsoft des services d'annuaire LDAP pour les systèmes d'exploitation Windows.
<br>
(Source : <b><a href="https://fr.wikipedia.org/wiki/Active_Directory"
target="_blank">Wikipédia</a></b>)

- <a href="../../../assets/documentation/[WS] - Installation.pdf"
target="_blank">Installation de Windows Server 2022</a> 
-->


<!--
> ### Pfsense
<img
					width="1553"
					height="873"
					src="../../../assets/pfsense-logo.jpg"
					alt="Logo Pfsense"
				/>
> 

PfSense est un système d'exploitation open source ayant pour but la mise en place de routeur/pare-feu basé sur le système d'exploitation FreeBSD.
<br>
(Source : <b><a href="https://fr.wikipedia.org/wiki/PfSense"
target="_blank">Wikipédia</a></b>)


- <a href="../../../assets/documentation/[Pfsense] - Installation.pdf"
target="_blank">Installation de Pfsense</a>
-->

> ### GLPI
<img
					width="1553"
					height="873"
					src="../../../assets/GLPI.jpeg"
					alt="Logo GLPI"
				/>
> 

Le logiciel <b><a href="https://glpi-project.org"
target="_blank">GLPI</a></b> est un software libre de gestion des services informatiques et de conduite des services d’assistance pour l’ensemble du parc informatique.
<br>
(Source : <b><a href="https://fr.wikipedia.org/wiki/Gestionnaire_Libre_de_Parc_Informatique"
target="_blank">Wikipédia</a></b>)

- <a href="../../../assets/documentation/Installation et configuration d’un outil d’inventaire et des incidents (GLPI).pdf"
target="_blank">Installation et configuration d’un outil d’inventaire et des incidents
(GLPI)</a>

> ### iRedMail
<img
					width="1553"
					height="873"
					src="../../../assets/iRedMail.jpg"
					alt="Logo iRedMail"
				/>
> 

<b><a href="https://www.iredmail.org/"
target="_blank">iRedMail</a></b> est une solution open source complète de gestion de messagerie électronique qui permet aux entreprises et aux organisations de mettre en place et de gérer facilement leurs propres serveurs de messagerie.
<br>
(Source : <b><a href="https://support-port25.com/webmail/iredmail.php#:~:text=iRedMail%20est%20une%20solution%20open,leurs%20propres%20serveurs%20de%20messagerie."
target="_blank">Support-port25</a></b>)

- <a href="../../../assets/documentation/Installation et configuration d’un serveur de messagerie (IredMail).pdf"
target="_blank">Installation et configuration d’un serveur de messagerie (IredMail)</a>


