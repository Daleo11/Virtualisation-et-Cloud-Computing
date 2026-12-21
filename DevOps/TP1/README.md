## Etape 1 

1. Son role c'est le master du cluster kubernetes (control-plane dans les nodes). La différence avec les workers c'est que le master gère le cluster et que les workers font tourner les Pods.

2. Ils sont sur deux vms différentes afin de répartir les ressources et d'éviter qu'un problème de l'un influt sur l'autre. 

3. 
- Désactivation du swap : le kubelet ne démarre pas si le swap est actif. Kubernetes doit connaître la vraie mémoire dispo pour placer les Pods.
- Chargement des modules `overlay` et `br_netfilter` + activation de `ip_forward` : ça permet au trafic réseau de passer entre les conteneurs et les nœuds.
- Installation de containerd avec `SystemdCgroup = true` : containerd lance les conteneurs. Il doit gérer les ressources de la même façon que le kubelet, sinon les Pods plantent.
- Installation de kubelet, kubeadm et kubectl : kubeadm crée le cluster, kubelet gère les Pods sur chaque nœud, kubectl sert à envoyer les commandes. Leur version est bloquée pour éviter une mise à jour qui casserait le cluster.
- `kubeadm init` : crée le control plane (API server, scheduler, controller manager, etcd) et définit la plage d'adresses IP des Pods.
- Copie de `admin.conf` dans `~/.kube/config` : permet d'utiliser kubectl sans être root.
- Affichage de la commande `kubeadm join` : c'est elle qu'on lance sur les workers pour qu'ils rejoignent le cluster.

## Etape 2

1. Un Deployment dit quelle image lancer et combien de Pods garder. Un Pod créé seul n'est pas recréé s'il est supprimé, alors que le Deployment le remplace.

2. L'image Docker contient l'application. Le Pod fait tourner un conteneur créé à partir de l'image. Le Deployment crée et gère les Pods.

3. Kubernetes compare en permanence l'état voulu et l'état réel, et corrige l'écart. Par exemple, si on supprime un Pod, il en recrée un. C'est le controller manager qui s'en occupe.

## Etape 3

1. L'IP du Pod change quand il est recréé. Et elle n'est accessible que dans le cluster.

2. Grâce au label. Le `selector` du Service (`app: calculator-calc`) est le même que le label du Pod.

3. 
- Port exposé (80) : port du Service dans le cluster.
- Port cible (80) : port du conteneur.
- NodePort (30xxx) : port ouvert sur les VM du cluster pour l'accès depuis l'extérieur.

Trajet : NodePort -> port exposé -> port cible.

## Etape 4

1. Les quatre microservices sont appelés seulement par calc-service, donc un accès interne (ClusterIP) suffit. calc-service est appelé par les utilisateurs, donc il doit être accessible de l'extérieur (NodePort).

2. Le frontend utilise le nom du Service, par exemple `calculator-sum:50001`. Le DNS de Kubernetes donne l'IP du Service, qui envoie la requête au bon Pod.

3. L'IP d'un Pod change quand il est recréé, donc l'adresse ne marcherait plus. Et s'il y a plusieurs Pods, un seul recevrait les requêtes.
