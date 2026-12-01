# Segundo Cérebro

Base de conhecimento pessoal mantida por um agente de IA, no padrão
[LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
de Andrej Karpathy.

A ideia: em vez de o modelo reler os documentos brutos a cada pergunta, ele
compila o conhecimento uma vez num wiki de arquivos markdown interligados e o
mantém atualizado. Cada fonte nova e cada boa pergunta deixam o wiki mais rico.
Você cura as fontes e faz as perguntas; o agente resume, cruza referências,
arquiva e mantém tudo consistente.

## Como está organizado

| Pasta | O que é |
|---|---|
| `raw/` | Suas fontes originais. O agente lê, nunca altera. |
| `wiki/` | O wiki, escrito e mantido pelo agente. |
| `CLAUDE.md` | O schema: regras, convenções e fluxos que o agente segue. |

## Como usar

1. **Adicionar uma fonte.** Coloque o arquivo em `raw/` (artigo em markdown, PDF,
   transcrição, nota) e rode `/ingest raw/arquivo.md`.
2. **Perguntar.** Rode `/query sua pergunta`. A resposta vem do wiki, com citações,
   e pode ser salva de volta como página.
3. **Revisar.** De tempos em tempos, rode `/lint` para achar contradições, páginas
   órfãs e lacunas.

Os três comandos funcionam no Claude Code. Em outro agente, basta pedir em
linguagem natural — o fluxo está descrito em `CLAUDE.md`.

## Lendo o wiki

Abra a pasta do repositório como um vault no [Obsidian](https://obsidian.md).
Os links `[[...]]` e a visão de grafo funcionam direto. Comece por
`wiki/index.md` e `wiki/overview.md`.

Dicas:

- O [Obsidian Web Clipper](https://obsidian.md/clipper) salva artigos da web em
  markdown direto em `raw/`.
- Aponte a pasta de anexos do Obsidian para `raw/assets/`, para as imagens das
  fontes ficarem locais.
- `grep "^## \[" wiki/log.md | tail -5` mostra as últimas atividades.
