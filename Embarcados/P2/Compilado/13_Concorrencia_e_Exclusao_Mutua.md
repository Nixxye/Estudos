# Compilado P2: Aula 13 (Concorrência e Exclusão Mútua)

Voltar ao [índice do compilado](README.md). Arquivos: [13](13_Concorrencia_e_Exclusao_Mutua.md) · [14](14_RTOS_e_ThreadX.md) · [15](15_Escalonamento.md) · [Revisão e guia](Revisao_e_Guia.md) · [API do ThreadX](Referencia_API_ThreadX.md)

---

<a id="c1"></a>
## 1. Concorrência (conc 13.2-13.16)

([Resumo P2 §1-2](../Resumo_P2.md#s1))

**Por que (conc 13.3-13.6).** Um sistema embarcado tem atividades com ritmos diferentes. Um único programa sequencial para tudo fica complexo. Divide-se em **tarefas** (uma por atividade) que executam **concorrentemente** e **cooperam**. Cada uma roda em um **processador virtual**; o **RTOS** gerencia o compartilhamento do processador, da memória e dos periféricos.

<a id="c1-mem"></a>
### 1.1 Memória: o que é cada região e quem a enxerga (conc 13.7-13.10)

Esta é a base para entender **por que** existe exclusão mútua: a pergunta é sempre "**esta região é compartilhada entre as threads?**".

**As regiões de um programa em C (conc 13.7).** O slide divide o armazenamento de um programa sequencial em três grupos: **Flash** (CODE: `.text` e `.const`), **RAM** (DATA: `.data` e `.bss`; **HEAP**; **STACK**) e **CPU** (Registers).

| Região | Onde | O que guarda | Quando recebe valor | Quem enxerga (threads) | É recurso compartilhado? |
|---|---|---|---|---|---|
| **`.text`** | Flash | o **código** (instruções) de **todas** as funções e de **todas** as threads | na gravação do programa | **todas** | compartilhada, mas **somente leitura**: não há conflito |
| **`.const`** | Flash | constantes (`const`, strings literais, tabelas fixas) | na gravação do programa | **todas** | compartilhada, **somente leitura**: **segura** |
| **`.data`** | RAM | variáveis **globais e `static`** **com valor inicial** (`int x = 5;`) | o valor inicial é **copiado da Flash para a RAM** antes da `main` ([P1 §17](../../P1/Resumo_P1.md#s17)) | **todas** | **SIM**, leitura e escrita: **precisa de proteção** |
| **`.bss`** | RAM | variáveis **globais e `static`** **sem valor inicial** (valem 0) | **zerada** antes da `main` | **todas** | **SIM**, idem |
| **Heap** | RAM | memória **alocada dinamicamente** (`malloc`/`new`; no ThreadX, o **byte pool**) | em tempo de execução | **todas** (quem tiver o ponteiro) | **SIM**, e o **próprio alocador** precisa ser *thread-safe* |
| **Stack (pilha)** | RAM | variáveis **locais**, **parâmetros**, **endereços de retorno** e registradores salvos | a cada chamada de função | **só a thread dona** | **NÃO** (exclusiva), **uma pilha por thread** |
| **Registradores** | CPU | R0-R12, SP, LR, PC, xPSR | a cada instrução | **só a thread em execução**; ao trocar, o RTOS **salva uma cópia** de cada thread | **NÃO** (cada thread tem a **sua cópia**, `Regs 1..n`) |

**A legenda de cores do slide (conc 13.9):** **azul = compartilhado**; **vermelho = uso exclusivo**. Em azul: **código, constantes, `.data`, `.bss` e heap**. Em vermelho: **pilha e cópia dos registradores** de cada thread.

> "Embora esse compartilhamento permita acesso eficiente a dados compartilhados, **ele não oferece meios de proteção entre as threads**" (conc 13.9, tradução livre). Quem protege o dado compartilhado é o **programador**, com **mutex, semáforo ou mensagens** ([seção 2](#c2)).

**Por que a pilha é exclusiva.** Cada thread tem seu **próprio fluxo de chamadas** (suas funções empilhadas, seus retornos). Se duas threads usassem a mesma pilha, o `PUSH`/`POP` de uma destruiria o da outra. Por isso, na criação de cada thread, o ThreadX recebe uma **área de pilha só dela** (`stack_start` e `stack_size` em **bytes**, tx 14.28).

**Por que os registradores são "exclusivos".** Só existe **um** conjunto físico de registradores na CPU. Mas, a cada **troca de contexto** (conc 13.11-13.12), o RTOS **salva todos na pilha da thread que sai** e **restaura os da que entra**. Assim cada thread tem, logicamente, **os seus** registradores. A thread só percebe que foi interrompida porque o tempo passou, não porque algum valor mudou.

### 1.2 Thread × processo e a memória (conc 13.8-13.10)

| | **Processo** | **Thread** |
|---|---|---|
| Precisa de **MMU**? | **sim** | **não** |
| **Espaço de endereços** | **exclusivo** por tarefa (cada uma "vê" a sua memória) | **um só**: todas as threads enxergam a **mesma** memória |
| **O que é exclusivo** | tudo: código, `.data`, `.bss`, heap, pilha | só **pilha** e **registradores** |
| **O que é compartilhado** | só o que for **combinado explicitamente** pelo SO (mensagens, memória compartilhada) | **código, `.data`, `.bss`, heap**, periféricos |
| **Proteção** | uma tarefa **não consegue** corromper a memória da outra | **nenhuma**: uma thread pode sobrescrever o dado (ou a pilha) de outra |
| **Custo** | maior (troca de contextos de memória, mais RAM) | **menor**: "para simplificar e **reduzir o uso de recursos computacionais**" (conc 13.8) |
| Típico | processadores de aplicação (Cortex-A, desktop) | **microcontroladores** (**Cortex-M**, sem MMU) |

- **Processo** que contém várias threads = **multithreaded**; com uma só = **single-threaded** (conc 13.10).
- **Tarefa é um conceito lógico**: pode ser implementada por **um processo** ou por **uma thread**. **Em MCUs, cada tarefa é uma thread** (conc 13.8). É o nosso caso (TM4C129 = Cortex-M4F).
- 🧩 O Cortex-M tem, opcionalmente, uma **MPU** (Memory Protection Unit, [P1 §7](../../P1/Resumo_P1.md#s7)). Ela permite **restringir o acesso** a regiões (marcar como somente leitura, proibir execução), mas **não cria espaços de endereços separados** como uma MMU. Por isso o Cortex-M continua sendo "threads em um só espaço", com uma proteção extra opcional.

**Consequência para a prova:** no ThreadX (threads, sem MMU) **tudo o que está em `.data`, `.bss` e heap é compartilhado por todas as threads** (e também pelas ISRs). Esse é o **recurso compartilhado** de que a exclusão mútua trata.

### 1.3 Esta variável é um recurso compartilhado? (regra prática) 🧩

**Pergunta-chave:** *mais de uma thread (ou thread e ISR) pode ler e escrever nela?* Se **sim**, e **pelo menos uma escreve**, é recurso compartilhado e **precisa de proteção**.

```c
const int TABELA[4] = {1, 2, 3, 4};   /* .const (Flash): compartilhada, SÓ LEITURA  -> segura          */
int       cont = 5;                   /* .data  (RAM):   compartilhada, leitura/escrita -> PROTEGER   */
int       total;                      /* .bss   (RAM):   compartilhada, leitura/escrita -> PROTEGER   */
TX_QUEUE  filaLeds;                   /* .bss: estrutura de controle global; só via serviços do ThreadX */

void tarefa(ULONG entrada)
{
    int        local = 0;             /* STACK desta thread: EXCLUSIVA -> segura                        */
    static int quantas = 0;           /* .bss (!): "static" local vive em RAM global -> COMPARTILHADA   */
    char      *p = malloc(16);        /* o ponteiro p está na pilha; os 16 bytes estão no HEAP          */

    local++;                          /* seguro: só esta thread enxerga                                 */
    cont++;                           /* RACE CONDITION se outra thread também escrever (LDR/ADD/STR)   */
    quantas++;                        /* idem: static local é compartilhada entre todas as chamadas     */
}
```

| Item | Vive em | Compartilhado? | Como lidar |
|---|---|---|---|
| Variável **global** (`.data`/`.bss`) | RAM global | **sim** | mutex, semáforo, fila ou seção crítica |
| Variável **`static`** (mesmo dentro de uma função) | RAM global | **sim** | idem. **Cuidado:** parece local, mas **não é** |
| Variável **local** (automática) e **parâmetro** | **pilha da thread** | **não** | nada, **desde que o endereço não seja passado a outra thread** |
| Endereço de uma **local** passado a outra thread | pilha de quem passou | passa a ser | **erro grave**: a pilha pode mudar ou sair de escopo; **envie uma cópia** (fila) |
| **Heap** (`malloc`/byte pool) | RAM global | **sim**, se mais de uma thread usa o ponteiro | o **alocador** é *thread-safe* no ThreadX (tx 14.33); **proteja o conteúdo** |
| **Constante** (`const`, literal) | Flash | sim, mas **só leitura** | nada |
| **Registrador de periférico** (GPIO, UART, SysTick...) | endereços de E/S na memória | **sim**: é um **recurso** | **uma thread dona** do periférico ou mutex |
| Variável **compartilhada com uma ISR** | RAM global | **sim** (a ISR interrompe a thread) | `volatile` + proteção (desabilitar interrupção por instantes, ou a ISR **sinaliza** por evento/fila) |
| **Estruturas do ThreadX** (`TX_QUEUE`, `TX_MUTEX`...) | RAM global (`.bss`) | acessadas **só pelos serviços** | os serviços já são **atômicos**; não mexa nos campos |
| **Buffer interno de uma fila** | RAM global (área que você reserva) | **interno** da fila | só `send`/`receive` |

**Periféricos também são recursos compartilhados (conc 13.14-13.15, excl 13.20).** O slide fala em "regiões de memória **ou periféricos**": como os registradores de E/S são mapeados na memória, uma thread configurando a UART e outra escrevendo nela **conflitam** do mesmo modo que dois `contador++`. Por isso, na nossa resolução da Q1 de 2022, **cada periférico (LEDs, resistência) pertence a uma só thread**.

### 1.4 Função **reentrante** × dados compartilhados 🧩

**Reentrante** = pode ser executada **ao mesmo tempo por várias threads** (ou interrompida e chamada de novo) **sem erro**. Como o **código (`.text`) é compartilhado**, **todas** as threads podem estar executando a **mesma função**, cada uma com a **sua pilha**.

- **Reentrante:** usa só **variáveis locais e parâmetros** (pilha), nenhum estado global.
- **Não reentrante:** usa **variável global ou `static`** que guarda estado entre chamadas (ou um periférico sem proteção).
- No Lab 6, a rotina `blink_led` precisava ser **reentrante** (RF2) justamente porque T1, T2 e T3 a chamam: sem estado global modificável.

### 1.5 O que o RTOS faz com a memória (resumo)

| Memória | Quem a reserva | Onde |
|---|---|---|
| **Pilha de cada thread** | **você**, no `tx_thread_create` (`stack_start`, `stack_size` em bytes) | array global (`ULONG pilhaX[256]` em `.bss`) ou byte pool |
| **Estrutura de controle** (`TX_THREAD`, `TX_QUEUE`...) | **você** | **global** (`.bss`), nunca local (tx 14.35-14.36, 14.39) |
| **Área de dados da fila** | **você**, em `tx_queue_create` | array global |
| **Memória dinâmica** | `tx_byte_allocate` / `tx_block_allocate` | **byte pool** (tamanho variável, pode fragmentar) ou **block pool** (blocos fixos) (tx 14.33) |
| **Salvar o contexto** | o RTOS, na troca de contexto | na **pilha da thread** que sai (conc 13.11-13.12) |

**Mensagens evitam compartilhar.** Na fila do ThreadX a mensagem é **copiada** do remetente para a fila e da fila para o receptor (tx 14.60): cada thread fica com a **sua cópia**, em memória **exclusiva** (pilha). Por isso mandar **valores** por fila **não cria recurso compartilhado**; mandar um **ponteiro** passa a ser compartilhamento do dado apontado.

**Detalhes que caem em prova ou em depuração** 🧩:
- **Pilha pequena demais:** a pilha de uma thread não tem proteção (conc 13.9). Se estourar, **corrompe a memória vizinha** (outra pilha ou uma variável global), com sintomas estranhos. Dimensione a pilha para as **locais mais fundas** e a **profundidade de chamadas**.
- **Exceções usam a pilha em uso:** ao aceitar uma interrupção, o hardware empilha **8 registradores** ([P1 §11.7](../../P1/Resumo_P1.md#s11-7)) na pilha **ativa**. Deixe **folga** na pilha de cada thread para esse quadro.
- **ISR × thread:** o **Handler mode usa a MSP**; as threads do RTOS usam a **PSP** ([P1 §8.2](../../P1/Resumo_P1.md#s8)). As duas pilhas são **separadas**.
- **Ao fazer `return` da função de entrada**, a thread **termina** (*Completed*) e **a pilha dela deixa de ser usada** (tx 14.28).

### 1.6 Resumo para decorar

| Pergunta | Resposta |
|---|---|
| O que as threads **compartilham**? | **código, `.const`, `.data`, `.bss`, heap** (e os periféricos) |
| O que é **exclusivo** de cada thread? | **pilha** e **cópia dos registradores** |
| Por que é "recurso compartilhado"? | porque várias threads **leem e escrevem** o mesmo endereço, e **nada protege** (conc 13.9) |
| Thread × processo? | processo = **MMU**, espaço **exclusivo**; thread = **sem MMU**, memória **compartilhada** (conc 13.10) |
| Local × global × `static`? | local = **pilha** (exclusiva); global e `static` = **RAM global** (compartilhada) |
| Constante em Flash? | compartilhada, **só leitura**: **segura** |
| Heap? | **compartilhado**; o alocador do ThreadX é *thread-safe* |
| Como proteger? | **mutex**, **semáforo**, **desabilitar interrupções**, **mensagens** ([seção 2](#c2)) |
| O que a MPU faz? | restringe regiões; **não** cria espaços separados (🧩) |

**Autoteste da seção:**
1. *Duas threads fazem `contador++` em uma global. Por que pode dar errado?* `LDR/ADD/STR` pode ser interrompido; uma atualização se perde (excl 13.24).
2. *Uma variável `static int n` dentro de uma função é compartilhada?* **Sim**: vive em `.data`/`.bss`.
3. *Uma variável local `int x` é compartilhada?* **Não**: vive na pilha da thread, exceto se seu endereço for passado a outra thread.
4. *Por que uma thread tem pilha própria e as demais regiões são comuns?* A pilha guarda o **fluxo de chamadas** de cada thread; código e dados globais são **a aplicação** que todas as threads compartilham (conc 13.8-13.9).
5. *Um processo e uma thread diferem em quê, quanto à memória?* Processo tem **espaço de endereços exclusivo** (precisa de MMU); thread **compartilha** tudo, exceto pilha e registradores (conc 13.10).
6. *Mandar um `int` por fila cria compartilhamento? E um ponteiro?* Um `int` é **copiado**: não; um **ponteiro** compartilha o dado apontado: **sim**.

### 1.7 Troca de contexto, preempção e prioridade (conc 13.11-13.16)

**Troca de contexto (conc 13.11-13.12).** (1) A executa; (2) **registradores salvos na pilha de A**; (3) o RTOS escolhe B pela **política de escalonamento**; (4) estado de B **restaurado da pilha de B**. No Cortex-M com ThreadX é a exceção **PendSV** (tx 14.63).

**Preemptivo × cooperativo (conc 13.13).** Preemptivo: o RTOS retoma o controle a qualquer momento (tarefa de maior prioridade fica pronta). Cooperativo: só quando a tarefa libera.

**Prioridade (conc 13.13).** O escalonador preemptivo por prioridade interrompe a tarefa atual quando uma de **maior prioridade** fica pronta; depois a preemptada retoma de onde parou.

**Cuidados (conc 13.14-13.16).** Tarefas independentes só precisam de escalonamento. Se **compartilham recursos**, é preciso **acesso exclusivo** e evitar **deadlock** e **inversão de prioridade**. **Quatro problemas** do ambiente multitarefa: **comunicação**, **sincronização**, **exclusão mútua** e **escalonamento**.

<a id="c1-dead"></a>
### 1.8 Deadlock e inversão de prioridade, explicados

Os slides apenas **citam** os dois riscos (conc 13.14), mas eles caem em prova (o deck de escalonamento trata de ambos: sch 15.32-15.37). A explicação abaixo parte de **por que acontecem**. As soluções completas (PIP e PCP) estão em [4.12](15_Escalonamento.md#c4-recursos) e o passo a passo de desenho em [G3](Revisao_e_Guia.md#g3).

**Os dois nascem do mesmo ponto:** uma tarefa **espera por um recurso** (mutex, semáforo) que **outra tarefa segura**. O que muda é **quem está atrapalhando quem**.

#### Deadlock (impasse): todas esperam para sempre

**Ideia.** Duas ou mais tarefas ficam **bloqueadas**, cada uma esperando um recurso que **só outra dessas tarefas poderia liberar**. Como **nenhuma** avança, **nenhuma** libera, e o impasse não se desfaz sozinho. (Analogia: dois carros frente a frente em uma rua estreita, cada um esperando o outro dar ré.)

**Exemplo com dois mutexes (S1 e S2):**

```c
/* Tarefa A (prioridade menor)          Tarefa B (prioridade maior) */
tx_mutex_get(&S1, TX_WAIT_FOREVER);     tx_mutex_get(&S2, TX_WAIT_FOREVER);
tx_mutex_get(&S2, TX_WAIT_FOREVER);     tx_mutex_get(&S1, TX_WAIT_FOREVER);
/* seção crítica */                     /* seção crítica */
tx_mutex_put(&S2); tx_mutex_put(&S1);   tx_mutex_put(&S1); tx_mutex_put(&S2);
```

Sequência que trava (`#` executando, `@` dentro de uma seção crítica, `p` pronta mas sem CPU, `b` **bloqueada**; um caractere por unidade de tempo):

```
t:  0123456789
A:  #@pp@bbbbb       A pega S1 (t=1); é preemptada por B; volta e tenta S2 em t=5 → bloqueia
B:    #@bbbbbb       B chega em t=2, pega S2 (t=3), tenta S1 em t=4 → bloqueia
                     A espera S2 (que B segura). B espera S1 (que A segura). = DEADLOCK
```

(Esta é a mesma situação da figura do slide sch 15.32: τa pega S1, τb pega S2, e cada uma pede o recurso da outra.)

**As 4 condições** (todas precisam valer ao mesmo tempo; se **uma** deixar de valer, não há deadlock):

| Condição | No exemplo |
|---|---|
| **Exclusão mútua** | só uma tarefa por vez segura cada mutex |
| **Posse e espera** | A segura S1 **e pede** S2 |
| **Sem preempção do recurso** | ninguém tira S1 de A à força |
| **Espera circular** | A espera B, e B espera A |

**Como evitar**
- **Mesma ordem** de aquisição em todas as tarefas (todas pegam S1 e depois S2): quebra a espera circular. É a solução mais barata.
- **Timeout** no `tx_mutex_get` (em vez de `TX_WAIT_FOREVER`); se estourar, **solta o que já tem** e tenta de novo.
- Pegar **todos os recursos de uma vez** (ou nenhum) e **evitar aninhar** mutexes.
- **PCP** (e ICPP): evitam deadlock **por construção** (sch 15.36). O PIP **não** evita (o exemplo acima trava com herança também).

**Sintoma:** as tarefas envolvidas ficam *Suspended* para sempre, **não consomem CPU** e **nada no código acusa erro**: o sistema "para" naquela parte.

#### Inversão de prioridade: a de alta prioridade espera quem não deveria

**Primeiro, o que é normal.** Se uma tarefa **H** (alta prioridade) precisa de um recurso que a tarefa **L** (baixa) está usando, H **espera** L terminar a seção crítica. Isso se chama **bloqueio** e é **inevitável** com exclusão mútua, e **curto** se a seção crítica for curta.

**O problema (inversão).** Durante essa espera, uma tarefa **M** de prioridade **média** (que **nem usa o recurso**) fica pronta e, por ter prioridade maior que L, **preempta L**. Agora L **não consegue terminar a seção crítica**, então **H continua esperando, só que agora por M**. Uma tarefa de prioridade **média** está atrasando uma de prioridade **alta**: as prioridades se **inverteram**. É a definição do professor (sch 15.34):

> *Priority inversion* é um cenário em que uma tarefa de **prioridade menor, que NÃO usa o recurso compartilhado**, está **atrasando** a execução de uma tarefa de prioridade maior.

**Exemplo** (L prioridade 1, M prioridade 2, H prioridade 3; **número maior = prioridade maior**, como no deck `sch`). L: executa 1, pega S, executa 3 dentro de S, solta, executa 1. M (chega em t=2): executa 4, sem usar S. H (chega em t=3): executa 1, pega S, executa 1 dentro de S, solta, executa 1.

```
SEM PROTOCOLO               t: 012345678901
                            L: #@ppppp@@pp#
                            M:   #p###
                            H:    #bbbbb@#     H bloqueia de t=4 a t=8 e termina em t=11 (R = 8)
                                               M executa em 4, 5 e 6 enquanto H espera = INVERSÃO
```

Passo a passo: L pega S (t=1); M chega (t=2) e preempta L; H chega (t=3), executa e **tenta S em t=4: bloqueia**; quem executa então? **M** (prioridade 2 > L), em t=4, 5, 6. Só em t=7 L volta, termina a seção crítica em t=8 e H prossegue. **H esperou 5 unidades; 3 delas foram "culpa" de M.**

**Por que é perigoso:** o bloqueio **não tem limite**: se houver **várias** tarefas médias, H espera **todas**. Em tempo real, H **perde o prazo** sem que a tarefa que a atrasa tenha qualquer relação com o recurso. (Caso real: em 1997 o robô **Mars Pathfinder** reiniciava repetidamente por inversão de prioridade; foi corrigido ligando a **herança de prioridade** no mutex.)

**Como resolver: herança de prioridade (PIP, sch 15.35).** Enquanto H espera S, **a dona L herda a prioridade de H**. Assim M **não preempta** L, e L termina a seção crítica logo:

```
COM HERANÇA (PIP)           t: 012345678901
                            L: #@pp@@ppppp#    L executa em t=4,5 com a prioridade 3 herdada de H
                            M:   #ppppp###     M passa a esperar
                            H:    #bb@#        H bloqueia só em 4 e 5 e termina em t=8 (R = 5)
```

O bloqueio de H cai de 5 para **2** unidades (só o que faltava da seção crítica de L). **Custo:** as tarefas que não usam o recurso (M) são **atrasadas** (M termina em 11, e não em 7). O **PCP** (sch 15.36) vai além: limita o bloqueio a **uma vez** e **evita deadlock**.

**No ThreadX (tx 14.32, 14.54-14.55):** `tx_mutex_create(&m, "m", TX_INHERIT)` liga a herança (PIP); `TX_NO_INHERIT` não. O **semáforo não tem dono**, então **não pode herdar** prioridade: **use mutex para exclusão mútua**. No seu **Lab 6** os cenários **d** (sem herança: T1 perde o prazo, R1 = 1,10 s) e **e** (com herança: R1 = 0,60 s) mostram exatamente isso ([Resumo_Labs](../../Resumo_Labs.md)).

#### Comparação

| | **Deadlock** | **Inversão de prioridade** |
|---|---|---|
| O que acontece | tarefas **bloqueadas para sempre** | tarefa de alta prioridade **atrasada** por uma de prioridade menor |
| Termina sozinho? | **não** | **sim**, quando a tarefa de menor prioridade termina (mas pode ser tarde demais) |
| Quantos recursos? | **dois ou mais** (espera circular) | **um** já basta |
| Quem atrapalha | as próprias tarefas bloqueadas, umas às outras | uma tarefa **que nem usa o recurso** (M) |
| Consequência | o sistema (parte dele) **para** | **perda de prazo** (sistema segue funcionando) |
| Solução | **ordem** de aquisição, timeout, PCP/ICPP | **herança de prioridade** (PIP) ou PCP |
| ThreadX | evitar por projeto (sem proteção nativa) | `TX_INHERIT` |

**Perguntas de revisão**
1. *Uma tarefa de alta prioridade esperando uma de baixa dona do mutex é inversão de prioridade?* **Não**, é **bloqueio** normal. Só é **inversão** quando uma tarefa **que não usa o recurso** a atrasa (sch 15.34).
2. *A herança de prioridade resolve o deadlock do exemplo dos dois mutexes?* **Não**: as duas ficam bloqueadas, e herdar prioridade não libera nenhum mutex.
3. *Por que o semáforo não serve para evitar inversão?* Não tem **dono**; sem saber quem o segura, não há a quem passar a prioridade.
4. *Qual a regra mais simples para evitar deadlock?* **Todas as tarefas pegam os mutexes na mesma ordem.**

---

<a id="c2"></a>
## 2. Exclusão mútua (excl 13.17-13.51)

([Resumo P2 §3-5](../Resumo_P2.md#s3))

### 2.1 Conceitos (excl 13.20-13.23)

- **Recurso compartilhado:** dado, dispositivo ou região de memória usada por várias tarefas.
- **Exclusão mútua:** só **uma** tarefa por vez usa o recurso; a outra **espera**.
- **Seção crítica (SC):** trecho de código que acessa o recurso.

### 2.2 Condição de corrida (excl 13.24)

Incrementar um contador compartilhado são 3 instruções: `LDR`, `ADD`, `STR`. Se a troca de contexto ocorrer entre elas, **uma atualização se perde** (contador 5, duas tarefas incrementam, resultado 6 em vez de 7). **Race condition**: o resultado depende do **tempo relativo** entre as tarefas.

### 2.3 Requisitos e formalização (excl 13.25-13.27)

1. Nenhuma outra tarefa na SC ao mesmo tempo.
2. Não atrasar quem quer entrar se **ninguém** usa o recurso.
3. SC de tempo **finito**.
4. **Nenhuma suposição** sobre velocidade relativa.
5. Evitar **deadlock, livelock, starvation** e **não impor ordem** ("revezar").

Lamport: tarefa = sequência de seções não críticas e críticas; nenhum par de SCs concorrentes; sem deadlock; **toda tarefa que tenta entrar eventualmente entra** (justiça; a mais forte é a fila FCFS).

### 2.4 Glossário (excl 13.28), decorar

| Termo | Significado |
|---|---|
| **Operação atômica** | sequência indivisível |
| **Deadlock** | tarefas **bloqueadas** esperando umas pelas outras |
| **Livelock** | tarefas **executando**, sem trabalho útil |
| **Starvation** | uma tarefa pronta é **sempre adiada** |
| **Race condition** | resultado depende do tempo relativo |

### 2.5 Soluções (excl 13.29-13.44)

| Solução | Observação |
|---|---|
| **Desabilitar interrupções** (excl 13.31) | só 1 CPU; atrasa tudo; tarefa que trava, trava o sistema; muitos RTOS proíbem |
| **Instruções atômicas** (excl 13.32-13.36) | test-and-set, `SWAP`; no Cortex-M **`LDREX`/`STREX`**: `STREX Rd` = **0 sucesso, 1 falha**; o monitor de acesso exclusivo remove a marca em `CLREX`, em qualquer `STREX` ou em **exceção** |
| **Semáforo / mutex** (excl 13.39) | NCS → `get` → CS → `put`; no ThreadX `tx_mutex_get/put` |
| **Software puro** (excl 13.40-13.43) | 4 tentativas que **falham** e **Peterson** que funciona |
| **Monitor** (excl 13.44) | todas as rotinas do recurso num módulo, protegido por semáforo |
| **Mensagens** (excl 13.45-13.51) | servem às 3 arquiteturas (inclusive distribuída) |

**As 4 tentativas que falham (excl 13.40-13.42):**

| Tentativa | Falha |
|---|---|
| 1ª `turn` | **alternância forçada**; quem não precisa mais entrar trava o outro |
| 2ª `flag`, testa antes de levantar | **sem exclusão mútua**: os dois veem `false` e entram |
| 3ª levantar a flag antes de testar | **deadlock**: os dois esperam para sempre |
| 4ª recuar (*back-off*) | possível **livelock** |

**Peterson (excl 13.43):**

```c
flag[0] = true; turn = 1; while (flag[1] && turn == 1) ; /* SC */ flag[0] = false;   /* P0 */
flag[1] = true; turn = 0; while (flag[0] && turn == 0) ; /* SC */ flag[1] = false;   /* P1 */
```

`flag` = interesse; `turn` = desempate (quem escreveu por último cede). Só para **2 tarefas** 🧩.

<a id="c2-msg"></a>
### 2.6 Comunicação por mensagens (excl 13.45-13.51)

| Tipo | Funcionamento | Estados (slide) |
|---|---|---|
| **Assíncrona** (excl 13.46) | remetente **não espera**; a mensagem vai para uma fila (`put`); o receptor pega quando quiser | receptor *Blocked on Receive* se a fila está vazia |
| **Síncrona** (excl 13.47) | só troca quando **as duas querem** (encontro); dados vão **direto** | quem chega primeiro: *Blocked on Receive* ou *Blocked on Send* |
| **Send-Receive-Reply** (excl 13.48) | `Send` e `Receive` **bloqueantes**; o remetente fica **bloqueado até o `Reply`** | A: Running → *Receive* → **Blocked on Receive**; B envia (*Send*) → **Blocked on Send**; A responde (*Reply*) → B volta a *Ready* |
| **Sequencialização** (excl 13.49) | várias tarefas remetentes enviam para a **caixa de entrada** de **uma** tarefa receptora, que processa **uma mensagem por vez** | serializa os acessos sem mutex |
| **Cliente-servidor** (excl 13.50) | evolução do **monitor**: o **servidor** (tarefa receptora) **encapsula o recurso compartilhado**; os clientes **enviam mensagem**; o servidor **responde** com o resultado | desenho: remetentes (elipses) → fila → tarefa receptora com o recurso dentro |

Primitivos de sincronização (excl 13.51, Stallings): semáforo contador, binário, **mutex** (quem trava, destrava), variável de condição, monitor, **event flags** (um bit por evento; AND/OR), mailbox/mensagens, spinlock.
