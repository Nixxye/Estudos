# Gabarito — Prova 1 (20/12/2013)

> **Documento:** `Exercícios/provas/prova1-2013.pdf`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

### 1. (0,5) Informação que identifica um processo em outro hospedeiro → **A7**.

### 2. (1,0) Objetivo de um protocolo de apresentação (handshaking)
**O que testa:** por que protocolos de conexão fazem uma fase inicial.
**Raciocínio.** Antes de trocar dados, os dois lados precisam: saber que o outro existe e quer falar; combinar parâmetros; inicializar estado (números de sequência iniciais, buffers, janelas). Sem isso, pedidos atrasados criam conexões fantasma.
**Resposta:** estabelecer a conexão e **sincronizar o estado** entre cliente e servidor antes da transferência de dados: confirmar que ambos estão ativos e dispostos a comunicar, e combinar/inicializar variáveis (nºs de sequência iniciais, buffers, tamanhos de janela). No TCP é o **handshake de 3 vias** — `SYN` (cliente, seq=x) → `SYN+ACK` (servidor, seq=y, ack=x+1) → `ACK` (cliente, ack=y+1). Com 2 vias haveria conexões meio-abertas e duplicadas por segmentos atrasados; o 3º passo é a prova de "ainda estou aqui". Num protocolo de aplicação como o SMTP, o equivalente é a fase de apresentação (`HELO`).
**Estude:** Resumo §5.7.

### 3. (1,0) HTTP, FTP, SMTP, POP3, IMAP: TCP ou UDP? Por quê?
**Resposta:** todos rodam sobre **TCP**. São aplicações **intolerantes a perda** (uma página, arquivo ou e-mail com bytes faltando é inutilizável), que exigem entrega **ordenada e completa**; são **elásticas** quanto à vazão e **insensíveis a atraso**, então o TCP (confirmações, retransmissão, controle de fluxo/congestionamento) é ideal. Além disso os servidores usam portas conhecidas (80/443, 21, 25, 110, 143) liberadas em firewalls. **Estude:** Resumo §2.3.

### 4. (0,5) HTTP persistente com paralelismo × sem paralelismo; qual o HTTP/1.1 usa?
**Raciocínio.** As duas mantêm a conexão TCP aberta (ao contrário do não persistente). A diferença é *quando* o cliente envia as requisições seguintes.
- **Sem paralelismo (sem pipelining):** nova requisição só **após receber** a resposta anterior → **1 RTT por objeto**.
- **Com paralelismo (pipelining):** o cliente envia as requisições **em sequência, sem esperar** as respostas (assim que acha as referências no HTML) → ~**1 RTT** para todos os objetos.
- Exemplo (HTML + 10 imagens): sem pipelining ≈ 12 RTT; com pipelining ≈ 3 RTT (Resumo §8.6).
**Resposta:** a persistente **com paralelismo (pipelining)** é a usada por padrão no **HTTP/1.1**.
**Observação:** o pipelining tem *HoL blocking* (respostas na ordem das requisições), resolvido no HTTP/2 por multiplexação.

### 5. (1,0) Servidor UDP com uma porta × servidor TCP com duas
**Resposta:** a pergunta fala em "portas", mas o que conta são **sockets**.
- **UDP:** **1 socket** (sem conexão; recebe de qualquer cliente).
- **TCP:** **2 sockets**: o de **boas‑vindas** (em `listen()`, só aceita pedidos de conexão) e o de **conexão** (criado pelo `accept()`, dedicado ao cliente).
- Com **n conexões simultâneas** de n clientes diferentes: **n + 1 sockets** (1 de boas‑vindas + n de conexão).
- ⚠️ **Todos esses sockets usam a MESMA porta do servidor** (ex.: 80): o servidor **não abre porta nova** por cliente. Handshake e dados vão para a porta 80; o que muda de cliente para cliente é a **porta de origem do cliente**, e o SO separa as conexões pela **quádrupla** (IP/porta origem + IP/porta destino).
Detalhes em **[Lista de questões, Q5](Gabarito%20-%20Lista%20de%20questões%20de%20provas%20anteriores.md)**.

### 6. (0,5) Por que o servidor TCP deve rodar antes do cliente? E no UDP, o cliente pode rodar antes?
**Raciocínio.** Compare o que cada cliente faz primeiro.
- **TCP:** o cliente executa `connect()`, que envia um `SYN`. Quem responde? O **socket de boas-vindas** do servidor (criado com `bind/listen`). Se o servidor não estiver rodando, ninguém responde o SYN (ou o SO devolve `RST`) → a conexão falha e o cliente recebe erro. Logo o servidor precisa estar **escutando antes**.
- **UDP:** não há conexão nem handshake. O cliente cria o socket e faz `sendto(IP, porta)`; só precisa conhecer o endereço do servidor. Se o servidor ainda não estiver escutando, o datagrama simplesmente é perdido — mas o programa cliente pode ser executado antes sem erro de conexão.
**Estude:** Resumo §3.4, A9.

### 7. (0,5) A→B usa porta origem x e destino y. Portas de B→A?
**Resposta:** origem **y** e destino **x** — as portas se invertem, pois a resposta vai para a porta efêmera do cliente (x) a partir da porta do servidor (y). **Estude:** Resumo §8.1.

### 8. (1,0) Verdadeiro ou falso

**(a) "Os bytes não reconhecidos que A envia não podem exceder o tamanho do buffer de recepção." → VERDADEIRO.**
*Raciocínio:* o controle de fluxo impõe `LastByteSent − LastByteAcked ≤ rwnd`. E `rwnd = RcvBuffer − (dados que já estão no buffer) ≤ RcvBuffer`. Logo, os bytes em voo nunca superam o buffer do receptor.

**(b) "O segmento TCP tem um campo para RcvWindow." → VERDADEIRO.**
É o campo de 16 bits "janela de recepção" (`rwnd`), no cabeçalho, onde o receptor anuncia seu espaço livre (controle de fluxo).

**(c) "Último SampleRTT = 1 s ⇒ TimeoutInterval ≥ 1 s." → VERDADEIRO** (⚠️ ver nota).
*Raciocínio (prova matemática).* Com α = 1/8, β = 1/4. Sejam E e D o EstimatedRTT e DevRTT **antes** da amostra de 1 s.
`E' = 0,875·E + 0,125·1`; `D' = 0,75·D + 0,25·|1 − E|`; `Timeout = E' + 4·D' = E' + 3D + |1 − E|`.
- Se **E ≤ 1**: `Timeout = 0,875E + 0,125 + 3D + 1 − E = 1,125 − 0,125E + 3D ≥ 1,125 − 0,125 = 1`.
- Se **E > 1**: `Timeout = 0,875E + 0,125 + 3D + E − 1 = 1,875E − 0,875 + 3D > 1`.
Nos dois casos ≥ 1 s. (A "intuição": a margem de 4·DevRTT cresce justamente quando a amostra foge da média.)
⚠️ *Nota:* professores às vezes marcam "falso" pensando que o timeout depende de média e desvio, não só da última amostra. Se a sua turma usou essa lógica, justifique assim: "depende do histórico". A conta acima mostra que, com as fórmulas do curso, o resultado é sempre ≥ 1 s.

**(d) "Seq 38 com 4 bytes de dados ⇒ ACK do mesmo segmento é necessariamente 42." → FALSO.**
*Raciocínio:* o campo ACK de um segmento A→B confirma os dados que **B enviou a A** (é o próximo byte esperado *de B*). Não tem relação com `seq + len` do próprio segmento. O **42** é o ACK que **B enviaria** para A ao receber esse segmento (38 + 4).

**(e) "Timeout no remetente ⇒ threshold = metade do seu valor anterior." → FALSO.**
*Raciocínio:* no timeout `ssthresh = cwnd/2` — metade da **janela de congestionamento no momento da perda** — e `cwnd = 1 MSS`. Não é metade do threshold anterior (só coincidiria se cwnd = 2·ssthresh_antigo, o que é acaso).
**Estude:** Resumo §5.4, §5.6, §6.3.

### 9. (1,0) Seq 90 e 110
**a)** `110 − 90 =` **20 bytes** (o seq do 2º é o seq do 1º + tamanho do 1º).
**b)** Primeiro perdido, só o segundo chega: B tem 0 bytes novos em ordem; continua esperando o byte 90 ⇒ **ACK = 90** (ACK duplicado). O segmento 110 fica no buffer de B (ou é descartado, conforme a implementação).
**Estude:** Resumo §5.3, §8.1.

### 10. (1,0) Diferença entre controle de fluxo e de congestionamento; explique os dois em detalhes → **A4**.

### 11. (1,0) Explique: a) bit alternante, b) Go-Back-N, c) Repetição Seletiva → **A6**.

### 12. (1,0) Slow start × Congestion avoidance → **A5**.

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

## A6. Bit alternante, Go-Back-N e Repetição Seletiva *(Resumo §4.4, §8.7, §8.8)*

**Contexto.** Queremos entrega confiável sobre canal que corrompe, perde e (às vezes) reordena. Mecanismos: **checksum** (erro de bit), **ACK**, **nº de sequência** (duplicatas/ordem), **timer** (perda), **janela** (desempenho).

### Bit alternante (rdt 3.0, "pare-e-espere")
- Emissor: envia pacote com `seq ∈ {0,1}`, **liga o timer** e **espera** o ACK com o mesmo número.
- ACK correto → desliga timer, alterna o bit, aceita novo dado da aplicação.
- ACK corrompido, ACK do bit errado ou **timeout** → reenvia o mesmo pacote.
- Receptor: pacote esperado → entrega e manda `ACK(seq)`; duplicata (bit trocado) → descarta e reenvia o ACK do último correto; corrompido → ACK do último correto.
- Cenários: perda de pacote (timeout), perda de ACK (retransmissão, receptor descarta a duplicata), timeout prematuro (ACK duplicado ignorado).
- Problema: baixa utilização. `U = (L/R)/(RTT + L/R)`; ex.: 1 Gbps, RTT 30 ms, 1 KB ⇒ ≈ 0,027 %.

### Go-Back-N (GBN) — janela deslizante, ACK cumulativo
- Emissor pode ter até **N** pacotes não confirmados. `base` = mais antigo sem ACK; `nextseqnum` = próximo.
- **Um timer** (do `base`). `ACK(n)` confirma **tudo até n** → `base = n+1`; se há pendentes, reinicia o timer.
- **Timeout:** reenvia **todos** os de `base` até `nextseqnum−1` ("volta N").
- Receptor: só aceita o pacote `expectedseqnum`; qualquer outro é **descartado** e reenvia-se o ACK do último em ordem. **Sem buffer.**
- Prós: simples. Contras: desperdício quando há perdas.

### Repetição Seletiva (SR)
- Janela N também no **receptor**; **ACK individual**; **timer por pacote**; **buffer** no receptor.
- Timeout(n) → reenvia **só n**. ACK(n) → marca n; se n=`base`, desliza até o próximo não confirmado.
- Receptor: pacote em `[rcv_base, rcv_base+N−1]` → ACK(n); se fora de ordem, guarda; se em ordem, entrega (e os consecutivos já guardados) e desliza. Em `[rcv_base−N, rcv_base−1]` → **reenvia ACK(n)** (o ACK anterior pode ter se perdido). Fora disso, ignora.
- Restrição: **N ≤ metade do espaço de numeração** (§8.8).

### Comparação

| | Bit alternante | GBN | SR |
|---|---|---|---|
| Janela (emissor / receptor) | 1 / 1 | N / 1 | N / N |
| ACK | individual | cumulativo | individual |
| Timers | 1 | 1 | 1 por pacote |
| Buffer no receptor | não | não | sim |
| Retransmite | o pacote | janela toda | só o perdido |

**Resposta para escrever na prova:** (use os três parágrafos acima, 3–5 linhas cada, com o exemplo da perda do pacote 2 de §8.7).

## A7. O que identifica um processo em outro host *(Resumo §2.2)*
**IP + número de porta.** O IP (32 bits em IPv4) leva o pacote ao **host** certo (camada de rede); a porta (16 bits, 0–65535) leva ao **processo/socket** certo dentro dele (camada de transporte). Só o IP não basta porque um host executa vários serviços ao mesmo tempo. Portas bem conhecidas: HTTP 80, HTTPS 443, DNS 53, SMTP 25, SSH 22, FTP 21.

## A9. Sockets TCP × UDP *(Resumo §3.4, §4.2)*
- **UDP:** `socket → bind(porta) → recvfrom` (recebe dados **e** IP/porta de origem) `→ sendto(origem)`. Um socket só atende todos os clientes; cada datagrama é independente.
- **TCP:** servidor: `socket → bind → listen → accept` (bloqueia; ao chegar um cliente devolve **novo socket** de conexão) `→ recv/send → close`. Cliente: `socket → connect` (dispara o handshake) `→ send/recv → close`.
- Por isso o servidor TCP tem **welcoming socket + um socket por conexão** (n clientes ⇒ **n+1 sockets**, todos na mesma porta do servidor e distinguidos pela quádrupla). O servidor TCP precisa subir **antes**; no UDP o cliente pode subir antes.


---

# Ver também (outros gabaritos desta pasta)

- [Lista de exercícios (revisão)](../Gabarito%20-%20Lista%20de%20exercícios%20(revisão).md)
- [questoes-TCP](../Gabarito%20-%20questoes-TCP.md)
- [Wireshark_TCP_v8.0](../Gabarito%20-%20Wireshark_TCP_v8.0.md)
- [Lista de questões de provas anteriores](Gabarito%20-%20Lista%20de%20questões%20de%20provas%20anteriores.md)
- [provaOral2014](Gabarito%20-%20provaOral2014.md)
- [prova2-2015 (1º sem.)](Gabarito%20-%20prova2-2015.md)
- [prova2-2o2015 (2º sem.)](Gabarito%20-%20prova2-2o2015.md)
