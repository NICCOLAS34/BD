# Respostas — Normalização de Bancos de Dados e SQL

---

## Exercício 1

1a) `nome_curso` e `coordenador` se repetem para cada aluno do mesmo curso.

b) Desperdiça espaço e abre risco de inconsistência (o mesmo dado escrito de formas diferentes).

c) Seria preciso alterar a linha de todos os alunos do curso. Se esquecer alguma, o coordenador fica diferente em linhas do mesmo curso.

d) Os dados do curso (nome e coordenador) seriam perdidos junto com o aluno.

e) Não. Cada linha é um aluno (`id_aluno` é a chave), então não existe curso sem aluno.

f) `ALUNO` e `CURSO`.

---

## Exercício 2

1a) Não é possível cadastrar um departamento novo sem funcionário, pois `id_funcionario` (PK) não pode ser nulo.

b) Trocar o gerente do departamento 10 exige alterar todas as linhas dos funcionários desse departamento.

c) Excluir o último funcionário de um departamento apaga também os dados do departamento.

d) `id_funcionario`, `nome_funcionario`, `salario` (e `id_departamento` como chave estrangeira).

e) `id_departamento`, `nome_departamento`, `gerente_departamento`.

f) Separar em duas tabelas:

```text
FUNCIONARIO(id_funcionario PK, nome_funcionario, salario, id_departamento FK)
DEPARTAMENTO(id_departamento PK, nome_departamento, gerente_departamento)
```

---

## Exercício 3

3a) `id_produto`.

b) 
```text
id_produto → nome_produto, preco, id_categoria
id_categoria → nome_categoria
```

c) Sim, de forma indireta: `id_produto → id_categoria → nome_categoria`.

d) Não. Uma categoria tem vários produtos, então o id da categoria não define um único nome de produto.

e) Sim: `id_produto → id_categoria → nome_categoria`.

f) Sim. Está na 2FN (chave simples), mas não na 3FN por causa da dependência transitiva. Isso gera redundância de `nome_categoria`.

---

## Exercício 4

4a) `id_aluno` e `cpf`.

b) `id_aluno`.

c) Primos: `id_aluno` e `cpf`.

d) Não primos: `nome` e `email`.

e) Porque ele faz parte de uma chave candidata (o `cpf` é candidata, mesmo sem ter sido escolhida como PK).

f) 
```sql
CREATE TABLE ex4_aluno (
    id_aluno BIGINT PRIMARY KEY,
    cpf VARCHAR(11) NOT NULL UNIQUE,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100)
);
```

---

## Exercício 5

5a) A coluna `telefones` guarda vários valores em uma única célula (não atômica), e a empresa precisa consultar, cadastrar e excluir telefones um a um.

b) `telefones`.

c) Separar em duas tabelas: `CLIENTE` e `TELEFONE`.

d) `CLIENTE`: `id_cliente`. `TELEFONE`: `id_telefone`.

e) `TELEFONE.id_cliente` referencia `CLIENTE.id_cliente`.

f) 1:N (um cliente tem vários telefones).

g) Antes e depois:

```text
ANTES:
CLIENTE(id_cliente PK, nome_cliente, telefones)

DEPOIS:
CLIENTE(id_cliente PK, nome_cliente)
TELEFONE(id_telefone PK, numero, id_cliente FK)
```

h)
```sql
CREATE TABLE ex5_cliente (
    id_cliente BIGINT PRIMARY KEY,
    nome_cliente VARCHAR(100) NOT NULL
);

CREATE TABLE ex5_telefone (
    id_telefone BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    numero VARCHAR(20) NOT NULL,
    id_cliente BIGINT NOT NULL REFERENCES ex5_cliente (id_cliente)
);
```

i)
```sql
INSERT INTO ex5_cliente (id_cliente, nome_cliente) VALUES
(1, 'Ana'),
(2, 'Bruno'),
(3, 'Carlos');
```

j)
```sql
INSERT INTO ex5_telefone (numero, id_cliente) VALUES
('9999-1111', 1),
('9888-2222', 1),
('9777-3333', 2),
('9666-4444', 3),
('9555-5555', 3),
('9444-6666', 3);
```

k)
```sql
SELECT * FROM ex5_cliente;
```

l)
```sql
SELECT * FROM ex5_telefone WHERE id_cliente = 1;
```

m)
```sql
INSERT INTO ex5_telefone (numero, id_cliente) VALUES ('9333-7777', 2);
```

n)
```sql
DELETE FROM ex5_telefone WHERE id_cliente = 3 AND numero = '9555-5555';
```

---

## Exercício 6

6a) Grupo repetitivo: as colunas `disciplina_1`, `disciplina_2` e `disciplina_3` guardam o mesmo tipo de informação, e muitas ficam `NULL`.

b) Para achar quem cursa uma disciplina é preciso olhar as três colunas, e o número de disciplinas por aluno fica limitado.

c) Não caberia. Seria preciso alterar a tabela (criar novas colunas) e todas as consultas.

d)
```text
ALUNO(id_aluno PK, nome_aluno)
DISCIPLINA(id_disciplina PK, nome_disciplina)
MATRICULA(id_aluno FK, id_disciplina FK, PK composta (id_aluno, id_disciplina))
```

e) N:N (resolvida pela tabela `MATRICULA`).

f)
```sql
CREATE TABLE ex6_aluno (
    id_aluno BIGINT PRIMARY KEY,
    nome_aluno VARCHAR(100) NOT NULL
);

CREATE TABLE ex6_disciplina (
    id_disciplina BIGINT PRIMARY KEY,
    nome_disciplina VARCHAR(100) NOT NULL
);

CREATE TABLE ex6_matricula (
    id_aluno BIGINT NOT NULL REFERENCES ex6_aluno (id_aluno),
    id_disciplina BIGINT NOT NULL REFERENCES ex6_disciplina (id_disciplina),
    PRIMARY KEY (id_aluno, id_disciplina)
);
```

g)
```sql
INSERT INTO ex6_aluno (id_aluno, nome_aluno) VALUES
(1, 'Ana'),
(2, 'Bruno'),
(3, 'Maria');

INSERT INTO ex6_disciplina (id_disciplina, nome_disciplina) VALUES
(1, 'Banco de Dados'),
(2, 'Algoritmos'),
(3, 'Engenharia de Software'),
(4, 'Redes');
```

h)
```sql
INSERT INTO ex6_matricula (id_aluno, id_disciplina) VALUES
(1, 1),
(1, 2),
(1, 3),
(2, 1),
(2, 4),
(3, 2);
```

i)
```sql
SELECT * FROM ex6_matricula WHERE id_aluno = 1;
```

---

## Exercício 7

7a) `(id_pedido, id_produto)`.

b) `(id_pedido, id_produto) → quantidade`.

c) `id_produto → nome_produto`.

d) Porque o nome do produto é definido só pelo `id_produto`, sem precisar do `id_pedido`.

e) Sim. Os valores são atômicos e existe chave primária.

f) Não. `nome_produto` depende só de parte da chave (dependência parcial).

g) Separar o produto em outra tabela:

```text
PRODUTO(id_produto PK, nome_produto)
ITEM_PEDIDO(id_pedido, id_produto, quantidade)
```

h)
```text
PEDIDO(id_pedido PK)
PRODUTO(id_produto PK, nome_produto)
ITEM_PEDIDO(id_pedido FK, id_produto FK, quantidade, PK (id_pedido, id_produto))
```

i), j) e k)
```sql
CREATE TABLE ex7_pedido (
    id_pedido BIGINT PRIMARY KEY
);

CREATE TABLE ex7_produto (
    id_produto BIGINT PRIMARY KEY,
    nome_produto VARCHAR(100) NOT NULL
);

CREATE TABLE ex7_item_pedido (
    id_pedido BIGINT NOT NULL REFERENCES ex7_pedido (id_pedido),
    id_produto BIGINT NOT NULL REFERENCES ex7_produto (id_produto),
    quantidade INT NOT NULL,
    PRIMARY KEY (id_pedido, id_produto)
);
```

l)
```sql
INSERT INTO ex7_pedido (id_pedido) VALUES (1), (2), (3);
```

m)
```sql
INSERT INTO ex7_produto (id_produto, nome_produto) VALUES
(10, 'Mouse'),
(20, 'Teclado');
```

n)
```sql
INSERT INTO ex7_item_pedido (id_pedido, id_produto, quantidade) VALUES
(1, 10, 2),
(1, 20, 1),
(2, 10, 3),
(3, 10, 1);
```

o) (vai dar erro)
```sql
INSERT INTO ex7_item_pedido (id_pedido, id_produto, quantidade) VALUES (1, 10, 5);
```

p) A chave primária composta `(id_pedido, id_produto)`, que não permite combinações repetidas.

---

## Exercício 8

8a) `id_venda`.

b) Simples.

c) Não. Dependência parcial só existe com chave composta.

d) Sim. Está na 1FN e a chave é simples, então não há dependência parcial.

e) Sim. O `nome_cliente` pode se repetir em várias vendas do mesmo cliente.

f) `id_cliente → nome_cliente` (transitiva: `id_venda → id_cliente → nome_cliente`).

g) A 3FN.

---

## Exercício 9

9a) `id_aluno`.

b)
```text
id_aluno → nome_aluno, id_curso
id_curso → nome_curso, coordenador
```

c) `id_aluno → id_curso → nome_curso` e `id_aluno → id_curso → coordenador`.

d) Porque a chave é simples, então não existe dependência parcial.

e) Porque `nome_curso` e `coordenador` dependem de `id_curso`, que não é chave (dependência transitiva).

f) Separar o curso:

```text
CURSO(id_curso, nome_curso, coordenador)
ALUNO(id_aluno, nome_aluno, id_curso)
```

g)
```text
CURSO(id_curso PK, nome_curso, coordenador)
ALUNO(id_aluno PK, nome_aluno, id_curso FK)
```

h) PKs: `CURSO.id_curso` e `ALUNO.id_aluno`. FK: `ALUNO.id_curso → CURSO.id_curso`.

i)
```sql
CREATE TABLE ex9_curso (
    id_curso BIGINT PRIMARY KEY,
    nome_curso VARCHAR(100) NOT NULL,
    coordenador VARCHAR(100) NOT NULL
);

CREATE TABLE ex9_aluno (
    id_aluno BIGINT PRIMARY KEY,
    nome_aluno VARCHAR(100) NOT NULL,
    id_curso BIGINT NOT NULL REFERENCES ex9_curso (id_curso)
);
```

j)
```sql
INSERT INTO ex9_curso (id_curso, nome_curso, coordenador) VALUES
(10, 'Sistemas de Informação', 'Carlos'),
(20, 'Ciência da Computação', 'Fernanda'),
(30, 'Engenharia de Software', 'Roberto');
```

k)
```sql
INSERT INTO ex9_aluno (id_aluno, nome_aluno, id_curso) VALUES
(1, 'Ana', 10),
(2, 'Bruno', 10),
(3, 'Maria', 20),
(4, 'Pedro', 30),
(5, 'Julia', 20);
```

l)
```sql
UPDATE ex9_curso SET coordenador = 'Marcos' WHERE id_curso = 10;
```

m)
```sql
SELECT * FROM ex9_curso WHERE id_curso = 10;
```

n) Porque o coordenador está guardado só na tabela `CURSO`. Os alunos guardam apenas o `id_curso`.

---

## Exercício 10

10a)
```text
id_funcionario → nome_funcionario, salario, id_departamento
id_departamento → nome_departamento, gerente_departamento
```

b) Sim (valores atômicos).

c) Sim (a chave é simples, sem dependência parcial).

d) Não. Existe dependência transitiva: `id_funcionario → id_departamento → nome_departamento, gerente_departamento`.

e) Inserção: não dá para cadastrar um departamento sem funcionário. Atualização: trocar o gerente exige alterar várias linhas. Exclusão: apagar o último funcionário do departamento apaga o departamento.

f) e g)
```text
DEPARTAMENTO(id_departamento PK, nome_departamento, gerente_departamento)
FUNCIONARIO(id_funcionario PK, nome_funcionario, salario, id_departamento FK)
```

h)
```sql
CREATE TABLE ex10_departamento (
    id_departamento BIGINT PRIMARY KEY,
    nome_departamento VARCHAR(100) NOT NULL,
    gerente_departamento VARCHAR(100) NOT NULL
);

CREATE TABLE ex10_funcionario (
    id_funcionario BIGINT PRIMARY KEY,
    nome_funcionario VARCHAR(100) NOT NULL,
    salario NUMERIC(10,2) NOT NULL,
    id_departamento BIGINT NOT NULL REFERENCES ex10_departamento (id_departamento)
);
```

i)
```sql
INSERT INTO ex10_departamento (id_departamento, nome_departamento, gerente_departamento) VALUES
(10, 'TI', 'Carlos'),
(20, 'Financeiro', 'Fernanda');
```

j)
```sql
INSERT INTO ex10_funcionario (id_funcionario, nome_funcionario, salario, id_departamento) VALUES
(1, 'Ana', 3500, 10),
(2, 'Bruno', 4200, 10),
(3, 'Maria', 3100, 20),
(4, 'Pedro', 3900, 10),
(5, 'Julia', 3700, 20);
```

k)
```sql
UPDATE ex10_funcionario SET salario = salario * 1.10 WHERE id_departamento = 10;
```

l)
```sql
UPDATE ex10_departamento SET gerente_departamento = 'Roberto' WHERE id_departamento = 20;
```

m)
```sql
SELECT * FROM ex10_departamento;
```

n)
```sql
SELECT * FROM ex10_funcionario WHERE id_departamento = 10;
```

o) (vai dar erro)
```sql
INSERT INTO ex10_funcionario (id_funcionario, nome_funcionario, salario, id_departamento)
VALUES (6, 'Lucas', 3000, 99);
```

p) Deu erro de violação de chave estrangeira, porque o departamento 99 não existe em `ex10_departamento`.

---

## Exercício 11

11a) Versão A:
```sql
CREATE TABLE ex11_produto_categoria (
    id_produto BIGINT PRIMARY KEY,
    nome_produto VARCHAR(100) NOT NULL,
    preco NUMERIC(10,2) NOT NULL,
    id_categoria BIGINT NOT NULL,
    nome_categoria VARCHAR(100) NOT NULL
);
```

b)
```sql
INSERT INTO ex11_produto_categoria (id_produto, nome_produto, preco, id_categoria, nome_categoria) VALUES
(1, 'Notebook', 3500.00, 10, 'Informática'),
(2, 'Mouse', 80.00, 10, 'Informática'),
(3, 'Teclado', 150.00, 10, 'Informática'),
(4, 'Monitor', 1200.00, 20, 'Eletrônicos'),
(5, 'Webcam', 180.00, 20, 'Eletrônicos');
```

c)
```sql
SELECT * FROM ex11_produto_categoria;
```

d)
```sql
UPDATE ex11_produto_categoria SET nome_categoria = 'Periféricos' WHERE id_produto = 1;
```

e)
```sql
SELECT * FROM ex11_produto_categoria;
```

f) A categoria 10 ficou com dois nomes diferentes ('Periféricos' e 'Informática').

g) Versão B:
```sql
CREATE TABLE ex11_categoria (
    id_categoria BIGINT PRIMARY KEY,
    nome_categoria VARCHAR(100) NOT NULL
);

CREATE TABLE ex11_produto (
    id_produto BIGINT PRIMARY KEY,
    nome_produto VARCHAR(100) NOT NULL,
    preco NUMERIC(10,2) NOT NULL,
    id_categoria BIGINT NOT NULL REFERENCES ex11_categoria (id_categoria)
);
```

h)
```sql
INSERT INTO ex11_categoria (id_categoria, nome_categoria) VALUES
(10, 'Informática'),
(20, 'Eletrônicos');
```

i)
```sql
INSERT INTO ex11_produto (id_produto, nome_produto, preco, id_categoria) VALUES
(1, 'Notebook', 3500.00, 10),
(2, 'Mouse', 80.00, 10),
(3, 'Teclado', 150.00, 10),
(4, 'Monitor', 1200.00, 20),
(5, 'Webcam', 180.00, 20);
```

j)
```sql
UPDATE ex11_categoria SET nome_categoria = 'Periféricos' WHERE id_categoria = 10;
```

k)
```sql
SELECT * FROM ex11_categoria;
```

l) Porque o nome da categoria fica guardado em um só lugar. Alterando uma linha, todos os produtos passam a refletir o novo nome.

m) Versão A: 3 linhas (todos os produtos da categoria 10). Versão B: 1 linha.

**Discussão:** Não. A normalização reduz redundância, mas não impede dados inválidos nem referências órfãs. Ainda precisamos de restrições como `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE` e `CHECK` (por exemplo, impedir preço negativo).

---

## Exercício 12

12 (preparação) Tabela original e dados:
```sql
CREATE TABLE produto_original (
    id_produto BIGINT PRIMARY KEY,
    nome_produto VARCHAR(100) NOT NULL,
    preco NUMERIC(10,2) NOT NULL,
    id_categoria BIGINT NOT NULL,
    nome_categoria VARCHAR(100) NOT NULL
);

INSERT INTO produto_original
(id_produto, nome_produto, preco, id_categoria, nome_categoria)
VALUES
(1, 'Notebook', 3500.00, 10, 'Informática'),
(2, 'Mouse', 80.00, 10, 'Informática'),
(3, 'Teclado', 150.00, 10, 'Informática'),
(4, 'Monitor', 1200.00, 20, 'Eletrônicos'),
(5, 'Webcam', 180.00, 20, 'Eletrônicos'),
(6, 'Impressora', 900.00, 30, 'Escritório');
```

12a) `nome_categoria` se repete em cada produto da mesma categoria (dependência transitiva, viola a 3FN).

b)
```text
id_produto → nome_produto, preco, id_categoria
id_categoria → nome_categoria
```

c)
```text
CATEGORIA(id_categoria PK, nome_categoria)
PRODUTO(id_produto PK, nome_produto, preco, id_categoria FK)
```

d)
```sql
CREATE TABLE categoria_normalizada (
    id_categoria BIGINT PRIMARY KEY,
    nome_categoria VARCHAR(100) NOT NULL
);

CREATE TABLE produto_normalizado (
    id_produto BIGINT PRIMARY KEY,
    nome_produto VARCHAR(100) NOT NULL,
    preco NUMERIC(10,2) NOT NULL,
    id_categoria BIGINT NOT NULL REFERENCES categoria_normalizada (id_categoria)
);
```

e)
```sql
INSERT INTO categoria_normalizada (id_categoria, nome_categoria)
SELECT DISTINCT id_categoria, nome_categoria
FROM produto_original;
```

f)
```sql
INSERT INTO produto_normalizado (id_produto, nome_produto, preco, id_categoria)
SELECT id_produto, nome_produto, preco, id_categoria
FROM produto_original;
```

g)
```sql
SELECT * FROM categoria_normalizada;
SELECT * FROM produto_normalizado;
```

h) Se o resultado vier vazio, todos os produtos foram preservados:
```sql
SELECT id_produto FROM produto_original
WHERE id_produto NOT IN (SELECT id_produto FROM produto_normalizado);
```

i) Porque os produtos se ligam às categorias pelo identificador. Se o id mudasse, os vínculos ficariam errados.

j) A chave estrangeira impede cadastrar produto com categoria inexistente e impede excluir uma categoria que ainda tem produtos.

---

## Exercício 13

13a) `id_pedido`, `id_produto`, `data_pedido`, `id_cliente`, `nome_cliente`, `telefone_cliente`, `nome_produto`, `preco_atual_produto`, `quantidade`, `preco_unitario_venda`.

b) `(id_pedido, id_produto)`.

c)
```text
id_pedido → data_pedido, id_cliente
id_cliente → nome_cliente, telefone_cliente
id_produto → nome_produto, preco_atual_produto
(id_pedido, id_produto) → quantidade, preco_unitario_venda
```

d) Parciais: `id_pedido → data_pedido, id_cliente` e `id_produto → nome_produto, preco_atual_produto`.

e) `id_pedido → id_cliente → nome_cliente, telefone_cliente`.

f) Porque vários atributos (`data_pedido`, `id_cliente`, `nome_produto`, `preco_atual_produto`...) dependem de apenas parte da chave composta.

g) `nome_cliente` e `telefone_cliente` dependem de `id_cliente`, que não é chave (dependência transitiva).

h) 1FN: já atende (valores atômicos, um telefone por cliente).

i) 2FN:
```text
PEDIDO(id_pedido PK, data_pedido, id_cliente, nome_cliente, telefone_cliente)
PRODUTO(id_produto PK, nome_produto, preco_atual_produto)
ITEM_PEDIDO(id_pedido, id_produto, quantidade, preco_unitario_venda)
```

j) 3FN:
```text
CLIENTE(id_cliente PK, nome_cliente, telefone_cliente)
PEDIDO(id_pedido PK, data_pedido, id_cliente FK)
PRODUTO(id_produto PK, nome_produto, preco_atual_produto)
ITEM_PEDIDO(id_pedido FK, id_produto FK, quantidade, preco_unitario_venda, PK (id_pedido, id_produto))
```

k) É o modelo da letra j.

l) `CLIENTE.id_cliente`, `PEDIDO.id_pedido`, `PRODUTO.id_produto`, `ITEM_PEDIDO (id_pedido, id_produto)`.

m) `PEDIDO.id_cliente`, `ITEM_PEDIDO.id_pedido`, `ITEM_PEDIDO.id_produto`.

n) `CLIENTE` 1:N `PEDIDO`; `PEDIDO` 1:N `ITEM_PEDIDO`; `PRODUTO` 1:N `ITEM_PEDIDO`. (Entre `PEDIDO` e `PRODUTO` a relação é N:N, resolvida por `ITEM_PEDIDO`.)

o) e p)
```sql
CREATE TABLE ex13_cliente (
    id_cliente BIGINT PRIMARY KEY,
    nome_cliente VARCHAR(100) NOT NULL,
    telefone_cliente VARCHAR(20)
);

CREATE TABLE ex13_produto (
    id_produto BIGINT PRIMARY KEY,
    nome_produto VARCHAR(100) NOT NULL,
    preco_atual_produto NUMERIC(10,2) NOT NULL CHECK (preco_atual_produto >= 0)
);

CREATE TABLE ex13_pedido (
    id_pedido BIGINT PRIMARY KEY,
    data_pedido DATE NOT NULL,
    id_cliente BIGINT NOT NULL REFERENCES ex13_cliente (id_cliente)
);

CREATE TABLE ex13_item_pedido (
    id_pedido BIGINT NOT NULL REFERENCES ex13_pedido (id_pedido),
    id_produto BIGINT NOT NULL REFERENCES ex13_produto (id_produto),
    quantidade INT NOT NULL CHECK (quantidade > 0),
    preco_unitario_venda NUMERIC(10,2) NOT NULL CHECK (preco_unitario_venda >= 0),
    PRIMARY KEY (id_pedido, id_produto)
);
```

q)
```sql
INSERT INTO ex13_cliente (id_cliente, nome_cliente, telefone_cliente) VALUES
(1, 'Ana', '9999-1111'),
(2, 'Bruno', '9777-3333'),
(3, 'Carlos', '9666-4444');
```

r)
```sql
INSERT INTO ex13_produto (id_produto, nome_produto, preco_atual_produto) VALUES
(1, 'Notebook', 3500.00),
(2, 'Mouse', 80.00),
(3, 'Teclado', 150.00),
(4, 'Monitor', 1200.00),
(5, 'Webcam', 180.00);
```

s)
```sql
INSERT INTO ex13_pedido (id_pedido, data_pedido, id_cliente) VALUES
(1, '2026-11-01', 1),
(2, '2026-11-05', 2),
(3, '2026-11-10', 1),
(4, '2026-11-15', 3);
```

t)
```sql
INSERT INTO ex13_item_pedido (id_pedido, id_produto, quantidade, preco_unitario_venda) VALUES
(1, 1, 1, 3400.00),
(1, 2, 2, 75.00),
(2, 3, 1, 150.00),
(2, 2, 3, 80.00),
(3, 4, 1, 1200.00),
(3, 5, 2, 170.00),
(4, 1, 1, 3500.00),
(4, 3, 2, 140.00);
```

u)
```sql
SELECT * FROM ex13_pedido;
```

v)
```sql
SELECT * FROM ex13_item_pedido WHERE id_pedido = 1;
```

w)
```sql
UPDATE ex13_cliente SET telefone_cliente = '9000-0000' WHERE id_cliente = 1;
```

x)
```sql
UPDATE ex13_produto SET preco_atual_produto = 3800.00 WHERE id_produto = 1;
```

y)
```sql
SELECT * FROM ex13_produto WHERE id_produto = 1;
SELECT * FROM ex13_item_pedido WHERE id_produto = 1;
```
O preço cadastral mudou para 3800.00, mas o `preco_unitario_venda` dos pedidos 1 e 4 continua o mesmo (3400.00 e 3500.00).

z) Porque o preço de venda é o valor cobrado naquele momento. Se ele fosse lido do cadastro do produto, qualquer reajuste alteraria o valor de vendas passadas e o histórico ficaria errado.
