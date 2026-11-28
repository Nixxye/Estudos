# Lista de questões da P2 (extras, baseadas no conteúdo do professor)

Banco de **37 questões novas**, ordenado pela **ênfase do professor** ([Topicos_Prioritarios.md](../../Compilado/Topicos_Prioritarios.md)). Elas **não** repetem os exercícios dele ([Exercicios_do_Professor.md](../Exercicios_do_Professor.md)) nem os dos labs ([Lista_Questoes_Labs](../../../Lista_Questoes_Labs.md)): são **extras**, no estilo do que ele cobra, e as contas foram conferidas por simulação. O gabarito está em [Gabarito_Lista_Questoes_P2.md](Gabarito_Lista_Questoes_P2.md).

## Como ler cada questão

Todas seguem o mesmo molde, para você achar a informação rápido:

| Marca | O que é |
|---|---|
| **Título** `Qn · ★ · assunto` | número, nível (★ básica · ★★ média · ★★★ nível de prova) e o assunto |
| 📋 **Dados** | o que o enunciado fornece (em tabela ou bloco de código) |
| ✏️ **Pede** | o que você deve responder, em itens **(a), (b), (c)**; em algumas há uma **tabela para preencher** |
| 📖 **Revisar** | onde estudar no [compilado](../../Compilado/README.md) |

**Como usar:** responda no papel, **sem olhar** o compilado, com a [documentação do ThreadX](../../Compilado/Referencia_API_ThreadX.md) ao lado (como na prova). Depois confira no gabarito e refaça, no dia seguinte, as que errou.

## Índice geral

| Bloco | Q | Nível | Assunto |
|---|---|---|---|
| **A** Escalonar e desenhar | [Q1](#q1) | ★★ | RM: linha do tempo e tempo de resposta |
| | [Q2](#q2) | ★★★ | RM × EDF (o RM perde o prazo) |
| | [Q3](#q3) | ★★ | com e sem preempção |
| | [Q4](#q4) | ★★ | Round Robin |
| | [Q5](#q5) | ★★ | executivo cíclico |
| | [Q6](#q6) | ★★ | RM, EDF e LLF comparados |
| **B** Escalonabilidade | [Q7](#q7) | ★★ | Teorema 1 em três conjuntos |
| | [Q8](#q8) | ★★★ | Teorema 3 completo |
| | [Q9](#q9) | ★★★ | provar que NÃO é escalonável |
| | [Q10](#q10) | ★★★ | Teorema com bloqueio |
| | [Q11](#q11) | ★★ | tempo de resposta pela fórmula |
| | [Q12](#q12) | ★ | verdadeiro ou falso |
| **C** Inversão e deadlock | [Q13](#q13) | ★★★ | inversão de prioridade e herança |
| | [Q14](#q14) | ★★★ | deadlock e PCP |
| | [Q15](#q15) | ★★ | bloqueio × inversão × deadlock |
| | [Q16](#q16) | ★★ | PIP × PCP |
| | [Q17](#q17) | ★★ | condições de Coffman |
| **D** Aplicação ThreadX | [Q18](#q18) | ★★★ | portão automático (estilo prova) |
| | [Q19](#q19) | ★★ | `tx_application_define` com pool |
| | [Q20](#q20) | ★★ | achar os erros no código |
| | [Q21](#q21) | ★★ | event flags passo a passo |
| | [Q22](#q22) | ★ | filas: capacidade e bloqueio |
| | [Q23](#q23) | ★★ | timers |
| | [Q24](#q24) | ★★ | conversão para ticks |
| | [Q25](#q25) | ★★ | semáforo × mutex |
| **E** Mensagens | [Q26](#q26) | ★★★ | cliente-servidor |
| | [Q27](#q27) | ★★ | assíncrona, síncrona, Send-Receive-Reply |
| | [Q28](#q28) | ★★ | métodos × arquiteturas |
| **F** Exclusão mútua | [Q29](#q29) | ★★ | race condition |
| | [Q30](#q30) | ★★ | as 4 tentativas de software |
| | [Q31](#q31) | ★★ | solução baseada em atraso |
| | [Q32](#q32) | ★★★ | `lock`/`unlock` com `LDREX/STREX` |
| | [Q33](#q33) | ★ | deadlock, livelock, starvation |
| **G** Memória e boot | [Q34](#q34) | ★★ | onde fica cada variável |
| | [Q35](#q35) | ★★ | thread × processo |
| | [Q36](#q36) | ★★ | estruturas de controle |
| | [Q37](#q37) | ★★ | ordem do boot |

---

# Bloco A: Escalonar e desenhar o diagrama de tempo

<a id="q1"></a>
### Q1 · ★★ · RM: linha do tempo e tempo de resposta

📋 **Dados** (prazo = período; todas liberadas em t = 0; prioridades por RM)

| Tarefa | Período T | Execução C | Prioridade |
|---|---|---|---|
| T1 | 4 | 1 | **maior** |
| T2 | 6 | 2 | média |
| T3 | 12 | 3 | **menor** |

✏️ **Pede**
1. Desenhe a linha do tempo de **0 a 12** na notação do professor.
2. Dê o **tempo de resposta** de cada tarefa.
3. Há **prazo perdido**?

📖 **Revisar:** [guia G1](../../Compilado/Revisao_e_Guia.md#g1)

<a id="q2"></a>
### Q2 · ★★★ · RM × EDF (o RM perde o prazo)

📋 **Dados** (prazo = período; todas liberadas em t = 0)

| Tarefa | Período T | Execução C |
|---|---|---|
| T1 | 5 | 2 |
| T2 | 7 | 4 |

✏️ **Pede**
1. Desenhe o escalonamento por **RM** de 0 a 14 e diga **quem perde o prazo**.
2. Desenhe o escalonamento por **EDF** e mostre que **cumpre**.
3. Qual é a **utilização** e o que ela diz sobre o EDF?

📖 **Revisar:** [4.8 EDF e 4.11 Teoremas](../../Compilado/15_Escalonamento.md#c4-rma)

<a id="q3"></a>
### Q3 · ★★ · Com e sem preempção

📋 **Dados** (três jobs aperiódicos; **número maior = prioridade maior**)

| Job | Prioridade | Liberado em | Execução C |
|---|---|---|---|
| **c** | 1 | t = 0 | 5 |
| **b** | 2 | t = 3 | 3 |
| **a** | 3 | t = 4 | 2 |

✏️ **Pede**
1. Desenhe a linha do tempo **com preempção** e dê o tempo de resposta de cada job.
2. Desenhe a linha do tempo **sem preempção** e dê o tempo de resposta de cada job.

📖 **Revisar:** [4.4 Preemptivo × não preemptivo](../../Compilado/15_Escalonamento.md#c4-gantt)

<a id="q4"></a>
### Q4 · ★★ · Round Robin

📋 **Dados**

| Tarefa | Execução C | Liberada em |
|---|---|---|
| τ1 | 7 | t = 0 |
| τ2 | 4 | t = 0 |
| τ3 | 3 | t = 5 |

| Parâmetro | Valor |
|---|---|
| Quantum T_q | **2** |
| Fila inicial | [τ1, τ2] |
| Regra de empate | quem **chega** no mesmo instante em que outra é preemptada entra na fila **antes** |

✏️ **Pede**
1. Dê a **linha do tempo**.
2. Dê o **instante de término** de cada tarefa.

📖 **Revisar:** [4.6 Round Robin](../../Compilado/15_Escalonamento.md#c4-isr)

<a id="q5"></a>
### Q5 · ★★ · Executivo cíclico

📋 **Dados**

| Tarefa | T | C |
|---|---|---|
| T1 | 4 | 1 |
| T2 | 6 | 2 |
| T3 | 12 | 3 |

Condições para o quadro f: **(i)** f ≥ maior C; **(ii)** f divide o hiperperíodo; **(iii)** `2f − mdc(f, T_i) ≤ D_i` para toda tarefa.

🧩 Essas três condições **não estão nos slides** do professor (sch 15.14 só mostra os conceitos de *major* e *minor cycle*): vêm da literatura clássica de executivo cíclico (Baker e Shaw, 1989; Liu, *Real-Time Systems*). O hiperperíodo é o **mmc** dos períodos.

✏️ **Pede**
1. Qual o **hiperperíodo** (*major cycle*)?
2. Escolha o **quadro f** (*minor cycle*) aplicando as três condições.
3. Monte a **tabela**: quais jobs executam em cada quadro.

📖 **Revisar:** [4.7 Executivo cíclico](../../Compilado/15_Escalonamento.md#c4-isr)

<a id="q6"></a>
### Q6 · ★★ · RM, EDF e LLF comparados

✏️ **Pede:** preencha a tabela.

| | **RM** | **EDF** | **LLF** |
|---|---|---|---|
| O que decide quem executa | | | |
| Prioridade: fixa ou dinâmica? | | | |
| Condição de escalonabilidade mais simples | | | |

📖 **Revisar:** [4.8 a 4.11](../../Compilado/15_Escalonamento.md#c4-isr) e [Revisão 5.1](../../Compilado/Revisao_e_Guia.md#c5)

---

# Bloco B: Testes de escalonabilidade e tempo de resposta

<a id="q7"></a>
### Q7 · ★★ · Teorema 1 em três conjuntos

📋 **Dados** (prazo = período; RM)

| Conjunto | T | C |
|---|---|---|
| (a) | 5, 10, 20 | 1, 2, 3 |
| (b) | 3, 5, 11 | 1, 1, 5 |
| (c) | 4, 6 | 3, 3 |

✏️ **Pede:** aplique o **Teorema 1** e classifique cada um como **garantido**, **inconclusivo** ou **impossível**.

| Conjunto | U | Limite `n(2^(1/n) − 1)` | Classificação |
|---|---|---|---|
| (a) | | | |
| (b) | | | |
| (c) | | | |

📖 **Revisar:** [4.11](../../Compilado/15_Escalonamento.md#c4-rma) e [guia G2](../../Compilado/Revisao_e_Guia.md#g2)

<a id="q8"></a>
### Q8 · ★★★ · Teorema 3 completo

📋 **Dados** (prazo = período; RM)

| Tarefa | T | C |
|---|---|---|
| τ1 | 5 | 1 |
| τ2 | 8 | 3 |
| τ3 | 20 | 5 |

✏️ **Pede**
1. Para **cada tarefa**, liste os **pontos (k, l)** (instantes `t`).
2. Calcule **S(t)** em cada ponto (jobs de cada tarefa, trabalho, S).
3. Conclua. Use o **atalho** (parar no primeiro S ≤ 1) e diga **qual ponto basta** para cada tarefa.

📖 **Revisar:** [guia G2](../../Compilado/Revisao_e_Guia.md#g2)

<a id="q9"></a>
### Q9 · ★★★ · Provar que NÃO é escalonável

📋 **Dados** (prazo = período; RM)

| Tarefa | T | C |
|---|---|---|
| T1 | 5 | 2 |
| T2 | 7 | 4 |

✏️ **Pede:** prove que o conjunto **não** é escalonável por RM usando
1. o **Teorema 3**;
2. a **análise do tempo de resposta**, `R = C + Σ⌈R/T_j⌉·C_j`.

E responda: 3. **Por que não basta** olhar só `t = T_2`?

📖 **Revisar:** [guia G2](../../Compilado/Revisao_e_Guia.md#g2)

<a id="q10"></a>
### Q10 · ★★★ · Teorema com bloqueio

📋 **Dados** (prazo = período; RM; o conjunto é o da Q8)

| Tarefa | T | C | Bloqueio B |
|---|---|---|---|
| τ1 | 5 | 1 | **2** |
| τ2 | 8 | 3 | **1** |
| τ3 | 20 | 5 | **0** |

Fórmula: `S(t) = [Σ_{j<i} C_j·⌈t/T_j⌉ + C_i + B_i] / t`, com o **B_i da própria tarefa i**.

✏️ **Pede:** aplique o teorema exato com bloqueio a cada tarefa e **conclua**.

📖 **Revisar:** [4.13 com bloqueio](../../Compilado/15_Escalonamento.md#c4-bloq)

<a id="q11"></a>
### Q11 · ★★ · Tempo de resposta pela fórmula

📋 **Dados:** o conjunto da **Q1** (T = 4, 6, 12; C = 1, 2, 3; RM).

✏️ **Pede**
1. Calcule o tempo de resposta de **T3** pela **fórmula iterativa**.
2. Compare com o desenho da Q1.
3. Mostre a decomposição **R = C + interferência** (de T1 e de T2).

<a id="q12"></a>
### Q12 · ★ · Verdadeiro ou falso

✏️ **Pede:** marque V ou F e **justifique**.

| | Afirmação | V ou F | Justificativa |
|---|---|---|---|
| (a) | "U ≤ 1 garante que o RM escalona." | | |
| (b) | "Se o Teorema 1 falhar, o conjunto não é escalonável." | | |
| (c) | "Para provar que um conjunto é escalonável pelo Teorema 3, basta um instante por tarefa." | | |
| (d) | "No EDF, U ≤ 1 é suficiente se o prazo é o período." | | |
| (e) | "Tarefas esporádicas entram na análise com o intervalo mínimo entre jobs." | | |

---

# Bloco C: Inversão de prioridade, deadlock, PIP e PCP

<a id="q13"></a>
### Q13 · ★★★ · Inversão de prioridade e herança

📋 **Dados** (**número maior = prioridade maior**; um único recurso **S**)

| Tarefa | Prioridade | Chega em | Sequência de execução |
|---|---|---|---|
| **L** | 1 (baixa) | t = 0 | executa 2 → **pega S** → executa 4 dentro de S → solta S → executa 1 |
| **M** | 2 (média) | t = 3 | executa 5 (**não usa S**) |
| **H** | 3 (alta) | t = 5 | executa 1 → **pega S** → executa 2 dentro de S → solta S → executa 1 |

✏️ **Pede**
1. Desenhe **sem protocolo** e mostre a **inversão de prioridade**.
2. Dê o **tempo de resposta de H** e o seu **tempo de bloqueio**.
3. Redesenhe **com herança de prioridade** e **compare**.

📖 **Revisar:** [1.8](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c1-dead) e [guia G3](../../Compilado/Revisao_e_Guia.md#g3)

<a id="q14"></a>
### Q14 · ★★★ · Deadlock e PCP

📋 **Dados** (**número maior = prioridade maior**; dois recursos **S1** e **S2**)

| Tarefa | Prioridade | Chega em | Sequência de execução |
|---|---|---|---|
| **a** | 1 | t = 0 | executa 2 → pega **S1** → executa 2 → pega **S2** → executa 1 → solta S2 e S1 |
| **b** | 2 | t = 3 | executa 1 → pega **S2** → executa 1 → pega **S1** → executa 1 → solta S1 e S2 |

✏️ **Pede**
1. Mostre que **sem protocolo** há **deadlock**.
2. Aplique o **PCP** (tetos, linha do "system ceiling" e as 4 regras) e mostre que **evita**.
3. O **PIP** evitaria?

📖 **Revisar:** [4.12 PCP](../../Compilado/15_Escalonamento.md#c4-recursos) e [guia G3](../../Compilado/Revisao_e_Guia.md#g3)

<a id="q15"></a>
### Q15 · ★★ · Bloqueio × inversão × deadlock

✏️ **Pede:** preencha a tabela e marque qual dos três é **normal e inevitável**.

| Termo | Definição (a do professor, quando houver) | Exemplo curto | Normal e inevitável? |
|---|---|---|---|
| **Bloqueio** | | | |
| **Inversão de prioridade** | | | |
| **Deadlock** | | | |

📖 **Revisar:** [1.8](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c1-dead)

<a id="q16"></a>
### Q16 · ★★ · PIP × PCP

✏️ **Pede:** compare na tabela e escreva a **chamada que liga a herança** no ThreadX.

| | **PIP** | **PCP** |
|---|---|---|
| O que limita | | |
| Evita deadlock? | | |
| Evita bloqueio em cadeia? | | |
| O que precisa conhecer de antemão | | |
| O ThreadX oferece? | | |

📖 **Revisar:** [4.12](../../Compilado/15_Escalonamento.md#c4-recursos)

<a id="q17"></a>
### Q17 · ★★ · Condições de Coffman

📋 **Dados:** um deadlock com **dois mutexes** (A pega M1 e pede M2; B pega M2 e pede M1).

✏️ **Pede**
1. Liste as **4 condições de Coffman**.
2. Para cada medida, diga **qual condição ela quebra**:

| Medida | Condição quebrada |
|---|---|
| (a) todas as tarefas pegam os mutexes **na mesma ordem** | |
| (b) usar **timeout** no `tx_mutex_get` | |
| (c) pegar **todos os mutexes de uma vez** | |

📖 **Revisar:** [1.8](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c1-dead)

---

# Bloco D: Aplicação ThreadX (UML e código)

<a id="q18"></a>
### Q18 · ★★★ · Portão automático (estilo prova)

📋 **Dados**

| Elemento | Comportamento |
|---|---|
| **Sensor de presença** | gera uma interrupção; a **ISR** sinaliza a thread "Controle" por **event flag** |
| **Thread "Controle"** | ao receber o evento, envia o comando `ABRIR` a "Motor" por uma **fila** e inicia um **timer one-shot de 5 s** |
| **Timer** | quando expira, a **função de expiração** envia o comando `FECHAR` à fila |
| **Thread "Motor"** | recebe os comandos da fila e aciona o motor (função `motor(cmd)` já disponível) |

| Objetos pedidos | Quantidade |
|---|---|
| ISR | 1 |
| Threads | 2 (Controle, Motor) |
| Event flags | 1 |
| Fila | 1 |
| Timer | 1 (one-shot, 5 s) |

✏️ **Pede**
1. Desenhe o **diagrama UML** com os comandos.
2. Escreva `tx_application_define()`.
3. Escreva a **função principal de "Controle"**.
4. Escreva a **função de expiração** do timer.

📖 **Revisar:** [3.5](../../Compilado/14_RTOS_e_ThreadX.md#c3-appdef) e [guia G6](../../Compilado/Revisao_e_Guia.md#g6)

<a id="q19"></a>
### Q19 · ★★ · `tx_application_define` com pool

📋 **Dados:** o que precisa ser criado.

| Objeto | Especificação |
|---|---|
| **Byte pool** | 4096 bytes |
| **Thread 1** | prioridade **3**, pilha de **1024 bytes** alocada do pool, auto start |
| **Thread 2** | prioridade **7**, pilha de **1024 bytes** alocada do pool, auto start |
| **Semáforo** | contador inicial **0** |
| **Mutex** | com **herança** de prioridade |
| **Fila** | mensagens de **3 palavras**, capacidade para **10 mensagens**, área **global** |

✏️ **Pede**
1. Escreva a parte de `tx_application_define()` que cria tudo isso.
2. Calcule o **tamanho da área da fila** (em bytes).

📖 **Revisar:** [API do ThreadX, seções 6 a 9](../../Compilado/Referencia_API_ThreadX.md#r6)

<a id="q20"></a>
### Q20 · ★★ · Achar os erros no código

📋 **Dados**

```c
void inicializa(void)
{
    TX_QUEUE fila;
    UCHAR    area[50];
    tx_queue_create(&fila, "fila", 8, area, 50);
    TX_THREAD th;
    tx_thread_create(&th, "th", th_main, 0, pilha, 256, 0, 5, TX_NO_TIME_SLICE, TX_AUTO_START);
}
void th_main(void)
{
    MsgX m;
    while (1) { tx_queue_receive(&fila, &m, TX_NO_WAIT); }
}
void timer_expira(ULONG in)
{
    MsgX m = { 1 };
    tx_queue_send(&fila, &m, TX_WAIT_FOREVER);
}
```

✏️ **Pede:** liste os **erros** e **explique cada um**.

| # | Onde | Erro | Por quê |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |
| 6 | | | |

📖 **Revisar:** [3.3 e 3.5](../../Compilado/14_RTOS_e_ThreadX.md#c3-comp)

<a id="q21"></a>
### Q21 · ★★ · Event flags passo a passo

📋 **Dados:** o grupo começa em `0x00`.

| Passo | Quem | Operação |
|---|---|---|
| 1 | thread C | `get(0x05, TX_AND_CLEAR, &atuais, TX_WAIT_FOREVER)` |
| 2 | thread D | `get(0x02, TX_OR, &atuais, TX_WAIT_FOREVER)` |
| 3 | thread A | `set(0x04, TX_OR)` |
| 4 | thread B | `set(0x02, TX_OR)` |
| 5 | thread A | `set(0x01, TX_OR)` |

✏️ **Pede:** preencha e dê o **estado final**.

| Passo | Grupo após o passo | Quem acorda | Valor de `atuais` |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |

📖 **Revisar:** [API do ThreadX, event flags](../../Compilado/Referencia_API_ThreadX.md#r5)

<a id="q22"></a>
### Q22 · ★ · Filas: capacidade e bloqueio

✏️ **Pede**

| | Pergunta | Resposta |
|---|---|---|
| (a) | área de **120 bytes**, mensagem de **3 palavras**: capacidade? | |
| (b) | área de **50 bytes**, mensagem de **2 palavras**: capacidade? | |
| (c) | `tx_queue_send(..., TX_NO_WAIT)` com a fila **cheia**: o que acontece? E com `TX_WAIT_FOREVER`? | |
| (d) | quantas **cópias** a mensagem sofre? | |

📖 **Revisar:** [API do ThreadX, filas](../../Compilado/Referencia_API_ThreadX.md#r4)

<a id="q23"></a>
### Q23 · ★★ · Timers

📋 **Dados:** `TX_TIMER_TICKS_PER_SECOND = 100`

```c
tx_timer_create(&t, "t", f, 7, 50, 200, TX_AUTO_ACTIVATE);
```

| Parâmetro | Valor |
|---|---|
| `expiration_function` | `f` |
| `expiration_input` | `7` |
| `initial_ticks` | `50` |
| `reschedule_ticks` | `200` |
| `auto_activate` | `TX_AUTO_ACTIVATE` |

✏️ **Pede**
1. **Quando** ocorre a 1ª expiração? E as seguintes?
2. O que `f` recebe como argumento?
3. O que muda se for `TX_NO_ACTIVATE`? E se `reschedule_ticks = 0`?
4. Por que `f` **não pode** usar `TX_WAIT_FOREVER`?

📖 **Revisar:** [API do ThreadX, timers](../../Compilado/Referencia_API_ThreadX.md#r8)

<a id="q24"></a>
### Q24 · ★★ · Conversão para ticks

✏️ **Pede:** preencha.

| Tempo | Ticks com **100 ticks/s** | Ticks com **1000 ticks/s** |
|---|---|---|
| (a) 2,5 s | | |
| (b) 40 min | | |
| (c) 15 ms | | |

<a id="q25"></a>
### Q25 · ★★ · Semáforo × mutex

✏️ **Pede**
1. Compare:

| | **Semáforo** | **Mutex** |
|---|---|---|
| Dono | | |
| Valores | | |
| Quem pode devolver | | |
| Herança de prioridade | | |
| Uso | | |

2. Escolha o **objeto** para cada caso:

| Caso | Objeto |
|---|---|
| (a) proteger um **buffer** compartilhado por 2 threads | |
| (b) a **ISR** avisa uma thread de que chegou um byte | |
| (c) **contar** quantos jobs foram liberados | |
| (d) uma thread manda **comandos** a outra | |

📖 **Revisar:** [3.3](../../Compilado/14_RTOS_e_ThreadX.md#c3-comp)

---

# Bloco E: Mensagens e cliente-servidor

<a id="q26"></a>
### Q26 · ★★★ · Cliente-servidor

📋 **Dados**

| Elemento | Descrição |
|---|---|
| Threads | **A, B e C** precisam usar a UART |
| Recurso | **UART**: só pode ser usada por **uma de cada vez** e **devolve um status** |

✏️ **Pede**
1. Desenhe a **arquitetura cliente-servidor** com os objetos do ThreadX.
2. Escreva o **esqueleto** do servidor e de um cliente.
3. Explique por que **não precisa de mutex**.

📖 **Revisar:** [guia G5](../../Compilado/Revisao_e_Guia.md#g5)

<a id="q27"></a>
### Q27 · ★★ · Assíncrona, síncrona e Send-Receive-Reply

✏️ **Pede**
1. Preencha:

| | **Assíncrona** | **Síncrona** | **Send-Receive-Reply** |
|---|---|---|---|
| Quem bloqueia | | | |
| Quando | | | |
| Estados das tarefas | | | |

2. Desenhe o **diagrama de sequência** do Send-Receive-Reply.

📖 **Revisar:** [2.6](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c2-msg)

<a id="q28"></a>
### Q28 · ★★ · Métodos × arquiteturas

✏️ **Pede:** marque **sim** ou **não** e **explique o motivo** (por que as mensagens funcionam nas três e as outras não).

| Método | Processador único | Memória compartilhada | Distribuída |
|---|---|---|---|
| Desabilitar interrupções | | | |
| `LDREX/STREX` | | | |
| Peterson (`flag`, `turn`) | | | |
| Mutex/semáforo em memória | | | |
| **Mensagens** | | | |

📖 **Revisar:** [2.5 e 2.6](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c2)

---

# Bloco F: Exclusão mútua

<a id="q29"></a>
### Q29 · ★★ · Race condition

📋 **Dados:** duas threads fazem `contador++` em uma variável compartilhada que vale **10**. Cada incremento é `LDR / ADD / STR`.

✏️ **Pede**
1. Mostre um **intercalamento** que deixa o contador em **11** (perde uma atualização).
2. Mostre um que deixa em **12** (correto).
3. O que é uma ***race condition***?

📖 **Revisar:** [2.2](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c2)

<a id="q30"></a>
### Q30 · ★★ · As 4 tentativas de software

✏️ **Pede:** para cada tentativa, o **defeito**, o **requisito violado** e um **intercalamento** que o mostra.

| Tentativa | Defeito | Requisito violado | Intercalamento |
|---|---|---|---|
| 1ª: variável `turn` | | | |
| 2ª: `flag` testada **antes** de levantar | | | |
| 3ª: `flag` levantada **antes** de testar | | | |
| 4ª: recuo (*back-off*) | | | |

📖 **Revisar:** [2.5](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c2)

<a id="q31"></a>
### Q31 · ★★ · Solução baseada em atraso

📋 **Dados:** um colega propõe:

> "a tarefa B espera 10 ms (`tx_thread_sleep(10)`) antes de usar o recurso, porque a A sempre termina em menos de 10 ms".

✏️ **Pede:** qual **requisito** da exclusão mútua isso viola e **por quê**?

📖 **Revisar:** [2.3](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c2)

<a id="q32"></a>
### Q32 · ★★★ · `lock`/`unlock` com `LDREX/STREX`

📋 **Dados:** trava na memória (**0 = livre**, **1 = tomada**), endereço em `R0`; Cortex-M.

✏️ **Pede**
1. Escreva em **assembly** as rotinas `lock` e `unlock`.
2. Explique o que o `STREX` **retorna**.
3. Em que situações ele **falha**?

📖 **Revisar:** [2.5](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c2)

<a id="q33"></a>
### Q33 · ★ · Deadlock, livelock ou starvation?

✏️ **Pede:** identifique.

| Situação | Termo |
|---|---|
| (a) duas tarefas, cada uma **segurando** um recurso e **pedindo o da outra** | |
| (b) duas tarefas que ficam **recuando e tentando de novo**, sempre sincronizadas, sem nunca entrar | |
| (c) uma tarefa de baixa prioridade que **nunca é atendida** porque sempre chegam tarefas mais prioritárias | |

---

# Bloco G: Concorrência, memória e boot

<a id="q34"></a>
### Q34 · ★★ · Onde fica cada variável

📋 **Dados**

```c
const int K = 3;
int a = 5;
int b;
static int c;
void f(int p)
{
    int x = p;
    static int y = 0;
    char *q = malloc(8);
}
```

✏️ **Pede:** preencha (`.const`, `.data`, `.bss`, heap ou pilha) e diga se é **compartilhada** entre as threads.

| Variável | Onde fica | Compartilhada? |
|---|---|---|
| `K` | | |
| `a` | | |
| `b` | | |
| `c` | | |
| `p`, `x` | | |
| `y` | | |
| `q` (o ponteiro) | | |
| os 8 bytes apontados por `q` | | |

📖 **Revisar:** [1.1 e 1.3](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c1-mem)

<a id="q35"></a>
### Q35 · ★★ · Thread × processo

✏️ **Pede**
1. O que as threads **compartilham** e o que é **exclusivo** de cada uma?

| Compartilham | Exclusivo de cada thread |
|---|---|
| | |

2. Diferencie **thread** e **processo** quanto à **MMU** e à **memória**.
3. Por que o Cortex-M usa **threads**?

📖 **Revisar:** [1.2](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c1-mem)

<a id="q36"></a>
### Q36 · ★★ · Estruturas de controle

✏️ **Pede:** onde alocar a estrutura de controle do ThreadX em cada caso?

| Caso | Onde alocar |
|---|---|
| (a) uma thread criada em `tx_application_define` que vive **todo o tempo** | |
| (b) uma fila **criada e apagada** durante a execução | |
| (c) um objeto alocado com `malloc` **antes** de `tx_kernel_enter()` | |

E responda: **por que nunca** como variável local?

📖 **Revisar:** [3.3](../../Compilado/14_RTOS_e_ThreadX.md#c3-comp)

<a id="q37"></a>
### Q37 · ★★ · Ordem do boot

📋 **Dados:** estes passos estão **fora de ordem**.

| Passo (fora de ordem) |
|---|
| `tx_application_define` |
| `__main` (copia `.data`, zera `.bss`) |
| reset (lê SP e PC do vetor) |
| `tx_kernel_enter` |
| `main` |
| `Reset_Handler` e `SystemInit` |
| o escalonador começa |

✏️ **Pede**
1. **Coloque em ordem** o boot de uma aplicação ThreadX.
2. Diga o **papel do PendSV**.

📖 **Revisar:** [3.2](../../Compilado/14_RTOS_e_ThreadX.md#c3) e [Resumo P1 §17](../../../P1/Resumo_P1.md#s17)
