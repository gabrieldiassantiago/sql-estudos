# O que é um Banco de Dados?

Um **banco de dados** é uma coleção organizada de informações armazenadas para que possam ser consultadas, inseridas, alteradas e removidas de forma eficiente.

Em um sistema, ele é responsável por guardar dados importantes de maneira persistente. Isso significa que os dados continuam existindo mesmo depois que a aplicação é fechada ou o servidor é reiniciado.

## Exemplo prático

Imagine um sistema de e-commerce.

Ele precisa guardar informações como:

- Clientes cadastrados
- Produtos disponíveis
- Pedidos realizados
- Itens de cada pedido
- Pagamentos

Sem um banco de dados, essas informações poderiam ficar somente na memória da aplicação e seriam perdidas quando o sistema fosse desligado.

```mermaid
flowchart LR
    U[Usuário] --> A[Aplicação]
    A --> B[(Banco de Dados)]
    B --> A
    A --> U
```

A aplicação recebe uma ação do usuário, como um cadastro ou uma compra, salva ou consulta os dados no banco e retorna uma resposta.

## Exemplo de dados

Em um e-commerce, os clientes poderiam ser armazenados assim:

| id | nome | email | telefone |
|---:|---|---|---|
| 1 | Gabriel Dias | gabriel@email.com | 12999999999 |
| 2 | Ana Silva | ana@email.com | 12988888888 |
| 3 | João Santos | joao@email.com | 12977777777 |

Cada linha representa um cliente cadastrado.

## Por que usar um banco de dados?

Um banco de dados ajuda a organizar e proteger informações. Ele permite que vários usuários e partes de um sistema usem os mesmos dados sem precisar criar arquivos separados ou duplicar informações.

Ele também facilita operações como:

- Buscar um cliente pelo e-mail
- Cadastrar um produto
- Atualizar o estoque
- Registrar um pedido
- Consultar o faturamento
- Remover dados inválidos
- Criar regras para evitar informações duplicadas

## Dados persistentes

Dados persistentes são informações que permanecem salvas após o encerramento da aplicação.

Por exemplo, quando um cliente realiza um pedido em uma loja online, o pedido deve continuar registrado mesmo que:

- O cliente feche o navegador
- O servidor seja reiniciado
- A aplicação receba atualizações
- Outro funcionário acesse o sistema

```mermaid
flowchart TD
    A[Cliente realiza um pedido] --> B[Aplicação valida os dados]
    B --> C[Pedido salvo no banco]
    C --> D[Aplicação é fechada ou reiniciada]
    D --> E[Pedido continua salvo]
```

## Banco de dados x arquivo comum

Um arquivo como `.txt`, `.json` ou `.csv` também pode guardar dados. Porém, para aplicações maiores, ele possui limitações de organização, segurança, concorrência e consulta.

| Arquivo comum | Banco de dados |
|---|---|
| Pode ser simples para poucos dados | Suporta grandes quantidades de dados |
| Consulta manual ou limitada | Consultas rápidas e estruturadas |
| Pode duplicar informações facilmente | Permite regras para evitar duplicações |
| Pode gerar conflito com vários acessos | Controla acessos simultâneos |
| Menos adequado para sistemas grandes | Mais adequado para aplicações reais |

Um arquivo JSON pode ser útil para configurações ou protótipos pequenos. Já um banco de dados é mais apropriado quando há usuários, produtos, pedidos, autenticação, permissões e dados que precisam ser mantidos com segurança.

## Tipos de bancos de dados

Existem diferentes modelos de banco de dados.

### Relacionais

Bancos relacionais organizam os dados em tabelas relacionadas entre si.

Exemplos:

- PostgreSQL
- MySQL
- SQL Server
- Oracle Database
- SQLite

Exemplo de tabelas relacionadas:

```mermaid
erDiagram
    CLIENTE ||--o{ PEDIDO : realiza

    CLIENTE {
        int id PK
        string nome
        string email
    }

    PEDIDO {
        int id PK
        date data_pedido
        decimal valor_total
        int cliente_id FK
    }
```

Um cliente pode realizar vários pedidos, mas cada pedido pertence a um único cliente.

### Não relacionais

Bancos não relacionais, também chamados de **NoSQL**, podem armazenar dados em documentos, chave-valor, grafos ou outros formatos.

Exemplos:

- MongoDB
- Redis
- Firebase Firestore
- Cassandra
- Neo4j

Exemplo de documento no MongoDB:

```json
{
  "nome": "Gabriel Dias",
  "email": "gabriel@email.com",
  "telefones": [
    "12999999999",
    "12988888888"
  ]
}
```

Neste material, o foco será em bancos de dados relacionais e SQL.

## Banco de dados relacional

Um banco de dados relacional organiza as informações em tabelas.

Cada tabela normalmente representa uma entidade do sistema.

| Entidade | Exemplo de tabela |
|---|---|
| Cliente | `cliente` |
| Produto | `produto` |
| Pedido | `pedido` |
| Funcionário | `funcionario` |
| Curso | `curso` |
| Aluno | `aluno` |

As tabelas podem se relacionar por meio de chaves, como uma chave primária e uma chave estrangeira.

```mermaid
flowchart LR
    C[Cliente] -->|realiza| P[Pedido]
    P -->|possui| I[Item do pedido]
    I -->|referencia| PR[Produto]
```

## SGBD

Um **SGBD** é um Sistema Gerenciador de Banco de Dados.

Ele é o software responsável por criar, armazenar, proteger, consultar e administrar o banco de dados.

| SGBD | Característica |
|---|---|
| PostgreSQL | Robusto, completo e muito usado em aplicações modernas |
| MySQL | Popular em aplicações web e fácil de encontrar em hospedagens |
| SQLite | Leve, usado em aplicações locais, testes e dispositivos |
| SQL Server | Solução da Microsoft para ambientes corporativos |
| Oracle Database | Muito usado em grandes empresas e sistemas críticos |

O SGBD recebe comandos SQL e executa operações no banco.

```mermaid
flowchart LR
    D[Desenvolvedor] -->|escreve SQL| S[SGBD]
    S -->|consulta ou altera| B[(Banco de Dados)]
    B -->|retorna dados| S
    S -->|resultado| D
```

