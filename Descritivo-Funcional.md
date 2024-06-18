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
## Pagamentos 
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