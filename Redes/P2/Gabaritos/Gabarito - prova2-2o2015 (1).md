# Gabarito — 2ª avaliação (2º semestre de 2015)

> **Documento:** `Exercícios/prova2-2o2015 (1).docx`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> Este arquivo é **uma cópia da prova que já estava na pasta da P1** (conteúdo de aplicação e transporte): o gabarito é o mesmo. Fonte principal: `Redes/P1/Gabaritos/provas/`.
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

> **Esta é uma prova diferente da Parte F** (que é a do **1º semestre** de 2015). Ela **recombina perguntas já vistas**: mesmo estilo e, em vários itens, mesmos números. Vale como mais uma confirmação do padrão do professor. Cada resposta abaixo está completa; use também os pontos de estudo indicados.
> **Pontuação:** Q1 (1,0) · Q2 (1,0) · Q3 (1,0) · Q4 (2,0) · Q5 (2,0) · Q6 (2,0) · Q7 (1,0) = **10,0**.

### 1. (1,0) Listar **3** aplicações de Internet não proprietárias e os protocolos de camada de aplicação usados por elas
**O que testa:** conhecer o par **aplicação → protocolo** e a ideia de protocolo **aberto** (RFC).
**Resposta:**

| Aplicação | Protocolo de camada de aplicação | Transporte |
|---|---|---|
| Web (navegação) | **HTTP** | TCP (porta 80/443) |
| Correio eletrônico | **SMTP** (envio), **POP3/IMAP** (leitura) | TCP |
| Resolução de nomes | **DNS** | UDP (porta 53) |
(Outras válidas: transferência de arquivos — FTP; acesso remoto seguro — SSH; compartilhamento P2P — BitTorrent; VoIP — SIP/RTP.)
**Erro comum:** citar WhatsApp/Skype (**proprietários**) ou citar a aplicação sem o protocolo.
**Estude:** Resumo §2.3 · Temas T3 · Gabarito [Lista de questões, Q6](../../P1/Gabaritos/provas/Gabarito%20-%20Lista%20de%20questões%20de%20provas%20anteriores.md).

### 2. (1,0) Por que precisamos de **números de sequência** e **temporizadores** nos protocolos rdt?
**Raciocínio:** cada defeito do canal pede um mecanismo.
- O **ACK/NAK pode se corromper** ou o remetente pode **retransmitir à toa** (timeout prematuro) → o receptor recebe **duplicatas** e não sabe se o pacote é novo ou repetido → **número de sequência** (no pare‑e‑espere bastam 0 e 1; com janelas, uma faixa maior; também permite **ordenar**).
- Um **pacote ou um ACK pode se perder** e **ninguém avisa nada** → o remetente esperaria para sempre → **temporizador**: se o ACK não chega a tempo, **retransmite**.
**Resposta:** os **números de sequência** permitem ao receptor distinguir um pacote **novo** de uma **retransmissão** (descartar duplicatas e reordenar); os **temporizadores** permitem ao remetente **detectar perdas** de pacotes ou de ACKs e retransmitir.
**Estude:** Transporte_do_Zero §5.3, §5.5 · Temas T18 · Gabarito [Lista de questões, Q7](../../P1/Gabaritos/provas/Gabarito%20-%20Lista%20de%20questões%20de%20provas%20anteriores.md).

### 3. (1,0) Por que um desenvolvedor escolheria **UDP** em vez de **TCP**?
**Resposta:**
1. **Sem handshake** → sem o atraso de 1 RTT antes do primeiro dado (transação mais rápida).
2. **Sem retransmissão/ordenação** → em voz, vídeo ao vivo e jogos um pacote atrasado perde a utilidade; esperar atrasa tudo.
3. **Sem controle de congestionamento** → a aplicação controla a própria taxa (p. ex., taxa constante de mídia).
4. **Sem estado de conexão** no servidor → atende muito mais clientes.
5. **Cabeçalho pequeno** (8 B contra 20+ B).
6. Se precisar de confiabilidade, a aplicação **implementa a sua própria** (ex.: DNS reenvia a consulta; QUIC).
Exemplos: DNS, VoIP, streaming ao vivo, jogos, IoT, QUIC/HTTP‑3.
**Contrapartida:** não há garantia de entrega; pode "atropelar" conexões TCP.
**Estude:** Transporte_do_Zero §3 · Temas T4, T19 · Gabarito A8 e [Lista de questões, Q8](../../P1/Gabaritos/provas/Gabarito%20-%20Lista%20de%20questões%20de%20provas%20anteriores.md).

### 4. (2,0) Verdadeiro ou falso? Justifique se for falso
**(a)** *"Host A envia um grande arquivo a B por TCP. B não tem dados para A, então B **não enviará confirmações** porque não pode incluí‑las nos pacotes de dados."* → **FALSO.**
*Justificativa:* o *piggybacking* (ACK dentro de um segmento de dados) é uma **otimização, não uma exigência**. Sem dados para enviar, B manda **segmentos só de ACK** (sem payload): ACK atrasado (até 500 ms), um ACK cumulativo a cada 2 segmentos em ordem, ou ACK duplicado imediato se houver lacuna.

**(b)** *"O tamanho do `rwnd` TCP nunca muda durante a conexão."* → **FALSO.**
*Justificativa:* `rwnd = RcvBuffer − (dados que estão no buffer e ainda não foram lidos pela aplicação)`; varia conforme a aplicação lê, e é **reanunciado em cada segmento** (pode chegar a 0).

**(c)** *"O número de bytes não reconhecidos que A envia não pode exceder o tamanho do buffer de recepção."* → **VERDADEIRO.**
*Justificativa:* o controle de fluxo impõe `LastByteSent − LastByteAcked ≤ rwnd`, e `rwnd ≤ RcvBuffer`. Logo, os bytes em voo nunca superam o buffer do receptor.

**(d)** *"Seq = 40 com 4 bytes de dados; no mesmo segmento o ACK é necessariamente 44."* → **FALSO.**
*Justificativa:* o campo ACK de um segmento A→B confirma os bytes que **B enviou a A** (é o próximo byte esperado **de B**); não tem relação com `Seq + len` do próprio segmento. **44** é o ACK que **B** enviaria de volta ao receber esse segmento (40 + 4).

**(e)** *"O mecanismo de slow start controla o tamanho do `rwnd`."* → **FALSO.** *(item novo desta prova)*
*Justificativa:* o **slow start** faz parte do **controle de congestionamento** e controla a **`cwnd`** (janela de congestionamento), calculada pelo **remetente**. O **`rwnd`** pertence ao **controle de fluxo**, é calculado pelo **receptor** e anunciado no cabeçalho. Os dois se combinam na janela efetiva `min(cwnd, rwnd)`, mas o slow start **não altera** o `rwnd`.
**Estude:** Transporte_do_Zero §7, §9 · Temas T12, T20 · Gabarito [Prova 2013, Q8](../../P1/Gabaritos/provas/Gabarito%20-%20prova1-2013.md) / P15 Q7.

### 5. (2,0) B recebeu até o byte 126. A envia 2 segmentos de **70** e **50** bytes; 1º: **seq 127**, porta de origem **3022**, porta de destino **1234**
**Raciocínio‑base** (idêntico à P15 Q8; só as portas mudam): `próximo seq = seq + tamanho`; `ACK = próximo byte esperado`; **portas invertidas** na volta.

| Segmento | Seq | Bytes | Bytes cobertos | Próximo seq |
|---|---|---|---|---|
| 1 | 127 | 70 | 127 – 196 | **197** |
| 2 | 197 | 50 | 197 – 246 | **247** |

**a)** Segundo segmento: **seq = 197**; porta de origem **3022**; porta de destino **1234**.
**b)** ACK do 1º segmento (chega antes do 2º): **ACK = 197**; porta de origem **1234** (a do servidor); porta de destino **3022** (a do cliente).
**c)** Se o 2º chega antes do 1º: B ainda espera o byte 127 → **ACK = 127** (ACK duplicado).
**d)** Diagrama (chegam em ordem; **1º ACK perdido**; o **2º ACK chega depois do timeout** do 1º segmento):
```
   Host A (porta 3022)                             Host B (porta 1234)
     |--- Seq=127, 70 bytes ------------------------>|  B: tem até 196 → ACK=197
     |--- Seq=197, 50 bytes ------------------------>|  B: tem até 246 → ACK=247
     |      X <----------- ACK=197 -----------------|  (PERDIDO)
  TIMEOUT do seg 1 (ACK=247 ainda a caminho)         |
     |--- Seq=127, 70 bytes  (retransmissão) ------>|
     |<----------------- ACK=247 --------------------|  (cumulativo: confirma 127–246;
     |  A: SendBase=247 → tudo confirmado            |   cancela o timer)
     |                                               |  B recebe a duplicata (127–196):
     |<----------------- ACK=247 --------------------|  descarta e reenvia ACK=247
     |  A ignora (ACK duplicado, nada novo)          |
```
**O que desenhar:** segmentos **(127, 70 B)**, **(197, 50 B)** e a **retransmissão (127, 70 B)**; ACKs **197 (perdido)**, **247** e **247**.
*(Se o ACK=247 chegasse **antes** do timeout, não haveria retransmissão — o ACK cumulativo cobre o ACK 197 perdido.)*
**Estude:** Transporte_do_Zero §7–§8 · Resumo §8.1–8.2 · Temas T11.

### 6. (2,0) Diferença entre controle de fluxo e de congestionamento do TCP; explique os dois métodos **em detalhes, incluindo todas as fases**
**O que testa:** a pergunta mais repetida da disciplina (P13 Q10, PO14 Q6–Q8, P15 Q9, TT Q5, P15b Q6). Para valer 2 pontos, entregue: **tabela comparativa + fluxo + congestionamento com todas as fases**.

**Tabela de diferenças**

| | **Fluxo** | **Congestionamento** |
|---|---|---|
| Protege | o **receptor** (buffer) | a **rede** (roteadores) |
| Variável | `rwnd` | `cwnd` (+ `ssthresh`) |
| Quem calcula | o **receptor** e **avisa** no cabeçalho | o **remetente**, que **infere** (perda) |
| Escopo | fim‑a‑fim remetente↔receptor | remetente↔rede |

**Controle de fluxo (método):**
1. O receptor tem `RcvBuffer`; a aplicação lê devagar → o buffer enche.
2. Ele calcula `rwnd = RcvBuffer − (LastByteRcvd − LastByteRead)` e escreve em **todo** segmento enviado ao remetente.
3. O remetente mantém `LastByteSent − LastByteAcked ≤ rwnd`.
4. Com `rwnd = 0` o remetente **para** e envia **sondas de 1 byte** até receber um `rwnd` > 0 (evita travar).

**Controle de congestionamento (método e **todas as fases**):**
- Variáveis: `cwnd` (começa em 1 MSS) e `ssthresh`; janela efetiva `min(cwnd, rwnd)`; sinal = **perda** (timeout ou 3 ACKs duplicados).
1. **Slow start:** `cwnd` +1 MSS por ACK → **dobra a cada RTT** (exponencial) enquanto `cwnd < ssthresh`.
2. **Congestion avoidance:** ao atingir `ssthresh`, +1 MSS por RTT (**aumento aditivo**).
3. **3 ACKs duplicados:** **fast retransmit** do segmento perdido; `ssthresh = cwnd/2`; `cwnd = ssthresh` (**fast recovery**, Reno); segue em congestion avoidance.
4. **Timeout:** `ssthresh = cwnd/2`; `cwnd = 1 MSS`; **volta ao slow start**.
5. (Tahoe: qualquer perda → `cwnd = 1`.) O conjunto é o **AIMD** (dente de serra).
**Estude:** Transporte_do_Zero §9 (completo) · Gabarito A4, A5 · Temas T13, T14.

### 7. (1,0) TCP ocioso entre t1 e t2: vantagens e desvantagens de usar `cwnd` e `ssthresh` de t1; que alternativa?
**Raciocínio:** `cwnd` e `ssthresh` são "o que o TCP sabia da rede em t1". Depois de um longo silêncio, esse conhecimento pode estar **desatualizado**.
- **Vantagem de reutilizar:** se a rede continua igual, a conexão **retoma imediatamente** uma taxa alta, sem repassar pelo slow start.
- **Desvantagem:** a rede pode ter **mudado** (mais tráfego, outro caminho, menos banda), e os ACKs que "cadenciavam" o envio acabaram. Despejar de uma vez uma janela grande produz uma **rajada** que pode causar **congestionamento e perdas** para si e para os outros.
- **Alternativa recomendada:** manter o **`ssthresh`** (memória da capacidade estimada) e **reiniciar `cwnd` com valor pequeno** (1 MSS ou janela inicial), fazendo **slow start** até o `ssthresh` e depois **congestion avoidance**. Re‑sonda a rede com segurança e ainda recupera rápido, pois o slow start é exponencial (*slow‑start restart after idle*, RFC 5681).
**Estude:** Transporte_do_Zero §9.2.13 (E12) · Gabarito Tarefa TCP Q6.

### Comparação rápida P15 (1º sem.) × P15b (2º sem.)

| | P15 (1º sem.) | **P15b (2º sem.)** |
|---|---|---|
| Aplicações e protocolos | Q1 (5 apps) | **Q1 (3 apps)** |
| Seq/timers no rdt | — | **Q2** |
| UDP × TCP para o desenvolvedor | Q4 (transação rápida) | **Q3** |
| IP + porta; cliente × servidor; socket por cliente; Fig. 3.5 | Q2, Q3, Q5, Q6 | — |
| V/F do TCP | Q7 (5 itens, inclui SampleRTT) | **Q4 (5 itens, inclui slow start × rwnd)** |
| Seq/ACK + diagrama | Q8 (portas 302 → 80) | **Q5 (portas 3022 → 1234)** |
| Fluxo × congestionamento | Q9 | **Q6** |
| TCP ocioso | — | **Q7** |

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

## A8. TCP × UDP — por que dois protocolos *(Resumo §4, §7)*
- **TCP:** orientado a conexão, confiável, ordenado, controle de fluxo e congestionamento. Para quem **não tolera perda** (Web, e-mail, arquivos).
- **UDP:** sem conexão, sem retransmissão/ordem/controle de taxa, 8 B de cabeçalho. Para quem quer **baixa latência**, **tolera perdas** (VoIP, streaming, jogos), ou faz pouquíssimas trocas (DNS), ou implementa a própria confiabilidade (QUIC).
- Um único protocolo obrigaria todos a pagar o custo do TCP (atraso do handshake, retransmissões que atrasam voz ao vivo, redução de taxa por congestionamento) ou ninguém teria confiabilidade pronta. Ter os dois deixa a aplicação escolher o compromisso.


---

# Ver também (outros gabaritos desta pasta)

- [Lista de exercícios: revisão IP](Gabarito%20-%20Lista%20de%20exercícios_%20revisão%20IP.md)
- [ip.pdf (sub-redes)](Gabarito%20-%20ip.md)
- [Tarefa de revisão (CSMA/CD; hub × switch × roteador)](Gabarito%20-%20Tarefa%20de%20revisão.md)
- [Tarefa: ARP](Gabarito%20-%20Tarefa_%20ARP.md)
- [Tarefa: cálculo de melhor caminho (Dijkstra)](Gabarito%20-%20Tarefa_%20cálculo%20de%20melhor%20caminho.md)
- [2ª avaliação (CSR30) de 04/07/2019 — enunciado (prova2a-exemplo)](Gabarito%20-%20prova2a-exemplo.md)
- [prova2-2015 (1º sem. — conteúdo da P1)](Gabarito%20-%20prova2-2015.md)
