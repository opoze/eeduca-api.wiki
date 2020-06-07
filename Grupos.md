# Grupos

Os endpoints de grupos proveem recursos para Criar, listar, gerar chaves de acesso e postar mensagens nos grupos de usuários. Confira abaixo a relação dos endpoints disponíveis.
***
#### Novo - POST
```
https://eeducaapi.azurewebsites.net/api/Grupos/Novo?Nome=&Descricao=
```
Recebe dois parâmetros por QueryString "Nome" e "Descricao" (opcional) e cadastra o novo grupo na base de dados. O Administrator do grupo será o usuário logado. Será retornado no cabeçalho da requisição o ID do grupo criado. Segue abaixo um exemplo de requisição:
```
https://eeducaapi.azurewebsites.net/api/Grupos/Novo?Nome=Grupo de matemática&Descricao=Grupo de testes de cadastro
```
***
#### Obter - GET
```
https://eeducaapi.azurewebsites.net/api/Grupos/Obter?id=
```
Recebe um parâmetro por QueryString "id" e retorna os dados do grupo indicado. Segue um exemplo de objeto retornado:
```
{
    "Mensagens": [],
    "Id": 5,
    "UsuarioId": 2,
    "Nome": "Grupo de matemática",
    "Descricao": "Grupo de testes de cadastro",
    "DataHoraCriacao": "2020-06-07T15:56:48",
    "Chave": null
}
```
***
#### Listar - GET
```
https://eeducaapi.azurewebsites.net/api/Grupos/Listar
```
Retorna uma lista de objetos contendo todos os grupos onde o usuário é administrador. Os objetos são os mesmos indicados no método "Obter".
***
#### ObterChaveIngresso - GET
```
https://eeducaapi.azurewebsites.net/api/Grupos/ObterChaveIngresso?id=
```
Recebe um parâmetro por QueryString "id" e retorna a chave de ingresso para o grupo indicado. A chave de ingresso será utilizada no futuro para permitir que outros usuários acessem os grupos e possam enviar mensagens nos mesmos.
***
#### ListarMensagens - GET
```
https://eeducaapi.azurewebsites.net/api/Grupos/ListarMensagens?GrupoId=
```
Recebe um parâmetro por QueryString "GrupoId" e retorna uma lista com todas as mensagens do grupo, indicando os usuários que postaram e data/hora de envio. Segue um exemplo de objeto retornado:
```
[
    {
        "Id": 1,
        "UsuarioId": 1,
        "GrupoId": 1,
        "DataHoraCriacao": "2020-05-19T23:07:27",
        "Mensagem": "Olá! Essa é a mensagem 1"
    },
    {
        "Id": 2,
        "UsuarioId": 1,
        "GrupoId": 1,
        "DataHoraCriacao": "2020-05-19T23:07:55",
        "Mensagem": "Olá! Essa é a mensagem 2"
    },
    {
        "Id": 3,
        "UsuarioId": 1,
        "GrupoId": 1,
        "DataHoraCriacao": "2020-05-19T23:08:00",
        "Mensagem": "Olá! Essa é a mensagem 3"
    }
]
```
***
#### PostarMensagem - POST
```
https://eeducaapi.azurewebsites.net/api/Grupos/PostarMensagem?GrupoId=&Mensagem=
```
Recebe dois parâmetros por QueryString "GrupoId" e "Mensagem" e registra a nova mensagem do usuário logado no grupo indicado. Caso a mensagem não seja válida, o erro será retornado junto ao status HTTP. Segue abaixo um exemplo de requisição:
```
https://eeducaapi.azurewebsites.net/api/Grupos/PostarMensagem?GrupoId=5&Mensagem=Olá! Está é a mensagem.
```
***