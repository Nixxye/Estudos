# Gabarito — provas2018 (13 questões — as mesmas da Lista de questões de provas anteriores)

> **Documento:** `Exercícios/provas/provas2018.pdf`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> O PDF tem 1 página com **exatamente as mesmas 13 questões** da *Lista de questões de provas anteriores*; as respostas são, portanto, as mesmas.
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

> **Sobre o arquivo `provas2018.pdf`:** ele contém **1 página com as mesmas 13 questões** desta lista ("Questões de provas passadas", mesmo enunciado, mesma ordem). Ou seja, em 2018 o professor ainda usava esta lista como **material de revisão para a prova**. Isso mostra que estas 13 perguntas **continuaram valendo** e é a pista mais recente que temos de como a prova é montada. Não há questões novas: as respostas desta Parte C cobrem o arquivo de 2018 por inteiro.

### Mapa de recorrência: onde cada questão da lista já caiu em prova

| Questão da lista (= 2018) | Tema | Apareceu em prova |
|---|---|---|
| Q1 | objetivo do protocolo de aplicação | só na lista |
| Q2 | objetivo do protocolo de transporte | só na lista |
| Q3 | por que TCP **e** UDP | só na lista (relacionada à P15 Q4) |
| Q4 | por que o UDP existe | só na lista |
| **Q5** | servidor UDP 1 × TCP 2 (n+1) | **P13 Q5 · PO14 Q3** (idêntica) |
| **Q6** | listar aplicações e protocolos | **P15 Q1** (5 aplicações) · relacionada a P13 Q3, PO14 Q2 |
| Q7 | seq e timers no rdt | só na lista (relacionada a P13 Q11) |
| Q8 | por que UDP em vez de TCP | só na lista (relacionada a P15 Q4) |
| **Q9** | cliente × servidor | **P15 Q2** |
| **Q10** | o que identifica um processo | **P13 Q1 · PO14 Q1 · P15 Q3** (idêntica nas três) |
| **Q11** | como funciona o HTTP | **PO14 Q9** (idêntica) |
| **Q12** | como funciona o DNS | **PO14 Q10** (idêntica) |
| **Q13** | UDP: mesmo socket para A e B | relacionada a P15 Q5/Q6 (demux) |
**Leitura:** as questões em **negrito** já foram cobradas literalmente em provas; as demais são "teoria curta" do mesmo estilo, com chance real de aparecer. Treine as 13.

### Q1. Objetivo de um protocolo de camada de aplicação
**Testa:** distinguir *aplicação* de *protocolo de aplicação*.
**Resposta:** define **como processos de aplicação** em hosts diferentes **se comunicam**: (i) os **tipos de mensagem** (requisição, resposta); (ii) a **sintaxe** (campos e delimitadores); (iii) a **semântica** (significado dos campos); (iv) as **regras** de quando/como enviar e responder. Usa os serviços da camada de transporte por meio de sockets. Pode ser aberto (RFC: HTTP, SMTP, DNS) ou proprietário. **Exemplo:** a Web é a *aplicação*; HTTP é o *protocolo* dela.
**Estude:** Resumo §2.1–2.3.

### Q2. Objetivo de um protocolo de transporte
**Resposta:** fornecer **comunicação lógica entre processos** (não entre hosts — isso é a camada de rede). No emissor: divide a mensagem em segmentos e passa à rede; no receptor: remonta e entrega ao socket certo (**multiplexação/demultiplexação por portas**). Dependendo do protocolo, acrescenta confiabilidade, ordenação, controle de fluxo e de congestionamento (TCP) ou só detecção de erro e portas (UDP). **Analogia:** Ana e Pedro (transporte) distribuem cartas entre as crianças de cada casa; o correio (rede) leva as cartas entre as casas.
**Estude:** Resumo §4.1.

### Q3. Por que dois protocolos de transporte (TCP e UDP)?
**Resposta completa:** **A8**. Resumo para prova: aplicações têm requisitos opostos. Web/e-mail/arquivos precisam de entrega confiável e ordenada (TCP). VoIP, streaming ao vivo, jogos e DNS preferem baixa latência e toleram perda (UDP), pois retransmitir atrasa e o handshake/controle de congestionamento do TCP são indesejáveis. Dois protocolos permitem escolher.

### Q4. Por que o UDP existe? Não bastava a aplicação mandar pacotes IP direto?
**Raciocínio.** O IP leva o pacote **ao host**, mas não diz **a qual processo** entregar, nem verifica a integridade do dado.
**Resposta:** sem o UDP não haveria **multiplexação/demultiplexação por portas** nem **checksum** de transporte. O UDP acrescenta só isso (8 bytes) e mantém as vantagens: sem handshake (menor atraso), sem estado de conexão (servidor atende mais clientes), sem controle de congestionamento (a aplicação decide a taxa), cabeçalho pequeno. Também permite construir confiabilidade na aplicação (ex.: QUIC).

### Q5. Servidor UDP precisa de uma porta; servidor TCP, de duas. Por quê? E com n conexões?
**Raciocínio.**
- UDP é sem conexão: **um único socket**, identificado por (IP destino, porta destino), recebe de qualquer cliente.
- TCP: o servidor cria um **socket de boas-vindas** (fica em `listen()` na porta conhecida) apenas para *aceitar* pedidos de conexão. Quando chega um cliente, o `accept()` cria um **segundo socket**, dedicado àquele cliente. É daí que vem o "dois".
**Resposta:** UDP: 1. TCP: 2 (boas-vindas + conexão). Com **n** conexões simultâneas de n hosts diferentes: **n + 1** (1 de boas-vindas + n de conexão).
⚠️ **Observação técnica:** no sentido estrito de *número de porta*, todos esses sockets usam a **mesma porta do servidor** (ex.: 80); eles se diferenciam pela quádrupla (IP origem, porta origem, IP destino, porta destino). A pergunta usa "portas" querendo dizer *sockets*; escreva **n+1 sockets** e inclua a observação.
**Erro comum:** responder "2n" ou "n" (esquecendo o socket de boas-vindas).
**Estude:** Resumo §3.4, §4.2; A9.

### Q6. Três aplicações de Internet não proprietárias e seus protocolos
**Resposta:** Web — **HTTP**; correio eletrônico — **SMTP** (envio/transferência entre servidores) e **POP3/IMAP** (leitura); tradução de nomes — **DNS**. Outras válidas: transferência de arquivos — FTP; login remoto seguro — SSH; compartilhamento P2P — BitTorrent; streaming — DASH/HLS; VoIP — SIP/RTP. *Não proprietário* = especificação aberta (RFC) — ao contrário de Skype original/WhatsApp.
**Estude:** Resumo §2.3.

### Q7. Por que, nos protocolos rdt, precisamos de números de sequência e temporizadores?
**Raciocínio.** Cada defeito do canal exige um mecanismo:
- **Pacote/ACK corrompido** → checksum + retransmissão. Mas retransmitir após *ACK* corrompido cria **duplicata** no receptor, que não sabe se é dado novo ou repetido → **nº de sequência** (0/1 já bastam no pare-e-espere; mais números com janelas).
- **Pacote ou ACK perdido** → ninguém avisa nada; o remetente esperaria para sempre → **temporizador**: se o ACK não chega a tempo, retransmite.
**Resposta:** números de sequência permitem ao receptor distinguir dado novo de retransmissão (descartar duplicatas, reordenar); temporizadores permitem ao remetente detectar perda de pacotes/ACKs e retransmitir.
**Estude:** Resumo §4.4.

### Q8. Por que um desenvolvedor escolheria UDP em vez de TCP?
**Resposta:** (1) **sem handshake** → sem atraso de início (transação de 1 RTT); (2) **sem retransmissão**: em voz/vídeo ao vivo um pacote atrasado perde a utilidade e retransmitir só atrapalha; (3) **sem controle de congestionamento** → a aplicação controla sua taxa mínima/constante; (4) **sem estado de conexão** → servidor atende muito mais clientes; (5) **cabeçalho menor** (8 B vs 20+). Exemplos: DNS, VoIP, streaming, jogos, IoT. Se precisar, implementa confiabilidade na própria aplicação.
**Contrapartida:** UDP pode "atropelar" conexões TCP (injustiça) e não garante nada.

### Q9. Num par de processos, quem é cliente e quem é servidor?
**Resposta:** **cliente** = o processo que **toma a iniciativa** de iniciar a comunicação (abre a conexão/envia a primeira mensagem). **Servidor** = o processo que **espera ser contatado**. O papel é por *sessão*, não pela máquina (em P2P o mesmo processo é cliente ao baixar e servidor ao enviar).

### Q10. Que informação um processo usa para identificar outro processo em outro host?
**Resposta:** **A7** — endereço IP do host + número de porta do processo.

### Q11. Como funciona o HTTP? → **A1**
### Q12. Explique o funcionamento do DNS → **A2**

### Q13. Processo no host C com socket UDP porta 5529; A e B enviam segmentos UDP à porta 5529. Mesmo socket? Como C sabe que vêm de hosts diferentes?
**Raciocínio.** O demux de um socket UDP usa só **(IP destino, porta destino)**; os dois segmentos têm o mesmo destino (C:5529).
**Resposta:** **Sim**, ambos vão para o **mesmo socket**. O processo em C distingue os remetentes pelos campos de **origem** do segmento: **IP de origem** (A ou B) e **porta de origem**. Em Python isso aparece no `addr` devolvido por `recvfrom()`, que também serve para responder.
**Contraste TCP:** lá o socket é identificado pela quádrupla, então seriam sockets diferentes.
**Estude:** Resumo §4.2, §8.10.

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

## A7. O que identifica um processo em outro host *(Resumo §2.2)*
**IP + número de porta.** O IP (32 bits em IPv4) leva o pacote ao **host** certo (camada de rede); a porta (16 bits, 0–65535) leva ao **processo/socket** certo dentro dele (camada de transporte). Só o IP não basta porque um host executa vários serviços ao mesmo tempo. Portas bem conhecidas: HTTP 80, HTTPS 443, DNS 53, SMTP 25, SSH 22, FTP 21.

## A8. TCP × UDP — por que dois protocolos *(Resumo §4, §7)*
- **TCP:** orientado a conexão, confiável, ordenado, controle de fluxo e congestionamento. Para quem **não tolera perda** (Web, e-mail, arquivos).
- **UDP:** sem conexão, sem retransmissão/ordem/controle de taxa, 8 B de cabeçalho. Para quem quer **baixa latência**, **tolera perdas** (VoIP, streaming, jogos), ou faz pouquíssimas trocas (DNS), ou implementa a própria confiabilidade (QUIC).
- Um único protocolo obrigaria todos a pagar o custo do TCP (atraso do handshake, retransmissões que atrasam voz ao vivo, redução de taxa por congestionamento) ou ninguém teria confiabilidade pronta. Ter os dois deixa a aplicação escolher o compromisso.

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
- [prova1-2013](Gabarito%20-%20prova1-2013.md)
- [provaOral2014](Gabarito%20-%20provaOral2014.md)
- [prova2-2015 (1º sem.)](Gabarito%20-%20prova2-2015.md)
- [prova2-2o2015 (2º sem.)](Gabarito%20-%20prova2-2o2015.md)
