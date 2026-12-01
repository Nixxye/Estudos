# Gabarito — 2ª avaliação (CSR30) de 04/07/2019 — enunciado (prova2a-exemplo)

> **Documento:** `Exercícios/prova2a-exemplo.pdf`
> **Gabarito de referência:** o próprio professor disponibilizou a prova resolvida em `Exercícios/prova2.pdf`; as respostas abaixo seguem esse gabarito, traduzidas e expandidas.
> Este mesmo enunciado, **com o gabarito do professor**, é o arquivo `prova2.pdf` (por isso não há arquivo separado de gabarito para ele).
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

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

# Anexo — respostas-modelo citadas acima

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

## A10. Switch: autoaprendizagem *(Resumo §9.5)* 🔥🔥
Ao receber um quadro: (1) **aprende** `MAC origem → porta de entrada`; (2) consulta o **MAC destino**: **hit ⇒ só àquela porta**; **miss ou broadcast ⇒ inunda por todas as portas menos a de entrada**. Se o destino está na **mesma porta** do origem, descarta.


---

# Ver também (outros gabaritos desta pasta)

- [Lista de exercícios: revisão IP](Gabarito%20-%20Lista%20de%20exercícios_%20revisão%20IP.md)
- [ip.pdf (sub-redes)](Gabarito%20-%20ip.md)
- [Tarefa de revisão (CSMA/CD; hub × switch × roteador)](Gabarito%20-%20Tarefa%20de%20revisão.md)
- [Tarefa: ARP](Gabarito%20-%20Tarefa_%20ARP.md)
- [Tarefa: cálculo de melhor caminho (Dijkstra)](Gabarito%20-%20Tarefa_%20cálculo%20de%20melhor%20caminho.md)
- [prova2-2015 (1º sem. — conteúdo da P1)](Gabarito%20-%20prova2-2015.md)
- [prova2-2o2015 (2º sem. — conteúdo da P1)](Gabarito%20-%20prova2-2o2015%20(1).md)
