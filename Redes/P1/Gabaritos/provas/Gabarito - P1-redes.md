# Gabarito — P1-redes.pdf (respostas manuscritas das questões 5, 6 e 7)

> **Documento:** `Exercícios/provas/P1-redes.pdf`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

> **Sobre este arquivo:** a folha manuscrita traz as respostas das questões **5, 6 e 7** de uma P1 recente. Os enunciados completos não aparecem no PDF; foram inferidos a partir das respostas (C-S × P2P; DNS com raiz iterativa; seq/ACK + controle de fluxo).

### J4. **Cliente‑servidor × P2P:** por que distribuir um arquivo enorme a 1000 clientes "colapsa" no C‑S e escala no P2P
**Fórmulas (A3 s.32–35):** `F` = tamanho do arquivo; `N` = clientes; `u_s` = upload do servidor; `d_min` = download do pior cliente; `uᵢ` = upload de cada peer.
```
Cliente‑servidor:  D_cs  ≥ max{ N·F/u_s ,  F/d_min }
P2P:               D_p2p ≥ max{ F/u_s ,  F/d_min ,  N·F/(u_s + Σuᵢ) }
```
**Por que colapsa no C‑S:** o servidor precisa enviar **N cópias inteiras** do arquivo pelo seu único link de upload → o tempo `N·F/u_s` **cresce linearmente com N** (e o servidor é gargalo e ponto único de falha).
**Por que escala no P2P:** cada cliente que baixa **também envia** (`uᵢ`) aos outros; a cada novo peer, **cresce a demanda, mas também a oferta** (Σuᵢ aumenta com N). No 3º termo, o numerador e o denominador crescem juntos → o tempo **estabiliza** (limitado por `F/d_min`).

**Com números** (parâmetros do slide: `u_s = 30 Mbps`, `d_min = 2 Mbps`, `uᵢ = 0,3 Mbps`; **a prova dá os seus próprios valores**):

| Arquivo | Cliente‑servidor (N = 1000) | P2P (N = 1000) |
|---|---|---|
| **F = 15 Gbit** (slide) | `1000·15e9/30e6 = 500 000 s` ≈ **138,8 h** (≈ 6 dias) | `max{500 s; 7500 s; 1000·15e9/330e6 = 45 454 s}` ≈ **12,6 h** |
| **F = 15 GB = 120 Gbit** | `1000·120e9/30e6 = 4 000 000 s` ≈ **1111 h** (≈ 46 dias) | `max{4000 s; 60 000 s; 363 636 s}` ≈ **101 h** (≈ 4 dias) |
**Atenção às unidades:** **GB (bytes) × 8 = Gb (bits)**; Mbps = 10⁶ bits/s. Se o enunciado diz "15 000 gigas", verifique se é Gbit ou GB e converta; a **fórmula** é a mesma.
**Resposta manuscrita do aluno** ("A arquitetura cliente‑servidor colapsaria … porque o tempo de entrega cresce linearmente com a demanda. Já na P2P, os clientes passam a atuar também como servidores, fazendo com que a capacidade total de distribuição cresça organicamente, tornando o desempenho escalável") **está correta**; para nota máxima, cite a **fórmula**/números e o termo `N·F/u_s`.
**Estude:** Resumo §3.3; Temas **T30**.

### J3. **DNS: funcionamento iterativo dos servidores raiz**
**Pergunta:** explicar o funcionamento iterativo nos servidores raiz (e por que).
**Resposta completa:**
- Os **servidores raiz têm a recursão desativada**. Quando o **DNS local** pergunta "qual o IP de `www.utfpr.edu.br`?", a raiz **não resolve**: responde com uma **referência** — os **NS (e os IPs) dos servidores do TLD `.br`**. O DNS local, então, **faz a próxima pergunta por conta própria** ao TLD, que devolve uma nova referência (os NS do **autoritativo** `utfpr.edu.br`), e o DNS local pergunta ao autoritativo, que dá o **IP final**. Em seguida o DNS local **responde ao host** e guarda tudo em **cache** (TTL).
- **Por que iterativa na raiz:** a raiz recebe consultas do **mundo inteiro**; resolver tudo (recursão) **sobrecarregaria o topo** da árvore e facilitaria **DDoS**. Na iterativa **a raiz "apenas indica o caminho"** e **o DNS local faz o trabalho**.
- **O cache protege ainda mais a raiz:** depois que o DNS local aprende o NS do `.br`, **nem consulta a raiz de novo** (TTL longo).
- A raiz é formada por **13 identificadores lógicos (A–M)**, cada um uma rede **anycast** com mais de 1600 instâncias (resiliência).
**A resposta manuscrita do aluno** ("Com a desativação das consultas recursivas no servidor raiz, o DNS local assume a carga de realizar as consultas iterativas. Para impedir o colapso, ele usa o cache DNS…") **está correta**; para nota máxima acrescente a referência ao TLD/autoritativo e o motivo (carga/DDoS).
**Estude:** DNS_a_Fundo §3, §6–§8; Temas T8, **T31**.

### J5. **ACK a partir de número de sequência e quantidade de dados**
**Pergunta típica (a resposta manuscrita mostra o enunciado implícito):** *segmento de 500 bytes iniciando em 1000 → qual o ACK do servidor?*
**Resposta:** os dados ocupam os bytes **1000 a 1499** (1000 + 500 − 1). O servidor responde **`ACK = 1500`**: o **próximo byte que espera receber** (ACK cumulativo = `Seq + nº de bytes`, se o segmento chegou em ordem).
**Complementos que valem pontos:**
- Se um segmento **anterior** faltasse (ex.: o de seq 500), o ACK continuaria **500** (duplicado): só confirma até onde há dados **contíguos**.
- **Controle de fluxo:** se o servidor for lento, o `rwnd` (no cabeçalho dos ACKs) cai; com `rwnd = 0` o remetente **para** (sondas de 1 byte).
**A resposta manuscrita** ("os dados ocuparão as posições até 1499, então o servidor responderá com um ACK 1500, indicando o próximo byte que espera receber. No caso do servidor ser muito lento, ele utilizará o mecanismo de Controle de Fluxo para informar ao cliente o espaço livre em seu buffer por meio da Janela de Recepção (rwnd) no cabeçalho TCP, forçando o emissor a cessar o envio caso o valor da rwnd seja zero") **está completa e correta**.
**Estude:** Transporte_do_Zero §7.1–7.2; Resumo §8.1; Temas T11.

---

# Anexo — respostas-modelo citadas acima

## A3. Funcionamento geral do TCP *(Resumo §5)*

O IP entrega pacotes "no melhor esforço" (pode perder, duplicar, reordenar). O TCP, **só nos hosts**, transforma isso num **fluxo de bytes confiável, ordenado, bidirecional**.

**1. Conexão.** *Handshake de 3 vias*: cliente → `SYN, seq=x`; servidor → `SYN+ACK, seq=y, ack=x+1`; cliente → `ACK, ack=y+1` (pode já levar dados). Sincroniza os números de sequência iniciais e só no 3º passo o servidor consolida o estado (o de 2 vias falha por conexões meio-abertas). Encerramento: cada lado envia `FIN` e recebe `ACK`; o lado que fecha por último fica em `TIME_WAIT` (2·MSL).

**2. Confiabilidade.**
- Cada **byte** é numerado. `Seq` = nº do 1º byte do segmento. `ACK` = nº do **próximo byte esperado** (cumulativo).
- Remetente: **pipelining** (vários segmentos em voo) e **um único timer** para o segmento mais antigo sem ACK.
- Retransmissão por **timeout** (só o mais antigo) ou por **3 ACKs duplicados** (*fast retransmit*, antes do timeout).
- `TimeoutInterval = EstimatedRTT + 4·DevRTT`; em timeout o intervalo dobra.
- Receptor: ACK atrasado (≤500 ms) para segmento em ordem; ACK imediato para fora de ordem (duplicado); ACK cumulativo.

**3. Controle de fluxo:** `rwnd` (A4). **4. Controle de congestionamento:** `cwnd` (A4/A5). Remetente envia no máximo `min(cwnd, rwnd)`.

**5. Detalhes:** segmento tem cabeçalho de 20–60 B (portas, seq, ack, flags SYN/ACK/FIN/RST, rwnd, checksum); MSS = máx. de dados por segmento; full duplex; ponto-a-ponto (sem multicast).

**Resposta para escrever na prova (síntese):** TCP é orientado a conexão (handshake de 3 vias), confiável e ordenado: numera bytes, usa ACKs cumulativos, timer e retransmissão (timeout ou 3 dups), com timeout adaptativo; faz controle de fluxo (rwnd) e de congestionamento (cwnd: slow start, congestion avoidance, fast retransmit/recovery); fecha com FIN/ACK em cada sentido.


---

# Ver também (outros gabaritos desta pasta)

- [Lista de exercícios (revisão)](../Gabarito%20-%20Lista%20de%20exercícios%20(revisão).md)
- [questoes-TCP](../Gabarito%20-%20questoes-TCP.md)
- [Wireshark_TCP_v8.0](../Gabarito%20-%20Wireshark_TCP_v8.0.md)
- [Lista de questões de provas anteriores](Gabarito%20-%20Lista%20de%20questões%20de%20provas%20anteriores.md)
- [prova1-2013](Gabarito%20-%20prova1-2013.md)
- [provaOral2014](Gabarito%20-%20provaOral2014.md)
- [prova2-2015 (1º sem.)](Gabarito%20-%20prova2-2015.md)
- [prova2-2o2015 (2º sem.)](Gabarito%20-%20prova2-2o2015.md)
