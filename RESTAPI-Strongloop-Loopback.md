# RESTAPI Strongloop Loopback

## Instalação

* Instale o Nodejs
* Instale o Strongloop:
```
npm install -g strongloop
```
* Instale o MongoDB
* Abra um servidor para o MongoDB da aplicação:
````
cd loopback
mongod --dbpath data
````
* Instale as demais dependencias do server:
````
npm install
```
## Rodar o servidor
* Execute o servidor
```
node .
````

* Acesso a interface administrativa
````
slc arc
```

* Acesso a documentação da API
http://127.0.0.1:3000/explorer