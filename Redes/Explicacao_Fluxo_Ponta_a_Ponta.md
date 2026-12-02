# Explicação da figura `fluxo_ponta_a_ponta.svg`

> Este arquivo explica, **mensagem por mensagem**, a figura [imagens/fluxo_ponta_a_ponta.svg](imagens/fluxo_ponta_a_ponta.svg) (versões: [PNG](imagens/fluxo_ponta_a_ponta.png) · [editável no draw.io](imagens/fluxo_ponta_a_ponta.drawio)). Abra a figura ao lado e acompanhe: os números das seções abaixo são os **números das setas**.
> A história em texto corrido está em [Resumo_Ponta_a_Ponta.md](Resumo_Ponta_a_Ponta.md); aqui o foco é **ler a figura**.

![Fluxo ponta a ponta](imagens/fluxo_ponta_a_ponta.png)

---

# 1. O cenário

O notebook acabou de se conectar ao Wi-Fi de casa e o usuário digitou `http://www.google.com`. Os endereços são **inventados**:

| Sigla na figura | O que é | Endereço |
|---|---|---|
| **N** | MAC do notebook | IP `192.168.1.101` (privado, vem do DHCP) |
| **RL** | MAC da interface **LAN** do roteador de casa | IP `192.168.1.1` (o gateway) |
| (WAN) | interface **WAN** do roteador de casa | IP público `177.10.20.30` |
| DNS do ISP | resolvedor recursivo | `177.10.0.53` |
| Servidor web | servidor do Google | `64.233.169.105`, porta 80 |

No começo o notebook **não tem IP**, **não sabe o MAC do gateway** e **não sabe o IP do site**. A figura mostra como ele descobre cada coisa, na ordem.

---

# 2. Como ler a figura (o "manual" dela)

## 2.1 A estrutura

| Elemento | Significado |
|---|---|
| **Colunas** (de cima para baixo, linhas pontilhadas) | cada coluna é **um equipamento**; o texto sob o nome diz **até que camada** ele chega |
| **Faixas horizontais** (numeradas de 0 a 6) | as **fases**, na ordem em que acontecem; o tempo corre **para baixo** |
| **Seta** | **uma mensagem**, numerada de 1 a 16, indo do emissor ao receptor |
| **Cartão sobre a seta** | os **cabeçalhos da mensagem**, um chip por camada |
| **Etiquetas sob a seta** | **o que cada equipamento faz** com a mensagem |
| **Notas cinza grandes** | explicações que valem para mais de uma mensagem |

## 2.2 O significado das cores

**Chips do cartão (camada do cabeçalho):**

| Cor | Camada | Exemplos nos cartões |
|---|---|---|
| Laranja | **Aplicação** | `DHCP Discover`, `DNS query A www.google.com`, `GET /index.html` |
| Vermelho | **Transporte** | `UDP 68→67`, `TCP 52114→80 · SYN · seq=x` |
| Azul | **Rede (IP)** | `IP 192.168.1.101→64.233.169.105` |
| Verde | **Enlace (MAC)** | `Eth N→RL`, `ARP: quem tem 192.168.1.1?` |

**Etiquetas (quem faz o quê):**

| Cor | Quem | Exemplos |
|---|---|---|
| Cinza | **switch** (camada 2) | `aprende N · inunda`, `encaminha por MAC` |
| Verde-água | **plano de dados** do roteador | `NAT`, `LPM · TTL−1 · MAC novo` |
| Roxo | **plano de controle** | a faixa 0 (OSPF, RIP, BGP) |
| Branca | **host** (notebook, DNS, servidor) | `connect()`, `accept()`, `cwnd = 1 MSS` |

## 2.3 A ordem dos chips dentro do cartão

Dentro de cada cartão os chips seguem a **ordem de encapsulamento**, de **dentro para fora**: aplicação → transporte → rede → enlace. É o mesmo da pilha da Internet: a mensagem é **embrulhada** pelo TCP/UDP, depois pelo IP e por fim pelo quadro Ethernet:

```
[ Eth: MAC dst | MAC src ][ IP: origem → destino ][ UDP/TCP: portas ][ DHCP / DNS / HTTP ]
```

## 2.4 O que a figura simplifica (de propósito)

- Os **vários roteadores** do meio (ISP, Internet, Google) aparecem como **uma coluna**, com a etiqueta "n saltos".
- O cartão mostra o **MAC do primeiro salto** (`N→RL`). Nos saltos seguintes o MAC muda, e o cartão diz "Eth muda a cada salto".
- Os cabeçalhos são os **que saem do emissor**; o NAT e os roteadores os alteram, e isso aparece nas etiquetas.
- Só o ARP do notebook está desenhado; cada roteador faz ARP do seu próximo salto.

---

# 3. As colunas (os equipamentos)

| Coluna | Camadas | O que faz na figura |
|---|---|---|
| **Notebook** | 1 a 5 | origina as mensagens, roda DHCP, DNS, HTTP, TCP; decide local × remoto pela máscara |
| **Switch / AP** | 1 e 2 | só olha o **quadro** (MAC): aprende `MAC → porta`, inunda broadcast, encaminha unicast |
| **Roteador de casa** | 1 a 3 + NAT + DHCP | é o **gateway**; **servidor DHCP**; faz **NAT**; consulta a FIB; é o **primeiro** roteador do caminho |
| **Roteadores** | 1 a 3 | ISP, Internet e Google: cada um faz **LPM, TTL − 1 e MAC novo** |
| **DNS do ISP** | 1 a 5 | resolvedor: responde de cache ou consulta raiz → TLD → autoritativo |
| **Servidor web** | 1 a 5 | `accept()` cria o socket; demultiplexa pela quádrupla; responde |

O **switch** aparece como coluna, mas não tem IP nem portas no cartão: ele só **repassa** o que vem do notebook ao roteador.

---

# 4. Faixa 0: o plano de controle (antes de tudo)

**O que mostra:** um cartão **roxo** na coluna dos roteadores: *"Roteadores trocam rotas e preenchem a FIB de cada um"*, com três chips:

| Chip | Significado |
|---|---|
| `OSPF · RIP: dentro do AS` | protocolos **intra-AS** (A9); OSPF é de estado de enlace, RIP é de vetor de distâncias |
| `BGP: TCP 179, entre ASes` | protocolo **inter-AS**; roda sobre TCP, porta 179, e decide por **política** |
| `Dijkstra / Bellman-Ford → FIB` | os algoritmos calculam o melhor caminho e o resultado vira a **tabela de repasse** |

**Por que está na figura:** ele **não é uma mensagem do notebook**. Roda **continuamente, em segundo plano**, e é **ele que torna possível** o "LPM" e o "n saltos" das etiquetas verde-água das faixas 3 a 6. Sem as tabelas montadas, os roteadores não saberiam por onde mandar nada.

**Relação com o plano de dados:** o plano de controle **escreve** a tabela de repasse, o plano de dados **lê** a tabela a cada pacote. Veja a explicação do roteador por dentro na Figura 3 do [Resumo_Ponta_a_Ponta.md](Resumo_Ponta_a_Ponta.md).

---

# 5. Faixa 1: entrar na rede (mensagens 1 a 4, DHCP)

**Problema:** o notebook não tem IP e não sabe quem é o servidor DHCP. Por isso **tudo é broadcast** (os quatro passos se chamam **DORA**: Discover, Offer, Request, ACK). O servidor DHCP é um serviço do **roteador de casa**.

**Cabeçalhos típicos (mensagem 1):**

| Camada | Valor | Por quê |
|---|---|---|
| Aplicação | DHCP Discover | "tem algum servidor DHCP aí?" |
| Transporte | **UDP 68→67** | DHCP usa UDP; **68** cliente, **67** servidor |
| Rede | **0.0.0.0 → 255.255.255.255** | o cliente **não tem IP** e o destino é o broadcast da rede |
| Enlace | **N → FF:FF:FF:FF:FF:FF** | MAC de broadcast |

| Seta | O que significa |
|---|---|
| **1 Discover** (N → RC) | o notebook primeiro precisa **ganhar o canal** (etiqueta "CSMA/CA", A10). O switch **aprende** que N está naquela porta e **inunda** o broadcast |
| **2 Offer** (RC → N) | o servidor **oferece** `192.168.1.101`. O IP de origem já é `192.168.1.1`, mas o destino segue 255.255.255.255, porque o cliente ainda não tem endereço |
| **3 Request** (N → RC) | o notebook **aceita** a oferta, também em broadcast (assim, se houvesse outros servidores DHCP, eles saberiam qual oferta foi escolhida). Pede, na Opção 55, máscara, roteador e DNS |
| **4 ACK** (RC → N) | **confirma** e entrega a configuração: **IP 192.168.1.101/24, gateway 192.168.1.1, DNS 177.10.0.53** (chip laranja) |

**O que o notebook ganha ao fim da faixa:** IP, máscara, gateway e DNS (etiqueta "agora tem IP, máscara, GW, DNS"). A **máscara** é essencial: sem ela ele não saberia distinguir destino local de remoto.

**Quem lê o quê:** o switch lê só o MAC (a etiqueta cinza); o roteador de casa **lê o UDP 67** porque o servidor DHCP está nele.

---

# 6. Faixa 2: ARP do gateway (mensagens 5 e 6)

**Problema:** o notebook quer falar com o DNS (`177.10.0.53`). Ele faz o **AND** do IP de destino com a máscara `/24`: o resultado **não é** `192.168.1.0`, então o destino é **remoto**. Para sair da rede ele precisa mandar o quadro ao **gateway**, mas **só conhece o IP** do gateway, não o **MAC**. É o que o ARP resolve (etiqueta "AND com a máscara: remoto").

| Seta | O que significa |
|---|---|
| **5 ARP Request** | broadcast: "**quem tem 192.168.1.1?** Responda para N". É **broadcast** porque o notebook não conhece o MAC do alvo. **Só há dois chips verdes:** o ARP **não tem cabeçalho IP**, vai direto dentro do quadro Ethernet |
| **6 ARP Reply** | **unicast**: "192.168.1.1 está em **RL**". É unicast porque o roteador **já sabe** o MAC de N pelo próprio request |

**Ao fim:** o notebook guarda `192.168.1.1 = RL` na **tabela ARP** (validade de cerca de 20 minutos). O roteador também aprende o par (IP, MAC) do notebook.

**Erro comum:** o notebook **nunca** faz ARP do servidor do Google nem do DNS: eles são remotos. Faz ARP **só do gateway**.

---

# 7. Faixa 3: DNS (mensagens 7 e 8)

**Problema:** o navegador só tem o **nome**; precisa do **IP**. Esta é a primeira mensagem que **sai de casa** e passa pelo NAT.

## Mensagem 7 (consulta)

| Camada | Valor | Observação |
|---|---|---|
| Aplicação | `DNS query A www.google.com` | pede o registro tipo **A** (IPv4) |
| Transporte | **UDP 50000→53** | porta de origem efêmera; **53** é a do DNS; sem handshake |
| Rede | `192.168.1.101 → 177.10.0.53` | o IP de destino é o **do DNS**, não o do gateway |
| Enlace | **N → RL** | o MAC de destino é o do **gateway** (aprendido no ARP), mesmo que o IP seja outro |

**O que cada etiqueta significa:**

| Etiqueta | Onde | O que acontece |
|---|---|---|
| `encaminha por MAC` | switch | o MAC de destino (RL) já foi aprendido, então vai só à porta do roteador |
| `NAT: origem vira 177.10.20.30` | roteador de casa | o IP privado **não pode** sair na Internet: o NAT troca a origem para o IP público e registra a tradução na **tabela NAT** |
| `LPM · TTL−1 · MAC novo` | roteadores | **consultam a FIB** (prefixo mais longo), **diminuem o TTL** e montam **um quadro novo** com o MAC do próximo salto |
| `cache? senão pergunta` | DNS do ISP | responde da **cache**; se não tiver, faz as consultas da nota abaixo |

**Nota cinza (resolução iterativa):** o notebook faz uma **consulta recursiva** ao resolvedor ("resolva para mim"). O resolvedor, sem cache, faz consultas **iterativas**: **raiz** (aponta o TLD `.com`) → **TLD** (aponta o servidor autoritativo) → **autoritativo** (dá o IP). Isso tudo é **dentro** do DNS do ISP e usa UDP 53. Com cache vazio são 8 mensagens; com cache, 2.

## Mensagem 8 (resposta)

- **DNS resp:** `A 64.233.169.105` com um **TTL** (quanto tempo pode ficar em cache).
- **UDP 53→50000:** as portas se invertem.
- **IP `177.10.0.53 → 177.10.20.30`:** o destino é o IP **público** (o NAT ainda não traduziu de volta).
- **`NAT reverso → 192.168.1.101`:** o roteador de casa **consulta a tabela NAT** pela porta de destino, devolve o destino ao IP privado e entrega ao notebook.
- **`guarda em cache pelo TTL`:** o notebook não precisa perguntar de novo durante esse tempo.

**Por que UDP?** A consulta é curta (1 pergunta + 1 resposta), então o custo do handshake do TCP não compensa. A confiabilidade fica a cargo do cliente (timeout e reenvio).

---

# 8. Faixa 4: conexão TCP (mensagens 9 a 11)

**Problema:** o HTTP exige entrega **sem perda e em ordem**, então usa **TCP**, que precisa **abrir a conexão** antes de enviar dados: handshake de **3 vias**, custo de **1 RTT**.

| Seta | O que significa |
|---|---|
| **9 SYN** | `TCP 52114→80 · SYN · seq=x`. `52114` é a **porta efêmera** escolhida pelo SO no `connect()`; `80` é a do servidor. O `x` é um número de sequência **aleatório**. Etiquetas: o NAT troca a origem para **`177.10.20.30:6001`** (**a porta também muda**); os roteadores fazem "n saltos"; no servidor, **`accept()` cria um socket novo** |
| **10 SYN+ACK** | `TCP 80→6001 · SYN+ACK · seq=y · ack=x+1`. Note que as portas na volta são **80→6001**: o servidor só conhece o endereço **traduzido**. O NAT reverso transforma `6001` em `52114` e o destino em `192.168.1.101` |
| **11 ACK** | `ack=y+1`. A conexão está **estabelecida** (etiqueta "conexão estabelecida"). Este terceiro segmento já poderia carregar dados |

**Conceitos que aparecem aqui:**
- **Quádrupla** `(IP origem, porta origem, IP destino, porta destino)`: é o que identifica a conexão no servidor. Vários clientes usam **a mesma porta 80** e o servidor os separa por ela. (n clientes ⇒ n+1 sockets, todos na porta 80.)
- **Socket de boas-vindas × socket de conexão:** o primeiro só espera (`listen`); o `accept()` cria um dedicado por cliente.

**Por que 3 vias e não 2?** Para os dois lados confirmarem os números de sequência iniciais e para evitar conexões meio-abertas causadas por pedidos antigos atrasados.

---

# 9. Faixa 5: HTTP e o que o TCP faz com ele (mensagens 12 e 13)

## Mensagem 12: o `GET`

| Camada | Valor |
|---|---|
| Aplicação | `GET /index.html HTTP/1.1 · Host · Cookie` (linha de requisição + cabeçalhos) |
| Transporte | `TCP 52114→80 · seq, ack, rwnd` (numera bytes, confirma, anuncia a janela de recepção) |
| Rede | `192.168.1.101 → 64.233.169.105` |
| Enlace | `N → RL` |

**Etiquetas:**
- **`cwnd = 1 MSS (slow start)`**: a conexão é nova, então o TCP só pode enviar **1 segmento** até receber confirmação (A6).
- **`demux pela quádrupla`**: o servidor encontra o socket certo e entrega os bytes ao processo HTTP, que lê o método, a URL e o cookie.

## Mensagem 13: a resposta

- **Aplicação:** `HTTP 200 OK · HTML · Set-Cookie` (o navegador guarda o cookie e o objeto em cache).
- **Transporte:** **`TCP 80→6001 · janela min(cwnd, rwnd)`**: o servidor nunca pode ter em voo mais do que o **menor** entre a janela de **congestionamento** (protege a rede) e a de **recepção** (protege o receptor).
- A resposta pode vir em **vários segmentos**; o `ACK` do GET viaja junto da resposta (*piggybacking*).

## A nota cinza no fim da faixa

> Enquanto houver dados: segmentos de dados e ACKs cumulativos nos dois sentidos. `cwnd` dobra por RTT até o `ssthresh`; 3 ACKs duplicados = retransmite; timeout = `cwnd` volta a 1.

Resume o que o TCP faz **por baixo**, em todas as mensagens de dados:

| Mecanismo | Resumo |
|---|---|
| **ACK cumulativo** | o `ack` é o **próximo byte esperado** |
| **Slow start** | `cwnd` começa em 1 MSS e **dobra a cada RTT** até o `ssthresh` |
| **Congestion avoidance** | depois do `ssthresh`, **+1 MSS por RTT** |
| **3 ACKs duplicados** | retransmite sem esperar o timer: `ssthresh = cwnd/2`, `cwnd = ssthresh` (Reno) |
| **Timeout** | `ssthresh = cwnd/2` e **`cwnd = 1`** (volta ao slow start) |
| **`rwnd`** | espaço livre no buffer do receptor; `rwnd = 0` faz o remetente parar e sondar |

---

# 10. Faixa 6: encerrar (mensagens 14 a 16)

| Seta | O que significa |
|---|---|
| **14 FIN** | o notebook avisa que **terminou de enviar** |
| **15 ACK + FIN** | o servidor confirma e também encerra o seu lado (os dois segmentos podem ir juntos). Etiqueta "libera o socket": o socket de **conexão** é liberado; o de boas-vindas **continua** esperando |
| **16 ACK** | o notebook confirma e entra em **`TIME_WAIT` (2·MSL)** por um tempo, para o caso de o último ACK se perder |

A entrada da **tabela NAT** expira depois (etiqueta "NAT: entrada expira").

---

# 11. A viagem por dentro das etiquetas verde-água

As mensagens 7 a 16 atravessam o roteador de casa e os roteadores do meio. As etiquetas verdes resumem **o que acontece em cada um**. O passo a passo de **um** roteador:

1. **Porta de entrada (hardware):** bits → quadro; confere MAC de destino e CRC; **tira o cabeçalho de enlace**.
2. **Lê o IP de destino** e faz o **LPM na FIB** para descobrir a **porta de saída**.
3. **Comutação:** leva o pacote da entrada à saída (memória, barramento ou crossbar).
4. **Fila de saída:** espera se a porta está ocupada; o escalonador decide a ordem; se encher, **descarta**.
5. **Porta de saída:** **TTL − 1**, recalcula o checksum do IP e monta **um quadro novo** com o MAC do próximo salto (descoberto por ARP).

### O que muda e o que não muda

| Campo | Muda? | Onde na figura |
|---|---|---|
| **IP origem/destino** | só no **NAT** | `NAT: origem vira 177.10.20.30` e `NAT reverso` |
| **Porta de origem** | só no **NAT** (52114 → 6001) | mensagens 9 e 10 |
| **MAC origem/destino** | **a cada salto** | chip "Eth muda a cada salto" |
| **TTL** | −1 por roteador | etiqueta `TTL−1`; quando chega a 0, o roteador descarta e manda **ICMP** (base do traceroute) |
| **seq/ACK, janelas** | não | só os hosts leem |

**Regra de ouro:** o **IP** identifica **origem e destino finais** e não muda; o **MAC** identifica **apenas o salto** e muda a cada roteador.

---

# 12. Correspondência com as aulas

| Parte da figura | Aula |
|---|---|
| Camadas e encapsulamento (a estrutura dos cartões) | A1 |
| HTTP, cookies, cache (mensagens 12 e 13) | A2 |
| DNS (7 e 8); sockets (9, 11) | A3 |
| Multiplexação, UDP (1 a 4 e 7 e 8) | A4 |
| TCP: handshake, seq/ACK, rwnd, FIN (9 a 16) | A5 |
| `cwnd`, slow start, AIMD (nota da faixa 5) | A6 |
| Roteador: LPM, filas, TTL, IPv4 (etiquetas verdes) | A7 |
| DHCP (1 a 4) e NAT (7 a 16) | A8 |
| Plano de controle: OSPF, BGP (faixa 0) | A9 |
| CSMA/CA (etiqueta da mensagem 1) | A10 |
| ARP (5 e 6), switch, quadros Ethernet (etiquetas cinza) | A11 |

---

# 13. Perguntas para testar a leitura da figura

Cubra os cartões e responda olhando só as setas e as colunas.

1. Por que as setas **1 a 6** terminam no roteador de casa e não seguem para as colunas da direita (ficam dentro da LAN)?
2. Na **mensagem 7**, por que o **IP de destino** é o do DNS e o **MAC de destino** é o do roteador (`RL`)?
3. Por que o **NAT** aparece a partir da mensagem 7 e não nas mensagens 1 a 6?
4. Na **mensagem 10**, por que as portas são **80→6001** e não 80→52114?
5. Em que ponto o **IP** muda e em que ponto o **MAC** muda?
6. O que a **faixa 0** (plano de controle) tem a ver com as etiquetas **LPM**?
7. Por que o **ARP** (mensagem 5) é broadcast e a resposta (mensagem 6) é unicast?
8. Por que o `cwnd` começa em **1 MSS** na mensagem 12?
9. Quantos RTTs passam desde a mensagem 9 até o primeiro byte da página chegar? (Resposta: **2 RTTs**, 1 do handshake + 1 do GET, fora o DNS.)
10. O que o **switch** faz que o **roteador** não faz, e vice-versa?

**Respostas curtas:** (1) DHCP e ARP são broadcast na LAN e o roteador não os repassa; (2) o IP identifica o destino final e o MAC só o próximo salto; (3) só ali o pacote sai da rede privada; (4) o servidor só conhece o endereço traduzido; (5) o IP só muda no NAT e o MAC muda a cada salto; (6) o plano de controle monta a FIB que o LPM consulta; (7) o notebook não sabe o MAC do alvo, mas o roteador já sabe o dele; (8) conexão nova, ainda sem medida da rede; (10) o switch aprende MACs e inunda, o roteador usa tabela de rotas (IP) e bloqueia broadcast.

---

# 14. Como editar a figura

- O arquivo [fluxo_ponta_a_ponta.drawio](imagens/fluxo_ponta_a_ponta.drawio) abre em [app.diagrams.net](https://app.diagrams.net) (menu **Arquivo > Abrir de > Dispositivo**) e na extensão *Draw.io Integration* do VS Code.
- O [SVG](imagens/fluxo_ponta_a_ponta.svg) é a versão vetorial: abra no navegador e use **Ctrl + roda do mouse** para dar zoom sem perder nitidez.
- Se você editar o `.drawio`, exporte de novo para PNG/SVG pelo próprio draw.io e substitua os arquivos na pasta `imagens/`.
