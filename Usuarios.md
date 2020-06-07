# Usuários

Os endpoints de usuários proveem recursos para registrar, autenticar e validar tokens JWT dos usuários. Confira abaixo a relação dos endpoints disponíveis.
***
#### Login - POST
```
https://eeducaapi.azurewebsites.net/api/Usuarios/Login
```
Recebe um objeto Json com os dados de login do usuário e, se estes forem válido, devolve o token JWT com validade de 60 minutos. Segue abaixo um exemplo do objeto:
```
{
  "Email": "<SEU_ENDERECO_DE_EMAIL>",
  "Senha": "<SUA_SENHA>"
}
```
***
#### ValidarToken - GET
```
https://eeducaapi.azurewebsites.net/api/Usuarios/ValidarToken?token=&email=
```
Recebe dois parâmetros por QueryString "token" e "email" e indica se o token para aquele e-mail ainda é válido.
***
#### Registrar - POST
```
https://eeducaapi.azurewebsites.net/api/Usuarios/Registrar
```
Recebe um objeto Json com os dados do novo usuário e retorna um status HTTP indicando o sucesso na criação do usuário. Em caso de erro, o motivo será retornado junto ao status HTTP. Segue abaixo um exemplo do objeto:
```
{
  "Email": "<SEU_ENDERECO_DE_EMAIL>",
  "Senha": "<SUA_SENHA>",
  "Nome": "<SEU_NOME>"
}
```
***