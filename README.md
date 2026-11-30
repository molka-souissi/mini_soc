# Mini-SOC : Conception et déploiement d'un centre d'opérations de sécurité (SIEM & Incident Response)

## Présentation du projet

Ce projet consiste à construire un mini-SOC (Security Operations Center) complet : un environnement capable de collecter des logs, détecter des événements de sécurité, les qualifier en incidents, les enrichir, et produire des rapports — à l'image de ce que ferait une équipe d'analystes SOC en entreprise.

**Contexte fictif** : TechNova, PME de 50 employés, souhaite mettre en place une supervision de sécurité pour détecter et traiter les incidents sur ses serveurs internes.

## Environnement technique

| Élément | Rôle | Détails |
|---|---|---|
| Ubuntu Server | Serveur SOC | Hyperviseur hôte des outils (10 Go RAM) |
| Docker / Docker Compose | Conteneurisation | Déploiement de Wazuh, TheHive et Cortex |
| Wazuh | SIEM | Collecte, centralisation et détection des logs |
| TheHive | Gestion d'incidents | Qualification, suivi et clôture des cas |
| Cortex | Enrichissement | Analyse des IOC (IP, hash, domaines) |
| Kali Linux | Machine attaquante | Génère les attaques à détecter |
| Victime (Ubuntu Server) | Endpoint surveillé | Agent Wazuh installé |

### Architecture réseau

```
 Kali (attaquant)        Victime (agent Wazuh)        Serveur SOC
 192.168.56.30    --->   192.168.56.20         --->   192.168.56.10
                                                        ├─ Wazuh (détection)
                                                        ├─ TheHive (incidents)
                                                        └─ Cortex (enrichissement IOC)
```

## Objectifs

- Centraliser les logs de plusieurs sources avec Wazuh
- Détecter des événements de sécurité à partir d'attaques simulées
- Créer des règles de détection personnalisées, mappées au framework MITRE ATT&CK
- Qualifier et documenter des incidents de sécurité
- Enrichir les indicateurs de compromission (IOC)

## Compétences démontrées

- Déploiement d'un SIEM en environnement conteneurisé (Docker)
- Écriture de règles de détection et corrélation d'événements
- Application du framework MITRE ATT&CK
- Simulation d'attaques offensives courantes (reconnaissance, brute force, altération de fichier)
- Diagnostic réseau et système en environnement Linux
- Documentation technique d'un projet de cybersécurité défensive

---

## Étape 1 — Cadrage

Contexte, périmètre, architecture et critères de réussite définis en amont du déploiement.

📄 Détail complet : [`docs/01-cadrage.md`](docs/01-cadrage.md)

---

## Étape 2 — Déploiement de l'environnement

Installation de Wazuh (manager, indexer, dashboard), TheHive et Cortex via Docker. Création de la VM victime et enrôlement d'un agent Wazuh.

**Plan d'adressage**

| Machine | Rôle | IP |
|---|---|---|
| Ubuntu-SOC | Wazuh + TheHive + Cortex | 192.168.56.10 |
| victime-ubuntu | Machine surveillée | 192.168.56.20 |
| Kali | Attaquant | 192.168.56.30 |

**Captures**

![Agent Wazuh actif](screenshots/02-environnement/02-01-wazuh-agent-active.png.jpg)

![Détail de l'agent](screenshots/02-environnement/02-02-wazuh-agent-details.png.jpg)

![Configuration réseau du SOC](screenshots/02-environnement/02-03-soc-ip.png.jpg)

![Configuration réseau de la victime](screenshots/02-environnement/02-04-victime-ip.png.jpg)

![Conteneurs Docker actifs](screenshots/02-environnement/02-05-soc-docker-ps.png.jpg)

![Dashboard Wazuh](screenshots/02-environnement/02-09-wazuh-dashboard.png.jpg)

![Page de connexion TheHive](screenshots/02-environnement/02-10-thehive-login.png.jpg)

![Page de connexion Cortex](screenshots/02-environnement/02-11-cortex-login.png.jpg)

![Configuration réseau de Kali](screenshots/02-environnement/02-12-kali-ip.png.jpg)

---

## Étape 3 — Simulation d'attaques

Trois scénarios d'attaque exécutés depuis Kali contre la machine victime, et détectés par Wazuh.

### Scan de ports (Nmap)

```bash
nmap -sS -sV -p- 192.168.56.20
```

![Résultat du scan Nmap](screenshots/03-attaques/03-01-nmap-scan.png.jpg)

### Brute force SSH (Hydra)

```bash
hydra -l testuser -P wordlist.txt ssh://192.168.56.20 -t 4
```

![Résultat de l'attaque Hydra](screenshots/03-attaques/03-02-hydra-bruteforce.png.jpg)

![Tableau de bord Wazuh — brute force](screenshots/03-attaques/03-03-wazuh-dashboard-bruteforce.png.jpg)

![Détail des alertes de brute force](screenshots/03-attaques/03-04-wazuh-alertes-detail.png.jpg)

### Modification de fichier critique (FIM)

Modification du fichier `/etc/ssh/sshd_config`, détectée par le module de surveillance d'intégrité (File Integrity Monitoring) de Wazuh.

![Alerte FIM](screenshots/03-attaques/03-05-wazuh-fim-alerte.png.jpg)

---

## Étape 4 — Règles de détection personnalisées et MITRE ATT&CK

Création de règles sur mesure dans `local_rules.xml`, avec mapping explicite vers le framework MITRE ATT&CK.

| Règle | Niveau | Description | MITRE ATT&CK |
|---|---|---|---|
| 100010 | 12 | Brute force SSH confirmé | T1110 – Brute Force |
| 100011 | 12 | Modification critique de sshd_config | T1562.004 – Impair Defenses |
| 100012 | 8 | Scan de ports (non déclenché — voir limitations) | T1046 – Network Service Discovery |

📄 Fichier de règles complet : [`configs/local_rules.xml`](configs/local_rules.xml)

**Captures**

![Contenu du fichier local_rules.xml](screenshots/04-regles/04-01-local-rules-xml.png.jpg)

![Règle 100011 déclenchée](screenshots/04-regles/04-02-regle-100011-fim-critique.png.jpg)

![Détail MITRE de la règle 100010](screenshots/04-regles/04-05-regle-100010-mitre-detail.png.jpg)

![Détail MITRE de la règle 100011](screenshots/04-regles/04-06-regle-100011-mitre-detail.png.jpg)

![Règles 100010 et 100011 confirmées](screenshots/04-regles/04-04-regles-100010-100011-confirmees.png.jpg)

---

## Étapes 5 à 7 — TheHive, Cortex et enrichissement des IOC

TheHive et Cortex ont été déployés avec succès et sont pleinement opérationnels (authentification, API, organisations). Une restriction de licence sur TheHive 6 a cependant empêché la création de cas et la configuration du connecteur Cortex, ainsi que l'absence d'analyzers installés sur Cortex, empêchant l'enrichissement automatisé des IOC.

Cette limitation est documentée en détail, avec une preuve technique du blocage (test via l'API REST de TheHive) :

📄 Détail complet : [`docs/05-limitation-licence-thehive.md`](docs/05-limitation-licence-thehive.md)

---

## Étape 8 — Gestion des incidents

Les deux incidents détectés sont documentés sous forme de fiches structurées, reprenant le format qu'un cas TheHive aurait contenu.

📄 Détail complet : [`docs/08-fiches-incidents.md`](docs/08-fiches-incidents.md)

---

## Étape 9 — Conclusion

Ce projet a permis de déployer une chaîne de supervision de sécurité fonctionnelle, de la collecte de logs à la détection d'attaques réelles, en passant par la création de règles de détection personnalisées mappées au framework MITRE ATT&CK. Les limitations rencontrées (licence TheHive, analyzers Cortex) ont été diagnostiquées méthodiquement et documentées avec preuves techniques, plutôt que contournées silencieusement.

### Résultats obtenus

- SIEM fonctionnel (Wazuh) avec agent déployé et opérationnel
- 3 scénarios d'attaque simulés, 2 pleinement détectés avec règles personnalisées
- Mapping MITRE ATT&CK appliqué (T1110, T1562.004)
- TheHive et Cortex déployés et accessibles
- 2 incidents de sécurité documentés de bout en bout

### Pistes d'amélioration

- Obtenir une licence TheHive Community pour activer la gestion complète des cas et l'intégration Cortex
- Installer les analyzers Cortex (dépôt officiel Cortex-Analyzers) pour un enrichissement IOC réel
- Compléter la règle de détection de scan de ports (configuration réseau avancée)

---

## Structure du dépôt

```
mini-soc/
├── README.md
├── docs/
│   ├── 01-cadrage.md
│   ├── 05-limitation-licence-thehive.md
│   └── 08-fiches-incidents.md
├── screenshots/
│   ├── 02-environnement/
│   ├── 03-attaques/
│   └── 04-regles/
├── configs/
│   └── local_rules.xml
└── .gitignore
```
