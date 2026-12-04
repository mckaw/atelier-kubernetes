# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** Awa NDIAYE
**Groupe :** INGE 2 RS3

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   >kubectl get nodes affiche 3 nœuds : un server qui joue le rôle de control plane et deux agents qui sont les workers, où Kubernetes exécute les pods

2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >docker ps affiche les conteneurs en cours d’exécution. Dans k3d, chaque nœud Kubernetes est un conteneur Docker qui exécute k3s ; un conteneur supplémentaire sert de load balancer. Sur mon cluster vide, les pods système tournent dans le namespace kube-system : coredns, local-path-provisioner, metrics-server, traefik et les trois svclb-traefik. Les pods helm-install-traefik... sont en statut Completed

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >kubectl create deployment crée un Deployment. Celui-ci crée un ReplicaSet, qui crée et maintient le Pod. Le Service est créé séparément avec kubectl expose deployment.
   
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >Après kubectl delete pod -l app=web, le pod a été supprimé. Le Deployment l’a fait recréer automatiquement pour maintenir le nombre de réplicas souhaité ; le nouveau pod a un nom différent.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >Non, mon message « Bienvenue… » n’a pas survécu à la suppression du pod. Je l’avais modifié directement dans le conteneur ; le nouveau pod a été recréé à partir de l’image nginx d’origine.
   
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Le port-forward s’est arrêté parce qu’il était relié au pod qui a été supprimé. Il faut relancer le tunnel pour accéder au nouveau pod

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >kubectl create crée une ressource directement à partir d’une commande. kubectl apply crée ou met à jour les ressources en fonction de manifestes YAML, qui décrivent l’état souhaité.

8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le selector d’un Service choisit les pods auxquels il envoie le trafic en fonction de leurs labels. Dans mon cas, le Service sélectionne les pods portant le label app=site. S’il ne trouve aucun pod correspondant, le Service n’a pas d’endpoints et le trafic n’atteint aucun pod.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`
   ```
   NAME                    READY   STATUS    RESTARTS   AGE   IP           NODE               NOMINATED NODE   READINESS GATES
site-6899d7d7dc-lbf7h   1/1     Running   0          18m   10.42.0.11   k3d-lab-agent-0    <none>           <none>
site-6899d7d7dc-n4lkl   1/1     Running   0          18m   10.42.1.7    k3d-lab-agent-1    <none>           <none>
site-6899d7d7dc-nzpmg   1/1     Running   0          18m   10.42.2.6    k3d-lab-server-0   <none>           <none>
   ``
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Le nouveau pod avait le statut ImagePullBackOff (parfois d’abord ErrImagePull), car Kubernetes ne parvenait pas à télécharger nginx:9.99. La commande de diagnostic est kubectl describe pod <nom-du-pod> ; la cause précise apparaît dans les événements.
    
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Oui, le site restait normalement accessible : les anciens pods prêts continuaient à servir le trafic pendant que le nouveau pod ne démarrait pas.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >https://super-duper-space-chainsaw-g4p7pp6j4rpc964p-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >Non. Portainer crée le même type d’objet Kubernetes Deployment que kubectl. Il l’envoie à l’API Server ; seule la façon de le créer diffère (interface graphique ou ligne de commande). Le Deployment Mario utilise ensuite un ReplicaSet pour maintenir son pod

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
