# Physio Platform
## Documento inicial de arquitetura e roteiro de implementação

**Versão:** 0.1 — Documento fundador  
**Data:** 02/12/2026  
**Natureza:** MVP — Minimum Viable Product  
**Objetivo:** Gestão inteligente de clínicas de fisioterapia com agentes de inteligência artificial.

---

# 1. Visão do projeto

A Physio Platform será uma plataforma de gestão e inteligência operacional especializada em clínicas de fisioterapia, inicialmente desenvolvida para atender a uma clínica própria, com foco em idosos e pessoas com deficiência física.

A plataforma deverá permitir que uma equipe pequena opere com elevada eficiência, utilizando automação de processos e agentes de inteligência artificial.

A arquitetura deverá permitir sua evolução para um produto SaaS, atendendo múltiplas clínicas.

## 1.1 Objetivos estratégicos

1. Automatizar processos administrativos.
2. Centralizar informações dos pacientes.
3. Gerenciar consultas, sessões e tratamentos.
4. Organizar prontuários eletrônicos.
5. Controlar receitas, despesas e faturamento.
6. Utilizar agentes de IA para executar tarefas operacionais.
7. Oferecer indicadores para gestão.
8. Preparar a plataforma para integração com equipamentos de fisioterapia.

## 1.2 Princípios fundamentais

- Desenvolvimento incremental.
- Arquitetura modular.
- Separação entre domínio e infraestrutura.
- Segurança e privacidade desde o início.
- Automação com supervisão humana.
- Interoperabilidade.
- Escalabilidade progressiva.
- Baixo custo operacional inicial.

# 2. Escopo funcional do MVP

O MVP será composto por seis áreas funcionais.

### Módulo 1 — Gestão de pacientes

Responsável pelo cadastro e relacionamento com pacientes.

Funcionalidades:
- Cadastro de pacientes.
- Dados pessoais e contatos.
- Contatos de emergência.
- Responsáveis legais e representantes, quando aplicável.
- Histórico de atendimentos.
- Documentos e autorizações.
- Registro de necessidades de acessibilidade.
- Histórico administrativo.

### Módulo 2 — Agenda e atendimento

Responsável pela organização dos atendimentos.

Funcionalidades:
- Cadastro de profissionais.
- Configuração de horários.
- Agendamento de consultas.
- Agendamento recorrente.
- Cancelamentos e reagendamentos.
- Confirmação automática.
- Lista de espera.
- Registro de presença e ausência.
- Notificações aos pacientes.

### Módulo 3 — Prontuário eletrônico

Responsável pelas informações clínicas.

Funcionalidades:
- Avaliação fisioterapêutica.
- Histórico clínico relevante.
- Diagnóstico fisioterapêutico registrado pelo profissional.
- Objetivos terapêuticos.
- Plano de tratamento.
- Registro das sessões.
- Evolução clínica.
- Reavaliações.
- Relatórios.

Os registros clínicos deverão possuir autoria, data, histórico de alterações e mecanismos de assinatura ou validação profissional.

A IA poderá organizar informações e elaborar documentos preliminares, mas não substituirá a avaliação ou a decisão do fisioterapeuta.

### Módulo 4 — Financeiro

Responsável pelo controle financeiro da clínica.

Funcionalidades:
- Contas a pagar.
- Contas a receber.
- Controle de pagamentos.
- Pacotes de sessões.
- Faturamento por paciente.
- Receitas por profissional.
- Despesas operacionais.
- Fluxo de caixa.
- Relatórios financeiros.

### Módulo 5 — Gestão e indicadores

Responsável pela visão administrativa da empresa.

Indicadores:
- Pacientes ativos.
- Novos pacientes.
- Atendimentos realizados.
- Taxa de ocupação.
- Taxa de faltas.
- Receita mensal.
- Despesas mensais.
- Rentabilidade por modalidade.
- Produtividade da equipe.

### Módulo 6 — Inteligência artificial

Responsável pela automação dos processos.

Agentes iniciais:

| Agente | Responsabilidade |
|---|---|
| Supervisor | Coordenação dos agentes |
| Atendimento | Comunicação e agendamento |
| Administrativo | Organização de tarefas |
| Financeiro | Monitoramento financeiro |
| Clínico documental | Organização de informações clínicas |
| Gerencial | Relatórios e indicadores |

A arquitetura deverá permitir adicionar novos agentes sem modificar os módulos centrais.

# 3. Arquitetura tecnológica

## 3.1 Stack tecnológica inicial

| Camada | Tecnologia |
|---|---|
| Linguagem backend | Rust |
| Framework | Gerax |
| Arquitetura | DDD + Hexagonal + CQRS |
| Frontend | React + TypeScript |
| Banco operacional | PostgreSQL |
| Event Store | KurrentDB, através de abstração |
| Mensageria | NATS |
| Comunicação | REST API |
| Inteligência artificial | LLMs intercambiáveis |
| Infraestrutura inicial | VPS Linux + Podman |
| Versionamento | Git |

## 3.2 Arquitetura lógica

A plataforma deverá ser organizada em camadas:

**Presentation**
- API REST.
- Interfaces web.
- Autenticação.
- Controle de acesso.

**Application**
- Casos de uso.
- Commands.
- Queries.
- Orquestração de processos.

**Domain**
- Entidades.
- Agregados.
- Value Objects.
- Domain Events.
- Regras de negócio.

**Infrastructure**
- PostgreSQL.
- KurrentDB.
- NATS.
- Integrações externas.
- Provedores de IA.

## 3.3 Organização do backend

O backend deverá iniciar como um monólito modular.

Módulos sugeridos:

```text
physio-platform/
├── apps/
│   ├── api/
│   └── ai-orchestrator/
│
├── crates/
│   ├── domain/
│   ├── application/
│   ├── infrastructure/
│   ├── patients/
│   ├── professionals/
│   ├── scheduling/
│   ├── clinical/
│   ├── billing/
│   ├── management/
│   ├── notifications/
│   └── ai/
│
├── frontend/
│
├── migrations/
├── deployment/
├── docs/
└── Cargo.toml
```

Os módulos deverão ter limites bem definidos e comunicação através de interfaces e eventos.

A adoção de microsserviços será considerada somente quando houver necessidade operacional real.

## 3.4 Estratégia de persistência

PostgreSQL será utilizado para consultas e projeções operacionais.

A camada de eventos deverá possuir uma abstração independente do fornecedor.

A integração com KurrentDB permitirá evoluir para Event Sourcing, mantendo os eventos de domínio como fonte de verdade nas áreas em que essa abordagem for adotada.

Também deverão ser considerados:
- Transactional Outbox.
- Idempotência.
- Controle de concorrência.
- Projeções reconstruíveis.
- Auditoria.
- Versionamento de eventos.

# 4. Arquitetura multiagente

## 4.1 Agente supervisor

O supervisor será responsável por:
- Receber tarefas.
- Identificar o agente responsável.
- Distribuir atividades.
- Controlar execução.
- Acompanhar resultados.
- Detectar falhas.
- Encaminhar situações para intervenção humana.

## 4.2 Agentes especializados

Cada agente deverá possuir:

- Identidade própria.
- Responsabilidades delimitadas.
- Ferramentas autorizadas.
- Permissões específicas.
- Contexto de execução.
- Registro de atividades.
- Limites operacionais.

Os agentes não deverão possuir acesso irrestrito ao banco de dados.

As operações deverão ocorrer por meio de APIs e casos de uso autorizados.

## 4.3 Fluxo de execução

```text
Evento de negócio
       |
       v
AI Supervisor
       |
       v
Identificação da tarefa
       |
       v
Seleção do agente
       |
       v
Execução autorizada
       |
       v
Validação do resultado
       |
       v
Registro da atividade
       |
       v
Conclusão ou intervenção humana
```

## 4.4 Limites clínicos

O sistema poderá:
- Organizar dados clínicos.
- Preparar relatórios.
- Identificar informações ausentes.
- Apresentar indicadores.
- Sugerir pontos de atenção para revisão.

O sistema não poderá assumir autonomamente:
- Diagnóstico fisioterapêutico.
- Prescrição de tratamento.
- Alteração de plano terapêutico.
- Decisões clínicas reservadas ao profissional.

Funcionalidades clínicas baseadas em IA deverão passar por avaliação científica, de segurança e regulatória, incluindo eventual enquadramento como software como dispositivo médico.

# 5. Segurança e privacidade

A plataforma deverá considerar desde a primeira versão:

- LGPD.
- Criptografia em trânsito e em repouso.
- Controle de acesso baseado em papéis.
- Autenticação segura.
- Registro de auditoria.
- Separação dos dados de cada clínica.
- Backups automatizados.
- Política de retenção de dados.
- Proteção de credenciais.
- Gestão de consentimentos e bases legais aplicáveis.

Dados clínicos não deverão ser enviados a modelos externos sem avaliação contratual, técnica e jurídica adequada.

# 6. Plano de implementação

## Fase 1 — Fundação

Objetivo: preparar a estrutura técnica.

Entregáveis:
- Repositório.
- Workspace Rust.
- Integração com Gerax.
- Configuração PostgreSQL.
- Autenticação.
- Autorização.
- Estrutura modular.
- Migrations.
- Testes automatizados.
- CI/CD inicial.

## Fase 2 — Operação básica

Objetivo: tornar a clínica administrável digitalmente.

Entregáveis:
- Cadastro de pacientes.
- Cadastro de profissionais.
- Agenda.
- Agendamentos.
- Controle de presença.
- Notificações.

## Fase 3 — Gestão clínica

Objetivo: digitalizar o atendimento fisioterapêutico.

Entregáveis:
- Prontuário eletrônico.
- Avaliação fisioterapêutica.
- Plano terapêutico.
- Registro de sessões.
- Evolução.
- Reavaliação.
- Relatórios clínicos.

## Fase 4 — Gestão financeira

Objetivo: controlar a operação financeira.

Entregáveis:
- Receitas.
- Despesas.
- Pagamentos.
- Pacotes.
- Fluxo de caixa.
- Relatórios.

## Fase 5 — Inteligência artificial

Objetivo: automatizar tarefas administrativas.

Entregáveis:
- AI Supervisor.
- Agente de atendimento.
- Agente administrativo.
- Agente financeiro.
- Agente clínico documental.
- Agente gerencial.
- Registro e auditoria de execução.

## Fase 6 — Implantação piloto

Objetivo: validar o sistema na clínica.

Entregáveis:
- Ambiente de produção.
- Migração inicial de dados.
- Treinamento da equipe.
- Monitoramento.
- Correção de problemas.
- Avaliação de resultados.

# 7. Evolução do produto

Após a validação do MVP:

**V2 — Inteligência clínica**
- Indicadores funcionais.
- Relatórios avançados.
- Integração com sensores.
- Monitoramento remoto.
- Apoio à avaliação clínica.

**V3 — Plataforma avançada**
- Realidade virtual.
- Análise computadorizada de movimento.
- Integração com equipamentos.
- Funcionalidades clínicas avançadas sujeitas à regularização aplicável.

**V4 — SaaS**
- Multi-tenancy.
- Gestão de múltiplas clínicas.
- Assinaturas.
- Planos comerciais.
- Gestão de organizações.
- APIs de integração.
- Marketplace de integrações e agentes.

# 8. Estratégia de implantação

A primeira infraestrutura deverá ser pequena e econômica.

Recomendações:
- Uma VPS Linux.
- Containers Podman.
- PostgreSQL.
- Backend Rust.
- Frontend web.
- Backup externo.
- Monitoramento.
- Acesso administrativo protegido.

Não haverá necessidade inicial de Kubernetes.

A infraestrutura deverá ser preparada para expansão, mas a complexidade operacional será mantida sob controle.

# 9. Critérios de sucesso do MVP

O MVP será considerado validado quando:

1. A clínica conseguir cadastrar e acompanhar seus pacientes.
2. A agenda funcionar sem controles paralelos.
3. Os profissionais conseguirem registrar os atendimentos.
4. O financeiro apresentar informações confiáveis.
5. Os agentes executarem tarefas administrativas autorizadas.
6. A equipe conseguir utilizar o sistema no cotidiano.
7. Os registros forem auditáveis e protegidos.
8. O custo operacional da plataforma for compatível com o porte da clínica.

# 10. Diretriz final

A Physio Platform deverá nascer como uma solução tecnológica própria, desenvolvida para resolver problemas reais de uma clínica de fisioterapia.

A primeira clínica será o ambiente de validação.

A inteligência artificial será o principal diferencial operacional.

A arquitetura será preparada para crescimento, mas a implementação será incremental.

**Objetivo de longo prazo:** transformar a operação de uma clínica de fisioterapia em uma plataforma tecnológica escalável, capaz de apoiar outras empresas de saúde e reabilitação.

---

**Fim do documento — Physio Platform v0.1**
