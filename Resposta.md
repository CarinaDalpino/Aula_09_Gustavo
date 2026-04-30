Relatório de Aula Prática: Operações CRUD no MongoDB
Objetivo: Demonstrar a manipulação de documentos em um catálogo de e-commerce utilizando o mongosh.

1. Preparação do Ambiente
Antes de iniciar, selecionamos o banco de dados e limpamos coleções anteriores para garantir a integridade dos testes.

JavaScript
use loja_virtual
db.produtos.drop()

2. Exercício 1: Criação (Create)
Inserção de documentos com diferentes atributos para testar a flexibilidade do esquema.

JavaScript
db.produtos.insertMany([
  { nome: "Smartphone Galaxy A15", categoria: "Eletronicos", preco: 1299.90, marca: "Samsung", armazenamento: "128GB", cor: "Azul" },
  { nome: "MongoDB na Pratica", categoria: "Livros", preco: 79.90, autor: "Joao Silva", editora: "Tech Books", paginas: 320 },
  { nome: "Camiseta Basica", categoria: "Roupas", preco: 49.90, tamanho: "M", cor: "Preta", material: "Algodao" },
  { nome: "Notebook Ultra X", categoria: "Eletronicos", preco: 3899.90, marca: "Lenovo", memoria_ram: "16GB", processador: "Intel i7" },
  { nome: "Tenis Runner Pro", categoria: "Calcados", preco: 299.90, tamanho: 42, cor: "Branco", marca: "Olympikus" }
])

3. Exercício 2: Consultas e Filtros (Read)
Aplicação de filtros para busca de dados específicos.

JavaScript
// Buscar produtos com preço superior a 100
db.produtos.find({ preco: { $gt: 100 } })

// Filtrar apenas pela categoria Eletronicos
db.produtos.find({ categoria: "Eletronicos" })

// Projeção: retornar apenas nome e preco
db.produtos.find({}, { nome: 1, preco: 1, _id: 0 })

4. Exercício 3: Atualização Dinâmica (Update)
Uso de operadores para modificar documentos e adicionar novos campos.

JavaScript
// Atualizar preço de um item específico
db.produtos.updateOne({ nome: "Notebook Ultra X" }, { $set: { preco: 3500 } })

// Adicionar campo estoque em todos os documentos
db.produtos.updateMany({}, { $set: { estoque: 100 } })

// Adicionar flag de promoção para a categoria Roupas
db.produtos.updateMany({ categoria: "Roupas" }, { $set: { promocao: true } })

5. Exercício 4: Exclusão de Dados (Delete)
Remoção de registros específicos e por categorias.

JavaScript
// Remover um único produto
db.produtos.deleteOne({ nome: "Tenis Runner Pro" })

// Remover todos os produtos da categoria Livros
db.produtos.deleteMany({ categoria: "Livros" })
Conclusão do Experimento
Ao final das operações, o banco de dados loja_virtual consolidou um catálogo atualizado, demonstrando como o MongoDB permite evoluir a estrutura dos dados (como a adição de estoque e promocao) sem a necessidade de alterar tabelas pré-definidas.
![alt text](img.png)