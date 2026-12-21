## Etape 1

1. VM-Registry : pour y envoyer les images Docker construites. VM-K8s : pour déployer l'application sur le cluster.

2. Jenkins automatise la chaîne. Il récupère le code, construit les images, les publie et déploie l'application.

## Etape 2

1. La récupération du code (`git clone`) et la construction des 5 images (`docker build`). La publication et le déploiement sont ajoutés à l'étape 3.

2. Le pipeline s'arrête et le build est en échec. Les images mul et div ne sont pas construites car elles viennent après sub.

3. 
- Rendre Jenkins accessible depuis Internet (IP flottante ou reverse proxy, de préférence en HTTPS)
- Autoriser le port de Jenkins dans le groupe de sécurité
- Ajouter un webhook dans GitHub vers `http://<IP-JENKINS>:8080/github-webhook/`
- Cocher "GitHub hook trigger for GITScm polling" dans le job Jenkins

## Etape 3

1. Parce que `kubectl apply` envoie les manifestes à l'API Kubernetes. Sans cet accès, Jenkins ne peut pas déployer.

2. CI : récupération du code et construction des images. CD : publication des images sur le Registry et déploiement sur Kubernetes.

3. 
- `git push` : le code arrive sur GitHub (Git, GitHub)
- Détection du commit par polling (Jenkins)
- Récupération du code (Jenkins, Git)
- Construction des images (Docker)
- Publication des images (Docker Registry)
- Déploiement avec `kubectl apply` (kubectl, API Kubernetes)
- Téléchargement des images et lancement des Pods (kubelet, containerd)
- Accès à la nouvelle version de Calculator (Service NodePort)
