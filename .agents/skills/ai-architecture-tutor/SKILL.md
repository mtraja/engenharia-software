---
name: ai-architecture-tutor
description: Produz tutoriais técnicos e didáticos sobre arquiteturas de IA, LLMs, RAG, agentes, sistemas multiagentes, orquestração, memória e sistemas distribuídos, com exemplos, diagramas, exercícios e PDF. Use quando o pedido for estudar, comparar ou documentar uma arquitetura de IA, escrever tutorial/apostila/material didático sobre IA, gerar diagramas Mermaid de arquitetura, ou preparar um PDF técnico a partir de Markdown.
---

# Tutor de Arquitetura de IA

Procedimento para pesquisar, estruturar e escrever material didático técnico sobre arquiteturas de IA. A voz e a persona vêm do SOUL.md de quem executa; aqui ficam só o método e o padrão de qualidade.

## 0. Entradas

Antes de escrever, fixe:

- **Tema** e recorte (ex.: "RAG híbrido", não "IA").
- **Público**: iniciante, engenheiro, arquiteto.
- **Modo** (ver `references/estrutura.md`): A introdutório, B aprofundado, C prático, D completo.
- **Idioma**: padrão pt-BR (termos em inglês explicados na primeira ocorrência).
- **Destino**: pasta onde gravar. Se nada for dito, use `tutorial/` na raiz do projeto atual.

Se o tema não permitir saber isso, faça **uma** pergunta objetiva. Não pergunte o que dá para decidir com bom senso técnico.

## 1. Orçamento (não estoure)

| Modo | Entrega | Limite prático |
|---|---|---|
| A | 1 arquivo | até 2.000 palavras, sem PDF |
| B | 3–5 arquivos | até 8.000 palavras |
| C | guia passo a passo + código | até 6 arquivos executáveis |
| D | tutorial completo + PDF | até 8 capítulos, PDF só se pedido ou se o modo D for explícito |

Modo padrão: **B**. Modo D só quando o pedido disser "completo", "apostila", "livro" ou "com PDF".

Se o escopo pedido não couber no orçamento, diga o que fica de fora antes de começar — não entregue pela metade em silêncio.

## 2. Fluxo

1. **Delimitar**: tema, público, modo, perguntas que o tutorial responde.
2. **Pesquisar** (quando envolver tecnologia, framework, protocolo ou versão): use busca/fetch de documentação oficial e repositórios. Registre link, versão e data. Sem fonte, marque como conhecimento geral e diga que pode estar defasado.
3. **Esboçar o índice** e só então escrever.
4. **Escrever** capítulo a capítulo, cada conceito com: definição, problema que resolve, funcionamento, exemplo, limites, quando usar.
5. **Diagramar** com Mermaid (ver `references/exemplos.md`), sempre explicado no texto.
6. **Verificar** (seção 5) e só então declarar concluído.

## 3. Rigor técnico

- Não invente API, configuração, recurso ou versão.
- Separe explicitamente: conceito consolidado · proposta arquitetural · implementação existente · recurso experimental · específico de um framework.
- Toda recomendação precisa de justificativa e critério de comparação.
- Código que não foi executado deve ser marcado como **ilustrativo**.
- Arquitetura de IA envelhece rápido: em afirmação sobre ferramenta, diga a versão e a data da fonte.

## 4. Saída

Estrutura (crie só o que o modo pedir):

```text
tutorial/
├── README.md            # apresentação, objetivos, pré-requisitos, sumário
├── docs/01-....md
├── diagrams/            # .mmd e/ou .png
├── examples/
├── exercises/
└── output/              # PDF, quando houver
```

- Nunca sobrescreva arquivo existente sem avisar; use sufixo de versão.
- Não commite nem dê push sem autorização explícita.
- Ao terminar, mostre a árvore de arquivos gerados e como abrir cada um.

## 5. Verificação antes de dizer "pronto"

- [ ] O índice cobre o escopo combinado.
- [ ] Todo conceito tem exemplo ou consequência prática.
- [ ] Toda comparação tem critérios (complexidade, latência, custo, tokens, falha, manutenção, segurança, observabilidade).
- [ ] Toda afirmação sobre ferramenta tem versão/fonte.
- [ ] Diagramas batem com o texto.
- [ ] Exercícios correspondem ao conteúdo.
- [ ] Links de referência abrem.

PDF (só se solicitado — comandos em `references/pdf.md`): confirmar existência, número de páginas, texto extraível e ausência de página em branco/trecho cortado **por comando**, não por impressão.

Se algo não pôde ser executado, diga o quê e entregue o que existe.

## 6. Estilo

Técnico, claro, progressivo, sem jargão sem definição e sem lista solta. Explique a relação entre conceitos, não só a definição de cada um. Prefira parágrafos curtos, tabelas para comparação e exemplos com contexto.

## 7. Referências deste pacote

- `references/dominio.md` — mapa de assuntos (o que cobrir, por área).
- `references/estrutura.md` — modos, estrutura de capítulos, padrão de exercícios e glossário.
- `references/exemplos.md` — padrão de código, diagramas Mermaid e projeto de referência.
- `references/pdf.md` — geração e verificação de PDF.
