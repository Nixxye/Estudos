# Checklist — Proposta de Projeto Final (Grupo 9) vs. pedido da Profa. Célia

Comparei `Proposta_PF_Grupo9.pptx` (15 slides) com `10.SMA_2026_2-27-11-26.pdf` (a agenda/pedido da professora). **Veredito geral: o conteúdo está praticamente completo** — o slide de Arquitetura e o de Implementação, em particular, seguem quase item por item as próprias categorias que a professora listou. O risco real não é conteúdo faltando, é **tempo**: 15 slides densos em 15 minutos é apertado.

---

## 1. Elementos básicos

| Pedido | Atendido? | Onde |
|---|---|---|
| Título do projeto | ✅ | Slide 1 |
| Motivação | ✅ | Slide 2 |
| Problema | ✅ | Slide 2 |
| Questão(ões) de pesquisa | ✅ | Slide 4 — QP1, QP2, QP3, cada uma com "como medir" |
| Contribuição científica esperada (pode citar artigos relacionados) | ✅ | Slide 5 — 3 contribuições + tabela com 5 trabalhos relacionados (RFTC, Kian et al., Bommana et al., Cho et al., Vipin & Fahmy) |
| Impacto na sociedade | ✅ | Slide 6 |

## 2. Pré-projeto de agentes

| Pedido | Atendido? | Onde |
|---|---|---|
| Ambiente: observável total/parcial | ✅ | Slide 7 — "parcialmente observável" |
| Ambiente: determinístico/estocástico | ✅ | Slide 7 — "estocástico" |
| Ambiente: episódico/sequencial | ✅ | Slide 7 — "sequencial" |
| Ambiente: estático/dinâmico | ✅ | Slide 7 — "dinâmico" |
| Ambiente: discreto/contínuo | ✅ | Slide 7 — "contínuo" |
| Tipos de agente: reflexivo simples | ✅ | Slide 7 — justificado por que **não** se aplica |
| Tipos de agente: reflexivo com estado | ✅ | Slide 7 — Agente Trigger |
| Tipos de agente: orientado a objetivo (BDI) | ✅ | Slide 7 — Agente Trigger |
| Tipos de agente: orientado a utilidade | ✅ | Slide 7 — Agente de Escolha e Agentes de Setor |
| Tipos de agente: com aprendizado | ✅ | Slide 7 — citado como extensão opcional |
| Medidas de desempenho / métricas | ✅ | Slide 11 — Segurança, Custo, SMA, Comparação |
| Tabela PEAS | ✅ | Slides 8, 9, 10 — uma tabela por tipo de agente (Trigger, Escolha, Setor) |
| Tipos de dados (reais, sintéticos, bases públicas) | ✅ | Slide 11 — Simulados, Sintéticos, Reais (nenhum), Públicos |
| Raciocínio dos agentes (simbólico/reativo/híbrido/BDI/planning) | ✅ | Slide 7 — "Prático (BDI)", citando Wooldridge cap. 4 |

## 3. Modelagem

| Pedido | Atendido? | Onde |
|---|---|---|
| Um método de modelagem (Prometheus, Tropos, UML, Gaia ou AUML) | ✅ | Slide 12 — Prometheus (System Overview: agentes, perceptos, ações, dados, mensagens) |
| Requisitos iniciais e finais (explícito) | ⚠️ **parcial** | Não há um rótulo "requisitos iniciais / finais" separado — está implícito no objetivo (slide 1/3) e no fluxo de interação (slide 13). Se a professora checar isso literalmente, considere adicionar uma frase rápida no slide 12 ou 13: *"Requisito inicial: nenhuma coordenação entre setores. Requisito final: SMA de 2 níveis decidindo quando/onde/para qual módulo."* |
| Projeto detalhado (UML: sequência, atividades, classes) | ⚠️ **parcial** | O slide 13 tem uma sequência numerada (1–5: setor propõe → Escolha guarda → Trigger sinaliza → Escolha executa → ambiente atualiza), que **funciona como** um diagrama de sequência informal, mas não está rotulado como tal nem desenhado no formato UML. Baixo risco, mas fácil de blindar: basta falar explicitamente "isto é o nosso diagrama de sequência" ao mostrar o slide 13. |

## 4. Arquitetura

| Pedido | Atendido? | Onde |
|---|---|---|
| Centralizada / Distribuída / Em níveis / Reativa / Deliberativa / Híbrida / FIPA MRM / Blackboard | ✅✅ | Slide 13 — classificação explícita em **quase todas** as categorias que a professora listou (em níveis, distribuída com arbitragem central, deliberativa BDI+utilidade, reativa por evento, Blackboard considerado e descartado, FIPA MRM "não se aplica"). Este é o slide mais alinhado ao pedido literal da professora. |

## 5. Implementação

| Pedido | Atendido? | Onde |
|---|---|---|
| Qual ferramenta de desenvolvimento do protótipo + justificativa | ✅✅ | Slide 14 — tabela comparando MASPY (escolhida) contra JADE/Jadex, SPADE, PADE e LangChain/CrewAI/MetaGPT, com motivo de descarte de cada uma |
| Engajar com a opção de "autonomous language agents" (AutoGPT, BabyAGI, AutoGen, SOP) | ✅ | Slide 14 — justifica por que LLM não é necessário no laço de decisão (decisão numérica com custo/orçamento) |

## 6. Geral

| Item | Status |
|---|---|
| Referências (Wooldridge, Russell & Norvig, Prometheus, Contract Net, MASPY + 7 trabalhos relacionados) | ✅ Slide 15, bem completo |
| Nomes do grupo e tema batem com o PDF da professora (Grupo 9 · FPGA em Segurança) | ✅ |

---

## O que eu realmente ajustaria antes de apresentar

1. **Tempo é o risco real, não conteúdo.** Com 15 slides densos (3 tabelas PEAS, 1 tabela de trabalhos relacionados, 1 tabela de frameworks) em 15 minutos, dá ~1 min/slide em média — **apertado, mas viável se ensaiado cronometrado**. Estimativa de orçamento por slide:

   | Slide | Conteúdo | Tempo sugerido |
   |---|---|---|
   | 1 | Capa | 10–15 s |
   | 2 | Motivação/problema | 50–60 s |
   | 3 | Como a defesa funciona | 50–60 s |
   | 4 | 3 questões de pesquisa | 80–90 s |
   | 5 | Contribuição + trabalhos relacionados | 70–80 s |
   | 6 | Impacto | 40–50 s |
   | 7 | Ambiente + tipos de agente + raciocínio | 70–80 s |
   | 8–10 | 3 tabelas PEAS | 40–45 s **cada** (não leia a tabela inteira, aponte os pontos-chave) |
   | 11 | Métricas e dados | 55–60 s |
   | 12 | Diagrama Prometheus | 40–45 s |
   | 13 | Arquitetura | 70–80 s |
   | 14 | Implementação (MASPY vs. outros) | 70–80 s |
   | 15 | Referências | 5–10 s (mostrar e passar, não ler) |

   **Total ≈ 13–14 min de fala**, deixando ~1 min de folga/transições entre os 4 apresentadores — **sem tempo de sobra para perguntas durante a fala**; só no final, se a professora permitir.

2. **Slide 6 (Impacto):** ao extrair o texto automaticamente, os itens "02" e "03" apareceram sem título junto deles (provável só artefato de ordem de leitura do arquivo, não do slide em si — os títulos "Defesa com custo controlado" e "Método reproduzível e gratuito" existem no slide, só vieram depois na extração). **Confira visualmente** se os 3 itens do slide 6 aparecem com número + título + texto alinhados; se dois deles estiverem sem título visível, é só reatribuir o texto à caixa certa.

3. Se quiser blindar 100% contra uma leitura literal do pedido, adicione no slide 12 ou 13 uma frase curta rotulando explicitamente "requisitos iniciais/finais" e "diagrama de sequência" (itens 3.1 e 3.2 acima) — mas isso é refinamento, não uma lacuna que compromete a nota.

**Resumo:** conteúdo essencialmente completo e bem alinhado ao pedido (os slides de Arquitetura e Implementação, em especial, parecem ter sido montados em cima da própria lista da professora). O trabalho real agora é **ensaiar cronometrado** para caber nos 15 minutos com os 4 apresentadores.
