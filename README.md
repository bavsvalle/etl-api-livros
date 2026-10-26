![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?logo=mysql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?logo=redhat&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37821?logo=jupyter&logoColor=white)
![ETL Pipeline](https://img.shields.io/badge/ETL-Pipeline-blue)

# ETL de Dados Literários com API Open Library

## 🎯 Sobre o projeto

**O problema:** A API de busca da Open Library devolve cada livro com listas dentro do mesmo registro (vários autores, vários assuntos, vários anos de publicação). Nesse formato fica difícil responder perguntas como "quantos livros tem cada autor?" ou "quais livros têm determinado assunto?".

**O que o projeto entrega:** Um pipeline de ETL que coleta os dados da API, limpa e padroniza o texto com Python (pandas), separa autores, assuntos, anos e títulos em tabelas próprias e carrega tudo num banco MySQL, com tabelas de relação, funções, procedures e views prontas para consulta.

**Quem usaria:** Um cenário plausível é uma pessoa que queira consultar em SQL as relações entre livros, autores, assuntos e anos. O projeto usa dados públicos e não tem cliente real, então esse uso é um cenário, não um caso aplicado.

**O resultado:** Numa execução de 26/10/2026, a consulta devolveu 34 livros, que viraram 62 autores, 304 assuntos e 230 anos distintos, ligados por 153, 410 e 494 relações com os títulos. Há 3 funções, 4 procedures e 7 views no banco.

**Ressalvas importantes:** a consulta devolve poucos livros e o resultado muda com o tempo, porque a API é consultada ao vivo. Os scripts foram feitos para rodar uma vez; para refazer, é preciso recriar o banco (veja Como Executar e Limitações).

---

## 🔍 Etapas do Projeto

### 1. Extração (API Open Library)

- **Endpoint:** `https://openlibrary.org/search.json`
- **Consulta:** uma busca única com os termos `harry potter OR lords of the rings OR jane austen`, ordenada por avaliação (`sort=rating`), com `limit=1000` (é só o teto: a busca devolve bem menos).
- **Campos coletados:** título, ano de publicação, chave e nome do autor e assunto.
- **Resultado:** 34 livros em 26/10/2026 (numa execução anterior, foram 25). A busca não devolve só as três obras citadas: o resultado mistura autores variados, e Jane Austen e Lewis Carroll têm 11 títulos cada.

### 2. Transformação (Python)

- Preenchimento de nulos em autor e assunto com "Sem informação".
- Limpeza de texto: minúsculas e sem acentos (com *Unidecode*).
- Criação de tabelas auxiliares com os valores únicos de autores, assuntos, anos e títulos.
- Expansão das listas (`explode`) para uma tabela com um valor por linha, que serve de base para as relações.

### 3. Carga (MySQL)

- O notebook grava no MySQL, com SQLAlchemy e PyMySQL, as tabelas de valores únicos e a tabela `livros` (um valor de título, autor, assunto e ano por linha).
- Os scripts de [`sql/`](sql) acrescentam as chaves primárias, criam e preenchem as tabelas de relação e criam funções, procedures, views e consultas de exemplo.

---

## 🗄️ Modelo de dados

```mermaid
erDiagram
    titulos_unicos ||--o{ titulos_autores : "id_titulo"
    autores_unicos ||--o{ titulos_autores : "id_autor"
    titulos_unicos ||--o{ titulos_assuntos : "id_titulo"
    assuntos_unicos ||--o{ titulos_assuntos : "id_assunto"
    titulos_unicos ||--o{ titulos_anos : "id_titulo"
    anos_unicos ||--o{ titulos_anos : "id_ano"
    titulos_unicos {
        int ID PK
        text titulo
    }
    autores_unicos {
        int ID PK
        text autor
    }
    assuntos_unicos {
        int ID PK
        text assunto
    }
    anos_unicos {
        int ID PK
        bigint ano
    }
    titulos_autores {
        int id_titulo PK
        int id_autor PK
    }
    titulos_assuntos {
        int id_titulo PK
        int id_assunto PK
    }
    titulos_anos {
        int id_titulo PK
        int id_ano PK
    }
```

A tabela `livros` (29.008 linhas na execução citada) é só uma área de apoio, de onde os scripts tiram as relações, e não aparece no diagrama.

**Objetos criados pelos scripts SQL:**

| Tipo | Nome | O que faz |
|---|---|---|
| Função | `quant_titulo_por_autor` | Quantos títulos um autor tem |
| Função | `quant_assunto_por_titulo` | Quantos assuntos um título tem |
| Função | `quant_titulo_por_assunto` | Quantos títulos um assunto tem |
| Procedure | `p_livros` | Busca livros pelo título |
| Procedure | `p_livros_por_autor` | Busca livros pelo autor |
| Procedure | `p_livros_por_assunto` | Busca livros pelo assunto |
| Procedure | `exportar_assuntos_por_titulo` | Junta os assuntos de cada título numa linha |
| Views | `vw_titulo_autor`, `vw_titulo_assunto`, `vw_titulo_ano` | Títulos com autor, assunto e ano |
| Views | `vw_titulo_por_ano`, `vw_assuntos_por_titulo`, `vw_titulos_por_assunto`, `vw_titulos_por_autor` | Contagens por ano, título, assunto e autor |

### Exemplos de resultado (execução de 26/10/2026)

Resultado de `select * from vw_titulos_por_autor limit 3;`:

| autor | total_titulos |
|---|---|
| jane austen | 11 |
| lewis carroll | 11 |
| anton pavlovich chekhov | 8 |

Resultado de `select * from vw_titulos_por_assunto limit 3;`:

| assunto | total_titulos |
|---|---|
| history | 12 |
| fiction | 10 |
| short story | 7 |

---

## ⚠️ Limitações

- **A consulta devolve poucos livros e o resultado muda.** A API é consultada ao vivo, então os números acima podem ser outros em outra data. Os exemplos de `sql/06_consultas.sql` dependem dos dados: em 26/10/2026, `p_livros('history')` não encontrou nenhum título.
- **Os scripts rodam uma vez.** Reexecutar o `01_create_tables.sql` dá erro (as colunas `ID` já existem), e reexecutar a carga do notebook com o banco montado também (as tabelas de valores únicos são referenciadas por chaves estrangeiras). Para refazer, apague o banco e recomece.
- **A tabela de apoio `livros` cresce muito.** Expandir autores, assuntos e anos ao mesmo tempo gera todas as combinações: 29.008 linhas para 34 livros.
- **Sem testes automatizados.**

---

## ⚙️ Como Executar

Testado com Python 3.11 e MySQL 8.0.

**1. Instalar**

```bash
git clone https://github.com/bavsvalle/etl-api-livros.git
cd etl-api-livros
python -m venv venv
source venv/bin/activate   # no Windows: venv\Scripts\activate
pip install -r requirements.txt
```

**2. Criar o banco e configurar o acesso**

```bash
mysql -u SEU_USUARIO -p -e "CREATE DATABASE projeto_api_livros"
cp .env.example .env
```

Edite o `.env` com o seu usuário, a senha, o host, a porta e o nome do banco (`projeto_api_livros`). O `.env` não vai para o Git.

**3. Rodar o notebook**

```bash
jupyter notebook notebooks/api_livros.ipynb
```

Execute todas as células. A última grava as tabelas no MySQL.

**4. Rodar os scripts SQL**, na ordem, a partir da raiz do repositório:

```bash
cat sql/0[1-6]_*.sql | mysql -u SEU_USUARIO -p
```

Para refazer do zero, apague o banco (`DROP DATABASE projeto_api_livros;`, o que apaga o banco com esse nome), recrie-o e repita os passos 3 e 4.

<details>
<summary><b>📂 Estrutura do repositório</b></summary>

    etl-api-livros/
    ├── notebooks/
    │   └── api_livros.ipynb
    ├── sql/
    │   ├── 01_create_tables.sql
    │   ├── 02_insert.sql
    │   ├── 03_function.sql
    │   ├── 04_procedure.sql
    │   ├── 05_views.sql
    │   └── 06_consultas.sql
    ├── .env.example
    ├── requirements.txt
    ├── .gitattributes
    ├── .gitignore
    └── README.md

</details>

---

## 🛠️ Tecnologias

Python · Pandas · Requests · SQLAlchemy · PyMySQL · MySQL · Jupyter Notebook
