# Compilado P2: Aula 14 (RTOS e ThreadX)

Voltar ao [índice do compilado](README.md). Arquivos: [13](13_Concorrencia_e_Exclusao_Mutua.md) · [14](14_RTOS_e_ThreadX.md) · [15](15_Escalonamento.md) · [Revisão e guia](Revisao_e_Guia.md) · [API do ThreadX](Referencia_API_ThreadX.md)

---

<a id="c3"></a>
## 3. RTOS e ThreadX (tx 14.2-14.67)

([Resumo P2 §6-9](../Resumo_P2.md#s6) e [Gabarito Q1, Parte A](../Gabarito_Prova2022_Q1.md#a1))

### 3.1 RTOS (tx 14.2-14.8)

Camada entre hardware e aplicação, dá a cada thread a **ilusão** de processador e pilha próprios e oferece **temporização, comunicação, sincronização e gerenciamento** de threads (tx 14.2). Em segundos parece paralelo; em milissegundos o RTOS **alterna** a CPU (tx 14.3-14.4). Estados (tx 14.5): **Ready, Running, Waiting**. CMSIS-RTOS é a API padrão (tx 14.6-14.7). O slide **tx 14.8** mostra um diagrama UML de aplicação (joystick) com os símbolos do RTOS.

### 3.2 ThreadX (tx 14.15-14.28)

- Express Logic (1997), Microsoft (2019), Azure RTOS (tx 14.16). Serviços: threads, filas, semáforos, mutexes, event flags, timers, pools (tx 14.17). Troca de contexto ~0,4 µs a 200 MHz (tx 14.19).
- Tipos (tx 14.20): `UINT`, `ULONG` (32 bits), `CHAR`, `VOID`... em `tx_api.h`, `tx_port.h`, `tx_user.h`.
- **Aplicação mínima (tx 14.23):** `#include "tx_api.h"`; `main` chama **`tx_kernel_enter()`**; **`tx_application_define()`** cria os recursos; linkar com `tx.lib`.
- **Estados da thread (tx 14.28):** **Ready**, **Executing**, **Suspended**, **Completed** (retornou da função de entrada), **Terminated**.

```c
UINT tx_thread_create(TX_THREAD *thread_ptr, CHAR *name_ptr, VOID (*entry_function)(ULONG),
                      ULONG entry_input, VOID *stack_start, ULONG stack_size,
                      UINT priority, UINT preempt_threshold, ULONG time_slice, UINT auto_start);
```

**Prioridade (tx 14.29):** **0 = maior**; mesma prioridade = **FIFO**; **round-robin cooperativo** (`tx_thread_relinquish`); **time-slicing**; **herança de prioridade** nos mutexes; 🧩 *preempt threshold* = limiar abaixo do qual só threads de prioridade **melhor** (número menor) preemptam.

**Execução (tx 14.63):** threads em Thread mode; o ThreadX em Handler mode; usa **SVC** (síncrona) e **PendSV** (troca de contexto).

**Inicialização (tx 14.64-14.67):** reset → startup (`.data`, `.bss`) → `main` → `tx_kernel_enter` → **`tx_application_define`** → laço do escalonador.

<a id="c3-comp"></a>
### 3.3 Componentes (tx 14.31, 14.41-14.62)

**Símbolos UML (tx 14.31, 14.41):** thread = retângulo com **barras laterais** e `«thread»`; **memory block** `«memory block»`; **semáforo contador** (círculo vermelho); **mutex** (cadeado); **fila** (retângulo com divisórias); **event flag** (bandeira); **timer** (relógio). Mais `«HW»`, `«ISR»`, `«IRQ»`, `«GPIO»`, setas `put/get/set/wake/call/irq` (tx 14.8, 14.52, 14.62).

| Componente | Estrutura | Create |
|---|---|---|
| Thread | `TX_THREAD` | `tx_thread_create` |
| Fila | `TX_QUEUE` | `tx_queue_create` |
| Event flags | `TX_EVENT_FLAGS_GROUP` | `tx_event_flags_create` |
| Timer | `TX_TIMER` | `tx_timer_create` |
| Semáforo | `TX_SEMAPHORE` | `tx_semaphore_create` |
| Mutex | `TX_MUTEX` | `tx_mutex_create` |
| Block / byte pool | `TX_BLOCK_POOL` / `TX_BYTE_POOL` | `tx_block_pool_create` / `tx_byte_pool_create` |

**Uso dos serviços (tx 14.34-14.44).** Estruturas de controle **alocadas por você, globais** (não locais, não ponteiro solto, tx 14.35-14.36); ciclo: alocar → `create` → usar → `delete` (tx 14.40); **verificar o retorno** (`TX_SUCCESS` = 0, tx 14.43). Espera: `TX_NO_WAIT`, `TX_WAIT_FOREVER` ou **ticks**.

**Semáforo × mutex (tx 14.32, 14.54-14.55).** Semáforo: **sem dono**, sincronização. Mutex: **dono**, exclusão mútua, só a thread dona faz `put`, **`TX_INHERIT`** habilita **herança de prioridade**; não pode ser usado por ISR/timer.

**Timer (tx 14.50-14.53).** One-shot (`reschedule_ticks = 0`) ou periódico; `auto_activate`; a **função de expiração** roda na thread **System Timer** e **não pode bloquear**; `tx_timer_activate/deactivate/change`. Fluxo: SysTick → ISR incrementa `_tx_timer_system_clock` e acorda a System Timer → ela chama a função (tx 14.52).

**Event flags (tx 14.56-14.58).** Grupo de **32 flags**. `set(flags, TX_OR|TX_AND)`, `get(flags, TX_OR|TX_OR_CLEAR|TX_AND|TX_AND_CLEAR, &atuais, espera)`. Exemplo do slide: `0x01` e `0x10` → grupo `0x11`; a thread que esperava `get(0x11, TX_AND_CLEAR)` acorda e limpa.

**Filas (tx 14.59-14.62).** `tx_queue_create(q, nome, message_size /*palavras 1-16*/, area, queue_size /*bytes*/)`. **Capacidade = queue_size ÷ (message_size × 4)** (20 bytes, 1 palavra → 5, tx 14.61). `send` copia e bloqueia **se cheia**; `receive` copia e bloqueia **se vazia**; **duas cópias** por mensagem (tx 14.60).

**Memória (tx 14.33).** **Byte pool** (tamanho variável, pode fragmentar) × **block pool** (blocos fixos, sem fragmentação, tempo previsível).

### 3.4 ISR e thread

A ISR é **curta** (limpa o pedido no periférico e **sinaliza**); o trabalho fica em uma **thread** (padrão ISR → thread). Ver também o conceito de **IST** em [4.5](15_Escalonamento.md#c4-isr) (sch 15.11, 15.51).

<a id="c3-appdef"></a>
### 3.5 O que deve estar no `tx_application_define()` (tx 14.23, 14.34-14.44, 14.64-14.67)

> Assinaturas, parâmetros e retornos de cada `create`: [Referencia_API_ThreadX.md](Referencia_API_ThreadX.md).

**Papel.** É chamada **uma única vez**, de dentro de `tx_kernel_enter()`, **antes** de o escalonador começar (tx 14.64-14.67). É onde se **criam todos os componentes** do ThreadX que a aplicação usa: **threads, filas, grupos de event flags, mutexes, semáforos, timers e memory pools** (tx 14.23, passo 3). **Nada da aplicação executa ainda**: as threads só começam a rodar depois que ela retorna.

**Assinatura:** `void tx_application_define(void *first_unused_memory)`. O ponteiro aponta o início da RAM livre que o ThreadX entrega (tx 14.23 o usa como pilha da thread).

#### O que colocar (checklist)

1. **Declarar as estruturas de controle fora da função, como variáveis globais** (`TX_THREAD`, `TX_QUEUE`, `TX_MUTEX`...), nunca locais nem ponteiros soltos (tx 14.35-14.36, 14.39-14.40).
2. **Reservar a memória adicional**: pilhas das threads e áreas das filas, em **arrays globais** (ou em um *byte pool*, tx 14.33).
3. **Criar cada componente com o seu `create`**, nesta ordem 🧩 (a ordem é boa prática, não obrigação):
   1. *memory pools* (se forem usados para pilhas e filas);
   2. objetos de **sincronização**: event flags, semáforos, mutexes;
   3. **filas**;
   4. **timers**;
   5. **threads** por último.
4. **Passar os parâmetros nas unidades certas** (tabela abaixo) e **verificar o retorno** de cada `create` (`TX_SUCCESS` = 0, tx 14.43). Na prova, basta mostrar a checagem em um deles e dizer que os demais seguem o padrão.
5. 🧩 Se uma **ISR** usa algum desses objetos (por exemplo, o `set` de um event flag), **habilite a interrupção do periférico no fim**, depois de tudo criado.

#### Cada componente: o `create` e o que não esquecer

| Componente (símbolo UML) | Chamada | Atenção |
|---|---|---|
| **Thread** (retângulo com barras laterais) | `tx_thread_create(&t, "nome", entrada, entrada_input, pilha, TAM_BYTES, prio, limiar, time_slice, auto_start)` | pilha em **bytes**; **0 = maior prioridade**; limiar = prioridade (sem efeito); `TX_NO_TIME_SLICE`; `TX_AUTO_START` (tx 14.28) |
| **Fila** (retângulo com divisórias) | `tx_queue_create(&q, "nome", msg_em_PALAVRAS, area, area_em_BYTES)` | capacidade = bytes ÷ (palavras × 4) (tx 14.61) |
| **Event flags** (bandeira) | `tx_event_flags_create(&g, "nome")` | grupo de 32 flags, nasce em 0 (tx 14.56-14.58) |
| **Mutex** (cadeado) | `tx_mutex_create(&m, "nome", TX_INHERIT)` | `TX_INHERIT` liga a herança de prioridade (tx 14.54-14.55) |
| **Semáforo** (círculo vermelho) | `tx_semaphore_create(&s, "nome", contagem_inicial)` 🧩 | o 3º parâmetro é o **valor inicial** do contador |
| **Timer** (relógio) | `tx_timer_create(&tm, "nome", funcao_expiracao, input, ticks_iniciais, ticks_reativacao, TX_AUTO_ACTIVATE ou TX_NO_ACTIVATE)` | `ticks_reativacao > 0` = **periódico**, `0` = one-shot (tx 14.50-14.53) |
| **Byte pool** (`«memory block»`) | `tx_byte_pool_create(&p, "nome", area, TAM_BYTES)` 🧩 | depois se reserva com `tx_byte_allocate(&p, &ptr, tam, TX_NO_WAIT)` |
| **Block pool** (`«memory block»`) | `tx_block_pool_create(&p, "nome", tam_bloco, area, TAM_BYTES)` 🧩 | blocos de tamanho fixo, sem fragmentação |

#### Como saber o que criar numa questão

Leia o **diagrama UML** (ou o enunciado) e **conte os símbolos**: **cada símbolo vira um `create`**, e o número de chamadas deve ser igual ao do diagrama. Exemplo (Q1 de 2022: 1 evento, 2 filas, 1 timer, 3 threads): 7 `create`, mais as 3 funções de entrada das threads e a função de expiração do timer.

#### O que NÃO colocar

- **Chamadas que bloqueiam** (`TX_WAIT_FOREVER`, `tx_thread_sleep`, `tx_mutex_get` com espera): a função roda na inicialização, **sem thread** para suspender. Use só `TX_NO_WAIT` 🧩.
- **Laços longos ou trabalho da aplicação**: isso vai nas **threads**.
- **Inicialização de clock e periféricos que não envolvem o ThreadX**: vai na `main`, **antes** de `tx_kernel_enter()` (tx 14.23, passo 2).
- **Estruturas de controle locais** ou ponteiros não inicializados (tx 14.35).
- Chamar `tx_application_define` na mão: quem a chama é o `tx_kernel_enter()`.

#### Modelo para a prova

```c
#include "tx_api.h"                                  /* tx 14.23, passo 1 */

/* 1) estruturas de controle: GLOBAIS */
TX_THREAD            th1, th2;
TX_QUEUE             fila;
TX_EVENT_FLAGS_GROUP evento;
TX_MUTEX             mtx;
TX_TIMER             tmr;

/* 2) memória adicional: globais */
ULONG area_fila[16];                                 /* 64 bytes = 8 mensagens de 2 palavras */
ULONG pilha1[256], pilha2[256];                      /* 1024 bytes cada */

void th1_main(ULONG in);  void th2_main(ULONG in);  void tmr_expira(ULONG in);

void tx_application_define(void *first_unused_memory)
{
    UINT err;

    /* 3) criar: sincronização, filas, timers e, por último, threads */
    err = tx_event_flags_create(&evento, "evento");
    if (err != TX_SUCCESS) { /* tratar erro (tx 14.43); os demais seguem o mesmo padrão */ }

    tx_mutex_create(&mtx, "mtx", TX_INHERIT);

    tx_queue_create(&fila, "fila", 2, area_fila, sizeof(area_fila));    /* msg em PALAVRAS, área em BYTES */

    tx_timer_create(&tmr, "tmr", tmr_expira, 0, 100, 100, TX_NO_ACTIVATE);   /* periódico, criado desativado */

    tx_thread_create(&th1, "th1", th1_main, 0, pilha1, sizeof(pilha1),
                     5, 5, TX_NO_TIME_SLICE, TX_AUTO_START);
    tx_thread_create(&th2, "th2", th2_main, 0, pilha2, sizeof(pilha2),
                     6, 6, TX_NO_TIME_SLICE, TX_AUTO_START);
}

int main(void)                                       /* tx 14.23, passo 2 */
{
    /* clock, GPIO, periféricos que NÃO envolvem o ThreadX */
    tx_kernel_enter();                               /* não retorna */
}
```

**Variante com `first_unused_memory` (como no slide tx 14.23):** a pilha da thread pode ser o próprio ponteiro recebido (`tx_thread_create(&t, "t", entrada, 0x1234, first_unused_memory, 1024, 3, 3, TX_NO_TIME_SLICE, TX_AUTO_START);`). Isso serve para **uma** thread; com várias, use **arrays globais** (como acima) ou um **byte pool**, senão as pilhas se sobrepõem.

A resolução completa de um caso real (almofada aquecida, 1 evento + 2 filas + 1 timer + 3 threads) está em [Gabarito Q1, seção 1b](../Gabarito_Prova2022_Q1.md#q1b).
