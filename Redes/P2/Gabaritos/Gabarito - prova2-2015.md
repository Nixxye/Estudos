# Gabarito — 2ª avaliação (1º semestre de 2015)

> **Documento:** `Exercícios/prova2-2015.docx`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> Este arquivo é **uma cópia da prova que já estava na pasta da P1** (conteúdo de aplicação e transporte): o gabarito é o mesmo. Fonte principal: `Redes/P1/Gabaritos/provas/`.
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

### 1. (1,0) 5 aplicações não proprietárias e protocolos
**Resposta:** Web — HTTP; e-mail — SMTP (e POP3/IMAP para leitura); resolução de nomes — DNS; transferência de arquivos — FTP; acesso remoto seguro — SSH. (Também: P2P — BitTorrent; streaming — DASH/HLS; VoIP — SIP/RTP.)

### 2. (1,0) Cliente × servidor → **[Lista de questões, Q9](../../P1/Gabaritos/provas/Gabarito%20-%20Lista%20de%20questões%20de%20provas%20anteriores.md)**.
### 3. (1,0) Identificação de processo → **A7**.

### 4. (1,0) Transação de cliente remoto a servidor "o mais rápido possível": UDP ou TCP? Por quê?
**Raciocínio.** Conte os RTTs.
- TCP: 1 RTT só para o handshake (SYN/SYN-ACK) **antes** de enviar o primeiro byte; depois a requisição/resposta (+1 RTT) ⇒ ≥ 2 RTT.
- UDP: envia a requisição **imediatamente** e recebe a resposta ⇒ ~1 RTT.
**Resposta:** **UDP** — não tem handshake, então a transação começa e termina mais rápido. Custo: a aplicação deve lidar com perdas (timeout + reenvio), como faz o DNS.

### 5. (1,0) Servidor Web em C:80 com conexões persistentes; requisições de A e B. Mesmo socket? Ambos têm porta 80?
**Raciocínio.** Servidor TCP: o socket de boas-vindas só aceita; para **cada** cliente o `accept()` cria um socket de conexão. O demux usa a **quádrupla**; A e B têm IP (e porta) de origem diferentes ⇒ sockets diferentes.
**Resposta:**
- **Não** passam pelo mesmo socket: são **dois sockets de conexão distintos**, um por cliente.
- **Sim**, os dois têm a **porta 80** do lado do servidor — o que os diferencia não é a porta, e sim o par (IP/porta origem) do cliente na quádrupla.
- Com conexão **persistente**, todas as requisições de um **mesmo cliente** usam o mesmo socket (no HTTP não persistente seria um socket novo por requisição).

### 6. (1,0) Figura 3.5 (servidor Web B; cliente C com portas 7532 e 26145; cliente A com porta 26145)
**Raciocínio.** Na resposta, **troca** origem e destino do pedido: o servidor responde da sua porta 80 para a porta/IP do cliente que perguntou. As duas conexões com porta de cliente 26145 (C e A) são diferenciadas pelos IPs.

| Segmento de volta | Porta origem | Porta destino | IP origem (datagrama) | IP destino (datagrama) |
|---|---|---|---|---|
| B → C (conexão 1) | 80 | 7532 | B | C |
| B → C (conexão 2) | 80 | 26145 | B | C |
| B → A | 80 | 26145 | B | A |

### 7. (1,0) Verdadeiro ou falso (justifique se for falso)

**a) "B não tem dados para A, portanto B não enviará confirmações" → FALSO.** O ACK não precisa ir "de carona" (*piggybacking*) num segmento de dados. Sem dados para enviar, B manda **segmentos só de ACK** (sem payload): ACK atrasado em até 500 ms, ou um ACK cumulativo para cada 2 segmentos em ordem, ou imediato para fora de ordem.

**b) "O tamanho do rwnd nunca muda" → FALSO.** `rwnd = RcvBuffer − dados no buffer` varia conforme a aplicação lê o buffer (de `RcvBuffer` até 0), e é reanunciado em cada segmento. (Exemplo: Resumo §8.5.)

**c) "Bytes não reconhecidos de A não podem exceder o buffer de recepção" → VERDADEIRO.** Controle de fluxo: `LastByteSent − LastByteAcked ≤ rwnd ≤ RcvBuffer`.

**d) "Último SampleRTT = 1 s ⇒ TimeoutInterval ≥ 1 s" → VERDADEIRO** (⚠️). Demonstração completa na **[Prova 2013, Q8(c)](../../P1/Gabaritos/provas/Gabarito%20-%20prova1-2013.md)**: `Timeout = E' + 3D + |1−E|` e ≥ 1 em ambos os casos E ≤ 1 e E > 1. *Se for esperada resposta "falso", o argumento é "depende de EstimatedRTT e DevRTT", mas matematicamente é ≥ 1.*

**e) "Seq 40 + 4 bytes ⇒ ACK do mesmo segmento é 44" → FALSO.** O ACK do segmento A→B confirma dados de B→A. 44 é o ACK que **B** enviaria de volta (40 + 4).

### 8. (1,0) B recebeu até o byte 126; A envia seg 1 (seq 127, 70 B, porta origem 302, destino 80) e seg 2 (50 B)
**Raciocínio-base:** `próximo seq = seq + tamanho`; `ACK = próximo byte esperado`. (Tabela em Resumo §8.1.)
**a)** Seg 2: **seq = 127 + 70 = 197**; porta origem **302**; porta destino **80** (mesma conexão).
**b)** ACK do 1º (chega antes do 2º): **ACK = 197** (B passa a esperar o byte 197); porta origem **80**; porta destino **302** (inverte).
**c)** Se o 2º chega antes do 1º: B ainda espera o 127 ⇒ **ACK = 127** (duplicado, sinaliza a lacuna).
**d)** Diagrama — chegam em ordem; **1º ACK perdido**; 2º ACK chega **depois** do timeout do 1º segmento:
```
   Host A                                          Host B
     |--- Seq=127, 70 bytes ------------------------>|  B tem até 196 → ACK=197
     |--- Seq=197, 50 bytes ------------------------>|  B tem até 246 → ACK=247
     |      X <----------- ACK=197 -----------------|  (PERDIDO)
  TIMEOUT do seg 1 (ACK=247 ainda a caminho)         |
     |--- Seq=127, 70 bytes  (retransmissão) ------>|
     |<----------------- ACK=247 --------------------|  (o ACK do seg 2 chega; é cumulativo:
     |  A: SendBase=247 → tudo confirmado            |   confirma 127–246, timer cancelado)
     |                                               |  B recebe a duplicata (127–196):
     |<----------------- ACK=247 --------------------|  descarta e reenvia ACK=247
     |  A ignora (ACK duplicado, nada novo)          |
```
**Lista do que desenhar:** segmentos (127, 70 B), (197, 50 B), retransmissão (127, 70 B); ACKs 197 (perdido), 247 e 247 (reação à duplicata). Ideia-chave: **ACK cumulativo** — o ACK 247 "cobre" o ACK 197 perdido.
**Estude:** Resumo §5.3, §5.5, §8.2.

### 9. (2,0) Fluxo × congestionamento do TCP, detalhado → **A4** (com SS/CA em **A5**).
*Dica para valer 2 pontos:* tabela comparativa + fluxo (fórmula do rwnd, sondas) + congestionamento (cwnd, ssthresh, SS, CA, 3 dups, timeout, min(cwnd, rwnd)).

---

# Anexo — respostas-modelo citadas acima

## A4. Controle de fluxo × controle de congestionamento *(Resumo §5.6, §6, §7)*

**Duas ideias diferentes que o TCP usa ao mesmo tempo:**

| | Controle de **fluxo** | Controle de **congestionamento** |
|---|---|---|
| **Problema** | remetente rápido × **aplicação receptora lenta** → estouro do buffer do receptor | muitas fontes × **roteadores no meio** → filas cheias, atrasos, perdas |
| **Protege** | o **receptor** | a **rede** |
| **Escopo** | fim-a-fim (um par remetente–receptor) | remetente ↔ rede (todos compartilham) |
| **Janela** | `rwnd` | `cwnd` |
| **Quem calcula** | **receptor**, e **avisa** explicitamente no cabeçalho | **remetente**, **infere** (perda por timeout ou 3 dups) |

### Controle de fluxo em detalhe
1. O receptor tem um buffer `RcvBuffer`. Os dados chegam da rede e ficam lá até a *aplicação* ler.
2. Se a app lê devagar, o buffer enche. O receptor calcula o espaço livre:
   `rwnd = RcvBuffer − (LastByteRcvd − LastByteRead)`
3. Ele escreve `rwnd` no campo "janela de recepção" de **todo** segmento que envia (inclusive os ACKs).
4. O remetente obedece: `LastByteSent − LastByteAcked ≤ rwnd` (bytes em voo ≤ espaço anunciado).
5. Buffer cheio → `rwnd = 0` → remetente para; mas continua mandando **segmentos de 1 byte** de sondagem para receber um `rwnd` novo (senão a conexão travaria quando o buffer esvaziasse).
Consequência: bytes não reconhecidos **nunca excedem o buffer do receptor**; e `rwnd` **varia** durante a conexão.

### Controle de congestionamento em detalhe
**Por que existe:** sem ele, retransmissões aumentam a carga, causam mais perda (colapso). Custos do congestionamento: (1) filas longas; (2) retransmissões para manter a vazão útil; (3) retransmissões desnecessárias (timeout prematuro); (4) pacote descartado no meio desperdiça o trabalho dos saltos anteriores → vazão útil pode cair a ~0.
O IP não avisa nada, então o TCP **usa a perda como sinal**.
**Estratégia AIMD:** aumento aditivo (+1 MSS por RTT sem perda) e redução multiplicativa (metade da janela na perda) → gráfico em **dente de serra**. Taxa ≈ `cwnd/RTT`.
**Variáveis:** `cwnd` (janela de congestionamento), `ssthresh` (limiar).
**Fases e eventos (Reno):**
1. **Slow start:** `cwnd = 1 MSS`; +1 MSS por ACK ⇒ dobra a cada RTT, até `cwnd ≥ ssthresh`.
2. **Congestion avoidance:** +1 MSS por RTT (linear).
3. **3 ACKs duplicados** (rede ainda entrega algo → congestionamento leve): `ssthresh = cwnd/2`, `cwnd = ssthresh` (**fast recovery**), retransmite o segmento perdido (**fast retransmit**), continua em CA.
4. **Timeout** (grave): `ssthresh = cwnd/2`, `cwnd = 1 MSS`, volta ao slow start.
5. *Tahoe* (mais antigo): qualquer perda → `cwnd = 1`.
**Janela efetiva:** `min(cwnd, rwnd)`. Exemplo numérico: Resumo §8.4.
**Justiça:** AIMD faz conexões que dividem um gargalo convergirem para partes iguais; UDP e conexões paralelas "burlam" isso.

**Resposta para escrever na prova (síntese):** *Fluxo*: evita que o remetente sobrecarregue o buffer do receptor; o receptor anuncia `rwnd = RcvBuffer − dados no buffer` em cada segmento e o remetente mantém bytes não reconhecidos ≤ rwnd; com rwnd=0 manda sondas de 1 byte. *Congestionamento*: evita sobrecarregar a rede; o remetente mantém `cwnd` e `ssthresh`, inicia em slow start (dobra por RTT), passa a congestion avoidance (+1 MSS/RTT) ao atingir ssthresh; em 3 dups corta ssthresh=cwnd/2 e cwnd=ssthresh (Reno); em timeout ssthresh=cwnd/2 e cwnd=1. Envia no máximo min(cwnd, rwnd).
**Erros comuns:** misturar `rwnd` e `cwnd`; dizer que o receptor controla o congestionamento; esquecer que fluxo é fim-a-fim e congestionamento envolve a rede.

## A5. Slow start × Congestion avoidance *(Resumo §6.3, §8.4)*

| | **Slow Start (partida lenta)** | **Congestion Avoidance (prevenção)** |
|---|---|---|
| Quando | início da conexão; após **timeout**; enquanto `cwnd < ssthresh` | quando `cwnd ≥ ssthresh` |
| `cwnd` inicial | 1 MSS | o valor ao entrar |
| Regra | +1 MSS **por ACK recebido** | +1 MSS **por RTT** (≈ MSS²/cwnd por ACK) |
| Efeito | **dobra a cada RTT**: 1, 2, 4, 8… (**exponencial**) | cresce 1 por RTT: 8, 9, 10… (**linear**) |
| Objetivo | descobrir rápido a banda disponível | sondar com cuidado perto do limite |
| Por que "lenta"? | porque começa com 1 segmento (crescimento é rápido) | — |

**Raciocínio:** no início não se conhece a capacidade; crescer linearmente levaria muito tempo, então cresce-se exponencialmente. Mas perto do ponto onde houve perda anterior (`ssthresh`) o risco de estourar é alto, então passa-se a crescer devagar (linear). `ssthresh` é atualizado para **metade do `cwnd` no momento da perda**.

**Resposta para escrever na prova:** no slow start o TCP começa com cwnd=1 MSS e aumenta 1 MSS a cada ACK, o que dobra a janela a cada RTT (crescimento exponencial) até cwnd atingir o ssthresh; então entra em congestion avoidance, onde cwnd cresce 1 MSS por RTT (linear), sondando a banda com cuidado. Perda por timeout: ssthresh=cwnd/2, cwnd=1 e volta ao slow start; por 3 dups: cwnd=ssthresh=cwnd/2 e continua em CA.

## A7. O que identifica um processo em outro host *(Resumo §2.2)*
**IP + número de porta.** O IP (32 bits em IPv4) leva o pacote ao **host** certo (camada de rede); a porta (16 bits, 0–65535) leva ao **processo/socket** certo dentro dele (camada de transporte). Só o IP não basta porque um host executa vários serviços ao mesmo tempo. Portas bem conhecidas: HTTP 80, HTTPS 443, DNS 53, SMTP 25, SSH 22, FTP 21.


---

# Ver também (outros gabaritos desta pasta)

- [Lista de exercícios: revisão IP](Gabarito%20-%20Lista%20de%20exercícios_%20revisão%20IP.md)
- [ip.pdf (sub-redes)](Gabarito%20-%20ip.md)
- [Tarefa de revisão (CSMA/CD; hub × switch × roteador)](Gabarito%20-%20Tarefa%20de%20revisão.md)
- [Tarefa: ARP](Gabarito%20-%20Tarefa_%20ARP.md)
- [Tarefa: cálculo de melhor caminho (Dijkstra)](Gabarito%20-%20Tarefa_%20cálculo%20de%20melhor%20caminho.md)
- [2ª avaliação (CSR30) de 04/07/2019 — enunciado (prova2a-exemplo)](Gabarito%20-%20prova2a-exemplo.md)
- [prova2-2o2015 (2º sem. — conteúdo da P1)](Gabarito%20-%20prova2-2o2015%20(1).md)
