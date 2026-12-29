# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). Sem tags: a versão vem do
`package.json`.

## [1.0.0] - 2018-05-27

### Adicionado
- App Electron na bandeja do sistema (`main.js`), com janela dos códigos de acesso e atalhos no menu.
- Server Node.js (`server/`): Express e socket.io na porta 3001; busca no Gmail os e-mails com o código de acesso
  da VTEX do último dia, a cada 30 segundos, e envia a lista ao client.
- Client React (`react/`, create-react-app com Bootstrap): tabela de código e data, botão de atualizar e cópia do
  código com um clique.
