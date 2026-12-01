# Segundo Cérebro

Vault do Obsidian mantido por um agente de IA, no padrão
[LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
de Andrej Karpathy.

A ideia: em vez de o modelo reler os documentos brutos a cada pergunta, ele
compila o conhecimento uma vez num wiki de arquivos markdown interligados e o
mantém atualizado. Cada fonte nova e cada boa pergunta deixam o wiki mais rico.
Você cura as fontes e faz as perguntas; o agente resume, cruza referências,
arquiva e mantém tudo consistente.

> "Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase."

## Como está organizado

| Pasta | O que é |
|---|---|
| `inbox/` | Onde você solta o que quer processar. |
| `.raw/` | Cópia imutável de cada fonte ingerida. Oculta no Obsidian. |
| `wiki/` | O wiki, escrito e mantido pelo agente. |
| `CLAUDE.md` | O schema: regras, convenções e fluxos que o agente segue. |

O layout é o do plugin [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian),
então o vault funciona com ou sem ele.

## Primeiros passos

1. Clone o repositório e abra a pasta como vault no [Obsidian](https://obsidian.md).
2. Abra o Claude Code na mesma pasta.
3. Solte 5 notas em `inbox/` e rode `/ingest` para cada uma.
4. Abra a visão de grafo do Obsidian e comece por `wiki/index.md`.

## Uso diário

- **Adicionar uma fonte:** arquivo em `inbox/`, depois `/ingest inbox/arquivo.md`.
- **Perguntar:** `/query sua pergunta`. A resposta vem do wiki, com citações, e
  pode ser salva de volta em `wiki/questions/`.
- **Revisar:** `/lint` de tempos em tempos, para achar contradições, páginas
  órfãs e lacunas.

## Plugins

`.claude/settings.json` já registra os dois marketplaces abaixo e ativa o
plugin oficial do Obsidian.

**[obsidian-skills](https://github.com/obsidianmd/obsidian-skills)** — skills
oficiais do Obsidian para Markdown, Bases, JSON Canvas e a CLI. Já ativado; o
Claude Code pede confirmação na primeira vez que você abrir a pasta.

**[claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian)** — skills
de ingest, consulta, lint e captura com transações e verificação de fontes.
Instala hooks de início e fim de sessão, por isso fica como passo manual:

```bash
claude plugin install claude-obsidian@agricidaniel-claude-obsidian
```

Depois de instalar, peça ao Claude para rodar o `adopt` do plugin neste vault:
ele propõe os arquivos de metadados que faltam (`.claude-obsidian.json`,
`.raw/.manifest.json`, ledgers) sem tocar no que já existe. A partir daí, use
`/claude-obsidian:wiki-ingest`, `wiki-query`, `wiki-lint` e `save`.

## Outras ferramentas da mesma família

Alternativas e complementos ao fluxo acima; nenhuma é necessária.

| Repositório | Para quê |
|---|---|
| [Astro-Han/karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki) | O mesmo padrão como uma única Agent Skill, para Claude Code, Cursor e Codex. Usa `raw/` e `wiki/` por tópico. |
| [nashsu/llm_wiki](https://github.com/nashsu/llm_wiki) | App desktop que transforma uma pasta de documentos em wiki. |
| [atomicstrata/llm-wiki-compiler](https://github.com/atomicstrata/llm-wiki-compiler) | Compilador de linha de comando: fontes brutas entram, wiki interligado sai. |
| [basicmachines-co/basic-memory](https://github.com/basicmachines-co/basic-memory) | Servidor MCP que dá memória persistente às conversas, em arquivos markdown. |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | Memória de longo prazo para agentes, baseada em grafo. |

## Dicas

- O [Obsidian Web Clipper](https://obsidian.md/clipper) salva artigos da web em
  markdown; aponte-o para `inbox/`.
- `grep "^## \[" wiki/log.md | head -5` mostra as últimas operações.
