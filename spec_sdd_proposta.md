# Especificação de Integração SDD — Proposta Revisada

**Versão:** 1.0 (proposta)
**Data:** 03/12/2026
**Status:** Proposta para revisão e aprovação
**Substitui:** `spec_sdd.md` (v0.1)
**Documento relacionado:** `clinica_fisio.md`
**Autor:** Engenharia de Software
**Aprovação:** pendente

**Escopo:** definir o método, as técnicas e as práticas de Engenharia de Software aplicadas ao uso das ferramentas GitHub Spec Kit e OpenSpec no projeto Physio Platform.

**Fora de escopo:** detalhar a arquitetura técnica da plataforma, o modelo de dados, o plano de negócio e a operação clínica — tratados no `clinica_fisio.md` e em especificações próprias.

---

## 0. Controle do documento

### 0.1 Histórico de versões

| Versão | Data | Autor | Alteração |
|---|---|---|---|
| 0.1 | 02/12/2026 | Engenharia de Software | Versão inicial (`spec_sdd.md`) |
| 1.0 | 03/12/2026 | Engenharia de Software | Proposta revisada: métodos, técnicas, práticas, gates, rastreabilidade, V&V, segurança e métricas |

### 0.2 Resumo executivo

Este documento não é apenas um guia de comandos. Ele define **como o trabalho de especificação, construção e verificação é conduzido**, quais são os **portões de qualidade** e quais **evidências** comprovam que um portão foi vencido.

As ferramentas são meios; o processo é o contrato. Nenhuma ferramenta pode ser usada para contornar um portão de qualidade.

### 0.3 Resumo das mudanças em relação ao `spec_sdd.md`

| # | Problema na versão 0.1 | Seção que resolve |
|---|---|---|
| 1 | `Verify` condicional no catálogo, mas obrigatório no mapa de agentes | 3.1, 3.2, 7.6, 8.1, 8.3 |
| 2 | `Design` usado no mapa, mas ausente do catálogo do OpenSpec | 3.2, 3.5 |
| 3 | Requirements e Specification com os mesmos comandos e responsabilidades sobrepostas | 2.3, 4.1, 4.6 |
| 4 | `Tasks` atribuído a "Specification Agent ou Orchestrator" | 2.3, 8.1, 8.3 |
| 5 | QA e Reviewer sem independência e com comandos coincidentes | 2.3, 6.4, 7.1, 7.6 |
| 6 | `Sync` antes do `Archive`, com risco de consolidar specs cedo demais | 8.3 |
| 7 | "Aprovações necessárias" sem definir quem aprova, como e com qual evidência | 2.4, 14.3 |
| 8 | "Testes executados" sem estratégia, cobertura ou evidência | 7.2, 7.3, 14.1 |
| 9 | Critério circular para escolha de ferramenta em mudanças arquiteturais | 3.4 |
| 10 | Rastreabilidade exigida apenas na migração | 4.4, 9.3 |
| 11 | `Constitution` listada, mas nunca usada no workflow | 2.4, 4.2, 8.1 |
| 12 | Documento sem título, versão, escopo e relação com o documento-pai | 0, 1 |

---

# 1. Objetivo, escopo e conformidade

## 1.1 Objetivo

Estabelecer um processo de Engenharia de Software baseado em especificações (SDD — Spec-Driven Development), auditável e repetível, que:

1. Reduza ambiguidade antes da implementação.
2. Garanta rastreabilidade entre problema, requisito, tarefa, teste e código.
3. Impeça que mudanças não especificadas cheguem à produção.
4. Produza evidências objetivas de verificação e validação.
5. Preserve a fonte de verdade das especificações ao longo da evolução do sistema.

## 1.2 Escopo

- Processo de requisitos, design, construção, verificação, validação e manutenção.
- Integração operacional com GitHub Spec Kit e OpenSpec.
- Papéis, responsabilidades, aprovações e portões de qualidade.
- Gestão de configuração, mudanças, riscos, segurança, privacidade e acessibilidade aplicadas ao processo.
- Métricas de processo e melhoria contínua.

## 1.3 Fora de escopo

- Escolha de tecnologias de implementação.
- Detalhamento de módulos funcionais da plataforma.
- Contratos comerciais e aspectos jurídicos além dos gates de privacidade.
- Operação de infraestrutura e SRE.

## 1.4 Referenciais normativos e técnicos

O processo é **alinhado** aos referenciais abaixo. Alinhamento não implica certificação.

| Referencial | Uso neste documento |
|---|---|
| ISO/IEC/IEEE 12207 | Estrutura de processos de ciclo de vida de software |
| ISO/IEC/IEEE 29148 | Engenharia de requisitos e características de requisitos de qualidade |
| ISO/IEC 25010 | Modelo de qualidade de produto de software (requisitos não funcionais) |
| SWEBOK v4 | Vocabulário e áreas de conhecimento de Engenharia de Software |
| MPS.BR | Referência brasileira de maturidade de processo (adesão gradual) |
| LGPD (Lei 13.709/2018) | Proteção de dados pessoais e dados sensíveis de saúde |
| WCAG 2.2 nível AA | Acessibilidade de interfaces |

## 1.5 Terminologia

| Termo | Definição |
|---|---|
| Método | Abordagem organizada para conduzir o trabalho (ex.: SDD, desenvolvimento incremental). |
| Técnica | Procedimento específico aplicado dentro de um método (ex.: análise de ambiguidade, matriz de rastreabilidade, teste de limite). |
| Prática | Hábito ou regra de trabalho verificável (ex.: revisão por pares, versionamento de artefatos, gate de CI). |
| Ferramenta | Software que apoia o método (ex.: GitHub Spec Kit, OpenSpec). |
| Artefato | Documento, especificação, código, teste ou evidência produzida. |
| Portão (gate) | Ponto de controle com critérios de entrada e saída e aprovação registrada. |
| Baseline | Conjunto versionado e aprovado de artefatos que serve de referência. |
| Fonte de verdade | Artefato oficial e autoritativo para uma informação em um dado momento. |

## 1.6 Princípios de Engenharia de Software adotados

1. **Especificação antes da implementação**, com exceções controladas para spikes e hotfixes.
2. **Uma única fonte de verdade** por informação, com autoridade explícita.
3. **Rastreabilidade ponta a ponta**, não apenas documental.
4. **Verificação e validação separadas**: construir certo e construir a coisa certa.
5. **Qualidade é evidência, não declaração**: todo gate exige artefato comprobatório.
6. **Mudança é controlada**: impacto analisado, aprovado e reversível.
7. **Segurança, privacidade e acessibilidade desde o início**, não como fase final.
8. **Simplicidade e incrementalismo**: menor mudança que resolve o problema.
9. **Decisões registradas** (ADRs), inclusive as de não fazer.
10. **Melhoria contínua** guiada por métricas de processo.

---

# 2. Método SDD

## 2.1 Princípios do SDD

1. A especificação é a fonte de verdade do comportamento acordado.
2. Nenhuma implementação começa sem critérios de aceitação verificáveis.
3. Especificações são vivas: evoluem por mudanças controladas, não por edição silenciosa.
4. Ambiguidade é resolvida antes do plano, não durante o código.
5. O plano e as tarefas derivam da especificação e mantêm vínculo com ela.
6. A implementação só é aceita com evidência de testes e revisão.
7. A consolidação da especificação ocorre após a validação da mudança.

## 2.2 Ciclo de vida adotado

O projeto adota ciclo **iterativo e incremental**, com uma mudança por vez:

```text
Intake (G0)
   -> Especificação (G1)
   -> Plano/Design (G2)
   -> Construção (G3)
   -> Verificação e Validação (G4)
   -> Revisão (G5)
   -> Consolidação/Baseline (G6)
```

Cada iteração corresponde a **uma mudança** (feature, correção ou alteração incremental), identificada por `CHG-AAAAMMDD-NNN`.

Regras:

- Uma mudança não pode estar em dois portões ao mesmo tempo.
- Trabalho paralelo só é permitido após G2 e com contratos de interface acordados.
- Retrabalho que altere requisito aprovado retorna a G1, não a G2.

## 2.3 Papéis, responsabilidades e RACI

| Papel | Responsabilidade principal | Não pode |
|---|---|---|
| Orchestrator | Coordenar workflow, gates, dependências, registros e escalonamentos | Aprovar sozinho mudança de escopo clínico ou de negócio |
| Requirements | Elicitar, analisar, validar e priorizar requisitos | Implementar ou aprovar a própria especificação |
| Specification | Formalizar requisitos, critérios de aceitação e consistência | Ser o único revisor do próprio artefato |
| Architect | Plano técnico, design, ADRs, viabilidade e fitness functions | Aprovar V&V de produto |
| Developer | Implementar, testar em nível unitário/integração, documentar | Aprovar o próprio código |
| QA | Planejar e executar V&V, registrar evidências | Revisar conformidade de processo da própria entrega |
| Reviewer | Revisar conformidade, rastreabilidade e qualidade | Ser autor, QA ou aprovador único da mesma mudança |
| Human Owner | Aprovar escopo, risco e aspectos clínicos/regulatórios | Delegar aprovação clínica a agente |

### RACI por atividade

Legenda: **R** responsável pela execução, **A** aprovador, **C** consultado, **I** informado.

| Atividade | Orchestrator | Requirements | Specification | Architect | Developer | QA | Reviewer | Human Owner |
|---|---|---|---|---|---|---|---|---|
| Intake e DoR (G0) | R | R | C | C | I | C | I | A |
| Requisitos e critérios (G1) | A | R | R | C | I | C | C | A |
| Plano/Design/ADR (G2) | A | C | C | A/R | C | C | C | I |
| Construção (G3) | A | I | I | C | R | C | I | I |
| V&V (G4) | A | C | I | C | C | R | C | I |
| Revisão (G5) | A | I | I | C | C | C | A/R | I |
| Baseline/Archive (G6) | A/R | I | R | I | I | C | C | I |

Quando uma atividade tem mais de um **A**, a aprovação é conjunta. O Orchestrator nunca aprova sozinho escopo de negócio, dados clínicos ou risco alto.

Regras de independência:

- Quem escreve não aprova.
- QA e Reviewer não podem ser o mesmo agente na mesma mudança.
- Aprovação humana é obrigatória para: escopo de negócio, dados clínicos, risco alto e exceções a este processo.
- Toda aprovação é registrada com identificador, data, aprovador e evidência (Anexo I).

## 2.4 Portões de qualidade

| Gate | Momento | Critérios de entrada | Critérios de saída | Aprovador | Evidência |
|---|---|---|---|---|---|
| G0 | Intake | Problema descrito, escopo preliminar | DoR atendido, ferramenta escolhida, risco classificado | Human Owner | Ficha de intake |
| G1 | Especificação | G0 aprovado | Requisitos, NFRs, critérios de aceitação e IDs completos; Constitution verificada | Orchestrator + Human Owner | Spec + checklist |
| G2 | Plano/Design | G1 aprovado | Plano, ADRs, estratégia de testes, tarefas rastreadas | Orchestrator + Architect | Plano + ADRs |
| G3 | Construção | G2 aprovado | Código, testes unitários/integração, lint, análise estática e CI verdes; PR revisado | Orchestrator | Relatório CI + PR |
| G4 | V&V | G3 aprovado | Critérios de aceitação atendidos, testes executados, não funcionais avaliados | QA + Orchestrator | Relatório de V&V |
| G5 | Revisão | G4 aprovado | Conformidade, rastreabilidade e documentação verificadas | Reviewer + Orchestrator | Checklist de revisão |
| G6 | Baseline | G5 aprovado | Specs consolidadas, archive, changelog e métricas registradas | Orchestrator | Baseline + registro |

Nenhum gate pode ser declarado vencido sem evidência anexada. "Aprovado verbalmente" não é evidência.

## 2.5 Definition of Ready (DoR)

Uma mudança só entra em G0 quando:

- [ ] Problema e resultado esperado estão descritos.
- [ ] Escopo incluído e excluído estão explícitos.
- [ ] Ferramenta e fluxo foram escolhidos conforme a seção 3.4.
- [ ] Risco foi classificado (baixo/médio/alto).
- [ ] Dependências externas foram identificadas.
- [ ] Critério de sucesso mensurável foi acordado.
- [ ] Responsáveis foram designados.
- [ ] Impacto em dados pessoais/sensíveis foi triado.

## 2.6 Definition of Done (DoD)

Uma mudança só é concluída quando:

- [ ] Todos os critérios de aceitação têm teste associado e evidência de execução.
- [ ] Requisitos não funcionais aplicáveis foram verificados.
- [ ] Rastreabilidade está completa e sem lacunas.
- [ ] CI passou (build, lint, análise estática, testes, varredura de segredos/dependências).
- [ ] Revisão por par independente foi aprovada.
- [ ] Documentação e ADRs foram atualizados.
- [ ] Especificações permanentes foram consolidadas e versionadas.
- [ ] Riscos residuais foram registrados e aceitos.
- [ ] Métricas da mudança foram registradas.

---

# 3. Ferramentas

## 3.1 GitHub Spec Kit

**Uso:** criação de nova funcionalidade ou aplicação; correção de defeito; avaliação de ideia.

**Artefatos e comandos:**

| Comando | Artefato principal | Uso neste processo |
|---|---|---|
| `constitution` | princípios e restrições do projeto | Base para NFRs e gates (obrigatório no início e em revisões) |
| `specify` | especificação da funcionalidade | G1 |
| `clarify` | resolução de ambiguidades | G1 |
| `plan` | plano técnico | G2 |
| `checklist` | checklist de qualidade | G1/G2/G5 |
| `tasks` | tarefas derivadas do plano | G2 |
| `analyze` | análise de consistência entre artefatos | G2/G5 |
| `implement` | implementação | G3 |
| `converge` | convergência e fechamento | G6 |
| `assess-*` | avaliação de ideia e escopo | G0, quando aplicável |
| `bug-assess`, `bug-fix`, `bug-test` | correção de defeito | Fluxo 8.2 |

## 3.2 OpenSpec

**Uso:** alterações incrementais em sistema existente, evolução de comportamento documentado e arquivamento de mudanças.

**Artefatos e comandos:**

| Comando/artefato | Artefato principal | Uso neste processo |
|---|---|---|
| `explore` | investigação sem escrita de código | G0/G1 |
| `propose` | proposta de mudança | G1 |
| `design` | design da mudança | G2 |
| `apply` | implementação da mudança | G3 |
| `update` | atualização de artefatos da mudança | G1/G2 |
| `verify` | verificação antes do archive | G4 (obrigatório quando habilitado; ver 7.6) |
| `archive` | consolidação da mudança nas specs e movimentação para histórico | G6 |
| `sync` | sincronização intermediária de specs | Exceção controlada (8.3) |

Diretórios oficiais: `openspec/config.yaml`, `openspec/specs/`, `openspec/changes/`, `openspec/changes/archive/`.

## 3.3 Versionamento e disponibilidade das ferramentas

1. A versão de cada ferramenta deve estar registrada no repositório (ex.: `openspec/config.yaml` e arquivo de versão do Spec Kit).
2. Atualizações de ferramenta exigem PR próprio, com changelog e validação de compatibilidade.
3. Antes de executar qualquer workflow, verificar:
   - [ ] CLI instalado e na versão registrada.
   - [ ] Integração com o agente/IDE configurada.
   - [ ] Arquivos de instrução e templates disponíveis.
   - [ ] Documentação da versão consultada.
   - [ ] Funcionalidade ou mudança ativa identificada.
   - [ ] Ausência de artefatos conflitantes que seriam sobrescritos.
4. Se a CLI não estiver disponível, o workflow é **bloqueado** e escalonado. Modo manual só é permitido com aprovação do Orchestrator, usando os templates dos anexos, e deve ser registrado como exceção.
5. Não presumir que um comando existe: confirmar na versão instalada.

## 3.4 Seleção da ferramenta

| Situação | Ferramenta | Critério objetivo |
|---|---|---|
| Nova capacidade, funcionalidade ou aplicação | GitHub Spec Kit | Cria comportamento novo e exige especificação completa |
| Alteração de comportamento documentado em sistema existente | OpenSpec | Existe spec vigente e a mudança é incremental |
| Correção de defeito sem alteração de comportamento documentado | Spec Kit (`bug-*`) | Reprodução, causa e teste de regressão |
| Correção de defeito que altera comportamento documentado | OpenSpec | A spec vigente precisa mudar |
| Mudança arquitetural abrangente | Dividir em mudanças menores: Spec Kit para capacidade nova; OpenSpec para alteração de comportamento existente; ADRs para as decisões | Nunca usar as duas para a mesma mudança |
| Ideia ainda não validada | Spec Kit (`assess-*`) | Avaliação antes de compromisso |
| Escolha explícita do usuário | Ferramenta indicada | Registrar decisão e risco da escolha em ADR |

Regras adicionais:

1. **Nunca** usar as duas ferramentas para produzir especificações concorrentes da mesma mudança.
2. Se houver artefatos das duas ferramentas, a autoridade é definida assim:
   - `openspec/specs/` é fonte de verdade do **comportamento atual** (as-is).
   - `specs/` do Spec Kit é fonte de verdade da **intenção de nova capacidade** (to-be).
   - Para uma mudança específica, apenas uma ferramenta é autoritativa, e isso é registrado no metadado da mudança.
3. Divergência entre as fontes é tratada como defeito de configuração e resolvida antes de G1.

## 3.5 Mapeamento de agentes para comandos

| Agente | GitHub Spec Kit | OpenSpec |
|---|---|---|
| Orchestrator | Coordena comandos e gates | Coordena workflow e gates |
| Requirements | `specify`, `clarify` | `explore`, `propose` |
| Specification | `specify`, `clarify` (formalização e consistência) | `propose`, `update` |
| Architect | `plan`, `analyze` | `design`, `update` |
| Developer | `implement` | `apply` |
| QA | `checklist`, `analyze` (qualidade de artefato), testes do projeto | `verify` (quando habilitado), testes do projeto |
| Reviewer | `analyze`, `converge` (conformidade) | `verify`, revisão de archive |

Observações:

- `analyze` e `checklist` são técnicas de qualidade de **artefatos**; não substituem testes de produto.
- `tasks` é coordenado pelo Orchestrator após G2, com validação técnica do Architect e verificação de rastreabilidade pelo Specification.
- QA e Reviewer avaliam dimensões distintas: QA = produto; Reviewer = processo e conformidade.

---

# 4. Engenharia de requisitos

## 4.1 Requisitos funcionais

Cada requisito funcional deve ter:

- Identificador único: `RF-<módulo>-<NNN>` (ex.: `RF-AGENDA-001`).
- Descrição no formato "o sistema deve...".
- Origem (stakeholder, legislação, incidente, decisão).
- Prioridade (MoSCoW: must/should/could/won't).
- Critérios de aceitação associados (`CA-<RF>-<NNN>`).
- Dependências e restrições.
- Rastreabilidade para tarefa(s) e teste(s).

Características de qualidade (ISO/IEC/IEEE 29148): necessário, não ambíguo, completo, singular, viável, verificável, correto, conforme, compreensível e rastreável.

## 4.2 Requisitos não funcionais

Toda mudança deve avaliar as categorias da ISO/IEC 25010 aplicáveis e registrar "não aplicável" com justificativa quando for o caso:

| Categoria | Exemplos de requisito |
|---|---|
| Adequação funcional | completude e correção das funções |
| Eficiência de desempenho | tempo de resposta, throughput, uso de recursos |
| Compatibilidade | interoperabilidade, integração com equipamentos |
| Usabilidade | aprendibilidade, operabilidade, proteção contra erro |
| Confiabilidade | disponibilidade, tolerância a falhas, recuperabilidade |
| Segurança | autenticação, autorização, integridade, confidencialidade |
| Manutenibilidade | modularidade, testabilidade, analisabilidade |
| Portabilidade | adaptabilidade, instalabilidade |

Requisitos não funcionais específicos do domínio (devem constar na Constitution e ser verificados em G1/G4):

- **Privacidade/LGPD:** minimização, finalidade, retenção, consentimento e bases legais.
- **Auditoria:** autoria, data e histórico de alterações em registros clínicos.
- **Acessibilidade:** WCAG 2.2 AA, teclado, leitor de tela, contraste e formulários.
- **Segurança clínica:** IA não substitui avaliação profissional; decisões clínicas exigem revisão humana.
- **Disponibilidade e backup:** RPO/RTO definidos por módulo.
- **Interoperabilidade:** contratos estáveis para integração futura com equipamentos.

Identificadores: `RNF-<categoria>-<NNN>`.

## 4.3 Critérios de aceitação

Cada requisito deve ter critérios **verificáveis**, preferencialmente no formato Dado/Quando/Então, e com medida objetiva quando não funcional.

Exemplo:

```text
RF-AGENDA-001: o sistema deve permitir agendamento recorrente.
CA-AGENDA-001-01: Dado um paciente com plano semanal, quando o usuário agendar 4 semanas,
então o sistema cria 4 sessões e impede conflito de horário.
CA-AGENDA-001-02: o tempo de criação de 12 sessões deve ser <= 2 s no percentil 95.
```

Critérios genéricos ("funcionar bem", "ser rápido", "ser seguro") são rejeitados em G1.

## 4.4 Identificadores e rastreabilidade

Cadeia mínima obrigatória:

```text
Problema/CHG -> RF/RNF -> CA -> Tarefa (T) -> Teste (CT) -> Commit/PR -> Evidência
```

- Requisito: `RF-*`, `RNF-*`
- Critério: `CA-*`
- Tarefa: `T-<CHG>-<NNN>`
- Teste: `CT-<RF|RNF>-<NNN>`
- Decisão: `ADR-<NNN>`
- Mudança: `CHG-AAAAMMDD-NNN`

A matriz de rastreabilidade (Anexo E) é atualizada em G1, G2, G3 e G5. Lacuna de rastreabilidade bloqueia G5.

## 4.5 Análise de ambiguidade e lacunas

Técnicas obrigatórias em G1:

1. Revisão de requisitos contra a checklist de qualidade.
2. Caça a termos vagos ("rápido", "amigável", "adequado", "etc.").
3. Análise de cenários alternativos e de exceção.
4. Verificação de completude (o que entra e o que não entra).
5. Detecção de conflitos entre requisitos.
6. Validação com o Human Owner para regras de negócio e clínicas.

## 4.6 Validação de requisitos

A validação responde "construímos a coisa certa". Deve ocorrer:

- Em G1: revisão com stakeholder e verificação de critérios de aceitação.
- Em G4: demonstração/evidência de que os critérios foram atendidos.
- Em G6: confirmação de que a spec consolidada reflete o comportamento entregue.

---

# 5. Arquitetura e design

## 5.1 Plano e design

O plano/design deve conter, no mínimo:

- Contexto e restrições.
- Alternativas consideradas e justificativa da escolha.
- Componentes afetados e contratos.
- Estratégia de dados e migração.
- Estratégia de testes.
- Riscos técnicos e mitigações.
- Impacto em NFRs.
- Decomposição em tarefas rastreáveis.

## 5.2 Architecture Decision Records (ADR)

Toda decisão relevante gera um ADR (Anexo C) com status `proposto`, `aceito`, `substituído` ou `rejeitado`. Exemplos: escolha de ferramenta, mudança de contrato, adoção de padrão, exceção de processo.

ADRs são versionados no repositório e vinculados à mudança.

## 5.3 Revisão arquitetural e fitness functions

- Mudanças que afetam fronteiras de módulo, persistência, eventos ou segurança exigem revisão do Architect em G2.
- Fitness functions (verificações automatizadas de propriedades arquiteturais) devem ser definidas quando houver regra estrutural relevante.
- Violação de fronteira de módulo é tratada como defeito, não como dívida aceitável automática.

---

# 6. Construção

## 6.1 Padrões de código

- Padrões de estilo e lint definidos e aplicados no CI.
- Convenções de nomenclatura, tratamento de erros, logging e tratamento de dados pessoais.
- Proibição de segredos no código.
- Commits pequenos, com mensagem que referencia `CHG`/`RF`.

## 6.2 TDD/BDD

- Testes unitários devem ser escritos junto com a implementação; TDD é encorajado no domínio.
- Critérios de aceitação podem ser automatizados como BDD quando viável.
- Teste de regressão é obrigatório para todo defeito corrigido.

## 6.3 Análise estática e qualidade

No mínimo: lint, formatador, análise estática, varredura de segredos e de dependências vulneráveis. Resultados são evidência de G3.

## 6.4 Revisão de código

- Revisão por par independente, com checklist (Anexo F).
- O autor não aprova o próprio PR.
- Revisão verifica: aderência à spec, testes, legibilidade, segurança, tratamento de erros, impacto em NFRs e rastreabilidade.
- Comentários são resolvidos antes do merge; exceções exigem justificativa registrada.

---

# 7. Verificação e validação

## 7.1 Distinção

- **Verificação:** "construímos o produto corretamente?" — aderência a especificação, padrões e qualidade interna.
- **Validação:** "construímos o produto correto?" — atendimento ao problema e aos critérios de aceitação.

## 7.2 Níveis de teste

| Nível | Objetivo | Responsável | Obrigatoriedade |
|---|---|---|---|
| Unitário | Regras de domínio e unidades isoladas | Developer | Obrigatório |
| Integração | Contratos entre módulos, banco, filas, adaptadores | Developer/QA | Obrigatório quando houver integração |
| Sistema/e2e | Fluxos críticos ponta a ponta | QA | Obrigatório para fluxos críticos |
| Aceitação | Critérios `CA-*` | QA + Human Owner | Obrigatório |
| Regressão | Defeitos corrigidos e áreas afetadas | Developer/QA | Obrigatório |
| Não funcional | Desempenho, segurança, acessibilidade, confiabilidade | QA/Especialista | Conforme risco |

Técnicas de projeto de teste (quando aplicáveis): partição de equivalência, análise de valor limite, tabela de decisão, transição de estados, pairwise.

## 7.3 Evidências

Toda execução relevante deve produzir evidência (Anexo J): comando, versão, ambiente, data, resultado, logs/relatórios e vínculo com `CA-*`/`RF-*`.

Falha conhecida não é aceitação. Deve ser corrigida ou registrada como risco residual com aprovação do Human Owner.

## 7.4 Cobertura e gates de CI

- 100% dos critérios de aceitação (`CA-*`) devem ter teste e evidência.
- Cobertura de código é indicador, não meta absoluta; meta inicial de 80% no domínio, com revisão crítica de testes frágeis.
- O pipeline deve bloquear merge em: build quebrado, lint, análise estática, testes falhando, segredo detectado, dependência crítica vulnerável.
- Testes instáveis (flaky) devem ser corrigidos ou isolados com registro; não podem ser ignorados silenciosamente.

## 7.5 Testes não funcionais

- **Segurança:** análise de dependências, verificação de autenticação/autorização e testes de abuso em fluxos sensíveis.
- **Desempenho:** medição contra os limites definidos em `RNF-*`.
- **Acessibilidade:** verificação automatizada (ex.: axe) e manual (teclado, leitor de tela, contraste) nos fluxos principais.
- **Privacidade:** verificação de minimização, mascaramento e retenção.

## 7.6 Critérios de aprovação de V&V

G4 é aprovado quando:

1. Todos os `CA-*` aplicáveis têm evidência de sucesso.
2. Testes de regressão passaram.
3. NFRs aplicáveis foram verificados ou marcados como não aplicáveis com justificativa.
4. Riscos residuais estão registrados e aceitos.
5. `verify` do OpenSpec foi executado quando habilitado; quando não habilitado, a evidência de testes e a revisão de QA cobrem o mesmo objetivo.

A ausência do comando `verify` não dispensa a verificação; ela apenas muda o instrumento.

---

# 8. Workflows

## 8.1 GitHub Spec Kit — nova funcionalidade

| # | Atividade | Agente | Gate/Evidência |
|---|---|---|---|
| 1 | Intake e classificação | Orchestrator + Human Owner | G0/DoR |
| 2 | `constitution` verificada/atualizada | Architect + Orchestrator | G0/G1 |
| 3 | `specify` | Requirements | G1 |
| 4 | Revisão e complementação da spec | Specification | G1 |
| 5 | `clarify` para ambiguidades | Requirements | G1 |
| 6 | Critérios de aceitação e NFRs | Requirements + Specification | G1 |
| 7 | Aprovação da especificação | Orchestrator + Human Owner | **G1** |
| 8 | `plan` | Architect | G2 |
| 9 | ADRs e estratégia de testes | Architect + QA | G2 |
| 10 | `checklist` de qualidade | QA | G2 |
| 11 | `tasks` | Orchestrator (coordena), Architect (valida), Specification (rastreia) | G2 |
| 12 | `analyze` de consistência | Architect + Reviewer | G2 |
| 13 | Aprovação do plano | Orchestrator + Architect | **G2** |
| 14 | `implement` | Developer | G3 |
| 15 | Testes unitários/integração e CI | Developer | G3 |
| 16 | Code review | Reviewer independente | G3 |
| 17 | V&V e evidências | QA | **G4** |
| 18 | Revisão de conformidade | Reviewer | **G5** |
| 19 | `converge` e consolidação | Orchestrator | **G6** |

## 8.2 GitHub Spec Kit — correção de defeito

1. `bug-assess`: reproduzir, classificar severidade e identificar causa provável.
2. Se o comportamento documentado mudar, migrar para o fluxo OpenSpec (8.3).
3. `bug-fix`: corrigir com teste de regressão (`CT-*`) que falha antes e passa depois.
4. `bug-test`: validar correção e regressão.
5. Revisão independente e evidências de G3/G4.
6. Atualizar changelog e, se aplicável, specs.

## 8.3 OpenSpec — mudança incremental

| # | Atividade | Agente | Gate/Evidência |
|---|---|---|---|
| 1 | Intake e DoR | Orchestrator + Human Owner | G0 |
| 2 | `explore` (quando necessário, com critério: causa/impacto desconhecido) | Requirements | G0/G1 |
| 3 | `propose` | Requirements + Specification | G1 |
| 4 | `design` da mudança | Architect | G2 |
| 5 | Critérios de aceitação, NFRs e rastreabilidade | Requirements + Specification | G1 |
| 6 | Aprovação da proposta | Orchestrator + Human Owner | **G1** |
| 7 | Revisão de design e ADRs | Architect | G2 |
| 8 | `tasks` e estratégia de testes | Orchestrator + Architect + QA | G2 |
| 9 | Aprovação do plano | Orchestrator + Architect | **G2** |
| 10 | `apply` | Developer | G3 |
| 11 | Testes, CI e code review | Developer + Reviewer | G3 |
| 12 | `verify` (quando habilitado) + V&V | QA | **G4** |
| 13 | Revisão de conformidade | Reviewer | **G5** |
| 14 | `archive` (consolida specs e move para histórico) | Specification + Orchestrator | **G6** |
| 15 | Validação pós-archive (`validate --archived`, quando disponível) | Orchestrator | G6 |

Regra de ordenação: **`archive` é o passo que consolida a spec**. `sync` é exceção controlada, usado apenas quando houver necessidade aprovada de atualização intermediária antes do archive; nesse caso, o Orchestrator registra a justificativa e a validação é repetida após o archive.

## 8.4 OpenSpec — emergência/hotfix

1. Classificar como emergência (produção indisponível, risco clínico ou de dados).
2. Criar `CHG` com escopo mínimo e risco declarado.
3. Correção permitida antes da spec completa, com aprovação do Human Owner.
4. Obrigatório: teste de regressão e evidência.
5. Em até 2 dias úteis, regularizar a spec e o archive (dívida de processo registrada).
6. Revisão pós-incidente sem culpa, com ação preventiva.

## 8.5 Handoff e trabalho paralelo

- Só após G2.
- Um dono por tarefa; contratos de interface acordados antes.
- Integração contínua; conflitos resolvidos antes de G3.
- Nenhum agente altera artefato de outro sem registro e aprovação do Orchestrator.

---

# 9. Gestão de configuração

## 9.1 Fontes oficiais

GitHub Spec Kit:
- `.specify/`
- `specs/`
- diretório de funcionalidades gerado pelo Spec Kit.

OpenSpec:
- `openspec/config.yaml`
- `openspec/specs/`
- `openspec/changes/`
- `openspec/changes/archive/`

## 9.2 Versionamento e baseline

- Todo artefato é versionado em Git.
- Uma baseline é criada em G6, com tag ou registro equivalente.
- Mudanças em spec aprovada exigem nova versão e registro de mudança.
- Artefatos gerados devem ser distinguidos de fontes; se regeneráveis, não são editados manualmente.

## 9.3 Vínculo com código

- Commits e PRs referenciam `CHG` e `RF`/`RNF`.
- A matriz de rastreabilidade liga requisito, tarefa, teste, commit/PR e evidência.
- O merge sem vínculo é bloqueado ou justificado.

## 9.4 Retenção e auditoria

- Histórico de mudanças preservado (não reescrever histórico de specs).
- Archive mantido; remoção só com aprovação e preservação do histórico Git.
- Registros de aprovação e evidências mantidos pelo prazo definido na política de retenção.

---

# 10. Gestão de mudanças

## 10.1 Solicitação de mudança

Toda mudança relevante tem uma ficha (Anexo D) com: problema, escopo, justificativa, impacto, riscos, alternativas e critério de sucesso.

## 10.2 Análise de impacto

Deve cobrir:

- Requisitos e critérios afetados.
- Arquitetura, contratos e dados.
- Testes e evidências a refazer.
- Segurança, privacidade e acessibilidade.
- Documentação e treinamento.
- Prazo, custo e risco.

## 10.3 Aprovação

Aprovação registrada em G1/G2 conforme RACI. Mudança de escopo após G2 retorna a G1.

## 10.4 Rollback

Toda mudança que altera dados ou comportamento deve ter plano de reversão ou mitigação, validado em G2 e testado quando viável.

---

# 11. Segurança, privacidade e acessibilidade

## 11.1 Classificação de dados

| Classe | Exemplos | Tratamento mínimo |
|---|---|---|
| Pública | material de marca | livre |
| Interna | indicadores agregados | acesso autenticado |
| Pessoal | contato, agenda | LGPD, minimização, acesso por papel |
| Sensível/clínica | prontuário, diagnóstico, evolução | criptografia, auditoria, acesso estrito, retenção definida |

## 11.2 Segurança e LGPD no processo

- Triagem de privacidade em G0 para toda mudança que toque dados pessoais.
- Threat modeling (ex.: STRIDE) em mudanças que afetem autenticação, autorização, PII ou dados clínicos.
- RIPD quando houver tratamento de dados sensíveis em escala ou novo risco relevante.
- Princípios: finalidade, necessidade, transparência, segurança, prevenção e responsabilização.
- Registro de auditoria para acessos e alterações em dados clínicos.

## 11.3 Uso de LLMs externos

- Dados clínicos não são enviados a modelos externos sem avaliação contratual, técnica e jurídica.
- Preferir anonimização/pseudonimização e minimização de contexto.
- Provedores e versões de modelo são registrados; mudanças passam por avaliação de risco.
- Saídas de IA são tratadas como rascunho sujeito a revisão humana.

## 11.4 Acessibilidade

- Meta: WCAG 2.2 nível AA nos fluxos principais.
- Verificações: navegação por teclado, foco visível, contraste, rótulos, mensagens de erro, compatibilidade com leitor de tela.
- Testes de acessibilidade são evidência de G4 para interfaces.
- Público-alvo inclui idosos e pessoas com deficiência; requisitos de acessibilidade são funcionais, não opcionais.

---

# 12. Riscos, spikes e decisões

## 12.1 Registro de riscos

| Campo | Descrição |
|---|---|
| ID | `RISCO-NNN` |
| Descrição | evento incerto e efeito |
| Probabilidade/Impacto | baixa/média/alta |
| Exposição | resultante |
| Mitigação | ação preventiva |
| Contingência | ação se ocorrer |
| Dono | responsável |
| Status | aberto/mitigado/aceito/fechado |

Riscos altos exigem aprovação do Human Owner em G0/G1.

## 12.2 Spikes

Investigação timeboxed, sem compromisso de produção, com objetivo, prazo e resultado registrados. Código de spike não é promovido sem passar por G3/G4.

## 12.3 Decisões

Toda decisão relevante é um ADR. Decisões de não fazer também são registradas.

---

# 13. Métricas e melhoria contínua

| Métrica | Definição | Meta inicial |
|---|---|---|
| Conformidade de gates | % de gates com evidência registrada | 100% |
| Cobertura de requisitos | % de `RF`/`RNF` com teste e evidência | 100% |
| Completude de rastreabilidade | % da cadeia req→tarefa→teste→commit preenchida | 100% |
| Lead time da mudança | do intake ao G6 | acompanhar tendência |
| Taxa de falha de mudança | mudanças que exigem correção após G6 | reduzir |
| Defeitos escapados | defeitos encontrados após G5 | reduzir |
| Retrabalho | mudanças que retornam de G3 para G1/G2 | reduzir |
| Churn de spec | alterações em spec aprovada | reduzir |
| Cobertura de testes do domínio | linhas/ramos | ≥ 80% (indicador) |
| Achados de segurança/acessibilidade | abertos vs. fechados | 100% tratados |

Revisão periódica (mensal ou por marco) com ações de melhoria registradas.

---

# 14. Critérios de conclusão

## 14.1 DoD mensurável

Uma operação SDD só é concluída quando:

- [ ] Artefatos da ferramenta estão completos e versionados.
- [ ] Todos os `CA-*` têm evidência de sucesso.
- [ ] NFRs aplicáveis foram verificados.
- [ ] Rastreabilidade está completa.
- [ ] CI e revisão independente foram aprovados.
- [ ] Riscos residuais foram aceitos.
- [ ] Specs permanentes foram consolidadas (archive/baseline).
- [ ] Changelog e métricas foram registrados.

## 14.2 Evidências obrigatórias

- Relatório de CI.
- Relatório de testes com vínculo a `CA-*`.
- Registro de revisão.
- Matriz de rastreabilidade.
- ADRs aplicáveis.
- Registro de aprovação.
- Registro de riscos residuais.
- Comprovação de atualização da spec.

## 14.3 Aprovação final

O Orchestrator informa explicitamente:

- Ferramenta utilizada e versão.
- Mudança (`CHG`) e escopo entregue.
- Artefatos produzidos.
- Gates vencidos e evidências.
- Riscos residuais e pendências.
- Local da baseline.

Sem essa declaração, a mudança não é considerada concluída.

---

# 15. Migração entre ferramentas

Migração só ocorre com justificativa registrada e aprovação do Orchestrator + Human Owner.

Procedimento:

1. Análise de equivalência entre artefatos de origem e destino.
2. Mapa de correspondência de identificadores.
3. Preservação de rastreabilidade e histórico.
4. Validação por amostragem e revisão.
5. Plano de rollback.
6. Aprovação e registro da nova fonte de verdade.

Nunca copiar automaticamente documentos de uma ferramenta para a outra.

---

# 16. Anexos

## Anexo A — Template de requisito

```text
ID: RF-<módulo>-<NNN>
Título:
Descrição: o sistema deve...
Origem:
Prioridade: must | should | could | won't
Critérios de aceitação: CA-... (ver Anexo B)
NFRs relacionados:
Dependências/restrições:
Rastreabilidade: T-... | CT-... | commit/PR
```

## Anexo B — Template de critério de aceitação

```text
ID: CA-<RF>-<NNN>
Dado:
Quando:
Então:
Medida (quando não funcional):
Teste: CT-...
Evidência:
```

## Anexo C — Template de ADR

```text
ADR-<NNN>: <título>
Status: proposto | aceito | substituído | rejeitado
Contexto:
Decisão:
Alternativas:
Consequências (positivas/negativas):
Riscos:
Links: CHG, RF, PR
```

## Anexo D — Template de solicitação de mudança

```text
CHG-AAAAMMDD-NNN
Problema:
Resultado esperado:
Escopo incluído/excluído:
Ferramenta e justificativa:
Impacto (req, arquitetura, dados, testes, segurança, acessibilidade):
Riscos:
Plano de rollback:
Critério de sucesso:
Aprovações:
```

## Anexo E — Matriz de rastreabilidade

| RF/RNF | CA | Tarefa | Teste | Commit/PR | Evidência | Status |
|---|---|---|---|---|---|---|
| | | | | | | |

## Anexo F — Checklist de code review

- [ ] Aderente à spec e aos critérios de aceitação.
- [ ] Testes cobrem o comportamento e casos de erro.
- [ ] Sem segredos, dados sensíveis em log ou práticas inseguras.
- [ ] Tratamento de erro e concorrência adequados.
- [ ] Impacto em NFRs avaliado.
- [ ] Legibilidade, nomenclatura e complexidade aceitáveis.
- [ ] Rastreabilidade (`CHG`/`RF`) presente.
- [ ] Documentação/ADR atualizados.

## Anexo G — Checklist de segurança e privacidade

- [ ] Dados pessoais/sensíveis identificados e minimizados.
- [ ] Autorização por papel verificada.
- [ ] Auditoria de acesso/alteração registrada.
- [ ] Criptografia em trânsito e repouso.
- [ ] Segredos fora do código.
- [ ] Dependências sem vulnerabilidade crítica.
- [ ] LLM externo avaliado (contrato, anonimização, retenção).

## Anexo H — Checklist de acessibilidade (WCAG 2.2 AA)

- [ ] Navegação completa por teclado.
- [ ] Foco visível e ordem lógica.
- [ ] Contraste adequado.
- [ ] Rótulos, instruções e mensagens de erro acessíveis.
- [ ] Compatibilidade com leitor de tela nos fluxos principais.
- [ ] Sem dependência exclusiva de cor ou movimento.

## Anexo I — Registro de aprovação

```text
Gate: G0 | G1 | G2 | G3 | G4 | G5 | G6
CHG:
Aprovador:
Papel:
Data/hora:
Evidência (link/ID):
Ressalvas:
```

## Anexo J — Evidência de testes

```text
Teste: CT-...
Comando/ambiente:
Versão/commit:
Data/hora:
Resultado: passou | falhou
Critérios cobertos: CA-...
Relatório/log:
```

---

# 17. Conformidade e auditoria

1. Uma mudança é auditável se for possível reconstruir a cadeia `CHG → RF → CA → T → CT → commit → evidência → aprovação`.
2. O Orchestrator mantém o índice de mudanças e o status de gates.
3. Auditorias por amostragem verificam: evidências, independência de revisão, rastreabilidade e atualização de specs.
4. Não conformidades geram ação corretiva com prazo e responsável.
5. Exceções ao processo exigem ADR, aprovação do Human Owner e registro no changelog.

---

**Fim da proposta — v1.0**
