# Debug Lab 2 — Changement de mot de passe invalide

## 1. Ma procédure

J'ai déployé une base PostgreSQL 16 sur Kubernetes avec un Deployment, un Service et un PVC de 1 Gio pour conserver les données.

J'ai utilisé des noms spécifiques au Debug Lab 2 afin de ne pas interférer avec les ressources de mes TP précédents.

Lors du premier déploiement, j'ai configuré l'utilisateur `admin`, la base `appdb` et le mot de passe initial `password123`.

J'ai vérifié la connexion depuis un Pod utilisant l'image `postgres:16` :

```bash
kubectl run debug-pg-check \
  --image=postgres:16 \
  --restart=Never \
  --env="PGPASSWORD=password123" \
  -- psql -h debug-postgres-service -U admin -d appdb -c "SELECT 1;"
```

La requête `SELECT 1` a fonctionné.

J'ai ensuite créé une deuxième version du manifest, dans laquelle j'ai remplacé `POSTGRES_PASSWORD` par `secure_password_2026`, puis redéployé PostgreSQL :

```bash
kubectl apply -f DebugLab2/debug-lab-pgsql-v2.yaml
kubectl rollout status deployment/debug-postgres --timeout=180s
```

Le nouveau Pod était `Running`, mais la connexion avec le nouveau mot de passe échouait :

```text
FATAL: password authentication failed for user "admin"
```

J'ai testé à nouveau l'ancien mot de passe `password123` et constaté qu'il fonctionnait toujours.

J'en ai conclu que la variable d'environnement avait bien été modifiée dans Kubernetes, mais que le mot de passe enregistré dans PostgreSQL n'avait pas changé.

Pour résoudre le problème sans supprimer le PVC, j'ai ouvert une session `psql` dans le Pod PostgreSQL :

```bash
kubectl exec -it deployment/debug-postgres -- \
  psql -U admin -d appdb
```

Puis j'ai utilisé :

```sql
\password admin
```

J'ai saisi le nouveau mot de passe, puis quitté `psql` avec `\q`.

Enfin, j'ai relancé le test de connexion avec `secure_password_2026` : la requête `SELECT 1` a réussi.

## 3. Mes remarques

Ce Debug Lab montre que **modifier une variable d'environnement dans Kubernetes ne modifie pas nécessairement les données persistantes d'une application**.

Pour changer réellement le mot de passe, il faut effectuer une modification dans PostgreSQL, par exemple avec `ALTER ROLE` ou la commande interactive `\password`.
