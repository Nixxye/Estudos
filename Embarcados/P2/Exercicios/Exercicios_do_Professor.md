# Exercícios do professor (P2)

Todos os exercícios e perguntas que aparecem **nos slides da P2** (`13_concurrency`, `13_mutual_exclusion`, `14_t threadx_rtos`, `15_scheduling_v_oct_2023`) mais a **Questão 1 da prova de 2022**. As respostas estão em [Gabarito_Exercicios_do_Professor.md](Gabarito_Exercicios_do_Professor.md). As **questões extras** (feitas por mim, não do professor) ficam separadas na pasta [Questoes_Extras](Questoes_Extras/Lista_Questoes_P2.md).

**Como foi extraído.** Percorri o texto dos quatro PDFs e conferi as páginas só com figuras dos decks de ThreadX e de exclusão mútua. Há **2 homeworks explícitos** (sch 15.25 e 15.52), a **Q1 da prova**, e **8 perguntas** que o professor faz nos próprios slides (algumas ele responde no slide, outras deixa em aberto). Nenhum outro exercício, lista ou "lab" aparece nesses slides. O texto original está em inglês, como no slide, com tradução.

| Código | Origem | Tipo |
|---|---|---|
| **E1** | sch 15.25 | homework: EDF e LLF |
| **E2** | sch 15.52 | homework: ThreadX (round robin, RMA, mutex) |
| **Q1** | Prova 2022, Questão 1 (1a, 1b, 1c) | prova |
| **P1 a P8** | conc 13.2, 13.3, 13.5, 13.11; excl 13.19; tx 14.39; sch 15.38, 15.50 | perguntas dos slides |

Como estudar: tente cada um **sem olhar** o gabarito (para a Q1, com a documentação do ThreadX à mão, como na prova). Referências úteis: [Compilado P2](../Compilado/README.md) e [API do ThreadX](../Compilado/Referencia_API_ThreadX.md).

---

# Parte A. Homeworks dos slides

<a id="e1"></a>
## E1. Escalonamento dinâmico: EDF e LLF (sch 15.25)

**Enunciado original (sch 15.25, "HOMEWORK"):**

> Would the task set of the previous slide be schedulable by a dynamic priority scheduling algorithm ?
> What would be the timeline for:
> - EDF ?
> - LLF ?

**Tradução.** O conjunto de tarefas do slide anterior seria escalonável por um algoritmo de prioridade dinâmica? Como seria a linha do tempo para (a) **EDF** e (b) **LLF**?

**Conjunto do "slide anterior" (sch 15.24, o mesmo de sch 15.18):**

| Tarefa | Período T | Execução C | Prioridade P (RMA; número maior = maior) |
|---|---|---|---|
| τ1 | 3 | 1 | 3 |
| τ2 | 5 | 1 | 2 |
| τ3 | 11 | 5 | 1 |

(Prazo = período; todas liberadas juntas. No slide, o tempo começa em 12; use t = 0 e some 12 se quiser comparar com a figura.) Com RMA, esse conjunto **não** é escalonável: τ3 perde o prazo (sch 15.18, sch 15.24: `1/3 + 1/5 + 5/11 = 0,9878`).

**Perguntas:**
1. O conjunto é escalonável por um algoritmo de **prioridade dinâmica**? Justifique.
2. Desenhe a **linha do tempo** com **EDF** (prazo absoluto mais próximo primeiro).
3. Desenhe a **linha do tempo** com **LLF** (menor folga primeiro).

---

<a id="e2"></a>
## E2. ThreadX: round robin, RMA e mutex (sch 15.52)

**Enunciado original (sch 15.52, "HOMEWORK"):**

> 1- Given a set of four independent threads (T0 .. T3), how would you configure ThreadX so to implement a Round Robin scheduling.
> 2- and to implement RMA ?
> 3- if T2 and T3 share a resource that is protected by mutex0, does ThreadX provide protection against priority inversion ? does it provide priority inheritance ? and PCP ?

**Tradução.**
1. Dado um conjunto de quatro threads independentes (T0 a T3), como você configuraria o ThreadX para implementar **round robin**?
2. E para implementar **RMA**?
3. Se T2 e T3 compartilham um recurso protegido pelo `mutex0`, o ThreadX oferece proteção contra **inversão de prioridade**? Oferece **herança de prioridade**? E **PCP**?

---

# Parte B. Questão da prova anterior

<a id="q1"></a>
## Q1. Prova 2022, Questão 1: Programação concorrente e RTOS (4 pts)

(Prof. Douglas Renaux, 2/Maio/2022. Prova sem consulta e sem calculadora na época; na P2 atual o professor fornece o `tx_api.h` e a documentação das funções.)

Você é o responsável, na empresa onde trabalha, a elaborar a solução para um novo produto. Trata-se de uma almofada com aquecimento elétrico controlada por um microcontrolador Cortex-M.

**Descrição do funcionamento:**

1. a interface com o usuário consiste em um botão de pressão e 3 leds: amarelo, laranja, vermelho.
2. a situação inicial é: aquecimento desligado, todos os leds apagados.
3. ao pressionar o botão uma vez o aquecimento vai a 30% e o led amarelo acende
4. ao pressionar o botão novamente o aquecimento vai a 60% e apenas o led laranja está iluminado
5. ao pressionar o botão novamente o aquecimento vai a 100% e apenas o led vermelho está iluminado.
6. ao pressionar o botão novamente volta-se ao passo 2.
7. após 40 minutos de aquecimento, contados desde que a última vez que o botão foi pressionado, o sistema desliga automaticamente (modo sleep). Neste caso, o led que estava aceso passa a piscar na frequência de 0.5 Hz (1 segundo aceso, 1 segundo apagado).
8. estando no modo sleep, ao pressionar o botão o controlador vai para a situação inicial (passo 2).

A solução a ser implementada deve fazer uso do ThreadX, de uma ISR, 3 threads, 2 filas de mensagens, um evento e um temporizador do ThreadX:

- cada vez que o botão é pressionado a ISR é chamada e seta o flag de evento para a tarefa "ModoDeOperação".
- a tarefa "ModoDeOperação" define o estado do sistema conforme as regras de funcionamento acima, e informa as tarefas "Leds" e "ControleDeTemperatura" o que devem fazer, enviando mensagens a elas. Há filas de mensagens separadas para "ModoDeOperação" informar "Leds" e "ControleDeTemperatura".
- a tarefa "Leds" gerencia os leds acendendo-os, apagando-os e fazendo-os piscar, conforme os comandos recebidos de "ModoDeOperação".
- a tarefa "ControleDeTemperatura" gerencia a resistência de aquecimento da almofada, conforme os comandos recebidos de "ModoDeOperação".

**1a (1 ponto).** Apresente um diagrama em UML, usando a notação apresentada nesta disciplina, com o botão, a ISR, as tarefas, as filas de mensagens, o flag de evento, o temporizador, os leds e a resistência de aquecimento. Defina no diagrama os comandos enviados por meio das filas de mensagens.

**1b (1.5 pts).** Escreva a função `tx_application_define( )`.

**1c (1.5 pts).** Escreva a função principal da tarefa "Leds". Esta função deve receber mensagens via fila com "ModoDeOperação", usar um temporizador do ThreadX, e ligar/desligar os leds adequadamente. Assuma que foi disponibilizada a função `void led(on_off, led_id);` onde `on_off` é uma enumeração com `OFF` e `ON` e `led_id` é uma enumeração com `AMARELO`, `LARANJA` e `VERMELHO`.

Esta função, chamada `LedsMain( )`, deve ter os parâmetros adequados para que possa ser referenciada pelo serviço `tx_thread_create( )`.

---

# Parte C. Perguntas feitas nos slides

<a id="p1"></a>
## P1. Uma empresa de uma pessoa só (conc 13.2)

**Original:** *"Consider a single-person company. Suppose you could specify his activities by writing a program-like script. Wouldn't it be very complex? Full of interleaved chores that would be hard to specify in a single script?"*

**Tradução.** Considere uma empresa de uma pessoa só. Se você escrevesse as atividades dela como um roteiro de programa, ele não seria muito complexo, cheio de tarefas intercaladas e difícil de especificar em um único roteiro?

<a id="p2"></a>
## P2. Um sistema embarcado com muitas atividades (conc 13.3)

**Original:** *"Now, consider a simple embedded system with: 3 serial ports operating at 115 Kbps (approx. 1 char every 87 us); USB, requiring processing every 125 us for packets with about 1 KByte; IHM: touch screen plus LCD; activities implemented in SW: A1: every 2 ms, process data from the touch screen; A2: every 7 ms, process USB data; A3: every 500 us, manage the USB protocol; A4: every 100 ms, manage the menu system. Wouldn't it be very hard to program a single sequential code to execute all these tasks, even more if several possible interleavings could occur?"*

**Tradução.** Considere um sistema embarcado simples com 3 portas seriais a 115 kbps (cerca de 1 caractere a cada 87 µs), USB (processamento a cada 125 µs), tela de toque e LCD, e as atividades A1 (2 ms, tela de toque), A2 (7 ms, dados USB), A3 (500 µs, protocolo USB) e A4 (100 ms, menu). Não seria muito difícil programar um único código sequencial para todas, ainda mais com vários intercalamentos possíveis?

<a id="p3"></a>
## P3. Várias tarefas em um só processador (conc 13.5)

**Original:** *"How can multiple tasks execute concurrently on a single processor?"*

**Tradução.** Como várias tarefas podem executar concorrentemente em um único processador?

<a id="p4"></a>
## P4. Como várias threads dividem o processador (conc 13.11)

**Original:** *"How do multiple threads share a single processor?"*

**Tradução.** Como várias threads compartilham um único processador? Descreva a troca de contexto.

<a id="p5"></a>
## P5. O que é um recurso compartilhado (excl 13.19)

**Original (título do slide):** *"WHAT IS A SHARED RESOURCE?"*

**Tradução.** O que é um recurso compartilhado? (Defina e dê exemplos; o que ele exige?)

<a id="p6"></a>
## P6. Onde alocar as estruturas de controle (tx 14.39)

**Original:** *"Every functional component of ThreadX requires a corresponding control structure that must be created by the programmer and initialized by ThreadX using, typically, a create service. Where in memory should we allocate such control structures?"*

**Tradução.** Todo componente funcional do ThreadX exige uma estrutura de controle criada pelo programador e inicializada pelo ThreadX, em geral por um serviço `create`. **Onde na memória** devemos alocar essas estruturas?

<a id="p7"></a>
## P7. Escalonabilidade avançada (sch 15.38)

**Original:** *"ADVANCED SCHEDULABILITY EVALUATION: How to evaluate schedulability in a system where tasks are subject to blocking? How to deal with non-periodic tasks?"*

**Tradução.** (a) Como avaliar a escalonabilidade quando as tarefas sofrem **bloqueio**? (b) Como tratar tarefas **não periódicas**?

<a id="p8"></a>
## P8. Interrupções na análise de escalonamento (sch 15.50)

**Original:** *"SCHEDULING ANALYSIS OF INTERRUPTS: How are interrupts to be considered?"*

**Tradução.** Como as interrupções devem ser consideradas na análise de escalonamento?
