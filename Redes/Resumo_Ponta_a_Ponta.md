# Redes de Computadores — o caminho completo de uma mensagem, ponta a ponta

> **O que é este arquivo:** um resumo de **toda a disciplina (aulas 1 a 11)** contado como **uma história única**: o que acontece, em ordem, desde que você entra na rede até a página aparecer na tela e a conexão ser encerrada. Cada etapa diz **quem fala com quem, em qual protocolo, qual endereço e qual cabeçalho** estão em jogo, e **qual aula** cobre aquilo.
> **Como usar:** leia de cima para baixo uma vez (visão geral) e depois consulte as seções. Para detalhes e exercícios: [P1/Resumo_P1_Redes.md](P1/Resumo_P1_Redes.md), [P2/Resumo_P2_Redes.md](P2/Resumo_P2_Redes.md) e os guias "do zero" de cada pasta.
> **Aulas:** A1 Introdução · A2 Aplicação/HTTP · A3 SMTP, DNS, P2P, sockets · A4 Transporte (UDP, rdt, GBN/SR) · A5 TCP · A6 Congestionamento · A7 Rede: plano de dados · A8 DHCP, NAT, IPv6 · A9 Plano de controle (roteamento) · A10 Enlace (acesso ao meio) · A11 Enlace 2 (MAC, ARP, switch, VLAN).
> *(além dos slides)* marca detalhes que ajudam a entender, mas não são cobrados.

---

# 0. O cenário que vamos seguir

Você está em casa, no Wi-Fi, e digita `http://www.google.com` no navegador. **Os valores abaixo são inventados** para ilustrar.

| Quem | Papel | IP | MAC (resumido) |
|---|---|---|---|
| **Notebook** | cliente (host de borda) | **192.168.1.101** *(privado, recebido por DHCP)* | `N` |
| **Roteador doméstico** | gateway da casa: **roteador + switch + Wi-Fi + servidor DHCP + NAT** | LAN **192.168.1.1** · WAN **177.10.20.30** *(IP público dinâmico)* | `RL` (LAN) · `RW` (WAN) |
| **Servidor DNS do provedor** | resolvedor recursivo (DNS "local") | 177.10.0.53 | — |
| **Roteadores do provedor e da Internet** | encaminham pelos prefixos (OSPF dentro de cada AS, BGP entre ASes) | vários | vários |
| **Servidor web (Google)** | servidor HTTP, porta **80** | **64.233.169.105** | `S` |

**Ponto de partida:** o notebook **acabou de se conectar**: **sem IP, tabela ARP vazia** e **sem saber o IP do servidor**.

```
 CASA (192.168.1.0/24)                      REDE DO PROVEDOR (AS)                 INTERNET (vários ASes)       REDE DO GOOGLE (AS)
 ┌───────────────────────────┐        ┌────────────────────────────┐        ┌───────────────────┐        ┌─────────────────────┐
 │ [Notebook]──Wi-Fi──┐      │        │                            │        │                   │        │                     │
 │                    ├[Roteador]──────► roteadores ─► [DNS ISP]    ├────────┤ roteadores (BGP)  ├────────┤ roteadores ─►[Web]  │
 │ [PC]──cabo──[switch]┘ NAT │        │  (OSPF dentro do AS)       │        │                   │        │      64.233.169.105 │
 └───────────────────────────┘        └────────────────────────────┘        └───────────────────┘        └─────────────────────┘
```

---

# 0.1 Mapa visual: os diagramas do caminho completo

> Três figuras, da mais geral para a mais detalhada. Cada uma existe em **PNG** (para ler aqui), **SVG** (vetorial, dá zoom sem perder qualidade) e **`.drawio`** (editável: abra em [app.diagrams.net](https://app.diagrams.net) ou na extensão do VS Code e mova o que quiser). Os arquivos ficam na pasta [imagens/](imagens/).

## Figura 1: o fluxo ponta a ponta (a figura principal)

![Fluxo ponta a ponta: do notebook ao servidor web](imagens/fluxo_ponta_a_ponta.png)

Arquivos: [SVG](imagens/fluxo_ponta_a_ponta.svg) · [draw.io](imagens/fluxo_ponta_a_ponta.drawio)

### Como ler

- **Colunas (raias):** cada coluna é um equipamento. Da esquerda para a direita: **Notebook**, **Switch/AP**, **Roteador de casa** (NAT e servidor DHCP), **Roteadores** (do ISP, da Internet e do Google, agrupados), **DNS do ISP** e **Servidor web**. O texto abaixo do nome diz até que camada cada um chega: o switch vai até a 2, o roteador até a 3 e os hosts até a 5.
- **Faixas horizontais:** são as fases, de cima para baixo, na ordem em que acontecem. O tempo corre para baixo.
- **Setas:** cada seta é **uma mensagem**, numerada de 1 a 16, do emissor para o receptor.
- **Cartão acima da seta:** mostra os **cabeçalhos da mensagem, camada por camada**, como saem do emissor. As cores dizem a camada:
  - laranja = **aplicação** (DHCP, DNS, HTTP);
  - vermelho = **transporte** (UDP ou TCP, com portas, seq, ack);
  - azul = **rede** (IP de origem → destino);
  - verde = **enlace** (Ethernet, com MAC de origem → destino, e ARP).
- **Etiquetas abaixo da seta:** dizem **o que cada equipamento faz com a mensagem** quando ela passa por ali ou chega:
  - cinza = **switch** (enlace): aprende MAC, inunda ou encaminha por MAC;
  - verde-água = **plano de dados** do roteador: NAT, consulta à FIB (LPM), TTL − 1, MAC novo;
  - branca = ação do host (socket, cache, cwnd).
- **Faixa 0 (roxo):** é o **plano de controle**, com colunas próprias (R1, R2, roteadores de borda B1 e B2, controlador SDN). Não são mensagens do notebook: rodam **o tempo todo em segundo plano** (OSPF, RIP, BGP, OpenFlow) e produzem as tabelas de repasse que o plano de dados usa nas mensagens 7 a 16.
- **Faixas V1 a V7 (fundo creme, no fim da figura):** são as **variações** do caminho, cada uma com as suas colunas: **V1** IPv6, **V2** mesma LAN, **V3** fragmentação e MTU, **V4** VPN, **V5** VLAN e STP, **V6** ICMP (ping e traceroute), **V7** acesso ao meio (CSMA/CA). Cada uma repete só o que muda em relação ao caminho principal.

### Fase a fase

| Faixa | Mensagens | O que acontece | O que observar no diagrama |
|---|---|---|---|
| **0** Plano de controle (A9) | `0.1` a `0.6` (entre roteadores) | OSPF (IP proto 89) e RIP (UDP 520) dentro do AS, BGP (TCP 179) entre ASes e iBGP dentro do AS, OpenFlow (TCP 6653) no SDN; Dijkstra/Bellman-Ford; **RIB → FIB** | é a única faixa que não envolve o notebook; sem ela o roteador não saberia por onde mandar |
| **1** Entrar na rede (A10, A8) | 1 a 4 | DHCP **DORA**: o notebook não tem IP, então tudo é **broadcast**; ao final recebe IP, máscara, gateway e DNS | IP de origem **0.0.0.0**, MAC de destino **FF:FF:FF:FF:FF:FF**, UDP **68→67**; o switch **aprende** o MAC do notebook e **inunda** |
| **2** ARP (A11) | 5 e 6 | O destino é remoto (AND com a máscara dá outra rede), então o notebook pergunta o **MAC do gateway** | request em **broadcast**, reply em **unicast**; ARP não tem cabeçalho IP; o ARP é do **gateway**, nunca do servidor |
| **3** DNS (A3) | 7 e 8 | O notebook pergunta ao resolvedor do ISP o IP do site; é a **primeira mensagem que sai de casa** | o **NAT** troca a origem para o IP público; os roteadores fazem **LPM, TTL − 1 e MAC novo**; sem cache, o resolvedor ainda consulta raiz, TLD e autoritativo (nota no diagrama) |
| **4** Conexão TCP (A5) | 9 a 11 | Handshake de 3 vias: SYN, SYN+ACK, ACK | o servidor cria um **socket novo (accept)**, identificado pela **quádrupla**; as portas aparecem como **52114→80** na ida e **80→6001** na volta (6001 é a porta que o NAT escolheu) |
| **5** HTTP (A2, A5, A6) | 12 e 13 | GET e resposta; o TCP numera, confirma e limita a janela | `cwnd` começa em **1 MSS**; a janela efetiva é **min(cwnd, rwnd)**; a nota no fim da faixa resume ACKs, retransmissão e congestionamento |
| **6** Encerrar (A5) | 14 a 16 | FIN, ACK+FIN, ACK | o notebook fica em **TIME_WAIT**; a entrada do NAT expira depois |

### O que muda e o que não muda ao longo das setas

| Campo | Muda? | Onde ver no diagrama |
|---|---|---|
| **IP origem/destino** | só no **NAT** (192.168.1.101 → 177.10.20.30) | etiquetas "NAT" e "NAT reverso" no roteador de casa |
| **MAC origem/destino** | **a cada salto** | o cartão mostra o MAC só do primeiro salto (**N→RL**); depois aparece "Eth muda a cada salto" |
| **TTL** | −1 **a cada roteador** | etiqueta "LPM · TTL−1" nos roteadores |
| **Portas e seq/ACK** | não | só os hosts leem; o NAT só troca a porta de origem |

**Variações desenhadas no fim da figura** (o que muda em cada uma):

| Faixa | Caso | O que muda em relação ao caminho principal |
|---|---|---|
| **V1** | IPv6 | **RS/RA** (SLAAC) no lugar do DHCP; **NS/NA** (NDP) no lugar do ARP; **sem NAT**; TTL vira *hop limit* |
| **V2** | Mesma LAN | ARP do **próprio destino**, sem roteador, sem NAT, TTL não muda |
| **V3** | Fragmentação | 4000 B com MTU 1500 = 3 fragmentos (offsets 0, 185, 370); só o destino remonta; ICMP tipo 3 código 4 |
| **V4** | VPN | **dois cabeçalhos IP** (externo + interno cifrado, ESP); IKE negocia as chaves; TUN × TAP |
| **V5** | VLAN | **tag 802.1Q** no trunk; broadcast restrito à VLAN; entre VLANs só por roteador; STP |
| **V6** | ICMP | traceroute com TTL crescente (tipo 11) e porta fechada (tipo 3 código 3); ping (tipos 8 e 0) |
| **V7** | Acesso ao meio | CSMA/CA: backoff, RTS/CTS, ACK de enlace; CSMA/CD só em Ethernet half-duplex |

O texto de estudo de cada variação está em [Explicacao_Fluxo_Ponta_a_Ponta.md](Explicacao_Fluxo_Ponta_a_Ponta.md), seção 15.

**Detalhes que a figura simplifica** (para não poluir):
- Os **vários roteadores** do meio aparecem como **uma coluna só**, com a etiqueta "n saltos".
- Cada salto também faz **ARP** do próximo salto; só o ARP do notebook foi desenhado.
- Os **dados e ACKs** que seguem depois da mensagem 13 aparecem resumidos na nota cinza da faixa 5.
- Os **cabeçalhos** nos cartões são os que saem do emissor. Depois do NAT, a origem passa a ser 177.10.20.30 e a porta 6001.
- IPs e MACs são **inventados** (os mesmos do cenário da seção 0).

---

## Figura 2: quais camadas cada equipamento tem

![Camadas por equipamento](imagens/camadas_por_equipamento.png)

Arquivos: [SVG](imagens/camadas_por_equipamento.svg) · [draw.io](imagens/camadas_por_equipamento.drawio)

Esta figura responde "**onde fica cada coisa**?". Cada coluna é um equipamento e cada linha é uma camada.

- **Notebook e servidor** têm as **5 camadas**. São os únicos que rodam **aplicação** (HTTP, DNS, DHCP) e **transporte** (TCP, UDP). O TCP, com seus números de sequência, janelas e timers, só existe neles.
- O **switch** só vai até o **enlace**. A caixa tracejada diz que ele **não lê IP nem portas**: olha apenas o quadro (MAC) e mantém a tabela **MAC → porta**.
- O **roteador** vai até a **rede**. Na linha de rede ele se divide em dois:
  - **Dados** (verde-água): LPM, TTL e filas, **a cada pacote**;
  - **Controle** (roxo): OSPF, RIP e BGP, que decidem **as rotas**.
- O roteador também tem a camada de **transporte** desenhada porque o **NAT** lê e troca **portas**, o que viola a separação de camadas (A8). Os serviços DHCP e BGP rodam como aplicações no roteador.
- No **enlace**, o roteador cria **um quadro novo a cada salto** (o MAC muda); no servidor, a NIC só confere o MAC e o CRC.

**Regra para a prova:** hosts vão até a camada 5, roteador até a 3, switch até a 2.

---

## Figura 3: o roteador por dentro (plano de controle × plano de dados)

![Roteador por dentro](imagens/roteador_planos.png)

Arquivos: [SVG](imagens/roteador_planos.svg) · [draw.io](imagens/roteador_planos.drawio)

Esta figura abre a coluna do roteador e mostra **o que roda em cada plano**, agora com as **portas por dentro**, os três tipos de **malha de comutação**, a **fila de saída com escalonador e descarte**, a alternativa **SDN** e os **caminhos de exceção** (pacote para o próprio roteador, TTL = 0, sem rota ou DF=1 com pacote maior que a MTU).

**Plano de controle** (em cima, software, escala de **segundos**):
1. Os **protocolos** (OSPF, RIP, BGP) trocam mensagens com os roteadores vizinhos.
2. Os **algoritmos** (Dijkstra para estado de enlace, Bellman-Ford para vetor de distâncias, e a seleção de rotas do BGP) calculam o melhor caminho.
3. O resultado vai primeiro para a **RIB** (todas as rotas aprendidas) e depois para a **FIB** (melhor rota por prefixo), e **uma cópia dela é instalada em cada porta de entrada**. É a seta "instala a FIB".
4. No **SDN**, um **controlador** envia as regras (OpenFlow, *flow-mod*) direto à FIB, no lugar do cálculo local.
5. A **CPU** também cuida de ARP, DHCP, ICMP e da tabela do NAT; pacotes destinados ao próprio roteador (OSPF, BGP, ICMP echo) **sobem** da porta de entrada para ela.

**Plano de dados** (embaixo, hardware, escala de **nanossegundos**), o caminho de **cada pacote**:
1. **Porta de entrada:** converte bits em quadro, confere MAC e CRC, tira o cabeçalho de enlace e faz o **LPM na FIB** para descobrir a porta de saída.
2. **Comutação:** leva o pacote da entrada até a saída (memória, barramento ou crossbar).
3. **Fila de saída:** se a saída está ocupada, o pacote espera num buffer; o **escalonador** (FIFO, prioridade, RR, WFQ) decide a ordem; se encher, há **descarte**.
4. **Porta de saída:** decrementa o **TTL**, recalcula o checksum, **fragmenta** se o pacote passa da MTU e monta o **novo quadro** com o **MAC do próximo salto** (descoberto por ARP).
5. **Exceções:** TTL = 0 gera **ICMP Time Exceeded**; sem rota (ou DF=1 e pacote maior que a MTU) gera **Destination Unreachable**. Quem gera é a CPU.

**Ligação entre as figuras:** a faixa 0 da Figura 1 é este bloco de cima; as etiquetas "LPM · TTL−1 · MAC novo" nas faixas 3 a 6 são este bloco de baixo; e a coluna "Roteador" da Figura 2 mostra as duas metades na linha de rede.

**Regra para a prova:** o **controle escreve** a tabela de repasse e o **plano de dados a lê** a cada pacote. Roteamento é a decisão do caminho (global, lenta); encaminhamento é mover um pacote (local, rápida).

---

# 1. A história em uma tela (12 passos)

| # | Passo | O que acontece | Protocolos principais | Aula |
|---|---|---|---|---|
| 1 | **Entrar na rede** | conecta ao Wi-Fi/cabo (acesso ao meio) e recebe **IP, máscara, gateway, DNS** | CSMA/CA (ou CD), **DHCP** (UDP 68→67), broadcast | A10, A8 |
| 2 | **Aplicação** | o navegador interpreta a URL, escolhe porta/protocolo | **HTTP**, URL, cookies/cache | A2 |
| 3 | **ARP do gateway** | descobre o **MAC do roteador** para sair da LAN | **ARP** (broadcast + unicast), switch aprende MACs | A11 |
| 4 | **DNS** | descobre o **IP** de `www.google.com` | **DNS** (UDP 53), iterativo/recursivo, cache/TTL | A3 |
| 5 | **Conexão TCP** | abre a conexão com o servidor | **TCP 3-way handshake**, portas, sockets | A5, A3, A4 |
| 6 | **Requisição HTTP** | envia o `GET` | HTTP sobre TCP; seq/ACK, `cwnd`/`rwnd` | A2, A5, A6 |
| 7 | **A viagem** | o pacote atravessa casa → provedor → Internet → Google | **IP**, LPM, NAT, filas, **OSPF/BGP**, quadros Ethernet | A7–A9, A11 |
| 8 | **Chegada ao servidor** | desencapsula, **demultiplexa** para o socket, o servidor processa | quádrupla TCP, HTTP | A4, A3, A2 |
| 9 | **Resposta** | volta pelo caminho inverso (NAT desfaz) | HTTP/TCP/IP | A2, A8 |
| 10 | **Confiabilidade e controle** | ACKs, retransmissões, janela de recepção e de congestionamento | TCP | A5, A6 |
| 11 | **Renderizar e buscar mais objetos** | imagens, CSS… (persistência, pipelining, cache) | HTTP/1.1, 2, 3 | A2 |
| 12 | **Encerrar** | fecha a conexão | FIN/ACK | A5 |

**Tempo até o 1º byte da página (cache vazio):** DHCP + ARP + **DNS (≥ 1 RTT até o resolvedor)** + **1 RTT** (handshake TCP) + **1 RTT** (GET → resposta) + `T_trans`.

---

# 2. A base de tudo: camadas e encapsulamento (A1)

## 2.1 A pilha da Internet (5 camadas) e suas PDUs

| Camada | PDU | Protocolos | Endereço |
|---|---|---|---|
| **Aplicação** | Mensagem | HTTP, DNS, SMTP, DHCP, FTP, SSH | — (nomes) |
| **Transporte** | **Segmento** | TCP, UDP | **Porta** |
| **Rede** | **Datagrama** | IP, ICMP, OSPF/BGP (controle) | **IP** |
| **Enlace** | **Quadro** | Ethernet, Wi-Fi 802.11 | **MAC** |
| **Física** | Bits | cabo, fibra, rádio | — |
*(Sessão e apresentação do OSI foram para a aplicação: TLS, JSON, cookies.)*

## 2.2 Encapsulamento (cada camada põe o seu cabeçalho)
```
Mensagem HTTP    :  [ GET /index.html ... ]
Segmento TCP     :  [ TCP: portas, seq, ack, rwnd ][ mensagem ]
Datagrama IP     :  [ IP: origem, destino, TTL, protocolo ][ segmento ]
Quadro Ethernet  :  [ MAC dst | MAC src | tipo ][ datagrama ][ CRC ]
Bits             :  1011 0110 ...
```
O receptor faz o inverso (desencapsula). **Roteadores só vão até a camada 3**; switches, até a 2; só os **hosts de borda** rodam TCP/UDP e as aplicações (princípio fim-a-fim: núcleo simples, borda inteligente).

## 2.3 Os quatro atrasos de cada nó (A1)
`d_nodal = d_proc + d_fila + d_trans + d_prop` — **d_trans = L/R** (não depende da distância) · **d_prop = d/s** (não depende do tamanho). **Vazão fim-a-fim = gargalo = min{R₁…Rₙ}.**

## 2.4 Dois modos de comutação
Circuitos (reserva, ocioso) × **pacotes** (multiplexação estatística, filas e perdas). A Internet usa **pacotes**.

---

# 3. Passo 1 — Entrar na rede: acesso ao meio e DHCP

## 3.1 Antes de qualquer pacote: o enlace (A10)
O notebook precisa **transmitir** no meio compartilhado (Wi-Fi) ou ligar-se a uma porta de switch.
- **Meio compartilhado → colisão:** dois nós transmitindo juntos destroem os dados. O protocolo MAC decide **quando** transmitir.
- **Wi-Fi (CSMA/CA):** espera o canal livre por **DIFS**; se ocupado, **backoff** (decrementa só com canal livre); o receptor responde **ACK após SIFS** (obrigatório); **RTS/CTS** opcional contra o **terminal escondido**.
- **Ethernet com fio (CSMA/CD):** ouve → transmite ouvindo → colisão: **aborta + jam de 48 bits** → **backoff exponencial** (K ∈ {0..2ⁿ⁻¹} × 512 tempos de bit). Hoje, com **switch full-duplex**, praticamente não há colisão.
- **Regra de prova:** cabo → CD · sem fio → CA.

## 3.2 DHCP — "quem sou eu e para onde vou?" (A8)
O notebook **não tem IP** e **não conhece o servidor** ⇒ **broadcast**.

| Msg | Ethernet | IP | UDP | Conteúdo |
|---|---|---|---|---|
| **Discover** | `N` → **FF:FF:FF:FF:FF:FF** | **0.0.0.0 → 255.255.255.255** | **68 → 67** | "há servidor DHCP?" |
| **Offer** | `RL` → broadcast | 192.168.1.1 → 255.255.255.255 | 67 → 68 | "tenho o IP 192.168.1.101" |
| **Request** | `N` → broadcast | 0.0.0.0 → 255.255.255.255 | 68 → 67 | "aceito" (Opção 55: pede máscara, roteador, DNS) |
| **ACK** | `RL` → broadcast | 192.168.1.1 → 255.255.255.255 | 67 → 68 | **IP 192.168.1.101, máscara 255.255.255.0, gateway 192.168.1.1, DNS 177.10.0.53** |
- **DHCP é protocolo de aplicação** (sobre UDP, IP e Ethernet). O servidor, em casa, é um **serviço do roteador Wi-Fi**.
- **O switch** inunda o broadcast e **aprende** `MAC N → porta` (self-learning).
- **A máscara** (/24) é essencial: sem ela o host não distingue destino local de remoto.
- **Endereços privados** (`192.168/16`, `10/8`, `172.16/12`) **não são roteáveis** na Internet ⇒ será preciso **NAT** (passo 7).
- O mesmo roteador é **cliente DHCP na WAN** e recebe **um IP público** (177.10.20.30) do provedor.

---

# 4. Passo 2 — Camada de aplicação: a URL e o HTTP (A2)

- O navegador (**processo cliente**) divide a URL: `esquema://host/caminho`. Porta padrão: HTTP **80**, HTTPS **443**.
- Consulta **cache** (GET condicional com `If-Modified-Since`) e **cookies** do site (anexa `Cookie: id`).
- O **HTTP** é um protocolo **stateless** de requisição/resposta, **sobre TCP**. Escolhe-se TCP porque páginas não toleram perda de bytes (UDP serve a DNS, VoIP, streaming, jogos).
- Para falar com o servidor falta o **IP** ⇒ DNS. Mas antes disso o notebook precisa **sair da LAN** ⇒ ARP (passo 3).

---

# 5. Passo 3 — ARP: o MAC do gateway (A11)

O IP de destino (DNS 177.10.0.53) **não está na sua /24** ⇒ o notebook faz **AND com a máscara**, vê que é **remoto** e usa o **gateway** (192.168.1.1). Para montar o quadro precisa do **MAC do gateway**.

| Msg | Ethernet | Conteúdo ARP |
|---|---|---|
| **ARP Request** | `N` → **FF:FF:FF:FF:FF:FF** | "quem tem 192.168.1.1? responda a 192.168.1.101 (MAC `N`)" |
| **ARP Reply** | `RL` → `N` (**unicast**) | "192.168.1.1 está em `RL`" |
- **Por que request em broadcast?** o solicitante não conhece o MAC do alvo. **Por que reply em unicast?** o respondente já conhece o MAC do solicitante.
- ARP vai **direto no quadro Ethernet, sem cabeçalho IP**. Entrada na **tabela ARP** com **TTL ≈ 20 min**.
- Quem recebe o request também **aprende** o par (IP, MAC) do solicitante. O switch aprende as portas.
- **Fora da sub-rede, o host nunca faz ARP do destino final**, só do **gateway**.
- IPv6: **NDP** (ICMPv6, multicast solicited-node), sem broadcast.

---

# 6. Passo 4 — DNS: o IP de `www.google.com` (A3)

## 6.1 A consulta (UDP/53)

| Camada | Cabeçalho |
|---|---|
| Aplicação | DNS: **ID (16 bits)**, flags (QR, RD…), pergunta `www.google.com` tipo **A** |
| Transporte | **UDP**: porta efêmera → **53** (sem handshake; transação de 1 pergunta + 1 resposta) |
| Rede | IP: **192.168.1.101 → 177.10.0.53** (DNS do provedor; **NAT** altera a origem na saída) |
| Enlace | Ethernet: **`N` → `RL`** (MAC do **gateway**, não do DNS) |

## 6.2 Quem responde e como (hierarquia)
- O host faz **consulta recursiva** ao **DNS local** (do provedor), que, sem a resposta em cache, faz **consultas iterativas**: **raiz** (indica o TLD `.com`) → **TLD** (indica o autoritativo) → **autoritativo** (dá o IP). O DNS local devolve o IP e **guarda em cache** pelo **TTL**.
- **8 mensagens** com cache vazio; **2** se o nome já está em cache.
- **Registros:** **A** (nome→IPv4), **AAAA** (IPv6), **NS**, **CNAME**, **MX**, **TXT**.
- **Por que UDP:** curto, sem handshake, 1 RTT. A confiabilidade é do cliente (**timeout e reenvio**; o **ID** casa a resposta).
- **Resultado:** `64.233.169.105`. (Em dual stack: **AAAA** ⇒ IPv6; só **A** ⇒ IPv4.)

---

# 7. Passo 5 — Transporte: a conexão TCP (A3, A4, A5)

## 7.1 Portas e sockets
- O navegador cria um **socket TCP** (`SOCK_STREAM`) e chama `connect(64.233.169.105, 80)`; o SO atribui uma **porta efêmera** de origem (ex.: **52114**).
- **Identificador da conexão = quádrupla** `(IP origem, porta origem, IP destino, porta destino)`.
- No servidor existe um **socket de boas-vindas** (porta 80, `listen`); a cada cliente o `accept()` cria um **socket de conexão** dedicado (n clientes ⇒ n+1 sockets, **todos na mesma porta 80**, diferenciados pela quádrupla).
- O **servidor precisa estar rodando antes** (senão o SYN falha).

## 7.2 Handshake de 3 vias (1 RTT)
```
Notebook (52114)                                         Servidor (80)
   |── SYN, seq = x ───────────────────────────────────►|   (socket de boas-vindas)
   |◄─ SYN+ACK, seq = y, ack = x+1 ─────────────────────|
   |── ACK, ack = y+1 ──────────────────────────────────►|   (accept → socket de conexão)
```
- **x e y** = números de sequência iniciais (aleatórios). O handshake de 2 vias falharia (conexões **meio-abertas** por pedidos atrasados).
- Trocam-se **MSS** (≈ 1460 B = 1500 − 40) e **rwnd** inicial.
- Estado da conexão só existe **nos dois hosts**.

---

# 8. Passo 6 — A requisição HTTP e o que o TCP faz com ela (A2, A5, A6)

## 8.1 A mensagem
```
GET /index.html HTTP/1.1\r\n   ← linha de requisição (método, URL, versão)
Host: www.google.com\r\n       ← cabeçalhos (nome: valor)
Cookie: 1678\r\n
\r\n                            ← linha em branco = fim dos cabeçalhos
```
## 8.2 O TCP trata esses bytes
1. **Numera os bytes:** `Seq` = nº do **1º byte** do segmento; `ACK` = **próximo byte esperado** (cumulativo).
2. **Segmenta** em até **MSS** bytes (requisição curta = 1 segmento).
3. **Limita** o que está em voo por **`min(cwnd, rwnd)`**. Conexão nova: **`cwnd = 1 MSS`** (**slow start**).
4. **Liga o timer** do segmento mais antigo sem ACK: `TimeoutInterval = EstimatedRTT + 4·DevRTT`.
- **Piggybacking:** o ACK pode "pegar carona" em dados do sentido contrário; sem dados, o TCP envia **ACK puro** (atrasado até 500 ms ou imediato se há lacuna).

---

# 9. Passo 7 — A viagem: do notebook ao servidor (A7, A8, A9, A11, A10)

## 9.1 No notebook: encapsulamento completo
```
HTTP GET  →  TCP (52114→80, seq, rwnd)  →  IP (192.168.1.101 → 64.233.169.105, TTL)  →  Ethernet (N → RL)  →  bits (Wi-Fi/cabo)
```
O **IP de destino é o do servidor**, mas o quadro vai ao **MAC do gateway** (`RL`).

## 9.2 Acesso ao meio e switch (A10, A11)
- O quadro precisa **ganhar o meio** (CSMA/CA no Wi-Fi). O **CRC** protege contra erro de bit.
- Se houver switch no caminho: **aprende** `MAC origem → porta`; destino **conhecido** ⇒ só àquela porta; **desconhecido/broadcast** ⇒ **inunda** (todas as portas menos a de chegada). Switch é **store-and-forward**. Mesma sub-rede ⇒ resolve na camada 2; **VLANs** isolam domínios de broadcast (inter-VLAN exige roteador); **STP** evita loops (Ethernet não tem TTL).

## 9.3 No roteador doméstico (entrada)
**Porta de entrada** (hardware, sistema autônomo — A7):
1. **Física:** bits. 2. **Enlace:** monta o quadro, confere **CRC** e **MAC dst**, retira o cabeçalho de enlace.
3. **Rede:** lê o **IP de destino** e faz o **Longest Prefix Match** na **cópia local da tabela** (TCAM) ⇒ qual **porta de saída**.
- A **tabela local** foi preenchida pelo **plano de controle** (processador de roteamento, software).

## 9.4 NAT: a tradução na borda da casa (A8)
O IP `192.168.1.101` é **privado**. O roteador (interface WAN 177.10.20.30) faz:

| Etapa | Segmento |
|---|---|
| Saída original | `S = 192.168.1.101, 52114 → D = 64.233.169.105, 80` |
| Após o NAT | `S = 177.10.20.30, 6001 → D = 64.233.169.105, 80` |
**Tabela NAT:** `177.10.20.30, 6001 ↔ 192.168.1.101, 52114`. Dois hosts com a **mesma porta** recebem **portas externas distintas**. O NAT **lê/altera a camada 4** (violação de camadas; quebra o fim-a-fim) e **não é firewall**. Em IPv6 não é necessário (SLAAC, IP global).

## 9.5 Comutação, filas e saída (A7)
- O **elemento de comutação** (memória, barramento ou **crossbar**) leva o pacote à **porta de saída**.
- Se a saída está ocupada: **fila (buffer)**; **escalonamento** (FIFO, prioridade, RR, WFQ); **cheia ⇒ descarte** (tail drop; AQM/RED avisam o TCP antes). **Bufferbloat** = fila grande demais (latência).
- A porta de saída monta o **novo quadro** para o **próximo salto** e transmite.

## 9.6 Salto a salto: o que muda e o que não muda
```
 Notebook ─► Roteador casa ─► R1 (ISP) ─► R2 ─► ... ─► R-borda Google ─► Servidor
```

| Campo | Muda a cada salto? | Observação |
|---|---|---|
| **IP origem/destino** | **Não** | exceto no **NAT** (na borda da casa: 192.168.1.101 → 177.10.20.30) |
| **MAC origem/destino** | **Sim** | MAC origem = **interface de saída** do roteador; MAC destino = **próximo salto** (obtido por **ARP**) |
| **TTL** | **Sim (−1)** | a 0, o roteador descarta e envia **ICMP tipo 11** (base do traceroute) |
| **Checksum IP** | **Sim** | recalculado (o TTL mudou) |
| **Portas e seq/ACK TCP** | Não | só os hosts leem |
- **Decisão local × remota em cada nó:** AND do destino com a máscara da interface; igual ⇒ entrega direta; diferente ⇒ próximo roteador.
- **Fragmentação:** se o datagrama > **MTU** (1500 B), é fragmentado (ID igual, MF, offset em blocos de 8 B) e **remontado só no destino** (em IPv6 os roteadores não fragmentam).
- **ICMP:** destino inalcançável (tipo 3), TTL expirado (11), ping (0/8).

## 9.7 O que "pavimenta" a viagem: o plano de controle (A9)
- **Forwarding** (local, hardware) × **Routing** (global, software). Cada roteador tem uma tabela de repasse; **quem a preenche** é o roteamento.
- **Dentro de um AS (intra-AS):** **OSPF** (estado de enlace: LSAs por inundação + **Dijkstra**, áreas/ABR) ou **RIP** (vetor de distâncias, saltos). Objetivo: **desempenho**.
- **Entre ASes (inter-AS):** **BGP** (vetor de caminho): rota = **prefixo + AS-PATH + NEXT-HOP**; **eBGP/iBGP**; seleção por **Local Preference → menor AS-PATH → hot potato**; políticas (import/export, "BGP é pão-duro"). Objetivo: **política e economia**.
- **Por que dois tipos:** política, escala e desempenho. **Hierarquia (AS)** resolve **escala** e **autonomia**.
- **LS × DV:** global × local; Dijkstra × Bellman-Ford; mapa da cidade × placas na esquina; DV sofre de **contagem ao infinito**.
- **SDN (alternativa):** controlador remoto com visão global instala as regras via agentes de controle (A7/A9).
- **Hierarquia de endereços:** ICANN → LACNIC → NIC.br → ISPs/RNP → organizações; **agregação de rotas** (um prefixo para milhares de redes) + LPM (rota mais específica vence).

## 9.8 Atravessando a Internet
Casa → **AS do provedor** → (peering/IXP, **Tier-1**) → **AS do Google**. Em cada AS usa-se o **IGP**; nas fronteiras, **BGP**. O pacote é só um **datagrama IP** que cada roteador encaminha sem saber de TCP ou HTTP.

---

# 10. Passo 8 — Chegada ao servidor (A4, A3, A2)

**De baixo para cima:**
1. **Último roteador:** o IP de destino (64.233.169.105) está na sua **sub-rede** ⇒ faz **ARP** do servidor (se preciso) e entrega o quadro com **MAC dst = `S`**.
2. **NIC do servidor:** confere **MAC** e **CRC**, retira o cabeçalho.
3. **Rede:** confere **IP destino**; campo **Protocolo = 6** ⇒ TCP.
4. **Transporte (TCP):** confere checksum e faz **demultiplexação pela quádrupla** `(177.10.20.30, 6001, 64.233.169.105, 80)` ⇒ **socket de conexão** certo (um por cliente; porta **80** para todos). Confere **Seq**, entrega os bytes ao buffer e gera o **ACK**.
5. **Aplicação:** o processo HTTP lê, faz o *parser* (método, URL, cabeçalhos, cookie), localiza o objeto e monta a resposta.
> No **UDP** o demux usaria só **(IP destino, porta destino)**: vários clientes caem no **mesmo socket**; o app lê a origem em `recvfrom()`.

---

# 11. Passo 9 — A resposta volta

```
HTTP/1.1 200 OK\r\n  Content-Type: text/html\r\n  Content-Length: 2652\r\n  Set-Cookie: 1678\r\n  \r\n  [HTML]
```
- **Endereços invertidos:** portas `80 → 6001`, IP `64.233.169.105 → 177.10.20.30`; **MACs trocados a cada salto**.
- Chega ao roteador de casa: **NAT consulta a tabela pela porta 6001** e reescreve o destino para **192.168.1.101:52114**; o roteador (já conhece `N` pelo ARP) entrega o quadro (`RL → N`).
- O notebook: Ethernet → IP → TCP (reordena pelo Seq) → aplicação. O navegador guarda o **cookie** e o objeto em **cache**.

---

# 12. Passo 10 — Confiabilidade, fluxo e congestionamento (A4, A5, A6)

## 12.1 O que o TCP faz por baixo (a rede só faz "melhor esforço")
- **ACK cumulativo** (próximo byte esperado); **um timer** (segmento mais antigo); retransmissão por **timeout** (RTO adaptativo, **dobra** em timeouts repetidos) ou por **3 ACKs duplicados** (**fast retransmit**).
- **Cenários:** dado perdido; ACK perdido (o seguinte **cobre**); timeout prematuro (duplicata descartada pelo Seq); fora de ordem (ACK duplicado); corrompido (checksum ⇒ descartado = perda).
- **Rdt (base teórica):** bit alternante (seq 0/1 + timer), **GBN** (ACK cumulativo, janela inteira) e **SR** (ACK individual, buffer, só o perdido); TCP é um **híbrido**.

## 12.2 Controle de fluxo (protege o receptor)
`rwnd = RcvBuffer − dados no buffer`, anunciado em **todo segmento**; remetente mantém `LastByteSent − LastByteAcked ≤ rwnd`; `rwnd = 0` ⇒ para e **sonda com 1 byte**.

## 12.3 Controle de congestionamento (protege a rede)
- Variáveis **`cwnd`** e **`ssthresh`**; janela efetiva **`min(cwnd, rwnd)`**; taxa ≈ `cwnd/RTT`.
- **Slow start:** `cwnd` = 1 MSS, +1 MSS por ACK ⇒ **dobra a cada RTT** até `ssthresh`. **Congestion avoidance:** +1 MSS por RTT.
- **3 ACKs duplicados:** `ssthresh = cwnd/2`, `cwnd = ssthresh` (Reno). **Timeout:** `ssthresh = cwnd/2`, **`cwnd = 1`**, volta ao slow start.
- **AIMD** (dente de serra) leva conexões a dividir o gargalo de forma justa. **Vazão ≈ 0,75·W/RTT**; Mathis `1,22·MSS/(RTT·√L)`.
- **Ligação com a camada de rede:** a **fila cheia e o descarte no roteador** (A7) são o **sinal** que o TCP usa para reduzir `cwnd`.
- **Persistência:** conexão persistente evita **handshake e slow start** a cada objeto.

---

# 13. Passo 11 — Renderizar e buscar mais objetos (A2)

O HTML referencia imagens, CSS, JS. Custo em RTTs para HTML + 10 objetos (T_trans desprezível):

| Modo | RTTs |
|---|---|
| HTTP/1.0 não persistente (1 objeto por conexão) | **22** |
| HTTP/1.1 persistente **sem** pipelining | **12** |
| HTTP/1.1 persistente **com** pipelining | **3** |
| HTTP/2 (multiplexação) / HTTP/3 (QUIC sobre UDP) | ≈ 3 (HTTP/3 sem HoL; 0-RTT em reconexão) |
- **HoL blocking:** uma resposta atrasada trava as seguintes (pipelining; no HTTP/2, o TCP; resolvido no HTTP/3/QUIC).
- **Cache/proxy:** *hit* responde local; **GET condicional** (`If-Modified-Since` → `304`). **Cookies** mantêm estado sobre HTTP stateless.

---

# 14. Passo 12 — Encerrar

Cada lado envia **FIN** e recebe **ACK** (4 vias; o ACK e o FIN do 2º lado podem vir juntos). Quem fecha por último fica em **TIME_WAIT (2·MSL)**. No servidor o **socket de conexão é liberado**; o **de boas-vindas segue** esperando. Em conexão persistente, mantém-se aberta até `Connection: close` ou *timeout*. A entrada da **tabela NAT** expira depois *(além dos slides)*.

---

# 15. Variantes do mesmo caminho

| Situação | O que muda |
|---|---|
| **Destino na mesma LAN** (ex.: impressora) | **sem roteador**: AND ⇒ mesma rede ⇒ **ARP do destino**; quadro direto (MAC dst = destino); o **switch** resolve (A7 s.31). |
| **Aplicação sobre UDP** (DNS, VoIP, jogos) | sem handshake, sem seq/ACK/fluxo/congestionamento; 8 B de cabeçalho; confiabilidade (se houver) na aplicação; **1 socket** no servidor. |
| **E-mail** (A3) | **SMTP (push, TCP 25)** servidor→servidor (descoberto por **MX** → A no DNS); envelope × mensagem, **MIME**; leitura por **POP3/IMAP/webmail**; **SPF/DKIM/DMARC** (TXT no DNS) contra spoofing. |
| **P2P / BitTorrent** (A3) | pares são cliente **e** servidor; **tracker**, chunks, **rarest first**, **tit-for-tat**; `D_p2p` estabiliza, `D_cs` cresce com N. NAT atrapalha (travessia). |
| **IPv6** (A8) | 128 bits, cabeçalho fixo de 40 B, **sem checksum/fragmentação nos roteadores**; **SLAAC** (RS/RA, /64, EUI-64), link-local, **multicast** no lugar de broadcast, **NDP** no lugar do ARP, **sem NAT**; transição por **dual stack** e **túnel**. |
| **VLAN / trunk / STP** (A11) | switch fatiado em redes lógicas (802.1Q, 4 B, 12 bits); inter-VLAN exige roteador; STP bloqueia ciclos. |
| **VPN** (A11) | **IP-sobre-IP**: o pacote privado é **criptografado** e recebe um **novo IP público** entre gateways (ESP/AH); TUN (L3) × TAP (L2). |
| **HTTPS** | TLS na aplicação sobre TCP/443 (handshake extra); no HTTP/3, TLS 1.3 embutido no QUIC. |

---

# 16. Quem escreve e quem lê cada cabeçalho

| Cabeçalho | Quem **escreve** | Quem **lê** | Roteadores leem? | Muda no caminho? |
|---|---|---|---|---|
| **HTTP/DNS/DHCP** (aplicação) | processo de origem | processo de destino | não | não |
| **TCP/UDP** (portas, seq, ack, rwnd, checksum) | transporte de origem | transporte de destino | **não** (só o NAT mexe nas portas) | não (NAT altera) |
| **IP** (origem, destino, TTL, protocolo, checksum) | rede de origem | **cada roteador** + destino | **sim** | só TTL e checksum (e IP no NAT) |
| **Ethernet/Wi-Fi** (MAC, tipo, CRC) | enlace de **cada salto** | enlace do **salto seguinte** | só no enlace local | **sim, a cada salto** |

**Quem decide o quê:** a **aplicação/DNS** decide *quem* (nome → IP); o **TCP** decide *confiabilidade, ritmo e janelas*; o **IP/roteadores** decidem *por onde* (LPM nas tabelas feitas por OSPF/BGP); o **enlace** decide *quando e como* usar o meio (CSMA, switch/MAC).

---

# 17. Linha do tempo completa (todas as mensagens, em ordem)

| # | Mensagem | De → Para | Camadas relevantes |
|---|---|---|---|
| 1 | DHCP Discover (broadcast) | notebook → todos | UDP 68→67, IP 0.0.0.0→255.255.255.255, Eth FF:… |
| 2 | DHCP Offer | roteador → notebook | UDP 67→68 |
| 3 | DHCP Request (broadcast) | notebook → todos | UDP 68→67 |
| 4 | DHCP ACK (IP, máscara, gateway, DNS) | roteador → notebook | UDP 67→68 |
| 5 | ARP Request (broadcast) "quem é 192.168.1.1?" | notebook → todos | Ethernet |
| 6 | ARP Reply (unicast) | roteador → notebook | Ethernet |
| 7 | DNS query `www.google.com` (A) | notebook → (NAT) → DNS ISP | UDP → 53 |
| 7a | (se cache vazio) consultas iterativas raiz → TLD → autoritativo | DNS ISP ↔ servidores DNS | UDP 53 |
| 8 | DNS response (64.233.169.105) | DNS ISP → notebook | UDP 53 →porta |
| 9 | TCP **SYN** | notebook → (NAT) → servidor | TCP → 80 |
| 10 | TCP **SYN+ACK** | servidor → (NAT) → notebook | |
| 11 | TCP **ACK** (+ HTTP GET) | notebook → servidor | seq/ack, `cwnd = 1` |
| 12 | **ACK** do GET / HTTP 200 + dados | servidor → notebook | `rwnd`, ACKs, slow start |
| 13 | ACKs e segmentos de dados (retransmissões se houver perda) | ambos | TCP |
| 14 | GETs de objetos (persistente/pipelining) | notebook → servidor | HTTP/1.1 |
| 15 | **FIN / ACK / FIN / ACK** | ambos | TCP |
**Em cada salto físico** de cada mensagem: quadro novo (CRC, MACs trocados), **switch** (aprende/inunda), **roteador** (LPM, TTL−1, filas), **acesso ao meio** (CSMA).

---

# 18. Mapa: qual aula explica cada etapa

| Etapa | Aula(s) |
|---|---|
| Camadas, encapsulamento, atrasos, ISPs, vazão | **A1** |
| URL, HTTP, cookies, cache, versões, sockets (conceito) | **A2** |
| DNS, e-mail (SMTP/POP/IMAP, SPF/DKIM), P2P/BitTorrent, programação com sockets | **A3** |
| Multiplexação, UDP, checksum, rdt, bit alternante, GBN, SR | **A4** |
| TCP: segmento, seq/ACK, RTT, fluxo, handshake, fechamento | **A5** |
| Congestionamento: AIMD, SS, CA, Reno, justiça, QUIC | **A6** |
| Plano de dados, roteador por dentro, LPM, filas, IPv4, fragmentação, sub-redes, CIDR | **A7** |
| DHCP, endereços privados, NAT, IPv6, transição | **A8** |
| Plano de controle: Dijkstra, LS × DV, AS, OSPF, BGP, ICMP, SDN | **A9** |
| Enlace: serviços, MAC (ALOHA, CSMA, CD, CA, RTS/CTS), revezamento | **A10** |
| MAC, ARP, Ethernet, hub/switch, VLAN, STP, VPN, TUN/TAP | **A11** |

---

# 19. Fórmulas e regras que atravessam tudo

```
Rede = IP AND máscara      hosts = 2^(32−x) − 2      LPM: vence o prefixo mais longo
ACK = Seq + len (em ordem) próximo seq = Seq + len   rwnd = RcvBuffer − dados      janela = min(cwnd, rwnd)
Timeout = EstRTT + 4·DevRTT   EstRTT' = 0,875·EstRTT + 0,125·Sample
d_nodal = proc + fila + trans(L/R) + prop(d/s)       U_stop-and-wait = (L/R)/(RTT + L/R)
Tempo HTTP (1 obj, não persistente) = 2·RTT + T_trans       22 / 12 / 3 RTTs (HTML + 10 objs)
Backoff: após n colisões K ∈ {0..2ⁿ−1} × 512 tempos de bit     ALOHA 1/e, ALOHA puro 1/(2e)
Dijkstra: D(v)=min(D(v), D(w)+c(w,v))       DV: D_x(y)=min_v{c(x,v)+D_v(y)}
Regra de ouro: IP não muda, MAC muda a cada salto    Portas: HTTP 80 · HTTPS 443 · DNS 53 · DHCP 67/68 · SMTP 25
```

---

# 20. Perguntas para testar se você entendeu o caminho

1. Por que o notebook faz **ARP do gateway** e não do servidor do Google? (destino remoto: AND ⇒ gateway; MAC muda por salto, IP não.)
2. O que o **DHCP** entrega e por que usa **broadcast**? Que protocolos/camadas ele atravessa?
3. Em que ordem aparecem **DHCP → ARP → DNS → TCP → HTTP**, e por quê?
4. Por que **DNS usa UDP** e **HTTP usa TCP**? Quantos RTTs custa cada um?
5. O que o **NAT** muda no pacote de saída e de entrada? Onde fica a tabela?
6. O que um **roteador** faz com um datagrama (porta de entrada → LPM → comutação → fila → saída)? O que muda no pacote?
7. Quem preenche a **tabela de repasse** e com quais algoritmos (OSPF × BGP)? Por que dois tipos?
8. Como o servidor **demultiplexa** o segmento? Qual a diferença para o UDP?
9. O que acontece se um segmento se **perde** (timeout × 3 dups)? Como `cwnd`, `ssthresh` e `rwnd` reagem?
10. Em que ponto da viagem o **switch** aprende MACs e o que faz com broadcast?
11. O que muda para **IPv6**, **VPN** e **e-mail**?
