# ymi/VTEX Auth code

Aplicativo desenvolvido para facilitar o login da vtex/ymi

Desenvolvido em javascript usando electron, nodejs & react.

O app fica na bandeja do sistema (Electron). O server busca no Gmail os e-mails com o código de acesso da VTEX do
último dia, a cada 30 segundos, e manda os códigos pelo socket.io para o client React, que lista código e data e
copia o código com um clique.

## Recap (2018)

- **27/05/2018:** único commit ("aplha"), com as três partes: o app Electron (`main.js`), o server Node.js
  (`server/`) e o client React (`react/`, criado com create-react-app).

**Estado:** parado, sem commits desde 27/05/2018. Histórico em [`CHANGELOG.md`](CHANGELOG.md).

## Req:
* [nodejs](https://nodejs.org/) > 8
* [electron](https://electronjs.org/) > 2


## Install
```ssh
$ npm install
$ cd react && npm install && cd ..
$ cd server && npm install && cd ..
```

## dev/start
```ssh
$ npm start
$ cd react && npm start
$ cd server && npm start
```

O `npm start` do server usa `nodemon`, que não está nas dependências do `server/package.json`. Sem ele, rode
`npm run server` na raiz (`node ./server`). O client React conecta no server em `localhost:3001`.


### nodejs-server
Server websocks, conecta no gmail e envia os dados para o client/react

### react-client
Client que conecta no server websockets e monta a interface
Build:
```ssh
$ cd react && npm run build
```

### App Electron
Empacotar com `npm run pack` (pasta) ou `npm run dist` (instalador). Os dois chamam o `electron-builder`, que não está
nas dependências do `package.json`.
