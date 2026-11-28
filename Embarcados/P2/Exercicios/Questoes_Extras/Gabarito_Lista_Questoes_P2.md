# Gabarito da lista de questões da P2 (extras)

Respostas das questões de [Lista_Questoes_P2.md](Lista_Questoes_P2.md). **Não é gabarito oficial**: é uma resolução construída com o material, com as contas de escalonamento conferidas por simulação. Cada resposta indica onde revisar no [compilado](../../Compilado/README.md).

| Bloco | Questões |
|---|---|
| A: escalonar e desenhar | [Q1 a Q6](#ga) |
| B: escalonabilidade | [Q7 a Q12](#gb) |
| C: inversão, deadlock, PIP, PCP | [Q13 a Q17](#gc) |
| D: aplicação ThreadX | [Q18 a Q25](#gd) |
| E: mensagens e cliente-servidor | [Q26 a Q28](#ge) |
| F: exclusão mútua | [Q29 a Q33](#gf) |
| G: concorrência e memória | [Q34 a Q37](#gg) |

---

<a id="ga"></a>
## Respostas: Bloco A

**Q1.** (a) Linha do tempo de RM (prioridade T1 > T2 > T3; o número em cada bloco é a prioridade):

![Q1: linha do tempo do RM](img/Q1_rm.png)

([Q1_rm.svg](img/Q1_rm.svg))
T3 só executa quando T1 e T2 não precisam da CPU: em t = 3, 5 e 9 (3 unidades) e termina em **10**.
(b) **R1 = 1**, **R2 = 3** (o 1º job; o 2º tem R = 2), **R3 = 10**. (c) Nenhum: 1 ≤ 4, 3 ≤ 6, 10 ≤ 12.
Revise: [guia G1](../../Compilado/Revisao_e_Guia.md#g1).

**Q2.** (a) **RM** (T1 > T2): U = 0,4 + 0,571 = 0,971. Painel de cima da figura: o 1º job de T2 tem prazo **7**, mas termina em **8**: **T2 perde o prazo** (R2 = 8 > 7).
(b) **EDF** (menor prazo absoluto), painel de baixo: o 1º job de T2 termina em 6 (≤ 7) e o 2º, liberado em 7, termina em 12 (≤ 14). Em t = 5, o job de T1 tem prazo 10 e o de T2 tem prazo 7: **T2 continua**. Todos os prazos são cumpridos (verificado em todo o hiperperíodo, 35).

![Q2: RM (T2 perde o prazo) e EDF (cumpre)](img/Q2_rm_edf.png)

([Q2_rm_edf.svg](img/Q2_rm_edf.svg))

(c) **U = 0,971 ≤ 1**: o EDF escalona (prazo = período). O **Teorema 1 só diz que é inconclusivo** (0,971 > 0,828, o limite para n = 2): ele é apenas **suficiente**, então passar do limite **não prova** que o RM falha. O que prova é o **desenho** (painel de cima: o 1º job de T2 termina em 8 > 7) e o **Teorema 3** (Q9: mínimo 1,143 > 1), que são testes **exatos**. Revise: [4.8 EDF e 4.11](../../Compilado/15_Escalonamento.md#c4-rma).

**Q3.** (a) **Com preempção** (painel de cima): c 0 a 3; b 3 a 4; a chega em 4 (prioridade 3 > 2) e executa 4 a 6; b volta 6 a 8; c volta 8 a 10. R: **a = 2, b = 5, c = 10**.

![Q3: com e sem preempção](img/Q3_preemptivo.png)

([Q3_preemptivo.svg](img/Q3_preemptivo.svg))
(b) **Sem preempção** (painel de baixo): c executa **de 0 a 5 sem ser interrompido**. Em t = 5 estão prontos b e a: vence a (prioridade 3): 5 a 7; depois b: 7 a 10. R: **c = 5, a = 3, b = 7**. Compare: sem preempção a tarefa mais prioritária (a) espera c terminar (R = 3 em vez de 2) e b piora (R = 7 em vez de 5). Revise: [4.4 Preemptivo × não preemptivo](../../Compilado/15_Escalonamento.md#c4-gantt) (sch 15.9).

**Q4.** Fila: τ1, τ2. t = 0-2 τ1; 2-4 τ2; 4-6 τ1 (τ3 chega em 5, entra na fila **antes** de τ1, que será preemptada em 6); 6-8 τ2 (termina em **8**); 8-10 τ3; 10-12 τ1; 12-13 τ3 (termina em **13**); 13-14 τ1 (termina em **14**).

![Q4: round robin com quantum 2](img/Q4_round_robin.png)

([Q4_round_robin.svg](img/Q4_round_robin.svg))
**τ2 = 8, τ3 = 13, τ1 = 14.** Revise: [4.6 Round Robin](../../Compilado/15_Escalonamento.md#c4-isr) (sch 15.13), [G1](../../Compilado/Revisao_e_Guia.md#g1).

**Q5.** (a) mmc(4, 6, 12) = **12**. (b) f deve dividir 12 e ser ≥ 3: candidatos 3, 4, 6, 12. Condição `2f − mdc(f, T_i) ≤ D_i`: para **f = 4**: T1: 8 − 4 = 4 ≤ 4 ✓; T2: 8 − 2 = 6 ≤ 6 ✓; T3: 8 − 4 = 4 ≤ 12 ✓. **f = 4.** (c) Três quadros de 4: **quadro 1** [0, 4): T1 (1) + T2 (2); **quadro 2** [4, 8): T1 (1) + T3 (3); **quadro 3** [8, 12): T1 (1) + T2 (2) (o job de T2 liberado em 6 executa aqui, termina antes de 12). Cada quadro soma ≤ 4. Revise: [4.7 Executivo cíclico](../../Compilado/15_Escalonamento.md#c4-isr) (sch 15.14), [G1](../../Compilado/Revisao_e_Guia.md#g1).

![Q5: executivo cíclico, quadros de 4](img/Q5_executivo_ciclico.png)

([Q5_executivo_ciclico.svg](img/Q5_executivo_ciclico.svg))

**Q6.**

| | RM | EDF | LLF |
|---|---|---|---|
| Quem executa | **menor período** (prioridade pelo período) | **menor prazo absoluto** | **menor folga** `L = (prazo − t) − C restante` |
| Prioridade | **fixa** | **dinâmica** | **dinâmica** |
| Condição simples | Teorema 1: `U ≤ n(2^(1/n) − 1)` (suficiente); exato: Teorema 3 | **U ≤ 1** (se prazo = período) | ótimo como o EDF 🧩 |

Revise: [4.8 a 4.11](../../Compilado/15_Escalonamento.md#c4-isr), [Revisão 5.1](../../Compilado/Revisao_e_Guia.md#c5).

<a id="gb"></a>
## Respostas: Bloco B

**Q7.** Limites: n = 3 → 0,780; n = 2 → 0,828. (a) `U = 0,2 + 0,2 + 0,15 = 0,55 ≤ 0,780` → **escalonável (garantido)**. (b) `U = 0,9878 > 0,780`, mas ≤ 1 → **inconclusivo**. (c) `U = 0,75 + 0,5 = 1,25 > 1` → **impossível**. Revise: [4.11](../../Compilado/15_Escalonamento.md#c4-rma), [G2](../../Compilado/Revisao_e_Guia.md#g2).

**Q8.** τ1: t = 5 → `1/5 =` **0,2** ✓. τ2: pontos 5 e 8: `(1·1 + 3·1)/5 = 0,8`; `(1·2 + 3·1)/8 =` **0,625** ✓ (atalho: t = 8 já basta). τ3: pontos 5, 8, 10, 15, 16, 20:

| t | Jobs (τ1, τ2, τ3) | Trabalho | S(t) |
|---|---|---|---|
| 5 | 1, 1, 1 | 1 + 3 + 5 = 9 | 1,800 |
| 8 | 2, 1, 1 | 2 + 3 + 5 = 10 | 1,250 |
| 10 | 2, 2, 1 | 2 + 6 + 5 = 13 | 1,300 |
| 15 | 3, 2, 1 | 3 + 6 + 5 = 14 | 0,933 |
| 16 | 4, 2, 1 | 4 + 6 + 5 = 15 | 0,9375 |
| 20 | 4, 3, 1 | 4 + 9 + 5 = 18 | **0,900** |

Pelo atalho, **t = 20 (= T3)** já dá 0,9 ≤ 1: τ3 passa. **Escalonável por RM** (U = 0,825 > 0,780 no Teorema 1: inconclusivo). Revise: [G2](../../Compilado/Revisao_e_Guia.md#g2).

**Q9.** (a) τ2: pontos t = 5 e t = 7. `S(5) = (2·1 + 4·1)/5 = 1,2`; `S(7) = (2·⌈7/5⌉ + 4·1)/7 = (4 + 4)/7 =` **1,143**. **Mínimo 1,143 > 1** → τ2 não passa → **não escalonável**. (b) `R = 4 → 4 + ⌈4/5⌉·2 = 6 → 4 + ⌈6/5⌉·2 = 8 → 4 + ⌈8/5⌉·2 = 8`: **R2 = 8 > 7**. (c) Porque o Teorema 3 exige **todos** os pontos > 1 para reprovar: um valor > 1 em T_i não descarta que τ2 termine antes (aqui, os dois pontos reprovam). Revise: [G2](../../Compilado/Revisao_e_Guia.md#g2).

**Q10.** i = 1 (t = 5): `(C1 + B1)/5 = (1 + 2)/5 =` **0,6** ✓. i = 2 (B = 1): t = 5: `0,2·(5/5)·1 + 3/5 + 1/5 = 0,2 + 0,6 + 0,2 =` 1,0 (≤ 1 ✓ no limite); t = 8: `0,2·(5/8)·⌈8/5⌉ + 3/8 + 1/8 = 0,25 + 0,375 + 0,125 =` **0,75** ✓. i = 3 (B = 0): igual ao da Q8, **0,9** ✓. **Escalonável com o bloqueio.** (O Teorema 4, `U + max(B1/T1, B2/T2) = 0,825 + 0,4 = 1,225`, seria inconclusivo.) Revise: [4.13](../../Compilado/15_Escalonamento.md#c4-bloq).

**Q11.** `R = 3 → 3 + ⌈3/4⌉·1 + ⌈3/6⌉·2 = 6 → 3 + ⌈6/4⌉·1 + ⌈6/6⌉·2 = 7 → 3 + ⌈7/4⌉·1 + ⌈7/6⌉·2 = 9 → 3 + ⌈9/4⌉·1 + ⌈9/6⌉·2 = 10 → 3 + ⌈10/4⌉·1 + ⌈10/6⌉·2 = 10`: **R3 = 10**. Decomposição: `C3 = 3`; interferência de T1: 3 jobs (liberados em 0, 4, 8) × 1 = 3; de T2: 2 jobs (em 0 e 6) × 2 = 4; total `3 + 3 + 4 = 10` ✓, igual ao desenho (Q1).

**Q12.** (a) **Falso**: U ≤ 1 vale para o **EDF**; o RM precisa do Teorema 1 ou 3. (b) **Falso**: o Teorema 1 é só **suficiente**; falhar não prova nada. (c) **Verdadeiro**: basta **um** instante com S ≤ 1 por tarefa (mas o conjunto precisa que **todas** passem). (d) **Verdadeiro** (necessário e suficiente para D = T). (e) **Verdadeiro**: sch 15.44. Revise: [G2](../../Compilado/Revisao_e_Guia.md#g2).

<a id="gc"></a>
## Respostas: Bloco C

**Q13.** (a) **Sem protocolo** (painel de cima da figura):

![Q13: inversão de prioridade sem e com herança](img/Q13_inversao.png)

([Q13_inversao.svg](img/Q13_inversao.svg))
L pega S em t = 2 e é preemptada por M em t = 3 (prioridade maior). H chega em 5, executa 1 e **bloqueia em S em t = 6**. Quem executa então? **M, de 6 a 9** (3 unidades), que **nem usa S**: é a **inversão**. L só volta em t = 9, solta S em 12, e H executa em 12 a 15.
(b) **H termina em 15: R = 10.** Bloqueio: **6 unidades** (6 a 11), 3 delas por culpa de M (a parte normal é a das 3 unidades que faltavam a L na seção crítica).
(c) **Com herança (PIP)** (painel de baixo): Em t = 6, H bloqueia e **L herda a prioridade de H**: executa 6 a 9 sem ser preemptada, solta S em t = 9. **H termina em 12: R = 7**, bloqueio de **3 unidades**. **Custo:** M passa a terminar em **15** (R = 12, antes R = 6). Revise: [1.8](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c1-dead), [G3](../../Compilado/Revisao_e_Guia.md#g3).

**Q14.** (a) **Sem protocolo:** a executa 0-1, pega **S1** em t = 2 e é preemptada por **b** (chega em 3). b executa 1, pega **S2** (t = 4) e executa 1; **em t = 5 pede S1 e bloqueia** (a tem). a volta, executa 1 e **em t = 6 pede S2 e bloqueia** (b tem). a espera S2 (de b) e b espera S1 (de a): **deadlock**.

![Q14: deadlock sem protocolo e PCP](img/Q14_deadlock_pcp.png)

([Q14_deadlock_pcp.svg](img/Q14_deadlock_pcp.svg))
(b) **PCP:** tetos **S1 = 2** e **S2 = 2** (a maior prioridade entre quem usa cada um: a = 1, b = 2). A linha "system ceiling" = 0 antes de a pegar S1; **= 2 a partir de t = 2**. Em t = 4, b pede S2: S2 está livre, mas o teto do sistema é 2 (S1 está com a) e a prioridade de b (2) **não é maior que 2**, e b não é quem definiu o teto: **b bloqueia** e **a herda a prioridade 2**. a termina as duas seções críticas (t = 6) e só então b entra (painel de baixo). a termina em 6, b em 8: **sem deadlock**. (c) **Não**: o PIP só herda prioridade; no cenário (a) as duas já estavam bloqueadas e herdar não libera nenhum recurso. Revise: [4.12 PCP](../../Compilado/15_Escalonamento.md#c4-recursos), [G3](../../Compilado/Revisao_e_Guia.md#g3).

**Q15.** **Bloqueio:** tarefa de maior prioridade **espera** uma de menor prioridade que tem o recurso; é **normal e inevitável** na exclusão mútua (e curto). **Inversão de prioridade** (sch 15.34): uma tarefa de prioridade **menor, que NÃO usa o recurso**, atrasa uma de prioridade maior (exemplo: M preempta L, que segura o mutex que H quer). **Deadlock:** tarefas **bloqueadas para sempre**, cada uma esperando um recurso de outra (exemplo da Q14). Revise: [1.8](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c1-dead).

**Q16.**

| | PIP | PCP |
|---|---|---|
| Limita | a inversão (a dona herda a prioridade de quem espera) | o bloqueio a **uma vez** |
| Evita deadlock? | **não** | **sim** |
| Evita bloqueio em cadeia? | não | **sim** |
| Precisa conhecer de antemão | nada | **tetos** (quem usa cada recurso) |
| Pode bloquear com o recurso **livre**? | não | **sim** (se a prioridade não supera o teto do sistema) |

O **ThreadX** oferece **PIP**: `tx_mutex_create(&m, "m", TX_INHERIT);`. **Não** tem PCP 🧩. Revise: [4.12](../../Compilado/15_Escalonamento.md#c4-recursos).

**Q17.** Condições: **exclusão mútua**, **posse e espera**, **sem preempção do recurso**, **espera circular**. (a) **Mesma ordem** quebra a **espera circular**. (b) **Timeout** (a tarefa solta o que tem e tenta de novo) quebra a **posse e espera**. (c) **Pegar todos de uma vez (ou nenhum)** quebra a **posse e espera**. Revise: [1.8](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c1-dead).

<a id="gd"></a>
## Respostas: Bloco D

**Q18.** (a) **UML** (símbolos da disciplina: thread com barras laterais, fila com divisórias, bandeira, relógio; setas do executor para o objeto):

```mermaid
flowchart LR
    SEN["«HW» Sensor de presença"] -- "«IRQ»" --> ISR["«ISR» SensorISR"]
    ISR -- "set EV_PRESENCA" --> EV{{"evPresenca (flag)"}}
    EV -- "get" --> CTL["«thread» Controle"]
    CTL -- "put ABRIR" --> Q["«queue» filaMotor<br/>«Msg» cmd {ABRIR, FECHAR}"]
    CTL -- "activate/deactivate" --> TM(["«timer» tmrFecha (one-shot 5 s)"])
    TM -- "«expiration_function» ExpiraFecha" --> EXP["ExpiraFecha"]
    EXP -- "put FECHAR" --> Q
    Q -- "get" --> MOT["«thread» Motor"]
    MOT -- "motor(cmd)" --> HW["«HW» Motor"]
```
Comandos da fila: `ABRIR`, `FECHAR`.

(b)
```c
#include "tx_api.h"
#define EV_PRESENCA 0x01UL
#define TICKS_5S    (5UL * TX_TIMER_TICKS_PER_SECOND)

enum { ABRIR, FECHAR };
typedef struct { ULONG cmd; } MsgMotor;                   /* 1 palavra */

TX_EVENT_FLAGS_GROUP evPresenca;
TX_QUEUE   filaMotor;
TX_THREAD  thControle, thMotor;
TX_TIMER   tmrFecha;

ULONG areaFila[8];                                         /* 32 bytes = 8 mensagens de 1 palavra */
ULONG pilhaCtl[256], pilhaMotor[256];

void ControleMain(ULONG in);  void MotorMain(ULONG in);  void ExpiraFecha(ULONG in);

void tx_application_define(void *first_unused_memory)
{
    UINT err;
    err = tx_event_flags_create(&evPresenca, "evPresenca");
    if (err != TX_SUCCESS) { /* tratar erro */ }
    tx_queue_create(&filaMotor, "filaMotor", 1, areaFila, sizeof(areaFila));
    tx_timer_create(&tmrFecha, "tmrFecha", ExpiraFecha, 0,
                    TICKS_5S, 0, TX_NO_ACTIVATE);          /* reschedule 0 = one-shot; só liga depois */
    tx_thread_create(&thControle, "Controle", ControleMain, 0, pilhaCtl, sizeof(pilhaCtl),
                     5, 5, TX_NO_TIME_SLICE, TX_AUTO_START);
    tx_thread_create(&thMotor, "Motor", MotorMain, 0, pilhaMotor, sizeof(pilhaMotor),
                     6, 6, TX_NO_TIME_SLICE, TX_AUTO_START);
}
```
(c)
```c
void ControleMain(ULONG in)
{
    ULONG atuais;  UINT status;  MsgMotor m;
    while (1) {
        status = tx_event_flags_get(&evPresenca, EV_PRESENCA, TX_OR_CLEAR, &atuais, TX_WAIT_FOREVER);
        if (status != TX_SUCCESS) continue;
        m.cmd = ABRIR;
        tx_queue_send(&filaMotor, &m, TX_WAIT_FOREVER);
        tx_timer_deactivate(&tmrFecha);                    /* reinicia a contagem se já estava ativo */
        tx_timer_activate(&tmrFecha);                      /* conta 5 s a partir de agora */
    }
}
```
(d)
```c
void ExpiraFecha(ULONG in)
{
    MsgMotor m = { FECHAR };
    tx_queue_send(&filaMotor, &m, TX_NO_WAIT);              /* nunca bloqueia */
}
```
(A ISR faz `gpio_limpa_interrupcao(); tx_event_flags_set(&evPresenca, EV_PRESENCA, TX_OR);` e `MotorMain` faz `tx_queue_receive` num laço e chama `motor(m.cmd)`.) Revise: [3.5](../../Compilado/14_RTOS_e_ThreadX.md#c3-appdef), [G6](../../Compilado/Revisao_e_Guia.md#g6).

**Q19.**

```c
TX_BYTE_POOL pool;  UCHAR memoria[4096];
TX_THREAD th1, th2;  TX_SEMAPHORE sem;  TX_MUTEX mtx;  TX_QUEUE fila;
ULONG area_fila[30];                       /* 10 msgs x 3 palavras x 4 B = 120 bytes */

void tx_application_define(void *first_unused_memory)
{
    CHAR *pilha1, *pilha2;
    tx_byte_pool_create(&pool, "pool", memoria, sizeof(memoria));
    tx_byte_allocate(&pool, (VOID **)&pilha1, 1024, TX_NO_WAIT);   /* TX_NO_WAIT na inicialização */
    tx_byte_allocate(&pool, (VOID **)&pilha2, 1024, TX_NO_WAIT);

    tx_semaphore_create(&sem, "sem", 0);                           /* contador inicial 0 */
    tx_mutex_create(&mtx, "mtx", TX_INHERIT);
    tx_queue_create(&fila, "fila", 3, area_fila, sizeof(area_fila));   /* msg em PALAVRAS, área em BYTES */

    tx_thread_create(&th1, "th1", th1_main, 0, pilha1, 1024, 3, 3, TX_NO_TIME_SLICE, TX_AUTO_START);
    tx_thread_create(&th2, "th2", th2_main, 0, pilha2, 1024, 7, 7, TX_NO_TIME_SLICE, TX_AUTO_START);
}
```
**Área da fila:** `10 mensagens × 3 palavras × 4 bytes = 120 bytes` (30 ULONG). Os parâmetros do semáforo e do pool 🧩: confira no `tx_api.h`. Revise: [Referencia_API_ThreadX §6 a §9](../../Compilado/Referencia_API_ThreadX.md#r6).

**Q20.**
1. `TX_QUEUE fila;` e `TX_THREAD th;` são **locais**: somem quando a função retorna; devem ser **globais** (tx 14.35-14.36). O `area[50]` também deve ser global.
2. `message_size = 8` (palavras) com área de 50 bytes: capacidade `50 ÷ (8·4) = 1` mensagem, e 50 não é múltiplo de 4; dimensione a área como `n × palavras × 4` e use um array de `ULONG`.
3. `th_main(void)` deve ser `void th_main(ULONG)` (tx 14.28).
4. `tx_thread_create` com **prioridade 0 e limiar 5**: o limiar deve ser **≤ prioridade** (numericamente): `TX_THRESH_ERROR`. E **pilha de 256 bytes** é pequena (e o ponteiro `pilha` não existe/é local).
5. `tx_queue_receive(..., TX_NO_WAIT)` em laço: **espera ocupada**, consome CPU; use `TX_WAIT_FOREVER`.
6. `tx_queue_send(..., TX_WAIT_FOREVER)` na **função de expiração**: ela **não pode bloquear** (roda na System Timer): use `TX_NO_WAIT`.
7. Falta **verificar os retornos** (tx 14.43) e a função não é chamada de `tx_application_define`.
Revise: [3.3 e 3.5](../../Compilado/14_RTOS_e_ThreadX.md#c3-comp).

**Q21.**

| Passo | Operação | Grupo | O que acontece |
|---|---|---|---|
| início | – | `0x00` | – |
| 1 | C: `get(0x05, AND_CLEAR)` | `0x00` | C **suspensa** (precisa dos bits 0 e 2) |
| 2 | D: `get(0x02, OR)` | `0x00` | D **suspensa** (precisa do bit 1) |
| 3 | A: `set(0x04)` | `0x04` | C: falta o bit 0 → continua suspensa. D: sem o bit 1 → continua |
| 4 | B: `set(0x02)` | `0x06` | **D acorda**, `atuais = 0x06`; sem `_CLEAR`, o grupo **fica 0x06**. C continua suspensa (falta o bit 0) |
| 5 | A: `set(0x01)` | `0x07` | **C acorda**, `atuais = 0x07`; o `_CLEAR` apaga só os bits de **0x05** → grupo `0x02` |

**Estado final: grupo = `0x02`** (o bit 1 ficou, porque D não pediu `_CLEAR` e C só limpa os seus bits). Revise: [A4 do Gabarito Q1](../../Gabarito_Prova2022_Q1.md#a4).

**Q22.** (a) `120 ÷ (3 × 4) =` **10** mensagens. (b) `50 ÷ (2 × 4) = 6,25` → **6** mensagens (divisão inteira, sobram 2 bytes) 🧩. (c) Com `TX_NO_WAIT`, retorna **`TX_QUEUE_FULL`** na hora (a mensagem **não** entra). Com `TX_WAIT_FOREVER`, a thread **suspende** até haver espaço. (d) **Duas cópias**: remetente → fila e fila → receptor (tx 14.60). Revise: [API §4](../../Compilado/Referencia_API_ThreadX.md#r4).

**Q23.** (a) `auto_activate` = ativo desde a criação: **1ª expiração em 50 ticks = 0,5 s**; depois **a cada 200 ticks = 2 s** (reschedule). (b) Recebe **7** (o `expiration_input`). (c) Com `TX_NO_ACTIVATE`, o timer **nasce inativo** e só conta depois de `tx_timer_activate`. Com `reschedule_ticks = 0`, é **one-shot**: expira uma vez e se desativa. (d) Porque roda na **thread System Timer**: se bloquear, **todos os outros timers param** (tx 14.52). Revise: [API §8](../../Compilado/Referencia_API_ThreadX.md#r8).

**Q24.** (a) 2,5 × 100 = **250** ticks. (b) 40 × 60 × 100 = **240.000** ticks. (c) 15 ms ÷ 10 ms/tick = **1,5**, não é inteiro: o tempo vira múltiplo do tick (**1 ou 2 ticks**: 10 ou 20 ms). Com 1000 ticks por segundo, (a) seria **2500** ticks (e 15 ms = 15 ticks).

**Q25.**

| | **Semáforo** | **Mutex** |
|---|---|---|
| Dono | **não** | **sim** (uma thread) |
| Valores | 0 a 4G (contador) | livre/tomado (a mesma thread pode tomar várias vezes) |
| Quem devolve | **qualquer** thread, timer ou ISR | **só o dono** |
| Herança de prioridade | **não** | **sim** (`TX_INHERIT`) |
| Uso | sinalizar, contar | **exclusão mútua** |

(a) **Mutex**. (b) **Event flag** (ou semáforo): a ISR não pode usar mutex. (c) **Semáforo** (contador). (d) **Fila**. Revise: [3.3](../../Compilado/14_RTOS_e_ThreadX.md#c3-comp), [API §6 e §7](../../Compilado/Referencia_API_ThreadX.md#r6).

<a id="ge"></a>
## Respostas: Bloco E

**Q26.** (a) O **servidor** (thread `UartServidor`) é a **única** que acessa a UART. Cada cliente tem uma **fila de resposta** própria.

```mermaid
flowchart LR
    A["«thread» Cliente A"] -- "put" --> QR["«queue» filaReq<br/>«Msg» Req {cliente, dados}"]
    B["«thread» Cliente B"] -- "put" --> QR
    C["«thread» Cliente C"] -- "put" --> QR
    QR -- "get" --> S["«thread» UartServidor<br/>(dono da UART)"]
    S -- "GPIO / registradores" --> U["«HW» UART"]
    S -- "put" --> RA["«queue» filaRespA"]
    S -- "put" --> RB["«queue» filaRespB"]
    S -- "put" --> RC["«queue» filaRespC"]
    RA -- "get" --> A
    RB -- "get" --> B
    RC -- "get" --> C
```
(b)
```c
typedef struct { ULONG cliente; ULONG dado; } Req;       /* 2 palavras */
typedef struct { ULONG status; } Resp;                    /* 1 palavra */
TX_QUEUE filaReq, filaResp[3];

void UartServidor(ULONG in) {
    Req r;  Resp p;
    while (1) {
        tx_queue_receive(&filaReq, &r, TX_WAIT_FOREVER);   /* um pedido por vez */
        p.status = uart_envia(r.dado);                     /* só o servidor toca a UART */
        tx_queue_send(&filaResp[r.cliente], &p, TX_WAIT_FOREVER);   /* Reply */
    }
}
void Cliente(ULONG id) {
    Req r = { id, 'x' };  Resp p;
    while (1) {
        tx_queue_send(&filaReq, &r, TX_WAIT_FOREVER);               /* Send */
        tx_queue_receive(&filaResp[id], &p, TX_WAIT_FOREVER);       /* bloqueia até o Reply */
    }
}
```
(c) Só o servidor acessa a UART e as mensagens chegam **uma por vez** (sequencialização): não há recurso compartilhado entre as threads, logo **nada para proteger com mutex** (excl 13.49-13.50). Revise: [G5](../../Compilado/Revisao_e_Guia.md#g5).

**Q27.** **Assíncrona** (excl 13.46): o remetente **não espera**; só o receptor bloqueia (*Blocked on Receive*) se a fila estiver vazia. **Síncrona** (excl 13.47): o encontro: quem chega primeiro bloqueia (*Blocked on Receive* ou *Blocked on Send*) até a outra parte chegar; dados vão direto. **Send-Receive-Reply** (excl 13.48): `Send` e `Receive` **bloqueantes**; o remetente fica **bloqueado até o `Reply`**.

```mermaid
sequenceDiagram
    participant A as Task A (recebe)
    participant B as Task B (envia)
    Note over A: Running
    A->>A: Receive (Blocked on Receive)
    Note over B: Ready, depois Running
    B->>A: Send (B: Blocked on Send)
    Note over A: Running (processa)
    A-->>B: Reply
    Note over B: Ready, depois Running
```
Revise: [2.6](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c2-msg).

**Q28.**

| Método | Processador único | Memória compartilhada | Distribuída |
|---|---|---|---|
| Desabilitar interrupções | sim | **não** (só afeta a CPU atual) | **não** |
| `LDREX/STREX` | sim | sim | **não** |
| Peterson (`flag`, `turn`) | sim | sim | **não** |
| Mutex/semáforo em memória | sim | sim | **não** |
| **Mensagens** | **sim** | **sim** | **sim** |

Os métodos por variável compartilhada pressupõem que as tarefas **leem e escrevem o mesmo endereço**. Na arquitetura **distribuída**, cada processador tem a **sua** memória: um mutex ou um `turn` na RAM de uma placa é **invisível** para a outra. As **mensagens** só precisam de um **canal** (enviar e receber: UART, CAN, Ethernet, fila), então funcionam nas três. Revise: [2.5 e 2.6](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c2).

<a id="gf"></a>
## Respostas: Bloco F

**Q29.** (a) **Intercalamento que dá 11:** A: `LDR` (R0 = 10); **troca**; B: `LDR` (10), `ADD` (11), `STR` (**11**); **troca**; A: `ADD` (R0 = 11), `STR` (**11**): perdeu uma atualização. (b) **Dá 12:** A faz `LDR`, `ADD`, `STR` (11) e depois B faz `LDR` (11), `ADD`, `STR` (12). (c) **Race condition:** várias tarefas leem e escrevem um recurso compartilhado e o **resultado final depende do tempo relativo** entre elas (excl 13.24, 13.28). Revise: [2.2](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c2).

**Q30.**

| Tentativa | Defeito | Intercalamento |
|---|---|---|
| 1ª (`turn`) | **alternância forçada** (viola "não impor ordem"); quem não precisa entrar **trava o outro** | P0 sai da SC e passa a vez a P1; se P1 não quer mais entrar, P0 espera para sempre |
| 2ª (`flag` testada antes de levantar) | **sem exclusão mútua** | P0 testa `flag[1]` (false), P1 testa `flag[0]` (false); os dois levantam a flag e entram juntos |
| 3ª (`flag` levantada antes de testar) | **deadlock** | P0 levanta `flag[0]`, P1 levanta `flag[1]`; os dois veem `true` e esperam para sempre |
| 4ª (recuo) | possível **livelock** | as duas recuam e retentam **sincronizadas**: ficam mudando as flags e nunca entram |

Revise: [2.5](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c2).

**Q31.** Viola o requisito de **nenhuma suposição sobre a velocidade relativa**: a solução só funciona se A terminar em menos de 10 ms. Se A for preemptada por uma thread de prioridade maior (ou interrompida), passa de 10 ms e as duas usam o recurso juntas. Revise: [2.3](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c2) (excl 13.25).

**Q32.**

```
lock    MOV     R1, #1
retry   LDREX   R2, [R0]          ; lê a trava e marca o endereço (acesso exclusivo)
        CMP     R2, #0
        BNE     retry             ; já tomada: espera ocupada
        STREX   R3, R1, [R0]      ; tenta gravar 1; R3 = 0 sucesso, 1 falha
        CMP     R3, #0
        BNE     retry             ; falhou: tenta de novo
        BX      LR                ; trava obtida
unlock  MOV     R1, #0
        STR     R1, [R0]          ; libera
        BX      LR
```
**`STREX Rd, Rm, [Rn]`:** `Rd = 0` se gravou, **`1` se falhou** (o `Rd` é o **status**, não o dado). **Falha** quando o monitor de acesso exclusivo perdeu a marca: ocorreu uma **exceção** (interrupção/troca de contexto) entre o `LDREX` e o `STREX`, houve outro `STREX`, ou um `CLREX`. É assim que o Cortex-M resolve o conflito entre threads. Revise: [2.5](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c2) (excl 13.32-13.36).

**Q33.** (a) **Deadlock**. (b) **Livelock** (executando, sem progresso). (c) **Starvation** (inanição). Revise: [2.4](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c2) (excl 13.28).

<a id="gg"></a>
## Respostas: Bloco G

**Q34.**

| Variável | Onde | Compartilhada? |
|---|---|---|
| `K` | `.const` (Flash) | sim, **só leitura**: segura |
| `a` | `.data` (RAM) | **sim** (global com valor inicial) |
| `b` | `.bss` | **sim** |
| `c` | `.bss` | **sim** (`static` global) |
| `p`, `x` | **pilha** da thread | **não** |
| `y` | `.bss` | **SIM**: `static` dentro da função continua em RAM global, compartilhada por todas as chamadas e threads |
| `q` (o ponteiro) | pilha | não |
| os 8 bytes de `*q` | **heap** | sim (quem tiver o ponteiro) |

Revise: [1.1 e 1.3](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c1-mem).

**Q35.** (a) **Compartilham:** código, `.const`, `.data`, `.bss`, heap (e os periféricos). **Exclusivo:** **pilha** e **cópia dos registradores** (conc 13.9). (b) **Processo:** exige **MMU**, **espaço de endereços exclusivo** por tarefa (proteção). **Thread:** **sem MMU**, todas as tarefas **compartilham a memória** (só pilha e registradores são próprios) (conc 13.10). (c) O Cortex-M **não tem MMU**, e a thread é mais leve (menos recursos), por isso cada tarefa é uma thread. Revise: [1.2](../../Compilado/13_Concorrencia_e_Exclusao_Mutua.md#c1-mem).

**Q36.** (a) **RAM global (`.bss`)**. (b) Em uma região alocada de um **byte pool** (aloca e libera durante a execução, ou aloca depois de `tx_kernel_enter`). (c) **Heap**: serve, **desde que o `malloc` execute antes de `tx_kernel_enter()`**. **Nunca local**: a variável vive na pilha da função e **some** quando ela retorna, mas o ThreadX continua usando a estrutura (tx 14.35-14.40). Revise: [3.3](../../Compilado/14_RTOS_e_ThreadX.md#c3-comp).

**Q37.** Ordem: (1) **reset** (o core lê SP e PC do vetor); (2) **`Reset_Handler`** chama **`SystemInit`** (clock, FPU) e salta para **`__main`**; (3) **`__main`** copia `.data`, zera `.bss`, prepara pilha e heap e chama **`main`**; (4) **`main`** (clock, periféricos) chama **`tx_kernel_enter()`** (não retorna); (5) o kernel inicializa e chama **`tx_application_define`** (cria threads e objetos); (6) o **escalonador** começa. O **PendSV** (exceção de menor prioridade) faz a **troca de contexto**: salva os registradores da thread que sai e restaura os da que entra (tx 14.63); o **SVC** é usado para chamadas síncronas ao kernel. Revise: [3.2](../../Compilado/14_RTOS_e_ThreadX.md#c3), [Resumo P1 §17](../../../P1/Resumo_P1.md#s17).

---

## Para consolidar

- Refaça **sem olhar**: **Q2** (RM × EDF), **Q8 e Q9** (Teorema 3), **Q13 e Q14** (inversão e PCP), **Q18** (aplicação ThreadX completa) e **Q26** (cliente-servidor): são os que mais se parecem com questões de prova.
- Cheque sempre: **prioridade 0 é a maior no ThreadX** (número maior é a maior nos slides de escalonamento); **unidades** (pilha em bytes, mensagem em palavras); **Teorema 1 só garante**.
