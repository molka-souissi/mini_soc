# Gestion des incidents

Note : en raison d'une restriction de licence sur TheHive (voir `05-limitation-licence-thehive.md`), les incidents ci-dessous sont documentés directement dans ce rapport, au format qu'un cas TheHive aurait contenu.

---

## Incident 1 : Brute force SSH sur victime-ubuntu

| Champ | Valeur |
|---|---|
| **Titre** | Brute force SSH sur victime-ubuntu |
| **Sévérité** | High |
| **TLP** | Amber |
| **Statut** | Clôturé — True Positive |

### Description

Une attaque par force brute sur le service SSH a été menée depuis la machine attaquante Kali (192.168.56.30) contre le compte `testuser` du serveur victime-ubuntu (192.168.56.20), à l'aide de l'outil Hydra. L'attaque a réussi, le mot de passe `password123` ayant été deviné.

### Observables

| Type | Valeur | Rôle |
|---|---|---|
| IP | 192.168.56.30 | Source de l'attaque (Kali) |
| Compte utilisateur | testuser | Compte ciblé et compromis |
| Hôte | victime-ubuntu (192.168.56.20) | Système ciblé |

### Détection

- **Règle Wazuh 5763** (niveau 10) : *sshd: brute force trying to get access to the system*
- **Règle Wazuh 5551** (niveau 10) : *PAM: Multiple failed logins in a small period of time*
- **Règle personnalisée 100010** (niveau 12) : *Brute force SSH confirmé sur testuser depuis 192.168.56.30 - Incident à traiter*

### Classification MITRE ATT&CK

- **Tactique** : Credential Access
- **Technique** : T1110 – Brute Force

### Actions menées

1. Identification de la source de l'attaque (192.168.56.30) via le dashboard Wazuh
2. Confirmation de la compromission du compte `testuser`
3. Recommandation : désactivation du compte de test, changement immédiat du mot de passe
4. Recommandation : mise en place d'une limitation de tentatives de connexion (fail2ban ou équivalent) et passage à l'authentification par clé SSH

### Conclusion

Incident confirmé (**True Positive**). Compte de test créé spécifiquement pour la démonstration, sans impact sur un système de production. Clôturé après analyse et recommandations.

---

## Incident 2 : Modification non autorisée de sshd_config

| Champ | Valeur |
|---|---|
| **Titre** | Modification non autorisée de sshd_config |
| **Sévérité** | High |
| **TLP** | Amber |
| **Statut** | Clôturé — True Positive |

### Description

Le fichier de configuration critique `/etc/ssh/sshd_config` sur le serveur victime-ubuntu a été modifié. Cette modification a été détectée par le module de surveillance d'intégrité des fichiers (FIM) de Wazuh.

### Observables

| Type | Valeur | Rôle |
|---|---|---|
| Fichier | /etc/ssh/sshd_config | Fichier modifié |
| Hôte | victime-ubuntu (192.168.56.20) | Système concerné |

### Détection

- **Règle Wazuh 550** (niveau 7) : *Integrity checksum changed*
- **Règle personnalisée 100011** (niveau 12) : *Modification critique du fichier de configuration SSH*

### Classification MITRE ATT&CK

- **Tactique** : Defense Evasion
- **Technique** : T1562.004 – Impair Defenses: Disable or Modify System Firewall

### Actions menées

1. Identification du fichier modifié et de l'horodatage exact via le dashboard Wazuh
2. Vérification du contenu du fichier pour confirmer l'absence de modification malveillante de la politique de sécurité SSH
3. Recommandation : mise en place d'une procédure de changement (change management) pour toute modification de fichier de configuration critique
4. Recommandation : restreindre les droits d'écriture sur `/etc/ssh/` aux seuls comptes d'administration autorisés

### Conclusion

Incident confirmé (**True Positive**). Modification effectuée dans le cadre du test du module FIM, sans impact malveillant réel. Clôturé après vérification du contenu du fichier.
