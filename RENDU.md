# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom : Vidjay VELAYOUDAM**
**Groupe : I3-APP-RS1**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > Il affiche 3 nodes, dont 2 workers et 1 master. Les workers exécutent les conteneurs et le master gère le cluster.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > docker ps permet d'afficher les conteneurs docker qui sont actifs dans le cluster. dans k3d un noeud kubernetes est un conteneur docker qui exécute k3s.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > il crée un déployement (web), un réplica set et un pod. avec kubectl expose deployment web --port=80, un service est également créé pour exposer le port 80.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Le pod supprimé a été arrêté et un nouveau pod a été recréé directement par Kubernetes. C'est la boucle de réconciliation (merci l'explication) : le ReplicaSet géré par le Deployment compare en permanence l'état réel à l'état que l'on a indiqué et recrée un pod dès qu'il en manque un.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > le message n'a pas survécu. le système de fichiers d'un conteneur est éphémère et a donc disparu avec l'ancien pod, et le nouveau a été lancé avec l'image nginx initial.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > un port-forward vers un service s'attache pod cible précis ce qui veut dire que lorsque ce pod est supprimé, le tunnel est coupé et échoue jusqu'à ce qu'on le relance.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > kubectl create est une commmande qui crée une ressource et échoue si elle existe déjà alors kubectl apply crée la ressource si elle n'existe pas ou met à jour la ressource existante pour la faire correspondre au fichier YAML.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le selector permet au service d'identifier via leurs labels les pods vers lesquels router le trafic. s'il ne correspond à aucun pod alors le trafic vers le service échoue.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                    READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
   site-7f855999f5-8z4rt   1/1     Running   0          29m   10.42.1.8   k3d-lab-agent-1    <none>           <none>
   site-7f855999f5-mt4bc   1/1     Running   0          28m   10.42.2.6   k3d-lab-server-0   <none>           <none>
   site-7f855999f5-xnkpd   1/1     Running   0          29m   10.42.0.9   k3d-lab-agent-0    <none>           <none>

   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > ErrImagePull -> on a l'information avec la commande kubectl describe pod -l app=site
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > oui le site restait accessible. lors d'un rolling update, kubernetes conserve les anciens pods fonctionnel en running tant que les nouveaux pods ne sont pas prêts. on pouvait le voir avec un kubectl get pods.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://crispy-engine-5w4ggxq7444h7r6r-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > kubectl get deploy mario -o yaml nous permet de le retrouver. oui ils parlent tous deux à l'API Server de Kubernetes.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
