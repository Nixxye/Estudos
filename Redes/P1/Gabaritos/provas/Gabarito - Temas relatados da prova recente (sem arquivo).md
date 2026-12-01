# Gabarito — Temas relatados de uma prova recente (sem arquivo)

> **Documento:** `(relato do aluno)`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

> **Sobre este arquivo:** não há arquivo de prova; são os **temas relatados** de uma prova recente (SPF/DKIM/DMARC, piggybacking, V/F clássicos). Os enunciados exatos não foram fornecidos; as afirmações de piggybacking foram reconstruídas.

### J1. Associar **SPF, DKIM e DMARC** às suas explicações
**Contexto (A3 s.17–18):** o SMTP original não verifica se quem envia está autorizado a falar em nome do domínio (**spoofing**). As defesas usam o **DNS** (registros **TXT**).

| Mecanismo | O que é | Como funciona | O que protege |
|---|---|---|---|
| **SPF** (*Sender Policy Framework*) | **lista de IPs/servidores autorizados** a enviar e‑mail do domínio | registro TXT no DNS; o destino compara o **IP do remetente** com a lista | **origem** (evita spoofing direto) |
| **DKIM** (*DomainKeys Identified Mail*) | **assinatura digital** do e‑mail | o remetente assina; o destino obtém a **chave pública no DNS** e valida | **integridade** (não foi alterado) e autenticidade do domínio |
| **DMARC** (*Domain‑based Message Authentication, Reporting and Conformance*) | **política** do domínio sobre **o que fazer** se SPF/DKIM falharem | usa SPF + DKIM; instrui o destino: **none** (só observar), **quarantine** (reter), **reject** (bloquear) e pede relatórios | decide a **ação** |
**Mnemônico:** **S**PF = "**S**ervidores autorizados" · **D**KIM = "**D**igital (assinatura)" · **D**MARC = "**D**ecisão (política)".
**Estude:** Resumo §3.1; Gabarito Temas **T26**.

### J2. **Piggybacking** — V/F (enunciados exatos desconhecidos; abaixo os itens típicos e as respostas)
**Definição:** **piggybacking** ("pegar carona") é enviar o **ACK dentro de um segmento de dados** que já seria enviado no sentido contrário, em vez de gastar um segmento separado só para o ACK. Exemplo do slide (Telnet): o usuário digita `C` (A→B, `Seq=42, ACK=79`); o servidor devolve o eco e confirma no mesmo segmento (`Seq=79, ACK=43, dado='C'`).

| Afirmação | Gabarito | Por quê |
|---|---|---|
| Piggybacking é enviar o ACK **junto com dados** do sentido contrário | **V** | definição |
| Reduz o **número de segmentos** e o overhead | **V** | evita segmento vazio |
| Em TCP o piggybacking é **obrigatório** (ACK só pode ir em segmento de dados) | **F** | sem dados, o TCP envia **segmento só de ACK** (P15 Q7a, P15b Q4a) |
| Só é possível se o **receptor tiver dados** a enviar naquele momento | **V** (para haver carona) | senão, ACK puro |
| O ACK "de carona" usa o **campo ACK** do cabeçalho com a flag **ACK = 1** | **V** | todo segmento TCP pode confirmar |
| Existe no **UDP** | **F** | UDP não tem ACKs |
| Para aumentar as chances de carona, o receptor pode **atrasar o ACK** (até 500 ms) | **V** | ACK atrasado (A5 s.20) |
**Estude:** Transporte_do_Zero §7.3; Temas **T27**.

### J6. V/F clássicos
Os "V/F clássicos" desta prova seguem o **mesmo repertório** de P13 Q8, P15 Q7, P15b Q4, TT Q3 e PR1 Q2/Q4/Q5/Q6: (a) `rwnd` varia; (b) bytes não reconhecidos ≤ buffer; (c) ACK ≠ Seq + len do mesmo segmento; (d) slow start × `rwnd`; (e) `ssthresh = cwnd/2`; (f) piggybacking; (g) UDP sem fluxo/congestionamento. Veja a tabela de **T12** nos Temas.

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

- [Lista de exercícios (revisão)](../Gabarito%20-%20Lista%20de%20exercícios%20(revisão).md)
- [questoes-TCP](../Gabarito%20-%20questoes-TCP.md)
- [Wireshark_TCP_v8.0](../Gabarito%20-%20Wireshark_TCP_v8.0.md)
- [Lista de questões de provas anteriores](Gabarito%20-%20Lista%20de%20questões%20de%20provas%20anteriores.md)
- [prova1-2013](Gabarito%20-%20prova1-2013.md)
- [provaOral2014](Gabarito%20-%20provaOral2014.md)
- [prova2-2015 (1º sem.)](Gabarito%20-%20prova2-2015.md)
- [prova2-2o2015 (2º sem.)](Gabarito%20-%20prova2-2o2015.md)
