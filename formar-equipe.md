# Como montar a equipe de agentes no Orca — impactos de cada escolha

Documento gerado pelo Arkon em 05/12/2026, a partir do estado atual:
projetos cadastrados `projetos` (`/Apps/projetos`), `physio-platform`, `engenharia-software`, `Bots`; nenhum PR aberto; um único dono.

---

## As três opções

| | Equipe por projeto | Equipe geral | Só workers |
|---|---|---|---|
| Quem é fixo | um bot por projeto | um bot para tudo | ninguém |
| Contexto | cada bot acumula só o do seu repositório | um bot acumula tudo | zero acúmulo |
| Quem decide o quê | o coordenador roteia por projeto | o coordenador escolhe o especialista | o coordenador escreve tudo na tarefa |
| Manutenção | alta (um bot por projeto) | média | baixa |
| Isolamento | alto | baixo | alto por tarefa |

Os três formatos usam **workers** para executar: o worker é temporário, nasce numa workspace do repositório certo, entrega o PR e termina. A escolha da equipe fixa é sobre **quem sabe as regras**, não sobre quem digita o código.

## Impactos

### 1. Contexto e consistência
Um bot fixo tem SOUL.md e memória próprios. Ele aprende coisas como "neste repositório rodar `pnpm test` antes do commit" ou "as branches aqui são `feat/`" — e isso se acumula, melhorando a entrega com o tempo.

- **Por projeto**: o aprendizado fica isolado. Bom quando cada projeto tem convenções diferentes; ruim quando são iguais, porque a mesma regra é repetida em vários bots.
- **Geral**: um só lugar para as regras, menos duplicação. Risco de misturar convenções de repositórios diferentes.
- **Só workers**: nenhum acúmulo. Cada tarefa precisa trazer a instrução completa.

### 2. Custo
Cada bot é um agente a mais: consome tokens nas conversas dele, ocupa espaço na lista e precisa de manutenção (propósito, memória, atualização). Workers existem só durante a tarefa, então custam menos — mas não aprendem nada entre tarefas.

Para projeto pequeno e esporádico, um bot dedicado é caro. Para projeto grande e recorrente, é o que se paga.

### 3. Coordenação
Mais bots = mais agentes para sincronizar e mais chance de dois mexerem no mesmo repositório.

- **Por projeto**: cada bot fica preso ao seu repositório (`--worktree`), o conflito cai, o roteamento é óbvio.
- **Geral**: o coordenador precisa escolher bem quem pega o quê; risco de sobreposição.
- **Só workers**: o coordenador carrega toda a coordenação; nada é paralelo sem ele escrever cada tarefa.

### 4. Paralelismo
Isso é resolvido por **workspace**, não pelo bot: quantas workspaces existirem, quantos workers podem rodar ao mesmo tempo. A escolha da equipe limita **foco**, não paralelismo.

### 5. Crescimento
- **Por projeto** escala melhor: quando um repositório vira o principal, ele já tem dono e regras.
- **Geral** vira gargalo: um bot só, todos os assuntos no mesmo contexto, começando a misturar convenções.
- **Só workers** não escala em consistência: o mesmo trabalho repetido sempre do zero.

### 6. Ruído para o dono
Cada bot novo é um card para aprovar e uma memória para manter. Com dois projetos e um dono, três bots fixos ainda é barato; com dez projetos, vira um segundo emprego.

## Recomendação para o estado atual

**Equipe geral agora, dividida depois.**

Motivos: dois repositórios, nenhum PR aberto, modelo ainda em aprendizado. Um bot generalista (ou só o coordenador + workers) resolve o dia a dia, e o atrito aparece antes de você pagar a manutenção de bots separados.

**Gatilho para dividir**: quando um projeto tiver tarefas recorrentes com regras próprias (testes, deploy, estilo) e você se pegar repetindo as mesmas instruções a cada tarefa. Aí um bot dedicado se paga.

**Gatilho para recuar**: se você tiver bots fixos que ficam semanas sem tarefa, a equipe está maior do que o trabalho — volte para só workers.

## Como cada opção se cria

Equipe por projeto (um bot preso a um repositório):

```bash
orca bot create --offer --name 'Backend physio' \
  --purpose 'Cuida do repositório physio-platform' \
  --worktree 'id:d874dda6-72e6-4fc1-a10d-737a4bb88b9d'
```

Equipe geral (um bot sem vínculo fixo, que recebe tarefas de qualquer projeto):

```bash
orca bot create --offer --name 'Dev geral' \
  --purpose 'Executa tarefas de código em qualquer projeto cadastrado'
```

Só workers (nenhum bot novo): o coordenador abre um worker por tarefa:

```bash
orca orchestration worker-start --worktree new-child \
  --repo physio-platform --agent opencode2 --spec '...'
```

Em todos os casos, nada é criado até você aprovar o card no Orca.

## Estado da decisão

Aberto no item **Definir a equipe de agentes (por projeto ou geral)** — opções: uma equipe por projeto, uma equipe geral (recomendada), ou só workers por tarefa.
