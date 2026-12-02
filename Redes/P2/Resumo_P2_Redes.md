# Redes de Computadores 1 — Resumo para a P2

> Baseado nos slides **A7–A11** (Plano de dados, DHCP/NAT/IPv6, Plano de controle, Enlace, Enlace 2/ARP/Ethernet), nas listas e tarefas (IP, NAT, ARP, Dijkstra, CSMA/CD, hub × switch × roteador) e na **prova de 2019 (CSR30) com gabarito do professor**.
> Legenda: 🔥 cai muito · ⭐ importante · (sem marca) apoio. *(além dos slides)* = ajuda a entender, fora do que é cobrado.
> Guias complementares: [IP_e_Subredes_do_Zero.md](IP_e_Subredes_do_Zero.md) · [Roteamento_do_Zero.md](Roteamento_do_Zero.md) · [Enlace_do_Zero.md](Enlace_do_Zero.md) · [Fluxo_Completo_P2.md](Fluxo_Completo_P2.md) · [Gabarito_P2_Redes.md](Gabarito_P2_Redes.md) · [Temas_Importantes_Referencias_P2.md](Temas_Importantes_Referencias_P2.md) · [Treino_P2.md](Treino_P2.md).

---

## Mapa da matéria

| Aula | Tema | Peso |
|---|---|---|
| A7 | Camada de rede: **plano de dados**, roteador por dentro, filas, **IPv4, sub-redes, CIDR, máscaras** | 🔥 |
| A8 | **DHCP, NAT**, endereços privados, hierarquia de endereços, **IPv6** | 🔥 (DHCP, NAT) ⭐ (IPv6) |
| A9 | **Plano de controle**: LS (Dijkstra) × DV, **AS, OSPF, BGP**, ICMP, SDN | 🔥 (LS×DV, intra×inter-AS, Dijkstra) |
| A10 | **Enlace**: serviços, **MAC (ALOHA, CSMA, CSMA/CD, CSMA/CA)**, backoff | 🔥 |
| A11 | **MAC e ARP**, Ethernet, **switch**, VLAN, STP, VPN | 🔥🔥 (ARP, endereços por salto, switch) |

**O que a prova de 2019 cobrou (10 questões):** (1) CSMA/CD + backoff · (2) **V/F com figura (sub-redes, ARP, MAC/IP por salto, switch)** · (3) **faixa CIDR** (/12) · (4) **sub-redes de tamanhos diferentes (VLSM)** · (5) **NAT** completo · (6) roteador sem fio: DHCP + NAT · (7) **"um dia na vida": todos os protocolos em ordem** · (8) **LS × DV** · (9) **intra-AS × inter-AS** · (10) **hierarquia da Internet**.

## Mapa de estudo: plano de dados × plano de controle × enlace

A matéria dos slides se divide em **três blocos**: dois planos da camada de rede (A7–A9) e a camada de enlace (A10–A11), que **não pertence a nenhum dos planos**. A **tabela de repasse** é a ponte: o plano de controle a **escreve**, o plano de dados a **lê**.

```
┌───────────────────── CAMADA DE REDE (A7 a A9) ─────────────────────┐
│                                                                    │
│  PLANO DE DADOS   ◄──  tabela de repasse  ──►  PLANO DE CONTROLE   │
│  A7 e A8                (controle escreve,      A9                 │
│  encaminhar             dados lê)               calcular rotas     │
│  por pacote             SDN / OpenFlow          visão global       │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
┌──────── FORA DOS DOIS PLANOS: CAMADA DE ENLACE (A10, A11) ─────────┐
│  MAC, ARP, Ethernet, switch, VLAN, STP, VPN                        │
└────────────────────────────────────────────────────────────────────┘
```

| Região | Aula e slides | Tema | Seção deste resumo |
|---|---|---|---|
| **Dados** | A7 s9–13 | roteador por dentro: porta de entrada, LPM, comutação | §1.2, §1.3 |
| | A7 s14–22 | filas, buffer, descarte, escalonamento (FIFO, prioridade, RR, WFQ) | §1.4 |
| | A7 s26 e s28 | cabeçalho IPv4 e fragmentação | §2 |
| | A7 s27 e s29–36 | endereçamento, sub-redes, CIDR, máscara AND, local × remoto | §3 |
| | A8 s4–10 | DHCP (DORA, encapsulamento) | §4 |
| | A8 s11–14 | endereços hierárquicos, rotas mais específicas, NIC.br | §3, §7.5 |
| | A8 s15–20 | endereços privados e NAT | §5 |
| | A8 s21–43 | IPv6: datagrama, transição, SLAAC, EUI-64, multicast, IPv4 × IPv6 | §6 |
| **Controle** | A9 s7–10 | grafo, custos, classificação dos algoritmos (LS × DV) | §7.1, §7.2 |
| | A9 s11–15 | Dijkstra | §7.3 |
| | A9 s16–18 e s27 | escala, AS, por que intra e inter-AS são diferentes | §7.5 |
| | A9 s19–20 | OSPF e RIP | §7.6 |
| | A9 s21–26 | BGP: atributos, anúncios, seleção, políticas | §7.6 |
| | A9 s28 | ICMP, ping e traceroute | §7.7 |
| **Os dois** | A7 s6–8 e A9 s3–6 | definição dos planos, controle tradicional × SDN | §1.1 |
| | A7 s6 e A9 s3 | tabela de repasse | §1.1, §7.1 |
| | A9 s29–30 e A11 s14 | SDN e generalização do hardware (OpenFlow) | §7.8, §9.4 |
| **Enlace** | A10 s3–9 | serviços, adaptadores, quadros | §8.1 |
| | A10 s10–37 | acesso ao meio: TDMA, FDMA, ALOHA, CSMA, CSMA/CD, CSMA/CA, RTS/CTS, token | §8.2 |
| | A11 s3–8 | MAC, ARP, NDP | §9.1, §9.2 |
| | A11 s9–14 | Ethernet, hub × switch, self-learning, broadcast, switch × roteador | §9.3 a §9.5 |
| | A11 s15–18 | VLAN, 802.1Q, STP | §9 |
| | A11 s19–25 | VPN, TUN/TAP | §9 |

**Peso em slides (aproximado):** dados ≈ 81 (A7 e A8) · enlace ≈ 62 (A10 e A11) · controle ≈ 31 (A9). Estudar só os dois planos deixa de fora cerca de 40% dos slides.

**Observações de classificação:**
- A8 é plano de dados porque os próprios slides o dizem: o s3 de A8 é a "revisão do plano de dados" e o s44 o resume como "O Plano de Dados na Camada de Rede".
- **DHCP** é protocolo de aplicação, mas os slides o colocam em A8 junto do endereçamento.
- **ICMP** está na parte "Como diagnosticar a rede" da aula de controle (A9 s28).
- **NAT e IPv6** mexem no cabeçalho de cada pacote, então ficam no plano de dados *(classificação nossa; os slides não rotulam o plano)*.
- O **aprendizado automático de MACs do switch** lembra o plano de controle, mas os slides o tratam como enlace (A11 s11).

---

# 1. Camada de rede (A7)

## 1.1 Duas funções-chave 🔥

| | **Encaminhamento (forwarding)** | **Roteamento (routing)** |
|---|---|---|
| O que é | levar o pacote da **interface de entrada** à **de saída** certa | calcular a **rota fim-a-fim** |
| Escopo | **local** (um roteador) | **global** (vários roteadores) |
| Plano | **dados** (hardware, nanossegundos) | **controle** (software, ms a s) |
| Analogia | passar por um cruzamento e pegar a saída | planejar a viagem no GPS |
- **Hosts de borda:** no emissor encapsulam o segmento em **datagrama IP**; no receptor desencapsulam e entregam ao transporte.
- **Roteadores:** operam até a **camada 3**; leem o cabeçalho IP e encaminham.
- **Controle tradicional:** algoritmo de roteamento **em cada roteador** (OSPF, BGP) que preenche a **tabela local**. **SDN:** **controlador remoto** com visão global; **agentes de controle** nos roteadores só **instalam** as regras.

## 1.2 O roteador por dentro 🔥
```
 Portas de entrada ──► Elemento de comutação ──► Portas de saída
   (LPM na tabela local,     (memória, barramento     (buffers + escalonamento
    em hardware, line rate)    ou crossbar)             + enlace físico)
 Processador de roteamento (software): algoritmos, atualiza as tabelas locais
```
- **Porta de entrada** é **autônoma**: física → enlace → rede (lê o IP de destino, faz **match** na **cópia local** da tabela). Memória local para **não gargalar** na CPU e processar **na velocidade da linha**.
- **Elemento de comutação:** (1) **via memória** (1ª geração; pacote copiado 2×; limite ≈ B/2); (2) **via barramento** (1 pacote por vez); (3) **crossbar** (paralelo, *non-blocking*). Com 3 entradas para 1 saída, **formam-se filas** (buffers inevitáveis).

## 1.3 Longest Prefix Match (LPM) 🔥
A tabela guarda **prefixos**, não intervalos (comparar limites de 32 bits seria lento). Com várias correspondências, **vence o prefixo MAIS LONGO** (mais específico).

| Prefixo | Interface |
|---|---|
| 200.23.16.0/21 | 0 |
| 200.23.24.0/24 | 1 |
| 200.23.24.0/21 | 2 |
| 0.0.0.0/0 (padrão) | 3 |
Pacote para **200.23.24.5**: casa com `/24` (interface 1) e `/21` (interface 2) → **vence a 1** (24 bits > 21 bits). Implementação em hardware: **TCAM** (bits 0, 1, * ; compara com todas as linhas **em paralelo**, num ciclo).

## 1.4 Filas, buffers e escalonamento
- **Por que há fila na saída:** a malha entrega mais rápido do que a taxa do enlace de saída. **Fila cheia ⇒ descarte** (perda). O descarte é o sinal que o TCP usa para reduzir a janela.
- **Buffer pequeno** ⇒ muitas perdas. **Buffer excessivo (bufferbloat)** ⇒ **latência altíssima** (prejudica VoIP e jogos).
- **Dimensionamento:** regra clássica `Buffer = RTT × C` (RTT ≈ 250 ms; C = 10 Gbps ⇒ 2,5 Gbit). Atualizada, com **N** fluxos: `RTT × C / √N`.
- **Escalonamento ("quem sai primeiro?")**
  | Política | Funcionamento | Observação |
  |---|---|---|
  | **FIFO** | ordem de chegada | fila de supermercado |
  | **Prioridade** | sempre a classe mais alta não vazia | risco de **starvation (inanição)** |
  | **Round Robin (RR)** | percorre as classes ciclicamente | elimina starvation |
  | **WFQ** | RR com **pesos** `wᵢ/Σwⱼ` da banda | ex.: 100 Mbps, pesos 3:1 ⇒ **75 e 25 Mbps** |
- **Descarte:** **Tail Drop** (descarta o que chegou), **Drop Priority** (por classe), **AQM/RED** (descarta/marca **antes** de encher, para avisar o TCP).
- A neutralidade da rede é aplicada ou violada no escalonamento.

---

# 2. O datagrama IPv4 🔥

```
|Versão(4)|IHL(4)|ToS/DiffServ(8)|        Comprimento total (16)        |
|        Identificador - ID (16)  |Flags(3)|   Offset de fragmento (13)  |
|   TTL (8)    |  Protocolo (8)   |       Checksum do cabeçalho (16)     |
|                        IP de origem (32)                                |
|                        IP de destino (32)                               |
|                        Dados (segmento TCP/UDP)                         |
```
- Cabeçalho **20 bytes** (sem opções). **TTL:** decrementado a cada salto; evita loops (quando chega a 0, o roteador descarta e manda **ICMP tipo 11**). **Protocolo:** quem recebe no destino (**6 = TCP, 17 = UDP, 1 = ICMP**). **Checksum:** recalculado em **todo roteador** (porque o TTL muda).
- **Fragmentação:** **MTU** = limite do quadro de enlace (Ethernet: **1500 B**). Os fragmentos são criados nos roteadores; a **remontagem só ocorre no destino final**. Campos: ID (igual em todos os fragmentos), **MF** (more fragments) e **offset em blocos de 8 bytes**.
  **Exemplo (slide):** datagrama de **4000 B** (20 B de cabeçalho + 3980 B de dados), MTU 1500:
  | Fragmento | Tamanho | Dados | MF | Offset |
  |---|---|---|---|---|
  | 1º | 1500 B | 1480 | 1 | **0** |
  | 2º | 1500 B | 1480 | 1 | **185** (1480/8) |
  | 3º | 1040 B | 1020 | 0 | **370** (2960/8) |
- **IPv6:** os roteadores **não fragmentam**; se o pacote é grande, descartam e mandam **ICMPv6 Packet Too Big**.

---

# 3. Endereçamento IPv4: sub-redes, CIDR e máscaras 🔥🔥

- **32 bits** (4 octetos, 0–255 cada, ≈ 4,3 bilhões). Dividido em **prefixo (rede)** e **sufixo (host)**.
- O IP identifica a **interface**, não o computador. **Cada interface de um roteador pertence a uma sub-rede diferente.**
- **Sub-rede:** conjunto de interfaces com o mesmo prefixo que se falam **sem roteador** (uma "ilha" ao tirar o roteador). **Mesma sub-rede ⇒ camada 2 (switch); sub-redes diferentes ⇒ camada 3 (roteador).**
- **CIDR** `a.b.c.d/x`: `x` = bits do prefixo. **Máscara** = `x` bits 1 + restante 0.
  - **/23** ⇒ 255.255.254.0 ⇒ 2⁹ = **512** endereços ⇒ **510** hosts (−2: rede e broadcast).
- **Operação AND:** `rede = IP AND máscara`. Ex.: 200.23.16.14 /23 → 11001000.00010111.0001000**0**.00001110 AND 11111111.11111111.1111111**0**.00000000 = **200.23.16.0**.
- **Entrega local × remota 🔥:** o host faz **dois ANDs** (seu IP e o IP de destino com a **sua máscara**).
  - Redes **iguais** ⇒ **mesma sub-rede**: envia o quadro direto ao **MAC do destino** (via switch); **o roteador não participa**.
  - Redes **diferentes** ⇒ envia ao **MAC do gateway padrão** (interface do roteador **na sua sub-rede**); o IP de destino é preservado.
- **Hierarquia e agregação:** `ICANN/IANA → LACNIC → NIC.br/Registro.br → ISPs (e RNP) → organizações`. Um roteador no Japão tem **uma rota** `200.0.0.0/8` para toda a América Latina.
  **Exemplo (slide):** o ISP tem **200.23.16.0/20** e cria **8 sub-redes /23** (empresta 3 bits): `200.23.16.0/23`, `.18.0/23`, `.20.0/23`, … `.30.0/23`. Um ISP concorrente pode anunciar uma **rota mais específica** (`200.23.18.0/23`) e, pelo **LPM**, esse tráfego vai para ele.
- **Endereços privados (não roteáveis na Internet):** `10.0.0.0/8`, `172.16.0.0/12` (172.16–172.31), `192.168.0.0/16`. Roteadores do núcleo **descartam** pacotes com origem privada ⇒ para acessar a Internet é preciso **NAT**.
- **Calculando a faixa (receita):**
  1. Converta o octeto onde cai a máscara para binário.
  2. **Rede** = zere os bits de host. **Broadcast** = coloque 1 em todos os bits de host.
  3. **1º host** = rede + 1; **último host** = broadcast − 1.
  Exemplo da P2 2019: **200.134.25.13/12** → rede **200.128.0.0**, 1º host **200.128.0.1**, último **200.143.255.254**, broadcast **200.143.255.255**. (Detalhes e mais exemplos em IP_e_Subredes_do_Zero.)

---

# 4. DHCP (A8) 🔥

**Objetivo:** o host **recebe o IP automaticamente** (plug-and-play, mobilidade, reaproveita IPs). Alternativa: **configuração estática** (servidores).
- **DHCP** é um **protocolo de aplicação** sobre **UDP** (cliente **68** → servidor **67**). Em casa/pequena empresa o servidor DHCP é um **serviço do roteador Wi-Fi**.
- **Ciclo DORA (broadcast):** **D**iscover ("há algum servidor?") → **O**ffer ("tenho este IP") → **R**equest ("aceito") → **A**CK ("confirmado, é seu").
- **Encapsulamento:** `Ethernet (dst FF:FF:FF:FF:FF:FF) | IP (src 0.0.0.0 → dst 255.255.255.255) | UDP (68 → 67) | DHCP`.
- **O DHCP entrega mais que o IP:** **máscara**, **gateway (roteador de primeiro salto)**, **servidor DNS** (e tempo de concessão). Sem a **máscara** o host não distingue destino local de remoto (⚠️ "IP não tem validade sem máscara").
- O cliente usa as **opções** do pedido (Opção 55: lista de parâmetros pedidos: máscara, roteador, DNS).
- **Roteador doméstico:** **servidor DHCP na LAN** (entrega IPs privados) e **cliente DHCP na WAN** (recebe 1 IP público do ISP) + **NAT**.

---

# 5. NAT (A8) 🔥🔥

**Problema:** IPv4 esgotou; IPs privados não saem à Internet. **NAT:** o roteador de borda faz o "tradutor": toda a rede local aparece como **um único IP público**.

**Regras do roteador NAT**
1. **Saída:** troca `(IP privado, porta origem)` por `(IP público do NAT, nova porta)`.
2. **Tabela NAT:** guarda a relação `(IP público, porta nova) ↔ (IP privado, porta original)`.
3. O servidor remoto responde ao **IP público e à porta nova** (não sabe que há NAT).
4. **Entrada:** o NAT consulta a tabela **pela porta** e reescreve destino para `(IP privado, porta original)`.

**Exemplo (slide):** NAT 138.76.29.7, LAN 10.0.0.0/24 (roteador LAN 10.0.0.4), servidor 128.119.40.186:80.

| Passo | Segmento |
|---|---|
| 1. Host 10.0.0.1 envia | S = 10.0.0.1, **3345** → D = 128.119.40.186, 80 |
| 2. NAT altera a origem | S = **138.76.29.7, 5001** → D = 128.119.40.186, 80 |
| 3. Resposta do servidor | S = 128.119.40.186, 80 → D = **138.76.29.7, 5001** |
| 4. NAT desfaz | S = 128.119.40.186, 80 → D = **10.0.0.1, 3345** |
**Tabela NAT:** `WAN: 138.76.29.7, 5001 ↔ LAN: 10.0.0.1, 3345`. Dois PCs com a **mesma porta interna (3345)** recebem portas externas **distintas (5001, 5002)**.
- **Vantagens:** economiza IPs públicos (1 por rede); troca de IPs internos/ISP sem avisar o mundo; "segurança passiva" (hosts não endereçáveis de fora). **Capacidade:** ≈ 60 000 conexões por IP público (porta de 16 bits).
- **Críticas:** **viola camadas** (roteador lê/altera a camada 4), **quebra o fim-a-fim** (servidores e P2P atrás de NAT exigem **NAT traversal**). **NAT não é firewall.** A solução definitiva é o **IPv6**. **CGNAT** = NAT no ISP.

---

# 6. IPv6 (A8) ⭐

- **128 bits** (8 grupos de 16 bits em hexadecimal; zeros à esquerda omitíveis; `::` **uma vez** por endereço: `2001:0db8:0000:…:0001 → 2001:db8::1`).
- **Cabeçalho fixo de 40 bytes**; **sem checksum**, **sem fragmentação nos roteadores**, opções viram **cabeçalhos de extensão**; campos: Prioridade, **Flow Label**, Payload Length, **Next Header** (protocolo), **Hop Limit** (= TTL).
- **Prefixos:** `/32` ISP · `/48` site (campus) · **`/64` LAN** (obrigatório para **SLAAC**).
- **Configuração:** **SLAAC** (RS/RA: o host ouve o prefixo e monta o IP; sem servidor) · **DHCPv6** *stateless* (só DNS/domínio) · *stateful* (o servidor controla o endereço).
- **EUI-64:** interface ID a partir do MAC (insere `FFFE` no meio e **inverte o 7º bit**: MAC 00:11:22:33:44:55 → **0211:22FF:FE33:4455**). Por privacidade, preferem-se **IDs aleatórios/temporários**.
- **Link-local `fe80::/10`:** em toda interface, não roteável. **Sem broadcast**: usa **multicast** (`ff02::1` todos os nós; `ff02::2` roteadores; **solicited-node** `ff02::1:ffxx:xxxx` substitui o ARP — **NDP/ICMPv6**).
- **Transição:** **dual stack** (DNS devolve **AAAA** → usa IPv6, só **A** → IPv4) e **tunelamento** (IPv6 dentro de IPv4, protocolo 41). **NAT64** é a exceção usada com IPv6-only. **Happy Eyeballs** tenta v4 e v6 em paralelo.
- **IPv4 × IPv6:** 32 × 128 bits · manual/DHCP × SLAAC/DHCPv6 · checksum sim × não · fragmentação roteadores+hosts × só hosts · broadcast × multicast · NAT necessário × fim-a-fim.

---

# 7. Plano de controle (A9) 🔥

## 7.1 O problema do caminho ótimo
A rede vira um **grafo G = (N, E)**: nós = roteadores; arestas = enlaces com **custo** `c(x,y)` (inverso da banda, congestionamento ou 1 por salto). **Custo do caminho = soma dos custos dos enlaces.** O roteamento é um problema de **caminho de custo mínimo**.

## 7.2 Classificação 🔥🔥

| | **Estado de enlace (LS)** | **Vetor de distâncias (DV)** |
|---|---|---|
| Informação | **global**: todos têm a topologia e os custos | **local/descentralizada**: só os vizinhos |
| Algoritmo | **Dijkstra** | **Bellman-Ford** |
| Como obtém a informação | **broadcast** (inundação de LSAs) | **troca com os vizinhos** (processo iterativo) |
| Cálculo | cada roteador calcula a **árvore de caminhos mínimos** sozinho | cada roteador usa os vetores dos vizinhos |
| Prós | converge rápido, sem loops | simples |
| Contras | memória (mapa total) | **contagem ao infinito**, convergência lenta |
| Protocolos | **OSPF, IS-IS** | **RIP** |
| Analogia | **mapa da cidade** | **placas na esquina** |
Também: **estático × dinâmico** (rotas mudam devagar/manualmente × rapidamente com falhas e tráfego).

## 7.3 Dijkstra (LS) 🔥🔥
Notação: `D(v)` = custo atual da origem a `v` · `p(v)` = predecessor · `N'` = nós com caminho **definitivo** · `c(x,y)` = custo do enlace (∞ se não vizinhos).
```
1. Inicialização: N' = {u};  para cada v: se v adjacente a u: D(v) = c(u,v); senão D(v) = ∞
2. Repita:
     escolha w ∉ N' com D(w) mínimo;  adicione w a N'
     para cada v adjacente a w, v ∉ N':  D(v) = min( D(v), D(w) + c(w,v) )
   até todos os nós estarem em N'
```
- A cada passo "conquista-se" o nó mais próximo ainda não definitivo; **D(v) nunca aumenta**. Complexidade **O(n²)** (com heap: O(E + n log n)). Resultado: **árvore de caminhos mínimos** com raiz no nó local → **tabela de repasse**.
- **Exemplo do slide (u→z = 4):** passos: `N'={u}`: v=2,u; x=1,u; w=5,u · `N'={u,x}`: w=4,x; y=2,x · `N'={u,x,y}`: w=3,y; z=4,y · `…v`: nada muda · `…w`: z=4,y · `…z`. **Caminho:** u→x→y→z (custo 1+1+2 = **4**).
- **Oscilações:** se o custo depende da **carga**, todos migram para o caminho "mais barato", o congestionam, e voltam (ciclo) ⇒ jitter. Solução: métricas **estáticas** (banda fixa).

## 7.4 Vetor de distâncias (DV) *(além dos slides: a equação)*
`D_x(y) = min_v { c(x,v) + D_v(y) }`: o roteador `x` anuncia seu vetor aos vizinhos e recalcula a cada vetor recebido. Problema: **contagem ao infinito** (más notícias viajam devagar); mitiga-se com *poison reverse*. (Slides: DV é simples mas sofre de "contagem ao infinito".)

## 7.5 Hierarquia de roteamento: AS 🔥🔥
**Por que não uma rede plana?** (1) **escala** (bilhões de destinos, tabelas e mensagens enormes, Dijkstra O(n²)); (2) **autonomia administrativa** (cada ISP quer controlar o tráfego, esconder a topologia e aplicar políticas).
- **AS (Sistema Autônomo):** rede sob uma administração (com **ASN**). **Intra-AS (IGP):** **desempenho** e caminho mínimo (OSPF, IS-IS, RIP). **Inter-AS (EGP):** **políticas e acordos comerciais** (BGP). O **roteador de borda (gateway)** roda os dois.
- **Por que protocolos diferentes (P2 2019 Q9)? 🔥**
  | Critério | Intra-AS | Inter-AS |
  |---|---|---|
  | **Política** | uma só administração; foco em conectividade | controle total de **quem pode transitar**; economia/soberania |
  | **Escalabilidade** | hierarquia reduz tabelas/mensagens | agregação de rotas |
  | **Desempenho** | otimização técnica (atraso, banda) | política **domina** o desempenho |

## 7.6 OSPF, RIP, BGP
- **RIP:** **vetor de distância**, métrica **contagem de saltos**. **OSPF:** **estado de enlace**, **Dijkstra**, **aberto (RFC 2328)**, custo (inverso da banda), **LSAs** por inundação, **autenticação**. **Áreas:** **área 0 (backbone)** liga todas; **ABR** resume rotas; cada roteador conhece só a topologia da **sua área** (reduz o Dijkstra). **IS-IS** ≈ OSPF.
- **BGP** (cola da Internet): **vetor de caminho (path vector)**. **eBGP** entre ASes vizinhos; **iBGP** dentro do AS (propaga o aprendido). **Rota = prefixo + atributos:** **AS-PATH** (lista de ASes; **cresce a cada AS**; **evita loops**: se o próprio ASN já está no caminho, descarta) e **NEXT-HOP**. 
  - **Seleção:** **1) Local Preference** (política) → **2) menor AS-PATH** → **3) NEXT-HOP mais próximo (hot potato)** → 4) desempates. **Política precede eficiência.**
  - **Políticas:** *import* (aceitar/rejeitar) e *export* (anunciar ou não). Um ISP **só quer carregar tráfego de/para seus clientes** (B não anuncia a rota BAw para C: não ganha com trânsito entre pares) ⇒ "BGP é pão-duro". **Dual-homed:** o cliente X **não anuncia** a B a rota para C (evita dar trânsito grátis).

## 7.7 ICMP 🔥 (ping/traceroute)
Mensagens de **erro e diagnóstico** da camada de rede, **carregadas em datagramas IP**. Tipos: **0/8 echo reply/request (ping)**, **3 destino inalcançável** (rede/host/porta), **11 TTL expirado**. **Traceroute:** envia sondas com **TTL = 1, 2, 3…**; cada roteador que zera o TTL devolve **ICMP tipo 11**, revelando o salto.

## 7.8 SDN
**Plano de dados "burro" e programável**, **controlador logicamente centralizado**, **APIs**: *northbound* (apps ↔ controlador), *southbound* (controlador ↔ switches; **OpenFlow/P4**). **Match-plus-action**: casa campos de L2+L3+L4 e aplica uma ação (encaminhar, modificar, **drop**). Substitui switch, roteador, firewall e NAT por uma **caixa genérica**. **Tradicional × SDN:** controle distribuído × centralizado · visão local × global · lenta (IETF) × rápida (APIs). Aplicações: engenharia de tráfego, QoS, anti-*BGP hijacking*, SD-WAN.

---

# 8. Camada de enlace (A10) 🔥

## 8.1 Conceitos
- **Nós** (hosts, roteadores, switches), **enlaces** (canais entre nós adjacentes), **quadro (frame)** = PDU da camada 2. A camada de enlace é **salto-a-salto (hop-by-hop)**; cada enlace pode usar um protocolo diferente (analogia: ônibus, avião, trem).
- **Serviços:** **enquadramento** (cabeçalho + trailer), **acesso ao meio** (se broadcast), **endereçamento MAC** (48 bits), **entrega confiável** (útil em enlaces ruidosos como sem fio; rara em fibra), **controle de fluxo**, **detecção** (CRC) e **correção** (FEC) de erros, **half-duplex × full-duplex**.
- Por que confiabilidade no enlace **e** no transporte? **Recuperação local é mais rápida** que a fim-a-fim.
- **Implementação híbrida:** **driver no SO** + **adaptador (NIC) em hardware** (controlador: framing, MAC, CRC) por **DMA**.

## 8.2 Protocolos de acesso múltiplo (MAC) 🔥
Enlace **ponto-a-ponto** (sem colisão) × **broadcast/compartilhado** (colisão se 2 nós transmitem juntos; sinais se somam e **destroem os dados**). O protocolo MAC é um **algoritmo distribuído** que usa **o próprio canal** para coordenar.
- **Ideal (canal de R bps):** 1 nó ⇒ taxa R; M nós ⇒ R/M cada; **descentralizado e simples**.
- **Três famílias:**
  | Família | Ideia | Exemplos | Perfil |
  |---|---|---|---|
  | **Particionamento** | fatias exclusivas (tempo/frequência/código) | **TDMA, FDMA, CDMA** | sem colisão; **ruim com baixa carga** (slots ociosos) |
  | **Acesso aleatório** | canal inteiro, tolera colisão e se recupera | **ALOHA, CSMA, CSMA/CD, CSMA/CA** | bom em rajada/baixa carga; ruim em alta carga |
  | **Revezamento** | vez controlada | **Polling, Token passing** | evita colisão sem fatias fixas |
- **Slotted ALOHA:** slots sincronizados; colisão ⇒ retransmite no slot seguinte com **probabilidade p**; eficiência máxima **1/e ≈ 0,37**. **ALOHA puro:** sem sincronismo; janela de vulnerabilidade **2 × T**; eficiência **1/(2e) ≈ 0,18**.
- **CSMA:** "ouça antes de falar" (canal ocioso → transmite; ocupado → adia). **Ainda há colisões** por causa do **atraso de propagação τ = d/v** (um nó ouve "vazio" porque o sinal do outro ainda não chegou). No CSMA puro **o quadro inteiro** colidido é desperdiçado.
- **CSMA/CD (Ethernet com fio) 🔥🔥:**
  1. **Carrier sense:** ouve; se livre, transmite.
  2. **Ouve enquanto fala:** se a energia detectada > a do próprio sinal ⇒ **colisão**.
  3. **Aborta** imediatamente e envia **jam signal de 48 bits** (todos percebem).
  4. **Backoff exponencial binário:** após a **n-ésima colisão** escolhe **K aleatório em {0, 1, …, 2ⁿ−1}** e espera **K × 512 tempos de bit** (n limitado a 10 ⇒ máx. K = 1023).
     - 1ª colisão: K∈{0,1} · 2ª: K∈{0..3} · 3ª: K∈{0..7} · 10ª: K∈{0..1023}.
     - **Por que funciona:** poucos nós colidindo ⇒ janela pequena e rápida; muitos ⇒ a janela **cresce** e reduz novas colisões ("adapta as tentativas à carga").
  - **Eficiência:** `E = 1 / (1 + 5·d_prop/d_trans)`; ≈ 1 se `d_prop → 0` ou `d_trans → ∞`. Bem melhor que ALOHA: o custo da colisão é só `d_prop`.
- **CSMA/CA (Wi-Fi 802.11) 🔥:** detecção de colisão é **inviável** em rádio (potência local alta; **terminal escondido**). Então: espera canal livre por **DIFS** → transmite; se ocupado, **backoff** (decrementa só com o canal livre); o receptor envia **ACK após SIFS** (**obrigatório**; sem ACK = colisão). **RTS/CTS** (opcional): o emissor pede (**RTS**), o receptor autoriza e **silencia a vizinhança** (**CTS** → **NAV**); colisões só em quadros curtos. **Desligado por padrão** (overhead), só dispara acima de um limite (ex.: 2347 B).
  - **Terminal escondido:** A e B não se ouvem, mas colidem no AP. **AP no centro** maximiza o alcance mas cria terminais escondidos; melhor várias células menores.
- **Regra de prova:** **cabeado ⇒ CD; sem fio ⇒ CA.** Polling (Bluetooth), Token (Token Ring), TDMA/FDMA (4G/5G).

---

# 9. Endereço MAC, ARP, Ethernet e switch (A11) 🔥🔥

## 9.1 MAC e IP

| | **IP** | **MAC** |
|---|---|---|
| Camada | 3 (rede) | 2 (enlace) |
| Tamanho | 32 bits (IPv4) | **48 bits** (6 bytes hex: `1A:2B:3C:4D:5E:6F`) |
| Escopo | **fim-a-fim** (global) | **local** (salto/mesma LAN) |
| Atribuição | por software (admin/DHCP), **muda** com a rede | **gravado na NIC** pelo fabricante (OUI + série) |
| Analogia | CEP/endereço | CPF |
**Regra de ouro 🔥🔥:** numa viagem fim-a-fim, **os MAC mudam a cada salto, os IP não** (exceto NAT).

## 9.2 ARP (IPv4)
**Objetivo:** descobrir o **MAC** de um vizinho da **mesma LAN** a partir do **IP**.
- **Tabela ARP** (cache em RAM; entradas **IP → MAC → TTL ≈ 20 min**; construída **automaticamente**).
- **ARP Request:** quadro **broadcast** (MAC destino **FF:FF:FF:FF:FF:FF**) com o IP procurado. **ARP Reply:** **unicast** com o MAC.
- **Por que o request é broadcast?** o remetente **não sabe o MAC** do destino (é o que procura) ⇒ precisa perguntar a todos. **Por que o reply é unicast?** o respondente já sabe o MAC do solicitante (veio no request) ⇒ não incomoda os demais.
- As mensagens ARP vão **direto em quadros Ethernet**, **sem cabeçalho IP**.
- **Fora da sub-rede:** o host **não** faz ARP do destino; compara com a máscara, vê que é externo, consulta o **gateway padrão** e faz **ARP do gateway**. Envia o quadro ao **MAC do roteador** mantendo o **IP final**.
- **IPv6:** **NDP** (ICMPv6, **multicast solicited-node**): a NIC dos hosts irrelevantes **descarta** o quadro sem acordar a CPU.

## 9.3 Quadro Ethernet
```
| Preâmbulo 8 B | MAC dst 6 B | MAC src 6 B | Tipo 2 B | Dados 46–1500 B | CRC 4 B |
```
- **Preâmbulo** (101010… sincroniza relógios). **Tipo:** protocolo superior (IPv4, ARP). **Dados:** máx. **MTU 1500**; **< 46 B ⇒ padding**. **CRC:** detecta erro; quadro corrompido é **descartado silenciosamente**. Ethernet é **sem conexão** e **não confirma** (sem ACK no enlace).

## 9.4 Hub × Switch × Roteador 🔥🔥

| | **Hub** | **Switch (comutador)** | **Roteador** |
|---|---|---|---|
| Camada | **1 (física)** | **2 (enlace)** | **3 (rede)** |
| Decide por | nada: **repete o bit** em todas as portas | **MAC de destino** | **IP de destino** |
| Domínio de colisão | **um só** (half-duplex) | **um por porta** (full-duplex, microsegmentação) | um por interface |
| Domínio de broadcast | um | **um** (todas as portas, salvo VLAN) | **separa** (não repassa broadcast) |
| Tabela | — | **tabela MAC** (self-learning) | **tabela de roteamento/repasse** (algoritmos) |
| Escopo | — | **mesma sub-rede (LAN)** | **redes diferentes** |
Switch e roteador são **store-and-forward** (recebem o quadro inteiro, verificam o CRC, encaminham).

## 9.5 Switch: autoaprendizagem 🔥🔥
1. **Aprende:** ao chegar um quadro, grava **MAC de origem → porta de entrada** (com timer).
2. **Encaminha:** consulta o **MAC de destino**:
   - **conhecido (hit):** envia **só àquela porta** (se for a mesma porta de chegada, **descarta**);
   - **desconhecido (miss) ou broadcast:** **inunda (flooding)** — todas as portas **menos** a de chegada.
- **Plug-and-play** e transparente (hosts não sabem que existe). **Self-learning** é o que o professor pergunta na prova (V/F com "tabela vazia" ⇒ **inunda**).

## 9.6 VLAN, trunk, STP, VPN
- **VLAN:** fatia um switch físico em **switches lógicos** (portas agrupadas por software): **menos broadcast**, **mais segurança**, flexibilidade (mudar de VLAN = reconfigurar a porta). VLANs = **sub-redes distintas**; entre elas é **obrigatório um roteador (L3)** ("sobe L3, desce L3"; *inter-VLAN routing*).
- **Trunk + 802.1Q:** um link leva várias VLANs; o switch insere **tag de 4 B** com **VLAN ID de 12 bits** (≤ 4096); o switch de destino **remove**; os hosts **não** entendem tags.
- **STP (802.1D):** ciclos físicos na L2 causam **broadcast storm** (quadros Ethernet **não têm TTL**) e instabilidade da tabela MAC. O STP **bloqueia logicamente** os caminhos redundantes (árvore, com **raiz**) e **reativa** o reserva em caso de falha.
- **VPN:** "link L2 virtual" sobre a Internet; **IP sobre IP**: o pacote privado é **criptografado** e recebe **novo cabeçalho IP público** (modo túnel; **ESP/AH**). Pilares: **autenticação, confidencialidade, integridade, antirrepetição** (IPsec, OpenVPN). **TUN** (camada 3, pacotes IP) × **TAP** (camada 2, quadros Ethernet; bridging; **modo promíscuo** + **bridge** em software).

---

# 10. Um dia na vida: todos os protocolos em ordem 🔥🔥 (P2 2019 Q7)

> Aluno novo na rede da universidade acessa `www.google.com`: **sem IP, tabela ARP vazia, IP do servidor desconhecido**.

1. **DHCP (Discover/Offer/Request/ACK):** UDP 68→67, **IP 0.0.0.0 → 255.255.255.255**, **Ethernet broadcast FF:FF…**; o servidor (roteador) devolve **IP, máscara, gateway, DNS**. O switch **aprende** (self-learning).
2. **ARP** do **gateway**: request broadcast, reply unicast ⇒ o host conhece o MAC do roteador.
3. **DNS** (UDP/53, consulta do `www.google.com`): quadro para o MAC do gateway; o roteador encaminha ao DNS (roteamento **intra-AS** OSPF/RIP/IS-IS e **inter-AS** BGP); **resposta** com o IP.
4. **TCP SYN** (3-way) → **SYN+ACK** → **ACK** (roteado entre domínios até o servidor).
5. **HTTP GET** no socket TCP; o servidor responde com a página (cada datagrama roteado de volta).
**Ordem por camada:** enlace (Ethernet, ARP) → rede (DHCP/IP, roteamento) → transporte (UDP, TCP) → aplicação (DHCP, DNS, HTTP). Detalhes quadro a quadro em [Fluxo_Completo_P2.md](Fluxo_Completo_P2.md).

---

# 11. Hierarquia da Internet e escala (P2 2019 Q10) 🔥

Quatro hierarquias combinadas tornam a Internet escalável a **milhões de usuários**:
1. **Endereçamento hierárquico (CIDR/agregação):** ICANN → RIR (LACNIC) → NIC.br → ISPs → organizações → sub-redes. Um prefixo resume milhares de redes (tabelas pequenas); LPM resolve exceções.
2. **Roteamento hierárquico (AS):** **intra-AS** (OSPF com áreas) × **inter-AS** (BGP). Reduz tabelas, mensagens e processamento; permite **autonomia** administrativa.
3. **Hierarquia de ISPs:** acesso/Tier-3 → regionais/Tier-2 → **Tier-1** (peering), IXPs, redes de conteúdo.
4. **Camadas e DNS:** modularidade; o DNS é hierárquico (raiz/TLD/autoritativo).
+ **NAT/DHCP/IPv6** estendem o alcance (reuso de endereços, plug-and-play, 2¹²⁸ endereços).

---

# 12. Fórmulas e números para decorar

```
Hosts por sub-rede        = 2^(32−x) − 2        Nº de sub-redes (empréstimo de s bits) = 2^s
Tamanho do bloco no octeto = 256 − valor da máscara no octeto   (ex.: 255.255.254.0 → bloco de 2 no 3º octeto)
Rede = IP AND máscara     Broadcast = rede com todos os bits de host = 1
Fragmento: offset = (bytes de dados antes dele)/8      MTU Ethernet = 1500 B (dados 46–1500)
Buffer = RTT×C   (ou RTT×C/√N)       WFQ: banda da classe i = wᵢ/Σwⱼ × R
Slotted ALOHA 1/e ≈ 0,37    ALOHA puro 1/(2e) ≈ 0,18    CSMA/CD  E = 1/(1+5·dprop/dtrans)
Backoff: após n colisões K∈{0..2ⁿ−1}, espera K×512 tempos de bit (n ≤ 10 ⇒ 1023)
Dijkstra: D(v)=min(D(v), D(w)+c(w,v))   O(n²)     DV: D_x(y)=min_v{c(x,v)+D_v(y)}
ARP TTL ≈ 20 min    DHCP: UDP 68→67    DNS UDP 53    Protocolo IP: 6 TCP, 17 UDP, 1 ICMP
```

---

# 13. Exemplos resolvidos rápidos

**E1 (CIDR).** 214.97.254.0/23 → máscara 255.255.254.0; 3º octeto 254 = 11111110 ⇒ bloco de 2 ⇒ **214.97.254.0 – 214.97.255.255** (512 endereços; hosts .254.1 – .255.254; broadcast .255.255).
**E2 (/12).** 200.134.25.13/12 → 2º octeto 134 = 1000 0110; /12 = 8 + 4 bits ⇒ 1000 0000 = 128 ⇒ rede **200.128.0.0/12**; fim = 1000 1111 = 143 ⇒ broadcast **200.143.255.255**.
**E3 (VLSM).** 223.1.17.0/24 com 60, 90 e 12 interfaces: 90 ⇒ /25 (126 hosts); 60 ⇒ /26 (62); 12 ⇒ /28 (14). Alocar do **maior para o menor**, sem sobrepor: **90: 223.1.17.128/25** · **60: 223.1.17.0/26** · **12: 223.1.17.64/28**.
**E4 (96 redes).** 200.154.128.0/20 para 4 cidades × 3 andares × 8 redes = 96 redes ⇒ 2⁷ = 128 ≥ 96 ⇒ **/27** (7 bits emprestados) ⇒ **30 hosts** por rede.
**E5 (Dijkstra).** Tarefa da P2 (u→): v=1 (u,v) · w=3 (u,v,w) · x=5 (u,v,x) · y=8 (u,v,x,y) · z=8 (u,v,w,z).
**E6 (switch).** Tabela vazia; A→B (ARP broadcast): inunda e aprende A; B responde unicast: já conhece A ⇒ só à porta de A; aprende B. Dali em diante, só unicast.
**E7 (backoff).** 3ª colisão ⇒ K∈{0..7}; se K=5 e 10 Mbps (512 bit times = 51,2 µs) ⇒ espera **256 µs**.
**E8 (NAT).** Três hosts, 2 conexões cada para 128.119.40.86:80 ⇒ **6 entradas** com portas externas distintas (5001–5006) para o IP público do roteador.
