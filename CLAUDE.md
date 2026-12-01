# Segundo Cérebro — Schema

Este repositório é um vault do Obsidian no padrão "LLM Wiki" de Andrej Karpathy,
com o layout do plugin [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian).
Você (o agente) é o mantenedor do wiki: lê as fontes, escreve e atualiza as páginas,
mantém os links, o índice e o log. O humano cura as fontes, faz perguntas e decide
o que importa. Este arquivo é o schema: ele evolui junto com o wiki — quando uma
convenção mudar na prática, atualize-o.

## As três camadas

| Camada | Onde | Quem escreve | Regra |
|---|---|---|---|
| Fontes brutas | `inbox/` → `.raw/` | Humano | Imutável. Leia, nunca edite nem apague. |
| Wiki | `wiki/` | Agente | Você é o dono. O humano lê; você mantém. |
| Schema | `CLAUDE.md` | Ambos | Mude só com o aval do humano. |

## Estrutura

```
inbox/               entrada: o humano solta aqui o que quer processar
.raw/                cópia imutável de cada fonte já ingerida
.raw/assets/         imagens e anexos das fontes
wiki/index.md        catálogo de todas as páginas — ponto de entrada de toda consulta
wiki/log.md          histórico de operações, mais recente primeiro
wiki/hot.md          contexto recente e curto, para retomar na próxima sessão
wiki/overview.md     síntese estável de todo o wiki
wiki/sources/        uma página de resumo por fonte ingerida
wiki/entities/       pessoas, empresas, produtos, projetos, lugares
wiki/concepts/       ideias, frameworks, métodos, definições
wiki/questions/      respostas, comparações e análises que valem ser guardadas
wiki/canvases/       mapas visuais em JSON Canvas (.canvas)
.vault-meta/         estado de execução do plugin — ignorado pelo git
```

`.raw/` começa com ponto e por isso não aparece no Obsidian: as fontes brutas não
poluem o grafo. O que está em `inbox/` só sai de lá quando o humano remover.

## Ferramentas

Se o plugin `claude-obsidian` estiver instalado, use as skills dele para as
operações (`/claude-obsidian:wiki-ingest`, `wiki-query`, `wiki-lint`, `save`):
elas aplicam as mesmas regras com transações e verificação. Sem o plugin, use
`/ingest`, `/query` e `/lint` deste repositório, que seguem os fluxos abaixo.

Para sintaxe do Obsidian (callouts, embeds, properties, Bases, JSON Canvas), use
as skills oficiais do plugin `obsidian` quando disponíveis.

## Convenções de página

- Nome do arquivo é o título da página: `wiki/concepts/Custo de aquisição.md`.
  Títulos são únicos em todo o wiki.
- Texto em português. Termos técnicos consagrados ficam no idioma original.
- Links internos no formato Obsidian: `[[Custo de aquisição]]` ou
  `[[Custo de aquisição|CAC]]`. Trechos: `[[Página#Seção]]`. Anexos: `![[arquivo.png]]`.
- Toda página começa com frontmatter YAML plano:

```yaml
---
type: concept            # source | entity | concept | question | comparison | overview | meta
title: Custo de aquisição
status: developing       # seed | developing | evergreen | answered | provisional | contested | deprecated
created: AAAA-MM-DD
updated: AAAA-MM-DD
tags:
  - marketing
aliases: []
---
```

- Páginas `type: source` trazem também `raw: .raw/arquivo-original.ext`, além de
  `author`, `published` e `url` quando existirem.
- Toda afirmação factual aponta para a página da fonte: `(fonte: [[Título da fonte]])`.
- Números, datas e citações diretas são escritos exatamente como estão na fonte.
  Localize o valor na fonte antes de escrevê-lo; se não achar, não o escreva com precisão.
- Contradições entre fontes não são resolvidas em silêncio. Mantenha as duas
  versões num callout `> [!warning] Contestado`, com as fontes de cada lado, e
  marque a página como `status: contested`. Afirmação superada por fonte mais
  nova fica registrada com `> [!note] Desatualizado (AAAA-MM-DD)`.
- Separe o que a fonte diz do que é inferência sua. Inferência vai marcada como tal.
- Uma página por assunto. Antes de criar, procure no índice e por busca de texto.
- Só crie links que ajudem o leitor a navegar; não invente backlinks para deixar
  o grafo simétrico.

## Operações

### Ingest — processar uma fonte nova

Disparado quando o humano solta algo em `inbox/` e pede para processar.
Padrão: uma fonte por vez, com o humano acompanhando.

1. Leia a fonte inteira. Se houver imagens, leia o texto primeiro e as imagens depois.
2. Copie a fonte para `.raw/` com o nome `AAAA-MM-DD-titulo-em-kebab-case.ext`
   (data de publicação; sem data, omita o prefixo). Nunca sobrescreva um arquivo
   existente em `.raw/`. Deixe o original em `inbox/`.
3. Faça a triagem: procure no wiki as entidades e conceitos da fonte e diga se ela
   traz conteúdo **novo**, **atualiza** páginas existentes, **contesta** algo ou
   **não acrescenta nada**. Neste último caso, registre no log e pare.
4. Apresente ao humano os pontos principais e ajuste a ênfase conforme a conversa.
5. Crie a página de resumo em `wiki/sources/`.
6. Atualize ou crie as páginas de entidades e conceitos tocadas pela fonte. Uma
   fonte costuma mexer em 10 a 15 páginas. Integre a informação nova ao texto
   existente — não empilhe parágrafos soltos no fim.
7. Marque onde a fonte contradiz ou supera o que o wiki dizia.
8. Revise `wiki/overview.md` se a síntese geral mudou.
9. Atualize `wiki/index.md`, `wiki/hot.md` e `wiki/log.md`.

### Query — responder a uma pergunta

1. Leia `wiki/index.md` e faça também uma busca de texto no wiki, com os termos
   da pergunta e sinônimos. Só diga que o wiki não cobre o assunto depois das duas.
2. Responda com base no wiki, citando as páginas usadas. Só recorra a `.raw/`
   quando o wiki não bastar — e, nesse caso, corrija a lacuna no wiki.
3. Se o wiki não tem a resposta, diga isso; não complete com conhecimento geral
   sem avisar.
4. Se a resposta tiver valor duradouro, proponha salvá-la em `wiki/questions/`
   (`type: question` ou `comparison`). Se aceito, atualize índice, hot e log.
   Consultas simples não escrevem arquivos.

### Lint — checagem de saúde

Rodar periodicamente, ou quando o humano pedir.

Corrija sozinho o que for mecânico:

- páginas fora do índice e entradas do índice sem página;
- links quebrados com um único destino óbvio;
- frontmatter faltando ou fora do formato.

Relate, sem corrigir, o que exige julgamento:

- contradições entre páginas e afirmações superadas sem marcação;
- números, datas e citações que não batem com a fonte em `.raw/`;
- páginas órfãs, sem links de entrada;
- conceitos ou entidades citados várias vezes mas sem página própria;
- arquivos em `inbox/` ou `.raw/` ainda não ingeridos;
- lacunas que uma nova fonte ou busca poderia preencher.

Termine com sugestões de perguntas e fontes novas, e registre no log.

## Páginas especiais

**`wiki/index.md`** — catálogo por tipo (Fontes, Entidades, Conceitos, Perguntas).
Uma linha por página: `- [[Título]] — resumo em uma linha`. Todo link precisa
resolver. Atualizado sempre que uma página é criada, renomeada ou removida.

**`wiki/log.md`** — uma entrada por operação concluída, a mais recente no topo,
com cabeçalho fixo e uma lista curta das páginas criadas ou alteradas:

```
## [AAAA-MM-DD] ingest | Título da fonte
## [AAAA-MM-DD] query | Pergunta salva
## [AAAA-MM-DD] lint | N problemas, M corrigidos
```

`grep "^## \[" wiki/log.md | head -5` mostra as últimas operações. Entradas
antigas não são reescritas.

**`wiki/hot.md`** — até uma tela de contexto recente: o que mudou por último,
frentes em andamento, perguntas em aberto. Reescrito a cada operação, não é
transcrição. Leia-o no início de cada sessão. Nada de segredos nem de afirmações
sem a mesma ressalva que têm na página de origem.

**`wiki/overview.md`** — síntese estável dos temas do wiki e de como se conectam.
Muda bem menos que o hot.

## Git

O vault é um repositório git: cada ingest, lint ou pergunta salva vira um commit
com mensagem descritiva. Só faça commit e push quando o humano pedir ou já tiver
combinado esse fluxo.
