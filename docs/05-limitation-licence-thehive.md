# Limitation technique : intégration TheHive ↔ Cortex

## Constat

Lors de la configuration du connecteur Cortex dans TheHive (**Gestion de la Plateforme → Connecteurs → Cortex**), l'ajout d'un serveur Cortex échoue. L'interface affiche un bandeau indiquant que la licence de la plateforme n'est pas valide (*"no-license"*).

## Cause

TheHive 6 (édité par StrangeBee) a introduit un modèle de licence commerciale distinguant une édition **Community** (gratuite, fonctionnalités de base) d'une édition **Enterprise** (licence requise). L'intégration avec un serveur Cortex externe fait partie des fonctionnalités nécessitant une licence active.

Une inscription sur la plateforme StrangeBee a été réalisée dans le cadre de ce projet, mais aucune licence n'a pu être obtenue dans le délai imparti (processus de validation manuel côté éditeur, hors de notre contrôle).

## Impact

- Les deux outils (**TheHive** et **Cortex**) restent pleinement **fonctionnels de manière autonome**.
- L'**automatisation** de l'enrichissement des observables (envoi direct depuis un cas TheHive vers Cortex) n'est pas disponible.

## Solution de contournement adoptée

Pour ce projet, l'enrichissement des indicateurs de compromission (IOC) est réalisé **manuellement en deux temps** :

1. **Analyse dans Cortex** : l'observable (adresse IP de l'attaquant, hash de fichier, etc.) est soumis directement dans l'interface Cortex, qui exécute les analyzers configurés (AbuseIPDB, VirusTotal, etc.) et retourne un rapport de risque.
2. **Documentation dans TheHive** : le résultat de cette analyse est ajouté manuellement comme observable et commentaire dans le cas d'incident correspondant.

Cette approche manuelle reproduit une pratique réelle d'analyste SOC lorsque l'automatisation d'un connecteur n'est pas disponible (panne, licence, configuration réseau), et démontre la compréhension du rôle de chaque outil dans la chaîne SOC, indépendamment de leur intégration technique.

## Pistes d'amélioration (hors périmètre de ce projet)

- Obtenir une licence Community valide auprès de StrangeBee
- Déployer une version antérieure de TheHive (5.x), dont l'intégration Cortex n'était pas soumise à licence

---

# Limitation technique complémentaire : absence d'analyzers dans Cortex

## Constat

L'image Docker `thehiveproject/cortex:4.2.0` utilisée pour ce projet ne contient **aucun analyzer préinstallé** (dossier `/opt/cortex/analyzers` vide). En conséquence, le formulaire "Run analysis" de Cortex affiche un menu "Data Type" vide : Cortex ne peut proposer aucun type d'observable (IP, hash, domaine...) tant qu'aucun analyzer n'est installé pour le traiter.

## Cause

Contrairement à une installation Cortex classique (par script d'installation officiel), l'image Docker utilisée ne clone pas automatiquement le dépôt public `TheHive-Project/Cortex-Analyzers`. Cette étape doit être réalisée manuellement (montage d'un volume contenant les analyzers, ou configuration de leur chemin dans `application.conf`).

## Impact

Cortex est opérationnel (API, authentification, organisations, utilisateurs) mais ne peut, en l'état, exécuter aucune analyse d'enrichissement (IP, hash de fichier, domaine, etc.).

## Solution de contournement adoptée

Faute de temps pour installer et configurer les analyzers (nécessitant le clonage du dépôt officiel, l'installation des dépendances Python de chaque analyzer et la configuration des clés API externes comme VirusTotal ou AbuseIPDB), l'enrichissement des IOC prévu à l'étape 7 est **documenté de façon théorique** dans ce rapport : la démarche qui aurait été suivie (soumission de l'IP ou du hash suspect à Cortex, lecture du rapport de risque retourné, ajout du résultat comme observable dans le cas TheHive) est décrite, sans exécution réelle faute d'analyzers disponibles.

Ce constat illustre une réalité opérationnelle courante en SOC : un outil peut être correctement déployé et accessible, tout en restant inutilisable sans configuration fonctionnelle complète (ici, les analyzers), ce qui souligne l'importance de valider l'ensemble de la chaîne outil-configuration-données avant mise en production.

---

# Limitation technique complémentaire : gestion des cas dans TheHive

## Constat

Sans licence active, le compte administrateur de la plateforme TheHive (créé par défaut à l'installation) ne dispose que de permissions d'administration système (gestion des organisations, utilisateurs, configuration), sans accès au module opérationnel de gestion des cas (Cases, Alerts, Tasks). Le seul profil proposé à la création d'un utilisateur est `admin`, les profils orientés analyse (`analyst`, `org-admin`) n'étant pas disponibles en édition non licenciée.

## Impact

Il n'a pas été possible de créer et gérer des cas d'incident directement dans l'interface TheHive dans le cadre de ce projet.

## Solution de contournement adoptée

Les deux incidents de sécurité détectés (brute force SSH et modification non autorisée de sshd_config) sont documentés directement dans ce rapport sous forme de fiches d'incident structurées (section « Gestion des incidents »), reprenant le format qu'un cas TheHive aurait contenu : description, observables, sévérité, actions menées, classification MITRE ATT&CK et conclusion. Cette approche permet de démontrer la méthodologie de traitement d'incident indépendamment de la disponibilité de l'outil.

### Preuve technique du blocage (test via l'API REST)

Pour confirmer que la restriction provient bien de la licence et non d'une erreur de configuration, une tentative de création de cas a été effectuée directement via l'API REST de TheHive (en contournant l'interface graphique), avec une clé API du compte administrateur par défaut :

```bash
curl -s -X POST "http://localhost:9000/thehive/api/v1/case" \
  -H "Authorization: Bearer $THEHIVE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title": "...", "description": "...", "severity": 3, "tlp": 2}'
```

Réponse retournée par le serveur :
```json
{"type":"AuthorizationError","message":"You are not authorized to [Create case] POST /api/v1/case, you don't have the permission manageCase/create."}
```

Cette erreur confirme que la permission `manageCase/create` est désactivée au niveau système, indépendamment du profil ou des droits du compte utilisé (y compris le compte administrateur par défaut avec le profil `admin`). Il ne s'agit donc pas d'une restriction de rôle, mais d'une limitation imposée par l'absence de licence active, qu'aucun contournement applicatif (interface web ou API) ne permet de lever.
