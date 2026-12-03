## 17. Integração com ferramentas SDD

### 17.1 Ferramentas disponíveis

O processo SDD pode utilizar duas ferramentas externas:

**GitHub Spec Kit**

Responsável pelo fluxo de especificação, planejamento e implementação de funcionalidades.

Artefatos e comandos:
- Constitution
- Specify
- Clarify
- Plan
- Checklist
- Tasks
- Analyze
- Implement
- Converge

**OpenSpec**

Responsável pela gestão evolutiva das especificações e das mudanças no sistema.

Artefatos e comandos:
- Explore
- Propose
- Apply
- Update
- Sync
- Archive
- Verify, quando habilitado

### 17.2 Seleção da metodologia

O Orchestrator deve identificar qual ferramenta utilizar antes de iniciar o trabalho.

Adotar as seguintes regras:

1. Para desenvolvimento de uma nova funcionalidade ou aplicação orientada a especificações, utilizar GitHub Spec Kit.
2. Para alterações incrementais em um sistema existente, utilizar OpenSpec.
3. Para correções de funcionalidades existentes, avaliar primeiro o impacto nas especificações e utilizar OpenSpec quando a mudança alterar o comportamento documentado.
4. Para mudanças arquiteturais abrangentes, avaliar o escopo e utilizar a ferramenta mais adequada.
5. Se o usuário solicitar explicitamente uma ferramenta, respeitar sua escolha.

Não utilizar as duas ferramentas para produzir especificações concorrentes da mesma mudança.

### 17.3 Mapeamento dos agentes

| Agente OpenCode | GitHub Spec Kit | OpenSpec |
|---|---|---|
| Orchestrator | Coordena comandos | Coordena workflows |
| Requirements | Specify / Clarify | Explore / Propose |
| Specification | Specify / Clarify | Propose / Update |
| Architect | Plan | Design / Update |
| Developer | Implement | Apply |
| QA | Checklist / Analyze / Converge | Verify |
| Reviewer | Analyze / Converge | Verify / Archive review |

Os comandos das ferramentas são executados pelos agentes apropriados, enquanto o Orchestrator controla as dependências, as aprovações e a qualidade dos resultados.

### 17.4 Regras de execução

Antes de executar qualquer workflow:

1. Verificar se o CLI da ferramenta está instalado.
2. Verificar se a integração com OpenCode está configurada.
3. Verificar se os arquivos de instrução estão disponíveis.
4. Consultar a documentação existente.
5. Identificar a funcionalidade ou mudança ativa.
6. Evitar sobrescrever artefatos existentes sem autorização.

O Orchestrator deve utilizar os comandos e skills efetivamente instalados. Não deve presumir que um comando existe apenas porque aparece nesta documentação.

### 17.5 GitHub Spec Kit — Workflow

Para uma nova funcionalidade:

1. Requirements Agent executa Specify.
2. Specification Agent revisa e complementa a especificação.
3. Requirements Agent resolve ambiguidades utilizando Clarify.
4. Architect Agent participa da elaboração do Plan.
5. QA Agent avalia o Checklist.
6. Orchestrator valida e aprova os artefatos.
7. Specification Agent ou Orchestrator executa Tasks.
8. Architect Agent revisa a consistência com Analyze.
9. Developer Agents executam Implement.
10. QA Agent valida os resultados.
11. Reviewer Agent revisa a conformidade.
12. Orchestrator coordena Converge e a entrega.

### 17.6 OpenSpec — Workflow

Para uma mudança em sistema existente:

1. Requirements Agent investiga o contexto usando Explore, quando necessário.
2. Requirements Agent e Specification Agent elaboram a proposta usando Propose.
3. Architect Agent revisa as especificações e o design.
4. QA Agent analisa os cenários e critérios de aceitação.
5. Orchestrator solicita aprovação da mudança.
6. Developer Agents executam Apply.
7. QA Agent executa os testes e verifica a implementação.
8. Reviewer Agent revisa a conformidade.
9. Specification Agent executa ou coordena Sync.
10. Orchestrator valida a atualização das especificações.
11. Archive é executado após a aprovação final.

### 17.7 Fonte oficial das especificações

Manter os artefatos de cada ferramenta em seus respectivos diretórios.

GitHub Spec Kit:
- `.specify/`
- `specs/`
- diretório de funcionalidades gerado pelo Spec Kit.

OpenSpec:
- `openspec/config.yaml`
- `openspec/specs/`
- `openspec/changes/`
- `openspec/changes/archive/`

Não copiar automaticamente documentos de uma ferramenta para a outra.

Caso seja necessário migrar especificações, o Orchestrator deve realizar uma análise de equivalência, preservar identificadores e rastreabilidade e solicitar validação antes de considerar a migração concluída.

### 17.8 Critérios de conclusão

Uma operação SDD somente pode ser concluída quando:

- Os artefatos da ferramenta selecionada estiverem completos.
- As aprovações necessárias tiverem sido obtidas.
- As tarefas estiverem concluídas.
- Os testes estiverem executados.
- A revisão estiver aprovada.
- As especificações permanentes estiverem atualizadas.
- A rastreabilidade estiver preservada.

O Orchestrator deve informar explicitamente qual ferramenta foi utilizada e quais artefatos foram produzidos.