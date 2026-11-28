# Compilado da P2 – Sistemas Embarcados (ELEW32, Prof. Douglas Renaux)

Concorrência, exclusão mútua, RTOS/ThreadX e **escalonamento**, com os slides referenciados, e um **guia final** de como resolver o que alunos anteriores disseram que cai na prova. O compilado está **dividido em um arquivo por aula** (as duas aulas 13 ficam juntas).

Detalhes e demonstrações mais longas estão em [Resumo_P2.md](../Resumo_P2.md) (concorrência, exclusão mútua, ThreadX), [Gabarito_Prova2022_Q1.md](../Gabarito_Prova2022_Q1.md) (questão de ThreadX da prova de 2022) e [Resumo_Escalonamento.md](../Resumo_Escalonamento.md) (material extra de escalonamento).

## Índice (um arquivo por aula)

| Arquivo | Aula (slides) | O que contém |
|---|---|---|
| **README.md** (este) | – | como usar, as referências e o que os alunos disseram que cai ([seção 0](#c0)) |
| [13_Concorrencia_e_Exclusao_Mutua.md](13_Concorrencia_e_Exclusao_Mutua.md) | **13**: `13_concurrency` e `13_mutual_exclusion` (conc 13.2-13.16, excl 13.17-13.51) | [1. Concorrência](13_Concorrencia_e_Exclusao_Mutua.md#c1) (com [1.1 Memória](13_Concorrencia_e_Exclusao_Mutua.md#c1-mem) e [1.8 Deadlock e inversão de prioridade](13_Concorrencia_e_Exclusao_Mutua.md#c1-dead)) e [2. Exclusão mútua](13_Concorrencia_e_Exclusao_Mutua.md#c2) |
| [14_RTOS_e_ThreadX.md](14_RTOS_e_ThreadX.md) | **14**: `14_t threadx_rtos` (tx 14.2-14.67) | [3. RTOS e ThreadX](14_RTOS_e_ThreadX.md#c3), incluindo [3.5 O que vai no `tx_application_define`](14_RTOS_e_ThreadX.md#c3-appdef) |
| [15_Escalonamento.md](15_Escalonamento.md) | **15**: `15_scheduling_v_oct_2023` (sch 15.1-15.52) | [4. Escalonamento](15_Escalonamento.md#c4) |
| [Topicos_Prioritarios.md](Topicos_Prioritarios.md) | todas | **o que o professor mais enfatizou** (exercícios, marcações nos slides, relatos de alunos, prova anterior) e a ordem sugerida de estudo |
| [Referencia_API_ThreadX.md](Referencia_API_ThreadX.md) | **14** (para consulta na prova) | assinaturas, parâmetros, retornos e exemplos das funções do ThreadX (thread, fila, event flags, mutex, semáforo, timer, pools), constantes e códigos de retorno |
| [Revisao_e_Guia.md](Revisao_e_Guia.md) | todas | [5. Revisão rápida](Revisao_e_Guia.md#c5), [6. Guia: como resolver o que "vai cair"](Revisao_e_Guia.md#c6) (G1 a G6) e [7. Autoteste](Revisao_e_Guia.md#c7) |

Guias: [G1 Escalonar um conjunto de tarefas](Revisao_e_Guia.md#g1) · [G2 Testes de escalonabilidade](Revisao_e_Guia.md#g2) · [G3 Inversão de prioridade](Revisao_e_Guia.md#g3) · [G4 Diagrama de tempo](Revisao_e_Guia.md#g4) · [G5 Arquitetura cliente-servidor](Revisao_e_Guia.md#g5) · [G6 Aplicação ThreadX](Revisao_e_Guia.md#g6)

---

<a id="c0"></a>
## 0. Como usar e referências

### Os 4 conjuntos de slides

| Código | Arquivo (`P2/Slides`) | Tema | Slides |
|---|---|---|---|
| **conc** | `13_concurrency.pdf` | Concorrência, threads, troca de contexto | conc 13.2 a 13.16 |
| **excl** | `13_mutual_exclusion.pdf` | Recursos compartilhados, exclusão mútua, mensagens | excl 13.17 a 13.51 |
| **tx** | `14_t threadx_rtos.pdf` | RTOS e ThreadX | tx 14.2 a 14.67 |
| **sch** | `15_scheduling_v_oct_2023.pdf` | **Escalonamento** (tempo real, RM, EDF, PIP, PCP, bloqueio) | sch 15.1 a 15.52 |

A referência **(sch 15.N)** usa o número do **rodapé** ("Page 15.N"). Nota: no PDF a numeração pula de 15.45 para 15.48 e o slide da definição de RMA não tem rodapé (é o 15.20).

### Dois cuidados que valem nota

| Cuidado | Detalhe |
|---|---|
| **Numeração de prioridade** | No deck de escalonamento, **número maior = prioridade maior** (anotado no slide, sch 15.18). No **ThreadX**, **0 = maior prioridade** (tx 14.29). Ao passar de um para outro, **inverta**. |
| **Convenção do que vale** | O deck `sch` é de **outubro de 2023** (versão do arquivo) e traz **formalmente** os teoremas de Liu & Layland e Sha et al. A prova provavelmente usa **a notação dele**, não a de outros livros. |

### O que alunos anteriores disseram que caiu (Comentarios.md)

Relatos de **13/06/2026**, em grupo de alunos. São **de memória** ("acho que", "se não me engano") e de **outro semestre**: servem de pista, não de garantia.

| O que o aluno lembra | O que isso é | Onde estudar | Guia |
|---|---|---|---|
| "uma de **escalonamento de tarefas**; dava alguns algoritmos e precisava escalonar" | desenhar o escalonamento (RM/HPF, EDF, LLF, round robin...) | [4.6 a 4.10](15_Escalonamento.md#c4) | [G1](Revisao_e_Guia.md#g1) |
| "**cálculos** que mostram se um conjunto de tarefas é **escalonável**" | Teoremas 1, 2 e 3 (e 4/18 com bloqueio) | [4.11](15_Escalonamento.md#c4-rma) a [4.13](15_Escalonamento.md#c4-bloq) | [G2](Revisao_e_Guia.md#g2) |
| "questão envolvendo **inversão de prioridade**" | PIP, PCP, definição do professor | [4.12](15_Escalonamento.md#c4-recursos) | [G3](Revisao_e_Guia.md#g3) |
| "caiu **diagrama de tempo**" | Gantt do professor; diagramas de comunicação | [4.2](15_Escalonamento.md#c4-gantt), [2.6](13_Concorrencia_e_Exclusao_Mutua.md#c2-msg) | [G4](Revisao_e_Guia.md#g4) |
| "pediu um **diagrama de uma arquitetura cliente-servidor**" | modelo cliente-servidor por mensagens | [2.6](13_Concorrencia_e_Exclusao_Mutua.md#c2-msg), [3.3](14_RTOS_e_ThreadX.md#c3-comp) | [G5](Revisao_e_Guia.md#g5) |
| (prova de 2022) aplicação **ThreadX** com UML, `tx_application_define`, thread | questão 1 de 2022 | [3](14_RTOS_e_ThreadX.md#c3) | [G6](Revisao_e_Guia.md#g6) |
