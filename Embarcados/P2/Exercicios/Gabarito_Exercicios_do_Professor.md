# Gabarito dos exercícios do professor (P2)

Respostas dos exercícios de [Exercicios_do_Professor.md](Exercicios_do_Professor.md). **Não é gabarito oficial**: é uma resolução construída com o material e conferida por simulação onde há contas. Cada resposta indica onde revisar no [Compilado](../Compilado/README.md).

Os **diagramas de escalonamento** (notação de Gantt do professor, sch 15.6: ▼ liberação, traço vermelho = prazo, ● fim do job, amarelo = executando, cinza = pronta esperando a CPU) estão na pasta [img/](img/), em PNG e SVG, e foram gerados por **simulação passo a passo**.

| Código | Resposta |
|---|---|
| E1 | [EDF e LLF](#r-e1) |
| E2 | [ThreadX: round robin, RMA, mutex](#r-e2) |
| Q1 | [Prova 2022, Questão 1](#r-q1) |
| P1 a P8 | [Perguntas dos slides](#r-p) |

---

<a id="r-e1"></a>
# E1. EDF e LLF (sch 15.25)

**Conjunto:** τ1 (T = 3, C = 1), τ2 (T = 5, C = 1), τ3 (T = 11, C = 5); prazo = período; todas liberadas em t = 0 (no slide, o tempo parte de 12).

## Figura: RM × EDF × LLF (visão geral)

![E1: linhas do tempo de RM, EDF e LLF](img/E1_escalonamento.png)

([E1_escalonamento.svg](img/E1_escalonamento.svg)) Os três painéis usam o **mesmo conjunto**. No RM (painel de cima) τ3 perde o prazo em t = 11; no EDF e no LLF todos os prazos são cumpridos.

## 1) É escalonável por prioridade dinâmica? **Sim.**

- `U = 1/3 + 1/5 + 5/11 = 0,9878 ≤ 1`.
- Para prazo = período, o **EDF** escalona **se e somente se U ≤ 1** 🧩 (Liu & Layland). Como 0,9878 ≤ 1, **é escalonável**, ao contrário do RM, onde o Teorema 1 (0,9878 > 0,780) e o Teorema 3 (mínimo 1,091 > 1) mostram que **não** é ([Compilado 15, 4.11](../Compilado/15_Escalonamento.md#c4-rma)).
- Conferi por simulação em todo o **hiperperíodo (165)**: **nenhum prazo perdido** nem no EDF nem no LLF.

## 2) Linha do tempo com EDF

**Regra:** a cada instante (liberação ou fim de job), executa a tarefa **pronta com o menor prazo absoluto**. (Prazo absoluto = instante de liberação + período.)

| t | Prontas (restante C, prazo absoluto) | Executa | Por quê |
|---|---|---|---|
| 0 | τ1 (1, 3), τ2 (1, 5), τ3 (5, 11) | **τ1** | prazo 3 é o menor |
| 1 | τ2 (1, 5), τ3 (5, 11) | **τ2** | prazo 5 < 11 |
| 2 | τ3 (5, 11) | **τ3** | só ela pronta |
| 3 | τ1 nova (1, 6), τ3 (4, 11) | **τ1** | 6 < 11 |
| 4 | τ3 (4, 11) | **τ3** | só ela |
| 5 | τ2 nova (1, 10), τ3 (3, 11) | **τ2** | 10 < 11 |
| 6 | τ1 nova (1, 9), τ3 (3, 11) | **τ1** | 9 < 11 |
| 7 | τ3 (3, 11) | **τ3** | só ela |
| 8 | τ3 (2, 11) | **τ3** | só ela |
| **9** | τ1 nova (1, **12**), τ3 (1, **11**) | **τ3** | **11 < 12: τ3 NÃO é preemptada** (no RM seria) |
| 10 | τ1 (1, 12), τ2 nova (1, 15) | **τ1** | τ3 terminou em 10; 12 < 15 |
| 11 | τ2 (1, 15), τ3 nova (5, 22) | **τ2** | 15 < 22 |

Linha do tempo (figura abaixo):

![E1: linha do tempo do EDF](img/E1_edf.png)

([E1_edf.svg](img/E1_edf.svg))

O ponto-chave está em **t = 9**: o EDF mantém τ3, que tem o prazo mais próximo, e por isso cumpre o prazo. O RM, que dá a prioridade à tarefa de menor período, preemptava τ3 e a fazia **perder** o prazo (terminaria em 12):

![E1: linha do tempo do RM, em que τ3 perde o prazo](img/E1_rm.png)

([E1_rm.svg](img/E1_rm.svg))

(Para comparar com a figura do slide, some 12 a cada instante.)

## 3) Linha do tempo com LLF

**Regra:** executa a tarefa pronta com a **menor folga (laxity)**: `L = (prazo absoluto − t) − (C restante)`. Desempate adotado: menor índice de tarefa.

| t | Folgas (L) das prontas | Executa |
|---|---|---|
| 0 | τ1: 2, τ2: 4, τ3: 6 | **τ1** |
| 1 | τ2: 3, τ3: 5 | **τ2** |
| 2 | τ3: 4 | **τ3** |
| 3 | τ1: 2, τ3: 4 | **τ1** |
| 4 | τ3: 3 | **τ3** |
| 5 | τ2: 4, **τ3: 3** | **τ3** (diferença para o EDF: no EDF seria τ2) |
| 6 | τ1: 2, τ2: 3, τ3: 3 | **τ1** |
| 7 | τ2: 2, τ3: 2 | **τ2** (empate: menor índice) |
| 8 | τ3: 1 | **τ3** |
| 9 | τ1: 2, τ3: 1 | **τ3** |
| 10 | τ1: 1, τ2: 4 | **τ1** |
| 11 | τ2: 3, τ3 nova: 6 | **τ2** |

![E1: linha do tempo do LLF](img/E1_llf.png)

([E1_llf.svg](img/E1_llf.svg))

**Conclusão:** com **EDF ou LLF** o conjunto é escalonável (τ3 termina em t = 10, ≤ 11); com **RM** não é. Os desenhos de EDF e LLF diferem em t = 5 e t = 7, mas ambos cumprem todos os prazos. **Como construir:** [guia G1](../Compilado/Revisao_e_Guia.md#g1).

---

<a id="r-e2"></a>
# E2. ThreadX: round robin, RMA e mutex (sch 15.52)

## 1) Round Robin com 4 threads independentes

**Configuração:** as quatro threads com a **mesma prioridade** e um **`time_slice` maior que zero** (em ticks). O ThreadX passa a CPU à próxima thread de mesma prioridade ao fim de cada fatia (time-slicing, tx 14.29).

```c
#define PRIO_RR   10
#define FATIA     5            /* 5 ticks por fatia (50 ms se o tick for de 10 ms) */

tx_thread_create(&t0, "T0", t0_entry, 0, pilha0, sizeof(pilha0),
                 PRIO_RR, PRIO_RR, FATIA, TX_AUTO_START);
tx_thread_create(&t1, "T1", t1_entry, 0, pilha1, sizeof(pilha1),
                 PRIO_RR, PRIO_RR, FATIA, TX_AUTO_START);
tx_thread_create(&t2, "T2", t2_entry, 0, pilha2, sizeof(pilha2),
                 PRIO_RR, PRIO_RR, FATIA, TX_AUTO_START);
tx_thread_create(&t3, "T3", t3_entry, 0, pilha3, sizeof(pilha3),
                 PRIO_RR, PRIO_RR, FATIA, TX_AUTO_START);
```

- **Mesma prioridade** nas quatro, **`time_slice > 0`** (não usar `TX_NO_TIME_SLICE`) e **`preempt_threshold = prioridade`**.
- **Alternativa cooperativa** (também chamada round robin no tx 14.29): sem fatia e **cada thread chama `tx_thread_relinquish()`** para ceder a vez.
- **Atenção:** é a configuração do **cenário a do Lab 6**. O round robin **divide** a CPU, mas **não garante prazos**.

**Diagrama** (as quatro threads só calculam; cada fatia vale 5 ticks):

![E2.1: round robin com 4 threads](img/E2_round_robin.png)

([E2_round_robin.svg](img/E2_round_robin.svg))

## 2) RMA (Rate Monotonic)

**Configuração:** prioridades **fixas por período**: **quanto menor o período, maior a prioridade**. No ThreadX o número **menor** é a prioridade **maior**, então **o menor período recebe o menor número**. Sem time-slice, **preemptivo** (limiar = prioridade).

Exemplo com períodos hipotéticos:

| Thread | Período | Prioridade no ThreadX |
|---|---|---|
| T0 | 20 ms | **1** (maior) |
| T1 | 50 ms | 2 |
| T2 | 100 ms | 3 |
| T3 | 200 ms | **4** (menor) |

```c
tx_thread_create(&t0, "T0", t0_entry, 0, pilha0, sizeof(pilha0),
                 1, 1, TX_NO_TIME_SLICE, TX_AUTO_START);     /* período 20 ms  */
tx_thread_create(&t1, "T1", t1_entry, 0, pilha1, sizeof(pilha1),
                 2, 2, TX_NO_TIME_SLICE, TX_AUTO_START);     /* período 50 ms  */
/* T2: 3, 3 ... T3: 4, 4 ... */
```

- Prioridades **distintas** e **sem time-slice**.
- O **período** das tarefas é gerado por **timers** (um `TX_TIMER` periódico libera um semáforo que a thread espera), como no Lab 6 (o professor orientou a **não** usar `tx_thread_sleep`).
- **Cuidado com a convenção:** no deck de escalonamento, "número maior = prioridade maior"; no ThreadX é o **contrário**.

**Diagrama** (exemplo com T = 4, 8, 16, 32 e C = 1, 2, 3, 4; prioridades ThreadX 1 a 4; `U = 0,8125`, escalonável; tempos de resposta máximos 1, 3, 7 e 15):

![E2.2: RMA no ThreadX](img/E2_rma.png)

([E2_rma.svg](img/E2_rma.svg))

## 3) T2 e T3 compartilham `mutex0`

- **Proteção contra inversão de prioridade:** **sim, parcial**, se o mutex for criado com **herança**: `tx_mutex_create(&mutex0, "mutex0", TX_INHERIT);`.
- **Herança de prioridade (PIP): sim.** Quando uma thread de prioridade maior bloqueia em `mutex0`, a **dona** do mutex **herda a prioridade** da que espera, até soltá-lo (tx 14.29, 14.32). Isso **limita** a inversão: uma thread **média** não consegue mais atrasar a de prioridade alta enquanto a baixa segura o mutex.
- **PCP: não.** O ThreadX **não tem protocolo de teto de prioridade** 🧩. Portanto **não evita deadlock nem bloqueio em cadeia** (isso é característica do PCP, sch 15.36).
- **Detalhes:** só **thread** pode ser dona do mutex; o mutex também precisa ser usado corretamente (`get`/`put` pela mesma thread). **Semáforo** não herda (não tem dono). Se for usado `TX_NO_INHERIT`, **não há** proteção.

**Diagrama** (T3 segura `mutex0`; T1, de prioridade intermediária, não o usa; T2 é a de prioridade alta):

![E2.3: mutex0 sem e com herança de prioridade](img/E2_mutex_heranca.png)

([E2_mutex_heranca.svg](img/E2_mutex_heranca.svg)) Sem herança, T2 espera 5 unidades (3 delas por causa de T1, a **inversão**) e termina em t = 11; com `TX_INHERIT`, T2 espera 2 e termina em t = 8.

Veja a explicação com desenhos em [Compilado 13, seção 1.8](../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c1-dead) e o [guia G3](../Compilado/Revisao_e_Guia.md#g3).

---

<a id="r-q1"></a>
# Q1. Prova 2022, Questão 1

A resolução completa, com a teoria e os erros comuns, está em [Gabarito_Prova2022_Q1.md](../Gabarito_Prova2022_Q1.md). Abaixo está a resposta **no formato de prova**.

## Decisões de projeto

| Elemento | Nome | Papel |
|---|---|---|
| ISR | `BotaoISR` | limpa o pedido no GPIO e faz `tx_event_flags_set(&evBotao, EV_BOTAO, TX_OR)` |
| Evento | `evBotao` | bit `EV_BOTAO` = "botão pressionado" |
| Thread 1 | `ModoDeOperacao` | FSM; espera o evento (**timeout de 40 min** no `get`); envia comandos às filas |
| Thread 2 | `Leds` | recebe de `filaLeds`; liga, apaga e pisca os LEDs |
| Thread 3 | `ControleDeTemperatura` | recebe de `filaTemp`; define a potência |
| Fila 1 | `filaLeds` | `ModoDeOperacao` → `Leds` (e `LEDS_TICK` do timer) |
| Fila 2 | `filaTemp` | `ModoDeOperacao` → `ControleDeTemperatura` |
| Timer | `tmrPisca` | periódico de **1 s**; a função de expiração manda `LEDS_TICK` a `filaLeds` |

- **Comandos de `filaLeds`:** `LEDS_APAGA`, `LEDS_ACENDE(led)`, `LEDS_PISCA(led)`, `LEDS_TICK`. **Comandos de `filaTemp`:** potência em %: `0`, `30`, `60`, `100`.
- **40 minutos:** o único timer já pisca o LED, então os 40 min vão no **timeout do `tx_event_flags_get`**. A cada botão a espera recomeça, que é "contados desde a última vez que o botão foi pressionado". (Alternativa aceitável: timer de 40 min em `ModoDeOperacao` e o piscar com timeout de 1 s no `receive` de `Leds`; diga qual escolheu.)
- **Prioridades** (0 = maior): `ModoDeOperacao` = 5; `Leds` e `ControleDeTemperatura` = 6.

## 1a. Diagrama UML

![Diagrama UML da Q1](../Q1_diagrama_UML.svg)

Arquivo: [Q1_diagrama_UML.svg](../Q1_diagrama_UML.svg). O diagrama tem: `«HW»` botão, `«ISR»` BotaoISR (com `«IRQ»` e `«GPIO»`), a **bandeira** `evBotao` (seta `set` da ISR e `get` da thread), **3 threads** (retângulo com barras laterais), **2 filas** (com a mensagem `«Msg»` e a multiplicidade), o **relógio** `tmrPisca` com a função de expiração `«expiration_function»`, e os `«HW»` LEDs e resistência. **A seta sai de quem executa a operação (`put`, `get`, `set`) para o objeto** (tx 14.8, 14.62). Os comandos de cada fila vão em notas.

Diagrama de estados de `ModoDeOperacao` (complemento):

```mermaid
stateDiagram-v2
    [*] --> Desligado
    Desligado --> Nivel30 : botao / ACENDE amarelo; temp=30
    Nivel30 --> Nivel60 : botao / ACENDE laranja; temp=60
    Nivel60 --> Nivel100 : botao / ACENDE vermelho; temp=100
    Nivel100 --> Desligado : botao / APAGA; temp=0
    Nivel30 --> Sleep : after 40 min / PISCA amarelo; temp=0
    Nivel60 --> Sleep : after 40 min / PISCA laranja; temp=0
    Nivel100 --> Sleep : after 40 min / PISCA vermelho; temp=0
    Sleep --> Desligado : botao / APAGA; temp=0
```

## 1b. `tx_application_define()`

```c
#include "tx_api.h"

#define EV_BOTAO   0x01UL
#define TICKS_1S   (TX_TIMER_TICKS_PER_SECOND)

typedef enum { LEDS_APAGA, LEDS_ACENDE, LEDS_PISCA, LEDS_TICK } CmdLeds;
typedef struct { ULONG cmd; ULONG led; } MsgLeds;     /* 2 palavras */
typedef struct { ULONG potencia; }        MsgTemp;    /* 1 palavra: 0, 30, 60 ou 100 (%) */

/* estruturas de controle: GLOBAIS (tx 14.35-14.36) */
TX_EVENT_FLAGS_GROUP evBotao;
TX_QUEUE   filaLeds, filaTemp;
TX_THREAD  thModo, thLeds, thTemp;
TX_TIMER   tmrPisca;

ULONG areaFilaLeds[16];                               /* 64 bytes = 8 msgs de 2 palavras */
ULONG areaFilaTemp[4];                                /* 16 bytes = 4 msgs de 1 palavra  */
ULONG pilhaModo[256], pilhaLeds[256], pilhaTemp[256]; /* 1024 bytes cada */

void ModoMain(ULONG entrada);   void LedsMain(ULONG entrada);
void TempMain(ULONG entrada);   void TimerPiscaExpira(ULONG entrada);

void tx_application_define(void *first_unused_memory)
{
    UINT err;

    err = tx_event_flags_create(&evBotao, "evBotao");
    if (err != TX_SUCCESS) { /* tratar erro (tx 14.43); nas demais chamadas é igual */ }

    /* filas: message_size em PALAVRAS, queue_size em BYTES (tx 14.61) */
    tx_queue_create(&filaLeds, "filaLeds", 2, areaFilaLeds, sizeof(areaFilaLeds));
    tx_queue_create(&filaTemp, "filaTemp", 1, areaFilaTemp, sizeof(areaFilaTemp));

    /* timer periódico de 1 s, criado desativado (tx 14.50-14.53) */
    tx_timer_create(&tmrPisca, "tmrPisca", TimerPiscaExpira, 0,
                    TICKS_1S, TICKS_1S, TX_NO_ACTIVATE);

    /* threads (tx 14.28; prioridade 0 = maior) */
    tx_thread_create(&thModo, "ModoDeOperacao", ModoMain, 0,
                     pilhaModo, sizeof(pilhaModo), 5, 5, TX_NO_TIME_SLICE, TX_AUTO_START);
    tx_thread_create(&thLeds, "Leds", LedsMain, 0,
                     pilhaLeds, sizeof(pilhaLeds), 6, 6, TX_NO_TIME_SLICE, TX_AUTO_START);
    tx_thread_create(&thTemp, "ControleDeTemperatura", TempMain, 0,
                     pilhaTemp, sizeof(pilhaTemp), 6, 6, TX_NO_TIME_SLICE, TX_AUTO_START);
}
```

**Pontos que rendem nota:** assinatura exata; estruturas de controle **globais**; fila com `message_size` em **palavras** e `queue_size` em **bytes** (capacidade = bytes ÷ (palavras × 4): 8 e 4); timer **periódico** e `TX_NO_ACTIVATE`; `tx_thread_create` com os 10 parâmetros na ordem (pilha em **bytes**, prioridade **0 = maior**); checagem de `TX_SUCCESS`. Veja também [Compilado 14, seção 3.5](../Compilado/14_RTOS_e_ThreadX.md#c3-appdef).

## 1c. `LedsMain`

```c
/* função de expiração: roda no contexto da System Timer (tx 14.52). Só sinaliza: TX_NO_WAIT. */
void TimerPiscaExpira(ULONG entrada)
{
    MsgLeds m = { LEDS_TICK, 0 };
    tx_queue_send(&filaLeds, &m, TX_NO_WAIT);
}

static void apagaTodos(void)
{
    led(OFF, AMARELO);  led(OFF, LARANJA);  led(OFF, VERMELHO);
}

void LedsMain(ULONG entrada)                        /* ULONG: compatível com tx_thread_create */
{
    MsgLeds m;
    UINT    status;
    LedId   piscando = AMARELO;
    int     aceso = 0;

    while (1) {
        status = tx_queue_receive(&filaLeds, &m, TX_WAIT_FOREVER);   /* suspensa até chegar msg */
        if (status != TX_SUCCESS) continue;                          /* tx 14.43 */

        switch (m.cmd) {
        case LEDS_APAGA:
            tx_timer_deactivate(&tmrPisca);
            apagaTodos();
            break;
        case LEDS_ACENDE:
            tx_timer_deactivate(&tmrPisca);
            apagaTodos();
            led(ON, (LedId)m.led);
            break;
        case LEDS_PISCA:
            apagaTodos();
            piscando = (LedId)m.led;
            aceso = 1;                               /* começa 1 s aceso */
            led(ON, piscando);
            tx_timer_activate(&tmrPisca);            /* 1ª expiração em 1 s */
            break;
        case LEDS_TICK:
            aceso = !aceso;
            led(aceso ? ON : OFF, piscando);
            break;
        }
    }
}
```

**Pontos que rendem nota:** parâmetro `ULONG` e retorno `void`; laço infinito bloqueando em `tx_queue_receive(..., TX_WAIT_FOREVER)`; **cada comando** tratado; `activate`/`deactivate` do timer; **só uma thread** mexe nos LEDs; 0,5 Hz = **1 s aceso + 1 s apagado**. **Erros que custam pontos:** `TX_WAIT_FOREVER` na função de expiração, mexer nos LEDs dentro dela, esquecer o laço infinito, piscar a 1 Hz.

## Complemento: ISR e as outras threads

```c
void BotaoISR(void)
{
    gpio_botao_limpa_interrupcao();                   /* 1º: baixa o pedido no periférico */
    tx_event_flags_set(&evBotao, EV_BOTAO, TX_OR);    /* 2º: sinaliza; ISR curta */
}

enum { DESLIGADO, NIVEL30, NIVEL60, NIVEL100, SLEEP };
#define TEMPO_40MIN  (40UL * 60UL * TX_TIMER_TICKS_PER_SECOND)

void ModoMain(ULONG entrada)
{
    MsgLeds m;  MsgTemp t;  ULONG atuais;  UINT status;
    int estado = DESLIGADO, ultimo = DESLIGADO;
    ULONG espera = TX_WAIT_FOREVER;

    while (1) {
        status = tx_event_flags_get(&evBotao, EV_BOTAO, TX_OR_CLEAR, &atuais, espera);

        if (status == TX_SUCCESS) {                      /* botão pressionado */
            if (estado == NIVEL100 || estado == SLEEP) estado = DESLIGADO;
            else                                       estado++;
        } else {                                         /* timeout: 40 min sem botão */
            ultimo = estado;  estado = SLEEP;
        }

        switch (estado) {
        case DESLIGADO: m.cmd = LEDS_APAGA;  m.led = 0;        t.potencia = 0;   break;
        case NIVEL30:   m.cmd = LEDS_ACENDE; m.led = AMARELO;  t.potencia = 30;  break;
        case NIVEL60:   m.cmd = LEDS_ACENDE; m.led = LARANJA;  t.potencia = 60;  break;
        case NIVEL100:  m.cmd = LEDS_ACENDE; m.led = VERMELHO; t.potencia = 100; break;
        case SLEEP:     m.cmd = LEDS_PISCA;
                        m.led = (ultimo == NIVEL30) ? AMARELO :
                                (ultimo == NIVEL60) ? LARANJA : VERMELHO;
                        t.potencia = 0;                                          break;
        }
        tx_queue_send(&filaLeds, &m, TX_WAIT_FOREVER);
        tx_queue_send(&filaTemp, &t, TX_WAIT_FOREVER);

        espera = (estado == DESLIGADO || estado == SLEEP) ? TX_WAIT_FOREVER : TEMPO_40MIN;
    }
}

void TempMain(ULONG entrada)
{
    MsgTemp t;  UINT status;
    while (1) {
        status = tx_queue_receive(&filaTemp, &t, TX_WAIT_FOREVER);
        if (status != TX_SUCCESS) break;
        resistencia_define_potencia(t.potencia);
    }
}
```

Como o `get` com timeout funciona: [Compilado 14](../Compilado/14_RTOS_e_ThreadX.md#c3-comp) e [Gabarito Q1, seção A6](../Gabarito_Prova2022_Q1.md#a6).

---

<a id="r-p"></a>
# P1 a P8. Perguntas dos slides

<a id="r-p1"></a>
## P1 (conc 13.2). A empresa de uma pessoa só

**Sim, seria muito complexo.** Um único roteiro que intercala todas as tarefas da pessoa fica cheio de atividades misturadas, difícil de especificar e de manter (conc 13.2-13.4). A saída é **dividir em tarefas**, cada uma responsável por **uma** atividade, que **cooperam**.

<a id="r-p2"></a>
## P2 (conc 13.3). O sistema com seriais, USB e tela

**Sim, muito difícil.** As atividades têm **ritmos muito diferentes** (um caractere a cada 87 µs, USB a cada 125 µs, A3 a cada 500 µs, A1 a cada 2 ms, A2 a cada 7 ms, A4 a cada 100 ms), e os instantes em que elas coincidem **variam** (muitos intercalamentos possíveis). Um programa sequencial teria de prever todos. A solução é **uma tarefa por atividade**, e um **RTOS** que gerencia o compartilhamento do processador (conc 13.4-13.6).

<a id="r-p3"></a>
## P3 (conc 13.5). Várias tarefas em um processador

Resposta do próprio slide: **cada tarefa executa em um "processador virtual"**. O desempenho combinado de todos os processadores virtuais é aproximadamente o do processador real, porque eles **compartilham os recursos físicos**: processador, memória e periféricos (conc 13.5-13.6). Quem gerencia o compartilhamento é o **RTOS**.

<a id="r-p4"></a>
## P4 (conc 13.11). Como as threads dividem o processador

Resposta do próprio slide: o **RTOS** gerencia os recursos físicos, e a **troca de contexto** salva o estado do processador de uma thread e restaura o de outra:
1. a tarefa A está executando;
2. **todos os registradores da CPU são salvos na pilha de A**;
3. o RTOS executa e **escolhe outra tarefa (B)**, conforme a **política de escalonamento**;
4. o estado de B é **restaurado da pilha de B** para os registradores, e a execução prossegue no código e na pilha de B.

No Cortex-M com ThreadX, quem faz isso é a exceção **PendSV** (tx 14.63).

<a id="r-p5"></a>
## P5 (excl 13.19). O que é um recurso compartilhado

É um **dado, dispositivo ou região de memória usada por mais de uma tarefa** (excl 13.20-13.23). Em geral tem **restrições ao acesso concorrente**: por isso exige **exclusão mútua**, ou seja, só **uma tarefa por vez** o usa, e a outra **espera**. O trecho de código que o acessa é a **seção crítica**. Exemplos: uma lista encadeada acessada por duas tarefas, um contador (`LDR/ADD/STR` pode perder uma atualização, excl 13.24), um periférico como a UART. No Cortex-M, **`.data`, `.bss`, heap e periféricos** são compartilhados; **pilha e registradores** são exclusivos de cada thread ([Compilado 13, seção 1.1](../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c1-mem)).

<a id="r-p6"></a>
## P6 (tx 14.39). Onde alocar as estruturas de controle

Resposta do próprio slide, em três casos:

| Onde | Quando usar |
|---|---|
| **RAM global (`.bss`)** | elementos (threads, filas, event flags...) cuja vida é **todo o tempo de execução** (do power-on ao power-off): **o caso normal** |
| **Heap** | igual, **desde que `malloc/new` execute antes de `tx_kernel_enter()`** |
| **Regiões alocadas por um `byte_pool`** | se a alocação ocorre **depois de `tx_kernel_enter()`** ou se aloca e libera durante a execução |

**Nunca** como variável local (some quando a função retorna) nem como ponteiro não inicializado (tx 14.35-14.36).

<a id="r-p7"></a>
## P7 (sch 15.38). Escalonabilidade avançada

**(a) Com bloqueio:** soma-se o **tempo de bloqueio B_i** (tempo que a tarefa espera uma de **menor prioridade** por um recurso) à análise: o **Teorema 4** (suficiente, RM + PCP) e o teorema **exato com bloqueio** (sch 15.39-15.42), que acrescenta `B_i / (l·T_k)` à soma de cada instante de teste. Exemplo do slide: τ1, τ2, τ3 com B = (20, 30, 0) ms; mínimos 0,58, 0,9733 e 0,98 → escalonável ([Compilado 15, 4.13](../Compilado/15_Escalonamento.md#c4-bloq)).

**(b) Não periódicas** (sch 15.43-15.49): **periódica** usa o **período**; **esporádica** usa o **intervalo mínimo entre jobs**; **aperiódica** usa um **servidor aperiódico** (polling, deferrable, sporadic; total bandwidth, constant bandwidth). Sempre o **pior caso** ([Compilado 15, 4.14](../Compilado/15_Escalonamento.md#c4-nper)).

<a id="r-p8"></a>
## P8 (sch 15.50). Interrupções na análise

Resposta do próprio slide: **como uma tarefa** (periódica, esporádica ou aperiódica), com **C_i = tempo de execução da ISR, incluindo salvar e restaurar o contexto**, e **T_i = período ou intervalo mínimo entre chegadas**. Para a ISR não pesar na análise, ela deve ser **mínima** (salvar o dado volátil e sinalizar), e o processamento vai para uma **IST** (Interrupt Service Thread), em Thread mode, com prioridade adequada, que **entra** na análise de escalonabilidade (sch 15.10-15.11, 15.51; [Compilado 15, 4.5](../Compilado/15_Escalonamento.md#c4-isr)).
