# Calculo do Tributo

API que realiza o calculo simulando a operação enviada no body da requisição em estrutura JSON e retornando o resultado.

### `POST` /api/fiscal/v1/simulator/calculate
Realiza o calculo simulando a operação enviada no body da requisição em estrutura JSON e retornando o resultado.
### Parâmetros
| Nome                  | Local  | Tipo            | Descrição                                                                     | Exemplo                  |
| --------------------- | ------ | --------------- | ----------------------------------------------------------------------------- | ------------------------ |
| **`Authorization`\*** | header | string          | Parâmetro usado para autorização das requisições (Basic Auth ou Bearer Token) | `Basic YWRtaW46MTIzNA==` |
| **`tenantId`\***      | header | string          | Parâmetro usado na preparação do ambiente da empresa e filial desejada        | `T1,XCFIS20`             |

(\*) obrigatório

### Requisição

**Exemplos:**
POST http://localhost:8080/rest/api/fiscal/v1/simulator/calculate
```JSON
{
    "cabecalho": {
        "filial":"XIFIS26",
        "codParticipante": "RJ0001",
        "lojaParticipante": "01",
        "tipoParticipante": "C",
        "categoriaParticipante": "R",
        "tipoMovimento": "S",
        "tipoOperacao": "N",
        "data": "19/09/2024",
        "desconto": 0,
        "frete": 0,
        "despesa": 0,
        "seguro": 0
    },
    "itens": [
        {
            "codigo": "RV0000000000000000000000000001",
            "quantidade": 10,
            "valorUnitario": 100.00,
            "valorTotal": 1000.00,
            "cfop": "5101",
            "desconto": 0,
            "frete": 0,
            "despesa": 0,
            "seguro": 0,
            "origemProduto": "0"
        }
    ]
}

```

### Respostas

#### (200) - Ok (calculo efetuado e com resultado)
| Propriedade                                                   | Local | Tipo   | Descrição                                                 |
| --------------------------------------------------------------| ----- | -------| ----------------------------------------------------------|
| **`tributos`**                                                | body  | json   | todos os tributos calculados e totalizados                |
| **`tributos.tributo`**                                        | body  | json   | detalhes do tributo calculado                             |
| **`tributos.tributo.codigo`**                                 | body  | string | código do tributo calculado                               |
| **`tributos.tributo.descricao`**                              | body  | string | descrição do tributo calculado                            |
| **`tributos.tributo.base`**                                   | body  | number | base de calculo do tributo                                |
| **`tributos.tributo.aliquota`**                               | body  | number | alíquota aplicada no tributo                              |
| **`tributos.tributo.valor`**                                  | body  | number | valor do tributo calculado                                |
| **`tributos.tributo.nome`**                                   | body  | string | define se o mesmo é um tributo genérico                   |
| **`tributos_por_item`**                                       | body  | json   | todos os tributos por item                                |
| **`tributos_por_item.numero`**                                | body  | json   | agrupa os tributos calculados no item                     |
| **`tributos_por_item.numero.tributo`**                        | body  | json   | detalhes do tributo calculado por item                    |
| **`tributos_por_item.numero.tributo.cod_regra`**              | body  | string | código da regra do tributo calculado                      |
| **`tributos_por_item.numero.tributo.desc_regra`**             | body  | string | descrição da regra do tributo calculado                   |
| **`tributos_por_item.numero.tributo.base_trib`**              | body  | number | base de calculdo do tributo                               |
| **`tributos_por_item.numero.tributo.aliq_trib`**              | body  | number | alíquota aplicada ao tributo                              |
| **`tributos_por_item.numero.tributo.val_trib`**               | body  | number | valor do tributo calculado                                |
| **`tributos_por_item.numero.tributo.cst`**                    | body  | string | código de situação tributária                             |
| **`tributos_por_item.numero.tributo.valor_tributado`**        | body  | number | valor que irá na coluna tributado do livro fiscal         |
| **`tributos_por_item.numero.tributo.valor_isento`**           | body  | number | valor que irá na coluna insento do livro fiscal           |
| **`tributos_por_item.numero.tributo.valor_outros`**           | body  | number | valor que irá na coluna outros do livro fiscal            |
| **`tributos_por_item.numero.tributo.valor_nao_tribut`**       | body  | number | valor que irá na coluna não tributado do livro fiscal     |
| **`tributos_por_item.numero.tributo.valor_diferido`**         | body  | number | valor que foi diferido                                    |
| **`tributos_por_item.numero.tributo.valor_majorado`**         | body  | number | valor que foi majorado                                    |
| **`lancamentos_por_item`**                                    | body  | json   | todos os lançamentos fiscais por item                     |
| **`lancamentos_por_item.numero`**                             | body  | json   | lançamentos fiscais do item                               |
| **`lancamentos_por_item.ajustes`**                            | body  | array  | lista de ajustes do item                                  |
| **`lancamentos_por_item.ajustes.ajuste`**                     | body  | json   | detalhes do código de ajuste do item                      |
| **`lancamentos_por_item.ajustes.ajuste.item`**                | body  | string | numero do item do ao qual o ajuste pertence               |
| **`lancamentos_por_item.ajustes.ajuste.sequencia`**           | body  | string | ordem de apresentação do código de lançamento             |
| **`lancamentos_por_item.ajustes.ajuste.codigo`**              | body  | string | código do ajuste                                          |
| **`lancamentos_por_item.ajustes.ajuste.base_calculo`**        | body  | number | base de calculo do código de ajuste                       |
| **`lancamentos_por_item.ajustes.ajuste.aliquota`**            | body  | number | aliquota utilizada no código de ajuste                    |
| **`lancamentos_por_item.ajustes.ajuste.valor`**               | body  | number | valor do código de ajuste                                 |
| **`lancamentos_por_item.ajustes.ajuste.sistema`**             | body  | string | define se foi calculado pelo sistema                      |
| **`lancamentos_por_item.ajustes.ajuste.outros_valores`**      | body  | number | outros valores do código de ajuste                        |
| **`lancamentos_por_item.ajustes.ajuste.observacao`**          | body  | string | informações extra do código de lançamento                 |
| **`lancamentos_por_item.ajustes.ajuste.cod_regra`**           | body  | string | código da regra tributária vinculada ao ajuste            |
| **`lancamentos_por_item.declaratorios`**                      | body  | array  | lista de valores declaratórios dos itens                  |
| **`lancamentos_por_item.declaratorios.val_decl`**             | body  | json   | detalhes dos valores declaratórios                        |
| **`lancamentos_por_item.declaratorios.val_decl.item`**        | body  | string | numero do item ao qual o valor declaratório pertence      |
| **`lancamentos_por_item.declaratorios.val_decl.sequencia`**   | body  | string | ordem de apresentação do valor declaratório               |
| **`lancamentos_por_item.declaratorios.val_decl.codigo`**      | body  | string | código valor declaratório                                 |
| **`lancamentos_por_item.declaratorios.val_decl.base_calculo`**| body  | number | base de calculo do valor declaratório                     |
| **`lancamentos_por_item.declaratorios.val_decl.aliquota`**    | body  | number | aliquota utilizada no valor declaratório                  |
| **`lancamentos_por_item.declaratorios.val_decl.valor`**       | body  | number | valor calculado do valor declaratório                     |
| **`lancamentos_por_item.declaratorios.val_decl.sistema`**     | body  | string | define se foi calculado pelo sistema                      |
| **`lancamentos_por_item.declaratorios.val_decl.observacao`**  | body  | string | informações extra do valor declaratório                   |
| **`lancamentos_por_item.declaratorios.val_decl.cod_regra`**   | body  | string | código da regra tributária vinculada ao valor declaratório|

```JSON
{
    "tributos": {
        "ICM001": {
            "codigo": "ICM001",
            "descricao": "ICMS PARA TESTE",
            "base": 1000,
            "aliquota": 18,
            "valor": 180,
            "nome": "TG"
        }
	},
    "tributos_por_item": {
        "1": {
            "ICM001": {
                "cod_regra": "ICM001",
                "desc_regra": "ICMS PARA TESTE",
                "base_trib": 1000,
                "aliq_trib": 18,
                "val_trib": 180,
                "cst": "00",
                "valor_tributado": 180,
                "valor_isento": 0,
                "valor_outros": 0,
                "valor_nao_tribut": 0,
                "valor_diferido": 0,
                "valor_majorado": 0
            }
        }
	},
    "lancamentos_por_item": {
        "1": {
            "ajustes": [
                {
                    "item": "01",
                    "sequencia": "002",
                    "codigo": "RJ10080000",
                    "base_calculo": 1000,
                    "aliquota": 18,
                    "valor": 1000,
                    "sistema": "1",
                    "outros_valores": 0,
                    "observacao": "",
                    "cod_regra": "ICM001"
                }
			],
            "declaratorios": [
                {
                    "item": "01",
                    "sequencia": "001",
                    "codigo": "RJ000008",
                    "base_calculo": 1000,
                    "aliquota": 18,
                    "valor": 180,
                    "sistema": "1",
                    "outros_valores": 0,
                    "observacao": "Valor compensado em função de depósito de outras receitas destinadas ao FEEF",
                    "cod_regra": "ICM001"
                }
            ]
        }
    }
}

```

#### (200) - Ok (calculo efetuado e sem resultado)
| Propriedade                                                   | Local | Tipo   | Descrição                                                 |
| --------------------------------------------------------------| ----- | -------| ----------------------------------------------------------|
| **`tributos`**                                                | body  | json   | vazio quando não há tributos calculados                   |
| **`tributos_por_item`**                                       | body  | json   | detalhes dos tributos                                     |
| **`tributos_por_item.numero`**                                | body  | json   | detalhes do retorno do item                               |
| **`tributos_por_item.numero.aviso`**                          | body  | string | mensagem de aviso referente ao calculo de tributos        |
| **`lancamentos_por_item.numero`**                             | body  | string | detalhes dos lançamentos                                  |
| **`lancamentos_por_item.numero.aviso`**                       | body  | string | mensagem de aviso referente ao calculo de tributos        |

```JSON
{
    "tributos": {},
    "tributos_por_item": {
        "1": {
            "Aviso": "Não há tributos calculados pelo configurador de tributos"
        }
    },
    "lancamentos_por_item": {
        "1": {
            "Aviso": "Não houve lançamentos."
        }
    }
}
```

#### (400) - Badrequest (body vazio)
| Propriedade                                                   | Local | Tipo   | Descrição                                                 |
| --------------------------------------------------------------| ----- | -------| ----------------------------------------------------------|
| **`errorCode`**                                               | body  | number | status do retorno                                         |
| **`errorMessage`**                                            | body  | string | mensagem do erro                                          |

```JSON
{
    "errorCode": 400,
    "errorMessage": "Erro: Body da requisição vazio."
}
```

#### (400) - Badrequest (estrutura json)
| Propriedade                                                   | Local | Tipo   | Descrição                                                 |
| --------------------------------------------------------------| ----- | -------| ----------------------------------------------------------|
| **`errorCode`**                                               | body  | number | status do retorno                                         |
| **`errorMessage`**                                            | body  | string | mensagem do erro                                          |

```JSON
{
    "errorCode": 400,
    "errorMessage": "Estrutura de body da requisição deve ser em formato json. Erro: Json Error: <string json incorreta>"
}
```

#### (500) - Internal Server Error (error.log)
| Propriedade                                                   | Local | Tipo   | Descrição                                                 |
| --------------------------------------------------------------| ----- | -------| ----------------------------------------------------------|
| **`errorCode`**                                               | body  | number | status do retorno                                         |
| **`errorMessage`**                                            | body  | string | mensagem do erro                                          |

```JSON
{
    "errorCode": 500,
    "errorMessage": "variable is not array - Type [U]"
}
