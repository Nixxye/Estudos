# Referência das funções do ThreadX (para consulta na prova)

Resumo em português das funções que a P2 usa, no formato da documentação do ThreadX: **assinatura, parâmetros, retornos, de onde pode ser chamada** e um exemplo curto. Complementa o [Compilado](README.md) (aula 14: [14_RTOS_e_ThreadX.md](14_RTOS_e_ThreadX.md)) e o `tx_api.h` que o professor fornece.

> **Aviso.** O professor dará a **documentação oficial** na prova: ela vale mais que este arquivo. Aqui estão os pontos que o curso cobra. Valores numéricos de constantes e retornos são os do ThreadX padrão 🧩 (confira no `tx_api.h` e no manual fornecido), e as colunas "pode ser chamada de" são do manual oficial como as conheço: **confira** onde houver dúvida. Os slides (tx 14.N) são citados onde tratam do assunto.

## Índice

1. [Constantes e códigos](#r1)
2. [Kernel e inicialização](#r2)
3. [Threads](#r3)
4. [Filas de mensagens](#r4)
5. [Event flags](#r5)
6. [Mutex](#r6)
7. [Semáforo](#r7)
8. [Timers e relógio do sistema](#r8)
9. [Memória: byte pool e block pool](#r9)
10. [Controle de interrupções](#r10)
11. [Mapa "quero fazer X"](#r11)
12. [Armadilhas](#r12)

**Abreviações de "pode ser chamada de":** **Init** = inicialização (`tx_application_define`), **Thread**, **Timer** (função de expiração), **ISR**.

---

<a id="r1"></a>
## 1. Constantes e códigos

### 1.1 Opções de espera (`wait_option`)

Usada em `get`, `send`, `receive`, `allocate` (tx 14.43).

| Valor | Significado |
|---|---|
| `TX_NO_WAIT` (0x00000000) | **não espera**: se não puder, retorna na hora com erro |
| `TX_WAIT_FOREVER` (0xFFFFFFFF) | espera **para sempre** (a thread fica *Suspended*) |
| `1` a `0xFFFFFFFE` | espera **no máximo esse nº de ticks** (timeout) |

**Fora de thread** (Init, Timer, ISR) só se pode usar `TX_NO_WAIT` 🧩.

### 1.2 Outras constantes

| Constante | Valor | Usada em |
|---|---|---|
| `TX_AUTO_START` / `TX_DONT_START` | 1 / 0 | `tx_thread_create` |
| `TX_NO_TIME_SLICE` | 0 | `tx_thread_create` |
| `TX_AUTO_ACTIVATE` / `TX_NO_ACTIVATE` | 1 / 0 | `tx_timer_create` |
| `TX_INHERIT` / `TX_NO_INHERIT` | 1 / 0 | `tx_mutex_create` |
| `TX_OR` | 0 | event flags: `set` (liga bits) e `get` (qualquer flag) |
| `TX_OR_CLEAR` | 1 | `get`: qualquer flag **e limpa** |
| `TX_AND` | 2 | `set`: AND com o grupo; `get`: **todas** as flags |
| `TX_AND_CLEAR` | 3 | `get`: todas **e limpa** |
| `TX_TIMER_TICKS_PER_SECOND` | (ex.: 100) | ticks por segundo (`tx_user.h`) |

### 1.3 Tipos

`UINT`, `ULONG` (32 bits), `CHAR`, `VOID`, e as estruturas de controle `TX_THREAD`, `TX_QUEUE`, `TX_EVENT_FLAGS_GROUP`, `TX_MUTEX`, `TX_SEMAPHORE`, `TX_TIMER`, `TX_BYTE_POOL`, `TX_BLOCK_POOL` (tx 14.20-14.22). **Todas globais** (tx 14.35-14.36).

### 1.4 Códigos de retorno (todo serviço retorna `UINT`; 0 = sucesso)

| Código | Valor | Quando |
|---|---|---|
| `TX_SUCCESS` | 0x00 | deu certo |
| `TX_DELETED` | 0x01 | o objeto foi apagado enquanto se esperava |
| `TX_POOL_ERROR` | 0x02 | ponteiro de pool inválido |
| `TX_PTR_ERROR` | 0x03 | ponteiro inválido |
| `TX_WAIT_ERROR` | 0x04 | espera não permitida nesse contexto (ex.: ISR com espera) |
| `TX_SIZE_ERROR` | 0x05 | tamanho inválido (pilha, área, mensagem) |
| `TX_GROUP_ERROR` | 0x06 | grupo de event flags inválido |
| `TX_NO_EVENTS` | 0x07 | event flags: **timeout**/flags não presentes |
| `TX_OPTION_ERROR` | 0x08 | opção inválida |
| `TX_QUEUE_ERROR` | 0x09 | fila inválida |
| `TX_QUEUE_EMPTY` | 0x0A | `receive` sem espera numa fila vazia |
| `TX_QUEUE_FULL` | 0x0B | `send` sem espera numa fila cheia |
| `TX_SEMAPHORE_ERROR` | 0x0C | semáforo inválido |
| `TX_NO_INSTANCE` | 0x0D | semáforo: contador em 0 e sem espera |
| `TX_THREAD_ERROR` | 0x0E | thread inválida |
| `TX_PRIORITY_ERROR` | 0x0F | prioridade inválida |
| `TX_NO_MEMORY` | 0x10 | sem memória no pool |
| `TX_START_ERROR` | 0x10 | opção de início inválida |
| `TX_DELETE_ERROR` | 0x11 | apagar thread que não está terminada |
| `TX_RESUME_ERROR` | 0x12 | retomar thread que não estava suspensa |
| `TX_CALLER_ERROR` | 0x13 | **chamada de contexto inválido** (ex.: mutex em ISR) |
| `TX_SUSPEND_ERROR` | 0x14 | suspender thread inválida |
| `TX_TIMER_ERROR` | 0x15 | timer inválido |
| `TX_TICK_ERROR` | 0x16 | `initial_ticks` inválido (ex.: 0) |
| `TX_ACTIVATE_ERROR` | 0x17 | ativar timer já ativo |
| `TX_THRESH_ERROR` | 0x18 | limiar de preempção inválido |
| `TX_WAIT_ABORTED` | 0x1A | espera abortada por `tx_thread_wait_abort` |
| `TX_MUTEX_ERROR` | 0x1C | mutex inválido |
| `TX_NOT_AVAILABLE` | 0x1D | mutex ocupado e sem espera (ou timeout) |
| `TX_NOT_OWNED` | 0x1E | `put` de um mutex que a thread não possui |
| `TX_INHERIT_ERROR` | 0x1F | opção de herança inválida |

Os mais cobrados em prova: **`TX_SUCCESS`, `TX_NO_EVENTS`, `TX_QUEUE_EMPTY`/`TX_QUEUE_FULL`, `TX_NO_INSTANCE`, `TX_NOT_AVAILABLE`, `TX_WAIT_ERROR`, `TX_CALLER_ERROR`**. Boa prática (tx 14.43): **verificar o retorno** de cada chamada.

---

<a id="r2"></a>
## 2. Kernel e inicialização (tx 14.23, 14.64-14.67)

```c
VOID tx_kernel_enter(VOID);
```
Entra no ThreadX: inicializa o kernel, chama `tx_application_define` e **inicia o escalonador**. **Não retorna.** Chamada da `main`, **depois** das inicializações que não envolvem o ThreadX.

```c
VOID tx_application_define(VOID *first_unused_memory);
```
**Escrita por você** (o kernel a chama dentro de `tx_kernel_enter`). Cria os componentes. `first_unused_memory` = início da RAM livre. Veja o que colocar em [3.5 do compilado](14_RTOS_e_ThreadX.md#c3-appdef).

```c
int main(void) { /* clock, GPIO... */ tx_kernel_enter(); }
```

---

<a id="r3"></a>
## 3. Threads (tx 14.28-14.29)

### `tx_thread_create`

```c
UINT tx_thread_create(TX_THREAD *thread_ptr, CHAR *name_ptr,
                      VOID (*entry_function)(ULONG), ULONG entry_input,
                      VOID *stack_start, ULONG stack_size,
                      UINT priority, UINT preempt_threshold,
                      ULONG time_slice, UINT auto_start);
```
Cria uma thread.

| Parâmetro | Significado |
|---|---|
| `thread_ptr` | estrutura de controle `TX_THREAD`, **global** |
| `name_ptr` | nome ASCII (só rótulo; o ponteiro precisa continuar válido) |
| `entry_function` | função `VOID f(ULONG)`: o "main" da thread (um laço infinito) |
| `entry_input` | valor passado a `entry_function` (use-o para diferenciar threads que partilham código) |
| `stack_start`, `stack_size` | pilha da thread e seu tamanho em **BYTES** |
| `priority` | **0 = maior prioridade**, até `TX_MAX_PRIORITIES − 1` |
| `preempt_threshold` | só threads de prioridade **melhor (número menor)** que o limiar a preemptam; **= `priority`** significa sem efeito. Deve ser ≤ `priority` (numericamente) |
| `time_slice` | fatia em **ticks** entre threads de **mesma prioridade**; `TX_NO_TIME_SLICE` = sem fatia |
| `auto_start` | `TX_AUTO_START` (já fica *Ready*) ou `TX_DONT_START` (fica *Suspended* até `tx_thread_resume`) |

**Retornos:** `TX_SUCCESS`, `TX_THREAD_ERROR`, `TX_PTR_ERROR`, `TX_SIZE_ERROR` (pilha pequena), `TX_PRIORITY_ERROR`, `TX_THRESH_ERROR`, `TX_START_ERROR`, `TX_CALLER_ERROR`.
**Pode ser chamada de:** Init, Thread.

```c
TX_THREAD th;  ULONG pilha[256];                        /* GLOBAIS; 256 ULONG = 1024 bytes */
tx_thread_create(&th, "th", th_main, 0, pilha, sizeof(pilha),
                 5, 5, TX_NO_TIME_SLICE, TX_AUTO_START);
```

### Demais serviços de thread

| Função | O que faz | Pode ser chamada de |
|---|---|---|
| `UINT tx_thread_sleep(ULONG timer_ticks);` | **suspende a thread atual** por `timer_ticks` ticks (retorna `TX_SUCCESS`; `TX_CALLER_ERROR` se não for thread) | Thread |
| `VOID tx_thread_relinquish(VOID);` | **cede a CPU** às threads **prontas de mesma prioridade** (round-robin cooperativo) | Thread |
| `UINT tx_thread_suspend(TX_THREAD *t);` | suspende a thread `t` | Thread, Timer |
| `UINT tx_thread_resume(TX_THREAD *t);` | torna *Ready* uma thread suspensa (`TX_RESUME_ERROR` se não estava) | Init, Thread, Timer, ISR |
| `UINT tx_thread_terminate(TX_THREAD *t);` | termina a thread (estado *Terminated*) | Thread, Timer |
| `UINT tx_thread_delete(TX_THREAD *t);` | apaga a thread (precisa estar *Completed* ou *Terminated*) | Thread, Timer |
| `UINT tx_thread_priority_change(TX_THREAD *t, UINT nova, UINT *antiga);` | muda a prioridade (devolve a antiga) | Thread |
| `UINT tx_thread_time_slice_change(TX_THREAD *t, ULONG nova, ULONG *antiga);` | muda a fatia | Thread, Timer |
| `TX_THREAD *tx_thread_identify(VOID);` | devolve o ponteiro da thread em execução | Thread, ISR |

Estados (tx 14.28): *Ready*, *Executing*, *Suspended*, *Completed* (a função de entrada **retornou**), *Terminated*.

---

<a id="r4"></a>
## 4. Filas de mensagens (tx 14.59-14.62)

### `tx_queue_create`

```c
UINT tx_queue_create(TX_QUEUE *queue_ptr, CHAR *name_ptr, UINT message_size,
                     VOID *queue_start, ULONG queue_size);
```

| Parâmetro | Significado |
|---|---|
| `queue_ptr` | estrutura `TX_QUEUE`, **global** |
| `name_ptr` | nome ASCII |
| `message_size` | tamanho de cada mensagem em **PALAVRAS de 32 bits** (1 a 16; o manual lista `TX_1_ULONG`, `TX_2_ULONG`, `TX_4_ULONG`, `TX_8_ULONG` e `TX_16_ULONG`) |
| `queue_start` | **área de armazenamento** (memória que você reserva) |
| `queue_size` | tamanho da área em **BYTES** |

**Capacidade (nº de mensagens) = `queue_size ÷ (message_size × 4)`** (slide tx 14.61: 20 bytes e 1 palavra → 5 mensagens).
**Retornos:** `TX_SUCCESS`, `TX_QUEUE_ERROR`, `TX_PTR_ERROR`, `TX_SIZE_ERROR`, `TX_CALLER_ERROR`.
**Pode ser chamada de:** Init, Thread.

```c
TX_QUEUE fila;  ULONG area[16];                         /* 64 bytes */
tx_queue_create(&fila, "fila", 2, area, sizeof(area));  /* msg de 2 palavras => capacidade 8 */
```

### `tx_queue_send`

```c
UINT tx_queue_send(TX_QUEUE *queue_ptr, VOID *source_ptr, ULONG wait_option);
```
**Copia** a mensagem de `source_ptr` para o **fim** da fila. **Bloqueia só se a fila estiver cheia** (conforme `wait_option`).
**Retornos:** `TX_SUCCESS`, `TX_DELETED`, **`TX_QUEUE_FULL`** (sem espera e fila cheia), `TX_WAIT_ABORTED`, `TX_QUEUE_ERROR`, `TX_PTR_ERROR`, `TX_WAIT_ERROR`.
**Pode ser chamada de:** Init, Thread, Timer, ISR (**fora de thread: `TX_NO_WAIT`**).

### `tx_queue_receive`

```c
UINT tx_queue_receive(TX_QUEUE *queue_ptr, VOID *destination_ptr, ULONG wait_option);
```
**Copia** a mensagem da **cabeça** da fila para `destination_ptr` (que precisa ter espaço para `message_size` palavras). **Bloqueia se a fila estiver vazia.**
**Retornos:** `TX_SUCCESS`, `TX_DELETED`, **`TX_QUEUE_EMPTY`**, `TX_WAIT_ABORTED`, `TX_QUEUE_ERROR`, `TX_PTR_ERROR`, `TX_WAIT_ERROR`.
**Pode ser chamada de:** Init, Thread, Timer, ISR (fora de thread: `TX_NO_WAIT`).

```c
MsgLeds m;
UINT st = tx_queue_receive(&fila, &m, TX_WAIT_FOREVER);   /* thread suspensa até chegar mensagem */
if (st == TX_SUCCESS) { switch (m.cmd) { ... } }
```

### Outros serviços de fila

| Função | O que faz |
|---|---|
| `tx_queue_front_send(q, src, wait)` | envia **na frente** da fila (fura a fila) |
| `tx_queue_flush(q)` | descarta todas as mensagens |
| `tx_queue_delete(q)` | apaga a fila |
| `tx_queue_prioritize(q)` | põe a thread de maior prioridade no início das esperas |

**Dois fatos:** a mensagem é **copiada duas vezes** (remetente → fila → receptor, tx 14.60); mandar **valores**, não ponteiros para locais.

---

<a id="r5"></a>
## 5. Event flags (tx 14.56-14.58)

### `tx_event_flags_create`

```c
UINT tx_event_flags_create(TX_EVENT_FLAGS_GROUP *group_ptr, CHAR *name_ptr);
```
Cria um grupo de **32 flags**, todas em 0. **Retornos:** `TX_SUCCESS`, `TX_GROUP_ERROR`, `TX_PTR_ERROR`, `TX_CALLER_ERROR`. **Pode ser chamada de:** Init, Thread.

### `tx_event_flags_set`

```c
UINT tx_event_flags_set(TX_EVENT_FLAGS_GROUP *group_ptr, ULONG flags_to_set, UINT set_option);
```

| `set_option` | Efeito |
|---|---|
| `TX_OR` | **liga** os bits de `flags_to_set` (mantém os outros): o uso normal para sinalizar |
| `TX_AND` | faz **AND** de `flags_to_set` com o grupo: **apaga** os bits fora da máscara (serve para limpar) |

**Retornos:** `TX_SUCCESS`, `TX_GROUP_ERROR`, `TX_OPTION_ERROR`. **Pode ser chamada de:** Init, Thread, Timer, **ISR**.

### `tx_event_flags_get`

```c
UINT tx_event_flags_get(TX_EVENT_FLAGS_GROUP *group_ptr, ULONG requested_flags,
                        UINT get_option, ULONG *actual_flags_ptr, ULONG wait_option);
```

| Parâmetro | Significado |
|---|---|
| `requested_flags` | **máscara** dos bits que interessam |
| `get_option` | `TX_OR` (**qualquer** flag da máscara), `TX_OR_CLEAR` (qualquer e **limpa**), `TX_AND` (**todas**), `TX_AND_CLEAR` (todas e **limpa**) |
| `actual_flags_ptr` | **saída**: `ULONG` seu, recebe uma **cópia do grupo inteiro** no instante em que o pedido foi atendido (antes de limpar) |
| `wait_option` | quanto esperar |

O `_CLEAR` zera os bits **da máscara pedida**. Se o teste já está satisfeito, retorna na hora; senão a thread fica *Suspended*.
**Retornos:** `TX_SUCCESS`, `TX_DELETED`, **`TX_NO_EVENTS`** (timeout/sem flags), `TX_WAIT_ABORTED`, `TX_GROUP_ERROR`, `TX_PTR_ERROR`, `TX_WAIT_ERROR`, `TX_OPTION_ERROR`.
**Pode ser chamada de:** Init, Thread, Timer, ISR (com `TX_NO_WAIT` fora de thread).

```c
/* ISR do botão */      tx_event_flags_set(&ev, EV_BOTAO, TX_OR);
/* thread, 40 min */    st = tx_event_flags_get(&ev, EV_BOTAO, TX_OR_CLEAR, &atuais, 40UL*60UL*TX_TIMER_TICKS_PER_SECOND);
                        if (st == TX_SUCCESS) { /* botão */ } else { /* timeout */ }
```

**Event flags não contam:** dois `set` antes do `get` valem um.

`tx_event_flags_delete(g)` apaga o grupo.

---

<a id="r6"></a>
## 6. Mutex (tx 14.54-14.55)

### `tx_mutex_create`

```c
UINT tx_mutex_create(TX_MUTEX *mutex_ptr, CHAR *name_ptr, UINT priority_inherit);
```
`priority_inherit`: **`TX_INHERIT`** (liga a **herança de prioridade**) ou `TX_NO_INHERIT`.
**Retornos:** `TX_SUCCESS`, `TX_MUTEX_ERROR`, `TX_PTR_ERROR`, `TX_CALLER_ERROR`, `TX_INHERIT_ERROR`. **Pode ser chamada de:** Init, Thread.

### `tx_mutex_get`

```c
UINT tx_mutex_get(TX_MUTEX *mutex_ptr, ULONG wait_option);
```
Toma o mutex. Se está **livre** (ou já é da própria thread), toma e retorna. Senão a thread **suspende** (e, com `TX_INHERIT`, a dona **herda a prioridade** de quem espera). Uma thread pode tomar o mesmo mutex várias vezes (o contador sobe).
**Retornos:** `TX_SUCCESS`, `TX_DELETED`, **`TX_NOT_AVAILABLE`** (sem espera ou timeout), `TX_WAIT_ABORTED`, `TX_MUTEX_ERROR`, `TX_WAIT_ERROR`, `TX_CALLER_ERROR`. **Só thread** pode ser dona: **não** é permitido de ISR (tx 14.54-14.55).

### `tx_mutex_put`

```c
UINT tx_mutex_put(TX_MUTEX *mutex_ptr);
```
**Só o dono** devolve (**quem pega, devolve**). Retorna `TX_SUCCESS`, `TX_NOT_OWNED`, `TX_MUTEX_ERROR`, `TX_CALLER_ERROR`.

```c
tx_mutex_get(&mtx, TX_WAIT_FOREVER);
/* seção crítica curta */
tx_mutex_put(&mtx);
```

Outros: `tx_mutex_delete`, `tx_mutex_prioritize`. **Mutex × semáforo:** mutex tem **dono** e herança; semáforo **não** ([compilado 3.3](14_RTOS_e_ThreadX.md#c3-comp)).

---

<a id="r7"></a>
## 7. Semáforo (contador)

### `tx_semaphore_create`

```c
UINT tx_semaphore_create(TX_SEMAPHORE *semaphore_ptr, CHAR *name_ptr, ULONG initial_count);
```
`initial_count`: **valor inicial** do contador (0 a 4G). **Retornos:** `TX_SUCCESS`, `TX_SEMAPHORE_ERROR`, `TX_PTR_ERROR`, `TX_CALLER_ERROR`. **Pode ser chamada de:** Init, Thread.

### `tx_semaphore_get`

```c
UINT tx_semaphore_get(TX_SEMAPHORE *semaphore_ptr, ULONG wait_option);
```
**Decrementa** o contador; se estava em **0**, a thread **suspende** (conforme `wait_option`; fila FIFO).
**Retornos:** `TX_SUCCESS`, `TX_DELETED`, **`TX_NO_INSTANCE`** (contador 0 sem espera), `TX_WAIT_ABORTED`, `TX_SEMAPHORE_ERROR`, `TX_WAIT_ERROR`. **Pode ser chamada de:** Init, Thread, Timer, ISR (com `TX_NO_WAIT` fora de thread).

### `tx_semaphore_put`

```c
UINT tx_semaphore_put(TX_SEMAPHORE *semaphore_ptr);
```
**Incrementa** o contador (ou acorda uma thread suspensa). Qualquer thread, timer ou ISR pode chamar. Retorna `TX_SUCCESS`, `TX_SEMAPHORE_ERROR`.

Padrão do Lab 6 (período por timer): a função de expiração do timer faz `tx_semaphore_put(&sem)` e a thread faz `tx_semaphore_get(&sem, TX_WAIT_FOREVER)` a cada job. Outros: `tx_semaphore_delete`, `tx_semaphore_ceiling_put`.

---

<a id="r8"></a>
## 8. Timers e relógio do sistema (tx 14.50-14.53)

### `tx_timer_create`

```c
UINT tx_timer_create(TX_TIMER *timer_ptr, CHAR *name_ptr,
                     VOID (*expiration_function)(ULONG), ULONG expiration_input,
                     ULONG initial_ticks, ULONG reschedule_ticks, UINT auto_activate);
```

| Parâmetro | Significado |
|---|---|
| `expiration_function` | `VOID f(ULONG)` chamada na expiração, **no contexto da thread System Timer** (**não pode bloquear**, tx 14.52) |
| `expiration_input` | argumento passado a ela |
| `initial_ticks` | ticks até a **1ª** expiração (**> 0**; `TX_TICK_ERROR` se 0) |
| `reschedule_ticks` | `0` = **one-shot**; `> 0` = **periódico** (recarrega com esse valor) |
| `auto_activate` | `TX_AUTO_ACTIVATE` (já conta) ou `TX_NO_ACTIVATE` (você liga depois) |

**Retornos:** `TX_SUCCESS`, `TX_TIMER_ERROR`, `TX_TICK_ERROR`, `TX_ACTIVATE_ERROR`, `TX_PTR_ERROR`, `TX_CALLER_ERROR`. **Pode ser chamada de:** Init, Thread.

```c
tx_timer_create(&tmr, "tmr", expira, 0,
                TX_TIMER_TICKS_PER_SECOND, TX_TIMER_TICKS_PER_SECOND,   /* 1 s, periódico */
                TX_NO_ACTIVATE);
```

### Demais serviços de timer

| Função | O que faz |
|---|---|
| `UINT tx_timer_activate(TX_TIMER *t);` | ativa um timer **inativo** (começa a contar de `initial_ticks`) |
| `UINT tx_timer_deactivate(TX_TIMER *t);` | **desativa** (o periódico só para assim) |
| `UINT tx_timer_change(TX_TIMER *t, ULONG initial_ticks, ULONG reschedule_ticks);` | muda os tempos; o timer precisa estar **inativo** |
| `UINT tx_timer_delete(TX_TIMER *t);` | apaga |

### Relógio do sistema

```c
ULONG tx_time_get(VOID);          /* nº de ticks desde o início (ou desde o último tx_time_set) */
VOID  tx_time_set(ULONG new_time);
```
Conversão: `ticks = segundos × TX_TIMER_TICKS_PER_SECOND` (ex.: 40 min = `40UL*60UL*TX_TIMER_TICKS_PER_SECOND`).

**Três jeitos de esperar tempo:** `tx_thread_sleep(ticks)`, **timeout** no `get`/`receive`, **timer** com função de expiração ([compilado 3.3](14_RTOS_e_ThreadX.md#c3-comp)).

---

<a id="r9"></a>
## 9. Memória: byte pool e block pool (tx 14.33)

### Byte pool (tamanho variável, pode fragmentar)

```c
UINT tx_byte_pool_create(TX_BYTE_POOL *pool_ptr, CHAR *name_ptr, VOID *pool_start, ULONG pool_size);
UINT tx_byte_allocate(TX_BYTE_POOL *pool_ptr, VOID **memory_ptr, ULONG memory_size, ULONG wait_option);
UINT tx_byte_release(VOID *memory_ptr);
```
- `pool_size` em **BYTES**. `tx_byte_allocate` devolve em `*memory_ptr` o endereço (**ponteiro para ponteiro**). Retornos: `TX_SUCCESS`, `TX_NO_MEMORY`, `TX_WAIT_ERROR`, `TX_POOL_ERROR`, `TX_PTR_ERROR`, `TX_SIZE_ERROR`.
- Em `tx_application_define` use `wait_option = TX_NO_WAIT` 🧩 (na inicialização não há thread para suspender).

```c
TX_BYTE_POOL pool;  UCHAR mem[9120];  CHAR *pilha;
tx_byte_pool_create(&pool, "pool", mem, sizeof(mem));
tx_byte_allocate(&pool, (VOID **)&pilha, 1024, TX_NO_WAIT);     /* pilha de 1024 bytes */
```

### Block pool (blocos de tamanho fixo, sem fragmentação)

```c
UINT tx_block_pool_create(TX_BLOCK_POOL *pool_ptr, CHAR *name_ptr, ULONG block_size,
                          VOID *pool_start, ULONG pool_size);
UINT tx_block_allocate(TX_BLOCK_POOL *pool_ptr, VOID **block_ptr, ULONG wait_option);
UINT tx_block_release(VOID *block_ptr);
```
Tempo de alocação **previsível**: use em tempo real. `block_size` e `pool_size` em **bytes**.

---

<a id="r10"></a>
## 10. Controle de interrupções 🧩

```c
UINT tx_interrupt_control(UINT new_posture);   /* devolve a postura anterior */
/* new_posture: TX_INT_DISABLE ou TX_INT_ENABLE */
```
Desabilita/restaura interrupções por um instante (seção crítica muito curta, [compilado 2.5](13_Concorrencia_e_Exclusao_Mutua.md#c2)). Padrão:
```c
UINT p = tx_interrupt_control(TX_INT_DISABLE);
/* trecho curtíssimo */
tx_interrupt_control(p);                       /* restaura */
```

---

<a id="r11"></a>
## 11. Mapa "quero fazer X"

| Preciso de... | Use |
|---|---|
| Criar a aplicação | `tx_kernel_enter` + `tx_application_define` |
| Uma tarefa | `tx_thread_create` |
| Dormir um tempo | `tx_thread_sleep(ticks)` |
| Esperar um evento (ISR → thread) | `tx_event_flags_get` / ISR: `tx_event_flags_set` |
| Mandar **dados/comandos** | `tx_queue_send` / `tx_queue_receive` |
| Esperar com **limite de tempo** | `wait_option` = nº de ticks no `get`/`receive` |
| Agir periodicamente | `tx_timer_create` + função de expiração (só sinaliza) |
| Proteger um recurso | `tx_mutex_create(..., TX_INHERIT)` + `get`/`put` |
| Contar ocorrências / sinalizar | `tx_semaphore_create/get/put` |
| Memória dinâmica | byte pool / block pool |
| Medir tempo | `tx_time_get` |
| Alternar threads de mesma prioridade | `time_slice` ou `tx_thread_relinquish` |

---

<a id="r12"></a>
## 12. Armadilhas

1. **Unidades:** pilha em **bytes**; mensagem da fila em **palavras**; área da fila em **bytes**; tempos em **ticks**.
2. **Prioridade 0 é a maior.** (No deck de escalonamento, o número maior é o maior: converta.)
3. **Estrutura de controle global**, nunca local nem ponteiro solto (tx 14.35).
4. **Fora de thread** (ISR, Timer, Init): **`TX_NO_WAIT`**. A função de expiração **não bloqueia** e **só sinaliza**.
5. **Verifique o retorno** (`TX_SUCCESS` = 0).
6. **A função de entrada da thread é um laço infinito**: se retornar, a thread vai a *Completed*.
7. **`_CLEAR` no `get` de event flags** para o evento não ser lido de novo; as flags **não contam**.
8. **Mutex só em thread** e **só o dono** faz `put`; **semáforo não tem dono** (não herda prioridade).
9. **`reschedule_ticks > 0`** é periódico; `TX_NO_ACTIVATE` exige `tx_timer_activate`.
10. **`actual_flags_ptr` precisa apontar para uma variável sua**; só leia se o retorno foi `TX_SUCCESS`.
