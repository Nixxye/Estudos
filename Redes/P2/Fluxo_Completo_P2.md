# "Um dia na vida de uma requisição web" — o fluxo completo da P2, quadro a quadro

> **Por que este arquivo:** a questão 7 da prova de 2019 pede **"liste todos os protocolos (enlace, rede, transporte e aplicação) na sequência em que acontecem e faça um desenho"**. Aqui está o cenário inteiro, com **os endereços MAC e IP de cada mensagem**, para você entender o que cada camada faz.
> Ele **junta tudo** o que você viu: **P1** (DNS, TCP, HTTP) + **P2** (DHCP, ARP, switch, roteamento, NAT). Complementa [Fluxo_Completo_Rede.md](../P1/Fluxo_Completo_Rede.md) (versão da P1) e [Gabarito_P2_Redes.md Parte G, Q7](Gabarito_P2_Redes.md).
> **Convenção:** ✅ = visto na disciplina (detalhado).

---

# 1. O cenário (da figura do slide)

```
   REDE DA ESCOLA (68.80.2.0/24)              REDE COMCAST (68.80.0.0/13)             REDE DO GOOGLE (64.233.160.0/19)
 ┌───────────────────────────────┐        ┌────────────────────────────────┐        ┌───────────────────────────────┐
 │ [Notebook] ─── [Switch] ─── [R-escola]├──┤ roteadores ─── [Servidor DNS]  ├────────┤ roteadores ─── [Servidor Web] │
 │ (browser)       (L2)       (gateway,  │  │                68.87.71.226     │        │                 64.233.169.105│
 │                              DHCP)    │  └────────────────────────────────┘        └───────────────────────────────┘
 └───────────────────────────────┘
```
**Personagens e endereços (valores do slide + inventados para MAC):**

| Quem | IP | MAC (inventado) |
|---|---|---|
| **Notebook** (cliente) | 68.80.2.100 *(recebido por DHCP)* | `CL:IE:NT:E0:00:01` |
| **R-escola** (gateway da escola; roda o servidor DHCP) | 68.80.2.1 | `RO:UT:ER:00:00:01` |
| **Servidor DNS** (rede Comcast) | **68.87.71.226** | — |
| **Servidor Web** (Google) | **64.233.169.105** | — |
**Situação inicial:** o notebook **acaba de ser conectado**: **sem IP**, **tabela ARP vazia**, **não conhece o IP do servidor** do Google.
**Objetivo:** abrir `http://www.google.com`.

---

# 2. Visão geral em uma tabela

| # | Etapa | Protocolos | Camadas |
|---|---|---|---|
| 1 | Obter IP, máscara, gateway e DNS | **DHCP** (UDP 68→67), IP broadcast, **Ethernet broadcast** | App/Transporte/Rede/Enlace |
| 2 | Descobrir o MAC do gateway | **ARP** (request broadcast, reply unicast) | Enlace |
| 3 | Descobrir o IP de `www.google.com` | **DNS** (UDP 53) sobre IP e Ethernet | App/Transporte/Rede/Enlace |
| 4 | Levar os pacotes até o DNS e ao servidor | **IP + roteamento** (intra-AS: OSPF/RIP/IS-IS; inter-AS: **BGP**) | Rede |
| 5 | Abrir a conexão | **TCP** (SYN, SYN+ACK, ACK) | Transporte |
| 6 | Pedir e receber a página | **HTTP** (GET / resposta) sobre TCP | Aplicação |
**Em todo salto:** **Ethernet/802.11** (enlace) com **switches que aprendem MACs**.

---

# 3. Etapa 1 — DHCP: "quem sou eu e para onde vou?" ✅

O notebook **não tem IP** e **não conhece o servidor DHCP** ⇒ usa **broadcast**.
## 3.1 As 4 mensagens (DORA) e seus cabeçalhos

| Msg | Ethernet (src → dst) | IP (src → dst) | UDP (src → dst) | Conteúdo |
|---|---|---|---|---|
| **Discover** | `CL:…:01` → **`FF:FF:FF:FF:FF:FF`** | **0.0.0.0 → 255.255.255.255** | **68 → 67** | "há algum servidor DHCP?" |
| **Offer** | `RO:…:01` → broadcast | 68.80.2.1 → 255.255.255.255 | 67 → 68 | "tenho este IP: 68.80.2.100" |
| **Request** | `CL:…:01` → broadcast | 0.0.0.0 → 255.255.255.255 | 68 → 67 | "aceito 68.80.2.100" (Opção 55: pede **máscara, roteador, DNS**) |
| **ACK** | `RO:…:01` → broadcast | 68.80.2.1 → 255.255.255.255 | 67 → 68 | **IP 68.80.2.100, máscara 255.255.255.0, gateway 68.80.2.1, DNS 68.87.71.226** |
## 3.2 O que acontece em cada equipamento
- **Switch:** recebe o broadcast **FF:FF…** e **inunda** todas as portas (menos a de origem); **aprende** `CL:…:01 → porta do notebook`.
- **R-escola** (que roda o servidor DHCP): **desencapsula** — Ethernet → IP → UDP porta 67 → **serviço DHCP** — gera a resposta e a encapsula (UDP → IP → Ethernet).
- **Notebook:** recebe o ACK, **desencapsula** (Ethernet → IP → UDP → DHCP) e **configura**: **IP**, **máscara**, **gateway**, **DNS**.
**Resultado:** o notebook agora sabe **quem é** (IP), **qual é a sua rede** (máscara ⇒ 68.80.2.0/24), **para onde enviar o que é externo** (gateway) e **quem resolve nomes** (DNS).
> ⚠️ **Sem a máscara o IP não serve**: o notebook não saberia distinguir destino local de remoto.

---

# 4. Etapa 2 — ARP: o MAC do gateway ✅

Para enviar qualquer coisa ao DNS (68.87.71.226, **fora** da sua /24), o notebook precisa de um **quadro para o gateway** ⇒ precisa do **MAC do 68.80.2.1**.

| Msg | Ethernet | Conteúdo ARP |
|---|---|---|
| **ARP Request** | `CL:…:01` → **FF:FF:FF:FF:FF:FF** | "**quem tem 68.80.2.1?** responda a 68.80.2.100 (MAC `CL:…:01`)" |
| **ARP Reply** | `RO:…:01` → `CL:…:01` (**unicast**) | "**68.80.2.1 está em `RO:…:01`**" |
- **Sem cabeçalho IP** (ARP vai direto no quadro Ethernet).
- **Switch:** inunda o request; no reply já conhece o notebook ⇒ **só à porta dele**; aprende o MAC do roteador.
- **R-escola** também **aprende** o par (68.80.2.100, `CL:…:01`) ao receber o request.
**Resultado:** o notebook agora tem a **tabela ARP**: `68.80.2.1 → RO:…:01` (TTL ≈ 20 min).

---

# 5. Etapa 3 — DNS: o IP de `www.google.com` ✅

O notebook cria a **consulta DNS** (tipo A de `www.google.com`) e a encapsula:

| Camada | Cabeçalho |
|---|---|
| Aplicação | **DNS** (consulta) |
| Transporte | **UDP**: porta origem efêmera (ex.: 53000) → **destino 53** |
| Rede | **IP: 68.80.2.100 → 68.87.71.226** |
| Enlace | **Ethernet: `CL:…:01` → `RO:…:01`** (o MAC do **gateway**, não do DNS!) |
## 5.1 A consulta atravessa a rede (hop-by-hop)

| Salto | MAC origem → destino | IP origem → destino |
|---|---|---|
| notebook → switch → **R-escola** | `CL:…:01` → `RO:…:01` | 68.80.2.100 → 68.87.71.226 |
| R-escola → (próximo roteador, rede Comcast) | MAC da saída de R-escola → MAC do próximo roteador | **68.80.2.100 → 68.87.71.226** |
| … → **servidor DNS** | MAC do último roteador → MAC do DNS | **68.80.2.100 → 68.87.71.226** |
- Em cada roteador: **desencapsula o quadro**, lê o **IP de destino**, **LPM** na tabela de repasse (montada por **OSPF/RIP/IS-IS** dentro de cada AS e **BGP** entre eles), **TTL − 1**, **recalcula o checksum**, e **refaz o quadro** (novo MAC de origem = interface de saída; novo MAC de destino = próximo salto; para isso pode fazer **ARP** na rede seguinte).
- **IPs inalterados** (se a escola usar **NAT**, o IP de origem seria traduzido na borda — fora do slide).
## 5.2 A resposta
O servidor DNS (o DNS "local" do provedor; se não tiver em cache, consulta de forma iterativa raiz → TLD → autoritativo, como na P1) responde: **IP 64.233.169.105**, em **UDP 53 → porta efêmera**, **IP 68.87.71.226 → 68.80.2.100**, roteada de volta; no último salto o quadro chega ao notebook com **MAC origem = `RO:…:01`** e **MAC destino = `CL:…:01`**.
**Resultado:** o navegador sabe **o IP do servidor web**.

---

# 6. Etapa 4 — Roteamento (o que "pavimenta" as etapas 3, 5 e 6) ✅
- **Intra-AS (IGP):** dentro da **escola**, da **Comcast** e do **Google**, os roteadores usam **OSPF, RIP ou IS-IS** (estado de enlace/Dijkstra ou vetor de distâncias) para saber chegar a cada sub-rede interna.
- **Inter-AS (BGP):** os **roteadores de borda** (gateways) trocam **anúncios de prefixos com AS-PATH** (eBGP) e propagam internamente (iBGP); a seleção segue **política (Local Preference)**, depois **menor AS-PATH**, depois **hot potato**.
- **Plano de dados:** cada roteador usa a **tabela de repasse** com **longest prefix match** (no cenário: 68.87.0.0/…, 64.233.160.0/19 etc.).
- **ICMP:** erros e diagnósticos (TTL expirado, destino inalcançável) — também fazem parte do plano de controle.

---

# 7. Etapa 5 — TCP: a conexão com o servidor web ✅

O notebook faz `connect(64.233.169.105, 80)`: **3-way handshake** (a P1 detalha seq/ACK):

| Msg | TCP | IP | Ethernet (1º salto) |
|---|---|---|---|
| **SYN** | porta efêmera (ex.: 52114) → **80**, `SYN, seq=x` | 68.80.2.100 → **64.233.169.105** | `CL:…:01` → `RO:…:01` |
| **SYN+ACK** | 80 → 52114, `SYN+ACK, seq=y, ack=x+1` | 64.233.169.105 → 68.80.2.100 | (volta salto a salto) |
| **ACK** | 52114 → 80, `ACK, ack=y+1` | 68.80.2.100 → 64.233.169.105 | `CL:…:01` → `RO:…:01` |
- Os segmentos são **roteados entre domínios** (escola → Comcast → Google) pelas tabelas IGP/BGP.
- No servidor: o **socket de boas-vindas** (porta 80) aceita; o `accept()` cria o **socket de conexão** dedicado.
- No **último salto** (rede do Google), o roteador pode precisar de um **ARP** para achar o **MAC do servidor web**.

---

# 8. Etapa 6 — HTTP: a página ✅
1. **GET** (`GET / HTTP/1.1`, `Host: www.google.com`) dentro do **segmento TCP** → **datagrama IP** (68.80.2.100 → 64.233.169.105) → **quadro Ethernet** (para o MAC do gateway).
2. O servidor responde **200 OK + HTML** (vários segmentos TCP, cada um com ACKs; **fluxo e congestionamento** como na P1).
3. Os **datagramas IP voltam** roteados (64.233.169.105 → 68.80.2.100) até o notebook.
4. O navegador pede os demais objetos (HTTP persistente/pipelining, como na P1).

---

# 9. Como os endereços mudam ao longo de TODO o caminho (resumo)

| Campo | Muda a cada salto? | Observação |
|---|---|---|
| **IP origem/destino** | **Não** | 68.80.2.100 ↔ destino (sem NAT) |
| **MAC origem/destino** | **Sim** | hop-by-hop; 1º salto: notebook → MAC do **gateway** |
| **TTL (IP)** | **Sim (−1)** | checksum IP recalculado |
| **Portas TCP/UDP** | Não | só os hosts leem (**NAT altera na borda, se houver**) |
| **Tabela do switch** | — | aprende **MAC → porta** |
| **Tabela ARP** | — | aprende **IP → MAC** na LAN |

---

# 10. Desenho para a prova (versão enxuta)

```
 Notebook            Switch            R-escola (gateway, DHCP)        rede Comcast (DNS)            rede Google (Web)
    │ 1 DHCP Discover (broadcast) ─────────►│                                                                       
    │◄──────────────── DHCP Offer/ACK (IP, máscara, gateway, DNS) ────────────│                                    
    │ 2 ARP request (broadcast: quem é 68.80.2.1?) ─►│                                                              
    │◄───────────────── ARP reply (MAC do roteador) ──│                                                              
    │ 3 DNS query (UDP 53, p/ MAC do gateway) ─────►│──── roteado (OSPF/BGP) ───────►│ DNS server                        
    │◄──────────────── DNS reply (IP do Google) ──────────────────────────────────────│                               
    │ 4 TCP SYN ───────────────────────────────────►│──── roteado entre ASes (BGP) ────────────────────────────►│ Web  
    │◄──────────────────────────────────────────────  SYN+ACK ◄────────────────────────────────────────────────│      
    │ 5 TCP ACK + HTTP GET ──────────────────────────────────────────────────────────────────────────────────►│      
    │◄──────────────────────────────────────────────────  HTTP 200 OK (página) ◄────────────────────────────│      
```
**Lista final (ordem):** **DHCP → ARP → DNS → (IP/roteamento: OSPF/RIP/IS-IS + BGP) → TCP (3-way) → HTTP**, tudo sobre **Ethernet/802.11** e com **switch (self-learning)** no meio.

---

# 11. Perguntas para testar se entendeu
1. Por que o **DHCP Discover** usa **IP origem 0.0.0.0 e destino 255.255.255.255**? (Sem IP; sem conhecer o servidor.)
2. Por que o notebook faz **ARP do gateway** e **não** do servidor DNS? (DNS é **externo à sub-rede**; o quadro vai ao gateway; IP destino = DNS.)
3. O que muda e o que **não muda** em um datagrama ao atravessar roteadores? (MAC e TTL mudam; IP não.)
4. Por que o **DNS usa UDP** e o **HTTP usa TCP**? (P1: transação curta × transferência confiável.)
5. Onde entram **OSPF/BGP**? (Constroem as **tabelas de repasse** que permitem os saltos das etapas 3, 5 e 6.)
6. O que o **switch** faz com o broadcast do DHCP? (**Inunda** e **aprende** o MAC.)
7. Quantas "ida e volta" de rede para a primeira página? (DHCP + ARP + DNS + 1 RTT do handshake + 1 RTT do GET + dados — ver as tabelas de RTT da P1.)
