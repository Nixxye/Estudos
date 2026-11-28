# Guia rápido — Jean (pra deixar aberto na tela durante a apresentação online)

Cartões curtos, não o texto todo — só pra lembrar a ordem das ideias e não ler nada. Texto completo e "se perguntarem" detalhado estão em `ROTEIRO_JEAN.md`.

---

### 🟦 Slide 12 — Métricas — **40s** (5min: 10s)
- **Segurança** → traços/setor vs. limite do atacante
- **Custo** → reconfigs desnecessárias, atraso, tempo, área (LUTs/FFs)
- **SMA** → latência, mensagens, contenção da ICAP
- **Comparação** (falta fazer) → 30 sementes · contínua/intermitente · 2/4/8 setores
- ⚠️ **tudo simulado** — potência estimada no Vivado 2025.2, sem placa

> Se perguntarem: **textos aleatórios + atacante simulado** · RFTC = só **ordem de grandeza**

---

### 🟦 Slide 13 — Arquitetura — **45s** (5min: 25s)
- Em **níveis**: Trigger (quando) + Escolha (qual setor/ordem) ↔ ICAP é única
- Setores sempre com proposta **pré-atualizada**
- Wooldridge: em níveis · distribuída (arbitragem central na Escolha) · deliberativa + reativa
- Inspirado em **Contract Net**
- **5 passos**: propõe → pré-seleciona → sinaliza → executa (ICAP) → ambiente atualiza

> Se perguntarem: **distribuída** pq cada setor decide sozinho qual módulo propor, mas com **arbitragem central** na Escolha pq a **ICAP é recurso único** (nem distribuída pura, nem centralizada pura) · **Blackboard** considerado e descartado · **FIPA MRM não se aplica** (canais internos do MASPY) · **deliberativa por objetivo** no Trigger (BDI: crença vs. meta) · **deliberativa por utilidade** na Escolha/Setores (custo×benefício) · **reativa por evento** (proposta recalcula quando algo muda, não por pedido/relógio) · **"híbrida em camadas" = decisão em aberto** (exigiria definir como as camadas se comunicam)

---

### 🟦 Slide 14 — Implementação — **60s** (5min: 25s)
- Pipeline: **VHDL → Vivado (synth+impl, Zynq-7020) → netlist temporizado → xsim → potência/ciclo → CSV → CPA (Python)**
- ✅ 6 passos já funcionam
- ❌ falta: catálogo por setor + MASPY lendo esse catálogo
- ⚠️ simulação, potência estimada, circuito pequeno, 1 atacante
- **Por que MASPY**: Python · BDI nativo · canais prontos · já usado na disciplina
- Descartados: JADE/Jadex/PADE (desatualizados) · SPADE (precisa servidor XMPP) · LangChain/CrewAI/MetaGPT (focados em LLM, problema aqui é numérico)

> Se perguntarem: **JADE→2017 · Jadex→2018 · PADE 2.2.4/2022** (Py3.7) · **SAIF** = registro de atividade do circuito p/ Vivado estimar potência · protótipo MASPY atual = **params fictícios, 1 rodada, sem ligação com Vivado** · SPADE: nosso SMA = **1 processo só**

---

### 🟩 Finalização — Referências + obrigado — **5–10s**
- Mostrar slide de referências, agradecer, passar. Nada a explicar.

---

**Tempo total Jean: ≈ 2min30s (15 min) · ≈ 1min (5 min)**
