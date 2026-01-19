\# Rapport TP Séance 4 - Protocoles et Sécurité



\## 1. Configuration DHCP sur Routeur Cisco

J'ai configuré le routeur pour attribuer automatiquement les IP :

\* \*\*Pool :\*\* RESEAU\_LOCAL (192.168.1.0/24)

\* \*\*Passerelle :\*\* 192.168.1.1

\* \*\*DNS :\*\* 8.8.8.8

\* \*\*Exclusion :\*\* 192.168.1.1 à .10 (réservé pour serveurs/routeurs).



\## 2. Analyse du Processus DHCP (DORA)

Lorsqu'un PC se connecte, 4 messages sont échangés (vus dans la simulation) :

1\. \*\*Discover (Broadcast) :\*\* Le client cherche un serveur.

2\. \*\*Offer (Unicast) :\*\* Le routeur propose une IP.

3\. \*\*Request (Broadcast) :\*\* Le client accepte l'offre.

4\. \*\*ACK (Unicast) :\*\* Le routeur valide et enregistre le bail.



\## 3. Sécurité : ARP Spoofing \& DAI

\* \*\*L'attaque :\*\* L'ARP Spoofing consiste à envoyer de fausses réponses ARP pour se faire passer pour la passerelle (Man-in-the-Middle).

\* \*\*La protection (DAI) :\*\* \* Nous avons activé le \*\*DHCP Snooping\*\* pour créer une base de données de confiance (IP <-> MAC <-> Port).

&nbsp;   \* L'\*\*Inspection ARP Dynamique (DAI)\*\* utilise cette base pour bloquer tout paquet ARP qui ne correspond pas à une attribution DHCP légitime.

