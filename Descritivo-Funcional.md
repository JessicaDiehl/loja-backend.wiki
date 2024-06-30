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
A estrutura do item da lista de desejos é definida no pacote principal e inclui atributos como ID, Name (nome do produto desejado) e Price (preço do produto).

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

   ```go
   func createItemWishlist(w http.ResponseWriter, r *http.Request) {
       var item ListaDeDesejos 
       _ = json.NewDecoder(r.Body).Decode(&item)
       item.Id = uuid.New().String() // gera ID único
       wishlist = append(wishlist, item)
       json.NewEncoder(w).Encode(item)
   }
   ```

2. *Obter Itens da Lista de Desejos*
   - *Endpoint*: GET /lista-desejos
   - *Retorno*: Lista de todos os itens da lista de desejos

   ```go
   func getItemsWishlist(w http.ResponseWriter, r *http.Request) {
       w.Header().Set("Content-Type", "application/json")
       json.NewEncoder(w).Encode(wishlist)
   }
   ```

3. *Remover Item da Lista de Desejos*
   - *Endpoint*: DELETE /lista-desejos/{id}
   - *Parâmetros*: id (string)
   - *Retorno*: Lista atualizada de itens da lista de desejos após a remoção

   ```go
   func deleteItemWishlist(w http.ResponseWriter, r *http.Request) {
       params := mux.Vars(r)
       id := params["id"]

       for index, item := range wishlist {
           if item.ID == id {
               wishlist = append(wishlist[:index], wishlist[index+1:]...)
               break
           }
       }

       json.NewEncoder(w).Encode(wishlist)
   }
   ```

### Configuração das Rotas
Para integrar essas funcionalidades ao seu servidor HTTP usando o pacote mux, configure as seguintes rotas:

```go
func main() {
    r := mux.NewRouter()

    r.HandleFunc("/lista-desejos", createItemWishlist).Methods("POST")
    r.HandleFunc("/lista-desejos", getItemsWishlist).Methods("GET")
    r.HandleFunc("/lista-desejos/{id}", deleteItemWishlist).Methods("DELETE")

    http.ListenAndServe(":8000", r)
}
```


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


   ```go
   func createPagamento(w http.ResponseWriter, r *http.Request) {
       var payment Payment
       _ = json.NewDecoder(r.Body).Decode(&payment)
       payment.ID = uuid.New().String() // gera ID único
       payment.Status = "Processed"
       payment.Timestamp = time.Now().Format(time.RFC3339)
       payments = append(payments, payment)
       json.NewEncoder(w).Encode(payment)
   }
   ```

2. *Busca de Pagamento por Id*
   - *Endpoint*: GET /pagamentos/{id}
   - *Parâmetros*: id (string)
   - *Retorno*: Um objeto Payment que corresponde ao Id buscado ou uma mensagem de erro se não encontrado


   ```go
   func getPagamento(w http.ResponseWriter, r *http.Request) {
       params := mux.Vars(r)
       id := params["id"]

       for _, payment := range payments {
           if payment.ID == id {
               json.NewEncoder(w).Encode(payment)
               return
           }
       }

       w.WriteHeader(http.StatusNotFound)
       json.NewEncoder(w).Encode(map[string]string{"message": "Pagamento não encontrado"})
   }
   ```

### Configuração das Rotas
Para integrar essas funcionalidades no seu servidor HTTP, é necessário configurar as rotas usando o pacote mux.


```go
func main() {
    r := mux.NewRouter()

    r.HandleFunc("/pagamentos", createPagamento).Methods("POST")
    r.HandleFunc("/pagamentos/{id}", getPagamento).Methods("GET")

    http.ListenAndServe(":8000", r)
}
```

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