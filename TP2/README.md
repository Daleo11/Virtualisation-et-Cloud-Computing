## Etape 1

1. Le role d'un réseau privé c'est permettre la communication entre les différents appareils internes sans que ce soit accessible au public. Le routeur externe c'est la frontière entre les deux domaines publiques et privé

2. Parce que les clients n'ont pas tous les mêmes besoins. Chacun choisit seulement ce qu'il lui faut (calcul, réseau, stockage) et paie ce qu'il utilise.

3. Internet -> réseau public -> routeur (routerdefault) -> réseau privé net-discovery -> groupe de sécurité -> VM. Le routeur remplace l'IP flottante par l'IP privée de la VM.

## Etape 2

1. 
- Créer un réseau privé et le connecter au routeur
- Autoriser SSH (port 22) dans le groupe de sécurité
- Créer la VM avec une paire de clés
- Associer une IP flottante à la VM
- Se connecter avec `ssh -i cle.pem ubuntu@IP_FLOTTANTE`

2. 
- IP privée : identifie la VM dans le réseau privé.
- IP flottante : permet de joindre la VM depuis l'extérieur.
- Groupe de sécurité : autorise ou bloque le trafic, ici le port 22.

3. Les IP publiques sont limitées et toutes les VM n'ont pas besoin d'être accessibles depuis Internet. Une VM sans IP publique est aussi moins exposée. Et on peut déplacer une IP flottante d'une VM à une autre.

## Etape 3

1. L'IP publique rend la VM joignable par tout le monde. Le groupe de sécurité limite l'accès aux ports autorisés.

2. Mon ordinateur -> Internet -> IP flottante sur le port 5000 -> routeur (traduit vers l'IP privée) -> réseau privé -> groupe de sécurité (port 5000 autorisé) -> VM -> hello-api. La réponse fait le chemin inverse.

## Etape 4

1. Une image officielle est un système vierge. Un snapshot est une copie de notre VM avec ce qu'on a installé et configuré dessus.

2. On adapte le CPU et la RAM au besoin sans réinstaller la VM. On évite aussi de payer des ressources inutiles.

3. Quand il veut plusieurs VM identiques déjà configurées, ou revenir à un état qui marchait après une panne ou une mise à jour ratée.
