# Redes 1 — Gabarito comentado (P2)

Cobre **todos** os arquivos de `P2/Exercícios/`:
1. `Lista de exercícios_ revisão IP.pdf` (IPv4, máscara, CIDR, V/F, NAT)
2. `ip.pdf` (dois exercícios de sub-redes)
3. `Tarefa de revisão.pdf` (CSMA/CD; hub × switch × roteador)
4. `Tarefa_ ARP.pdf` (PING com ARP vazio; por que broadcast; figura A–D)
5. `Tarefa_ cálculo de melhor caminho.pdf` (Dijkstra)
6. `prova2a-exemplo.pdf` e `prova2.pdf` (**2ª avaliação CSR30, 04/07/2019**; a segunda vem **com o gabarito do professor**)
7. `prova2-2015.docx` e `prova2-2o2015 (1).docx` → **são as provas de 2015 já resolvidas no Gabarito da P1** (ver Parte H).

## Como estudar com este arquivo
Cada questão tem: **o que testa · raciocínio · resposta para escrever na prova · erros comuns · onde estudar** (*Resumo_P2 §x*, *IP do Zero*, *Roteamento do Zero*, *Enlace do Zero*). As respostas "abertas" que se repetem (NAT, DHCP, "um dia na vida", LS × DV, intra × inter-AS, hierarquia, switch) estão desenvolvidas na **Parte A**.
> ⚠️ O gabarito do professor (prova 2019) foi **usado como base**, traduzido e expandido. Onde encontrei um **erro no gabarito oficial**, está sinalizado (Q4).

## Índice
- Parte A — Respostas desenvolvidas (A1 MAC/IP por salto · A2 CSMA/CD e backoff · A3 NAT · A4 DHCP · A5 "um dia na vida" · A6 LS × DV · A7 intra × inter-AS · A8 hierarquia da Internet · A9 hub × switch × roteador · A10 switch)
- Parte B — Lista de exercícios IP
- Parte C — `ip.pdf` (sub-redes)
- Parte D — Tarefa de revisão
- Parte E — Tarefa ARP
- Parte F — Tarefa Dijkstra
- Parte G — Prova 2ª avaliação 04/07/2019 (CSR30)
- Parte H — Provas de 2015 que vieram na pasta

---

# PARTE A — Respostas desenvolvidas

## A1. Endereços MAC e IP em cada salto *(Resumo §9.1–9.2)* 🔥🔥
**Regra de ouro:** ao longo do caminho **o IP de origem e o de destino não mudam** (sem NAT); **o MAC de origem e o de destino mudam a cada salto** (hop-by-hop).

**Receita para qualquer questão "quais endereços no quadro?"**
1. **Mesma sub-rede?** (AND do IP do destino com a máscara do emissor.) 
   - **Sim:** o emissor faz ARP do **destino**; **MAC dst = MAC do destino**.
   - **Não:** o emissor envia ao **gateway**; **MAC dst = MAC da interface do roteador na sua sub-rede**. **IP dst continua sendo o do destino final.**
2. **MAC origem** = interface que **transmite aquele quadro** (no 2º salto é a **interface de saída do roteador**).
3. **IP origem/destino** = os dos hosts originais.

**Exemplo: A → E por um roteador R1** (A na LAN esquerda; E na LAN direita)

| Trecho | MAC origem | MAC destino | IP origem | IP destino |
|---|---|---|---|---|
| A → R1 (quadro que chega à interface **esquerda** de R1) | MAC de **A** | MAC da **interface esquerda de R1** | A | E |
| R1 → E (quadro que sai pela interface **direita** de R1) | MAC da **interface direita de R1** | MAC de **E** | A | E |

## A2. CSMA/CD e backoff *(Resumo §8.2)* 🔥🔥
**Pergunta:** "como é feito o compartilhamento do meio em uma rede Ethernet?" / "qual o mecanismo em caso de colisão?"
**Resposta completa:**
- Em um meio **compartilhado (broadcast)**, se dois nós transmitem ao mesmo tempo ocorre **colisão** (os sinais se somam e os dados são destruídos). O método de acesso da Ethernet é o **CSMA/CD** (*Carrier Sense Multiple Access with Collision Detection*) — **CSMA/CA** nas redes sem fio.
- **Funcionamento:**
  1. **Carrier sense:** o adaptador **ouve** o canal; se **livre**, transmite o quadro; se **ocupado**, espera.
  2. **Collision detection:** **continua ouvindo enquanto transmite**; se a energia no cabo for maior que a do seu sinal, **houve colisão**.
  3. **Aborta** a transmissão e envia um **jam signal de 48 bits** para que todos percebam a colisão.
  4. **Backoff exponencial binário:** após a **n-ésima colisão** consecutiva do mesmo quadro, escolhe **K aleatório em {0, 1, 2, …, 2ⁿ−1}** e espera **K × 512 tempos de bit** antes de tentar de novo.
     - 1ª colisão: K ∈ {0,1} · 2ª: K ∈ {0,1,2,3} · … · 10ª (e seguintes): K ∈ {0,…,1023}.
- **Objetivo do backoff:** **adaptar as retransmissões à carga estimada**: carga leve ⇒ janela pequena ⇒ pouca espera; carga pesada (muitas colisões) ⇒ janela cresce ⇒ **espera aleatória maior** ⇒ menos chance de novo choque.
- **Eficiência:** `E = 1/(1 + 5·d_prop/d_trans)` ≈ 1 em redes curtas.
**Erros comuns:** dizer que o CD "evita" colisões (ele **detecta e reage**; quem tenta evitar é o CA); esquecer o **jam**; esquecer que o intervalo **dobra** a cada colisão (2ⁿ).
**Exemplo numérico:** 3ª colisão ⇒ K ∈ {0..7}; se K = 5 em Ethernet 10 Mbps (512 tempos de bit = 51,2 µs) ⇒ espera 5 × 51,2 = **256 µs**.

## A3. NAT: exemplo completo *(Resumo §5)* 🔥🔥
**Cenário (slide):** LAN privada `10.0.0.0/24`, hosts 10.0.0.1/.2/.3, interface LAN do roteador 10.0.0.4, interface WAN **138.76.29.7**, servidor web **128.119.40.186:80**.
1. **Saída (host → servidor):** pacote **S = (10.0.0.1, 3345) → D = (128.119.40.186, 80)** chega ao roteador NAT.
2. **Tradução:** o NAT escolhe uma **porta nova (5001)**, reescreve a origem para **(138.76.29.7, 5001)** e **grava na tabela NAT**:
   | Lado WAN | Lado LAN |
   |---|---|
   | 138.76.29.7, 5001 | 10.0.0.1, 3345 |
   Pacote enviado à Internet: **S = (138.76.29.7, 5001) → D = (128.119.40.186, 80)**.
3. **Resposta do servidor:** **S = (128.119.40.186, 80) → D = (138.76.29.7, 5001)** (o servidor não sabe que há NAT).
4. **Entrada:** o NAT consulta a tabela **pela porta 5001**, descobre (10.0.0.1, 3345), reescreve o destino e entrega: **S = (128.119.40.186, 80) → D = (10.0.0.1, 3345)**.
**O que muda:** **IP e porta de origem na saída; IP e porta de destino na entrada.** Recalculam-se checksums de IP e TCP/UDP. Se 10.0.0.2 também usar a porta 3345 ⇒ vira **5002** (o NAT diferencia pela porta externa).
**Por que usar NAT:** poucos IPs públicos (1 por rede), independência do ISP, segurança passiva. **Contras:** viola camadas e o fim-a-fim; P2P/servidores atrás de NAT exigem *NAT traversal*; **NAT não é firewall**.

## A4. DHCP *(Resumo §4)* 🔥
- **Para quê:** o host recebe **IP, máscara, gateway e DNS** automaticamente ao entrar na rede.
- **DORA:** **Discover** (broadcast) → **Offer** → **Request** → **ACK**.
- **Por que broadcast:** o cliente **ainda não tem IP** e não conhece o servidor: Ethernet **dst FF:FF:FF:FF:FF:FF**, IP **0.0.0.0 → 255.255.255.255**, UDP **68 → 67**.
- **Onde fica o servidor:** em redes domésticas, **no roteador Wi-Fi**.
- **Atenção:** o IP **sem máscara** não serve — o host não distinguiria destino local de remoto.

## A5. "Um dia na vida" — todos os protocolos em ordem *(Resumo §10; Fluxo_Completo_P2)* 🔥🔥
Aluno novo, sem IP, ARP vazio, IP do servidor desconhecido:

| # | Protocolo | Camada | O que faz |
|---|---|---|---|
| 1 | **DHCP** (sobre **UDP 68→67**, IP broadcast, **Ethernet broadcast**) | aplicação (sobre transporte, rede, enlace) | obtém **IP, máscara, gateway, DNS** |
| 2 | **ARP** (request broadcast / reply unicast) | enlace | descobre o **MAC do gateway** |
| 3 | **DNS** (UDP/53) | aplicação | resolve `www.google.com` → IP |
| 4 | **IP + roteamento** (OSPF/RIP/IS-IS intra-AS, **BGP** inter-AS) | rede | leva consulta/resposta |
| 5 | **TCP** (SYN, SYN+ACK, ACK) | transporte | conexão com o servidor web |
| 6 | **HTTP** (GET, resposta) | aplicação | pede e recebe a página |
Em todos os saltos: **Ethernet/802.11** (enlace) e **switch** com aprendizagem de MAC.
**Desenho:** ver §Q7 da Parte G.

## A6. Estado de enlace × vetor de distâncias *(Resumo §7.2; Roteamento_do_Zero)* 🔥🔥

| | **LS (estado de enlace)** | **DV (vetor de distâncias)** |
|---|---|---|
| Visão | **global** (topologia completa e custos) | **local** (só vizinhos) |
| Como obtém | **broadcast/inundação** do estado dos enlaces (LSAs) | **troca iterativa** de vetores com vizinhos |
| Algoritmo | **Dijkstra** (cada roteador calcula a árvore de caminhos mínimos) | **Bellman-Ford** `D_x(y)=min_v{c(x,v)+D_v(y)}` |
| Convergência | rápida, **sem loops** | lenta; **contagem ao infinito** |
| Memória/mensagens | mais memória (mapa total) | menos; mensagens só com vizinhos |
| Complexidade | O(n²) | iterativa distribuída |
| Protocolos | **OSPF, IS-IS** | **RIP** |
| Analogia | **mapa da cidade** | **placas na esquina** |
**Resumo para a prova:** no LS cada roteador conhece toda a topologia e calcula sozinho (Dijkstra); no DV cada um conhece só os custos aos vizinhos e os vetores que eles anunciam (Bellman-Ford), refinando iterativamente.

## A7. Por que protocolos intra-AS e inter-AS diferentes? *(Resumo §7.5)* 🔥
Três razões:
1. **Política:** inter-AS — cada administrador quer **controlar quem usa sua rede** e por onde o tráfego flui (acordos comerciais; BGP escolhe por **Local Preference** antes do menor caminho); intra-AS — **uma só administração**, política trivial.
2. **Escala:** a hierarquia reduz o tamanho das tabelas e o volume de mensagens (agregação de rotas); uma rede plana com bilhões de destinos é inviável (memória, mensagens, Dijkstra O(n²)).
3. **Desempenho:** intra-AS foca em **melhor caminho técnico** (menor atraso/maior banda); inter-AS, **política/economia** dominam o desempenho.
Logo: **OSPF/RIP** (intra, desempenho) × **BGP** (inter, políticas; vetor de caminho com AS-PATH).

## A8. Como a organização hierárquica estendeu o alcance da Internet *(Resumo §11)* 🔥
(1) **Endereçamento hierárquico e agregação** (CIDR); (2) **roteamento hierárquico** (AS: intra × inter; OSPF com áreas); (3) **hierarquia de ISPs** (Tier-1/2/3, IXPs); (4) **DNS hierárquico** e **camadas**; + NAT/DHCP/IPv6. Resultado: **tabelas pequenas, administração distribuída, escalabilidade e autonomia**.

## A9. Hub × Switch × Roteador *(Resumo §9.4)* 🔥🔥

| | Hub | Switch | Roteador |
|---|---|---|---|
| Camada | 1 | 2 | 3 |
| Encaminha por | repete o sinal (todas as portas) | **MAC destino** | **IP destino** |
| Colisões | **um domínio de colisão** | **uma por porta** | uma por interface |
| Broadcast | repassa | **repassa** (um domínio) | **bloqueia** (separa domínios) |
| Tabela | nenhuma | **MAC** (auto-aprendizagem) | **roteamento** (algoritmos/estático) |
| Uso | LAN antiga (half-duplex) | **mesma sub-rede** | **redes diferentes** |

## A10. Switch: autoaprendizagem *(Resumo §9.5)* 🔥🔥
Ao receber um quadro: (1) **aprende** `MAC origem → porta de entrada`; (2) consulta o **MAC destino**: **hit ⇒ só àquela porta**; **miss ou broadcast ⇒ inunda por todas as portas menos a de entrada**. Se o destino está na **mesma porta** do origem, descarta.

---

# PARTE B — Lista de exercícios IP

### 1. Explique como funciona o IPv4
**O que testa:** visão geral de endereçamento + datagrama + encaminhamento.
**Resposta completa:**
- É o protocolo da **camada de rede** da Internet: serviço de **datagramas "melhor esforço"** (não confiável; a confiabilidade é do TCP).
- **Endereços de 32 bits** (4 octetos em decimal pontuado) que identificam **interfaces**; divididos em **prefixo (rede)** e **sufixo (host)**; a **máscara/CIDR** (`a.b.c.d/x`) define a divisão. Hierarquia → agregação de rotas.
- **Datagrama:** cabeçalho de **20 B** (versão, IHL, ToS, **comprimento**, **ID/flags/offset** para fragmentação, **TTL**, **protocolo**, **checksum**, **IP origem**, **IP destino**) + dados.
- **Encaminhamento:** cada roteador lê o **IP destino**, faz **longest prefix match** na tabela e envia pela interface de saída; **TTL** é decrementado (evita loops) e o checksum recalculado; em **sub-rede igual** a entrega é direta (L2), em sub-rede diferente passa pelo **gateway**.
- **Fragmentação:** se o datagrama excede a **MTU** (Ethernet 1500 B), é fragmentado nos roteadores e **remontado só no destino**.
- Serviços de apoio: **DHCP** (obtém o IP), **NAT** (esgotamento do IPv4; IPs privados), **ICMP** (erros/diagnóstico).
**Estude:** Resumo §2–§5.

### 2. O que é uma máscara de sub-rede? Como é representada? Exemplos
**Resposta:** é um padrão de **32 bits** com **1s nos bits do prefixo de rede** e **0s nos bits de host**. Aplicada ao IP por **AND bit a bit** dá o **endereço da rede** (e permite saber se um destino é local ou remoto).
- **Representações:** **decimal pontuada** (`255.255.255.0`) ou **notação CIDR** (`/24` = nº de bits 1).
- **Exemplos:** `255.0.0.0` = **/8** · `255.255.0.0` = **/16** · `255.255.255.0` = **/24** · `255.255.254.0` = **/23** · `255.255.255.192` = **/26** · `255.255.192.0` = **/18**.
- **Exemplo de uso:** 200.23.16.14 AND 255.255.254.0 = **200.23.16.0**.
**Estude:** Resumo §3; IP do Zero §2.

### 3. Sub-rede 214.97.254.0/23: faixa total de endereços
**Raciocínio:** /23 ⇒ máscara **255.255.254.0**. O corte cai no **3º octeto** (254 = `1111 1110`): o último bit desse octeto + os 8 do 4º octeto são de host (9 bits) ⇒ 2⁹ = **512 endereços**; tamanho do bloco no 3º octeto = 256 − 254 = **2** ⇒ o bloco vai de .254 a .255.
**Resposta:** **214.97.254.0 a 214.97.255.255**.
- Endereço de rede: **214.97.254.0**
- 1º host: **214.97.254.1** · último host: **214.97.255.254**
- Broadcast: **214.97.255.255** · hosts úteis: **510**.

### 4. Endereço IP — V/F (justifique as falsas)

| Afirmação | Gab. | Justificativa |
|---|---|---|
| O IP **192.168.0.1** deve ser registrado para ser utilizado | **F** | É **endereço privado** (192.168.0.0/16): pode ser usado livremente em redes locais **sem registro**; só não é roteável na Internet (precisa de NAT). |
| O IP **234.20.10.10** deve ser registrado para ser utilizado | **V** (⚠️ ver nota) | **Não é privado**: é um endereço **público**, que precisa ser **alocado/registrado** (RIR/ISP) para ser usado na Internet. ⚠️ Nota técnica: 224.0.0.0–239.255.255.255 é a faixa **multicast (classe D)**, não de hosts; a intenção da questão é contrastar **público (registrado)** × **privado (livre)**. |
| As máscaras servem para indicar qual é o endereço de rede de um endereço IP | **V** | IP AND máscara = endereço da rede; separa prefixo e host. |
| A máscara 255.0.0.0 pode ser representada como /8 | **V** | 8 bits 1. |
| A máscara 255.255.192.0 pode ser representada como /18 | **V** | 8 + 8 + 2 bits (192 = 1100 0000) = 18. |

### 5. Exercício NAT (roteador com WAN 24.34.112.235; rede doméstica 192.168.1.0/24)
**Figura:** 3 hosts na LAN (no original 10.0.0.1/.2/.3) e interface LAN do roteador (10.0.0.4).
**a) Endereços das interfaces da rede local (192.168.1.0/24):** qualquer conjunto distinto dentro da faixa 192.168.1.1–192.168.1.254, evitando .0 (rede) e .255 (broadcast). Por analogia com a figura:
- **Hosts:** 192.168.1.1, 192.168.1.2, 192.168.1.3 (máscara 255.255.255.0)
- **Interface LAN do roteador (gateway):** **192.168.1.4**
- **Interface WAN do roteador:** **24.34.112.235** (dada pelo ISP)
**b) Seis entradas da tabela NAT** (cada host com 2 conexões TCP para **128.119.40.86:80**; as portas de origem dos hosts são escolhidas por eles, p.ex. 3345 e 3346; o NAT atribui portas **externas únicas**):

| Lado WAN (IP público, porta) | Lado LAN (IP privado, porta) |
|---|---|
| 24.34.112.235, **5001** | 192.168.1.1, 3345 |
| 24.34.112.235, **5002** | 192.168.1.1, 3346 |
| 24.34.112.235, **5003** | 192.168.1.2, 3345 |
| 24.34.112.235, **5004** | 192.168.1.2, 3346 |
| 24.34.112.235, **5005** | 192.168.1.3, 3345 |
| 24.34.112.235, **5006** | 192.168.1.3, 3346 |
O destino (128.119.40.86, 80) é o mesmo para todas; **a porta externa é que identifica cada conexão**. (As portas 5001–5006 são exemplos; o que importa é serem **distintas**.)
**Estude:** Resumo §5; IP do Zero §7.

---

# PARTE C — `ip.pdf` (sub-redes)

### 1. Empresa com redes em 4 cidades, 3 andares por cidade, 8 redes por andar. Como dividir **200.154.128.0/20** e quantas máquinas por rede?
**Raciocínio:**
- Nº de redes = 4 × 3 × 8 = **96**.
- Preciso de **2ˢ ≥ 96** sub-redes ⇒ s = **7** (2⁷ = 128). O bloco /20 tem 12 bits de host ⇒ empresto 7 ⇒ **/27** (20 + 7).
- Cada /27 tem 2⁵ = 32 endereços ⇒ **30 máquinas por rede** (32 − 2).
**Divisão hierárquica** (7 bits = 2 [cidade] + 2 [andar] + 3 [rede]):

| Nível | Máscara | Blocos |
|---|---|---|
| **Cidade** (4) | /22 (1024 end.) | 200.154.128.0/22 · 200.154.132.0/22 · 200.154.136.0/22 · 200.154.140.0/22 |
| **Andar** (3 de 4 usados) | /24 (256 end.) | p.ex. na cidade 1: 200.154.128.0/24 · 200.154.129.0/24 · 200.154.130.0/24 (o .131.0/24 fica livre) |
| **Rede** (8) | /27 (32 end.) | p.ex. no 1º andar: 200.154.128.0/27, .32/27, .64/27, .96/27, .128/27, .160/27, .192/27, .224/27 |
**Resposta:** máscara **/27 (255.255.255.224)**; **30 máquinas** por rede; usa-se 96 dos 128 blocos possíveis (sobram 32 para crescimento).
**Erro comum:** esquecer o −2 (rede e broadcast) ou escolher uma máscara mais longa do que o necessário (ex.: /28 também dá redes de sobra, mas só **14 hosts** por rede). O correto é pegar **o menor número de bits** que cobre as 96 redes (7) e, assim, **maximizar os hosts** (30).

### 2. Usando **200.10.128.0/25**, configure os IPs da rede da figura (44 computadores, 23 computadores, roteadores 1–4 e saída para a Internet 200.19.74.109)
**Figura (interpretação):** uma LAN com **44 PCs** ligada ao roteador 1; uma LAN com **23 PCs** ligada ao roteador 2/3; os roteadores 1→2→3→4 em cadeia com enlaces ponto-a-ponto (marcados 10.0.0.1/24 e 10.0.0.2/24); o roteador 4 sai para a Internet pelo IP **200.19.74.109** (dado pelo provedor).
**Raciocínio (VLSM, do maior para o menor):**
- O bloco **/25** tem **128 endereços** (200.10.128.0 – 200.10.128.127).
- **LAN de 44 PCs** (+1 interface do roteador = 45 endereços de host) ⇒ 2⁶ − 2 = 62 ≥ 45 ⇒ **/26 (64 endereços)**.
- **LAN de 23 PCs** (+ roteador = 24) ⇒ 2⁵ − 2 = 30 ≥ 24 ⇒ **/27 (32 endereços)**.
- Sobram 128 − 64 − 32 = **32 endereços** para os enlaces entre roteadores.
**Proposta de alocação (sem sobreposição):**

| Rede | Bloco | Faixa de hosts | Uso |
|---|---|---|---|
| LAN de 44 PCs | **200.10.128.0/26** | .1 – .62 (broadcast .63) | PCs: .2–.45 · gateway (roteador 1): **200.10.128.1** |
| LAN de 23 PCs | **200.10.128.64/27** | .65 – .94 (broadcast .95) | PCs: .66–.88 · gateway: **200.10.128.65** |
| Enlace R1–R2 | **200.10.128.96/30** | .97 – .98 | R1 = .97, R2 = .98 |
| Enlace R2–R3 | **200.10.128.100/30** | .101 – .102 | R2 = .101, R3 = .102 |
| Enlace R3–R4 | **200.10.128.104/30** | .105 – .106 | R3 = .105, R4 = .106 |
| R4 → Internet | — | — | **200.19.74.109** (do provedor) |
**Observação:** se o enunciado quiser **manter** os enlaces como na figura (10.0.0.1/24 e 10.0.0.2/24, **privados**), só as duas LANs precisam sair do /25 (**/26 e /27**). O essencial: **LAN grande /26, LAN menor /27, blocos sem sobreposição, gateway = interface do roteador na própria LAN**.
**Estude:** IP do Zero §5 (VLSM).

---

# PARTE D — Tarefa de revisão

### 1. Funcionamento do **CSMA/CD** (Ethernet)
**Resposta:** ver **A2** (carrier sense → transmitir ouvindo → detectar colisão → abortar + jam 48 bits → backoff exponencial binário K ∈ {0..2ⁿ−1} × 512 tempos de bit → tentar de novo).

### 2. Diferenças entre **Hub, Comutador (switch) e Roteador**
**Resposta:** ver **A9** (camadas 1/2/3; repetidor × MAC × IP; domínios de colisão e de broadcast; self-learning × algoritmos de roteamento; escopo LAN × redes diferentes).

---

# PARTE E — Tarefa ARP

**Convenção de nomes (figura da Q3):** A = 111.111.111.111 (MAC 74-29-9C-E8-FF-55) · B = 111.111.111.112 (CC-49-DE-D0-AB-7D) · R1 **esq.** = 111.111.111.110 (E6-E9-00-17-BB-4B) · R1 **dir.** = 222.222.222.220 (1A-23-F9-CD-06-9B) · C = 222.222.222.221 (88-B2-2F-54-1A-0F) · D = 222.222.222.222 (49-BD-D2-C7-56-2A). C1 = comutador entre A, B e R1; C2 = comutador entre C, D e R1. Duas sub-redes: **111.111.111.0/24** e **222.222.222.0/24**.

### 1. PING de PC0 para PC3 com **tabelas ARP vazias** (Switch0 — Router0 — Switch1)
**Topologia:** PC0, PC1 e Server0 ligados ao **Switch0**, que se liga ao **Router0 (interface esquerda)**; o **Router0 (interface direita)** liga ao **Switch1**, que se liga ao **PC3**. Há **duas sub-redes** (esquerda e direita). PC0 e PC3 estão em sub-redes diferentes.
**Sequência de pacotes (8 passos, 2 trocas ARP):**

| # | Quadro / pacote | Eth. origem → destino | IP origem → destino |
|---|---|---|---|
| 1 | **ARP Request** (broadcast) "quem tem o IP do gateway (Router0-esq)?" | MAC PC0 → **FF:FF:FF:FF:FF:FF** | (ARP não tem cabeçalho IP) |
| 2 | **ARP Reply** (unicast) "o IP do gateway está no MAC do Router0-esq" | MAC R0-esq → MAC PC0 | — |
| 3 | **ICMP Echo Request** (ping) | MAC PC0 → **MAC R0-esq** | PC0 → **PC3** |
| 4 | **ARP Request** na sub-rede direita "quem tem o IP do PC3?" | MAC R0-dir → **FF:…** | — |
| 5 | **ARP Reply** | MAC PC3 → MAC R0-dir | — |
| 6 | **Echo Request** encaminhado (TTL−1, checksum recalculado) | MAC R0-dir → **MAC PC3** | PC0 → PC3 |
| 7 | **Echo Reply** | MAC PC3 → MAC R0-dir | **PC3 → PC0** |
| 8 | **Echo Reply** encaminhado | MAC R0-esq → **MAC PC0** | PC3 → PC0 |
**Observações:**
- **PC0 não faz ARP de PC3** (sub-rede diferente): faz ARP do **gateway**.
- No passo 1, o **Switch0 inunda** o broadcast e **aprende** PC0; o **Router0 também aprende** o MAC de PC0 ao receber o request (por isso não precisa de novo ARP no passo 8). No passo 4, o **PC3 aprende** o MAC do roteador (por isso não precisa de ARP no passo 7).
- Os **IPs não mudam** ao longo dos passos 3, 6, 7, 8; os **MACs mudam a cada salto**.
- (Em simuladores, o 1º ping costuma "perder" um pacote por causa do ARP; os demais passam.)

### 2. Por que o ARP request é enviado em quadro **broadcast** e o reply em quadro **unicast**?
- **Request em broadcast:** quem pergunta **não conhece o MAC** do host com aquele IP (é exatamente o que procura). Logo, não pode endereçar o quadro a ninguém em particular: usa **FF:FF:FF:FF:FF:FF** para **todos** na LAN receberem, e só o dono do IP responde.
- **Reply em unicast:** o respondente **já conhece o MAC de quem perguntou** (vem no campo de origem do request, e ele grava na sua tabela). Basta endereçar o quadro **a esse MAC**; não há razão para incomodar os demais nós.

### 3. Figura A, B, C, D, R1, C1, C2
**a) A → B:** **Não**, A **não** pede ajuda a R1: B está na **mesma sub-rede** (111.111.111.x). A (que pode precisar de ARP para obter o MAC de B) envia diretamente.
Quadro Ethernet: **IP origem 111.111.111.111**, **IP destino 111.111.111.112**, **MAC origem 74-29-9C-E8-FF-55**, **MAC destino CC-49-DE-D0-AB-7D**.

**b) B → C (cache ARP de B sem o MAC de C):** **Não**: B **não** prepara um ARP para o MAC de **C**, porque C está em **outra sub-rede** (222.222.222.x). B envia ao **gateway** (R1) e, se não souber o MAC de R1, faz **ARP do IP de R1 (111.111.111.110)**, não de C.
Quadro entregue à interface esquerda de R1: **IP origem 111.111.111.112**, **IP destino 222.222.222.221**, **MAC origem CC-49-DE-D0-AB-7D (B)**, **MAC destino E6-E9-00-17-BB-4B (interface esquerda de R1)**.

**c) A → B com ARP vazio em A e em B; C1 só tem entradas para B e R1:**
- **C1** recebe o ARP request (broadcast FF:FF…) e **aprende A** (MAC de A → porta de A). Como é broadcast, **inunda**: envia por **todas as portas menos a de A** (ou seja, para **B** e para **R1**).
- **R1 recebe** o request (está na LAN), **mas não o encaminha** para a outra sub-rede: **roteadores não repassam broadcast** (e o ARP é de camada 2, sem IP).
- **B responde** ao request **sem fazer nova consulta ARP para A**: o MAC de A **já veio no request** (campos de origem), e B o grava na sua tabela; o reply é **unicast** para A.
- Quando **C1 recebe o reply de B** (MAC destino = A), consulta a tabela: A já foi aprendido ⇒ encaminha **somente pela porta de A** (e **atualiza/mantém** a entrada de B).

---

# PARTE F — Tarefa: Dijkstra (nó **u** até todos)

**Grafo (da figura):** u–v **1** · u–w **5** · u–x **9** · v–w **2** · v–x **4** · w–x **6** · w–y **7** · w–z **5** · x–y **3** · y–z **1**.

**Tabela do algoritmo** (a cada passo, `D(destino), predecessor`; **negrito** = o nó de **menor D entre os que estão fora de N′**, que **entra em N′ na linha seguinte**, como nos slides):

| Passo | N′ | D(v),p | D(w),p | D(x),p | D(y),p | D(z),p |
|---|---|---|---|---|---|---|
| 0 | u | **1, u** | 5, u | 9, u | ∞ | ∞ |
| 1 | uv | — | **3, v** | 5, v | ∞ | ∞ |
| 2 | uvw | — | — | **5, v** | 10, w | 8, w |
| 3 | uvwx | — | — | — | **8, x** | 8, w |
| 4 | uvwxy | — | — | — | — | **8, w** |
| 5 | uvwxyz | | | | | |
**Atualizações (relaxamento) passo a passo:**
- **Passo 0:** vizinhos de u: v=1, w=5, x=9; y, z = ∞.
- **Passo 1 (escolhe v=1):** w: min(5, 1+2=3) = **3 (via v)**; x: min(9, 1+4=5) = **5 (via v)**.
- **Passo 2 (escolhe w=3):** x: min(5, 3+6=9) = 5; y: 3+7 = **10 (via w)**; z: 3+5 = **8 (via w)**.
- **Passo 3 (escolhe x=5):** y: min(10, 5+3=8) = **8 (via x)**.
- **Passo 4 (escolhe y=8; empata com z=8):** z: min(8, 8+1=9) = **8 (via w)**.
- **Passo 5 (z=8):** fim.
**Caminhos mínimos de u:**

| Destino | Custo | Caminho |
|---|---|---|
| v | **1** | u → v |
| w | **3** | u → v → w |
| x | **5** | u → v → x |
| y | **8** | u → v → x → y |
| z | **8** | u → v → w → z |
**Tabela de repasse de u:** para **todos** os destinos (v, w, x, y, z) o **próximo salto é v** (o enlace u–v, de custo 1, é o primeiro de todos os caminhos mínimos). **Árvore de caminhos mínimos:** u→v; v→w; v→x; x→y; w→z.
**Erros comuns:** esquecer de **recalcular** `D(v)` com o novo nó (relaxamento); escolher o nó errado (sempre o de **menor D** fora de N′); esquecer o **predecessor**.
**Estude:** Roteamento_do_Zero §2.

---

# PARTE G — 2ª Avaliação (CSR30) — 04/07/2019 (`prova2a-exemplo.pdf` + `prova2.pdf`)

> **O professor disponibilizou a prova resolvida (`prova2.pdf`).** As respostas abaixo seguem o gabarito dele, **traduzidas e expandidas**, com os erros/pontos de atenção sinalizados.

### Q1. (1,0) Mecanismo de colisão em meio compartilhado
**Gabarito do professor (resumo):** o método é o **CSMA/CD** (Ethernet) — **CSMA/CA** em redes sem fio; o mecanismo é o **backoff exponencial**, que adapta as retransmissões à carga: após **m colisões**, a interface escolhe **K aleatório em {0,1,…,2ᵐ−1}** e espera **K·512 tempos de bit** (1ª: {0,1}; 2ª: {0..3}; após 10: {0..1023}).
**Resposta completa:** **A2**.

### Q2. (1,0) V/F com figura (hosts A–F, switches S1, S2, S3, roteador R1)
**Leitura da figura:** **A e B** ligados ao **S1**; **S1** ligado à **interface esquerda do R1** e ao **S2** (que liga **C e D**) ⇒ **A, B, C, D ficam na mesma LAN/sub-rede** (esquerda); **E e F** ligados ao **S3**, que liga à **interface direita do R1** ⇒ outra sub-rede (direita). (Algumas respostas do professor usam o termo "sub-rede 3" copiado do livro; o que vale é a distinção **mesma LAN × LAN diferente**.)

| # | Afirmação | Gab. | Justificativa completa |
|---|---|---|---|
| 1 | **A** está na mesma sub-rede que **E** | **F** | A descobre pelo **IP de E** (prefixo/máscara diferentes do seu): A está na LAN esquerda; E, na direita (separadas por R1). |
| 2 | Quando **E** envia a **F**, o quadro tem **MAC origem = E e MAC destino = F** | **V** | E e F estão na **mesma sub-rede** (S3): quadro **E → F**, IPs origem E e destino F, MACs origem E e destino F. |
| 3 | **E** pedirá ajuda ao roteador **R1** para enviar a **F** | **F** | E compara o prefixo do IP de F com o seu e vê que **F está na mesma LAN**; logo **não** envia ao roteador padrão. |
| 4 | Para enviar a **B**, **E** deve preparar uma **consulta ARP** para descobrir o **MAC de B** | **F** | B **não** está na mesma LAN. E envia ao **gateway (R1)**: o quadro **E → R1** tem IP origem E, IP destino B, **MAC origem E, MAC destino = interface de R1 na LAN de E**. (E faz ARP do **roteador**, não de B.) |
| 5 | **A → E**: o quadro que chega ao R1 (interface **esquerda**) tem **MAC origem A e MAC destino E** | **F** | O **MAC destino é o da interface esquerda de R1** (gateway). Só o **IP** destino é E. |
| 6 | **A → E**: o quadro que sai da interface **direita** de R1 para E contém datagrama com **IP origem A e IP destino E** | **V** | **Os IPs de origem e destino nunca mudam** (sem NAT). |
| 7 | **A → E**: o quadro que sai de R1 para a LAN de E tem **MAC origem = interface esquerda de R1** e **MAC destino = E** | **F** | O **MAC origem é o da interface DIREITA** de R1 (a que transmite para a LAN de E); o MAC destino é de E. |
| 8 | **S1** (tabela vazia) recebe uma **requisição ARP** de A para B e **encaminha somente a B** | **F** | Tabela vazia ⇒ S1 não sabe qual porta leva a B (e o ARP é **broadcast**) ⇒ **inunda** por todas as portas **menos a de chegada**; ao mesmo tempo **aprende** que A está na porta de entrada. |
| 9 | **C** quer falar com **D**: **R1 deve encaminhar** a mensagem às outras duas sub-redes | **F** | C sabe que D está na **sua própria sub-rede** (mesma máscara) e faz **ARP na própria LAN**; R1 **não participa** (e roteadores não repassam broadcast). |
| 10 | **B → E**: IPs de origem e destino do datagrama são **B e E** | **V** | Os endereços **IP não mudam**, estejam as máquinas na mesma sub-rede ou não. |
**Estude:** A1, A10; Resumo §9; Enlace_do_Zero §5.

### Q3. (1,0) 200.134.25.13/12
**Raciocínio:** /12 = 8 bits do 1º octeto + **4 bits do 2º octeto**. 2º octeto **134 = 1000 0110**: os 4 primeiros bits (**1000**) são de rede; os 4 últimos são de host ⇒ rede = **1000 0000 = 128**; maior valor = **1000 1111 = 143**. Máscara **255.240.0.0**.
- **a) Endereço de rede:** **200.128.0.0/12**
- **b) 1º host:** **200.128.0.1**
- **c) Último host:** **200.143.255.254**
- **d) Broadcast:** **200.143.255.255**
(2²⁰ = 1.048.576 endereços; 1.048.574 hosts.) **Estude:** IP do Zero §3.

### Q4. (1,0) Roteador com 3 sub-redes (todas com prefixo 223.1.17.0/24): 60, 90 e 12 interfaces
**Raciocínio (VLSM):**

| Sub-rede | Interfaces | Bits de host | Máscara | Hosts úteis |
|---|---|---|---|---|
| 2 | 90 | 7 (2⁷−2 = 126) | **/25** | 126 |
| 1 | 60 | 6 (2⁶−2 = 62) | **/26** | 62 |
| 3 | 12 | 4 (2⁴−2 = 14) | **/28** | 14 |
Alocar **do maior para o menor** (sem sobrepor), dentro de 223.1.17.0/24 (.0–.255):
- **Sub-rede 2 (90):** **223.1.17.128/25** (.128–.255)
- **Sub-rede 1 (60):** **223.1.17.0/26** (.0–.63)
- **Sub-rede 3 (12):** **223.1.17.64/28** (.64–.79) — ou **223.1.17.64/26** (.64–.127), a 2ª opção do gabarito.
**Gabarito do professor:** *Sub-rede 1: 223.1.17.0/26 · Sub-rede 2: 223.1.17.128/25 · Sub-rede 3: 223.1.17.192/28 **ou** 223.1.17.64/26.*
⚠️ **Atenção:** a 1ª opção do gabarito (**223.1.17.192/28**) **se sobrepõe** à sub-rede 2 (223.1.17.128/25 cobre **.128 até .255**, que inclui .192–.207). **Use 223.1.17.64/28 (ou /26)**, como na 2ª opção do gabarito. (Se o professor corrigir pela chave, escreva também a opção .64.)
**Estude:** IP do Zero §5.

### Q5. (1,0) Exemplo completo de NAT (o que muda nos pacotes, tabela NAT)
**Gabarito do professor:** desenhar algo como a figura do slide (NAT 138.76.29.7; tabela `138.76.29.7, 5001 ↔ 10.0.0.1, 3345`; 4 setas numeradas).
**Resposta completa:** **A3** (as 4 etapas com IPs/portas e a tabela).

### Q6. (1,0) Roteador sem fio ligado ao modem a cabo; ISP atribui IP dinamicamente; 5 PCs via 802.11
**Gabarito do professor:** o roteador sem fio **inclui um servidor DHCP**; o DHCP atribui IPs **aos 5 PCs e à interface (LAN) do roteador**. **Sim, usa NAT**, porque **recebe apenas um endereço IP do ISP**.
**Resposta completa:**
- **IPs dos PCs:** por **DHCP** (DORA em broadcast): o roteador (servidor DHCP) entrega **IP privado** (ex.: 192.168.1.x), **máscara**, **gateway** (o próprio roteador) e **DNS**.
- **Lado do ISP:** o roteador atua como **cliente DHCP** e recebe **um único IP público dinâmico**.
- **NAT:** **sim**. Como só há **um IP público** para vários dispositivos de IPs **privados** (não roteáveis), o roteador **traduz** `(IP privado, porta) ↔ (IP público, porta nova)`, mantendo a tabela NAT. Sem NAT, os PCs não acessariam a Internet.
**Estude:** Resumo §4–§5.

### Q7. (1,0) "Um dia na vida": aluno acessa o site do Google (sem IP, ARP vazio, IP do servidor desconhecido). Liste **todos os protocolos na ordem** e **desenhe**
**Gabarito do professor (resumo):** (1) **DHCP** para obter IP, gateway e DNS (encapsulado em **UDP → IP → Ethernet 802.3**; **broadcast** FF:FF…; o servidor DHCP no roteador responde com **DHCP ACK** contendo IP do cliente, **gateway**, **nome e IP do DNS**; o switch **aprende**). (2) **DNS** para o IP do `www.google.com`: consulta em **UDP → IP → Ethernet**; para enviar ao roteador, é preciso o **MAC** do roteador ⇒ **ARP** (request broadcast; reply com o MAC da interface). (3) Consulta DNS encaminhada ao roteador, roteada entre redes (**RIP, OSPF, IS-IS e/ou BGP**) até o **servidor DNS**, que responde com o IP. (4) **TCP**: SYN, SYN+ACK, ACK (roteado entre domínios). (5) **HTTP** request no socket TCP; **HTTP reply** com a página, roteada de volta.
**Resposta completa e organizada (com a sequência e os endereços):**

| # | Protocolo | Camadas envolvidas | Endereços principais |
|---|---|---|---|
| 1 | **DHCP Discover/Offer/Request/ACK** | App DHCP → **UDP 68→67** → IP **0.0.0.0→255.255.255.255** → Ethernet **MAC dst FF:FF:FF:FF:FF:FF** | resultado: **IP do host, máscara, gateway, DNS** |
| 2 | **ARP** (gateway) | Ethernet (sem IP) | request **broadcast**; reply **unicast** com o MAC do roteador |
| 3 | **DNS** (consulta) | App DNS → **UDP 53** → IP (host→DNS) → Ethernet (host→**MAC do gateway**) | resposta: IP de `www.google.com` |
| 4 | **Roteamento** (OSPF/RIP/IS-IS dentro dos ASes; **BGP** entre ASes) | rede | tabelas de repasse permitem chegar ao DNS e ao servidor |
| 5 | **TCP 3-way handshake** (SYN, SYN+ACK, ACK) | TCP → IP → Ethernet | porta efêmera → 80/443 |
| 6 | **HTTP GET / resposta** | HTTP → TCP → IP → Ethernet | a página volta roteada |
**Desenho** (topologia do slide "Um dia na vida"):
```
   escola (68.80.2.0/24)                    rede Comcast (68.80.0.0/13)            rede do Google (64.233.160.0/19)
 ┌─────────────────────┐   ┌─────────┐   ┌───────────────────────────┐   ┌──────────────────────────────┐
 │ [Laptop]──[Switch]──┼───┤Roteador ├───┤ roteadores ── [DNS server]│   │ roteadores ── [Web server]   │
 │  (cliente DHCP)     │   │ (DHCP,  │   │                           ├───┤              64.233.169.105  │
 └─────────────────────┘   │ gateway)│   └───────────────────────────┘   └──────────────────────────────┘
 1 DHCP (broadcast) ───────►│         │
 2 ARP do gateway ─────────►│
 3 DNS query ──► (roteado) ─────────────► DNS server ──► resposta (IP do Google)
 4 TCP SYN ─► (roteado inter-AS, BGP) ─────────────────────────────────────► Web server  (SYN+ACK, ACK)
 5 HTTP GET ──────────────────────────────────────────────────────────────► página (HTTP reply)
```
**Estude:** A5; Fluxo_Completo_P2.

### Q8. (1,0) Diferenças entre roteamento por **estado de enlace** e por **vetor de distâncias** → **A6**.
### Q9. (1,0) Por que protocolos **inter-AS (BGP)** e **intra-AS (OSPF, RIP)** diferentes? → **A7**.
### Q10. (1,0) Como a **organização hierárquica** da Internet permitiu alcançar milhões de usuários? → **A8**.

---

# PARTE H — As provas de 2015 que vieram na pasta P2

Os arquivos `prova2-2015.docx` (**2ª avaliação do 1º semestre de 2015**) e `prova2-2o2015 (1).docx` (**2ª avaliação do 2º semestre de 2015**) são **exatamente as mesmas provas** que já estavam na pasta da P1 (`prova2-2015.pdf` e `prova2-2o2015.docx`) e que já estão resolvidas no **Gabarito da P1 (Partes F e F2)**. Elas cobrem **aplicação e transporte** (HTTP, UDP × TCP, seq/ACK, fluxo × congestionamento, ocioso), **não** camada de rede/enlace.
**Conclusão:** no semestre dessas provas a "2ª avaliação" era o conteúdo que hoje faz parte da **P1**. Para a **P2** (IP, NAT, DHCP, roteamento, enlace, ARP, switch), as provas de referência são **a prova de 2019 (Parte G)** e as listas/tarefas das Partes B–F.
