# Roteiro — Jean (slides 12, 13, 14 + finalização)

Mesmas frases de antes, separadas em bullet points e com os termos-chave em **negrito** pra achar rápido. Cada slide tem a versão cheia (apresentação de 15 min) e, embaixo, a versão cortada (apresentação de 5 min). O "se perguntarem" é só pra consulta rápida se alguém da banca questionar — não precisa falar isso na fala principal.

---

## Slide 12 — Métricas (dados e comparação)
**Tempo: ≈ 40 s · versão de 5 min: ≈ 10 s**

- Pra medir **segurança**, a gente olha quantos **traços** cada setor acumulou e compara com o **limite do atacante**.
- O **custo** a gente mede pelas **reconfigurações** feitas — e quantas delas eram **desnecessárias** —, além do **atraso de disparo**, o **tempo total projetado** e a **área ocupada** no FPGA, em **LUTs e flip-flops**.
- E o próprio **SMA** a gente mede pela **latência das mensagens** e por quanto a **ICAP fica concorrida**.
- Isso tudo ainda vai ser comparado entre **políticas diferentes**, com pelo menos **30 sementes** (30 repetições da simulação), testando **ameaça contínua e intermitente**, com **2, 4 e 8 setores**.
- Essa parte da comparação **ainda está por fazer**.
- Ponto importante: os dados são **todos simulados**, com a potência **estimada pelo Vivado 2025.2** — **não temos dado real** porque não temos a placa física.

**Versão de 5 min (≈10s):**
- Rapidamente: **tudo aqui é simulação**, com a potência estimada pelo Vivado — as comparações entre políticas **ainda vamos fazer**.

**Se perguntarem:**
- Os dados são **textos claros aleatórios** e um **atacante simulado**.
- A potência é **estimada pelo Vivado** a partir da atividade do circuito simulado.
- Números da literatura, como os do **RFTC**, entram só como **ordem de grandeza**.
- **Tudo é simulação.**

---

## Slide 13 — Arquitetura
**Tempo: ≈ 45 s · versão de 5 min: ≈ 25 s**

- A arquitetura é organizada **em níveis**.
- No **nível de decisão** ficam dois agentes: o **Trigger**, que decide *quando* agir, e o de **Escolha**, que decide *qual setor* atender e *em que ordem* — já que só existe **uma ICAP** disponível pro sistema todo.
- No **nível de baixo**, cada agente de setor mantém sempre uma **proposta atualizada** de qual seria o melhor módulo pra ele naquele momento.
- Pela classificação do **Wooldridge**, essa arquitetura é **em níveis**, **distribuída** — mas com **arbitragem central** no agente de Escolha —, e tem um lado **deliberativo** e um lado **reativo**.
- A forma como eles interagem é inspirada no **Contract Net**: como as propostas já ficam sempre atualizadas, quando o sinal de troca chega, a decisão **já está pronta**.
- Resumindo em **cinco passos**: o setor propõe, a Escolha pré-seleciona, o Trigger sinaliza, a Escolha executa pela ICAP, e o ambiente atualiza.

**Versão de 5 min (≈25s):**
- A arquitetura é **em níveis**: o Trigger decide quando, a Escolha decide qual setor e em que ordem, já que a ICAP é única.
- O ciclo tem **cinco passos** — proposta, pré-seleção, sinal, execução pela ICAP e atualização do ambiente.

**Se perguntarem:**
- É **distribuída** porque cada Agente de Setor decide por conta própria qual seria o melhor módulo pra ele — **ninguém central calcula isso por ele**. Mas como a **ICAP é um recurso único** (só uma reconfiguração por vez), alguém precisa serializar o acesso — é aí que entra a **arbitragem central** no Agente de Escolha. Por isso **não é distribuída pura** (sem nenhum ponto de coordenação) **nem centralizada pura** (um único agente decidindo tudo) — é autonomia nos setores, com arbitragem só onde o recurso físico obriga a ter um árbitro.
- O **Blackboard** foi considerado, mas **não foi adotado** — hoje usamos **mensagens diretas**.
- O **FIPA MRM não se aplica**, porque o MASPY usa **canais internos**.
- É **deliberativa por objetivo** no Trigger: ele raciocina em modelo **BDI** — **crença** (traços acumulados) contra a **meta de segurança** —, e só forma a **intenção** de agir quando a meta é ameaçada.
- É **deliberativa por utilidade** na Escolha e nos Setores: eles pesam **custo×benefício numericamente** (qual módulo ou ordem dá o melhor saldo), **não é uma meta binária** como no Trigger.
- É **reativa** porque a proposta de cada setor é **recalculada no exato momento em que algo muda** (novo traço, exposição subiu) — **não por pedido** de outro agente, nem por um **ciclo de tempo fixo**. É isso que mantém a decisão sempre pronta, no espírito do Contract Net adaptado.
- Por que a classificação **"híbrida em camadas" ainda está em aberto**: essa é uma categoria formal do Wooldridge (como **TouringMachines** ou **InteRRaP**) que exige definir um **modelo específico de como as camadas se comunicam** entre si (por exemplo, a camada reativa podendo suprimir a deliberativa numa emergência). O grupo já tem comportamento deliberativo e reativo na prática, **mas ainda não modelou formalmente essa interação** — por isso preferimos descrever as duas características separadamente, em vez de assumir o rótulo fechado "híbrida".

---

## Slide 14 — Implementação
**Tempo: ≈ 60 s · versão de 5 min: ≈ 25 s**

- Esse ambiente todo vem de **simulação**.
- A gente parte do **VHDL do AES**; o **Vivado 2025.2** implementa pra FPGA **Zynq-7020** e gera um **netlist já temporizado**, com os atrasos reais do circuito.
- O **xsim** simula esse netlist, a atividade do circuito é convertida em **potência estimada** a cada ciclo de clock, e isso sai num **CSV**.
- Esse CSV é o que o nosso ataque **CPA**, em Python, usa pra medir o vazamento.
- Esses **seis passos já estão funcionando** de ponta a ponta.
- O que ainda falta é o **catálogo por setor** e o **MASPY lendo esse catálogo** pra decidir em cima dele.
- De novo, vale lembrar: **é tudo simulação**, potência estimada e não medida, num circuito pequeno e com um único atacante modelado.
- A gente escolheu o **MASPY** porque é **Python** — igual o ataque e os CSVs —, tem **BDI nativo**, canais de comunicação prontos, e o grupo já usou ele nessa disciplina.
- **JADE, Jadex e PADE** estão sem atualização recente, como a tabela mostra; o **SPADE** exige um servidor **XMPP** rodando; e **LangChain, CrewAI e MetaGPT** são voltados pra LLM, e o nosso problema aqui é **decisão numérica**, não linguagem natural.

**Versão de 5 min (≈25s):**
- O pipeline é: **VHDL → Vivado sintetiza e implementa → netlist temporizado → xsim simula e gera potência → CPA mede o vazamento**.
- Esses seis passos já funcionam; falta ligar o **catálogo por setor** ao MASPY.
- Escolhemos o **MASPY** por ser Python, ter **BDI nativo** e já termos usado na disciplina.

**Se perguntarem:**
- Datas: **JADE até 2017**, **Jadex até 2018**, **PADE 2.2.4 de 2022** (Python 3.7).
- **SAIF** é o registro da atividade do circuito simulado, de onde o Vivado estima a potência.
- Os resultados foram gerados no **Vivado 2025.2**, pra uma FPGA pequena.
- O protótipo atual em MASPY usa **parâmetros fictícios**, uma rodada só, **ainda sem ligação com o Vivado**.
- Sobre o SPADE: nosso SMA roda num **único processo de simulação**.

---

## Finalização — Referências + agradecimento
**Tempo: ≈ 5–10 s**

- Pra fechar, essas são as nossas **referências**.
- **Agradecemos** a atenção de vocês.

Não precisa de "se perguntarem" aqui — é só mostrar o slide e passar.
