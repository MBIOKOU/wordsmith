# Ce fichier explique à Docker comment construire l'image de l'application dispatcher.

# Partie compilation
## Pour dire quelle image utilisée
FROM golang:alpine AS builder   

#Pour dire quel fichier copier et où le copier
COPY dispatcher.go .

# Pour dire quelle commande exécuter pour construire l'application
RUN go build dispatcher.go

# Partie exécution 
FROM alpine

COPY --from=builder /go/dispatcher .
COPY static static

# Pour dire quelle commande exécuter quand le conteneur démarre
CMD ["./dispatcher"]


# Pour construire l'image  :  docker build -t wordsmith-web ./web  : construit l'image qui se trouve dans le dossier web et donne lui le nom wordsmith-web
# Pour vérifier que l'image a été construite : docker images
# Pour lancer le conteneur : docker run -p 8080:8080 wordsmith-web  : lance le conteneur et fait le lien entre le port 8080 du conteneur et le port 8080 de la machine hôte


# Optimiser la taille des images dockers : après avoir compilé une image, on a plus besoin de compilateur pour le lancer alors plutot 
                                         # que de garder des éléments inutils dans le conteneur, on utilise le multi-stage build 
                                         # qui permet d'utiliser plusieurs étapes dans un Dockerfile 

# Afin d'optimiser le temps d'exécution, on peut optimiser le code de chaque conteneur dans chaque dockerfile 

# Afin de lancer tous les conteneurs (tous les services) de l'appli wordsmith en même temps,
                               # on crée un docker compose dans lequel on les déclare

# Une fois le projet lancé et les conteneurs, quand le dev modifie en local 
                 # un dossier (ou un conteneur), pour ne pas être obligé de tout recompiler
                 # on partage le dossier du service avec le conteneur et pour ça 
                 # on définie le champs volumes dans le service depuis le fichier dockercompose 


# Si on décide d'avoir le projet wordsmith en plusieurs versions (test et propre), plutot que de dupliquer le projet 
                # on peut tout simplement le lancer avec plusieurs noms (deployer plusieurs instances du même projet) : docker compose -p wordsmith1 up -d



# Github Actions : est un outil qui permet d'exécuter automatiquement des tâches lorsqu'un événement se produit dans un dépôt GitHub.
               # Dans un outil on peut créer des jobs qui doivent s'excuter 
               # chaque fois qu'on push un changement sur github. Pour ne pas 
               # répéter les mêmes jobs pour tous les conteneurs, on crée une Matrix qui est 
               # un seul job appelé par tous les conteneurs


# Kubernetes est un outil qui permet d'orchestrer des conteneurs (organiser, démarrer, surveiller et gérer les conteneurs automatiquement.)
                             # Il fait fonctionner les appli sur un ensemble de machines appelé cluster
                             # Minikube permet de créer un cluster sur localement sur l'ordi, ce qui fait de l'ordi
                             # un petit server et donc un noeud du cluster 
                             # Un Pod est la plus petite unité de déploiement de Kubernetes contenant un conteneur 
                             # Le deployment permet de demander à Kubernetes de créer et de maintenir un certain nombre de Pods.
                             # On peut donc avoir deux Pods WEB, et si un tombe en panne, kubernetes peut créer un autre 

                             # Un Service permet d'accéder à un ensemble de Pods de manière stable.


        
# Pour gérer des conteneurs avec Kubernetes, je dois 
    # Démarrer le cluster : minikube start --driver=docker
    # Vérifier qu'il fonctionne : kubectl get nodes

    # Créer l'espace (ou encore le dossier)   : kubectl create namespace wordsmith  --dry-run=client -o yaml > namespace.yaml
    # Créer les prods du conteneur avec deployment : kubectl create deployment web(nom_deploiement) -n wordsmith(dans le namespace wordsmith) --image=jpetazzo/wordsmith-web:latest(l'image docker) --dry-run=client -o yaml > web-deployment.yaml(nom du fichier yaml)
    # kubectl apply -f .
    # Vérifier qu'ils sont bien créé : kubectl get deployments -n wordsmith
    # créer le service : kubectl expose deployment web -n wordsmith --port 80  --dry-run=client -o yaml > web-service.yaml
    # Faire la même chose pour chaque conteneur 
    # kubectl apply -f .
    # Pour vérifier que les pods sont bien présent : kubectl get pods -A
    # Pour vérifier que l'appli fonction :  minikube service web -n wordsmith
    
    
    
    #- Namespace : organise notre application.
    # - Deployment : demande à Kubernetes de maintenir les Pods.
    # - Pod : exécute le conteneur.
    # - Service : permet de communiquer avec les Pods de façon stable.
