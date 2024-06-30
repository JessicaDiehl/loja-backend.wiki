## Carrinho 
O carrinho de produtos representa a compra em andamento realizada pelo usuário. Sua estrutura está definida no pacote `model`, com atributos como Id, UserId, ValorTotal e InfosProduto, que, por sua vez, possui ProdutoId e QuantidadeDeProduto.
```go
package model

type Carrinho struct {
	Id           string
	UserId       string
	ValorTotal   float64
	InfosProduto []InfosProduto
}

type InfosProduto struct {
	ProdutoId           string
	QuantidadeDeProduto int
}
```

### Funcionalidades

### Busca de Carrinho por Id

**Endpoint:**
```
GET /carrinhos/{id}
```

**Parâmetros:**
- `id` (string): Id do carrinho a ser buscado

**Retorno:**
- Um carrinho (`model.Carrinho`) que corresponde ao Id buscado

### Registra um novo carrinho

**Endpoint:**
```
POST /carrinhos
```

**Parâmetros:**
- model.Carrinho: Estrutura do novo carrinho a ser registrado.

**Retorno:**
- O novo carrinho criado

### Atualiza carrinho

**Endpoint:**
```
PUT /carrinhos/{id}
```

**Parâmetros:**
- model.Carrinho: Estrutura do carrinho com informações atualizadas.

**Retorno:**
- Um erro (`error`) caso o carrinho não seja encontrado, ou o carrinho atualizado caso a atualização seja bem-sucedida.

### Remove Carrinhos

**Endpoint:**
```
DELETE /carrinhos/{id}
```

**Parâmetros:**
- `id` (string): Identificador único do carrinho a ser removido.

**Retorno:**
- Um erro (`error`) caso o carrinho não seja encontrado, ou `nil` se a remoção for bem-sucedida.

## Produtos

A estrutura do produto, definida no pacote `model`, representa os detalhes de um produto disponível no catálogo. Possui atributos como ID, nome, descrição, categoria, valor, quantidade e imagem.
```go
package model

type Produto struct {
    Id         string  `json:"id"`          // Identificador único do produto
    Nome       string  `json:"nome"`        // Nome do produto
    Descricao  string  `json:"descricao"`   // Descrição do produto
    Categoria  string  `json:"categoria"`   // Categoria à qual o produto pertence
    Valor      float64 `json:"valor"`       // Valor (preço) do produto
    Quantidade int     `json:"quantidade"`  // Quantidade disponível em estoque
    Imagem     string  `json:"imagem"`      // URL da imagem do produto
}
```

## Usuarios (login, cadastro) 

Os usuários da aplicação se baseiam no seguinte modelo:

```go
package model

type Usuario struct {
	Id    string
	Nome  string
	Email string
	Senha string
}
```

### Criação de usuário

**Endpoint:**
```
POST /usuarios
```

**Parâmetros:**
- model.Usuario: Estrutura do novo usuario a ser registrado.

**Retorno:**
- Erro, caso não seja possível gerar uma hash a partir da senha


### Login de Usuário
**Endpoint:**
```
POST /login
```

**Parâmetros:**
- Credenciais a serem utilizadas no login

```go
var credenciais struct {
        Email string `json:"email"`
        Senha string `json:"senha"`
    }
```

**Retorno:**
- Erro, caso as credenciais estiverem incorretas

## Lista de desejos 


### Estrutura
A estrutura do item da lista de desejos é definida no pacote 'model' e inclui atributos como ID, Name (nome do produto desejado) e Price (preço do produto).

```go
package model

type ListaDeDesejos struct {
	Id         string
	UserId     string
	ProdutdoId []string
}

var wishlist []ListaDeDesejos 
```

### Funcionalidades
1. *Adicionar Item à Lista de Desejos*
   - *Endpoint*: POST /lista-desejos
   - *Parâmetros*: Objeto ListaDeDesejos 
   - *Retorno*: O item da lista de desejos adicionado

2. *Obter Itens da Lista de Desejos*
   - *Endpoint*: GET /lista-desejos
   - *Retorno*: Lista de todos os itens da lista de desejos


3. *Remover Item da Lista de Desejos*
   - *Endpoint*: DELETE /lista-desejos/{id}
   - *Parâmetros*: id (string)
   - *Retorno*: Lista atualizada de itens da lista de desejos após a remoção

## Pagamentos 

### Estrutura
A estrutura do pagamento é definida no pacote principal e representa os detalhes de uma transação de pagamento. Possui atributos como ID, Amount (valor), Status e Timestamp (data e hora).

```go
package main

import (
    "encoding/json"
    "net/http"
    "github.com/gorilla/mux"
    "github.com/google/uuid"
    "time"
)

type Payment struct {
    ID        string  `json:"id"`        // Identificador único do pagamento
    Amount    float64 `json:"amount"`    // Valor do pagamento
    Status    string  `json:"status"`    // Status do pagamento
    Timestamp string  `json:"timestamp"` // Data e hora do pagamento
}

var payments []Payment
```

### Funcionalidades
1. *Criação de Pagamento*
   - *Endpoint*: POST /pagamentos
   - *Parâmetros*: Objeto Payment
   - *Retorno*: O novo pagamento criado

2. *Busca de Pagamento por Id*
   - *Endpoint*: GET /pagamentos/{id}
   - *Parâmetros*: id (string)
   - *Retorno*: Um objeto Payment que corresponde ao Id buscado ou uma mensagem de erro se não encontrado


## Catalogo  


O catálogo é a parte central do backend da loja online, responsável por gerenciar os produtos disponíveis para venda. Ele inclui funcionalidades como a busca de produtos por nome, o registro de novos produtos, atualização de produtos e remoção de produtos.

### Funcionalidades

### Busca de Produtos por Nome

```go
produtosPorNome(nome string): Busca produtos pelo nome.
```

**Endpoint:**
```
GET /produtos?nome={nome}
```

**Parâmetros:**
- `nome` (string): Nome do produto a ser buscado.

**Retorno:**
- Uma lista de produtos (`[]model.Produto`) que correspondem ao nome fornecido.

### Registra Novos Produtos

```go
registraProduto(produtoNovo model.Produto): Registra um novo produto no catálogo.
```

**Endpoint:**
```
POST /produtos
```

**Parâmetros:**
- `produtoNovo` (model.Produto): Estrutura do novo produto a ser registrado.

**Retorno:**
- Erro, caso o ID do produto já exista.

### Atualiza Produtos

```go
atualizaProduto(produtoAtualizado model.Produto): Permite atualizar informações de um produto existente.
```

**Endpoint:**
```
PUT /produtos/{id}
```

**Parâmetros:**
- `produtoAtualizado` (model.Produto): Estrutura do produto com informações atualizadas.

**Retorno:**
- Um erro (`error`) caso o produto não seja encontrado, ou `nil` se a atualização for bem-sucedida.

### Remove Produtos

```go
removeProduto(id string): Remove um produto do catálogo.
```

**Endpoint:**
```
DELETE /produtos/{id}
```

**Parâmetros:**
- `id` (string): Identificador único do produto a ser removido.

**Retorno:**
- Um erro (`error`) caso o produto não seja encontrado, ou `nil` se a remoção for bem-sucedida.