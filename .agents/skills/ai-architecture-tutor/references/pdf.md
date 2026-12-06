# PDF — geração e verificação

Só gere PDF quando o pedido for explícito (modo D, "com PDF", "apostila").

## Antes de gerar

```bash
python3 -c 'import reportlab; print(reportlab.Version)'
which pdfinfo pdftotext mmdc
```

- Sem `reportlab`: instale com `pip install reportlab` só se o ambiente permitir; caso contrário, entregue o Markdown e diga o que faltou.
- Cada comando que não existir é reportado; não simule resultado.

## Geração

- `reportlab.platypus` para documentos textuais (capa, sumário, seções, tabelas, código).
- A4, margens de 2 cm, fonte de corpo 10–11 pt, código em monoespaçada 8–9 pt com fundo claro.
- Sumário com números de página reais; rodapé com número e título curto.
- Diagramas: PNG em 300 dpi quando não houver vetor.
- Código nunca cortado: quebra de linha ou fonte menor, nunca corte silencioso.

## Verificação obrigatória (por comando, antes de declarar sucesso)

```bash
pdfinfo output/tutorial.pdf | grep -E 'Pages|Page size|File size'
pdftotext output/tutorial.pdf - | head -50
pdftotext output/tutorial.pdf - | wc -w
```

Confira:

- [ ] arquivo existe e tem tamanho plausível
- [ ] `Pages` maior que zero e coerente com o sumário
- [ ] texto extraível (não é imagem) e com o título correto
- [ ] sem página em branco inesperada
- [ ] trechos de código legíveis no texto extraído
- [ ] sumário presente e com páginas que existem

Se qualquer item falhar: conserte e repita. Se não der para consertar, entregue o Markdown e explique o defeito — nunca diga "PDF gerado com sucesso" sem esses comandos.

## Fallback

Sem `reportlab` e sem permissão de instalação: gere HTML estilizado para impressão (`@media print`, A4) e informe que o PDF pode ser produzido a partir dele. Marque isso como alternativa, não como PDF entregue.
