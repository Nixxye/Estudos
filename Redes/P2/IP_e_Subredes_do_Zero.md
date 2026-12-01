# IP, sub-redes, CIDR, DHCP e NAT — do zero até resolver qualquer conta

> **Objetivo:** que você consiga, **sem decorar, calcular** faixas de endereços, dividir blocos em sub-redes (iguais e de tamanhos diferentes), decidir se dois hosts estão na mesma sub-rede, aplicar o *longest prefix match*, montar tabelas NAT e entender DHCP/IPv6.
> Complementos: [Resumo_P2_Redes.md](Resumo_P2_Redes.md) §2–§6 · [Gabarito_P2_Redes.md](Gabarito_P2_Redes.md) · [Treino_P2.md](Treino_P2.md).

## Índice
1. O que é um endereço IP (e o que ele identifica)
2. Binário em 2 minutos e a tabela das máscaras
3. Calculando rede, broadcast e faixa (receita de 5 passos)
4. Dois hosts estão na mesma sub-rede?
5. Dividindo um bloco: sub-redes iguais e VLSM
6. Agregação de rotas e Longest Prefix Match
7. NAT passo a passo
8. DHCP passo a passo
9. Fragmentação IP (conta)
10. IPv6 (o que cai)
11. Exercícios resolvidos

---

# 1. O que é um endereço IP

- **32 bits** (IPv4), escritos em **4 octetos** de 8 bits (cada um de 0 a 255): `192.168.1.10` = `11000000.10101000.00000001.00001010`.
- O IP identifica a **interface de rede** (a "placa"), **não o computador**. Um host tem 1 ou 2 interfaces; **um roteador tem várias**, **cada uma em uma sub-rede diferente**.
- Todo IP tem duas partes: **prefixo (rede)** = "bairro" e **sufixo (host)** = "casa". **A máscara diz onde termina o prefixo.**
- **Mesma sub-rede** ⇒ conversam **sem roteador** (camada 2, switch). **Sub-redes diferentes** ⇒ precisam de **roteador** (camada 3).

---

# 2. Binário em 2 minutos e a tabela das máscaras

## 2.1 Pesos dos bits de um octeto
```
bit:    7    6    5    4    3    2    1    0
peso: 128   64   32   16    8    4    2    1
```
Exemplos: `192 = 128+64 = 1100 0000` · `134 = 128+4+2 = 1000 0110` · `254 = 1111 1110` · `13 = 8+4+1 = 0000 1101`.

## 2.2 Valores possíveis de um octeto de máscara

| Bits 1 no octeto | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Valor da máscara | **128** | **192** | **224** | **240** | **248** | **252** | **254** | **255** |
| **Tamanho do bloco** (256 − máscara) | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
> **Truque do "número mágico":** o **tamanho do bloco** no octeto onde a máscara "corta" é `256 − (valor da máscara naquele octeto)`. As redes começam em **múltiplos** desse tamanho.

## 2.3 Tabela de prefixos úteis

| CIDR | Máscara | Endereços (2^h) | Hosts (2^h − 2) |
|---|---|---|---|
| /8 | 255.0.0.0 | 16 777 216 | 16 777 214 |
| /12 | 255.240.0.0 | 1 048 576 | 1 048 574 |
| /16 | 255.255.0.0 | 65 536 | 65 534 |
| /18 | 255.255.192.0 | 16 384 | 16 382 |
| /20 | 255.255.240.0 | 4 096 | 4 094 |
| /21 | 255.255.248.0 | 2 048 | 2 046 |
| /22 | 255.255.252.0 | 1 024 | 1 022 |
| /23 | 255.255.254.0 | 512 | 510 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |
**Por que "− 2"?** O **primeiro** endereço do bloco é o **endereço da rede** (bits de host = 0) e o **último** é o **broadcast** (bits de host = 1): nenhum dos dois pode ser dado a um host.
**Hosts = 2^(32 − x) − 2**, onde **x** é o comprimento do prefixo.

---

# 3. Calculando rede, broadcast e faixa (receita de 5 passos)

Dado **IP/x**:
1. Descubra **em qual octeto a máscara "corta"** (x ÷ 8 e o resto).
2. Calcule o **tamanho do bloco** nesse octeto (256 − valor da máscara no octeto).
3. **Rede** = maior **múltiplo do bloco** ≤ valor do octeto; **octetos à direita = 0**; octetos à esquerda = iguais ao IP.
4. **Broadcast** = (rede + bloco − 1) nesse octeto; **octetos à direita = 255**.
5. **1º host** = rede + 1; **último host** = broadcast − 1.

### Exemplos (todos conferidos)
**(a) 200.23.16.14/23** (slide) — corta no 3º octeto (23 = 8+8+7): máscara 255.255.**254**.0; bloco = 256−254 = **2**; 3º octeto = 16 (múltiplo de 2) ⇒ rede **200.23.16.0**; broadcast **200.23.17.255**; hosts 200.23.16.1 – 200.23.17.254 (510).

**(b) 214.97.254.0/23** (lista IP) — bloco 2 no 3º octeto; 254 é múltiplo de 2 ⇒ rede **214.97.254.0**; broadcast **214.97.255.255**; hosts 214.97.254.1 – 214.97.255.254.

**(c) 200.134.25.13/12** (prova 2019) — 12 = 8 + 4: corta no **2º octeto**; máscara 255.**240**.0.0; bloco = 256−240 = **16**; 2º octeto = 134; múltiplo de 16 ≤ 134 = **128** (128 + 16 = 144 > 134) ⇒ rede **200.128.0.0**; broadcast: 2º octeto = 128+16−1 = **143**, resto 255 ⇒ **200.143.255.255**; hosts **200.128.0.1 – 200.143.255.254**.

**(d) 192.168.1.130/26** — máscara 255.255.255.**192**; bloco **64**; 130 ⇒ múltiplos 0, 64, **128**, 192 ⇒ rede **192.168.1.128**; broadcast **192.168.1.191**; hosts .129 – .190 (62).

**(e) 172.16.45.200/20** — 20 = 8+8+4: corta no 3º octeto; máscara 255.255.**240**.0; bloco **16**; 45 ⇒ múltiplos 32, 48 ⇒ **32** ⇒ rede **172.16.32.0**; broadcast **172.16.47.255**; hosts 172.16.32.1 – 172.16.47.254 (4094).

**(f) 10.5.77.9/21** — máscara 255.255.**248**.0; bloco **8**; 77 ⇒ múltiplos 72, 80 ⇒ **72** ⇒ rede **10.5.72.0**; broadcast **10.5.79.255**; hosts 2046.

### Verificação pelo AND (como o hardware faz)
```
IP        200.23.16.14   11001000 00010111 00010000 00001110
Máscara   /23            11111111 11111111 11111110 00000000
AND  →    200.23.16.0    11001000 00010111 00010000 00000000   ← rede
```
Onde a máscara tem **1**, o bit do IP **passa**; onde tem **0**, o resultado **zera**.

---

# 4. Dois hosts estão na mesma sub-rede?

**Método:** calcule a **rede** de cada um **com a mesma máscara** e compare. Iguais ⇒ **mesma sub-rede**.
- **A = 192.168.10.37/27**, **B = 192.168.10.60/27**, **C = 192.168.10.70/27**. Bloco = 32 (255.255.255.224): redes ... 0, 32, 64, 96.
  - A (37) ⇒ rede **.32**; B (60) ⇒ rede **.32** ⇒ **A e B: mesma sub-rede**.
  - C (70) ⇒ rede **.64** ⇒ **diferente** de A (precisam do roteador).

**O que o host faz (slide A7 s.34):** o SO faz **dois ANDs** com **a sua máscara**: (1) seu IP ⇒ *minha rede*; (2) IP do destino ⇒ *rede do destino*.
- **Iguais:** quadro direto ao **MAC do destino** (ARP do destino). O **roteador não participa**.
- **Diferentes:** quadro ao **MAC do gateway** (ARP do gateway) com **IP de destino = o do destino final**.
> **Sem máscara o IP é inútil**: o host não consegue decidir. Por isso o DHCP entrega a máscara.

---

# 5. Dividindo um bloco: sub-redes iguais e VLSM

## 5.1 Sub-redes **iguais** (empréstimo de bits)
Para **N sub-redes** iguais: **s = ⌈log₂ N⌉** bits emprestados da parte de host ⇒ novo prefixo = **x + s**; cada sub-rede tem **2^(32−(x+s))** endereços.
**Exemplo do slide:** ISP com **200.23.16.0/20**, 8 clientes ⇒ s = 3 (2³ = 8) ⇒ **/23**:
`200.23.16.0/23`, `200.23.18.0/23`, `200.23.20.0/23`, `200.23.22.0/23`, `200.23.24.0/23`, `200.23.26.0/23`, `200.23.28.0/23`, `200.23.30.0/23`. (Os 20 bits do ISP não mudam; os 3 bits emprestados variam de 000 a 111; saltos de 2 no 3º octeto porque o bloco /23 tem 512 endereços.)
**Exemplo 2:** 192.168.1.0/24 em 4 sub-redes ⇒ s = 2 ⇒ **/26** (62 hosts): `.0/26`, `.64/26`, `.128/26`, `.192/26`.

## 5.2 Várias camadas (hierarquia) — o `ip.pdf`
**4 cidades × 3 andares × 8 redes = 96 redes** em **200.154.128.0/20**: 2⁷ = 128 ≥ 96 ⇒ 7 bits ⇒ **/27** (**30 hosts**). Dividindo em camadas: cidade (2 bits) → /22; andar (2 bits, usa 3 de 4) → /24; rede (3 bits) → /27.

## 5.3 VLSM (tamanhos diferentes) — algoritmo
1. Para cada sub-rede, calcule os **hosts necessários** (**some a interface do roteador/gateway**, se pedido) e o menor bloco **2^h ≥ hosts + 2**.
2. **Ordene do maior para o menor.**
3. Aloque **em sequência**, cada bloco **alinhado** (começa em múltiplo do próprio tamanho), **sem sobrepor**.
4. Enlaces ponto-a-ponto entre roteadores usam **/30** (2 hosts).

**Exemplo A (prova 2019, Q4): 223.1.17.0/24 com 60, 90 e 12 interfaces**
- 90 ⇒ 2⁷=128 ⇒ **/25**; 60 ⇒ 2⁶=64 ⇒ **/26**; 12 ⇒ 2⁴=16 ⇒ **/28**.
- Alocação (o professor coloca o /25 na metade de cima): **90: 223.1.17.128/25** (.128–.255); **60: 223.1.17.0/26** (.0–.63); **12: 223.1.17.64/28** (.64–.79). (Alocar o /25 em .0 e os outros depois também seria válido; o essencial é **não sobrepor**.)
- ⚠️ Cuidado: **.192/28 está dentro de .128/25** (.128–.255) ⇒ **sobreposição**. Não use.

**Exemplo B (ip.pdf nº 2): 200.10.128.0/25**
- 44 PCs + 1 gateway = 45 ⇒ **/26**; 23 PCs + 1 = 24 ⇒ **/27**; enlaces **/30**.
- **200.10.128.0/26** (.0–.63) · **200.10.128.64/27** (.64–.95) · **/30s**: .96, .100, .104.

**Exemplo C (extra): 192.168.0.0/24 para LANs de 100, 50 e 25 hosts + 2 enlaces**

| Rede | Precisa | Bloco | Rede | Faixa de hosts |
|---|---|---|---|---|
| LAN 1 | 100 | /25 (126) | **192.168.0.0/25** | .1–.126 |
| LAN 2 | 50 | /26 (62) | **192.168.0.128/26** | .129–.190 |
| LAN 3 | 25 | /27 (30) | **192.168.0.192/27** | .193–.222 |
| Enlace 1 | 2 | /30 | **192.168.0.224/30** | .225–.226 |
| Enlace 2 | 2 | /30 | **192.168.0.228/30** | .229–.230 |
Sobra a partir de 192.168.0.232 (.232–.255).

**Erros comuns:** esquecer o **−2** e a **interface do roteador**; alinhar errado o bloco; **sobrepor** blocos; alocar em ordem crescente de tamanho (desperdiça e dá sobreposição).

---

# 6. Agregação de rotas e Longest Prefix Match (LPM)

## 6.1 Agregação (supernetting)
Vários prefixos **contíguos e alinhados** viram **um único** prefixo mais curto, e os roteadores do núcleo guardam **uma só rota**.
- **200.23.16.0/24, .17.0/24, .18.0/24, .19.0/24** → **200.23.16.0/22** (4 blocos; 16 é múltiplo de 4 ✓).
- **200.23.17.0/24 – 200.23.20.0/24** **não** agregam em um /22 (17 não é múltiplo de 4).
**Hierarquia no Brasil:** ICANN/IANA → LACNIC → NIC.br/Registro.br → ISPs/RNP → organizações. Um roteador no Japão tem a rota `200.0.0.0/8` "para a América Latina".

## 6.2 LPM — a regra de ouro do encaminhamento
Com várias rotas casando, **vence a de prefixo mais longo**. Tabela do slide:

| Prefixo | Faixa | Interface |
|---|---|---|
| 200.23.16.0/21 | 200.23.16.0 – 200.23.23.255 | 0 |
| 200.23.24.0/24 | 200.23.24.0 – 200.23.24.255 | 1 |
| 200.23.24.0/21 | 200.23.24.0 – 200.23.31.255 | 2 |
| 0.0.0.0/0 | tudo | 3 (padrão) |
**Destinos:**

| Destino | Casa com | Vence | Interface |
|---|---|---|---|
| 200.23.18.7 | /21 (.16–.23) e /0 | /21 | **0** |
| 200.23.24.5 | /24, /21 (.24–.31) e /0 | **/24** (24 bits) | **1** |
| 200.23.30.1 | /21 (.24–.31) e /0 | /21 | **2** |
| 200.23.40.1 | só /0 | padrão | **3** |
**Como conferir:** converta o destino e o prefixo para binário e compare os **x primeiros bits**; o maior x que bate, vence. Em hardware: **TCAM** (compara com todas as linhas em paralelo).
**Rotas específicas (slide A8):** o ISPs-R-Us anuncia `200.23.18.0/23` (mais específica que o /20 do Fly-By-Night) ⇒ o tráfego para a Org 1 vai por ele, **pelo LPM**.

---

# 7. NAT passo a passo

**Regra:** o NAT troca **(IP privado, porta)** por **(IP público, porta nova)** na saída e desfaz na entrada, usando uma **tabela**.
```
Host 10.0.0.1:3345 ─► [NAT 138.76.29.7] ─► Servidor 128.119.40.186:80
  S=10.0.0.1,3345 → D=128.119.40.186,80          (1 saída original)
  S=138.76.29.7,5001 → D=128.119.40.186,80       (2 depois do NAT)  tabela: 5001 ↔ 10.0.0.1:3345
  S=128.119.40.186,80 → D=138.76.29.7,5001       (3 resposta)
  S=128.119.40.186,80 → D=10.0.0.1,3345          (4 depois do NAT)
```
**Construindo a tabela (lista IP):** 3 hosts × 2 conexões ⇒ **6 entradas**, cada uma com **porta externa distinta** (ex.: 5001–5006) para o **mesmo IP público** (24.34.112.235).
- **Por que mudar a porta?** vários hosts podem usar a **mesma porta de origem** (3345); a **porta externa única** é a chave para devolver a resposta ao host certo.
- **Capacidade:** 2¹⁶ ≈ 65 000 portas ⇒ > 60 000 conexões por IP público.
- **Pacote de entrada sem entrada na tabela** (conexão iniciada de fora) *(além dos slides)*: normalmente é **descartado** (por isso "segurança passiva"; porém **NAT não é firewall**).
- **Endereços privados:** `10.0.0.0/8`, `172.16.0.0/12` (172.16.0.0–172.31.255.255), `192.168.0.0/16`. Ex.: **172.32.0.1** é **público** (fora do 172.16–31).
- **Críticas:** viola camadas (lê a camada 4) e o **fim-a-fim**; P2P/servidores atrás de NAT exigem *NAT traversal*; **CGNAT** no ISP. Solução definitiva: **IPv6**.

---

# 8. DHCP passo a passo

**Cenário:** notebook sem IP entra numa LAN com roteador/servidor DHCP **192.168.1.1**.

| Passo | Mensagem | Camadas (Ethernet / IP / UDP) |
|---|---|---|
| 1 | **Discover** | **FF:FF:FF:FF:FF:FF** / **0.0.0.0 → 255.255.255.255** / **68 → 67** |
| 2 | **Offer** (servidor oferece IP) | broadcast (o cliente ainda não tem IP) / servidor → 255.255.255.255 / 67 → 68 |
| 3 | **Request** ("aceito este IP") | broadcast |
| 4 | **ACK** ("é seu") | traz **IP (192.168.1.101), máscara (255.255.255.0), gateway (192.168.1.1), DNS (ex.: 68.87.71.226)** e tempo de concessão |
- **Por que broadcast:** o cliente **não tem IP** e **não conhece o servidor**.
- O switch **inunda** o broadcast e **aprende** o MAC do cliente (self-learning).
- No cliente, a mensagem **Request** carrega a **Opção 55** (lista de parâmetros pedidos: **máscara, roteador, DNS**).
- **Servidor DHCP em casa:** serviço do **roteador Wi-Fi**. O mesmo roteador é **cliente DHCP** na WAN (IP público dinâmico do ISP).
- **Estático × dinâmico:** estático (servidores, infraestrutura) × DHCP (plug-and-play, mobilidade, reaproveitamento).

---

# 9. Fragmentação IP (a conta)

**Regras:** cabeçalho IP = **20 B**. **Dados por fragmento** (exceto o último) = **múltiplo de 8** e ≤ MTU − 20. **Offset = (bytes de dados anteriores) / 8.** **MF = 1** em todos exceto o último.
**Exemplo do slide:** 4000 B (3980 dados), MTU 1500: dados/fragmento = 1480 (múltiplo de 8 ✓) ⇒ 1480, 1480, **1020**; offsets **0, 185, 370**; tamanhos 1500, 1500, **1040**; MF 1, 1, 0.
**Exemplo 2 (extra):** 3000 B (2980 dados), MTU 1000 ⇒ máx. 980 de dados, mas 980 não é múltiplo de 8 ⇒ **976 (=122·8)** ⇒ fragmentos de dados 976, 976, 976, **52** (4 fragmentos); tamanhos 996, 996, 996, **72**; offsets **0, 122, 244, 366**; MF 1,1,1,0.
**Remontagem só no destino** (os roteadores não remontam). No **IPv6**, roteadores **não fragmentam** (descartam e mandam ICMPv6 *Packet Too Big*).

---

# 10. IPv6 (o que cai)

- **128 bits** = 8 grupos de 16 bits em hexa. **Compressão:** omitir zeros à esquerda e substituir **uma** sequência de grupos 0 por `::` (**uma vez só**).
  - `2001:0db8:0000:0000:0000:ff00:0042:8329` → **`2001:db8::ff00:42:8329`**.
  - `2001:0db8:0000:0000:0000:0000:0000:0001` → **`2001:db8::1`**.
- **Prefixos:** /32 ISP · /48 site (campus) · **/64 LAN** (obrigatório para SLAAC). Estrutura: **prefixo de rede (64) + Interface ID (64)**.
- **Cabeçalho fixo 40 B**; **sem checksum**; **sem fragmentação nos roteadores**; **Hop Limit** = TTL; **Next Header** = protocolo.
- **SLAAC:** o host manda **RS**, o roteador responde **RA** com o prefixo /64; o host monta `prefixo + Interface ID` (EUI-64 ou aleatório). **Sem servidor DHCP.** **DHCPv6 stateless** (só opções) × **stateful** (servidor controla o endereço).
- **EUI-64 (conta):** MAC `00:1A:2B:3C:4D:5E` → insere `FF:FE` no meio: `001A:2BFF:FE3C:4D5E` → **inverte o 7º bit** do 1º byte (00 → 02): **`021A:2BFF:FE3C:4D5E`**.
- **Endereços especiais:** `::1/128` loopback · `::/128` não especificado · **link-local `fe80::/10`** (por interface, não roteável) · **multicast `ff00::/8`**: `ff02::1` (todos), `ff02::2` (roteadores), **solicited-node `ff02::1:ffxx:xxxx`** (substitui o **ARP**; NDP).
- **Sem broadcast** (multicast, a NIC descarta sem acordar a CPU).
- **Transição:** **dual stack** (DNS: **AAAA** ⇒ IPv6, **A** ⇒ IPv4); **tunelamento** (IPv6 em IPv4, protocolo 41); **NAT64** para IPv6-only; **Happy Eyeballs** (tenta v4/v6 em paralelo).
- **IPv6 e NAT:** o NAT (como conhecemos) deixa de ser necessário; segurança por **firewall stateful**.

---

# 11. Exercícios resolvidos

**E1.** Faixa de **192.168.0.77/28**. **R:** /28 ⇒ bloco 16 no 4º octeto; 77 ⇒ 64..79 ⇒ rede **192.168.0.64**, broadcast **192.168.0.79**, hosts **.65–.78** (14).
**E2.** Quantas sub-redes /27 cabem em um /24? E quantos hosts cada? **R:** 2³ = **8**; **30** hosts.
**E3.** A rede **10.0.0.0/8** foi dividida em /16. Quantas sub-redes? **R:** 2⁸ = **256**.
**E4.** Qual a máscara de **/21**? **R:** 255.255.**248**.0 (8+8+5 bits; 248 = 1111 1000).
**E5.** O IP **172.20.5.1** é privado? **R:** Sim (172.16–172.31). **172.32.5.1**? **R:** **Não** (público).
**E6.** Dois hosts **10.1.2.200/25** e **10.1.2.130/25** estão na mesma sub-rede? **R:** /25 ⇒ blocos 0–127 e 128–255 ⇒ ambos (200 e 130) em **10.1.2.128** ⇒ **mesma**.
**E7.** **LPM** com rotas 10.0.0.0/8 → A, 10.1.0.0/16 → B, 10.1.2.0/24 → C. Destino **10.1.2.9**? **R:** casa com as 3; **/24 vence** ⇒ **C**. Destino **10.1.9.9** ⇒ **B** (/16). Destino **10.9.9.9** ⇒ **A** (/8).
**E8.** ISP com **/20** e 8 clientes — qual a máscara de cada? **R:** **/23** (empresta 3 bits).
**E9.** Um roteador tem 3 interfaces em 3 sub-redes /24: 223.1.1.0, 223.1.2.0, 223.1.3.0. A interface da sub-rede 223.1.2.0 pode ser 223.1.1.1? **R:** **Não**: cada interface de roteador pertence a **uma sub-rede diferente**, e o IP deve estar **no prefixo da sub-rede** à qual a interface pertence.
**E10.** **Fragmentos:** datagrama de 1500 B (1480 de dados), MTU 576 ⇒ máx. dados 556 ⇒ múltiplo de 8: **552** ⇒ 552, 552, 376 ⇒ offsets 0, 69, 138; tamanhos 572, 572, 396.
