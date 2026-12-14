# SIGMINE-PR: processos minerários ativos do Paraná

Projeto em Python que lê o dataset público do SIGMINE/ANM (processos minerários ativos do Paraná, em KMZ), trata os dados, carrega em um banco PostgreSQL e prepara a análise estatística da **área dos processos por substância mineral**.

**Pergunta de pesquisa:** existe diferença significativa na distribuição da área dos processos minerários entre as substâncias minerais mais frequentes? A análise usa medidas de posição e variabilidade e o teste de Kruskal-Wallis.

## Dataset

- **Fonte original:** [SIGMINE - dados.gov.br](https://dados.gov.br/dados/conjuntos-dados/sistema-de-informacoes-geograficas-da-mineracao-sigmine)
- **Arquivo utilizado:** Processos minerários ativos - PR (KMZ)

Baixe o arquivo `.kmz` e coloque-o em `data/raw/`.

## Pré-requisitos

- Python 3.10 ou superior
- PostgreSQL (apenas para as etapas de carga no banco)

## Configuração do ambiente

### 1. Criar o ambiente virtual

Na raiz do projeto:

```bash
python -m venv .venv
```

### 2. Ativar o ambiente virtual

- **Linux / macOS:**
  ```bash
  source .venv/bin/activate
  ```
- **Windows (PowerShell):**
  ```powershell
  .venv\Scripts\Activate.ps1
  ```
- **Windows (CMD):**
  ```cmd
  .venv\Scripts\activate.bat
  ```

Com o ambiente ativo, o terminal mostra `(.venv)` no início da linha.

### 3. Instalar as dependências

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Dependências: `pandas`, `scipy`, `notebook`, `psycopg2-binary` e `python-dotenv`.

### 4. Desativar o ambiente (quando terminar)

```bash
deactivate
```

## Como executar

### Tratamento e análise estatística (notebook)

1. Coloque o `.kmz` em `data/raw/`.
2. Abra o notebook:
   ```bash
   jupyter notebook notebooks/01_tratamento.ipynb
   ```
3. Execute as células em ordem (*Run All*).

O notebook lê o arquivo mais recente de `data/raw/` e gera:

| Saída | Descrição |
|---|---|
| `data/processed/processos_minerarios_pr.csv` | Registros válidos, no formato da staging |
| `logs/registros_invalidos_<timestamp>.csv` | Registros rejeitados e o motivo |
| `data/processed/dataset_area_por_substancia.csv` | Área por processo nas 5 substâncias mais frequentes |

Regras de tratamento aplicadas:

- Textos como "DADO NÃO CADASTRADO" viram vazio.
- UF vazia vira `NA`; as UFs diferentes de PR são mantidas.
- O número do processo deve seguir o padrão `NNN.NNN/AAAA`.
- A área (`area_ha`) deve ser maior que 0.
- Duplicatas exatas são rejeitadas.
- A geometria é gravada como WKT.

Um mesmo processo pode ter vários polígonos, portanto `processo` não é único no CSV tratado. Na análise, a área de cada processo é a soma das áreas dos seus polígonos.

## Análise estatística

O notebook (seções 7 a 9) calcula, por substância:

- **Posição:** média, mediana e moda.
- **Variabilidade:** amplitude, variância, desvio-padrão, IQR e coeficiente de variação.
- **Teste de Kruskal-Wallis** (α = 0,05):
  - H₀: as distribuições de área são iguais entre as substâncias selecionadas.
  - H₁: pelo menos uma substância tem distribuição de área diferente das demais.

Parâmetros ajustáveis no notebook: `N_SUBSTANCIAS` (padrão 5), `UFS_ANALISE` (padrão: todas as UFs) e `ALPHA`.
