# Compilado P2: Revisão rápida, guia de resolução e autoteste

Voltar ao [índice do compilado](README.md). Arquivos: [13](13_Concorrencia_e_Exclusao_Mutua.md) · [14](14_RTOS_e_ThreadX.md) · [15](15_Escalonamento.md) · [Revisão e guia](Revisao_e_Guia.md) · [API do ThreadX](Referencia_API_ThreadX.md)

---

<a id="c5"></a>
## 5. Revisão rápida

### 5.1 Algoritmos de escalonamento (sch 15.13-15.18)

| Algoritmo | Quem executa | Prioridade | Garante prazo? | Slide |
|---|---|---|---|---|
| **Round Robin** | o primeiro da fila, por no máximo **T_q** | – | **não** | 15.13 |
| **Executivo cíclico** | o que a **tabela** manda (major/minor cycle) | estático | sim, se a tabela foi verificada | 15.14 |
| **EDF** | **menor prazo absoluto** | **dinâmica** | sim se U ≤ 1 (D = T) | 15.15 |
| **LLF** | **menor folga** (laxity) | **dinâmica** | sim, ótimo 🧩 | 15.16 |
| **HPF / RMA** | **maior prioridade** pronta; prioridade = **menor período** | **fixa** | testes dos Teoremas 1 a 3 | 15.17-15.18 |
| **DMA** | prioridade pelo **prazo** menor | (slide diz dinâmica; normalmente fixa) | – | 15.17 |

### 5.2 Fórmulas

| O quê | Fórmula | Slide |
|---|---|---|
| Utilização | `U = Σ C_i/T_i`; **U > 1 → impossível** | 15.21 |
| **Teorema 1** (RM, suficiente) | `U ≤ n(2^(1/n) − 1)` (n=3: 0,780; ∞: 0,693) | 15.21-15.22 |
| **Teorema 2** | todas terminam o **1º job** antes do prazo com **liberação simultânea** → escalonável | 15.23 |
| **Teorema 3** (RM, exato) | `∀i: min_{(k,l)∈R_i} Σ_{j=1}^{i} C_j · ⌈l·T_k/T_j⌉ / (l·T_k) ≤ 1`, `R_i={(k,l)\|1≤k≤i, l=1..⌊T_i/T_k⌋}` | 15.26 |
| **Teorema 4** (RM+PCP, suficiente) | `Σ C_i/T_i + max(B_1/T_1..B_{n-1}/T_{n-1}) ≤ n(2^(1/n) − 1)` | 15.39 |
| **Com bloqueio** (exato) | `∀i: min [Σ_{j<i} U_j·(T_j/(l T_k))·⌈l T_k/T_j⌉ + C_i/(l T_k) + B_i/(l T_k)] ≤ 1` | 15.40 |
| EDF | `U ≤ 1` (D = T) 🧩 | 15.25 |
| Laxity | `L = prazo − agora − trabalho restante` | 15.16 |
| Resposta | `R_i ≤ D_i` (R inclui C + I + B) | 15.7 |
| Capacidade de fila | `queue_size ÷ (message_size × 4)` | tx 14.61 |

### 5.3 PIP × PCP × sem protocolo (sch 15.32-15.37)

| | Sem protocolo | **PIP** | **PCP** |
|---|---|---|---|
| Inversão de prioridade | **sim, ilimitada** | limitada | limitada |
| Deadlock | possível | **possível** | **evitado** |
| Bloqueio em cadeia | possível | possível | **evitado** |
| Precisa de teto por recurso | – | não | **sim** |
| ThreadX | `TX_NO_INHERIT` | **`TX_INHERIT`** | não nativo |

### 5.4 Convenções que confundem

| Tema | Slides de escalonamento | ThreadX |
|---|---|---|
| Maior prioridade | **número maior** (sch 15.18) | **0** (tx 14.29) |
| Estados | executando, suspensa (preempção), bloqueada (recurso) | Executing, **Suspended**, Ready |
| Seção crítica | laranja (S1) e verde (S2) | `tx_mutex_get` ... `tx_mutex_put` |

---

<a id="c6"></a>
## 6. Guia: como resolver o que "vai cair"

Cada guia é um **procedimento**, com um exemplo **conferido** (os desenhos de tempo foram gerados por simulação; o do conjunto do slide sch 15.18 confere com o slide). Faça o exemplo **sem olhar a resposta** e compare.

<a id="g1"></a>
### G1. Escalonar um conjunto de tarefas (quando a prova "dá os algoritmos")

**Slides:** sch 15.6-15.7 (notação), 15.9 (preempção), 15.13 (RR), 15.14 (cíclico), 15.15 (EDF), 15.16 (LLF), 15.17-15.18 (HPF/RMA).

**Passo a passo**

1. **Leia o enunciado e anote:** algoritmo pedido, **T, C, D** de cada tarefa (D = T se não disser), **prioridades** (e a convenção: no deck `sch`, número maior = mais prioritário), **instantes de liberação** (sem aviso, **todos em 0**) e o **horizonte** (até o primeiro prazo perdido ou 1 hiperperíodo).
2. **Tabela de dados** e **U = Σ C/T**. Se U > 1, já dá para dizer que alguém perde prazo.
3. **Desenhe a régua do tempo** e **uma linha por tarefa** (notação do professor, sch 15.6): marque **liberações ▼** (em 0, T, 2T…) e **prazos** (traço vermelho; prazo absoluto = liberação + D).
4. **Varra o tempo.** A cada **evento** (liberação, fim de job, fim de quantum) escolha quem executa pela regra:

| Algoritmo | Regra a cada evento |
|---|---|
| **HPF / RM** | maior **prioridade** entre as prontas (RM: menor **período**) |
| **EDF** | menor **prazo absoluto** entre as prontas |
| **LLF** | menor **laxity** = (prazo absoluto − agora) − (restante) |
| **Round Robin** | cabeça da fila, **T_q** por vez; ao fim do quantum vai para o **fim da fila** |
| **Não preemptivo** | quem começou **vai até o fim** |
| **Cíclico** | o que a **tabela** do quadro manda |

5. **Marque o fim de cada job com ●** e escreva a **prioridade** dentro do bloco, como no slide.
6. **Calcule R_i = fim − liberação** de cada job e compare com D.
7. **Conclua** ("τ3 perde o prazo em t = 11" ou "nenhum prazo perdido").

**Regras que evitam erro:**
- **Preemptivo só decide em eventos.** No RM não há troca "no meio" sem liberação ou término.
- **Empate:** diga a regra que usou (ex.: "continua quem já está executando" ou "menor índice"). No EDF/LLF muda o desenho, não o veredito.
- **Mesmo instante:** a tarefa que **chega** entra na fila **antes** da que foi preemptada (no RR).
- **Job anterior inacabado quando o seguinte é liberado = prazo perdido** (para D = T).

**Exemplo (o do slide sch 15.18)**: T = (3, 5, 11), C = (1, 1, 5), prioridades P = (3, 2, 1) (número maior = mais prioritário), todas liberadas em 0 (tempo relativo; o slide usa 12 como origem).

*RM/HPF, passo a passo:* t=0 τ1 (prio 3); t=1 τ2; t=2 τ3 começa; **t=3 τ1 libera** e preempta τ3; t=4 τ3; **t=5 τ2 libera** (prio 2 > 1) e preempta; t=6 τ1; t=7-8 τ3; **t=9 τ1** preempta; t=10 τ2; **t=11 τ3** faz sua 5ª unidade e **termina em 12, com prazo 11: perde**.

```
t:  012345678901234567890123           ▼ liberações: τ1 a cada 3, τ2 a cada 5, τ3 a cada 11
τ1: #..#..#..#..#..#..#..#..           prio 3
τ2: .#...#....#.....#...#...           prio 2
τ3: ..#.#..##..#.##..#.#..##           prio 1   <- o job de τ3 acaba em 12 (prazo 11): PERDE
```

*EDF:* a diferença está em **t = 9**: o job de τ1 liberado em 9 tem prazo 12 e τ3 tem prazo 11, então **τ3 continua** (no RM seria preemptada). τ3 acaba em **10**, cumpre.

```
EDF  τ1: #..#..#...#.#..#..#..#..
     τ2: .#...#.....#....#.....#.
     τ3: ..#.#..###...##..#.##..#         <- τ3 acaba em 10: cumpre
```

Conferido por simulação em todo o **hiperperíodo (165)**: o EDF **não perde nenhum prazo** (U = 0,9878 ≤ 1). O LLF também não perde (desenho em [4.15](15_Escalonamento.md#c4-hw)).

**Round Robin (exemplo para treinar):** τ1 (C=7) e τ2 (C=4) liberadas em 0, τ3 (C=3) liberada em 5, **T_q = 2**. A fila começa [τ1, τ2]. Resultado (cada letra = 1 unidade):

```
t:  01234567890123
    11221122331131     -> τ2 termina em 8, τ3 em 13, τ1 em 14
```

(τ3 chega em 5, durante o quantum de τ1; entra na fila **antes** de τ1, que foi preemptada no fim do quantum.)

**Executivo cíclico (como montar)** 🧩: (1) **hiperperíodo** = mmc dos períodos; (2) **quadro f** (minor cycle) que **divide** o hiperperíodo, com f ≥ maior C, e `2f − mdc(f, T_i) ≤ D_i` para toda tarefa; (3) distribua os jobs nos quadros respeitando as **liberações**. Exemplo: T = (4, 6, 12), C = (1, 2, 3) → hiperperíodo 12, **f = 4**: quadro 1 = {τ1, τ2}, quadro 2 = {τ1, τ3}, quadro 3 = {τ1, τ2}. Compare com a figura sch 15.14.

---

<a id="g2"></a>
### G2. Testes de escalonabilidade ("cálculos que mostram se o conjunto é escalonável")

**Slides:** sch 15.21-15.29 (sem bloqueio), 15.38-15.42 (com bloqueio).

**Fluxo de decisão (RM):**

```
U = Σ C_i/T_i
  ├─ U > 1 ................................ NÃO é escalonável (nenhum algoritmo)
  ├─ U ≤ n(2^(1/n) − 1) ................... SIM (Teorema 1, suficiente)
  └─ senão (inconclusivo)
        ├─ Teorema 2: desenhar o 1º job de cada tarefa (liberação simultânea) ... passa? SIM : NÃO
        └─ Teorema 3 (exato): para cada i, min ≤ 1 ? SIM : NÃO
   (com bloqueio: Teorema 4 suficiente, ou "com bloqueio" exato)
   (EDF: só U ≤ 1)
```

**Teorema 3, passo a passo**

1. **Ordene por período crescente** e numere τ1..τn (τ1 = menor T = maior prioridade).
2. Para cada **i = 1..n**, liste os **pontos** `t = l·T_k` com k ≤ i e l = 1, …, ⌊T_i/T_k⌋ (são os múltiplos dos períodos das tarefas de prioridade maior ou igual que **não passam de T_i**). O **último ponto é t = T_i**.
3. Para cada ponto calcule a **soma**: `S(t) = [ Σ_{j=1}^{i} C_j · ⌈ t / T_j ⌉ ] / t`. O `⌈t/T_j⌉` é quantos jobs de τ_j foram liberados até t.
4. Pegue o **mínimo** de S(t) sobre os pontos. **Se ≤ 1, τ_i passa.**
5. O conjunto é escalonável **se todas** as tarefas passam.

**Atalho que economiza tempo de prova:** como a condição é "**o mínimo** ≤ 1", **basta encontrar um ponto** com S ≤ 1: pare de calcular os outros daquela tarefa. Comece por **t = T_i**. Pontos com **o mesmo t** (ex.: (1,3) e (2,2) quando 3·T1 = 2·T2) dão o **mesmo valor**.

**Exemplo A: o conjunto do slide 15.18 (T = 3, 5, 11; C = 1, 1, 5): NÃO escalonável**

- **U** = 1/3 + 1/5 + 5/11 = **0,9878**; limite (n=3) = 0,780: **inconclusivo**.
- **i = 1:** t = 3: (1·1)/3 = **0,333** ✓.
- **i = 2:** t = 3: (1·1 + 1·1)/3 = 0,667; t = 5: (1·2 + 1·1)/5 = **0,6** ✓.
- **i = 3:** pontos t = 3, 6, 9 (k=1), 5, 10 (k=2), 11 (k=3):

| (k,l) | t | Σ C_j⌈t/T_j⌉ | S(t) |
|---|---|---|---|
| (1,1) | 3 | 1·1 + 1·1 + 5·1 = 7 | 2,333 |
| (1,2) | 6 | 1·2 + 1·2 + 5·1 = 9 | 1,500 |
| (1,3) | 9 | 1·3 + 1·2 + 5·1 = 10 | 1,111 |
| (2,1) | 5 | 1·2 + 1·1 + 5·1 = 8 | 1,600 |
| (2,2) | 10 | 1·4 + 1·2 + 5·1 = 11 | 1,100 |
| (3,1) | 11 | 1·4 + 1·3 + 5·1 = 12 | **1,091** |

**Mínimo = 1,091 > 1 → τ3 não passa → conjunto NÃO escalonável por RM** (o mesmo que o Gantt do slide mostra: o primeiro job de τ3 termina em 12 > 11). Isso é o **Teorema 2** visual.

**Exemplo B: o do slide 15.28 (C = 38, 40, 100; T = 100, 150, 350): escalonável**

Segue o quadro da [seção 4.11](15_Escalonamento.md#c4-rma): mínimos 0,38 ; **0,7733** ; **0,98**. ⚠ O slide 15.29 escreve 0,96 em (2,2); o correto é **0,98**. O que o professor cobra é o **método**; se a sua conta der 0,98 onde o slide diz 0,96, **você** está certo.

**Exemplo C (treino, não está nos slides): T = (5, 8, 20), C = (1, 3, 5)**

- U = 0,2 + 0,375 + 0,25 = **0,825** > 0,780 (n=3): **inconclusivo** no Teorema 1.
- i=1: 1/5 = 0,2 ✓. i=2: t=5: (1+3)/5 = 0,8; t=8: (2+3)/8 = **0,625** ✓.
- i=3: t = 5, 10, 15, 20 (k=1), 8, 16 (k=2), 20 (k=3). Em **t = 20**: `(1·⌈20/5⌉ + 3·⌈20/8⌉ + 5·⌈20/20⌉)/20 = (4 + 9 + 5)/20 = 0,9` ✓ (já basta). O mínimo é 0,9 ≤ 1.
- **Escalonável.**

**Com bloqueio (treino): mesmas tarefas com B = (2, 1, 0)**

Fórmula do slide 15.40: `min [ Σ_{j<i} U_j·(T_j/(l T_k))·⌈l T_k/T_j⌉ + C_i/(l T_k) + B_i/(l T_k) ]`.
- **i = 1** (sem tarefas acima): t = 5: `(C1 + B1)/5 = (1+2)/5 = 0,6` ✓.
- **i = 2:** t = 5: `U1·(5/5)·⌈5/5⌉ + 3/5 + 1/5 = 0,2 + 0,6 + 0,2 = 1,0` (≤ 1 ✓ no limite); t = 8: `0,2·(5/8)·⌈8/5⌉ + 3/8 + 1/8 = 0,25 + 0,375 + 0,125 = 0,75` ✓. Mínimo **0,75**.
- **i = 3** (B = 0): o mesmo do Exemplo C, **0,9** ✓.
- **Escalonável com o bloqueio.** (O Teorema 4, suficiente, daria `0,825 + max(2/5, 1/8) = 1,225` > 0,780: **inconclusivo**; por isso se usa o exato.)

**Erros comuns:** esquecer o **teto** `⌈ ⌉` (use o arredondamento para **cima**); contar tarefas de **menor** prioridade na soma; não ordenar por período; usar o Teorema 1 como se fosse **necessário** (falhar nele **não** prova que não é escalonável); esquecer que os **C incluem a troca de contexto** quando o enunciado diz.

---

<a id="g3"></a>
### G3. Inversão de prioridade (PIP, PCP e deadlock)

**Slides:** sch 15.31-15.37 (definição, deadlock, PIP, PCP), 15.6 (cores do Gantt), tx 14.32 e 14.54-14.55 (mutex, herança).

**Definição do professor (sch 15.34):** inversão de prioridade é quando uma tarefa de **prioridade menor, que NÃO usa o recurso compartilhado**, está **atrasando** uma tarefa de prioridade maior. (A tarefa de alta só espera pela de baixa **dona do recurso** ("bloqueio") e isso é aceitável; o problema é a **média** que ocupa a CPU nesse intervalo.)

**Passo a passo (qualquer questão)**

1. **Tabela:** tarefa, **prioridade** (número maior = maior, nos slides), **liberação**, e **onde cada uma pede e solta cada recurso** (S1, S2…).
2. **Sem protocolo:** desenhe o Gantt. Marque o instante em que a de **alta prioridade bloqueia** (laranja claro) e veja **quem executa** nesse intervalo. Se é uma tarefa **que não usa o recurso**, é a **inversão**.
3. **PIP:** quando H bloqueia em S, o **dono herda a prioridade de H**; **escreva a prioridade herdada** dentro do bloco; as tarefas médias ficam **ciano** (suspensas por tarefa de menor prioridade). Ao soltar S, o dono volta à prioridade original e H assume.
4. **PCP:** (a) calcule o **teto de cada semáforo** (maior prioridade entre quem o usa); (b) mantenha a linha **"system ceiling"** (maior teto entre os semáforos **travados**); (c) a cada pedido, aplique as **4 regras** (sch 15.36): só pega se prioridade **> teto do sistema** (ou se for ela quem definiu o teto); senão **bloqueia** e o dono **herda**.
5. **Conclua:** tempo de **bloqueio B**, **resposta R** de cada tarefa, se houve **deadlock**.

**Exemplo A: inversão e PIP** (1 recurso S; número maior = maior prioridade)

| Tarefa | Prioridade | Liberação | Corpo (unidades de tempo) |
|---|---|---|---|
| L | 1 | 0 | executa 1; **pega S**; executa 3 dentro de S; solta S; executa 1 |
| M | 2 | 2 | executa 4 (**não usa S**) |
| H | 3 | 3 | executa 1; **pega S**; executa 1 dentro de S; solta S; executa 1 |

Legenda: `#` executando · `@` executando **dentro de S** · `p` pronta (preemptada/aguardando CPU) · `b` **bloqueada** no recurso · espaço = não liberada/terminada.

```
SEM PROTOCOLO               t: 012345678901
                            L: #@ppppp@@pp#
                            M:   #p###
                            H:    #bbbbb@#        H bloqueia de t=4 a 8; termina em 11 (R = 8)
                                                  M roda em 4,5,6 enquanto H espera = INVERSÃO

COM HERANÇA (PIP)           t: 012345678901
                            L: #@pp@@ppppp#       L herda prioridade 3 em t=4,5
                            M:   #ppppp###        M só roda depois
                            H:    #bb@#           H bloqueia só em 4,5; termina em 8 (R = 5)
```

Leitura: sem protocolo H espera **5** unidades, e 3 delas (M executando) são **inversão**. Com PIP, o bloqueio de H é de **2** (o resto da seção crítica de L) e **M passa a esperar** (termina em 11 em vez de 7). O PIP **limita** o bloqueio de H, mas **atrasa as tarefas não relacionadas**.

**Exemplo B: deadlock e PCP** (2 recursos S1 e S2)

| Tarefa | Prioridade | Liberação | Corpo |
|---|---|---|---|
| a | 1 | 0 | executa 1; pega **S1**; executa 2; pega **S2**; executa 1; solta S2; solta S1; executa 1 |
| b | 2 | 2 | executa 1; pega **S2**; executa 1; pega **S1**; executa 1; solta S1; solta S2; executa 1 |

```
SEM PROTOCOLO ou PIP        t: 0123456789
                            a: #@pp@bbbbb        a pede S2 em t=5 (b tem) → bloqueia
                            b:   #@bbbbbb        b pede S1 em t=4 (a tem) → bloqueia   = DEADLOCK

COM PCP (tetos S1 = S2 = 2)  t: 0123456789
   system ceiling:              0222222000
                            a: #@p@@ppp#         b NÃO consegue S2 em t=3 (teto do sistema = 2 e a prioridade de b é 2, não > 2)
                            b:   #bb@@#          a herda prioridade 2, termina as duas seções críticas; b entra depois
```

PCP: em t=3, **S2 está livre**, mas o teto do sistema (2, definido por S1 que `a` segura) **não é superado** pela prioridade de `b` (2 não é > 2) e `b` não é quem definiu o teto: **b bloqueia**; `a` **herda a prioridade 2** e conclui suas seções (sem deadlock); `b` termina em 8 e `a` em 9.

**O que o PCP evita e o que custa:** evita **deadlock** e **bloqueio em cadeia**; `b` fica bloqueada **mesmo com o recurso livre**.

**ThreadX (tx 14.32; homework sch 15.52).** `tx_mutex_create(&m, "m", TX_INHERIT)` = **PIP**; `TX_NO_INHERIT` = nenhum protocolo. **Não há PCP** 🧩. Não use **semáforo** para exclusão mútua (sem dono, sem herança).

**Perguntas que costumam aparecer:** "Há inversão de prioridade nesta figura? Quem a causa?" (procure a tarefa **que não usa o recurso** executando enquanto H está bloqueada); "Desenhe com herança"; "Desenhe com PCP"; "O sistema entra em deadlock?"; "Qual o tempo de bloqueio de H?"

---

<a id="g4"></a>
### G4. Diagrama de tempo

"Diagrama de tempo" pode ser **três coisas diferentes**. Releia o enunciado para saber qual.

#### (a) Gantt de escalonamento (sch 15.6)

É o do [G1](#g1)/[G3](#g3). **Checklist de nota:**

- **Eixo do tempo** com **ticks numerados** e uma **linha por tarefa**, com o nome e a **prioridade**.
- **Liberações** (▼) e **prazos** (traço vermelho) de cada job.
- **Estado** de cada instante: **executando**, **preemptada**, **bloqueada** (e em qual recurso), **dentro da seção crítica**.
- **Fim do job** (●) e, se pedido, **R_i** com seta.
- **Legenda** das cores/símbolos (copie a do slide 15.6 ou defina a sua).
- Mostre **claramente quem perde o prazo**.

#### (b) Diagrama de uma aplicação ThreadX no tempo

Uma linha por **thread** e uma para a **ISR**; estados **Executing / Ready / Suspended** (tx 14.28), com setas para os **eventos** (set de event flag, send de fila, expiração de timer). Modelo para a almofada de 2022:

```
t →          botão                         40 min depois        timer 1 s     timer 1 s
ISR      :   ██ (set EV_BOTAO)
Modo     :   ░░ Suspended  ██ Executing (get→TX_SUCCESS, send filas)  ░░ Suspended .....  ██ (get timeout → PISCA)
Leds     :   ░░ Suspended ........  ██ (receive: ACENDE)  ░░ Suspended ...........  ██ (PISCA)     ██ (TICK)   ██ (TICK)
Temp     :   ░░ Suspended ........  ██ (receive: 30)
Timer    :                                                      ativo (periódico 1 s) → função de expiração envia LEDS_TICK
```

Mostre **quem acorda quem** e a **prioridade** (preempção). Há um passo a passo completo em [Gabarito Q1, A13](../Gabarito_Prova2022_Q1.md#a13).

#### (c) Diagramas de comunicação entre tarefas (excl 13.46-13.48)

Estados do slide: **Running, Ready, Blocked on Receive, Blocked on Send**, e as setas **Send, Receive, Reply**. Send-Receive-Reply (excl 13.48):

```mermaid
sequenceDiagram
    participant A as Task A (recebe)
    participant B as Task B (envia)
    Note over A: Running
    A->>A: Receive (bloqueia: Blocked on Receive)
    Note over B: Ready, depois Running
    B->>A: Send (B fica Blocked on Send)
    Note over A: Running (processa)
    A-->>B: Reply
    Note over B: Ready, depois Running
```

**Assíncrona (excl 13.46):** o remetente **não bloqueia**; só o **receptor** bloqueia (*Blocked on Receive*) quando a fila está vazia. **Síncrona (excl 13.47):** quem chega primeiro **bloqueia** (*Receive* ou *Send*) até o **encontro**.

---

<a id="g5"></a>
### G5. Arquitetura cliente-servidor

**Slides:** excl 13.49-13.50 (modelo), excl 13.46-13.48 (comunicação), tx 14.31/14.41 e tx 14.8 (símbolos UML), tx 14.59-14.62 (filas).

**Ideia (excl 13.50):** o **servidor** é uma **tarefa que encapsula o recurso compartilhado**. Os **clientes** nunca tocam o recurso: **enviam mensagens** ao servidor, que processa **uma por vez** (sequencialização, excl 13.49) e **responde com o resultado**. Resolve a **exclusão mútua sem mutex** e serve também para arquitetura **distribuída**.

**Passo a passo do desenho**

1. **Quem é o recurso compartilhado?** (periférico, LCD, UART, uma lista...) → ele fica **dentro do servidor**.
2. **Quem são os clientes?** → uma **thread** (retângulo com barras laterais, `«thread»`) cada.
3. **Fila de requisições** (`filaReq`, símbolo de fila): **muitos clientes → um servidor** (excl 13.49). A mensagem leva **operação, parâmetros e quem pediu** (`«Msg» Req {cliente, op, arg}`).
4. **Resposta:** como o slide excl 13.48 mostra o cliente **bloqueado até o Reply**, cada cliente tem sua **fila de resposta** (`filaResp_i`); o cliente envia o pedido e **bloqueia** no `receive` da sua fila de resposta. Alternativa mais simples (se não há dado de volta): **semáforo** ou **event flag** do cliente.
5. **Setas** com `put` / `get` (tx 14.62): o cliente faz `put` em `filaReq` e `get` em `filaResp_i`; o servidor faz `get` em `filaReq` e `put` em `filaResp_i`.
6. **Hardware** do recurso com `«HW»` ligado só ao servidor.

**Diagrama (estrutura; desenhe os símbolos da disciplina, tx 14.31/14.41, no lugar das caixas):**

```mermaid
flowchart LR
    C1["«thread» Cliente 1"] -- "put" --> QR["«queue» filaReq<br/>«Msg» Req {cliente, op, arg}"]
    C2["«thread» Cliente 2"] -- "put" --> QR
    QR -- "get" --> S["«thread» Servidor<br/>(dono do recurso)"]
    S -- "GPIO (acesso exclusivo)" --> R["«HW» Recurso compartilhado"]
    S -- "put" --> R1["«queue» filaResp1"]
    S -- "put" --> R2["«queue» filaResp2"]
    R1 -- "get" --> C1
    R2 -- "get" --> C2
```

**Sequência de um pedido** (Send-Receive-Reply, excl 13.48):

```mermaid
sequenceDiagram
    participant C as Cliente i
    participant F as filaReq
    participant S as Servidor
    participant R as filaResp_i
    C->>F: put Req (Send)
    Note over C: Suspended (receive em filaResp_i)
    F->>S: get (Servidor estava Suspended, fica Ready)
    S->>S: executa no recurso
    S->>R: put Resp (Reply)
    R->>C: get (Cliente volta a Ready)
```

Símbolos: **thread** com barras laterais e `«thread»`; **fila** com divisórias; setas rotuladas `put` e `get` (tx 14.8, 14.62). Escreva em cada fila a **mensagem** que ela carrega.

**Código (esqueleto ThreadX):**

```c
typedef struct { ULONG cliente; ULONG op; ULONG arg; } Req;      /* 3 palavras */
typedef struct { ULONG status;  ULONG valor; }          Resp;     /* 2 palavras */

TX_QUEUE filaReq, filaResp[N_CLIENTES];                           /* globais */

void ServidorMain(ULONG entrada)
{
    Req r;  Resp p;
    while (1) {
        tx_queue_receive(&filaReq, &r, TX_WAIT_FOREVER);          /* espera um pedido */
        p = executa_no_recurso(r.op, r.arg);                      /* só o servidor toca o recurso */
        tx_queue_send(&filaResp[r.cliente], &p, TX_WAIT_FOREVER); /* Reply */
    }
}

void ClienteMain(ULONG id)
{
    Req r = { id, OP_LER, 0 };  Resp p;
    while (1) {
        tx_queue_send(&filaReq, &r, TX_WAIT_FOREVER);             /* Send */
        tx_queue_receive(&filaResp[id], &p, TX_WAIT_FOREVER);     /* Blocked on Reply (excl 13.48) */
        usa(p.valor);
    }
}
```

**O que justificar na prova:**
- **Por que não precisa de mutex:** só o servidor acessa o recurso; as mensagens **serializam** os acessos (excl 13.49).
- **Por que uma fila de resposta por cliente:** para que cada cliente **receba a sua** resposta (e não a de outro).
- **Síncrono × assíncrono:** com `receive` bloqueante o cliente **espera** o resultado (síncrono com resposta, excl 13.48); se não precisa de resposta, remove-se `filaResp` e o cliente **não bloqueia** (assíncrono, excl 13.46).
- **Prioridade do servidor:** o servidor trabalha **em nome** de clientes; dê-lhe prioridade **adequada** ao pior cliente (relação com a inversão de prioridade, [G3](#g3)) 🧩.

---

<a id="g6"></a>
### G6. Aplicação ThreadX (UML + `tx_application_define` + thread)

É o formato da **questão 1 da prova de 2022** (almofada aquecida). Resolução completa e teoria no [Gabarito_Prova2022_Q1.md](../Gabarito_Prova2022_Q1.md) (diagrama em [Q1_diagrama_UML.svg](../Q1_diagrama_UML.svg)). Procedimento em 9 passos: [A12 do gabarito](../Gabarito_Prova2022_Q1.md#a12). O que colocar dentro da função: [seção 3.5](14_RTOS_e_ThreadX.md#c3-appdef).

---

<a id="c7"></a>
## 7. Autoteste

1. **Defina sistema de tempo real e as 3 classes.** Correção depende do **instante** do resultado; **hard** (atraso grave), **firm** (atraso sem valor), **soft** (valor decrescente) (sch 15.3-15.4).
2. **O que cada símbolo do Gantt do professor significa?** ▼ liberação, traço vermelho prazo, ● fim do job, número = prioridade corrente, cores: amarelo executando, cinza preempção, laranja/verde seção crítica S1/S2, laranja claro/verde claro bloqueada, ciano suspensa por menor prioridade (sch 15.6).
3. **O que são C, T, D, R, I, B?** [4.2](15_Escalonamento.md#c4-gantt).
4. **U = 0,95 com 3 tarefas: o Teorema 1 garante?** Não (0,780 < 0,95); é **inconclusivo**: use Teorema 2 ou 3.
5. **U = 1,02: escalonável?** **Não**, por nenhum algoritmo.
6. **O Teorema 1 é necessário?** **Não**, só suficiente (sch 15.21).
7. **Quando o EDF escalona (D = T)?** Se **U ≤ 1**.
8. **O que o RMA faz?** Prioridade **estática**; **menor período = maior prioridade**; só **periódicas** (sch 15.20).
9. **Como aplicar o Teorema 3?** Para cada i, para os pontos `l·T_k ≤ T_i`, calcule `Σ C_j ⌈l T_k / T_j⌉ / (l T_k)` e tome o **mínimo**; ≤ 1 para todos → escalonável (G2).
10. **O que muda no Teorema com bloqueio?** Soma-se `B_i / (l·T_k)` ao termo da tarefa i (sch 15.40).
11. **Defina inversão de prioridade (professor).** Tarefa de prioridade **menor, que não usa o recurso compartilhado**, atrasando uma de prioridade maior (sch 15.34).
12. **PIP × PCP: o que cada um evita?** PIP **limita a inversão**; **PCP** também **evita deadlock** e **bloqueio em cadeia** (sch 15.35-15.36).
13. **Regra de entrada do PCP?** Prioridade **> teto do sistema** (ou ser quem o definiu); senão **bloqueia** e o dono **herda** (sch 15.36).
14. **O ThreadX tem PIP? PCP?** **PIP** com `TX_INHERIT`; **PCP não** (sch 15.52).
15. **Por que a ISR deve ser mínima e quando usar uma IST?** Para não atrasar outras interrupções e **poder ser analisada**; a IST (thread de alta prioridade) faz o processamento e **pode suspender** (sch 15.10-15.11, 15.51).
16. **Como tratar tarefas esporádicas e aperiódicas na análise?** Esporádica: **intervalo mínimo** entre jobs; aperiódica: **servidor aperiódico** (sch 15.44-15.45).
17. **Por que o cliente-servidor dispensa mutex?** Só o servidor toca o recurso; as mensagens **sequencializam** (excl 13.49-13.50).
18. **Round Robin garante prazo?** Não; só reparte a CPU em fatias de **T_q** (sch 15.13).
19. **Como o ThreadX implementa Round Robin e RMA?** RR: mesma prioridade + **time-slice**; RMA: prioridade pelo período (0 = maior), preemptivo (sch 15.52, tx 14.29).
20. **Tarefa de prioridade 1 no deck `sch` e prioridade 1 no ThreadX: é a mesma?** **Não**: no `sch` maior número = maior prioridade; no ThreadX 0 é a maior.

---

## Fontes e limites deste compilado

- **Slides:** `P2/Slides` (4 PDFs); figuras lidas e conferidas.
- **Comentários de alunos:** [Comentarios.md](../Comentarios.md) (de memória, de outro semestre).
- 🧩 **Marca o que não está nos slides:** a leitura das letras N/H/P do gráfico 15.22, a atribuição do Teorema 3 a Lehoczky, Sha e Ding, a fórmula da laxity, o teste `U ≤ 1` do EDF, o método do executivo cíclico, a prioridade fixa do DM, e a inexistência de PCP no ThreadX.
- Os **desenhos de tempo** (G1, G3, homework 15.25) foram gerados por simulação passo a passo e **conferem com o slide sch 15.18** (RM perde o prazo de τ3); o EDF e o LLF foram verificados em todo o hiperperíodo.
- **Erro no slide sch 15.29:** a linha (2,2) mostra 0,96; o correto é 0,98.
- Para o aprofundamento (RTA, ICPP, SRP, notas sobre ThreadX), veja [Resumo_Escalonamento.md](../Resumo_Escalonamento.md).
