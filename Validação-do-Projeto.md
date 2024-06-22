## Testes Unitários

Os Testes Unitários devem ser considerados desde a etapa de planejamento do projeto, e desenvolvidos juntamente com as funcionalidades. 

Seu escopo é bastante granular, garantindo que pequenas partes do código como funções, por exemplo, estão funcionando corretamente.

Esta forma de teste apresenta benefícios como:
- Detecção precoce de erros
- Auxílio na Manutenção: Testes bem escritos servem como documentação viva do projeto
- Confiança para Refatoração

Seguindo a Pirâmide de Testes, os testes Unitários devem ser os desenvolvidos em maior quantidade ao longo do projeto. No contexto da Loja Online, para cada funcionalidade, como "Busca de Carrinho por Id", "Registra um novo carrinho", "Atualiza carrinho", "Remove Carrinhos", "Criação de usuário", "Login de Usuário", "Busca de Produtos por Nome", "Registra Novos Produtos", "Atualiza Produtos", "Remove Produtos" entre outros, é necessário ter um teste unitário correspondente. Cada teste unitário irá focar em um único aspecto do comportamento esperado da funcionalidade. Por exemplo, para a funcionalidade "Busca de Carrinho por Id", um teste unitário poderia verificar se o carrinho correto é retornado quando um ID válido é fornecido:
```go
package model

import (
	"testing"
)

func TestBuscaCarrinhoPorId(t *testing.T) {
	// Crie um carrinho de teste
	carrinho := Carrinho{Id: "123", UserId: "abc", ValorTotal: 100.0}

	// Adicione o carrinho a algum tipo de armazenamento de teste

	// Tente buscar o carrinho
	resultado, err := buscaCarrinhoPorId("123")

	// Verifique se o carrinho retornado é o que esperamos
	if err != nil {
		t.Errorf("Erro inesperado: %v", err)
	}
	if resultado.Id != carrinho.Id {
		t.Errorf("Esperado ID do carrinho %v, obteve %v", carrinho.Id, resultado.Id)
	}
}
```

## Testes de Integração
Os Testes de Integração ocam em validar que diferentes partes do sistema funcionam corretamente juntas. Para este projeto, os testes de integração poderiam incluir testes que verificam se o carrinho é atualizado corretamente quando um novo produto é adicionado, se um usuário pode efetuar login com sucesso e ver seu carrinho, ou se um produto pode ser removido com sucesso do catálogo e isso é refletido corretamente nos carrinhos dos usuários que tinham esse produto.
Como exemplo, vamos considerar um cenário onde um usuário cria um novo carrinho, adiciona produtos a ele e, em seguida, verifica o valor total do carrinho. Este é um exemplo de um teste de integração, pois envolve várias partes do sistema trabalhando juntas (usuário, carrinho e produto).

```go
package integration

import (
	"testing"
	"model"
)

func TestAdicionaProdutoAoCarrinho(t *testing.T) {
	// Crie um usuário de teste
	usuario := model.Usuario{Id: "abc", Nome: "Test User", Email: "test@user.com", Senha: "test123"}

	// Crie um produto de teste
	produto := model.Produto{Id: "123", Nome: "Test Product", Valor: 50.0, Quantidade: 10}

	// Crie um carrinho para o usuário
	carrinho := model.Carrinho{Id: "456", UserId: usuario.Id, ValorTotal: 0.0}

	// Adicione o produto ao carrinho
	carrinho.InfosProduto = append(carrinho.InfosProduto, model.InfosProduto{ProdutoId: produto.Id, QuantidadeDeProduto: 2})

	// Atualize o carrinho
	atualizaCarrinho(carrinho)

	// Busque o carrinho e verifique o valor total
	resultado, err := buscaCarrinhoPorId(carrinho.Id)
	if err != nil {
		t.Errorf("Erro inesperado: %v", err)
	}
	if resultado.ValorTotal != produto.Valor*2 {
		t.Errorf("Esperado valor total do carrinho %v, obteve %v", produto.Valor*2, resultado.ValorTotal)
	}
}
```


## Testes de Aceitação 

Os testes de aceitação são projetados para validar se o sistema atende aos requisitos do usuário e se ele está pronto para ser entregue. Eles são geralmente escritos a partir da perspectiva do usuário final e testam o sistema como um todo, em vez de partes individuais do código.

Como exemplo de teste de aceitação para o cenário de "Compra de um Produto", o usuário navega até o catálogo, seleciona um produto, adiciona ao carrinho, verifica o carrinho e finalmente faz a compra.

```go
package acceptance

import (
	"testing"
	"model"
)

func TestCompraProduto(t *testing.T) {
	// Crie um usuário de teste
	usuario := model.Usuario{Id: "abc", Nome: "Test User", Email: "test@user.com", Senha: "test123"}

	// Crie um produto de teste
	produto := model.Produto{Id: "123", Nome: "Test Product", Valor: 50.0, Quantidade: 10}

	// O usuário navega até o catálogo e seleciona um produto
	produtos, err := buscaProdutosPorNome(produto.Nome)
	if err != nil {
		t.Errorf("Erro inesperado: %v", err)
	}
	if len(produtos) == 0 || produtos[0].Id != produto.Id {
		t.Errorf("Produto não encontrado no catálogo")
	}

	// O usuário adiciona o produto ao carrinho
	carrinho := model.Carrinho{Id: "456", UserId: usuario.Id, ValorTotal: 0.0, InfosProduto: []model.InfosProduto{{ProdutoId: produto.Id, QuantidadeDeProduto: 1}}}
	registraCarrinho(carrinho)

	// O usuário verifica o carrinho
	carrinhoResult, err := buscaCarrinhoPorId(carrinho.Id)
	if err != nil {
		t.Errorf("Erro inesperado: %v", err)
	}
	if len(carrinhoResult.InfosProduto) == 0 || carrinhoResult.InfosProduto[0].ProdutoId != produto.Id {
		t.Errorf("Produto não encontrado no carrinho")
	}

	// O usuário faz a compra
	// Aqui você chamaria a função de compra, que ainda não foi definida no documento do projeto
	// compra(carrinhoResult)

	// Verifique se a compra foi bem-sucedida
	// Aqui você verificaria se a compra foi bem-sucedida, por exemplo, verificando se o carrinho está agora vazio e se a quantidade do produto diminuiu
}
```