# Local

Dependencies to run project locally

- Docker
- Docker compose
- .Net 5.0^
- Angular Cli

In project root folder run following commands

Database

```cmd
cd \InfraStructure\docker\
docker-compose up
```

Backend

```cmd
cd Backend\src\ProEventos.API\
dotnet run
```

Frontend

```cmd
cd Frontend\ProEventos-App\
ng serve
```

# Kubernates

Dependencies to run project in kubernates

- kubectl

```cmd
cd InfraStructure\k8s
kubectl apply -f .
```
