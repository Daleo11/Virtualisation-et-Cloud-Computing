## Etape 1

```mermaid
flowchart TB
    user["Utilisateur (Internet)"]
    router["routerdefault"]

    subgraph net["Réseau privé"]
        calc["VM-calc (insa-tiny) + IP flottante<br/>conteneur calc-service : 80"]
        sum["VM-sum (insa-tiny)<br/>conteneur sum-service : 50001"]
        sub["VM-sub (insa-tiny)<br/>conteneur sub-service : 50002"]
        mul["VM-mul (insa-tiny)<br/>conteneur mul-service : 50003"]
        div["VM-div (insa-tiny)<br/>conteneur div-service : 50004"]
    end

    user -->|"HTTP 80, SSH 22"| router
    router --> calc
    calc -->|"HTTP 50001"| sum
    calc -->|"HTTP 50002"| sub
    calc -->|"HTTP 50003"| mul
    calc -->|"HTTP 50004"| div
```

5 VM insa-tiny : 5 CPU et 5 Go de RAM au total.

## Etape 2

1. 
- Elle héberge le frontend (calc-service), qui reçoit les requêtes des utilisateurs.
- Elle appelle les services internes.
- Elle sert de proxy SSH pour accéder aux VM privées.

2. 
- Si une VM tombe, les autres services continuent de marcher.
- Chaque service a ses propres ressources.
- On peut augmenter les ressources d'un seul service.
- Les services internes ne sont pas accessibles depuis Internet.

## Etape 3

1. 
- Internet -> calc-service : TCP 80
- calc-service -> sum-service : TCP 50001
- calc-service -> sub-service : TCP 50002
- calc-service -> mul-service : TCP 50003
- calc-service -> div-service : TCP 50004

Il faut aussi SSH (TCP 22) pour administrer les VM et ICMP pour les tests de ping.

2. Chaque port ouvert est une porte d'entrée possible pour une attaque. Moins il y en a, moins on est exposé.

3. Non. Docker Compose lance des conteneurs sur une seule machine. Pour plusieurs VM, il faut un orchestrateur comme Kubernetes ou Docker Swarm.
