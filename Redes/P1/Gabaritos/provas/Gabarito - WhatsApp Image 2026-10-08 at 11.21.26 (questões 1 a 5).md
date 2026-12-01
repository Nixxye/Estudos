# Gabarito — Prova recente (foto 1: questões 1 a 5)

> **Documento:** `Exercícios/provas/WhatsApp Image 2026-10-08 at 11.21.26.jpeg`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> Esta é a **prova recente corrigida à mão**; a nota e as marcas de correção ajudam a inferir o gabarito do professor (as inferências estão sinalizadas com ⚠️).
> As questões **6 a 8** estão na foto seguinte: [gabarito da foto 2](Gabarito%20-%20WhatsApp%20Image%202026-10-08%20at%2011.21.27%20(questões%206%20a%208).md).
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

> **Fonte:** duas fotos de uma P1 **corrigida à mão** (questões 1 a 8). Não há data nem gabarito oficial, mas as **marcas de correção e as notas** nas margens ajudam a **inferir o gabarito do professor**. Onde a resposta vem de uma inferência (e não de uma marca explícita) está sinalizado com ⚠️.
> **Formato:** estilo **múltipla escolha e V/F**, com **uma questão de gráfico** (cwnd). É um estilo mais **objetivo e atual** que as provas de 2013–2015: cobre **os mesmos conceitos**, mas em afirmações para julgar.
> **Notas lidas na prova:** Q1 = 1,6 · Q4 = 1 · Q5 = 0,5 · Q6 = 1 · Q7 = 1 · Q8 = 1,5.

### Q1. Característica pertence ao protocolo **0 (TCP)** ou **1 (UDP)**? (2 pontos; 10 itens)
**O que testa:** a lista de diferenças TCP × UDP (slides A2 s.15–16; A4 s.5, s.12–13; A5 s.3).
**Raciocínio:** pergunte-se, para cada item, "isso exige conexão/estado/garantia (TCP) ou é mínimo/sem garantia (UDP)?".

| # | Característica | Resposta | Por quê |
|---|---|---|---|
| 1 | Estabelece conexão formal de **três vias** antes de transferir dados | **0 (TCP)** | SYN, SYN+ACK, ACK |
| 2 | **Não** estabelece conexão; envia datagramas direto ao destino **sem aviso prévio** | **1 (UDP)** | sem handshake |
| 3 | Usa **números de sequência e ACKs** para garantir entrega **ordenada e confiável** | **0 (TCP)** | transferência confiável |
| 4 | Modelo **best‑effort**, sem garantia de entrega ou ordem | **1 (UDP)** | só detecta erro (checksum) |
| 5 | Implementa **nativamente** controle de **fluxo e de congestionamento** | **0 (TCP)** | `rwnd` e `cwnd` |
| 6 | **Deixa a cargo da aplicação** qualquer controle de confiabilidade ou de fluxo | **1 (UDP)** | a aplicação implementa (ex.: DNS reenvia) |
| 7 | Trata os dados como **fluxo contínuo de bytes (stream)**, abstraindo as fronteiras das mensagens | **0 (TCP)** | não preserva fronteiras (A3 s.50) |
| 8 | **Preserva as fronteiras das mensagens**: cada pacote da aplicação é um datagrama distinto e completo | **1 (UDP)** | cada `sendto` = 1 datagrama |
| 9 | Essencial para aplicações que exigem **alta integridade** (e‑mail SMTP, HTTP/S, FTP) | **0 (TCP)** | não toleram perda |
| 10 | Preferido para aplicações **sensíveis ao tempo e à latência** (DNS, streaming, jogos) | **1 (UDP)** | sem handshake/retransmissão |

**Padrão:** os itens vêm em **pares** (um TCP, um UDP sobre o mesmo aspecto): handshake, confiabilidade, controle de fluxo/congestionamento, stream × datagrama, integridade × latência.
**Erros comuns:** achar que "DNS" é TCP (é UDP/53 na maioria das consultas); confundir "stream de bytes" (TCP) com "fronteiras preservadas" (UDP).
**Estude:** Transporte_do_Zero §1–3, §7; Temas T4, T19, **T22**.

### Q2. Escolha entre TCP e UDP em protocolos **P2P** (V/F — 1 ponto)

| # | Afirmação (resumo) | Gabarito | Justificativa |
|---|---|---|---|
| 1 | Em compartilhamento de arquivos (BitTorrent) o **TCP** é geralmente ideal para transferir blocos: confiável e ordenado, sem a aplicação implementar retransmissão | **V** | integridade dos arquivos; o BitTorrent usa TCP entre pares (A3 s.37) |
| 2 | Em P2P de **tempo real** (voz/videoconferência), o **UDP** é preferível: baixa latência (sem handshake/retransmissões) vale mais que 100% de entrega | **V** | pacote atrasado perde a utilidade |
| 3 | Desvantagem do TCP em P2P: **overhead** de conexão e controles de congestionamento podem adicionar latência e tornar a **travessia de NATs** mais complexa | **V** | A3 s.8 (desafio P2P: NAT/firewalls para conexões diretas) |
| 4 | Principal vantagem do UDP em P2P é seu **controle de fluxo integrado**, que impede que um par rápido sobrecarregue um lento | **F** | o **UDP não tem controle de fluxo** nem de congestionamento (quem tem é o TCP) |
**Estude:** Resumo §3.3; Temas T4, **T23**.

### Q3. Qual a principal função da **porta** em uma comunicação TCP/IP? (1 ponto)
**Resposta:** **identificar o processo (aplicação/socket) de destino dentro do host.** O IP leva o pacote ao **host**; a porta (16 bits) diz **a qual processo** entregar. É a base da **multiplexação/demultiplexação**. A resposta do aluno ("identificar qual aplicação será utilizada na conexão recebida") foi aceita com nota máxima.
**Para valer mais:** cite também que o **identificador completo é (IP : porta)**, as faixas (bem conhecidas 0–1023, registradas, efêmeras) e exemplos (HTTP 80, DNS 53).
**Estude:** Transporte_do_Zero §2; Temas T1, **T24**.

### Q4. **Multithreading** em servidores concorrentes (V/F — 1 ponto; nota 1)

| # | Afirmação | Gabarito | Justificativa |
|---|---|---|---|
| 1 | Servidor TCP: uma thread principal espera conexões em `accept()` e, a cada conexão aceita, cria **uma thread de trabalho dedicada** àquele cliente | **V** | modelo clássico; cada `accept()` devolve um socket de conexão |
| 2 | Servidor UDP: sem conexão persistente, o benefício do multithreading é o **processamento paralelo de datagramas** (threads retiram pedidos de uma fila e respondem) | **V** | um só socket UDP; as threads dividem o trabalho |
| 3 | O principal motivo de usar threads no servidor TCP é **garantir que os pacotes cheguem em ordem** (cada thread gerencia seu próprio nº de sequência) | **F** | ordem é garantida **pelo TCP no kernel**, não pelas threads |
| 4 | Múltiplas threads (TCP ou UDP) mantêm o servidor **responsivo** mesmo que um cliente exija operação demorada ou tenha conexão lenta | **V** | um cliente lento não bloqueia os demais |
**Estude:** Resumo §3.4; Transporte_do_Zero §2.5; Temas T5, **T25**.

### Q5. **Controle de congestionamento** do TCP (V/F — 1 ponto; nota **0,5** = 2 de 4 corretos)

| # | Afirmação | Gabarito | Justificativa |
|---|---|---|---|
| 1 | Objetivo: evitar sobrecarga dos roteadores/rede, ajustando a taxa com base no **feedback implícito** (perda) | **V** | IP não avisa; TCP infere pela perda |
| 2 | **Slow start**: `cwnd` cresce **exponencialmente** (dobra a cada RTT) para sondar a capacidade | **V** | +1 MSS por ACK |
| 3 | Em **timeout**, o TCP vê **congestionamento severo**: `cwnd = 1` segmento e **reduz o `ssthresh` pela metade** | **V** ⚠️ | ver nota abaixo |
| 4 | A `cwnd` é **sempre limitada pela `rwnd`**, garantindo que o controle de congestionamento nunca envie mais que o buffer do receptor | **F** ⚠️ | `cwnd` e `rwnd` são **independentes**; o que vale é `min(cwnd, rwnd)` |
⚠️ **Como inferi:** o aluno marcou **V, V, F, V** e a nota foi **0,5** (2 acertos em 4). Como os itens 1 e 2 são verdadeiros, os erros foram os itens **3** (marcado F, mas a chave é **V**) e **4** (marcado V, mas a chave é **F**).
**Sobre o item 3 e a pegadinha da P13:** aqui "reduzindo o limiar pela metade" é aceito como **verdadeiro** (`ssthresh = cwnd/2`, ou seja, **metade da `cwnd` no momento da perda**). Já a P13 Q8e dizia *"o threshold é ajustado para a metade do **seu valor anterior**"* (metade do `ssthresh` antigo) → **falso**. **A diferença está na palavra:** *metade do cwnd* (certo) × *metade do ssthresh anterior* (errado). Leia a frase com cuidado.
**Sobre o item 4:** a `cwnd` **não** é limitada pela `rwnd`; a **janela efetiva** é o **mínimo** dos dois. Por exemplo, com `cwnd = 50` e `rwnd = 10`, o remetente envia 10; com `cwnd = 5` e `rwnd = 50`, envia 5.
**Estude:** Transporte_do_Zero §9.2; Temas T14, T20, **T29**.

---

# Anexo — respostas-modelo citadas acima

## A2. Como funciona o DNS *(Resumo §3.2)*

**Problema.** Humanos lembram `www.utfpr.edu.br`; roteadores usam IP (`200.134.18.157`). O DNS faz o mapeamento nome ↔ IP. Também fornece **aliasing** (CNAME), **servidor de e-mail** (MX) e **distribuição de carga** (um nome → vários IPs, em rodízio).

**Por que não um servidor único?** (1) ponto único de falha; (2) volume de consultas de bilhões de usuários; (3) distância (latência); (4) impossível manter bilhões de registros num só lugar. Solução: **banco distribuído e hierárquico**.

**Os servidores:**

| Nível | Papel |
|---|---|
| **Raiz** (13 identificadores A–M, cada um é uma rede *anycast* com >1600 instâncias) | sabe quem são os servidores TLD |
| **TLD** (.com, .org, .br, .edu…) | sabe quem é o autoritativo de cada domínio abaixo dele |
| **Autoritativo** (da organização) | tem os mapeamentos reais (nome → IP) |
| **DNS local** (do ISP/campus; endereço vem por DHCP) | *não* é da hierarquia oficial; atende o host, tem **cache**, e percorre a hierarquia por ele |

**Resolvendo `www.utfpr.edu.br` (cache vazio):**
1. Host → DNS local: "qual o IP?" (**consulta recursiva**: o host quer a resposta pronta).
2. DNS local → **raiz**: raiz responde "pergunte ao TLD `.br`" (**iterativa**: só uma referência).
3. DNS local → **TLD .br**: responde "pergunte ao autoritativo da utfpr.edu.br".
4. DNS local → **autoritativo**: responde com o **IP**.
5. DNS local guarda em cache e responde ao host. (8 mensagens; com cache, 2.)

**Iterativa × recursiva.** Iterativa: "não sei, mas pergunte a X" — a carga fica no solicitante. Recursiva: o servidor consultado assume a tarefa e consulta os próximos por conta própria — sobrecarrega o topo (por isso raiz/TLD em geral não aceitam recursão).

**Cache e TTL.** Cada registro tem um *Time To Live* definido pelo dono do domínio; até expirar, o mapeamento é reutilizado (raiz e TLD quase nunca são consultados). Risco: *DNS poisoning* (cache envenenado).

**Registros de recurso (Name, Value, Type, TTL):** **A** (nome→IPv4) · **NS** (domínio→hostname do autoritativo) · **CNAME** (apelido→nome canônico) · **MX** (domínio→servidor de e-mail) · **TXT** (texto; SPF/DKIM).
**Mensagem:** consulta e resposta têm o mesmo formato (ID de 16 bits que casa pergunta/resposta, flags QR/AA/RD/RA, contadores e seções Questões/Respostas/Autoridade/Adicionais), sobre **UDP porta 53**.

**Resposta para escrever na prova (síntese):** o DNS traduz nomes em IPs usando uma base distribuída e hierárquica (raiz, TLD, autoritativos), mais servidores DNS locais com cache. O host pergunta ao DNS local, que, se não tiver em cache, consulta de forma iterativa a raiz (obtém o TLD), o TLD (obtém o autoritativo) e o autoritativo (obtém o IP) e devolve ao host. Registros A, NS, CNAME, MX; mensagens sobre UDP/53; cache com TTL.
**Erros comuns:** dizer que o host consulta a raiz diretamente; esquecer o DNS local; dizer que DNS usa TCP por padrão (é UDP/53).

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

- [Lista de exercícios (revisão)](../Gabarito%20-%20Lista%20de%20exercícios%20(revisão).md)
- [questoes-TCP](../Gabarito%20-%20questoes-TCP.md)
- [Wireshark_TCP_v8.0](../Gabarito%20-%20Wireshark_TCP_v8.0.md)
- [Lista de questões de provas anteriores](Gabarito%20-%20Lista%20de%20questões%20de%20provas%20anteriores.md)
- [prova1-2013](Gabarito%20-%20prova1-2013.md)
- [provaOral2014](Gabarito%20-%20provaOral2014.md)
- [prova2-2015 (1º sem.)](Gabarito%20-%20prova2-2015.md)
- [prova2-2o2015 (2º sem.)](Gabarito%20-%20prova2-2o2015.md)
