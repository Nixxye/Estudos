# Gabarito — Prova oral (25/08/2014)

> **Documento:** `Exercícios/provas/provaOral2014.pdf`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

Perguntas orais: responda em **2–3 min**, com estrutura (definição → mecanismo → exemplo/numérico).

1. **Identificação de processo:** **A7**.
2. **Aplicações sobre TCP ou UDP?** **[Prova 2013, Q3](Gabarito%20-%20prova1-2013.md)** — todas TCP, porque não toleram perda e precisam de ordem/confiabilidade.
3. **Servidor UDP 1 porta × TCP 2:** **[Lista de questões, Q5](Gabarito%20-%20Lista%20de%20questões%20de%20provas%20anteriores.md)** — UDP: 1 socket; TCP: boas‑vindas + 1 por conexão (**n+1 sockets, todos na mesma porta do servidor**, separados pela quádrupla).
4. **Servidor TCP antes do cliente / UDP não:** **[Prova 2013, Q6](Gabarito%20-%20prova1-2013.md)**.
5. **Funcionamento do TCP em linhas gerais:** **A3**. *Roteiro oral:* conexão (3-way) → numeração de bytes/ACK cumulativo → timer e retransmissão (timeout, 3 dups) → fluxo (rwnd) → congestionamento (cwnd) → fechamento (FIN).
6. **Controle de fluxo no TCP:** **A4**, parte "Controle de fluxo em detalhe". *Roteiro:* problema (buffer do receptor) → rwnd = RcvBuffer − dados → vai no cabeçalho → remetente limita bytes em voo → rwnd=0 e sondas de 1 byte.
7. **Controle de congestionamento no TCP:** **A4**, parte "Controle de congestionamento em detalhe". *Roteiro:* problema → sinal (perda) → AIMD/dente de serra → SS, CA, 3 dups (Reno), timeout.
8. **Slow start e congestion avoidance:** **A5**.
9. **HTTP:** **A1**.
10. **DNS:** **A2**.

---

# Anexo — respostas-modelo citadas acima

## A1. Como funciona o HTTP *(Resumo §2.4)*

**Ideia central.** O HTTP é o protocolo da *aplicação Web*. Ele define **o formato, a ordem e as ações** das mensagens trocadas entre um **cliente** (navegador) e um **servidor Web**. Ele **não** cuida de entrega confiável: delega isso ao **TCP**.

**Passo a passo de uma visita a `http://www.site.com/pasta/foto.jpg`:**
1. **URL:** `esquema://host/caminho`. O navegador separa o host (`www.site.com`) do caminho (`/pasta/foto.jpg`).
2. **DNS:** descobre o IP do host (A2).
3. **TCP:** abre conexão com o IP, porta **80** (443 em HTTPS) — handshake de 3 vias (1 RTT).
4. **Requisição** (texto ASCII):
   ```
   GET /pasta/foto.jpg HTTP/1.1\r\n      ← linha de requisição: método, URL, versão
   Host: www.site.com\r\n                 ← linhas de cabeçalho (nome: valor)
   User-Agent: Firefox\r\n
   Connection: keep-alive\r\n
   \r\n                                   ← linha em branco = fim dos cabeçalhos
   [corpo: vazio no GET; no POST vão os dados do formulário]
   ```
5. **Resposta:**
   ```
   HTTP/1.1 200 OK\r\n                    ← linha de status: versão, código, frase
   Date / Server / Last-Modified / Content-Length / Content-Type
   \r\n
   [bytes do objeto]
   ```
6. Uma página = **HTML base + objetos** (imagens, CSS, JS), cada um com sua URL e sua própria requisição/resposta.

**Métodos:** GET (pede objeto; parâmetros vão na URL após `?`), POST (dados no corpo — uploads, senhas), HEAD (só cabeçalhos; usado para ver se link está quebrado), PUT (envia objeto), DELETE (apaga).
**Status:** 2xx sucesso (200 OK) · 3xx redirecionamento (301 Moved Permanently com `Location`, 304 Not Modified) · 4xx erro do cliente (400 Bad Request, 404 Not Found) · 5xx erro do servidor (500, 505 versão não suportada).

**Stateless.** O servidor **não guarda memória** das requisições anteriores. Vantagens: escalabilidade (não aloca memória por cliente) e tolerância a falhas (se reiniciar, nada a reconstruir). Para login/carrinho usa-se **cookie**: o servidor responde `Set-Cookie: 1678`; o navegador guarda e envia `Cookie: 1678` nas próximas requisições; o servidor consulta seu banco com esse ID. *O HTTP continua sem estado; quem guarda o estado é a aplicação.*

**Conexões e desempenho** (RTT = tempo de ida e volta):
- **Não persistente (HTTP/1.0):** 1 objeto por conexão TCP → `2·RTT + T_trans` por objeto (1 RTT do handshake + 1 RTT da requisição) e *slow start* recomeça a cada objeto. Página com HTML + 10 imagens = **22 RTT** (+ 11 T_trans).
- **Persistente sem pipelining (HTTP/1.1):** conexão fica aberta; 1 RTT por objeto → ≈ **12 RTT**.
- **Persistente com pipelining (default HTTP/1.1):** vários GET em lote → ≈ **3 RTT**.
- HTTP/2: binário, **multiplexa** vários streams numa só conexão TCP (fim do HoL da aplicação). HTTP/3: roda sobre **QUIC/UDP** (fim do HoL do transporte; TLS 1.3 embutido).
- **HoL (Head-of-Line) blocking:** uma resposta lenta/perdida trava as que vêm atrás na fila.

**Web cache (proxy).** Fica perto dos clientes; é *servidor* para o cliente e *cliente* para a origem. Hit → responde local; miss → busca, guarda e entrega. Reduz atraso, tráfego no link de acesso e carga na origem. **GET condicional:** `If-Modified-Since: data` → servidor responde `304 Not Modified` (sem corpo) se não mudou.

**Resposta para escrever na prova (síntese):** o HTTP é o protocolo de camada de aplicação da Web, no modelo cliente-servidor requisição/resposta, que roda sobre TCP (porta 80). O cliente abre uma conexão TCP, envia uma requisição em texto (linha de requisição com método/URL/versão, cabeçalhos, linha em branco, corpo opcional) e o servidor responde com linha de status, cabeçalhos e o objeto. É stateless; estado via cookies. A conexão pode ser não persistente (HTTP/1.0, um objeto por conexão) ou persistente (HTTP/1.1, com pipelining). Caches web e GET condicional reduzem atraso e tráfego.
**Erros comuns:** dizer que HTTP usa UDP (só o HTTP/3, via QUIC); dizer que HTTP guarda estado; esquecer que há handshake TCP antes da requisição.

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

## A7. O que identifica um processo em outro host *(Resumo §2.2)*
**IP + número de porta.** O IP (32 bits em IPv4) leva o pacote ao **host** certo (camada de rede); a porta (16 bits, 0–65535) leva ao **processo/socket** certo dentro dele (camada de transporte). Só o IP não basta porque um host executa vários serviços ao mesmo tempo. Portas bem conhecidas: HTTP 80, HTTPS 443, DNS 53, SMTP 25, SSH 22, FTP 21.


---

# Ver também (outros gabaritos desta pasta)

- [Lista de exercícios (revisão)](../Gabarito%20-%20Lista%20de%20exercícios%20(revisão).md)
- [questoes-TCP](../Gabarito%20-%20questoes-TCP.md)
- [Wireshark_TCP_v8.0](../Gabarito%20-%20Wireshark_TCP_v8.0.md)
- [Lista de questões de provas anteriores](Gabarito%20-%20Lista%20de%20questões%20de%20provas%20anteriores.md)
- [prova1-2013](Gabarito%20-%20prova1-2013.md)
- [prova2-2015 (1º sem.)](Gabarito%20-%20prova2-2015.md)
- [prova2-2o2015 (2º sem.)](Gabarito%20-%20prova2-2o2015.md)
