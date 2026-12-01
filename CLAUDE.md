# Segundo Cérebro — Schema

Este repositório é um segundo cérebro no padrão "LLM Wiki" de Andrej Karpathy.
Você (o agente) é o mantenedor do wiki: lê as fontes, escreve e atualiza as páginas,
mantém os links, o índice e o log. O humano cura as fontes, faz perguntas e decide
o que importa. Este arquivo é o schema: ele evolui junto com o wiki — quando uma
convenção mudar na prática, atualize-o.

## As três camadas

| Camada | Onde | Quem escreve | Regra |
|---|---|---|---|
| Fontes brutas | `raw/` | Humano | Imutável. Leia, nunca edite, mova ou apague. |
| Wiki | `wiki/` | Agente | Você é o dono. O humano lê; você mantém. |
| Schema | `CLAUDE.md` | Ambos | Mude só com o aval do humano. |

## Estrutura

```
raw/                 fontes originais (artigos, PDFs, transcrições, notas, dados)
raw/assets/          imagens e anexos das fontes
wiki/index.md        catálogo de todas as páginas — ponto de entrada de toda consulta
wiki/log.md          registro cronológico, só acréscimo
wiki/overview.md     visão geral e síntese atual de todo o wiki
wiki/sources/        uma página de resumo por fonte ingerida
wiki/entities/       pessoas, empresas, produtos, projetos, lugares
wiki/concepts/       ideias, frameworks, métodos, temas
wiki/syntheses/      análises, comparações e respostas que valem ser guardadas
```

## Convenções de página

- Nome de arquivo em `kebab-case`, sem acentos: `wiki/concepts/custo-de-aquisicao.md`.
- Texto em português. Termos técnicos consagrados ficam no idioma original.
- Links internos no formato Obsidian: `[[custo-de-aquisicao]]` ou
  `[[custo-de-aquisicao|CAC]]`. Nomes de arquivo são únicos em todo o wiki.
- Toda página começa com frontmatter:

```yaml
---
title: Título legível
type: source | entity | concept | synthesis
tags: [tag1, tag2]
sources: [nome-da-pagina-de-fonte]   # páginas em wiki/sources/ que sustentam o conteúdo
created: AAAA-MM-DD
updated: AAAA-MM-DD
---
```

- Páginas de fonte (`type: source`) trazem também `raw: raw/arquivo-original.ext`,
  além de `author`, `date` e `url` quando existirem.
- Toda afirmação factual aponta para a fonte: `(fonte: [[nome-da-fonte]])`.
- Contradições entre fontes não são resolvidas em silêncio. Registre as duas versões
  numa seção `## Contradições` da página afetada, com as fontes de cada lado.
- Separe o que a fonte diz do que é inferência sua. Inferência vai marcada como tal.
- Uma página por assunto. Antes de criar, procure no índice se ela já existe.
- Toda página tem pelo menos um link de entrada (vindo do índice e, idealmente,
  de outra página).

## Operações

### Ingest — processar uma fonte nova

Disparado quando o humano adiciona algo em `raw/` e pede para processar.
Padrão: uma fonte por vez, com o humano acompanhando.

1. Leia a fonte inteira. Se houver imagens, leia o texto primeiro e as imagens depois.
2. Apresente ao humano os pontos principais e o que parece mais relevante; ajuste
   a ênfase conforme a conversa.
3. Crie a página de resumo em `wiki/sources/`.
4. Atualize ou crie as páginas de entidades e conceitos tocadas pela fonte. Uma
   fonte costuma mexer em 10 a 15 páginas. Integre a informação nova ao texto
   existente — não empilhe parágrafos soltos no fim.
5. Sinalize onde a fonte contradiz ou supera o que o wiki dizia.
6. Revise `wiki/overview.md` se a síntese geral mudou.
7. Atualize `wiki/index.md`.
8. Acrescente a entrada em `wiki/log.md`, listando as páginas criadas e alteradas.

### Query — responder a uma pergunta

1. Leia `wiki/index.md` primeiro e, a partir dele, as páginas relevantes.
2. Responda com base no wiki, citando as páginas usadas. Só recorra a `raw/` quando
   o wiki não bastar — e, nesse caso, corrija a lacuna no wiki.
3. Se o wiki não tem a resposta, diga isso; não complete com conhecimento geral
   sem avisar.
4. Se a resposta tiver valor duradouro (comparação, análise, conexão nova),
   proponha salvá-la em `wiki/syntheses/` e, se aceito, atualize o índice.
5. Registre a consulta em `wiki/log.md`.

### Lint — checagem de saúde

Rodar periodicamente, ou quando o humano pedir. Procure:

- contradições entre páginas;
- afirmações superadas por fontes mais recentes;
- páginas órfãs, sem links de entrada;
- conceitos ou entidades citados várias vezes mas sem página própria;
- links quebrados e referências cruzadas faltando;
- páginas fora do índice, ou entradas do índice sem página;
- lacunas que uma nova fonte ou busca poderia preencher.

Apresente um relatório, corrija o que for mecânico, pergunte sobre o que exigir
julgamento, sugira perguntas e fontes novas, e registre no log.

## index.md

Catálogo por categoria (Fontes, Entidades, Conceitos, Sínteses). Uma linha por página:

```
- [[nome-da-pagina]] — resumo em uma linha
```

Atualizado em todo ingest e sempre que uma página for criada, renomeada ou removida.

## log.md

Só acréscimo, entradas novas no fim. Cabeçalho sempre no mesmo formato, para ser
filtrável com `grep "^## \[" wiki/log.md | tail -5`:

```
## [AAAA-MM-DD] ingest | Título da fonte
## [AAAA-MM-DD] query | Pergunta resumida
## [AAAA-MM-DD] lint | Resumo do resultado
```

Abaixo do cabeçalho, uma lista curta do que foi criado ou alterado.

## Git

O wiki é um repositório git: cada ingest, lint ou síntese salva vira um commit
com mensagem descritiva. Só faça commit e push quando o humano pedir ou já tiver
combinado esse fluxo.
