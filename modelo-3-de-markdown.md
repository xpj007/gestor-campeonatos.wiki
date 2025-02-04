-   [GET /api/fiscal/v1/simulator/invoice-participants](https://code.engpro.totvs.com.br/totvs-fiscal/cfgtrib-simulador-calculo/wiki/%2Finvoice-participants#get-api-fiscal-v1-simulator-invoice-participants)
-   [GET /api/fiscal/v1/simulator/invoice-participants/{id}](https://code.engpro.totvs.com.br/totvs-fiscal/cfgtrib-simulador-calculo/wiki/%2Finvoice-participants#get-api-fiscal-v1-simulator-invoice-participants-id) 
---
 
## `GET` /api/fiscal/v1/simulator/invoice-participants
 
Realiza a consulta dos participantes de acordo com a movimentação dos documentos fiscais e com o período setado nos parâmetros da requisição.
 
### Parâmetros
 
| Nome                  | Local  | Tipo              | Descrição                                                                     | Exemplo                  |
| --------------------- | ------ | ---------------   | ----------------------------------------------------------------------------- | ------------------------ |
| **`Authorization`\*** | header | string            | Parâmetro usado para autorização das requisições (Basic Auth ou Bearer Token) | `Basic YWRtaW46MTIzNA==` |
| **`tenantId`\***      | header | string            | Parâmetro usado na preparação do ambiente da empresa e filial desejada        | `T1,D MG 01`             |
| **`filial`\***        | query  | string             | Código da filial para filtrar os participantes dos documentos fiscais.        | `D MG 01`  |
| **`tipomovimento`\*** | query  | string             | Tipo de movimento da nota fiscal (E= entrada,S=saida).                        | `E`|
| **`periodoinicio`\*** | query  | string(aaaa-mm-dd) | Data inicial do movimento                                                     | `2025-01-01`|
| **`periodofim`\***    | query  | string(aaaa-mm-dd) | Data Final do movimento                                                       | `2025-01-31`|
| `serie       `        | query  | string            | Identificador da series de documentos fiscais para filtrar os participantes   | `1`      |
| `page`                | query  | integer($int32)   | Página a ser consultada                                                       | `1`      |
| `pageSize`            | query  | integer($int32)   | Quantidade de registros por página                                            | `10`   
| `filter`              | query  | string            | Filtra Serie de Nota na Lista                                                 | `FCTE01`
 
(\*) obrigatório

### Requisição
 
**Exemplo 1:** `GET http://localhost:8080/rest/api/fiscal/v1/simulator/invoice-participants/?page=1&pageSize=10&filial=D%20MG%2001&tipomovimento=S&periodoinicio=2024-01-01&periodofim=2025-12-31`

**Exemplo 2:** `GET http://localhost:8080/rest/api/fiscal/v1/simulator/invoice-participants/?page=1&pageSize=10&filial=D%20MG%2001&tipomovimento=S&periodoinicio=2024-01-01&periodofim=2025-12-31&serie=1`

**Exemplo 3:** `GET http://localhost:8080/rest/api/fiscal/v1/simulator/invoice-participants/?page=1&pageSize=10&filial=D%20MG%2001&tipomovimento=S&periodoinicio=2024-01-01&periodofim=2025-12-31&filter=EST001`

### Respostas
 
 
#### (200) - Consulta realizada com sucesso
 
| Propriedade                                    | Local | Tipo                            | Descrição                                         |
| ---------------------------------------------- | ----- | ------------------------------- | ------------------------------------------------- |                              
| **`items`\***                                  | body  | object[]                        | Lista os participantes de acordo com o range das notas fiscais                |
| **`items.participant`\***                      | body  | string                          | Codigo do participante                        |
| **`items.store`\***                            | body  | string                          | Loja do participante                          |
| **`items.companyname`\***                      | body  | string                          | Razão Social do Participante                      |
| **`hasNext`\***                                | body  | string                          | Possui mais registros?                            | 
| **`nextPageHref`\***                           | body  | string(url)                     | URL de referência para a próxima página           |

(\*) obrigatório

**Exemplo 1:**

```
{
    "items": [
        {
            "participant": "000001",
            "store": "01",
            "companyname": "CLIENTE PADRAO"
        },
        {
            "participant": "000002",
            "store": "01",
            "companyname": "CLIENTE ANDREA"
        },
        {
            "participant": "000033",
            "store": "01",
            "companyname": "CLIENTE ACD2023"
        },
        {
            "participant": "000094",
            "store": "01",
            "companyname": "SIGALOC 94"
        },
        {
            "participant": "000095",
            "store": "01",
            "companyname": "CLIENTE ESTRUT, LJ, FORMAS E ESCORAMENTO"
        },
        {
            "participant": "001LOC",
            "store": "01",
            "companyname": "SIGALOC 01"
        },
        {
            "participant": "057WCT",
            "store": "01",
            "companyname": "CASO DE TESTE 103WEB CT057"
        },
        {
            "participant": "947001",
            "store": "01",
            "companyname": "947001"
        },
        {
            "participant": "AGR004",
            "store": "01",
            "companyname": "CLIENTE EMPRESA"
        },
        {
            "participant": "CCOM01",
            "store": "01",
            "companyname": "CLIENTE COMPRAS CCOM01"
        }
    ],
    "hasNext": true,
    "nextPageHref": "/api/fiscal/v1/simulator/invoice-participants?page=2&pageSize=10"
}
```

**Exemplo 2:**

```
{
    "items": [
        {
            "participant": "000001",
            "store": "01",
            "companyname": "CLIENTE PADRAO"
        },
        {
            "participant": "000094",
            "store": "01",
            "companyname": "SIGALOC 94"
        },
        {
            "participant": "000095",
            "store": "01",
            "companyname": "CLIENTE ESTRUT, LJ, FORMAS E ESCORAMENTO"
        },
        {
            "participant": "001LOC",
            "store": "01",
            "companyname": "SIGALOC 01"
        },
        {
            "participant": "CDSOCL",
            "store": "00",
            "companyname": "COD CLIENTE SEM FORNECEDOR"
        },
        {
            "participant": "EST001",
            "store": "01",
            "companyname": "CLIENTE TRANSFERENCIA"
        },
        {
            "participant": "EST002",
            "store": "01",
            "companyname": "CLIENTE ESTOQUE"
        },
        {
            "participant": "SPF500",
            "store": "01",
            "companyname": "CLIENTE PJ BL F500"
        }
    ],
    "hasNext": false,
    "nextPageHref": ""
}
```

**Exemplo 3:**

```
{
    "items": [
        {
            "participant": "EST001",
            "store": "01",
            "companyname": "CLIENTE TRANSFERENCIA"
        }
    ],
    "hasNext": false,
    "nextPageHref": ""
}

```
#### (400) - Falha na requisição

| Propriedade             | Local | Tipo            | Descrição                                                         |
| ----------------------- | ----- | --------------- | ----------------------------------------------------------------- |
| **`code`\***            | body  | integer($Int32) | Código identificador do erro                                      |
| **`detailedMessage`\*** | body  | number(double)  | Mensagem técnica e mais detalhada do erro                         |
| **`message`\***         | body  | string          | Literal no idioma da requisição descrevendo o erro para o usuário |
 
(\*) obrigatório

```
{
     "code": 400,
     "detailedMessage": "",
     "message": "Parâmetros da consulta não atendidos."
}
```

#### (500) - Falha interna no servidor
 
| Propriedade             | Local | Tipo            | Descrição                                                         |
| ----------------------- | ----- | --------------- | ----------------------------------------------------------------- |
| **`code`\***            | body  | integer($Int32) | Código identificador do erro                                      |
| **`detailedMessage`\*** | body  | number(double)  | Mensagem técnica e mais detalhada do erro                         |
| **`message`\***         | body  | string          | Literal no idioma da requisição descrevendo o erro para o usuário |
 
(\*) obrigatório

**Exemplo:**
 
```
{
     "code": 500,
     "detailedMessage": "",
     "message": "Internal Server Error"
}
```
---
## `GET` /api/fiscal/v1/simulator/invoice-participants/{id}
 
Realiza a Consulta de um unico ID de participante de acordo com os parâmetros de requisição.
 
### Parâmetros
 
| Nome                  | Local  | Tipo   | Descrição                                                                     | Exemplo                  |
| --------------------- | ------ | ------ | ----------------------------------------------------------------------------- | ------------------------ |
| **`Authorization`\*** | header | string | Parâmetro usado para autorização das requisições (Basic Auth ou Bearer Token) | `Basic YWRtaW46MTIzNA==` |
| **`tenantId`\***      | header | string | Parâmetro usado na preparação do ambiente da empresa e filial desejada        | `T1,XIFIS26`      |
| **`id`\***            | path   | string | Serie do Documento Fiscal                                                     | `001`       |
| **`filial`\***        | query | string             | Código da filial para filtrar as séries dos documentos fiscais.    | `D MG 01`   |
| **`tipomovimento`\*** | query | string             | Tipo de movimento da nota fiscal (E= entrada,S=saida).             | `E`         |
| **`periodoinicio`\*** | query | string(aaaa-mm-dd) | Data inicial do movimento                                          | `2025-01-01`|
| **`periodofim`\***    | query | string(aaaa-mm-dd) | Data Final do movimento                                            | `2025-01-31`|
| `serie`               | query  | string  | Filtra Serie de Nota na Lista                                                | `1`         |

(\*) obrigatório

### Requisição
 
**Exemplo:** `http://localhost:8080/rest/api/fiscal/v1/simulator/invoice-participants/EST001?page=1&pageSize=10&filial=D%20MG%2001&tipomovimento=S&periodoinicio=2024-01-01&periodofim=2025-12-31`

### Respostas
 
#### (200) - Consulta realizada com sucesso
 
| Propriedade                              | Local | Tipo                            | Descrição                                         |
| ---------------------------------------- | ----- | ------------------------------- | ------------------------------------------------- |
| **`participant`\***                      | body  | string                          | Codigo do participante                            |
| **`store`\***                            | body  | string                          | Loja do participante                              |
| **`companyname`\***                      | body  | string                          | Razão Social do Participante                      |

(\*) obrigatório

**Exemplo:**

```
{
    "participant": "EST001",
    "store": "01",
    "companyname": "CLIENTE TRANSFERENCIA"
}
```

#### (400) - Falha na requisição

| Propriedade             | Local | Tipo            | Descrição                                                         |
| ----------------------- | ----- | --------------- | ----------------------------------------------------------------- |
| **`code`\***            | body  | integer($Int32) | Código identificador do erro                                      |
| **`detailedMessage`\*** | body  | number(double)  | Mensagem técnica e mais detalhada do erro                         |
| **`message`\***         | body  | string          | Literal no idioma da requisição descrevendo o erro para o usuário |
 
(\*) obrigatório

```
{
     "code": 400,
     "detailedMessage": "",
     "message": "O participante não foi encontrado."
}
```

#### (500) - Falha interna no servidor
 
| Propriedade             | Local | Tipo            | Descrição                                                         |
| ----------------------- | ----- | --------------- | ----------------------------------------------------------------- |
| **`code`\***            | body  | integer($Int32) | Código identificador do erro                                      |
| **`detailedMessage`\*** | body  | number(double)  | Mensagem técnica e mais detalhada do erro                         |
| **`message`\***         | body  | string          | Literal no idioma da requisição descrevendo o erro para o usuário |
 
(\*) obrigatório

**Exemplo:**
 
```
{
     "code": 500,
     "detailedMessage": "",
     "message": "Internal Server Error"
}
```
---