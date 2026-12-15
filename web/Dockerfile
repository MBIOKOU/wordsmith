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
