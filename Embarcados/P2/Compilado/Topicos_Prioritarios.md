# Tópicos prioritários da P2: onde o professor deu ênfase

Lista ordenada do que mais vale estudar, com **a evidência da ênfase** e **onde está no [compilado](README.md)**. A ordem é uma **estimativa** minha, baseada nos sinais abaixo; o professor não disse o que vai cair, então confirme com ele.

## Como medi a ênfase

| Sinal | Onde olhei | Peso que dei |
|---|---|---|
| **Exercícios** | homeworks nos slides (sch 15.25, 15.52), perguntas nos slides, Q1 da prova de 2022 | alto |
| **Marcações do professor** | caixas e textos em **vermelho**, funções **circuladas**, "remark", "Always use the worst case!" | alto |
| **Relatos de alunos** | [Comentarios.md](../Comentarios.md) (de memória, de outro semestre) | alto, mas indireto |
| **Quantidade de slides** | quantos slides dedicados a cada assunto | médio |
| **Labs e projeto** | Lab 5, Lab 6 e Projeto Final cobram o mesmo conteúdo | médio |
| **Prova anterior** | Questão 1 de 2022 valia **4 dos 10 pontos** e era toda de ThreadX | alto |

**O que os alunos disseram que caiu:** escalonamento de tarefas com algoritmos dados; inversão de prioridade; cálculos de escalonabilidade; diagrama de tempo; diagrama de arquitetura cliente-servidor.

---

## Nível 1: o que mais provavelmente cai

### 1. Escalonar um conjunto de tarefas e desenhar o diagrama de tempo

- **Evidência:** relatado pelos alunos ("dava alguns algoritmos e precisava escalonar"; "caiu diagrama de tempo"); **homework sch 15.25** (linha do tempo de EDF e LLF); Lab 6 inteiro (3 tarefas sob 5 escalonamentos); o professor dedica 2 slides só à **notação do Gantt** (sch 15.6-15.7) e usa o desenho em muitos slides do deck.
- **Estudar:** [4.2 Notação Gantt](15_Escalonamento.md#c4-gantt), [4.4 a 4.10](15_Escalonamento.md#c4-isr) (preemptivo, RR, cíclico, EDF, LLF, HPF/RMA), [guia G1](Revisao_e_Guia.md#g1) e [G4](Revisao_e_Guia.md#g4).
- **Treino:** [E1 e gabarito com os diagramas](../Exercicios/Gabarito_Exercicios_do_Professor.md#r-e1).

### 2. Testes de escalonabilidade (Teoremas 1, 2 e 3, e com bloqueio)

- **Evidência:** relatado ("cálculos que mostram se um conjunto é escalonável"); é o bloco **mais longo do deck**: sch 15.19 a 15.29 (11 slides, com **dois exemplos numéricos completos**) e 15.38 a 15.42 (com bloqueio). O professor destaca em **vermelho** que o Teorema 1 é "**suficiente e não necessário**" (sch 15.21).
- **Estudar:** [4.11 Teoremas 1-3](15_Escalonamento.md#c4-rma), [4.13 com bloqueio](15_Escalonamento.md#c4-bloq), [guia G2](Revisao_e_Guia.md#g2) (fluxo de decisão, passo a passo, atalhos).
- **Armadilhas:** Teorema 1 só **garante**; para provar "**não** é escalonável" use o Teorema 2 (desenho) ou **todos** os pontos do Teorema 3.
- **Erro no slide 15.29** (linha (2,2): 0,96, o correto é 0,98), anotado no compilado.

### 3. Inversão de prioridade, PIP e PCP (e deadlock)

- **Evidência:** relatado; **definição em caixa vermelha** (sch 15.34); 8 slides (sch 15.30-15.37) com figuras de 4 tarefas e 2 semáforos; **homework sch 15.52, item 3**; cenários d e e do Lab 6; `TX_INHERIT` no slide do mutex (tx 14.29, 14.32).
- **Estudar:** [1.8 Deadlock e inversão de prioridade](13_Concorrencia_e_Exclusao_Mutua.md#c1-dead), [4.12 PIP e PCP](15_Escalonamento.md#c4-recursos) (as 4 regras do PCP), [guia G3](Revisao_e_Guia.md#g3).
- **Treino:** [figura do slide 15.33 explicada](../Inversao_prioridade_figura.png) e [E2.3 (mutex com e sem herança)](../Exercicios/Gabarito_Exercicios_do_Professor.md#r-e2).

### 4. Aplicação ThreadX: UML, `tx_application_define` e a função da thread

- **Evidência:** **Q1 da prova de 2022 valia 4 pontos** (UML 1, `tx_application_define` 1,5, thread 1,5); o professor fornece o `tx_api.h` e a documentação; Lab 5a (tabelas dos 8 threads e 7 objetos + UML) e Projeto Final cobram o mesmo; o relato do "diagrama cliente-servidor" também é UML de arquitetura.
- **Estudar:** [3.3 Componentes e símbolos UML](14_RTOS_e_ThreadX.md#c3-comp), [3.5 O que vai no `tx_application_define`](14_RTOS_e_ThreadX.md#c3-appdef), [API do ThreadX](Referencia_API_ThreadX.md), [guia G6](Revisao_e_Guia.md#g6).
- **Treino:** [Q1 2022 e gabarito](../Exercicios/Gabarito_Exercicios_do_Professor.md#r-q1) e [Gabarito completo](../Gabarito_Prova2022_Q1.md).

### 5. Arquitetura cliente-servidor e comunicação por mensagens

- **Evidência:** relatado ("pediu um diagrama de uma arquitetura cliente-servidor"); slides excl 13.45 a 13.51 (7 slides) com figuras de fila, **Send-Receive-Reply** (excl 13.48) e o modelo cliente-servidor (excl 13.50, "evolving the monitor").
- **Estudar:** [2.6 Comunicação por mensagens](13_Concorrencia_e_Exclusao_Mutua.md#c2-msg), [guia G5](Revisao_e_Guia.md#g5) (diagrama, sequência e código ThreadX).

---

## Nível 2: provavelmente cai (conteúdo de base)

### 6. Os serviços do ThreadX: thread, timer, event flags, fila, mutex, semáforo

- **Evidência:** o professor **circulou em vermelho** `tx_thread_create` e `tx_thread_sleep` (tx 14.49) e `tx_timer_create` (tx 14.51); dedica um slide de conceito e um de exemplo a cada componente (tx 14.29 a 14.62, **34 slides**, o maior bloco do deck de ThreadX); o exemplo de **event flags** (0x01 + 0x10 → 0x11, tx 14.58) e o de **fila** (20 bytes ÷ 4 = 5 mensagens, tx 14.61) têm cálculo.
- **Estudar:** [3.3](14_RTOS_e_ThreadX.md#c3-comp) e [Referencia_API_ThreadX.md](Referencia_API_ThreadX.md). Pontos de prova: **unidades** (pilha em bytes, mensagem em palavras), **0 = maior prioridade**, `wait_option`/timeout, função de expiração do timer **não bloqueia**.

### 7. Onde ficam as estruturas de controle, e memória de threads

- **Evidência:** **pergunta explícita no slide** (tx 14.39: "where in memory should we allocate such control structures?"); os "dois X vermelhos" do código errado (tx 14.35); Lab 5a (coluna "onde na memória").
- **Estudar:** [1.1 Memória: quem enxerga o quê](13_Concorrencia_e_Exclusao_Mutua.md#c1-mem), [3.3](14_RTOS_e_ThreadX.md#c3-comp) (global, heap antes do `tx_kernel_enter`, byte pool depois).

### 8. Exclusão mútua: requisitos, as 4 tentativas que falham, Peterson, LDREX/STREX

- **Evidência:** é o maior bloco do deck de exclusão mútua (excl 13.25 a 13.44, **20 slides**): os 5 requisitos, a formalização de Lamport, o glossário (deadlock, livelock, starvation, race condition: "decorar"), as soluções.
- **Estudar:** [2. Exclusão mútua](13_Concorrencia_e_Exclusao_Mutua.md#c2). Pontos de prova: **por que cada tentativa de software falha**, o que o requisito "nenhuma suposição sobre velocidade" significa, `STREX` devolve 0 em sucesso.

### 9. Concorrência: thread × processo, troca de contexto, preempção, prioridade

- **Evidência:** perguntas nos slides (conc 13.5 "how can multiple tasks execute on a single processor?" e 13.11 "how do multiple threads share a single processor?"), com a resposta passo a passo da troca de contexto.
- **Estudar:** [1. Concorrência](13_Concorrencia_e_Exclusao_Mutua.md#c1) (1.2 thread × processo, 1.7 troca de contexto).

### 10. Boot do ThreadX e inicialização

- **Evidência:** 5 slides (tx 14.63 a 14.67); Lab 5b inteiro (do vetor de Reset à primeira thread).
- **Estudar:** [3.2 ThreadX](14_RTOS_e_ThreadX.md#c3) (fluxo `main` → `tx_kernel_enter` → `tx_application_define` → escalonador, PendSV e SVC) e [Revisão](Revisao_e_Guia.md#c5).

---

## Nível 3: conteúdo conceitual (cai em questão curta)

| Tópico | Evidência | Onde |
|---|---|---|
| **Sistemas de tempo real** (hard, firm, soft) e **tarefas periódicas, esporádicas, aperiódicas** | sch 15.3-15.4, 15.8; regra "**sempre o pior caso**" (sch 15.43, com a metáfora da freada) | [4.1, 4.3](15_Escalonamento.md#c4) |
| **Round robin, executivo cíclico** | sch 15.13-15.14; homework sch 15.52 item 1 | [4.6, 4.7](15_Escalonamento.md#c4-isr) |
| **Servidores aperiódicos** (polling, deferrable, sporadic) | sch 15.45-15.49 (5 slides) | [4.14](15_Escalonamento.md#c4-nper) |
| **ISR × IST**, e interrupção como tarefa na análise | sch 15.10-15.11, 15.50-15.51; **pergunta no slide** (sch 15.50) | [4.5, 4.14](15_Escalonamento.md#c4-isr) |
| **RMA no ThreadX** (prioridade por período), **time-slice** | homework sch 15.52 itens 1 e 2; Lab 6 | [E2 e gabarito](../Exercicios/Gabarito_Exercicios_do_Professor.md#r-e2) |
| **CMSIS-RTOS, desempenho do ThreadX, família Azure** | tx 14.6-14.19 | [3.1, 3.2](14_RTOS_e_ThreadX.md#c3) |
| **Preempt threshold** | citado em tx 14.29, usado no Lab 6 (limiar 1, não 0) | [3.2](14_RTOS_e_ThreadX.md#c3) |

## O que tem menos chance

- **Protocolos que o professor não ensinou** (ICPP, SRP) e a teoria geral de EDF sem os slides: estão no [Resumo_Escalonamento](../Resumo_Escalonamento.md) como complemento.
- **Detalhes do Sporadic Server** (uma figura, sch 15.48-15.49).
- **Microssegundos do ThreadX** (tx 14.19) e a história do Azure RTOS (tx 14.16-14.18).

---

## Ordem sugerida de estudo (do maior retorno)

1. **Escalonamento** (itens 1, 2 e 3): Gantt, os três teoremas e PIP/PCP. Em torno de metade do esforço.
2. **ThreadX aplicado** (itens 4 e 6): refazer a Q1 de 2022 sem olhar, com a API ao lado.
3. **Mensagens, cliente-servidor e exclusão mútua** (itens 5 e 8).
4. **Memória e concorrência** (itens 7 e 9), **boot** (item 10).
5. Revisar o nível 3 com o [autoteste](Revisao_e_Guia.md#c7).

Pontos para marcar no seu caderno antes da prova: **prioridade 0 = maior no ThreadX, mas número maior = maior nos slides de escalonamento**; **unidades dos serviços**; **Teorema 1 só garante**; **inversão de prioridade = tarefa que não usa o recurso atrasa a de prioridade maior**.
