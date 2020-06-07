# Autenticação

## Como funciona?

A autenticação de usuários à API é feita utilizando JSON web tokens, ou JWT, que é um modelo padronizado para troca de mensagens seguras entre partes. Você pode ver mais detalhes sobre o funcionamento dos tokens JWT [clicando aqui](https://jwt.io/).

## Validade
Ao realizar o login, o token dispensado pelo servidor tem validade de 60 minutos, tendo de ser renovado após este tempo chamando o endpoint de geração novamente.