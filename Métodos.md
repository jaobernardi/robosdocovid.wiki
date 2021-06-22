> Scope - https://api.robocovid.app/

## Respostas
Toda requisição à API retornará um objeto JSON com o seguinte formato:
```js
{
    "status": 200, // Status HTTP
    "message": "OK", // Descrição do erro, se houver.
    "error": false, // Retornará true quando houver erro
    //Se houverem outras informações, elas serão adicionadas ao objeto.
}
```

## Requisitar informações de uma localidade
### Método
> `POST /places/query/`
### Argumentos
> * `code` - **String** - Código IBGE (null para referenciar todo o território nacional) - Obrigatório
> * `timestamp` - **Timestamp** - Unix Timestamp dos dados. - Facultativo.
### Respostas
> * `404 Not Found` Quando não houver nenhuma localidade com este código.
> * `405 Method Not Allowed` Quando a requisição não for com o método `POST`
> * `422 Unprocessable Entity` Quando qualquer argumento obrigatório estiver faltando ou não estiver em formato json ou form.
> * `200 OK`
```js
{
    "status": 200,
    "message": "OK",
    "error": false,
    "query": {
        "name": "Nome do local",
        "type": "Município, Estado, Distrito, ...",
        "state": "Retornará null se o tipo não for município.",
        "timestamp": "Timestamp Unix dos dados",
        "source": "Fonte dos dados.",
        "geojson": "Retornará um link com o geojson desta região."
        "data": {...} // Essa seção conterá os dados. Nem todas as regiões ofertam a mesma riqueza de informações,
    }                 // portanto os parâmetros nem sempre serão os mesmos.
}
```

## Inserir dados no banco de dados
### Método
> `POST /places/insert`
### Argumentos
> * `code` - **String** - Código IBGE (null para referenciar todo o território nacional). - Obrigatório.
> * `parameter` - **String** - Nome do parâmetro. - Obrigatório.
> * `data` - **Object** - Novos dados a serem incluidos. - Obrigatório.
> * `source` - **String** - A fonte dos dados. - Obrigatório
> * `timestamp` - **Timestamp** - Unix Timestamp dos dados. - Obrigatório.
> * `token` - **String** - Token com permissões de alterar a database. (database.insert) - Obrigatório.
### Respostas
> * `403 Not Authorized` Quando o token não tiver as permissões necessárias.
> * `404 Not Found` Quando não houver nenhuma localidade com este código.
> * `405 Method Not Allowed` Quando a requisição não for com o método `POST`.
> * `422 Unprocessable Entity` Quando qualquer argumento obrigatório estiver faltando ou não estiver em formato json ou form.
> * `200 OK`
```js
{
    "status": 200,
    "message": "OK",
    "error": false,
    "place": { // Os dados inseridos serão retornados na resposta.
        "name": "Nome do local.",
        "type": "Município, Estado, Distrito, ...",
        "state": "Retornará null se o tipo não for município.",
        "timestamp": "Timestamp Unix dos dados.",
        "source": "Fonte dos dados.",
        "geojson": "Retornará um link com o geojson desta região."
        "data": {...}
    }
}
```

## Alterar informações de uma localidade
### Método
> `POST /places/edit/`
### Argumentos
> * `code` - **String** - Código IBGE (null para referenciar todo o território nacional). - Obrigatório.
> * `parameter` - **String** - Nome do parâmetro. - Obrigatório.
> * `data` - **Object** - Novos dados a serem incluidos. - Obrigatório.
> * `timestamp` - **Timestamp** - Unix Timestamp dos dados. - Facultativo.
> * `token` - **String** - Token com permissões de alterar a database. (database.edit) - Obrigatório.
### Respostas
> * `403 Not Authorized` Quando o token não tiver as permissões necessárias.
> * `404 Not Found` Quando não houver nenhuma localidade com este código.
> * `405 Method Not Allowed` Quando a requisição não for com o método `POST`.
> * `422 Unprocessable Entity` Quando qualquer argumento obrigatório estiver faltando ou não estiver em formato json ou form.
> * `200 OK`
```js
{
    "status": 200,
    "message": "OK",
    "error": false,
    "place": { // Os novos dados desta região
        "name": "Nome do local.",
        "type": "Município, Estado, Distrito, ...",
        "state": "Retornará null se o tipo não for município.",
        "timestamp": "Timestamp Unix dos dados.",
        "source": "Fonte dos dados.",
        "geojson": "Retornará um link com o geojson desta região."
        "data": {...}
    }
}
```

## Requisitar as fontes
### Método
> `GET /places/sources/`
### Argumentos
> * Não há argumentos
### Respostas
> * `405 Method Not Allowed` Quando a requisição não for com o método `GET`.
> * `200 OK`
```js
{
    "status": 200,
    "message": "OK",
    "error": false,
    "sources": {
        "código ibge": [/* Fontes */]
    }
}
```

## Requisitar o status do worker
### Método
> `GET /worker/status/`
### Argumentos
> * Não há argumentos
### Respostas
> * `405 Method Not Allowed` Quando a requisição não for com o método `GET`.
> * `200 OK`
```js
{
    "status": 200,
    "message": "OK",
    "error": false,
    "workers": [
        {"id": 0, "status": "IDLE"},
        {"id": 1, "status": "STOPPED"},
        {"id": 2, "status": "INDEXING DATA"},
        {"id": 3, "status": "RETRIEVING DATA"},
        {...}
    ]
}
```

## Gerar token
### Método
> `POST /auth/connect`
### Argumentos
> * `agent` - **String** - Nome do agente - Obrigatório
> * `code` - **String** - Código 2FA  - Obrigatório
### Respostas
> * `403 Not Authorized` Quando a autenticação falhar.
> * `405 Method Not Allowed` Quando a requisição não for com o método `POST`.
> * `422 Unprocessable Entity` Quando qualquer argumento obrigatório estiver faltando ou não estiver em formato json ou form.
> * `200 OK`
```js
{
    "status": 200
    "message": "OK",
    "error": false,
    "token": "***" // O token será assinado com a chave privada do servidor.
}
```
## Requisitar a chave pública do servidor
### Método
> `GET /auth/public_key`
### Argumentos
> * Não há argumentos
### Respostas
> * `405 Method Not Allowed` Quando a requisição não for com o método `GET`
> * `200 OK`
```js
{
    "status": 200,
    "message": "OK",
    "error": false,
    "public_key": "***"
}
```
