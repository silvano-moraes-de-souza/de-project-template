# Regras de README

Todo repositório deste perfil tem um README que um líder técnico consegue avaliar em 30 segundos e um recrutador consegue passar os olhos em 10. Um README só está pronto quando todos os itens abaixo são verdade.

## Obrigatório, nesta ordem

| # | Elemento | Regra |
|---|---|---|
| 1 | Banner animado | `docs/assets/banner.svg` (ou `docs/banner.svg`), 1280x360, feito com `scripts/animated_banner.py` ou à mão no mesmo estilo. O lado direito mostra o que o projeto faz (um chat, uma rota, um esquema, um dashboard). Só SVG + CSS/SMIL: o GitHub remove JavaScript. |
| 2 | Badges | Status de CI, linguagem/runtime, ferramentas principais, licença. Apenas ferramentas que o código realmente usa. |
| 3 | Tagline | Uma frase em blockquote: o que faz e para quem. |
| 4 | Painel de destaques | Uma `<table>` com 3 ou 4 números. Cada número vem de `results/*.json`, de um script versionado ou de dados de produção que possam ser apontados. |
| 5 | Linha de conteúdo | Links para as seções abaixo. |
| 6 | Problema | Por que isso existe, em palavras simples. |
| 7 | Arquitetura | Um diagrama mermaid ou uma imagem do fluxo. |
| 8 | Quickstart | Comandos que funcionam num clone limpo. |
| 9 | Resultados | Tabelas e pelo menos um gráfico ou screenshot gerado a partir de saída real. |
| 10 | Como funciona | As partes não óbvias. |
| 11 | Decisões de engenharia | Tabela: escolha, alternativa, motivo. |
| 12 | Testes | O que é testado e como rodar. |
| 13 | Limitações | O que ainda não faz. Com honestidade. |
| 14 | Estrutura do projeto | Árvore das pastas principais. |
| 15 | Autor | Nome, LinkedIn, portfólio. Repositórios da série também apontam o hub. |

## Nunca

- Um número que não foi medido. Nada de "97% de acurácia", nada de "3x mais rápido" sem o arquivo que prova.
- Screenshots de uma interface preenchida com dados inventados apresentados como reais. Dados de demonstração são identificados como demonstração.
- Segredos, números de telefone, nomes reais de clientes ou URLs internas.
- Um banner ou gráfico que só existe localmente: faça commit do arquivo para o qual o README aponta.
- Vestígios de ferramentas de IA: linhas `Co-Authored-By` ou "Generated with" em commits, arquivos de configuração de agentes (`CLAUDE.md`, `AGENTS.md`, `.claude/`, `.cursor/`), pastas de memória de agentes ou relatórios gerados.
- Travessões em ou en, palavras de enchimento (seamless, robust, leverage, comprehensive, crucial, utilize...) e emoji decorativo em texto, logs ou mensagens de commit. Escreva como um engenheiro fala.

## Checklist antes do push

```text
[ ] o banner anima no navegador (abra o SVG cru)
[ ] todo número do painel tem um arquivo de origem
[ ] pelo menos uma imagem ou gráfico de saída real
[ ] quickstart executado num clone limpo
[ ] links resolvem (banner, gráficos, badges)
```
