# Gabarito — Wireshark Lab: TCP v8.0

> **Documento:** `Exercícios/Wireshark_TCP_v8.0.pdf`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

O lab usa o trace **`tcp-ethereal-trace-1`** (150 KB de *Alice no País das Maravilhas* enviados por **HTTP POST** a `gaia.cs.umass.edu`). O arquivo não está na pasta; abaixo: **método** (o que olhar no Wireshark e por quê) e **valores do trace padrão**. ⚠️ Os números abaixo são os do trace público conhecido — confirme no seu arquivo (e no seu próprio trace os números serão outros, mas o método é o mesmo).

**Preparação:** filtro `tcp`; para ver segmentos TCP em vez de HTTP, *Analyze → Enabled Protocols* desmarque HTTP. Para ver números absolutos, *Edit → Preferences → Protocols → TCP* desmarque "relative sequence numbers" (por padrão o Wireshark mostra seq **relativo**, 0 = SYN).

| # | Pergunta | Como achar e interpretar | Valor (trace padrão) |
|---|---|---|---|
| 1 | IP e porta do cliente | Selecione um segmento do POST/dados → Internet Protocol (Src) e TCP (Src Port). É a porta **efêmera** do cliente. | **192.168.1.102**, porta **1161** |
| 2 | IP e porta do servidor | Mesmo segmento, campos Destination / Dst Port. Servidor Web = porta 80. | **128.119.245.12**, porta **80** |
| 3 | (seu trace) IP/porta | Idem, no seu arquivo; porta de origem alta (49152–65535 em geral) | — |
| 4 | Seq do SYN e o que o identifica | 1º segmento da conexão. Flags: **SYN = 1, ACK = 0**. Seq = ISN do cliente (relativo 0). | seq **0** |
| 5 | Seq do SYN-ACK, valor do ACK, como foi determinado, identificação | Servidor tem seu próprio ISN (y). `ACK = ISN_cliente + 1` (o servidor confirma "recebi seu SYN, espero o byte x+1"). Flags: **SYN = 1 e ACK = 1**. | seq 0 (relativo), ACK **1** |
| 6 | Seq do segmento com o POST | Procure "POST" no painel de bytes (o 1º segmento de dados). | seq relativo **1** |
| 7 | Seis primeiros segmentos: seq, instantes, RTT, EstimatedRTT | Para cada segmento: `t_envio`; ACK correspondente é o que tem `ack = seq + len`; `RTT = t_ack − t_envio`. `Est₁ = RTT₁`; depois `Est = 0,875·Est + 0,125·RTT`. Gráfico: *Statistics → TCP Stream Graph → Round Trip Time*. | seqs **1, 566, 2026, 3486, 4946, 6406**; RTT ≈ 0,0275 · 0,0356 · 0,0701 · 0,1144 · 0,1399 · 0,1896 s; Est ≈ 0,0275 · 0,0285 · 0,0337 · 0,0438 · 0,0558 · 0,0725 s |
| 8 | Tamanho dos 6 primeiros segmentos | Campo *TCP Segment Len*. O 1º contém o cabeçalho HTTP do POST (menor); os demais enchem o MSS (1460 = 1500 de MTU Ethernet − 40 de cabeçalhos IP+TCP). | **565**, 1460, 1460, 1460, 1460, 1460 B |
| 9 | Menor `rwnd` anunciado; o receptor limita o remetente? | Veja o campo *Window size* nos segmentos **vindos do servidor**; o mínimo costuma estar no 1º ACK. Se a janela anunciada é sempre maior que os bytes em voo, o controle de fluxo não freia. | mínimo **5840 B**; **não** limita (a janela cresce) |
| 10 | Há retransmissões? | No gráfico Time-Sequence (Stevens) uma retransmissão aparece como seq que **volta** no tempo; ou use o filtro `tcp.analysis.retransmission`; ou compare seq no tempo — se cresce sempre, não há. | **não há** |
| 11 | Quanto o receptor reconhece por ACK? ACK a cada dois segmentos? | Diferença entre ACKs consecutivos: 1460 B é um segmento; **2920 B** (2×1460) indica um ACK para dois segmentos — ACK atrasado (Tabela 3.2 do livro). | tipicamente 1460; há casos de 2920 |
| 12 | Vazão da conexão | `vazão = bytes transferidos / tempo`. Bytes = (seq do último ACK) − (seq do 1º byte); tempo = t(último ACK) − t(1º segmento). | ≈ 164 KB ÷ ≈ 5,5 s ≈ **30 KB/s** (≈ 0,24 Mbps) |
| 13 | Slow start × congestion avoidance no gráfico Stevens | **Slow start:** no início, a quantidade de segmentos por *rajada* (degrau) dobra a cada RTT → curva convexa (exponencial). **Congestion avoidance:** depois o crescimento é aproximadamente linear (+1 segmento por RTT). Diferenças do ideal: ACKs atrasados fazem o SS crescer menos que 2×; o formato "degraus" é afetado pela taxa do link de acesso; o MSS/segmento nem sempre é cheio; e a fase de CA é irregular/ruidosa; o `ssthresh` não aparece no trace. | SS nos ~primeiros 0,3 s, depois CA |
| 14 | Repetir 7–13 no seu trace | mesmo método | — |

---

# Ver também (outros gabaritos desta pasta)

- [Lista de exercícios (revisão)](Gabarito%20-%20Lista%20de%20exercícios%20(revisão).md)
- [questoes-TCP](Gabarito%20-%20questoes-TCP.md)
- [Lista de questões de provas anteriores](provas/Gabarito%20-%20Lista%20de%20questões%20de%20provas%20anteriores.md)
- [prova1-2013](provas/Gabarito%20-%20prova1-2013.md)
- [provaOral2014](provas/Gabarito%20-%20provaOral2014.md)
- [prova2-2015 (1º sem.)](provas/Gabarito%20-%20prova2-2015.md)
- [prova2-2o2015 (2º sem.)](provas/Gabarito%20-%20prova2-2o2015.md)
