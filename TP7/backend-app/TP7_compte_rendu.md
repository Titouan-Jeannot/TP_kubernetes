# TP7 — Helm : packager le backend avec PostgreSQL (CloudNativePG)

## 1. Ma procédure

### Exercice 1 — Prise en main de Helm et CloudNativePG

J'ai commencé par vérifier l'installation de Helm (`v4.3.2`) et mon accès au cluster Kubernetes SSP Cloud.

J'ai ensuite ajouté le repository CloudNativePG :

```bash
helm repo add cnpg https://cloudnative-pg.github.io/charts
helm repo update
helm search repo cnpg
helm show values cnpg/cluster
```

J'ai identifié deux charts principaux : `cnpg/cloudnative-pg`, qui installe l'opérateur, et `cnpg/cluster`, qui permet de créer un cluster PostgreSQL géré par cet opérateur.

### Exercice 2 — Création du chart backend

J'ai généré un chart avec :

```bash
helm create backend-app
```

J'ai supprimé les templates inutiles, puis adapté les fichiers `Chart.yaml`, `values.yaml`, `deployment.yaml`, `service.yaml` et `NOTES.txt`.

Le chart utilise l'image `hugosmn5/backend-3-tier:1.1`, avec un Service sur le port 5000 et un replica.

Les templates Helm utilisent les valeurs de `values.yaml`, ce qui permet de modifier la configuration sans changer directement les manifests Kubernetes.

J'ai ensuite validé et installé le chart :

```bash
helm lint ./backend-app
helm template ma-release ./backend-app
helm install ma-release ./backend-app
kubectl get deployments,svc,pods
```

Le lint n'a détecté aucune erreur. Le backend a été déployé correctement avec un Pod `Running` et un Service `ClusterIP` sur le port 5000.

### Exercice 3 — Intégration de PostgreSQL avec CloudNativePG

J'ai ajouté `cnpg/cluster` en version `0.9.0` comme dépendance du chart, avec l'alias `postgresql`.

```bash
helm dependency update ./backend-app
helm dependency list ./backend-app
```

La dépendance a été téléchargée dans `charts/`, et le fichier `Chart.lock` a été généré.

Dans `values.yaml`, j'ai configuré une instance PostgreSQL, un stockage de `1Gi`, une base `reviews` et un utilisateur `admin`.

J'ai ensuite modifié le Deployment pour utiliser le Service `ma-release-postgresql-rw` et récupérer les identifiants de connexion depuis le Secret Kubernetes `ma-release-postgresql-app`, grâce à `secretKeyRef`.

Après vérification des manifests, j'ai mis à jour la release :

```bash
helm upgrade ma-release ./backend-app
kubectl get deployments,clusters,svc,pods
kubectl describe cluster ma-release-postgresql
```

CloudNativePG a créé le cluster PostgreSQL, ses Services, ses Secrets et son instance.

Après son initialisation, le cluster indiquait `Cluster in healthy state`, avec une instance `Ready`.

J'ai également testé la connexion à la base `reviews` avec l'utilisateur `admin` via `psql`, en utilisant une connexion TCP et le mot de passe provenant du Secret CNPG.

### Exercice 4 — Mise à jour et rollback

J'ai d'abord modifié `replicaCount` dans `values.yaml` pour passer de 1 à 2 replicas, puis exécuté :

```bash
helm upgrade ma-release ./backend-app
helm history ma-release
```

Le Deployment est passé à `2/2` Pods disponibles, avec la révision Helm 3.

J'ai ensuite effectué un rollback vers la révision 2 :

```bash
helm rollback ma-release 2
```

Le backend est revenu à `1/1` replica. Helm a créé une nouvelle révision 4 avec la description `Rollback to 2`, tandis que PostgreSQL est resté opérationnel.

Enfin, j'ai créé un fichier `values-prod.yaml` contenant `replicaCount: 3`, puis appliqué la surcharge :

```bash
helm upgrade ma-release ./backend-app \
  -f backend-app/values-prod.yaml
```

La release est passée à la révision 5, avec trois Pods backend disponibles et un cluster PostgreSQL toujours sain.

### Nettoyage

J'ai terminé par :

```bash
helm uninstall ma-release
helm list
kubectl get deployments,services,pods
kubectl get clusters.postgresql.cnpg.io
kubectl get pvc
```

La release, le backend et les ressources CloudNativePG ont bien été supprimés. Les ressources des autres TP ainsi que mon environnement VS Code SSP Cloud ont été conservés.

## 2. Mes difficultés éventuelles

Lors du déploiement de PostgreSQL, le cluster est d'abord apparu comme non prêt pendant son initialisation. Après vérification, il est passé à l'état `Cluster in healthy state`.

J'ai également rencontré une erreur `Peer authentication failed for user "admin"` lors d'un test `psql`.  J'ai résolu le problème en utilisant une connexion TCP avec `-h 127.0.0.1` et le mot de passe du Secret créé par CNPG.

## 3. Mes remarques

Ce TP m'a permis de comprendre l'intérêt de Helm pour gérer plusieurs ressources Kubernetes à travers un seul chart.

Les templates permettent de réutiliser les mêmes manifests avec différentes configurations définies dans `values.yaml`. Le fichier `values-prod.yaml` permet de surcharger certains paramètres sans dupliquer toute la configuration.

CloudNativePG utilise le pattern opérateur : Helm crée une ressource personnalisée `Cluster`, puis l'opérateur se charge de déployer et de gérer PostgreSQL.

L'utilisation de `secretKeyRef` permet d'éviter de placer les mots de passe directement dans les manifests et les valeurs Helm.

Enfin, `helm upgrade` permet de modifier la configuration d'une release, tandis que `helm rollback` permet de restaurer une révision précédente. Le rollback génère une nouvelle révision dans l'historique.

Contrairement au rollback d'un Deployment Kubernetes, le rollback Helm peut concerner plusieurs ressources d'une même application. Il ne constitue cependant pas une sauvegarde des données PostgreSQL.
