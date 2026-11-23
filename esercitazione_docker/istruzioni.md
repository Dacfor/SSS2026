### Caricamento del container docker
Per costruire il docker container:

'docker build -t frontend .'

Replicare il passaggio per il docker file del backend

###  Running del container docker

Per poter runnare il docker container:

'docker run -d -p 4200:80 --name frontend-app frontend'

Questo permette di poter avviare il docker sulla porta 80 con il docker sulla 4200

Per il backend, inserire questo comando:

'docker run -d -p 8000:8000 --name backend-app backend'

Qusto comando permette di avviare il docker del backend sulla porta 8000

###Utilizzo dell'interfaccia
Per poter utilizzare l'interfaccia di Fastapi, bisogna connettersi a:

- 'http://localhost:4200' per accedere all'interfaccia del frontend
- 'http://localhost:8000/docs' per accedere all'interfaccia del backend 
