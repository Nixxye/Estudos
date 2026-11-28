# Compilado P2: Aula 15 (Escalonamento)

Voltar ao [índice do compilado](README.md). Arquivos: [13](13_Concorrencia_e_Exclusao_Mutua.md) · [14](14_RTOS_e_ThreadX.md) · [15](15_Escalonamento.md) · [Revisão e guia](Revisao_e_Guia.md) · [API do ThreadX](Referencia_API_ThreadX.md)

---

<a id="c4"></a>
## 4. Escalonamento (sch 15.1-15.52)

O deck tem duas seções, anunciadas no sumário (sch 15.1): **Seção 1, tarefas independentes, preemptivas e periódicas** (sch 15.19) e **Seção 2, tarefas que compartilham recursos** (sch 15.30). Os tópicos do sumário: Real-Time Systems, **Gantt Notation**, **Static Scheduling**, **Dynamic Scheduling**, **Scheduling with Blocking**. Referências do professor (sch 15.2): dissertação de mestrado de João Luiz Luguesi (2006) e **Sha, Rajkumar, Lehoczky, *Priority Inheritance Protocols*, IEEE Trans. Computers, 1990**.

### 4.1 Sistemas de tempo real (sch 15.3-15.4)

Sistema cuja **correção depende não só do resultado lógico**, mas do **instante físico** em que ele é produzido. Interage com um ambiente e deve reagir a estímulos **dentro de limites de tempo ditados pelo ambiente** (plantas químicas, ferrovias, automóveis, equipamentos médicos).

Classificação pelo **valor de um resultado atrasado** (sch 15.4, figuras valor × tempo):

| Tipo | Resultado atrasado | Curva |
|---|---|---|
| **Hard** | consequências **graves** (acidente) | cai a zero (ou pior) no prazo |
| **Firm** | **sem valor** | cai a zero no prazo |
| **Soft** | **valor decrescente** | decai gradualmente |

<a id="c4-gantt"></a>
### 4.2 Notação Gantt e definições (sch 15.6-15.7)

**Diagrama de Gantt do professor (sch 15.6):** cada **tarefa** (τ) é uma linha; o eixo horizontal é o **relógio** (ticks). Elementos:

| Elemento | Símbolo |
|---|---|
| **Ativação do job** | seta ▼ no instante de liberação |
| **Ativação imediata após o tick** | seta com defasagem (o RTOS só percebe no tick) |
| **Prioridade corrente** | número dentro do bloco de execução |
| **Deadline** (prazo) | **traço vermelho** |
| **Fim do job** | **bolinha** ● |
| **Jitter por escalonamento** | espaço entre a ativação e o início |
| **job** | **cada execução de uma tarefa** |

**Cores/legenda (sch 15.6):**

| Cor | Estado |
|---|---|
| **amarelo** | executando |
| **laranja** | executando em **seção crítica de S1** |
| **verde (escuro)** | executando em **seção crítica de S2** |
| **cinza** | **suspensa por preempção** |
| **laranja claro** | **bloqueada porque S1 está em uso** |
| **verde claro** | **bloqueada porque S2 está em uso** |
| **ciano (azul claro)** | **suspensa por tarefa de prioridade menor** (efeito da herança de prioridade) |
| **rosa** | **suspensa por tempo ou jitter** |

(Leitura da legenda e das figuras sch 15.33-15.37: laranja e verde são os blocos "dentro da seção crítica".)

**Definições (sch 15.7):**

| Símbolo | Nome |
|---|---|
| **T** | **período** |
| **D** | **prazo relativo** (*relative deadline*) |
| **C** | **tempo total de computação** |
| **C_{i,s}** | tempo de τ_i **executando usando o recurso S** |
| **R_i** | **tempo de resposta** nesta ativação (da ativação ao fim do job) |
| **I** | **interferência** (tempo suspensa por preempção de tarefas de maior prioridade) |
| **B** | **tempo bloqueada** (por recurso em uso por tarefa de menor prioridade) |

Na figura, R_i inclui a interferência I, o bloqueio B e o tempo de execução C. É preciso **R_i ≤ D**.

### 4.3 Classificação das tarefas (sch 15.8, 15.43-15.44)

| Tipo | Característica | Como entra na análise (sch 15.44) |
|---|---|---|
| **Periódica** | ativada a cada **período T** | usar o **período** |
| **Esporádica** | chega em instantes imprevistos, com **intervalo mínimo T_min** entre jobs | usar o **tempo mínimo entre jobs** |
| **Aperiódica** | sem limite de chegada | usar um **servidor aperiódico** |

**Sempre o pior caso (sch 15.43):** metáfora da freada. Parar um carro a 100 km/h exige 85 m, 112 m ou 69,5 m conforme a condição; o projeto usa **o pior caso**. "Mesmo em sistemas de tempo real."

### 4.4 Preemptivo × não preemptivo (sch 15.9)

Figura com 3 tarefas (τ_a de maior prioridade): τ_c começa em 13, τ_b chega em 16, τ_a em 19.
- **Preemptivo:** cada chegada de prioridade maior **tira a CPU** (τ_c é suspensa em 16 e só termina em 24; τ_b é suspensa em 19).
- **Não preemptivo:** τ_c **vai até o fim** (18); τ_b e τ_a **esperam** (ciano: "suspensa por tarefa de menor prioridade") e entram depois.

<a id="c4-isr"></a>
### 4.5 Estruturas de programa, ISR e IST (sch 15.10-15.12, 15.51)

**Três estruturas (sch 15.10, 15.12):** *Simple Loop* (segmentos em sequência), *Loop and ISRs* (laço principal + ISRs) e **RTOS** (segmentos como tarefas com ISRs).

**Planejando uma ISR (sch 15.10):** tempo de execução **o menor possível**. Deve: **salvar dados voláteis** (portas de E/S, canais de comunicação, dados analógicos), **interagir com o periférico** para informar que o pedido foi atendido, **encaminhar dados** para processamento de menor prioridade, **sinalizar** a ocorrência de eventos. Deve **evitar:** funções longas de biblioteca e chamadas ao RTOS que **poderiam ser adiadas**.

**IST, Interrupt Service Thread (sch 15.11, 15.51):** para reduzir ainda mais o tempo da ISR, **adia-se o serviço** para uma **thread de alta prioridade**.

| | ISR | IST |
|---|---|---|
| Modo | **Handler** mode (prioridade mais alta) | **Thread** mode |
| Faz | o **mínimo**: salva dado volátil e informa a ocorrência | o **processamento** do dado recebido |
| Prioridade | do NVIC | **nível adequado** de prioridade de tarefa |
| Análise de escalonabilidade | considerada **como tarefa** | **escalonável** e **considerada** na análise |

Benefícios da IST (sch 15.11): ISR mínima; outras ISRs/exceções **não são atrasadas**; a IST roda numa prioridade que **garante o tempo de resposta**; a IST pode **suspender** e acessa **mais serviços do RTOS** que uma ISR.

### 4.6 Round Robin (sch 15.13)

Tarefas prontas ficam numa fila; cada uma executa no máximo **um quantum T_q** e vai para o **fim da fila**. Figura: τ1 e τ2 liberadas em 50 ms, τ3 em 100 ms; as tarefas alternam em fatias de T_q. **Sem garantia de prazo.** No ThreadX: threads de **mesma prioridade** com **time-slice** (tx 14.29).

### 4.7 Executivo cíclico, escalonamento estático (sch 15.14)

**Tabela pré-calculada** repetida a cada **major cycle** (hiperperíodo, mínimo múltiplo comum dos períodos), dividido em **minor cycles** (quadros). A figura mostra 3 tarefas num major cycle de 12 ms, com a tarefa menos frequente (τ3) **fatiada** em 4 pedaços (1) a (4) ao longo do ciclo. **Determinístico**, sem preempção dinâmica; **rígido** (mudar uma tarefa refaz a tabela).

### 4.8 EDF, Earliest Deadline First, escalonamento dinâmico (sch 15.15)

**Prioridade dinâmica**: executa a tarefa com o **prazo absoluto mais próximo**. A figura mostra 3 jobs com prazos (traços vermelhos): τ2 (prazo 23) **preempta** τ3 (prazo 26) em 16; τ1 (liberada em 18, prazo 25) só executa em 21, depois de τ2, e **antes** de τ3 retomar. Para D = T o **teste exato é `U ≤ 1`** 🧩 (Liu & Layland; o slide de homework 15.25 pergunta se o conjunto é escalonável por EDF).

### 4.9 LLF, Least Laxity First (sch 15.16)

**Prioridade dinâmica**: executa a tarefa com **menor folga** (*laxity* L_i). A figura mostra a **resposta estimada** (o instante em que o job terminaria) e a **laxity L_i** = distância entre essa resposta estimada e o **prazo**. Em fórmula: `L = (prazo absoluto − instante atual) − tempo de execução restante`.

### 4.10 Prioridade fixa: HPF, RMA e DMA (sch 15.17-15.20)

**Highest Priority First (sch 15.17):** executa a tarefa **pronta de maior prioridade**. Como alocar prioridades:
- pela **"importância"** da tarefa;
- **RMA** (*Rate Monotonic Analysis*), prioridades **estáticas**;
- **DMA** (*Deadline Monotonic Analysis*): o slide escreve "Dynamic Priorities"; na literatura o DM também é de prioridade **fixa** (prazo menor = prioridade maior). 🧩 Trate como "prioridade pelo prazo".

**RMA (sch 15.20):** procedimento de alocação de **prioridades estáticas** que dá **maior prioridade às tarefas de maior taxa, isto é, menor período**. **Só vale para tarefas periódicas.**

**Exemplo HPF (sch 15.18)**, notação "**números maiores = prioridade maior**":

| Tarefa | T | C | P |
|---|---|---|---|
| τ1 | 3 | 1 | 3 |
| τ2 | 5 | 1 | 2 |
| τ3 | 11 | 5 | 1 |

O conjunto **não é escalonável** com HPF de prioridades estáticas por RMA: τ3 **perde o prazo** (o job liberado em 12 termina em 24, prazo 23; no slide a falha aparece marcada).

<a id="c4-rma"></a>
### 4.11 Escalonabilidade com RMA: Teoremas 1, 2 e 3 (sch 15.19-15.29)

Hipóteses da Seção 1 (sch 15.19): tarefas **independentes, preemptáveis e periódicas**, um processador.

**Teorema 1, Liu & Layland (sch 15.21):** para *n* tarefas independentes, preemptáveis e periódicas, com prioridades por RMA, uma **condição suficiente** é:

```
U = Σ (C_i / T_i)  ≤  n · (2^(1/n) − 1)
```

**Observação do slide:** é **suficiente, não necessária**: quem **falha** no teste **ainda pode ser escalonável**.

Gráfico U(n) × n (sch 15.22): decresce de 1,00 (n=1) para **0,693** (ln 2) quando n → ∞. Valores: n=1: 1,000; 2: 0,828; **3: 0,780**; 4: 0,757; 5: 0,743; 10: 0,718; 20: 0,705; ∞: 0,693. O gráfico tem 3 regiões: acima de 1,0 (**N**: não escalonável), entre a curva e 1,0 (**H**, inconclusivo) e abaixo da curva (**P**, escalonável). (A leitura das letras é minha.)

**Teorema 2, Liu & Layland (sch 15.23):** com prioridades por RMA, se **cada tarefa termina sua primeira execução antes do prazo quando todas são liberadas simultaneamente**, o sistema é **escalonável**. Usa-se uma **solução gráfica**: desenhar o Gantt a partir do instante crítico e conferir o primeiro prazo de cada tarefa.

**Exemplo (sch 15.24)**, o conjunto de sch 15.18: **Teo 1:** `1/3 + 1/5 + 5/11 = 0,9878` (> 0,780: **não conclui**). **Teo 2:** o Gantt mostra que τ3 **perde o primeiro prazo**.

**Teorema 3, caracterização exata do RMA (sch 15.26)** (🧩 atribuído a Lehoczky, Sha e Ding, 1989): um conjunto de *n* tarefas periódicas independentes, escalonadas por RM, **sempre cumpre seus prazos, para qualquer fase**, **se e somente se**:

```
∀ i, 1 ≤ i ≤ n :    min          Σ_{j=1}^{i}  C_j · (1 / (l·T_k)) · ⌈ l·T_k / T_j ⌉   ≤  1
                (k,l) ∈ R_i

R_i = { (k,l) | 1 ≤ k ≤ i , l = 1, …, ⌊ T_i / T_k ⌋ }
```

(tarefas numeradas por **período crescente**, τ1 = menor período.)

**Como aplicar (sch 15.28-15.29):** para cada tarefa *i*, liste os pares (k,l) de R_i; para cada um calcule a soma; pegue o **mínimo**. Se o mínimo é **≤ 1 para todas as tarefas**, o sistema é escalonável.

**Exemplo do slide** (os tempos incluem a troca de contexto):

| Tarefa | C (ms) | T (ms) | U |
|---|---|---|---|
| τ1 | 38 | 100 | 0,380 |
| τ2 | 40 | 150 | 0,267 |
| τ3 | 100 | 350 | 0,286 |
| Total | | | 0,933 |

| i | Pares (k,l) | Resultados | Mínimo |
|---|---|---|---|
| 1 | (1,1) | 0,38 | **0,38** ✓ |
| 2 | (1,1), (2,1) | 0,78 ; 0,7733 | **0,7733** ✓ |
| 3 | (1,1), (1,2), (1,3), (2,1), (2,2), (3,1) | 1,78 ; 1,28 ; 0,98 ; 1,44 ; 0,98 ; 1,06 | **0,98** ✓ |

Conclusão do slide: **escalonável**. ⚠ **Erro de conta no slide (sch 15.29):** na linha (2,2) o slide escreve **0,96**, mas o valor correto é **0,98**, igual ao de (1,3), porque os dois têm **l·T_k = 300 ms**. O mínimo correto é **0,98** (não muda a conclusão). Pontos (k,l) com o **mesmo l·T_k** dão **o mesmo resultado**.

🧩 **Interpretação:** `t = l·T_k` são os instantes de liberação das tarefas de maior prioridade ("pontos de escalonamento"); a soma é a **fração de [0, t] que as tarefas 1..i exigem**. Se para **algum** t a demanda cabe (≤ 1), a tarefa *i* cumpre o primeiro prazo. Por isso basta **um** ponto com resultado ≤ 1: não precisa calcular todos.

<a id="c4-recursos"></a>
### 4.12 Recursos compartilhados: deadlock, inversão, PIP e PCP (sch 15.30-15.37)

**Seção 2 (sch 15.30-15.31):** tarefas que **compartilham recursos** (semáforos/mutex); tema: **inversão de prioridade**.

**Deadlock (sch 15.32).** Figura: τa (prio 1) pega **S1** em 13; τb (prio 2) chega em 15, pega **S2** e tenta **S1** (bloqueada); τa tenta **S2** (bloqueada). **Deadlock** a partir de 20.

**Inversão de prioridade (sch 15.33-15.34).** Definição do professor:

> **Priority inversion** is a scenario where a **lower priority task, NOT using a shared resource, is holding the execution of a higher priority task.**

Figura (sch 15.33): 4 tarefas (prioridades τ1=4 … τ4=1) e dois recursos. τ4 (menor prioridade) segura **S1**; τ1 (maior) chega e **bloqueia em S1** (laranja claro); enquanto isso τ2 e τ3, de prioridade **média e que não usam S1**, executam e **atrasam τ4**, que por isso demora a soltar S1. τ1 espera por tarefas que **não têm relação com o recurso**.

**PIP, Priority Inheritance Protocol (sch 15.35).** A tarefa que **segura** o recurso **herda a prioridade** da tarefa de maior prioridade que está bloqueada nele. Na figura, durante 17 a 20, τ4 executa em S1 com a prioridade 4 de τ1 (rótulo "4"), e τ2 e τ3 ficam **ciano** (suspensas por tarefa de menor prioridade). Ao soltar, τ4 volta a prioridade 1. O bloqueio de τ1 passa a ser **limitado**.

**PCP, Priority Ceiling Protocol (sch 15.36).** Regras do slide:

1. Cada semáforo recebe um **teto de prioridade estático** (*priority ceiling*): a **maior prioridade** entre as tarefas que o acessam.
2. O **teto do sistema** é **dinâmico** e igual ao **maior teto** entre os semáforos **atualmente travados**.
3. Uma tarefa só pode **adquirir** um semáforo (entrar na seção crítica) se sua prioridade for **estritamente maior (>)** que o teto do sistema **OU** se for a tarefa que **definiu** o teto atual do sistema.
4. Se a condição 3 é **falsa**, a tarefa **bloqueia** e a tarefa que segura o semáforo **herda a sua prioridade**.

Objetivo (citação de Sha et al. no slide): **evitar a formação de deadlocks e de bloqueio em cadeia** (*chained blocking*). Exemplo (sch 15.37): linha "**system ceiling**" no topo (valores 0, 4, 4, 4, 0, 4, 0 ao longo do tempo) indicando o teto vigente.

| | **PIP** | **PCP** |
|---|---|---|
| Quando há bloqueio | **só se o recurso está ocupado** | também com o recurso **livre**, se a prioridade não supera o teto do sistema |
| Herança | sim | sim |
| Deadlock | **não evita** 🧩 (o slide 15.32 só mostra o cenário de deadlock; que o PIP não o impede é dedução/literatura. O slide 15.36 só diz que o **PCP** tem o objetivo de evitá-lo) | **evita** (sch 15.36) |
| Bloqueio em cadeia | **ocorre** (figura do PIP, sch 15.35: τ1 é bloqueada em 17-20 por τ4 e de novo em 21-22 por τ2) | **evita** (sch 15.36-15.37) |
| Precisa dos tetos? | não | **sim** (estáticos) |

<a id="c4-bloq"></a>
### 4.13 Escalonabilidade com bloqueio (sch 15.38-15.42)

Perguntas do slide 15.38: como avaliar a escalonabilidade quando as tarefas sofrem **bloqueio**? como tratar **tarefas não periódicas**?

**B_i** = **tempo que a tarefa i fica bloqueada por uma tarefa de menor prioridade** (pior caso). Nos exemplos o B_i **é dado**.

**Teorema 4 (sch 15.39), RM + PCP, condição suficiente:**

```
C1/T1 + … + Cn/Tn  +  max( B1/T1 , … , B_{n-1}/T_{n-1} )   ≤   n · (2^(1/n) − 1)
```

**Caracterização exata do RMA com bloqueio (sch 15.40), "Theorem 18" de Sha et al.:** com PCP, as tarefas são escalonáveis (qualquer fase) **se e somente se**, ∀ i, 1 ≤ i ≤ n:

```
 min        [   Σ_{j=1}^{i-1}  U_j · (T_j / (l·T_k)) · ⌈ l·T_k / T_j ⌉   +   C_i / (l·T_k)   +   B_i / (l·T_k)   ]   ≤  1
(k,l)∈R_i
```

com R_i = { (k,l) | 1 ≤ k ≤ i, l = 1, …, ⌊T_i/T_k⌋ } (o mesmo do Teorema 3) e B_i = pior bloqueio de τ_i. **O que muda em relação ao Teorema 3: soma-se `B_i / (l·T_k)` ao termo da própria tarefa i.** **O B é o de cada tarefa** (não só o da de maior período): cada τ_i usa o seu B_i na sua própria conta; a de menor prioridade tem B = 0. Na forma de numerador: `S(t) = [ Σ_{j<i} C_j·⌈t/T_j⌉ + C_i + B_i ] / t`. (Para a última tarefa, de menor prioridade, B = 0.)

**Exemplo (sch 15.41-15.42)**, mesmas tarefas do Teorema 3 mais o bloqueio:

| Tarefa | C (ms) | T (ms) | B (ms) | U |
|---|---|---|---|---|
| τ1 | 38 | 100 | 20 | 0,38 |
| τ2 | 40 | 150 | 30 | 0,267 |
| τ3 | 100 | 350 | 0 | 0,286 |

- **i = 1:** (1,1): `(38 + 20)/100 = 0,58` ≤ 1 ✓.
- **i = 2:** (1,1): `0,38 + 40/100 + 30/100 = 1,08`; (2,1): `0,38·(100/150)·⌈150/100⌉ + 40/150 + 30/150 = 0,9733` → **mínimo 0,9733** ✓.
- **i = 3** (B = 0): os mesmos valores do Teorema 3: 1,78; 1,28; 0,98; 1,44; **0,98** (o slide mostra 0,98 aqui); 1,06 → **mínimo 0,98** ✓.

Conclusão: **escalonável**.

<a id="c4-nper"></a>
### 4.14 Tarefas não periódicas, servidores e interrupções (sch 15.43-15.51)

**Servidores aperiódicos (sch 15.45).** Um **servidor aperiódico** é uma **tarefa periódica** com um **orçamento de tempo (C_i)** e um **período (T_i)**, que **executa as tarefas aperiódicas**. Se o orçamento acaba, só volta a executar **no próximo período**.

| Prioridade estática | Prioridade dinâmica |
|---|---|
| **Polling Server** (maior atraso para atender) | **Total Bandwidth Server** |
| **Deferrable Server** (não se comporta como tarefa periódica) | **Constant Bandwidth Server** |
| **Sporadic Server** | |

**Sporadic Server (sch 15.48):** orçamento C_i, período T_i, **prioridade estática**. Estados: **Active** (executando ou preemptado por tarefa de maior prioridade) e **Idle** (sem demanda ou sem orçamento). **Próxima reposição do orçamento:** quando ativo **+ T_i**; **valor da reposição:** calculado ao ficar idle, repondo **o que foi usado**. Exemplo (sch 15.49, Buttazzo, fig. 5.17): τ1 (C=1, T=5), τ2 (C=4, T=15), servidor C_s=5, T_s=10 de prioridade **média**; os pedidos aperiódicos J1 e J2 (C=2 cada) consomem o orçamento, que é **reposto depois** (setas "+2" e a curva de C_s na figura).

**Interrupções na análise (sch 15.50).** Uma interrupção entra na análise **como tarefa** (periódica, esporádica ou aperiódica): **C_i** = tempo da ISR **incluindo salvar e restaurar contexto**; **T_i** = período ou **mínimo intervalo entre chegadas**. ISR em Handler mode (a prioridade mais alta), **mínimo possível**; **IST** em Thread mode faz o resto (sch 15.51).

<a id="c4-hw"></a>
### 4.15 Exercícios do professor (sch 15.25 e 15.52), com resposta

**Homework 15.25.** *"Would the task set of the previous slide be schedulable by a dynamic priority scheduling algorithm? What would be the timeline for EDF? LLF?"* O conjunto é T = (3, 5, 11), C = (1, 1, 5), U = 0,9878.

**Resposta:** **sim**: U ≤ 1 ⇒ o EDF é escalonável (D = T). Conferido por simulação em todo o hiperperíodo (165): **nenhum prazo perdido** nem em EDF nem em LLF. Linhas do tempo (tempo relativo; `#` = executando; desempate: menor índice de tarefa; todas liberadas em 0):

```
RM  (perde):  t: 012345678901234567890123
              τ1: #..#..#..#..#..#..#..#..
              τ2: .#...#....#.....#...#...
              τ3: ..#.#..##..#.##..#.#..##     <- τ3 termina em 12, prazo 11: PERDE

EDF:          t: 012345678901234567890123
              τ1: #..#..#...#.#..#..#..#..
              τ2: .#...#.....#....#.....#.
              τ3: ..#.#..###...##..#.##..#     <- τ3 termina em 11 (prazo 11): cumpre

LLF:          t: 012345678901234567890123
              τ1: #..#..#...#.#..#..#..#..
              τ2: .#.....#...#....#.....#.
              τ3: ..#.##..##...##..#.##..#
```

Veja em [G1](Revisao_e_Guia.md#g1) como construir.

**Homework 15.52** (configurar o ThreadX):

1. **Round Robin com 4 threads independentes (T0..T3):** criar as 4 com a **mesma prioridade** e **time-slice** diferente de `TX_NO_TIME_SLICE` (tx 14.29: *time-slicing*); alternativa **cooperativa**: cada thread chama `tx_thread_relinquish()`.
2. **RMA:** atribuir **prioridades pelo período**: **menor período = menor número = maior prioridade** (0 é a maior no ThreadX; inverta a convenção do deck `sch`), sem time-slice, com **preempção** (preempt_threshold igual à prioridade).
3. **T2 e T3 compartilham `mutex0`:** o ThreadX protege contra **inversão de prioridade** se o mutex for criado com **`TX_INHERIT`**: implementa **herança de prioridade (PIP)** (tx 14.29, 14.32). **Não** implementa **PCP** (não há teto de prioridade por recurso) 🧩, portanto **não evita deadlock nem bloqueio em cadeia**.
