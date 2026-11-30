<p align="center">
  <img src="docs/assets/banner.svg" alt="Project Template" width="100%">
</p>

<p align="center">
  <a href="https://github.com/silvano-moraes-de-souza/de-project-template/actions/workflows/ci.yml"><img src="https://github.com/silvano-moraes-de-souza/de-project-template/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/python-3.11%2B-2a78d6" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/license-MIT-52514e" alt="MIT">
  <a href="https://github.com/silvano-moraes-de-souza/30-days-data-eng"><img src="https://img.shields.io/badge/30%20dias-dia%20XX-0b0b0b" alt="30 Dias de Dados e Engenharia de Software"></a>
</p>

> Layout inicial da série 30 Dias de Dados e Engenharia de Software

<!-- template-only:start -->
## Como usar este template

Todo projeto da série começa daqui. Um comando cria o repositório com o pacote renomeado, o README preenchido, o banner renderizado e o primeiro commit feito:

```bash
uv run python scripts/new_project.py ../ecommerce-data-pipeline \
  --day 1 --title "E-commerce Data Pipeline" \
  --tagline "Batch ETL from raw orders to a PostgreSQL star schema" \
  --stack Python PostgreSQL Docker
```

O que vem junto:

| Peça | Onde |
|---|---|
| Harness de benchmark (tempo de parede, pico de RSS, dados da máquina, sha do git) | `bench/harness.py` |
| Renderizador de gráficos para o JSON do benchmark | `bench/plot.py` |
| Banner animado (SVG + CSS, sem JavaScript, renderiza no GitHub); troque `--scene` por uma que mostre o projeto | `scripts/animated_banner.py` |
| Regras de README que todo projeto precisa cumprir | [`docs/README_RULES.md`](docs/README_RULES.md) |
| CI: ruff + pytest em Python 3.11 a 3.13, build Docker | `.github/workflows/ci.yml` |
| Dependabot, templates de issue e de PR | `.github/` |
| Imagem Docker com uv e usuário não-root | `Dockerfile` |

O que `bench/plot.py` produz a partir de um JSON de benchmark (aqui, do shopflow-datagen):

![Exemplo de gráfico do bench/plot.py](https://raw.githubusercontent.com/silvano-moraes-de-souza/shopflow-datagen/main/docs/assets/throughput_by_scale_rows_per_s.png)

Esta seção é removida dos projetos gerados.
<!-- template-only:end -->

<!-- Uma ou duas frases: quem tem o problema e o que quebra sem isso. -->

## Problema

<!-- A situação concreta. Números só se vierem de uma fonte ou de uma execução. -->

## Solução

<!-- O que este projeto faz a respeito, em termos simples. -->

## Arquitetura

```mermaid
flowchart LR
    A[Source] --> B[Process] --> C[Sink]
```

## Stack técnica

| Camada | Escolha | Motivo |
|---|---|---|
| Linguagem | Python 3.11+ | |

## Quickstart

```bash
uv sync
uv run pytest
```

Com Docker:

```bash
docker compose up --build
```

## Resultados

<!-- Todo número aqui vem de results/*.json. Aponte o arquivo. Se não houve ganho, diga isso. -->

| Métrica | Valor | Fonte |
|---|---:|---|
| | | `results/<name>.json` |

![benchmark](docs/assets/<name>_median_s.png)

Reproduza com `uv run python -m bench.<script>`.

## Como funciona

## Estrutura do projeto

```
src/project_template/   código da aplicação
tests/                  suíte de testes com pytest
bench/                  harness e scripts de benchmark
results/                saída bruta do benchmark (JSON, versionada)
docs/assets/            gráficos e imagens gerados a partir de results/
```

## Decisões de engenharia

| Decisão | Alternativas consideradas | Motivo |
|---|---|---|
| | | |

## Trade-offs e limitações

## Próximos passos

## Parte da série

Este é o dia XX de [30 Dias de Dados e Engenharia de Software](https://github.com/silvano-moraes-de-souza/30-days-data-eng).
Anterior: <!-- link --> · Próximo: <!-- link -->

## Autor

Silvano Moraes de Souza · [GitHub](https://github.com/silvano-moraes-de-souza) · [Portfólio](https://silvanomsouza.vercel.app/)
