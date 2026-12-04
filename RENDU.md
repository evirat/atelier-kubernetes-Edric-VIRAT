# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** _à compléter_
**Groupe :** _à compléter_

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > **Trois nœuds.** `k3d-lab-server-0` porte le rôle `control-plane,master` : il héberge le
   > plan de contrôle, c'est-à-dire l'**API Server** (le seul point d'entrée du cluster), le
   > **scheduler** (qui choisit sur quel nœud placer chaque pod), les **controller-managers**
   > (les boucles de réconciliation) et le magasin d'état — k3s utilise SQLite via kine
   > plutôt qu'etcd. `k3d-lab-agent-0` et `k3d-lab-agent-1` sont les deux **workers** : ils
   > exécutent un `kubelet` et un runtime de conteneurs, et ce sont eux qui font tourner les
   > pods. À noter : sur k3s le control plane n'est pas « taint » par défaut, il peut donc
   > aussi accueillir des pods applicatifs.

2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > `docker ps` montre **quatre conteneurs** : un par nœud
   > (`k3d-lab-server-0`, `k3d-lab-agent-0`, `k3d-lab-agent-1`, image `rancher/k3s`) plus
   > `k3d-lab-serverlb` (image `ghcr.io/k3d-io/k3d-proxy`), un reverse-proxy qui publie le
   > cluster vers l'hôte — c'est lui qui porte le mapping `8081->80` demandé à la création.
   > Donc dans k3d, **un nœud = un conteneur Docker qui exécute k3s**. Ce n'est pas une VM :
   > les trois « machines » partagent le noyau du Codespace. D'où la correspondance exacte
   > entre les lignes de `kubectl get nodes` et celles de `docker ps` — on a du Kubernetes
   > complet (API, scheduler, kubelet, CNI) empilé sur de la conteneurisation.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > `kubectl create deployment web --image=nginx` crée **trois** objets, en cascade :
   > - le **Deployment** `web` — l'état désiré (quelle image, combien de réplicas) ;
   > - un **ReplicaSet** `web-<hash>` — créé par le Deployment, il garantit le nombre de pods ;
   > - un **Pod** `web-<hash>-<suffixe>` — créé par le ReplicaSet, c'est ce qui tourne vraiment.
   >
   > Le `kubectl expose` qui suit ajoute un quatrième objet, le **Service** `web` (type
   > `ClusterIP`), avec une IP virtuelle stable interne au cluster. Personne ne crée de pod
   > directement : chaque niveau pilote le niveau suivant.

4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Dans le terminal en `kubectl get pods -w`, on voit le pod passer en `Terminating`, puis
   > **un nouveau pod apparaître immédiatement** en `ContainerCreating` puis `Running` — avec
   > un **nom différent** : le suffixe aléatoire change, tandis que le hash du ReplicaSet
   > reste le même puisque le template de pod n'a pas bougé.
   >
   > La raison : on n'a pas supprimé l'état désiré, seulement l'état réel. Le ReplicaSet veut
   > 1 pod, il en constate 0, il en recrée un. C'est la **boucle de réconciliation**, le
   > principe central de Kubernetes : on déclare une cible, un contrôleur s'occupe en
   > permanence de réduire l'écart. Pour que le pod ne revienne pas, il faut supprimer le
   > Deployment.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > **Non.** La page revient au « Welcome to nginx! » d'origine. Le `kubectl exec` a écrit
   > dans la **couche inscriptible** du conteneur, qui est éphémère : elle est détruite avec
   > le conteneur. Le pod recréé par le ReplicaSet repart de l'image `nginx` immuable, donc
   > de l'`index.html` par défaut.
   >
   > C'est la leçon de l'exercice : modifier un conteneur à la main ne produit rien de
   > durable ni de reproductible. Pour qu'une donnée survive, elle doit vivre **en dehors**
   > du conteneur — dans l'image si elle est figée, dans un volume, ou ici dans une
   > **ConfigMap**, ce que fait l'exercice 4.

6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Parce que `kubectl port-forward svc/web` ne suit pas le Service dans le temps : il
   > résout le Service **une seule fois**, au démarrage, pour choisir **un pod** parmi les
   > endpoints, puis maintient un tunnel vers **ce pod précis**. Le tunnel n'a aucune
   > capacité de bascule. Quand le pod meurt, la connexion se coupe, le processus `kubectl`
   > sort en erreur — visible dans `/tmp/web.log` — et le port local n'écoute plus.
   >
   > Le `port-forward` est donc un outil de **débogage**, pas d'exposition. Pour un accès qui
   > résiste à la perte d'un pod, il faut passer par le Service lui-même (NodePort,
   > LoadBalancer) ou par un **Ingress** — c'est le bonus A.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `kubectl create` est **impératif** : « crée cet objet maintenant ». Il échoue si l'objet
   > existe déjà (`AlreadyExists`), et il ne garde aucune trace de l'intention — le fichier
   > YAML, s'il y en a un, n'est plus relié à ce qui tourne.
   >
   > `kubectl apply` est **déclaratif** : « que cet objet ressemble à ceci ». Il crée l'objet
   > s'il est absent, le met à jour sinon, et il est donc **idempotent** : on peut le relancer
   > sans dommage. Il mémorise la configuration envoyée dans l'annotation
   > `kubectl.kubernetes.io/last-applied-configuration`, ce qui lui permet un **merge à trois
   > voies** (dernier appliqué / fichier actuel / état du cluster) : il sait ainsi supprimer
   > un champ qu'on a retiré du YAML, sans écraser les champs gérés par d'autres contrôleurs.
   > C'est ce qui rend possible le **GitOps** : le dépôt fait foi, et `kubectl diff -f` montre
   > l'écart.

8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le `selector` est une requête sur les **labels** des pods. Un contrôleur surveille en
   > continu les pods qui le satisfont et maintient la liste de leurs IP dans un objet
   > **Endpoints** (ou `EndpointSlice`). C'est ce couplage souple par labels — et non par nom
   > ou par IP — qui permet aux pods d'être remplacés librement derrière une adresse stable.
   >
   > Si le selector ne correspond à rien, le Service **existe quand même** et garde son IP,
   > mais sa liste d'endpoints est vide : `kubectl get endpoints site` affiche `<none>`. Les
   > connexions échouent alors sans message explicite — refus ou timeout selon le mode de
   > kube-proxy. C'est une erreur très courante et silencieuse : une faute de frappe entre le
   > `spec.selector` du Service et les `labels` du template de pods suffit. Le réflexe de
   > diagnostic est `kubectl get endpoints <service>`.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   À COMPLÉTER — collez ici votre sortie réelle de :
       kubectl get pods -l app=site -o wide

   Attendu : les 3 pods répartis sur au moins 2 nœuds différents (colonne NODE).
   Le scheduler applique par défaut une anti-affinité souple entre pods d'un même
   ReplicaSet, et équilibre selon les ressources demandées (ici 50m CPU / 32Mi
   par pod). La répartition exacte varie d'un cluster à l'autre.
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le nouveau pod reste **bloqué**, d'abord en `ErrImagePull` puis en `ImagePullBackOff`
    > (le kubelet réessaie avec un délai croissant). Il n'atteint jamais `Running`, donc
    > jamais `Ready`.
    >
    > La cause vient de **`kubectl describe pod -l app=site`**, section **`Events`** en bas :
    > `Failed to pull image "nginx:9.99" ... manifest for nginx:9.99 not found`. Le tag
    > n'existe pas sur Docker Hub. `kubectl logs` n'aurait rien donné : le conteneur n'a
    > jamais démarré, il n'y a donc aucun log applicatif. C'est la distinction utile —
    > `describe`/Events pour les problèmes **avant** le démarrage (image, scheduling,
    > volumes), `logs` pour les problèmes **après**.

11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > **Oui, sans interruption.** Deux mécanismes se combinent :
    >
    > - la stratégie `RollingUpdate` par défaut (`maxUnavailable: 25%`, `maxSurge: 25%`) : le
    >   Deployment ajoute le nouveau pod *avant* de retirer les anciens, et il ne supprime un
    >   ancien pod que lorsqu'un nouveau est devenu `Ready`. Le nouveau ne l'étant jamais, le
    >   déploiement se **bloque** au lieu de casser, et les anciens réplicas restent en place ;
    > - la **readiness** : un pod non `Ready` n'est pas dans les endpoints du Service, donc le
    >   Service ne lui envoie aucun trafic. Les requêtes continuent d'aller uniquement vers
    >   les pods sains.
    >
    > C'est exactement le but d'un rolling update : une mise en production ratée dégrade la
    > capacité de déploiement, pas la disponibilité. `kubectl rollout undo deploy/site` remet
    > ensuite en service le ReplicaSet précédent.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > À COMPLÉTER — collez ici l'URL de la forme
    > `https://<nom-du-codespace>-8585.app.github.dev/`
    > (onglet `PORTS` → clic droit sur 8585 → `Port Visibility` → `Public`),
    > après l'avoir vérifiée en navigation privée.

13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > **Oui, au même composant : le `kube-apiserver`.** C'est le seul point d'entrée du
    > cluster, et il n'existe pas d'autre chemin : `kubectl` s'y connecte depuis le terminal
    > avec le kubeconfig, Portainer s'y connecte depuis *l'intérieur* du cluster avec le token
    > de son **ServiceAccount**, auquel un `ClusterRoleBinding` donne les droits nécessaires
    > (RBAC). Portainer n'est donc qu'un client de plus — une interface graphique au-dessus de
    > la même API REST. C'est pour cela que l'environnement `local` est détecté tout seul, et
    > qu'un objet créé dans Portainer est immédiatement visible par `kubectl`, et
    > réciproquement.
    >
    > `kubectl get deploy mario -o yaml` montre quand même des différences de **métadonnées**
    > selon le client utilisé :
    > - les objets créés par Portainer portent ses propres labels et annotations
    >   (`io.portainer.kubernetes.application.stack`, `app.kubernetes.io/managed-by`…) ;
    > - l'annotation `kubectl.kubernetes.io/last-applied-configuration` est **absente** :
    >   c'est une convention de `kubectl apply`, pas du serveur, donc elle n'apparaît que sur
    >   les objets appliqués en ligne de commande ;
    > - le champ `managedFields` indique un `manager` différent.
    >
    > La spécification fonctionnelle, elle, est la même : c'est l'API Server qui normalise et
    > complète tout objet reçu (valeurs par défaut, `creationTimestamp`, `uid`…).

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > **A — Ingress.** `k8s/bonus/ingress.yaml` complété (backend `service.name: site`,
    > `port.number: 80` — le port du **Service**, pas le `targetPort`), puis
    > `kubectl apply -f k8s/bonus/ingress.yaml`. Le site répond sur le port **8081** via la
    > chaîne : port 8081 du Codespace → conteneur `k3d-lab-serverlb` → port 80 de Traefik
    > (l'Ingress Controller embarqué dans k3s) → Service `site` → pods. Contrairement au
    > `port-forward`, supprimer des pods (`kubectl delete pod -l app=site`) **ne coupe rien** :
    > Traefik route vers les endpoints du Service, mis à jour en continu, et il reste toujours
    > des réplicas prêts. C'est le vrai mode d'exposition en production.
    >
    > **B — Probes et ressources.** Ajoutés au conteneur de `deployment.yaml` : une
    > `readinessProbe` HTTP `GET /` sur le port 80, et `requests: 50m CPU / 32Mi` avec
    > `limits: 100m CPU / 64Mi`.
    > Si la probe pointe vers `/nope`, nginx répond **404**, ce que la probe considère comme un
    > échec — seul un code 2xx/3xx est un succès. Le pod démarre et reste `Running` mais
    > `0/1 READY` indéfiniment : il est **retiré des endpoints** du Service, donc ne reçoit
    > aucun trafic. Lors d'un rolling update, le déploiement se bloque — même symptôme qu'à
    > l'exercice 5.3, pour une cause différente. À distinguer de la `livenessProbe`, qui
    > aurait fait **redémarrer** le conteneur en boucle au lieu de le mettre simplement de
    > côté. Côté ressources : `requests` sert au **scheduler** pour placer le pod (et
    > détermine la classe QoS), `limits` est le plafond appliqué à l'exécution — dépasser la
    > limite mémoire déclenche un **OOMKill**, dépasser la limite CPU provoque seulement du
    > *throttling*.
    >
    > **C — Maintenance d'un nœud.** `kubectl drain k3d-lab-agent-0 --ignore-daemonsets
    > --delete-emptydir-data` fait deux choses : il marque le nœud `SchedulingDisabled`
    > (cordon) puis **évince** ses pods. Le ReplicaSet, qui veut toujours 3 pods, les recrée
    > aussitôt — mais le scheduler ne peut plus choisir ce nœud, donc ils atterrissent sur les
    > autres. Les DaemonSets sont ignorés (d'où le flag) car ils doivent par nature exister
    > sur chaque nœud.
    > Après `kubectl uncordon k3d-lab-agent-0`, les pods **ne reviennent pas** : le nœud
    > redevient simplement éligible pour les *futurs* placements. Kubernetes ne rééquilibre
    > pas spontanément les pods existants — un pod est planifié une fois pour toutes, et le
    > déplacer signifierait le détruire, ce que rien ne justifie tant qu'il tourne bien. Il
    > faut un `kubectl rollout restart deploy/site`, ou un outil comme *descheduler*, pour
    > redistribuer.
    >
    > **D — Namespaces.** `kubectl create namespace prod` puis
    > `kubectl apply -n prod -f k8s/site/`. Les deux copies coexistent sans conflit : les noms
    > d'objets (`site`, `site-html`) ne sont uniques **qu'à l'intérieur d'un namespace**.
    > Chaque Service a son propre nom DNS interne — `site.default.svc.cluster.local` et
    > `site.prod.svc.cluster.local`. Dans Portainer, le sélecteur de namespace filtre les
    > ressources affichées. Attention : un namespace est une frontière de **nommage** et de
    > droits (RBAC, quotas), pas une frontière **réseau** — sans NetworkPolicy, les pods de
    > `prod` et de `default` peuvent toujours se joindre.

---

**Score obtenu avec `./scripts/check.sh` :** ... / 18
