# Exemplos, código e diagramas

## Código

- Entradas e saídas explícitas.
- Tratamento de erro visível, não escondido.
- Limite de execução (timeout, retry, tokens) quando houver chamada de modelo ou rede.
- Segredos sempre por variável de ambiente.
- Nome consistente do começo ao fim do material.
- Pseudocódigo identificado como pseudocódigo; código não executado marcado como **ilustrativo**.

### Linguagem

- **Rust**: backend, orquestração, concorrência, sistemas distribuídos.
- **Python**: experimentação, integração com modelos e bibliotecas de IA.
- **TypeScript/React**: interface web e exemplos de frontend.

Não force a linguagem: se o problema pede outra, explique a escolha em uma frase.

### Progressão

1. Exemplo mínimo (o conceito em 20–40 linhas).
2. Exemplo intermediário (com erro, limite e configuração).
3. Implementação completa (estrutura de diretórios, contratos, testes).

## Diagramas

Ferramenta: **Mermaid**, dentro do Markdown. Cada diagrama tem uma frase antes (o que mostra) e uma depois (o que concluir).

### Sequência (fluxo de agentes)

```mermaid
sequenceDiagram
    participant U as Usuário
    participant S as Supervisor
    participant P as Planner
    participant A as Agente
    participant T as Ferramenta

    U->>S: Pedido
    S->>P: Planejar
    P-->>S: Plano
    S->>A: Delegar tarefa
    A->>T: Executar
    T-->>A: Resultado
    A-->>S: Entrega
    S-->>U: Resposta
```

### Arquitetura (componentes)

```mermaid
flowchart TD
    API[API] --> SUP[Supervisor]
    SUP --> PLAN[Planner]
    PLAN --> EXEC[Executor]
    EXEC --> RAG[RAG]
    EXEC --> MEM[Memória]
    EXEC --> BUS[Fila]
    MEM --> DB[(Banco)]
    BUS --> EXEC
```

Regras:

- Nome de nó igual ao termo usado no texto.
- Sem nó decorativo: cada caixa existe no texto.
- Diagrama grande vira dois diagramas, não um ilegível.
- Para PDF: gerar PNG com `mmdc` (mermaid-cli) quando disponível; declarar que o vetorial só existe se o pipeline existir.

## Projeto de referência

Quando o modo pedir (C ou D), o projeto inclui:

objetivo · requisitos · arquitetura · estrutura de diretórios · modelo de dados · contratos · fluxos · implementação · testes · observabilidade · segurança · roadmap

Diga claramente o que é protótipo didático e o que está pronto para produção.
