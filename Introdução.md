Professor convidado - João

## Modelo entidade relacional:

- Entidades são como classes, podem ser concretas ou asbtratas e são representadas por um **retângulo**. Seus atributos são representados com um **círculo**.

- Relação é uma conexão lógica entre entidades, como métodos. É nomeada como um verbo. Podem ter atributos próprios e é representado por um diamante.

### Cardinalidade

- **1:1** - Pessoa - <Possui> - Documento
- **1:N** - Mãe - <Tem> - Filhos
- **N:M** - Jogo - <Jogado> - Console

### Metodologia
- Identificar entidades
- Identificar atributos
- Determinar a chave primária (um atributo que identifica a entidade de uma forma única, tipo um ID) de cada entidade
- Identificar relações entre as entidades
- Indique cardinalidade das entidades

## Modelo relacional: 

As entidades e relações se representam com tabelas. As tabelas contém seus atributos. Os detalhes são as chaves primárias (PK) e estrangeiras (FK). Chave estrangeira é uma coluna ou grupo de colunas que fazem referência a uma chave primária de outra tabela.

Quando representa a relação e se atribui a chave estrangeira, quem fica com a chave estrangeira na relação de 1 para muitos é sempre a tabela de muitos. No caso de 1 para 1, não tem diferença.