# Gabarito — Lista de exercícios (revisão) — rdt

> **Documento:** `Exercícios/Lista de exercícios (revisão).pdf`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

### Questão 1 — Pesquisar e descrever Bit Alternante, GBN e Repetição Seletiva
**O que testa:** domínio dos mecanismos de rdt e suas diferenças.
**Resposta:** descrição completa em **A6**, incluindo a tabela comparativa. Para estudar, siga a evolução rdt 1.0 → 3.0 (Resumo §4.4): 1.0 canal perfeito → 2.0 erros de bit (checksum + ACK/NAK) → 2.1 ACK/NAK corrompidos (nº de seq 0/1) → 2.2 sem NAK (ACK com nº de seq) → 3.0 perdas (timer) → pipelining (GBN/SR) para melhorar a utilização.
**Erro comum:** descrever GBN com ACKs individuais (são **cumulativos**) ou SR com timer único (é **um por pacote**).

### Questão 2 — Verdadeiro ou Falso (justifique nos dois casos)

#### a) SR: o remetente pode receber ACK de um pacote fora de sua janela? → **VERDADEIRO**
**Raciocínio.** A janela do remetente só anda para frente quando chegam ACKs. ACKs são mensagens que viajam pela rede e podem ser atrasados; além disso o receptor *reenvia* ACK para duplicatas. Logo um ACK velho pode chegar depois que a janela já passou dele.
**Cenário (N = 3).**
1. t0: emissor envia 1, 2, 3. Janela = {1,2,3}.
2. t1: receptor recebe e envia ACK 1, 2, 3 (e desliza sua janela).
3. t2: os ACKs demoram; o **timer estoura**: emissor reenvia 1, 2, 3.
4. t3: o receptor recebe as duplicatas (estão em `[rcv_base−N, rcv_base−1]`) e **reenvia ACK 1, 2, 3** (obrigatório em SR).
5. t4: chegam os ACKs da 1ª rodada → janela do emissor passa para {4,5,6}.
6. t5: chegam os ACKs da 2ª rodada (1, 2, 3): **referem-se a pacotes anteriores à janela** {4,5,6}.
**Resposta:** Verdadeiro; ACKs atrasados/duplicados de retransmissões podem chegar depois que a janela deslizou.

#### b) GBN: idem → **VERDADEIRO**
Mesmo cenário: o receptor GBN reenvia o ACK do último pacote em ordem sempre que recebe duplicatas/pacotes fora de ordem; esses ACKs cumulativos atrasados chegam com número menor que `base` — fora da janela.

#### c) Bit alternante = SR com janelas de tamanho 1? → **VERDADEIRO**
**Raciocínio, ponto a ponto.** Com N = 1 no SR: o emissor envia 1 pacote e espera o ACK **desse** pacote (ACK individual); há 1 timer (um só pacote em voo); timeout reenvia aquele pacote; o receptor aceita apenas o pacote esperado, entrega, ACK; duplicata → reenvia ACK. Numeração: o espaço mínimo exigido é 2N = 2 números → **0 e 1**. É exatamente o rdt 3.0.

#### d) Bit alternante = GBN com janelas de tamanho 1? → **VERDADEIRO**
Com N = 1 no GBN: 1 pacote em voo, 1 timer, ACK cumulativo = ACK do único pacote, timeout reenvia "toda a janela" = 1 pacote; receptor descarta o que não é o esperado e reenvia o último ACK. Numeração: 2^k−1 ≥ N → 1 bit basta. Também é o bit alternante.
**Moral:** com janela 1 as três estratégias coincidem; as diferenças só aparecem com N > 1.

---

# Anexo — respostas-modelo citadas acima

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


---

# Ver também (outros gabaritos desta pasta)

- [questoes-TCP](Gabarito%20-%20questoes-TCP.md)
- [Wireshark_TCP_v8.0](Gabarito%20-%20Wireshark_TCP_v8.0.md)
- [Lista de questões de provas anteriores](provas/Gabarito%20-%20Lista%20de%20questões%20de%20provas%20anteriores.md)
- [prova1-2013](provas/Gabarito%20-%20prova1-2013.md)
- [provaOral2014](provas/Gabarito%20-%20provaOral2014.md)
- [prova2-2015 (1º sem.)](provas/Gabarito%20-%20prova2-2015.md)
- [prova2-2o2015 (2º sem.)](provas/Gabarito%20-%20prova2-2o2015.md)
