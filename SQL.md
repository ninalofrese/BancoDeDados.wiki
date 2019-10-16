## Regras gerais

- É uma boa prática sempre ter uma primary key, mas o SQL deixa criar sem.
- Tipos de dados: VARCHAR(20), TEXT, INTEGER, 
- Os nomes das tabelas e colunas são case sensitive, mas para os comandos, como "CREATE TABLE", tipos de dados
- String vazia é diferente de NULL, então em campos NOT NULL ele aceita uma string vazia, mas não um null.
- Para a foreign key, ele precisa ter o mesmo tipo de dado tanto na entidade de origem como na de destino
- TEXT e DATE tem sempre aspas simples
- LIKE é um operador usado para strings, usa-se "DIGITAL%" (com % significando qualquer coisa em qualquer quantidade) ou "ALUN_" (qualquer coisa em 1 caractere)
- DISTINCT traz itens que não se repetem e é usado depois do SELECT

## Criação de tabelas

```
CREATE TABLE NomeDaTabela(

NomeColuna1 tipoDeDado PRIMARY KEY,
nomeColuna2 tipoDeDado,
nomeColuna3 tipoDeDado NOT NULL
);

CREATE TABLE NomeDaTabela(

Coluna1 tipoDeDado PRIMARY KEY,
Coluna2 tipoDeDado,
Coluna3 tipoDeDado NOT NULL,
PRIMARY KEY(Coluna1, Coluna2),
FOREIGN KEY(Coluna3) REFERENCES NomeDeOutraTabela(Coluna)
);

CREATE TABLE Compras(

SKU TEXT,
RG TEXT,
Coluna3 tipoDeDado NOT NULL,
PRIMARY KEY(Coluna1, Coluna2),
FOREIGN KEY(Coluna3) REFERENCES NomeDeOutraTabela(Coluna)
);

```

## Inserir dados

```
INSERT INTO Clientes(RG,Nome,Sobrenome) VALUES(
'123456789','Pedro','Silva'
);
```

## Contabilizar a quantidade de registros de uma tabela

```
//conta especificamente a coluna (se eu tiver um nulo, ele não conta)
//uma opção é contar uma chave primária
SELECT COUNT(NomeDaTabela)
FROM NomeDaTabela
WHERE condição

//conta a linha inteira
SELECT COUNT(*)
FROM NomeDaTabela
WHERE condição

```

## Operações numéricas

- SUM: soma
- AVG: média
- MAX: registros com valor máximo
- MIN: registros com valor mínimo

## Agrupamento de registros

```
SELECT funcao(ColunaX), ColunaY
FROM NomeDaTabela
GROUP BY ColunaY
```

Para filtrar o resultado de um grupo
```
HAVING condição
//executada após agrupar - é diferente do where, que é executado antes
```

## União de tabelas (JOIN)
- Inner Join pega somente o que há em comum entre 2 tabelas
- Left Join pega o que há na primeira tabela e o que há em comum entre a 1a e a 2a, mas não pega o que é exclusivo da segunda
- Right join faz o contrário que o left join, mas é pouco utilizado


```
//INNER JOIN (método 1)
SELECT C.SKU, C.RG, Cli.Sobrenome
FROM Compras AS C, Clientes AS Cli
WHERE C.RG == Cli.RG

//INNER JOIN (método 2)
SELECT * FROM T1 as A
INNERJOIN T2 as B 
ON A.ID = B.T1_ID

```

## Copiar dados

```
INSERT INTO T1_COPIA
SELECT C1,C2 (ou *)
FROM T1

SELECT * FROM T1 WHERE C1 IN (SELECT ID FROM T2)
```