# TP6 — Amélioration de notre application 3 tiers

## 1. Ma procédure

J'ai repris l'application trois tiers des TP3 et TP4, composée d'un frontend Flask, d'un backend Flask et d'une base PostgreSQL.

J'ai conservé le StatefulSet PostgreSQL du TP4 pour bénéficier d'un stockage persistant, puis ajouté plusieurs améliorations pour rendre l'application plus robuste.

### Gestion des identifiants avec un Secret

J'ai créé un Secret Kubernetes nommé `postgres-credentials` contenant le nom d'utilisateur et le mot de passe PostgreSQL.

J'ai ensuite modifié les manifests du backend et de PostgreSQL pour récupérer ces informations avec `secretKeyRef`, au lieu de les écrire directement dans les fichiers YAML.

### Initialisation de la base avec un init container

J'ai ajouté un init container `init-database` au Deployment backend, utilisant l'image `postgres:13`.

Il attend que PostgreSQL accepte les connexions, puis exécute une requête SQL pour créer la table `reviews` si elle n'existe pas déjà.

La table contient deux colonnes : `name` et `review`, toutes deux de type `text NOT NULL`.

Les logs ont confirmé son bon fonctionnement :

```text
Attente de PostgreSQL...
PostgreSQL disponible.
CREATE TABLE
Initialisation terminée.
```

Le backend démarre uniquement après la réussite de cet init container.

### Ajout des probes

J'ai configuré des readiness et liveness probes sur les trois composants.

Pour le frontend et le backend, j'ai utilisé des probes TCP sur le port 5000. Pour PostgreSQL, j'ai utilisé des probes exécutant `pg_isready`.

Les readiness probes permettent d'identifier les Pods prêts à recevoir du trafic, tandis que les liveness probes permettent de redémarrer les conteneurs en cas d'échec répété.

### Configuration de la QoS Guaranteed

J'ai défini des requests et limits identiques pour le CPU et la mémoire de chaque conteneur, y compris l'init container.

Pour le frontend, le backend et l'init container :

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 100m
    memory: 128Mi
```

Pour PostgreSQL, j'ai utilisé `250m` de CPU et `256Mi` de mémoire, avec requests et limits identiques.

J'ai ensuite vérifié les classes QoS :

```bash
kubectl get pods \
  -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
```

Les Pods `backend`, `frontend` et `postgres-0` étaient tous en classe `Guaranteed`.

### Headless Service et stockage persistant

J'ai conservé le headless Service `postgres-headless` associé au StatefulSet PostgreSQL, ainsi qu'un Service classique `postgres` utilisé par le backend.

Le StatefulSet utilise un PVC de `1Gi` avec la StorageClass `rook-ceph-block`.

Le headless Service permet de disposer d'une identité réseau stable pour le Pod PostgreSQL.

### Déploiement et tests

J'ai déployé successivement PostgreSQL, le backend, le frontend et l'Ingress avec `kubectl apply`.

J'ai vérifié que l'interface web était accessible avec HTTP 200, puis enregistré deux avis :

| Nom    | Avis                    |
| ------ | ----------------------- |
| test 1 | voici le test 1 tu tp 6 |
| test 2 | test 2 du tp 6          |

Les deux lignes étaient présentes dans la table PostgreSQL.

Pour tester la persistance, j'ai supprimé le Pod PostgreSQL :

```bash
kubectl delete pod postgres-0
kubectl rollout status statefulset/postgres --timeout=180s
```

Après sa recréation, j'ai vérifié les données :

```bash
kubectl exec postgres-0 -- \
  psql -U admin -d reviews \
  -c "SELECT * FROM reviews;"
```

Les deux avis étaient toujours présents. Le StatefulSet a recréé le Pod et réutilisé son stockage persistant.

## 3. Mes remarques

Les Secrets permettent de séparer les identifiants sensibles des manifests, même si leur sécurité dépend toujours des permissions d'accès au cluster.

L'init container permet d'attendre PostgreSQL et de préparer la base avant le lancement du backend. L'utilisation de `CREATE TABLE IF NOT EXISTS` évite de recréer une table déjà présente.

Les probes permettent de distinguer la disponibilité d'un conteneur de son bon fonctionnement. Une probe TCP vérifie l'ouverture d'un port, tandis que `pg_isready` vérifie la disponibilité de PostgreSQL.
