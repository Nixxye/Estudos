# Temas importantes da P2 — com a fonte de cada um

Este arquivo cruza: (1) o que se repete nas **listas, tarefas e na prova de 2019**; (2) o que os **slides destacam** (caixas "Regra de Ouro", "Conceito-Chave", "Dica de Prova", "Nota", "Atenção"). Para cada tema: **explicação** + **de onde veio** (ex.: *P19 Q2 · TA Q3 · Slide A11 s.7*).

> Teoria: [Resumo_P2_Redes.md](Resumo_P2_Redes.md) · Respostas: [Gabarito_P2_Redes.md](Gabarito_P2_Redes.md) · Guias: [IP_e_Subredes_do_Zero.md](IP_e_Subredes_do_Zero.md), [Roteamento_do_Zero.md](Roteamento_do_Zero.md), [Enlace_do_Zero.md](Enlace_do_Zero.md), [Fluxo_Completo_P2.md](Fluxo_Completo_P2.md) · Treino: [Treino_P2.md](Treino_P2.md).
> Números de slide = contador impresso "n/total" de cada PDF (aproximado ±1).

---

## 0. Legenda das fontes

| Sigla | Arquivo |
|---|---|
| **P19** | 2ª avaliação (CSR30), **04/07/2019** — `prova2a-exemplo.pdf` (enunciado) e `prova2.pdf` (**com gabarito do professor**) |
| **LI** | Lista de exercícios: revisão IP (`Lista de exercícios_ revisão IP.pdf`) — IPv4, máscara, CIDR, V/F, NAT |
| **IP2** | `ip.pdf` — dois exercícios de sub-redes (4 cidades × 3 andares × 8 redes; bloco /25 com 44 e 23 PCs) |
| **TR** | Tarefa de revisão — CSMA/CD; hub × switch × roteador |
| **TA** | Tarefa ARP — PING com ARP vazio; por que broadcast; figura A, B, C, D, R1 |
| **TD** | Tarefa: cálculo de melhor caminho — Dijkstra (nó u) |
| **A7–A11** | Slides: **A7** plano de dados/IPv4/sub-redes · **A8** DHCP/NAT/IPv6 · **A9** plano de controle · **A10** enlace (MAC) · **A11** enlace 2 (ARP/Ethernet/switch/VLAN/VPN) |
> As duas provas de 2015 (`prova2-2015.docx`, `prova2-2o2015 (1).docx`) que vieram na pasta são as da **P1** (transporte) e **não** entram aqui.

---

## 1. Placar: o que mais cai

| # | Tema | P19 | LI | IP2 | TR | TA | TD | Slides que destacam |
|---|---|---|---|---|---|---|---|---|
| T1 | **Cálculo de faixa CIDR** (rede, 1º/último host, broadcast) | **Q3** | **Q3** | | | | | A7 s.32–33 |
| T2 | **Máscara de sub-rede** (o que é, /x ↔ decimal, AND) | | **Q2, Q4** | | | | | A7 s.32–33 |
| T3 | **Sub-redes e VLSM** | **Q4** | | **Q1, Q2** | | | | A8 s.11 |
| T4 | **NAT** (exemplo completo, tabela) | **Q5, Q6** | **Q5** | | | | | A8 s.15–20 |
| T5 | **DHCP** | **Q6, Q7** | | | | | | A8 s.4–10 |
| T6 | IPv4 (funcionamento), endereços públicos × privados | | **Q1, Q4** | | | | | A7 s.26–28; A8 s.15 |
| T7 | **CSMA/CD e backoff exponencial** | **Q1** | | | **Q1** | | | A10 s.26–28 |
| T8 | **Hub × switch × roteador** | (Q2) | | | **Q2** | | | A11 s.10, s.13 |
| T9 | **ARP** (request broadcast / reply unicast; fora da sub-rede) | **Q2, Q7** | | | | **Q1, Q2, Q3** | | A11 s.4–7 |
| T10 | **MAC e IP em cada salto** | **Q2** | | | | **Q3 a, b** | | A11 s.7 |
| T11 | **Switch: autoaprendizagem e inundação** | **Q2** | | | | **Q3 c** | | A11 s.11 |
| T12 | **Dijkstra (tabela)** | | | | | | **✔** | A9 s.11–14 |
| T13 | **LS × DV** | **Q8** | | | | | | A9 s.10 |
| T14 | **Intra-AS × inter-AS** | **Q9** | | | | | | A9 s.17–18, s.27 |
| T15 | **Hierarquia da Internet** | **Q10** | | | | | | A7 s.30; A8 s.12–14; A9 s.17 |
| T16 | **"Um dia na vida"** (todos os protocolos em ordem) | **Q7** | | | | **Q1** | | slide cenário (prova) |
| T17 | Entrega local × remota; gateway | **Q2** | | | | **Q3 a, b** | | A7 s.34–35 |
| T18 | LPM e agregação de rotas | | | | | | | A7 s.12; A8 s.11–12 |
| T19 | Fragmentação IP | | | | | | | A7 s.28 |
| T20 | IPv6 | | | | | | | A8 s.21–38 |
| T21 | BGP, OSPF e ICMP/traceroute | (Q9) | | | | | | A9 s.19–28 |
| T22 | Protocolos MAC: ALOHA, CSMA, CSMA/CA, RTS/CTS | (Q1) | | | | | | A10 s.14–35 |
| T23 | VLAN, trunk, STP, VPN | | | | | | | A11 s.15–21 |
| T24 | Roteador por dentro: filas, escalonamento | | | | | | | A7 s.9–23 |

**O que a prova de 2019 mostra (10 questões):**
- **Cálculos (3 a 4):** faixa CIDR (Q3), VLSM (Q4), mais NAT desenhado (Q5).
- **V/F com figura (Q2, 10 itens):** sub-rede, MACs e IPs por salto, ARP, **switch com tabela vazia** — é o item de **maior peso** (e se repete na Tarefa ARP).
- **Dissertativas de camada 2/3:** CSMA/CD + backoff (Q1), DHCP + NAT (Q6), **todos os protocolos em ordem** (Q7).
- **Comparações de roteamento:** LS × DV (Q8), intra × inter-AS (Q9), hierarquia (Q10).
- **Slides sem prova ainda (mas "podem cair"):** LPM, fragmentação, IPv6, BGP em detalhe, filas/escalonamento, ALOHA/CSMA/CA, VLAN/STP/VPN.

---

## 2. Os temas, um por um

### T1. Cálculo de faixa CIDR
- **Explicação:** dado `IP/x`: ache em qual octeto a máscara corta, o **tamanho do bloco** (256 − máscara naquele octeto), o **endereço de rede** (múltiplo do bloco), o **broadcast** (rede + bloco − 1) e os hosts (rede + 1 … broadcast − 1). `/23` ⇒ 510 hosts; `/12` ⇒ 1 048 574 hosts.
- **Referências:** **P19 Q3** (200.134.25.13/12 → 200.128.0.0 – 200.143.255.255), **LI Q3** (214.97.254.0/23 → 214.97.254.0 – 214.97.255.255). **Slides A7 s.32** (CIDR, /23 = 512 endereços), **s.33** (AND).
- **Dica:** use o **número mágico** (256 − máscara) e **sempre dê os 4 itens** (rede, 1º, último, broadcast).

### T2. Máscara de sub-rede
- **Explicação:** padrão de 32 bits com **1s no prefixo** e **0s no host**; **IP AND máscara = rede**; formas **decimal** (255.255.254.0) e **CIDR** (/23).
- **Referências:** **LI Q2** (explique e dê exemplos) e **Q4** (V/F: 255.0.0.0 = /8; 255.255.192.0 = /18). **Slides A7 s.32–33**; **A8 s.7** ("Atenção Crítica: o IP não tem validade sem a Máscara").

### T3. Sub-redes e VLSM
- **Explicação:** **sub-redes iguais** (empresta s bits, 2ˢ sub-redes) e **VLSM** (blocos de tamanhos diferentes; do maior para o menor; sem sobrepor; −2 hosts; interface do roteador conta). `P19 Q4`: 60/90/12 ⇒ **/26, /25, /28**; `IP2 Q1`: 96 redes ⇒ **/27** (30 hosts); `IP2 Q2`: **/26** e **/27** dentro de 200.10.128.0/25.
- **Referências:** **P19 Q4**, **IP2 Q1–Q2**. Slide **A8 s.11** (ISP divide /20 em 8 × /23). ⚠️ O gabarito de P19 Q4 tem uma opção com **sobreposição** (…192/28) — ver Gabarito.

### T4. NAT
- **Explicação:** o roteador troca `(IP privado, porta)` por `(IP público, porta nova)` e usa a **tabela NAT**; resposta consulta a tabela **pela porta**. Exemplo (slide): 10.0.0.1:3345 ↔ 138.76.29.7:5001. Roteador doméstico = **servidor DHCP na LAN + cliente DHCP e NAT na WAN**.
- **Referências:** **P19 Q5** (exemplo completo), **P19 Q6** (roteador sem fio), **LI Q5** (6 entradas NAT). **Slides A8 s.15–20**: privados (s.15), fronteira (16), "A ilusão do IP único" e "o desafio lógico" (17), **a tabela (18)**, **fluxo (19)**, **"A Arquitetura Comprometida": viola camadas e fim-a-fim (20)**; **A8 s.39** ("NAT não é firewall").

### T5. DHCP
- **Explicação:** **DORA** em **broadcast** (UDP 68 → 67; IP 0.0.0.0 → 255.255.255.255; MAC FF:FF…); entrega **IP, máscara, gateway e DNS**; no lar, servidor = **roteador Wi-Fi**.
- **Referências:** **P19 Q6** (DHCP nos 5 PCs) e **P19 Q7** (primeira etapa do "um dia na vida"). **Slides A8 s.4–10**: DORA (s.6), **parâmetros adicionais (s.7)**, encapsulamento camada a camada (s.8), exemplo (s.9), Wireshark e **Opção 55** (s.10).

### T6. IPv4 e endereços públicos × privados
- **Explicação:** datagrama de 20 B (versão, IHL, ToS, comprimento, ID/flags/offset, **TTL**, **protocolo**, **checksum**, IPs); serviço **melhor esforço**; privados: **10/8, 172.16/12, 192.168/16** (não exigem registro; **não roteáveis** na Internet).
- **Referências:** **LI Q1** (como funciona o IPv4), **LI Q4** (V/F: 192.168.0.1 **não** precisa de registro; 234.20.10.10 é público). **Slides A7 s.26** (cabeçalho), **A8 s.15** ("Regra de Ouro dos IPs privados").

### T7. CSMA/CD e backoff
- **Explicação:** ouvir → transmitir ouvindo → **colisão ⇒ aborta + jam 48 bits** → **backoff exponencial binário**: após n colisões, **K ∈ {0..2ⁿ−1}**, espera **K×512 tempos de bit**; objetivo: **adaptar à carga**.
- **Referências:** **P19 Q1**, **TR Q1**. **Slides A10 s.26** (CD e jam), **s.27** (backoff: 1ª {0,1}, 2ª {0..3}, 10ª {0..1023}), **s.28** (eficiência 1/(1+5 d_prop/d_trans)).

### T8. Hub × switch × roteador
- **Explicação:** camadas **1/2/3**; repetidor × **MAC** × **IP**; domínio de colisão único × por porta; broadcast: hub e switch repassam, **roteador separa**; tabela auto-aprendida × algoritmos de roteamento.
- **Referências:** **TR Q2**. **Slides A11 s.10** (hub × switch; microsegmentação), **s.13** (switch × roteador; store-and-forward; "conclusão de engenharia").

### T9. ARP
- **Explicação:** descobre o MAC a partir do IP **na mesma LAN**; **request em broadcast**, **reply em unicast**; vai **direto no quadro Ethernet (sem IP)**; tabela com **TTL ≈ 20 min**; **fora da sub-rede ⇒ ARP do gateway**; quem recebe o request já aprende o solicitante.
- **Referências:** **TA Q1** (PING), **TA Q2** (por que broadcast/unicast), **TA Q3** (figura), **P19 Q2, Q7**. **Slides A11 s.4–7** (MAC, tabela ARP, request/reply, fora da sub-rede), **s.8** (NDP no IPv6).

### T10. MAC e IP em cada salto 🔥🔥
- **Explicação:** **IP origem/destino nunca mudam; MAC muda a cada salto.** Quadro ao roteador: MAC dst = **interface do roteador** na sua sub-rede. Quadro que **sai** do roteador: MAC src = **interface de saída**.
- **Referências:** **P19 Q2 (itens 2, 4, 5, 6, 7, 10)**, **TA Q3 a, b**. **Slide A11 s.7** (**"Regra de Ouro: os MAC mudam a cada salto, os IP permanecem imutáveis"**), **A7 s.35** (o host só alcança na L2 a interface do roteador que partilha seu prefixo).

### T11. Switch: autoaprendizagem
- **Explicação:** **aprende MAC origem → porta**; **destino conhecido ⇒ só àquela porta**; **desconhecido/broadcast ⇒ inunda (todas menos a de chegada)**; tabela vazia + ARP ⇒ **inunda e aprende**.
- **Referências:** **P19 Q2 item 8**, **TA Q3 c**. **Slide A11 s.11** (self-learning, tabela MAC, plug-and-play).

### T12. Dijkstra
- **Explicação:** `D(v)` e `p(v)`; escolher o nó fora de N′ com **menor D**, adicionar, **relaxar** os vizinhos `D(v)=min(D(v), D(w)+c(w,v))`; resultado: custos, caminhos (seguindo predecessores) e **tabela de repasse**. Tarefa: u→v 1, w 3, x 5, y 8, z 8 (tudo via v).
- **Referências:** **TD**. **Slides A9 s.11** (notação), **s.12** (pseudocódigo; **"D(v) nunca aumenta"**), **s.13–14** (exemplos), **s.15** (oscilações).

### T13. LS × DV
- **Explicação:** global × local; Dijkstra × Bellman-Ford; broadcast de LSAs × troca com vizinhos; mapa da cidade × placas na esquina; contagem ao infinito (DV).
- **Referências:** **P19 Q8**. **Slide A9 s.10** (**"Conceito Chave: Link State = Mapa da Cidade; Distance Vector = Placas na Esquina"**; "LS converge rápido e sem loops; DV sofre de contagem ao infinito").

### T14. Intra-AS × inter-AS
- **Explicação:** **política**, **escala** e **desempenho**: intra = desempenho/engenharia (OSPF/RIP); inter = política/economia (BGP).
- **Referências:** **P19 Q9**. **Slides A9 s.17** (escala e autonomia), **s.18** (AS, gateway), **s.27** (**"Conceito Chave: interno é engenharia, externo é economia e soberania"**).

### T15. Hierarquia da Internet
- **Explicação:** endereçamento hierárquico (CIDR/agregação), roteamento hierárquico (AS), ISPs Tier-1/2/3 e IXPs, DNS hierárquico, camadas.
- **Referências:** **P19 Q10**. **Slides A7 s.30** (analogia postal; **agregação de rotas**), **A8 s.12–14** (ICANN → LACNIC → NIC.br → ISPs; **ASN**), **A9 s.17–18**, **A1 s.27–28** (P1: hierarquia de ISPs).

### T16. "Um dia na vida"
- **Explicação:** **DHCP → ARP → DNS → (roteamento) → TCP (3-way) → HTTP**, sobre Ethernet, com switch aprendendo MACs. Ver quadro a quadro no [Fluxo_Completo_P2.md](Fluxo_Completo_P2.md).
- **Referências:** **P19 Q7** (com figura da escola, Comcast e Google), **TA Q1** (PING com ARP vazio). Slides de DHCP (A8), ARP (A11), roteamento (A9).

### T17. Entrega local × remota (gateway)
- **Explicação:** o host faz **dois ANDs** com a **própria máscara**; redes iguais ⇒ direto (MAC do destino, via switch); diferentes ⇒ MAC do **gateway**.
- **Referências:** **P19 Q2 (itens 1, 3, 4, 9)**, **TA Q3 a, b**. **Slides A7 s.31** (**"Regra de Ouro: mesma sub-rede ⇒ L2 (switch); diferentes ⇒ L3 (roteador)"**), **s.34–35**.

### T18. Longest Prefix Match e agregação
- **Explicação:** vence o prefixo **mais longo**; **TCAM** compara em paralelo; agregação (um prefixo para milhares de redes); rotas específicas por LPM (ISPs-R-Us).
- **Referências:** (não caiu em prova ainda). **Slides A7 s.11–12**, **A8 s.11–12**.

### T19. Fragmentação IP
- **Explicação:** MTU 1500; ID igual, **MF**, **offset em blocos de 8 B**; 4000 B ⇒ 3 fragmentos (offsets 0, 185, 370); remontagem só no destino; IPv6 não fragmenta nos roteadores.
- **Referências:** **A7 s.28**.

### T20. IPv6
- **Explicação:** 128 bits; compressão `::`; cabeçalho 40 B sem checksum/fragmentação; **SLAAC** (RS/RA), **EUI-64**, **link-local fe80::/10**, **multicast** (sem broadcast), **NDP**, dual stack (AAAA), tunelamento, NAT64, "fim do NAT".
- **Referências:** **A8 s.21–44**; destaque: **s.31** ("Dica de Prova: múltiplos endereços por interface"), **s.40** (comparativo IPv4 × IPv6), **s.39** (NAT não é firewall).

### T21. BGP, OSPF e ICMP
- **Explicação:** OSPF = LS/Dijkstra, áreas (backbone/ABR); BGP = path vector, eBGP/iBGP, AS-PATH (anti-loop), NEXT-HOP, seleção (Local Pref → AS-PATH → hot potato), políticas ("pão-duro"); ICMP: tipos 0/8, 3, 11; traceroute por TTL.
- **Referências:** **A9 s.19–28**; destaque: **s.24** (ordem de seleção; "política precede eficiência"), **s.25–26** (anúncios e dual-homed), **s.28** (ICMP/traceroute).

### T22. Protocolos MAC (ALOHA, CSMA, CSMA/CA, RTS/CTS)
- **Explicação:** **Slotted ALOHA 1/e ≈ 37%**, **ALOHA puro 1/(2e) ≈ 18%**; CSMA e atraso de propagação; **CSMA/CA com ACK**; **RTS/CTS/NAV**; terminal escondido; polling e token.
- **Referências:** **A10 s.14–35**; destaque: **s.36** (**"Dica para Prova: com fio usa detecção (CD); sem fio, prevenção (CA)"**), **s.29** (**ACK obrigatório no Wi-Fi**), **s.25** (**τ, o "inimigo fundamental"**).

### T23. VLAN, trunk, STP, VPN
- **Explicação:** VLAN = switches lógicos (sub-rede e broadcast próprios; **roteador para inter-VLAN**); trunk **802.1Q** (tag 4 B, VLAN ID 12 bits); **STP** bloqueia ciclos (Ethernet sem TTL); **VPN** IP-sobre-IP criptografado; **TUN/TAP**.
- **Referências:** **A11 s.15–24**.

### T24. Roteador por dentro (filas, escalonamento)
- **Explicação:** porta de entrada autônoma (LPM em memória local), elemento de comutação (memória/barramento/crossbar), buffers e **bufferbloat**, **FIFO/Prioridade/RR/WFQ**, **tail drop/AQM/RED**.
- **Referências:** **A7 s.9–23**; destaque: **s.15** (bufferbloat), **s.17** (RTT×C), **s.20** (starvation), **s.22** (WFQ 3:1 ⇒ 75/25 Mbps), **s.23** (line rate).

---

## 3. Destaques dos slides (caixas e frases sublinhadas)

### A7 — Plano de dados, IPv4, sub-redes

| Slide | Destaque | Explicação |
|---|---|---|
| s.4–6 | **Encaminhamento (local, dados) × Roteamento (global, controle)** | forwarding = passar pelo cruzamento; routing = planejar a viagem |
| s.8 | **SDN**: controlador remoto + agentes de controle | o plano de controle sai do roteador |
| s.10 | **Por que memória local na porta?** | **gargalo zero** e **line rate**: se todas as portas consultassem a CPU, o roteador travaria |
| s.11–12 | **LPM e TCAM** | intervalos de 32 bits seriam lentos; prefixos + prefixo mais específico; TCAM compara tudo em paralelo |
| s.13 | Comutação: memória, barramento, **crossbar** | crossbar = paralelismo real; implica **filas** na saída |
| s.15 | **Bufferbloat** | buffer demais ⇒ latência altíssima ("minha internet é de 1 Gbps mas o jogo tem lag") |
| s.16 | Dimensionamento **RTT×C** (e RTT×C/√N) | 10 Gbps × 250 ms = 2,5 Gbit |
| s.20 | Prioridade ⇒ **starvation**; RR elimina; WFQ pesos | 100 Mbps, pesos 3:1 ⇒ 75/25 |
| s.23 | **Nota:** objetivo supremo do plano de dados = **line rate** | tudo em hardware descentralizado |
| s.26 | **Cabeçalho IPv4**: TTL (anti-loop), Protocolo (6/17/1), **Checksum recalculado a cada roteador** | o TTL muda |
| s.28 | **Fragmentação**: **Offset = 185** porque conta blocos de 8 B | 1480/8; remontagem só no destino; IPv6 não fragmenta |
| s.29 | O IP identifica a **interface**; **cada interface do roteador em sub-rede diferente** | |
| s.30 | **Hierarquia e agregação** (analogia postal) | roteador no Japão tem só 200.0.0.0/8 |
| s.31 | **Regra de Ouro:** mesma sub-rede ⇒ **L2 (switch)**; diferentes ⇒ **L3 (roteador)** | "ilhas" |
| s.33 | **AND da máscara** (200.23.16.14 /23 → 200.23.16.0) | onde a máscara é 1, o bit passa; onde é 0, zera |
| s.34 | **Decisão local × remota** (2 ANDs) | redes iguais ⇒ MAC do destino; diferentes ⇒ MAC do gateway |
| s.35 | **Regra de Ouro do encaminhamento:** o host só alcança na L2 a **interface do roteador do seu prefixo** | |
| s.36 | **O Grande Quadro:** ler o IP, **LPM**, comutar antes que o próximo pacote chegue | |

### A8 — DHCP, NAT, IPv6

| Slide | Destaque | Explicação |
|---|---|---|
| s.5 | DHCP: servidor **embutido no roteador Wi-Fi** | plug-and-play, mobilidade |
| s.6 | **DORA em broadcast** | cliente sem IP |
| s.7 | **"O IP não tem validade sem a Máscara"** | sem ela, nem fala com o switch local |
| s.8 | DHCP é protocolo de **aplicação** (UDP 68→67; IP 255.255.255.255; MAC FF:…) | encapsulamento camada a camada |
| s.10 | **Opção 55** (cliente pede máscara, roteador, DNS) | Wireshark |
| s.11–12 | ISP divide **/20 em 8 × /23**; rota **mais específica** vence por LPM | |
| s.13–14 | ICANN → **LACNIC → NIC.br** → ISPs/RNP; **ASN** | |
| s.15 | **Regra de ouro dos IPs privados** (10/8, 172.16/12, 192.168/16) | não roteáveis; NAT na borda |
| s.16 | Roteador = **servidor DHCP na LAN, cliente DHCP na WAN** | |
| s.17 | **"Desafio lógico"**: mesmo IP de origem para todos, como devolver a resposta? | porta |
| s.18–19 | **Tabela NAT** e **fluxo em 4 passos**; mesma porta interna → portas externas diferentes | > 60 000 conexões |
| s.20 | **A arquitetura comprometida**: viola camadas e fim-a-fim; NAT traversal | solução = IPv6 |
| s.21–23 | IPv6: 128 bits; cabeçalho fixo 40 B; **sem checksum, sem fragmentação** | foco em velocidade |
| s.24–25 | **Dual stack** (AAAA × A) e **tunelamento** (protocolo 41) | |
| s.27–29 | **/64** e **SLAAC**; **EUI-64** (FFFE + inverter o 7º bit) | |
| s.31 | **Dica de prova:** múltiplos endereços por interface (link-local + globais) | |
| s.33–36 | **link-local**, **sem broadcast** (multicast), **solicited-node** substitui o ARP | |
| s.39 | **"NAT não é firewall"**; **NAT64** | |
| s.40 | **Quadro IPv4 × IPv6** | |

### A9 — Plano de controle

| Slide | Destaque | Explicação |
|---|---|---|
| s.5–6 | Controle **tradicional** (por roteador) × **SDN** (controlador) | |
| s.8–9 | **Grafo e custos**; custo do caminho = soma | |
| s.10 | **"LS = Mapa da cidade; DV = Placas na esquina"** | global × local |
| s.11 | **Premissa:** no LS o roteador **não confia na "fofoca" dos vizinhos** | calcula tudo sozinho |
| s.12 | **Regra de ouro: D(v) nunca aumenta**; complexidade O(n²) | |
| s.13–14 | **Exemplos de Dijkstra** (u→z = 4: u→x→y→z) | |
| s.15 | **Oscilações** com custos por carga ⇒ jitter | métricas estáticas |
| s.16 | **BGP: vetor de caminho**; AS-PATH previne loops | |
| s.17 | **Escala + autonomia administrativa** | |
| s.20 | **OSPF: áreas**, backbone, ABR | reduz o Dijkstra |
| s.21 | **eBGP × iBGP** | |
| s.24 | **Ordem de seleção BGP** (Local Pref → AS-PATH → hot potato); **política precede eficiência** | |
| s.25 | **"BGP é pão-duro"**: não anuncia rota que não gera receita | |
| s.26 | **Dual-homed**: X não dá trânsito grátis | |
| s.27 | **Intra-AS = engenharia; inter-AS = economia/soberania** | |
| s.28 | **ICMP** (tipos 0/8, 3, 11) e **traceroute** por TTL | |

### A10 — Enlace e MAC

| Slide | Destaque | Explicação |
|---|---|---|
| s.4–5 | **Hop-by-hop**; analogia Joinville → Versalhes | datagrama igual, protocolo muda |
| s.6 | **Por que confiabilidade no enlace e no transporte?** | recuperação local é mais rápida |
| s.12 | **Restrição:** coordenar o canal **pelo próprio canal** | |
| s.13 | **Protocolo ideal:** R para 1 nó; R/M para M nós; descentralizado; simples | |
| s.15 | **Física da colisão** (+5 V + −5 V = 0 V) | |
| s.20 | **Slotted ALOHA 37%** | |
| s.22 | **ALOHA puro 18%** (janela 2×T) | |
| s.25 | **τ = d/v** "o inimigo fundamental" | CSMA morre em WAN/satélite |
| s.26 | **CSMA/CD: ouve enquanto fala + jam 48 bits** | |
| s.27 | **Backoff exponencial binário** | {0..2ⁿ−1} × 512 bit |
| s.28 | **Eficiência** 1/(1+5 d_prop/d_trans) | |
| s.29 | **Diferença-chave: ACK obrigatório no Wi-Fi** | |
| s.30–31 | **RTS/CTS** e **NAV**; **desligado por padrão** | |
| s.32 | **Paradoxo do AP central** | |
| s.36 | **Dica para prova: com fio = CD; sem fio = CA** | |

### A11 — MAC, ARP, Ethernet, switch

| Slide | Destaque | Explicação |
|---|---|---|
| s.3 | **MAC = CPF; IP = CEP** | MAC permanente, IP muda com a rede |
| s.5 | Cada interface tem **par (IP, MAC)** | |
| s.6 | **ARP:** tabela com **TTL ≈ 20 min** | plug-and-play |
| s.7 | **ARP Request (broadcast FF:…) / Reply (unicast)**; **sem cabeçalho IP** | |
| s.8 | **Fora da sub-rede: ARP do roteador**; **regra de ouro: MAC muda por salto, IP não** | |
| s.9 | **NDP/multicast** no IPv6 | NIC descarta em hardware |
| s.11 | **Quadro Ethernet**: preâmbulo, MAC, tipo, 46–1500, CRC; CRC ruim ⇒ descarta | |
| s.12 | **Hub × switch**; microsegmentação | |
| s.13 | **Self-learning** e **flooding** | |
| s.14 | **Domínio de broadcast**; roteador é a fronteira; **broadcast storm** | |
| s.16 | **Switch × roteador**, ambos **store-and-forward** | |
| s.17 | **SDN: match-plus-action** | |
| s.19–20 | **VLAN** e **trunk 802.1Q** (tag 4 B, 12 bits) | |
| s.22 | **STP**: loops L2 (sem TTL) | |
| s.23 | **Inter-VLAN** exige roteador | |
| s.25–29 | **VPN IP-sobre-IP**, **TUN/TAP**, **modo promíscuo** | |

---

## 4. Estratégia de estudo (por retorno de nota)

1. **Dia 1 — cálculos de IP (T1–T3):** refaça **P19 Q3, Q4, LI Q3, IP2 Q1–Q2** sem olhar; treine a receita do bloco mágico ([IP_e_Subredes_do_Zero.md](IP_e_Subredes_do_Zero.md) §2–§5).
2. **Dia 2 — endereços por salto e ARP/switch (T9–T11, T17):** **P19 Q2 inteira** (10 itens) e **TA Q1–Q3**; use a receita do [Enlace_do_Zero.md §12](Enlace_do_Zero.md).
3. **Dia 3 — dissertativas:** NAT (T4), DHCP (T5), **"um dia na vida" (T16)**, CSMA/CD (T7), hub × switch × roteador (T8).
4. **Dia 4 — roteamento:** Dijkstra (TD + exemplos), **LS × DV, intra × inter-AS, hierarquia** (T12–T15); leia [Roteamento_do_Zero.md](Roteamento_do_Zero.md).
5. **Véspera:** releia a seção 1 (placar), os destaques "Regra de Ouro/Dica de prova" e faça o [Treino_P2.md](Treino_P2.md).

> **Sinal de alerta:** se você não consegue, sem consultar, (a) escrever os **MAC e IP de um quadro antes e depois do roteador**, (b) dizer o que o **switch faz com tabela vazia**, (c) calcular **rede/broadcast de um /12 ou /23**, e (d) montar uma **tabela de Dijkstra**, ainda não está pronto — são as mais cobradas.
