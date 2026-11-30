# Cadrage du projet — Mini-SOC

## Contexte

**TechNova** est une PME fictive de 50 employés qui souhaite mettre en place une supervision de sécurité pour détecter et traiter les incidents sur ses serveurs internes. Ce projet simule, à échelle réduite, la mise en place d'une chaîne de supervision SOC complète : collecte de logs, détection, qualification des incidents et enrichissement des indicateurs de compromission (IOC).

## Périmètre du projet

- Déploiement d'un SIEM (Wazuh) pour la collecte et la détection
- Déploiement d'un outil de gestion d'incidents (TheHive)
- Déploiement d'un outil d'enrichissement d'IOC (Cortex)
- Simulation de scénarios d'attaque réalistes depuis une machine attaquante (Kali Linux)
- Détection de ces attaques via des règles de corrélation personnalisées, mappées au framework MITRE ATT&CK
- Qualification et documentation des incidents détectés

## Architecture et environnement

Trois machines virtuelles sous VirtualBox, reliées par un réseau privé host-only (`192.168.56.0/24`), chaque machine disposant également d'un adaptateur NAT pour l'accès internet (mises à jour, téléchargement des paquets).

```
 Kali (attaquant)        Victime (agent Wazuh)        Serveur SOC
 192.168.56.30    --->   192.168.56.20         --->   192.168.56.10
                                                        ├─ Wazuh (détection)
                                                        ├─ TheHive (incidents)
                                                        └─ Cortex (enrichissement IOC)
```

| Machine | Rôle | OS | RAM | Réseau |
|---|---|---|---|---|
| Ubuntu-SOC | Serveur SOC (Wazuh, TheHive, Cortex via Docker) | Ubuntu Server | 10 Go | NAT + Host-only (192.168.56.10) |
| victime-ubuntu | Machine surveillée (agent Wazuh) | Ubuntu Server | 2 Go | NAT + Host-only (192.168.56.20) |
| Kali | Machine attaquante | Kali Linux | 2 Go | NAT + Host-only (192.168.56.30) |

Allocation RAM pensée pour un hôte physique disposant de 16 Go, afin de ne pas alourdir l'utilisation quotidienne du PC (les VM ne sont démarrées que pendant les sessions de travail sur le projet).

## Scénarios d'attaque prévus

| Scénario | Outil | Technique MITRE ATT&CK |
|---|---|---|
| Scan de ports | Nmap (`-sS -sV -p-`) | T1046 – Network Service Discovery |
| Brute force SSH | Hydra | T1110 – Brute Force |
| Modification d'un fichier critique (sshd_config) | Édition manuelle + FIM Wazuh | T1562.004 / T1565 – Impair Defenses / Data Manipulation |

## Objectifs / critères de réussite

- Les trois outils (Wazuh, TheHive, Cortex) sont déployés et accessibles
- Un agent Wazuh est enrôlé sur la machine victime et remonte des logs
- Au moins deux scénarios d'attaque sont détectés par des règles de corrélation, avec mapping MITRE ATT&CK
- Les incidents détectés sont qualifiés et documentés (via TheHive ou, en cas de blocage, via une documentation manuelle équivalente)
- Une tentative d'enrichissement IOC via Cortex est réalisée ou, à défaut, documentée

## Plan de travail (étapes)

1. Cadrage du projet (ce document)
2. Déploiement de l'environnement (VMs, Docker, Wazuh, TheHive, Cortex, agent)
3. Simulation des scénarios d'attaque
4. Écriture de règles de détection personnalisées et mapping MITRE ATT&CK
5. Configuration du connecteur TheHive ↔ Cortex
6. Création des cas d'incident dans TheHive
7. Enrichissement des IOC via Cortex
8. Gestion et clôture des incidents
9. Conclusion et bilan du projet

## Risques identifiés

- Contraintes de ressources matérielles (RAM/CPU) sur un hôte à 16 Go partagé avec un usage quotidien
- Risque de blocages liés aux modèles de licence des outils commerciaux (TheHive 6 / StrangeBee)
- Complexité de configuration réseau multi-VM (adressage statique, double adaptateur NAT + host-only)
- Temps disponible limité pour le dépannage d'incidents techniques imprévus
