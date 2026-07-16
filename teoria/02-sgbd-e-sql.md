# SGBD e SQL

Depois de entender o que é um banco de dados, o próximo passo é compreender quem gerencia esses dados e qual linguagem é usada para acessá-los.

Neste contexto, entram dois conceitos centrais: o **SGBD** e o **SQL**.

## O que é um SGBD?

**SGBD** significa **Sistema Gerenciador de Banco de Dados**.

É o software responsável por criar, armazenar, organizar, proteger e consultar os dados de um banco. Em outras palavras, o banco de dados não funciona sozinho: ele precisa de um sistema que cuide de tudo o que acontece com os dados.

Um SGBD permite:

- criar tabelas;
- inserir, consultar, alterar e remover registros;
- controlar usuários e permissões;
- garantir integridade dos dados;
- controlar concorrência de acesso;
- executar backups e recuperação.

## Exemplo simples

Imagine uma aplicação de e-commerce. O usuário faz login, vê produtos e realiza um pedido. A aplicação envia comandos ao SGBD, e o SGBD lê ou grava as informações no banco.

```mermaid
flowchart LR
    U[Usuário] --> A[Aplicação]
    A --> S[SGBD]
    S --> B[(Banco de Dados)]
    B --> S
    S --> A
    A --> U
```

Nesse fluxo:

- o usuário interage com a aplicação;
- a aplicação envia instruções ao SGBD;
- o SGBD executa essas instruções no banco;
- os resultados voltam para a aplicação.

## Exemplos de SGBDs

Existem vários SGBDs no mercado. Cada um possui características próprias, mas todos têm a função principal de gerenciar dados.

| SGBD | Característica geral |
|---|---|
| PostgreSQL | Muito robusto, completo e bastante usado em sistemas modernos |
| MySQL | Popular em aplicações web e em ambientes de hospedagem |
| SQLite | Leve, simples e muito usado em projetos locais e testes |
| SQL Server | Forte presença em ambientes corporativos |
| Oracle Database | Muito usado em grandes empresas e sistemas críticos |

## O que é SQL?

**SQL** significa **Structured Query Language**, ou **Linguagem de Consulta Estruturada**.

É a linguagem usada para se comunicar com bancos de dados relacionais. Com SQL, é possível criar estruturas, consultar informações e manipular registros.

Exemplo:

```sql
SELECT nome, email
FROM cliente;
```

Essa consulta pede ao banco os valores das colunas `nome` e `email` da tabela `cliente`.

## O papel do SQL

O SQL funciona como a linguagem que o desenvolvedor ou a aplicação usa para conversar com o SGBD.

A relação é esta:

- o desenvolvedor escreve SQL;
- a aplicação também pode gerar SQL;
- o SGBD interpreta esse comando;
- o banco executa a operação sobre os dados.

```mermaid
flowchart TD
    A[Desenvolvedor ou Aplicação] --> B[Comando SQL]
    B --> C[SGBD]
    C --> D[(Banco de Dados)]
    D --> C
    C --> E[Resultado da operação]
```

## SQL não é o banco

É comum confundir SQL com banco de dados, mas eles não são a mesma coisa.

| Conceito | Significado |
|---|---|
| Banco de dados | Conjunto organizado de dados |
| SGBD | Software que gerencia o banco |
| SQL | Linguagem usada para acessar e manipular os dados |

Exemplo prático:

- PostgreSQL é um SGBD;
- MySQL é um SGBD;
- SQL é a linguagem usada dentro deles.

## Principais grupos de comandos SQL

Os comandos SQL costumam ser divididos em grupos.

### DDL

**DDL** significa **Data Definition Language**. É usada para definir a estrutura do banco.

Comandos comuns:

- `CREATE`
- `ALTER`
- `DROP`
- `TRUNCATE`

Exemplo:

```sql
CREATE TABLE cliente (
    id INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(150)
);
```

Esse comando cria a tabela `cliente`.

### DML

**DML** significa **Data Manipulation Language**. É usada para manipular os registros armazenados.

Comandos comuns:

- `INSERT`
- `SELECT`
- `UPDATE`
- `DELETE`

Exemplo:

```sql
INSERT INTO cliente (id, nome, email)
VALUES (1, 'Gabriel', 'gabriel@email.com');
```

Esse comando insere um novo cliente na tabela.

### DCL

**DCL** significa **Data Control Language**. É usada para controlar permissões e segurança.

Comandos comuns:

- `GRANT`
- `REVOKE`

Exemplo:

```sql
GRANT SELECT ON cliente TO analista;
```

### TCL

**TCL** significa **Transaction Control Language**. É usada para controlar transações.

Comandos comuns:

- `BEGIN`
- `COMMIT`
- `ROLLBACK`

Exemplo:

```sql
BEGIN;

UPDATE conta
SET saldo = saldo - 100
WHERE id = 1;

COMMIT;
```

## Exemplo completo de interação

Imagine que a aplicação precise cadastrar um cliente.

```sql
INSERT INTO cliente (nome, email)
VALUES ('Ana Silva', 'ana@email.com');
```

O que acontece conceitualmente:

1. a aplicação envia esse comando ao SGBD;
2. o SGBD valida a sintaxe;
3. o SGBD verifica regras da tabela, como `NOT NULL` e `UNIQUE`;
4. se tudo estiver correto, os dados são gravados;
5. o SGBD retorna sucesso ou erro.

```mermaid
flowchart TD
    A[Aplicação envia INSERT] --> B[SGBD valida o comando]
    B --> C{Está válido?}
    C -->|Sim| D[Grava no banco]
    C -->|Não| E[Retorna erro]
    D --> F[Retorna sucesso]
```

## Resumão conceitual

- O banco de dados armazena os dados.
- O SGBD gerencia esses dados.
- O SQL é a linguagem usada para acessar e manipular o banco.
- A aplicação normalmente usa SQL por meio do SGBD.
