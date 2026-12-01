# Gabarito — Prova recente (foto 2: questões 6 a 8)

> **Documento:** `Exercícios/provas/WhatsApp Image 2026-10-08 at 11.21.27.jpeg`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> Esta é a **prova recente corrigida à mão**; a nota e as marcas de correção ajudam a inferir o gabarito do professor (as inferências estão sinalizadas com ⚠️).
> As questões **1 a 5** estão na foto anterior: [gabarito da foto 1](Gabarito%20-%20WhatsApp%20Image%202026-10-08%20at%2011.21.26%20(questões%201%20a%205).md).
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

> **Fonte:** duas fotos de uma P1 **corrigida à mão** (questões 1 a 8). Não há data nem gabarito oficial, mas as **marcas de correção e as notas** nas margens ajudam a **inferir o gabarito do professor**. Onde a resposta vem de uma inferência (e não de uma marca explícita) está sinalizado com ⚠️.
> **Formato:** estilo **múltipla escolha e V/F**, com **uma questão de gráfico** (cwnd). É um estilo mais **objetivo e atual** que as provas de 2013–2015: cobre **os mesmos conceitos**, mas em afirmações para julgar.
> **Notas lidas na prova:** Q1 = 1,6 · Q4 = 1 · Q5 = 0,5 · Q6 = 1 · Q7 = 1 · Q8 = 1,5.

### Q6. **Controle de fluxo** (V/F — 1 ponto; nota 1: V, V, F, V)

| # | Afirmação | Gabarito | Justificativa |
|---|---|---|---|
| 1 | Objetivo: impedir que o transmissor envie mais rápido do que o receptor consegue processar, evitando **overflow do buffer de recepção** | **V** | definição |
| 2 | É implementado pelo **receptor**, que informa o espaço de buffer disponível no campo **Janela de Recepção (`rwnd`)** do cabeçalho TCP | **V** | `rwnd = RcvBuffer − dados no buffer` |
| 3 | Para se adaptar à rede (perda e latência), o controle de fluxo usa o **Slow Start** para aumentar a taxa | **F** | **slow start é do controle de congestionamento** (`cwnd`), não do fluxo |
| 4 | Se o receptor anuncia **`rwnd = 0`**, o transmissor deve **parar completamente** o envio de novos dados até a janela ser reaberta | **V** | o remetente para; só manda **sondas de 1 byte** para saber quando reabre |
**Nota sobre o item 4:** o professor aceitou **V**. A nuance (que não torna o item falso): ele para os **dados novos**, mas continua enviando **sondas de 1 byte** para receber um `rwnd` atualizado e não travar.
**Estude:** Transporte_do_Zero §9.1; Temas T13, T20.

### Q7. Servidor A transfere arquivo grande para B; **rwnd = 32** segmentos e **cwnd = 22** segmentos. Quantos segmentos A pode enviar e o que está limitando? (1 ponto)
**Raciocínio:** janela efetiva = **`min(cwnd, rwnd)`** = min(22, 32) = **22**. Quem limita é a **menor**: a `cwnd`. O **objetivo da `cwnd`** é **evitar o congestionamento da rede** (o da `rwnd` seria proteger o buffer do receptor).
**Resposta correta: (b)** *"22 segmentos. O objetivo principal da cwnd (fator limitante) é evitar o congestionamento da rede."*
Descarte: (a) e (c) dizem 32 (usam o maior valor); (d) acerta 22 mas atribui à `cwnd` o objetivo do `rwnd` (esgotamento do buffer).
**Truque:** número = o menor dos dois; objetivo = o da variável que for menor.
**Estude:** Transporte_do_Zero §9.2.10; Temas **T29**.

### Q8. **Gráfico da `cwnd`** (TCP Reno), rodadas 0 a 26 (2 pontos; nota 1,5)
**Como ler o gráfico (valores aproximados):**

| Rodadas | O que acontece | `cwnd` |
|---|---|---|
| 1 a 6 | subida **exponencial** (1, 2, 4, 8, 16, 32) | **Slow Start**; ao chegar em 32 (= `ssthresh` inicial) muda de fase |
| 6 a 16 | subida **linear** (+1 por rodada) | **Congestion Avoidance**, até ≈ **42** |
| **16** | **queda para ≈ 24** (aprox. metade) e **continua subindo linearmente** | **evento de perda** |
| 17 a 22 | subida linear a partir de ≈ 24 | Congestion Avoidance, até ≈ 29 |
| **22 → 23** | **queda para 1** | **evento de perda (timeout)** |
| 23 a 26 | 1, 2, 4, 8 (**exponencial**) | Slow Start de novo |

**8.1 Períodos** (o aluno acertou):
- **a) Slow Start:** rodadas **1 a 6** e **23 a 26**.
- **b) Congestion Avoidance:** rodadas **6 a 16** e **17 a 22**.

**8.2 (a) Mecanismo de detecção de perda na 16ª rodada → TRÊS ACKs DUPLICADOS** (o aluno errou: disse Timeout).
*Explicação a partir do gráfico:* após a perda, a `cwnd` cai **só até cerca de metade** (de ≈ 42 para ≈ 24) e **continua crescendo linearmente** — comportamento do **fast recovery do Reno** (volta a Congestion Avoidance). **Se fosse timeout**, a `cwnd` cairia a **1 MSS** e a conexão voltaria ao **Slow Start** (crescimento exponencial a partir de 1). Isso é exatamente o que se vê na **22ª rodada** (cai a 1; depois 1, 2, 4, 8), a qual **sim** foi timeout. A queda "grande" que o aluno viu confundiu **tamanho da queda** com **timeout**: o timeout é o que **zera** a janela, não o que a reduz "bastante".
*(Nota: o valor ≈ 24 = 21 + 3 corresponde à versão do livro, `cwnd = ssthresh + 3·MSS`; nos slides, `cwnd = ssthresh`.)*

**8.2 (b) `ssthresh` para a 18ª rodada = 42/2 = 21.** Na perda por 3 dups, `ssthresh = cwnd/2`, com a `cwnd` no momento da perda (≈ 42). O valor continua **21 até a próxima perda** (rodada 22). (O aluno respondeu 21; a marca na prova indica que foi aceito.)

**8.3 O `ssthresh` se altera até a 24ª rodada? Por quê?** (o aluno errou)
**Sim, mas SÓ nos eventos de perda — não cresce em slow start nem em congestion avoidance.**
- **Início:** `ssthresh` ≈ **32** (a mudança de slow start para CA ocorre quando a `cwnd` atinge 32).
- **Rodada 16 (3 dups):** `ssthresh = 42/2 =` **21**.
- **Rodada 22 (timeout):** `ssthresh = cwnd/2 = 29/2 ≈` **14–15**; `cwnd = 1`.
- **Até a 24ª rodada** o valor é ≈ 14–15 (a `cwnd` está em slow start: 1, 2).
O erro do aluno foi dizer que "em slow start o `ssthresh` duplica e em CA sobe de 1 em 1": **isso é a `cwnd`, não o `ssthresh`**. O `ssthresh` só é **recalculado na perda**.

**8.4 Ao final da 26ª rodada chegam 3 ACKs duplicados. Novos `ssthresh` e `cwnd`?** (o aluno errou; a correção do professor está escrita na prova)
`cwnd ≈ 8` no fim da rodada 26 → **`ssthresh = 8/2 = 4`** e **`cwnd = 4`** (correção na prova: *"8/2 = 4, cwnd e ssthresh = 4"*). O aluno havia **dobrado** em vez de dividir. Entra em **Congestion Avoidance** (linear: 4, 5, 6…).
*(Pela versão do livro, `cwnd = ssthresh + 3 = 7`; o professor usou a dos slides: `cwnd = ssthresh`.)*

**Método para qualquer gráfico de cwnd** (veja Transporte_do_Zero §9.2.16):
1. Subida **exponencial** = slow start; **linear** = congestion avoidance.
2. Queda a **1** = **timeout**; queda **à metade** sem voltar a 1 = **3 ACKs duplicados**.
3. `ssthresh` = **metade da `cwnd` antes da queda**, e só muda nas quedas.
4. Slow start termina quando `cwnd` atinge o `ssthresh`.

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
