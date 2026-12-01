# Gabarito — Tarefa: questões TCP

> **Documento:** `Exercícios/questoes-TCP.pdf`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

### Q1 — B recebeu até 126; A envia 80 B (seq 127; porta origem 302, destino 80) e 40 B
**a)** Seg 2: **seq = 127 + 80 = 207**; porta origem **302**; destino **80**.
**b)** ACK do 1º (chega antes): **207**; porta origem **80**; destino **302**.
**c)** 2º chega antes do 1º: B continua esperando o byte 127 ⇒ **ACK = 127**. (Esse ACK duplicado é o que dispara o fast retransmit quando se acumulam 3.)
**d)** Diagrama (1º ACK perdido; 2º ACK chega após o timeout do 1º):
```
   Host A                                          Host B
     |--- Seq=127, 80 bytes ------------------------>|  ACK=207
     |--- Seq=207, 40 bytes ------------------------>|  ACK=247
     |      X <----------- ACK=207 -----------------|  (perdido)
  TIMEOUT seg 1                                      |
     |--- Seq=127, 80 bytes (retrans.) ------------->|
     |<----------------- ACK=247 --------------------|  (chega; cumulativo; A: SendBase=247)
     |<----------------- ACK=247 --------------------|  (resposta à duplicata; A ignora)
```
Segmentos: (127, 80 B), (207, 40 B), (127, 80 B); ACKs: 207 (perdido), 247, 247.

### Q2 — Enlace 100 Mbps; A escreve no socket a até 120 Mbps; B lê o buffer a 50 Mbps. Efeito do controle de fluxo?
**Raciocínio, em etapas.**
1. O enlace entrega até 100 Mbps ao TCP de B, mas a aplicação em B só consome 50 Mbps. O excedente se acumula no **buffer de recepção**.
2. `rwnd = RcvBuffer − dados no buffer` vai **diminuindo** e é informado a A nos ACKs.
3. Quando `rwnd` chega a 0, A tem de **parar** (só sondas de 1 byte). Cada vez que B lê dados, `rwnd` sobe e A pode enviar mais.
4. Em regime, A só consegue enviar o equivalente ao que B drena: **≈ 50 Mbps** (e não 100 nem 120).
5. Os 70 Mbps que a aplicação em A tentaria enviar além disso ficam retidos no **buffer de envio** de A, bloqueando o `send()` da aplicação. Sem controle de fluxo o buffer de B estouraria, causando perdas e retransmissões inúteis.
**Resposta:** o controle de fluxo regula A para a velocidade de leitura de B (~50 Mbps); o enlace de 100 Mbps fica subutilizado e a aplicação em A é desacelerada. **Estude:** Resumo §5.6, §8.5.

### Q3 — Verdadeiro/falso com justificativa
Mesmas cinco afirmações da [Prova 2013, Q8](provas/Gabarito%20-%20prova1-2013.md). Resumo:
1. **V** — `LastByteSent − LastByteAcked ≤ rwnd ≤ RcvBuffer`.
2. **V** — campo `rwnd` de 16 bits no cabeçalho TCP.
3. **V** ⚠️ — demonstração em [Prova 2013, Q8(c)](provas/Gabarito%20-%20prova1-2013.md). (Se considerada falsa: depende do histórico de E e D.)
4. **F** — o ACK do segmento refere-se aos dados na direção oposta; 42 é o ACK de B ao receber esse segmento.
5. **F** — `ssthresh = cwnd/2` (cwnd no instante da perda), não metade do ssthresh anterior; e `cwnd = 1 MSS`.

### Q4 — A envia 3 segmentos seq 1400, 1900, 2000. Quantos dados cada? Qual o ACK de cada?
**Raciocínio.** O tamanho do segmento é a diferença entre o seq dele e o do próximo; o ACK é o seq do próximo byte esperado (o início do segmento seguinte) quando chegam em ordem.

| Segmento | Seq | Bytes | ACK que o reconhece |
|---|---|---|---|
| 1 | 1400 | 1900 − 1400 = **500** | **1900** |
| 2 | 1900 | 2000 − 1900 = **100** | **2000** |
| 3 | 2000 | **não dá para saber** (não há um 4º seq) | **2000 + L** (L = tamanho do 3º) |
Se o 1º se perdesse, o ACK ao receber o 2º ou o 3º seria **1400** (duplicado).

### Q5 — Fluxo × congestionamento, em detalhes, incluindo todas as fases → **A4** + **A5**
"Todas as fases" = slow start → congestion avoidance → (3 dups) fast retransmit/fast recovery → (timeout) volta ao slow start com `cwnd=1`. Cite Tahoe × Reno.

### Q6 — Remetente fica ocioso em t1 e volta em t2. Vantagens/desvantagens de reutilizar cwnd e ssthresh de t1? Alternativa?
**Raciocínio.** `cwnd` e `ssthresh` são "o que o TCP sabia da rede em t1". Depois de um longo silêncio:
- **Vantagem de reutilizar:** se a rede é a mesma, retoma **na hora** a taxa alta, sem passar pelo slow start (mais vazão, menos latência no recomeço).
- **Desvantagem:** a rede pode ter **mudado** (mais tráfego, outro caminho, banda menor); e, como o fluxo de ACKs parou, não há mais "relógio". Enviar de uma vez uma janela grande produz uma **rajada** que pode causar **congestionamento e perdas** (para si e para os outros).
- **Alternativa recomendada:** manter o **`ssthresh`** (memória da capacidade estimada) mas **reiniciar `cwnd` com valor pequeno** (1 MSS ou janela inicial) e fazer slow start até o ssthresh, depois congestion avoidance — "slow-start restart after idle" (RFC 5681/2861). Assim re-sonda a rede com segurança e ainda sobe rápido, pois o slow start é exponencial.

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


---

# Ver também (outros gabaritos desta pasta)

- [Lista de exercícios (revisão)](Gabarito%20-%20Lista%20de%20exercícios%20(revisão).md)
- [Wireshark_TCP_v8.0](Gabarito%20-%20Wireshark_TCP_v8.0.md)
- [Lista de questões de provas anteriores](provas/Gabarito%20-%20Lista%20de%20questões%20de%20provas%20anteriores.md)
- [prova1-2013](provas/Gabarito%20-%20prova1-2013.md)
- [provaOral2014](provas/Gabarito%20-%20provaOral2014.md)
- [prova2-2015 (1º sem.)](provas/Gabarito%20-%20prova2-2015.md)
- [prova2-2o2015 (2º sem.)](provas/Gabarito%20-%20prova2-2o2015.md)
