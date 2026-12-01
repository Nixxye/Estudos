# Compilado dos slides da P2 — conteúdo completo, em ordem

> **O que é este documento:** uma **transcrição organizada, slide a slide, na ordem das aulas**, de **todo o conteúdo dos slides da P2** (Aulas 7 a 11). **Não é um resumo**: cada slide aparece com seus títulos, definições, listas, tabelas, exemplos numéricos e as ideias das figuras. O texto original dos PDFs foi apenas **limpo** (acentos e símbolos) e **reorganizado** em Markdown; as figuras estão descritas em *itálico*.
> **Como ler:** de cima para baixo. Cada aula traz o **roteiro** (índice do professor), depois os slides numerados como no PDF (`slide n/total`). Títulos "PARTE n" correspondem às seções do roteiro de cada aula.
> **Fontes:** `Redes___A7_Redes___Plano_de_dados.pdf`, `Redes___A8_DHCP_NAT_IP_Rede_Servicos_.pdf`, `Redes___A9_Redes___Plano_de_controle.pdf`, `Redes___A10_Redes___Enlace.pdf`, `Redes___A11_Redes___Enlace_2.pdf` (Profa. Anelise Munaretto e Prof. Mauro Fonseca, DAINF – UTFPR; baseados em Kurose & Ross).
> **Depois de ler:** para estudar com exemplos e exercícios, veja [Resumo_P2_Redes.md](Resumo_P2_Redes.md), [Gabarito_P2_Redes.md](Gabarito_P2_Redes.md) e os guias "do zero".

## Índice geral

| Aula | Tema | Slides | Conteúdo principal |
|---|---|---|---|
| **7** | Camada de Rede: Plano de Dados | 36 | funções da camada de rede, planos de dados e controle, roteador por dentro (portas, LPM, comutação), filas e escalonamento, datagrama IPv4, fragmentação, sub-redes, CIDR, máscaras, entrega local × remota |
| **8** | DHCP, NAT e IPv6 | 45 | DHCP (DORA), hierarquia de endereços, endereços privados, NAT, IPv6 (formato, SLAAC, EUI-64, DHCPv6, link-local, multicast), transição, IPv6 × NAT |
| **9** | Camada de Rede: Plano de Controle | 31 | grafo e custos, LS × DV, Dijkstra, oscilações, AS, intra-AS (RIP, OSPF), BGP (atributos, seleção, políticas), ICMP/traceroute, SDN |
| **10** | Camada de Enlace | 37 | serviços do enlace, adaptadores, acesso múltiplo (particionamento, ALOHA, CSMA, CSMA/CD, backoff, CSMA/CA, RTS/CTS, revezamento) |
| **11** | Enlace 2: MAC e ARP | 25 | endereço MAC, ARP, NDP, quadro Ethernet, hub × switch, self-learning, VLAN, trunk 802.1Q, STP, VPN, TUN/TAP |

---

# AULA 7 — Camada de Rede: Plano de Dados
*(Camada 3 do Modelo OSI · Profa. Anelise Munaretto e Prof. Mauro Fonseca · DAINF – UTFPR · Referência: Kurose & Ross, "Redes de Computadores e a Internet: Uma Abordagem Top-Down")*

## Roteiro da aula (slide 2/36)
1. O que é a Camada de Rede: Introdução e Funções
2. Como é o Roteador por Dentro: Arquitetura e Portas
3. Como Gerenciar Filas: Buffers e Escalonamento
4. Como Endereçar os Hosts: Sub-redes, CIDR e Máscaras

---

# PARTE 1 — O que é a Camada de Rede: Introdução e Funções

## Slide 3/36 — Camada de Rede: Funções e Fluxo de Dados
**1. Transporte fim-a-fim.** Move os dados da camada de transporte do transmissor (host de origem) para o receptor (host de destino).

**2. Papel dos hosts de borda**
- **No transmissor:** encapsula os segmentos de transporte em datagramas IP.
- **No receptor:** desencapsula e entrega os segmentos extraídos à camada de transporte.

**3. Papel dos roteadores (núcleo)**
- Operam até a Camada 3 (Rede) em cada nó intermediário.
- Analisam os campos do cabeçalho IP para definir o encaminhamento.

*[Figura "Encapsulamento e Processamento Camada 3": pilha Aplicação / Transporte / Rede (IP) / Enlace / Física no host de origem, um Roteador (Camada 3) no meio e o Destino; o segmento vira Datagrama IP.]*

## Slide 4/36 — Duas Funções-Chave da Camada de Rede
**1. Encaminhamento (Forwarding)**
- **Ação:** transferir o pacote da interface de entrada para a interface de saída correta.
- **Escopo:** local (no plano de dados de um único roteador).
- **Analogia:** passar por um cruzamento e pegar a saída indicada.
- *Figura "Decisão Local (Plano de Dados)": um roteador com uma Entrada e saídas A e B.*

**2. Roteamento (Routing)**
- **Ação:** calcular a rota de ponta a ponta que os pacotes percorrem da origem ao destino.
- **Escopo:** global (algoritmos no plano de controle).
- **Analogia:** planejar o trajeto completo da viagem via GPS.
- *Figura "Rota Fim-a-Fim (Plano de Controle)": Origem → R1 → R2 → Destino.*

## Slide 5/36 — A Malha de Roteadores: O Caminho Fim-a-Fim
- **Encaminhamento (Forwarding — Local):** ação de transferir o pacote da interface de entrada para a interface de saída correspondente dentro de um único roteador.
- **Roteamento (Routing — Global):** processo que calcula e define o trajeto fim-a-fim percorrido pelos pacotes através de toda a malha de roteadores.
- *Figura "Trajetória de Roteamento na Topologia da Rede": Host A e Host B ligados por R1, R2, R3, R4. "Caminho calculado pelo algoritmo de roteamento (R1 → R2 → R4)".*

## Slide 6/36 — Planos da Camada de Rede: Dados vs. Controle
**1. Plano de Dados (Data Plane)**
- **Escopo:** local (por roteador).
- **Ação:** encaminhamento (forwarding).
- **Função:** move datagramas da porta de entrada para a saída apropriada (escala de nanossegundos / hardware).
- *Figura "Comutação Local de Portas": um roteador com Entrada, Porta 1, Porta 2 e Porta 3.*

**2. Plano de Controle (Control Plane)**
- **Escopo:** global (lógica fim-a-fim da rede).
- **Ação:** roteamento (routing).
- **Função:** determina as rotas da origem ao destino (escala de milissegundos a segundos / software).

**Paradigmas arquiteturais**
- **Tradicional (distribuído):** algoritmos de roteamento operam de forma autônoma em cada roteador (OSPF, BGP).
- **SDN (centralizado):** controladores remotos programam as tabelas de fluxo dos dispositivos via software.

## Slide 7/36 — Abordagem Tradicional: Plano de Controle no Roteador
- No Plano de Controle, os algoritmos de múltiplos roteadores interagem para descobrir a topologia da rede.
- Cada algoritmo computa e atualiza a sua respectiva Tabela Local no Plano de Dados.
- *Figura:* os algoritmos Alg. R1, Alg. R2, Alg. R3 interagem entre si (Plano de Controle) e atualizam as tabelas locais (Plano de Dados). **Tabela Local R1:** destino 0100 → saída 3; destino 0111 → saída 2. **Tabela Local R2:** destino 0111 → saída 1; destino 1001 → saída 2. Um pacote com destino 0111 chega na Porta 2 de R1 (enlace R1→R2) e sai pela Porta 1 de R2 (destino).

## Slide 8/36 — Abordagem Moderna: Plano de Controle Centralizado (SDN)
- No modelo SDN, um **Controlador Remoto** centralizado possui a visão global da rede e computa as rotas.
- O Controlador interage com os **Agentes de Controle (CAs)** locais, que apenas instalam as regras nas Tabelas do Plano de Dados.
- *Figura:* Controlador Remoto com "Algoritmo de Roteamento Global" (Plano de Controle), conectado por "Protocolo SDN" aos agentes CA 1 e CA 2, que "Instalam Fluxo" nas tabelas locais de R1 (0100→3; 0111→2) e R2 (0111→1; 1001→2) (Plano de Dados).

---

# PARTE 2 — Como é o Roteador por Dentro: Arquitetura e Portas

## Slide 9/36 — Visão Geral da Arquitetura do Roteador
- Visão de alto nível de um roteador genérico, destacando a separação de hardware e software.
- **Processador de Roteamento:** roteamento, gerenciamento e algoritmos. Software — opera em milissegundos. **Plano de Controle.** Atualiza as tabelas locais.
- **Plano de Dados:** portas de entrada (várias), **elemento de comutação de alta velocidade**, portas de saída (várias). Hardware — opera em nanossegundos. (Link In / Link Out.)

## Slide 10/36 — A Porta de Entrada: Processamento e Descentralização
A porta de entrada atua como um **sistema autônomo**. Ela processa o sinal físico, extrai o datagrama e decide o destino localmente, em velocidade de hardware.

**Módulo de hardware da porta de entrada:** Física (terminação de linha — bits) → Enlace (protocolo receptor — quadro) → Camada de Rede (busca e encaminhamento): extrai o cabeçalho, consulta a **memória local (tabela)**, dá *match* e gera o sinal "Ação: envia para o comutador".

**Por que usar memória local?**
- **Gargalo zero:** se todas as portas perguntassem à CPU central ao mesmo tempo, o roteador travaria.
- **Line rate:** a porta deve processar o pacote atual antes que o próximo termine de chegar pelo cabo físico.

**O que é procurado na tabela?**
- **Baseado no destino:** a porta lê apenas o IP de destino (roteamento tradicional).
- **Generalizado:** a porta pode ler IP, porta TCP/UDP e MAC (usado em SDN/OpenFlow).

## Slide 11/36 — O Problema dos Intervalos Exatos
- **Abordagem ingênua:** definir o limite inferior e superior de IPs para cada porta.
- **O problema:** armazenar limites de 32 bits consome memória, e verificar se um IP está "entre X e Y" para cada pacote é muito lento no hardware.

| Início do intervalo | Fim do intervalo (through) | Interface |
|---|---|---|
| 11001000 00010111 00010000 00000000 | 11001000 00010111 00010111 11111111 | 0 |
| 11001000 00010111 00011000 00000000 | 11001000 00010111 00011000 11111111 | 1 |
| 11001000 00010111 00011001 00000000 | 11001000 00010111 00011111 11111111 | 2 |
| Caso contrário (otherwise) | | 3 |

**O gargalo computacional:** para cada pacote recebido, o roteador precisaria calcular lógicas de maior ou igual (≥) e menor ou igual (≤). A comutação em velocidade de linha (*wire speed*) exige comparações diretas de prefixos, não de limites matemáticos.

## Slide 12/36 — Encaminhamento Baseado no Destino (LPM)
**A solução: prefixos e LPM (Longest Prefix Match).**
- Roteadores armazenam prefixos (bits iniciais em comum).
- Na presença de múltiplos *matches*, vence sempre o prefixo mais específico (maior número de bits).

| Prefixo (binário) | (Decimal/CIDR) | Interface |
|---|---|---|
| 11001000 00010111 00010*** ******** | 200.23.16.0/21 | 0 |
| 11001000 00010111 00011000 ******** | 200.23.24.0/24 | 1 (vence: 24 bits) |
| 11001000 00010111 00011*** ******** | 200.23.24.0/21 | 2 (match: 21 bits) |
| Caso contrário (rota padrão) | 0.0.0.0/0 | 3 |

**Exemplo prático e implementação em hardware (TCAM):**
- Pacote para **200.23.24.5**: dá match nas interfaces 1 e 2. Vence a interface 1 (24 bits > 21 bits).
- Como fazer isso em nanossegundos? Roteadores usam memórias **TCAM (Ternary Content-Addressable Memory)**, que permitem bits 0, 1 e * (*don't care*) e comparam o IP com todas as linhas da tabela em paralelo num único ciclo de clock.

## Slide 13/36 — O Coração do Roteador: Elemento de Comutação
Como transferir pacotes de N portas de entrada para N portas de saída sem criar gargalos?

**1. Via memória**
- 1ª geração (PCs comuns).
- Pacote copiado duas vezes pelo barramento de memória.
- Limite: banda da memória (≈ B/2).

**2. Via barramento**
- Sem intervenção da CPU.
- Apenas um pacote por vez atravessa o barramento compartilhado.
- Limite: contenção de barramento.

**3. Rede crossbar**
- Matriz de 2N barramentos (*non-blocking*).
- Paralelismo real: múltiplos pacotes viajam simultaneamente para portas distintas!

**Consequência direta para as portas de saída:** como uma malha crossbar permite que 3 portas de entrada enviem pacotes ao mesmo tempo para a mesma porta de saída (R_switch = N × R_linha), o surgimento de filas (buffers) é inevitável!

---

# PARTE 3 — Como Gerenciar Filas: Buffers e Escalonamento

## Slide 14/36 — A Porta de Saída e Enfileiramento
A porta de saída faz o trabalho inverso da entrada: recebe os pacotes da malha de comutação, enfileira-os e os transmite fisicamente pelo cabo.

*Processamento na porta de saída:* Comutador → Camada de Rede (buffer e escalonamento) → Camada de Enlace (protocolo emissor) → Camada Física (terminação de linha) → sinal físico.

**Por que precisamos de buffers?** Se a malha de comutação enviar pacotes para a porta mais rápido do que a taxa de transmissão do cabo, os pacotes devem esperar na fila.

**O que gera a perda de pacotes?** Congestionamento: se a fila encher e não houver mais memória no buffer, os pacotes recém-chegados serão descartados (*dropped*).

## Slide 15/36 — O Problema do Buffer para o Usuário
**Buffer pequeno**
- Causa perda de pacotes frequente (*packet loss*).
- Impacto: engasgos em vídeos e downloads corrompidos.

**Buffer excessivo (bufferbloat)**
- O roteador aceita pacotes demais, criando filas imensas.
- Impacto: latência altíssima (o pacote demora a sair da fila).

*Figura:* Usuário → Roteador com "Fila Gigante (Atraso)" → latência (ping alto): "Minha internet é de 1 Gbps, mas o jogo está com lag!"

**Conclusão:** memória demais no roteador destrói a interatividade (Voz sobre IP, jogos online e videochamadas).

## Slide 16/36 — Quanto Bufferizar? (Dimensionamento)
**A regra de ouro clássica (RFC 3439)**
- O buffer médio deve ser igual ao RTT "típico" (≈ 250 ms) vezes a capacidade do enlace (C).
- **Cálculo:** Buffer = RTT × C.
- **Exemplo:** C = 10 Gbps → buffer de 2,5 Gbit.

**Recomendação moderna (atualizada)**
- Com um grande número (N) de fluxos TCP independentes, a variação da fila diminui.
- O tamanho do buffer pode ser reduzido proporcionalmente à raiz quadrada de N: **RTT × C / √N**.

*Figura:* Regra clássica (RTT × C) — ideal para poucos fluxos sincronizados. Regra atualizada (RTT × C / √N, grande N) — reduz latência e custo de hardware em backbones. (Evolução.)

**Nota:** buffers excessivamente grandes podem causar o problema de *bufferbloat* (aumento desnecessário do atraso).

## Slide 17/36 — Escalonamento e Políticas de Descarte
Quando pacotes se acumulam no buffer, o roteador precisa tomar duas decisões fundamentais: **quem sai primeiro (escalonamento)** e **quem é jogado fora se encher (descarte)**.

**1. Escalonamento (Scheduling)**
- **FIFO (First-In, First-Out):** os pacotes são transmitidos estritamente na ordem em que chegaram à fila (é a fila do supermercado). *Figura: chegadas P3, P2, P1 → saída (envio).*

**2. Políticas de descarte (Drop Policies)**
- **Tail Drop (descarte de cauda):** abordagem padrão. O roteador simplesmente descarta o pacote que acabou de chegar, pois não há espaço.
- **Drop Priority:** descarta pacotes com base em prioridades de classe (descarta tráfego de vídeo antes do tráfego de voz, por exemplo).
- **Random Drop:** descarta pacotes aleatoriamente antes mesmo de a fila encher completamente (técnica usada no *Active Queue Management* — AQM).

## Slide 18/36 — Políticas de Descarte (Packet Drop)
- **Causa:** taxa de chegada da *switch fabric* > taxa de transmissão da linha por tempo suficiente para lotar o buffer.
- **Tail Drop (descarte de cauda):** a política mais simples: se o buffer está cheio, o novo pacote que chega é simplesmente descartado.
- **AQM (Active Queue Management):** o roteador descarta (ou marca) pacotes antes do buffer lotar para avisar a fonte (TCP) para diminuir a velocidade. Exemplo: **RED (Random Early Detection)**.
- *Figura:* capacidade do buffer cheia; um pacote novo chega e é "DESCARTE!" (Tail Drop).
- **Impacto no TCP:** o descarte é o sinal que o TCP usa para detectar congestionamento e reduzir sua janela de envio (controle de congestionamento).

## Slide 19/36 — Por que Escalonar? (Scheduling)
- **Contenção de recursos:** diferentes fluxos (VoIP, vídeo, web) competem pelo mesmo link de saída limitado.
- **Diferenciação de serviço (QoS):** tráfego de tempo real (voz) não pode esperar; tráfego de dados (e-mail) tolera atrasos.
- **Justiça (fairness):** impedir que um único fluxo "faminto" monopolize toda a banda do roteador.
- *Figura:* filas de Alta Prioridade (Voz) e Baixa Prioridade (Web) → Escalonador → Link de saída. Lógica: "Quem é o próximo?" (FIFO, prioridade, Round Robin).
- **Impacto político:** o algoritmo de escalonamento é onde a **Neutralidade da Rede** é aplicada ou violada.

## Slide 20/36 — Políticas de Escalonamento: Prioridade
- **Lógica central:** sempre envia o pacote da fila de maior prioridade que não esteja vazia.
- **Classificação:** pacotes são marcados em classes com base em campos de cabeçalho (IP origem/destino, portas TCP/UDP) e marcações específicas (bits DiffServ no IPv4/IPv6).
- **Exemplo no mundo real:** triagem em pronto-socorro (casos graves passam à frente) ou embarque prioritário em aeroportos.
- *Figura:* Classificador/Marcador → fila 1 (Alta Prioridade — VoIP) e fila 2 (Baixa Prioridade — e-mail) → Seletor → Saída.
- **O risco: starvation (inanição).** Se a fila de alta prioridade nunca esvaziar, os pacotes de baixa prioridade nunca serão enviados.

## Slide 21/36 — Políticas de Escalonamento: Round Robin (RR)
- **Lógica central:** o escalonador percorre as classes de forma cíclica (circular).
- **Funcionamento:** varre as filas das classes sequencialmente; envia um pacote completo de cada classe (se disponível) antes de passar para a próxima.
- **Vantagem:** elimina o problema de starvation (inanição); nenhuma classe fica sem transmitir por tempo indefinido.
- **Exemplo no mundo real:** um dealer distribuindo cartas em um jogo, ou o compartilhamento de tempo de CPU em sistemas operacionais multitarefa.
- *Figura:* seletor cíclico girando entre filas (1, 2, 3, 4…) e o link de saída.

## Slide 22/36 — Políticas de Escalonamento: Weighted Fair Queuing (WFQ)
- **Conceito:** generalização do Round Robin: cada classe *i* tem um peso *wᵢ*.
- **Funcionamento:** por ciclo, a classe *i* recebe *wᵢ / Σwⱼ* da banda.
- **Exemplo:** 100 Mbps, peso 3 (A) vs 1 (B) ⇒ A garante 75 Mbps no congestionamento.
- **Vantagem:** banda mínima garantida e isolamento entre fluxos.
- **Exemplo:** ISPs priorizando streaming/jogos (70%) sobre BitTorrent (30%).
- *Figura:* classes com peso w = 3 e w = 1 → escalonador WFQ → vazão proporcional.

## Slide 23/36 — Resumo: A Jornada do Pacote no Plano de Dados
Fluxo completo de um pacote que atravessa o Plano de Dados:
1. **Chegada e descentralização (entrada):** o pacote chega. A porta de entrada extrai o IP de destino e faz o *match* (correspondência de prefixo mais longo — LPM) em sua memória local, em velocidade de hardware.
2. **A travessia (comutação):** o elemento de comutação transfere o pacote da porta de entrada para a porta de saída apropriada em nanossegundos.
3. **Gargalos e enfileiramento (saída):** se os pacotes chegarem mais rápido do que a capacidade do link de saída, eles são armazenados em buffers.
4. **Garantia de qualidade (QoS):** o roteador decide quem é transmitido primeiro aplicando políticas de escalonamento (prioridade, RR, WFQ) e descarta pacotes se houver esgotamento de memória (*Tail Drop*).

**Nota:** o objetivo supremo do Plano de Dados é um só: processar o pacote na "velocidade da linha" (*line rate*). Tudo no roteador moderno é desenhado em hardware descentralizado para evitar que a rede trave.

## Slide 24/36 — Próximos Passos: O Ecossistema da Rede
Até agora, olhamos para dentro da caixa (como o roteador funciona no nível de hardware e filas). A partir de agora, vamos olhar para o que viaja dentro dessa rede.
- *Figura:* Plano de Dados (hardware e filas) → transição → O Protocolo IP (estrutura e endereçamento).

**O que estudaremos a seguir?**
- **O datagrama IPv4:** como é estruturado o cabeçalho que o roteador acabou de ler na porta de entrada?
- **Fragmentação:** o que acontece quando um datagrama é grande demais para passar em um link físico (MTU)?
- **Endereçamento e sub-redes:** como a Internet distribui os endereços IP (CIDR e máscaras)?

## Slide 25/36 — A Camada de Rede da Internet: O Ecossistema
A camada de rede é um ecossistema onde o Plano de Controle e o Plano de Dados interagem continuamente para garantir a entrega e o monitoramento.
- *Figura:* Camada de Transporte (TCP, UDP) acima; Camada de Rede contendo: **Plano de Controle (software)** — protocolos de roteamento (seleção de caminho: OSPF, BGP) e protocolo ICMP (relatórios de erros e diagnósticos); **Plano de Dados (hardware)** — protocolo IP (endereçamento e datagrama) e tabela de encaminhamento; setas "Atualiza rotas", "Consulta", "Gera erro (TTL=0)"; abaixo Camada de Enlace e Camada Física.
- **Plano de Controle:** fornece a inteligência; calcula as melhores rotas e sinaliza problemas (ICMP).
- **Plano de Dados:** executa o trabalho pesado; lê o cabeçalho IP e comuta pacotes em velocidade de linha.

## Slide 26/36 — Anatomia do Datagrama IPv4 (Cabeçalho de 20 Bytes)
O cabeçalho IPv4 possui **20 bytes fixos (5 linhas de 32 bits)** quando não há opções.

*Estrutura (32 bits por linha):*
- Linha 1: Versão (4 bits) · IHL (4 bits) · Tipo de Serviço / DiffServ (8 bits) · Comprimento Total do Datagrama (16 bits)
- Linha 2: Identificador — ID (16 bits) · Flags (3 bits) · Offset de Fragmentação (13 bits)
- Linha 3: Tempo de Vida — TTL (8 bits) · Protocolo Superior (8 bits) · Checksum do Cabeçalho (16 bits)
- Linha 4: Endereço IP de Origem (32 bits)
- Linha 5: Endereço IP de Destino (32 bits)
- Em seguida: Dados (carga útil / segmento TCP ou UDP). "20 bytes de overhead".

**Campos destacados**
- **TTL (Time to Live):** decrementado a cada salto; evita loops infinitos.
- **Protocolo:** indica para quem entregar no destino (6 = TCP, 17 = UDP, 1 = ICMP).
- **ID, Flags e Offset:** usados para fragmentação caso o pacote exceda o MTU do enlace.
- **Checksum:** recalculado em todo roteador (pois o TTL muda!).

---

# PARTE 4 — Como Endereçar os Hosts: Sub-redes, CIDR e Máscaras

## Slide 27/36 — Conceitos Básicos do Endereçamento IPv4
O endereço IP atua como o **localizador lógico** de um dispositivo na Camada de Rede. Ao contrário do endereço MAC (que é plano e gravado no hardware), o IP possui uma estrutura hierárquica que facilita o roteamento global.

*Exemplo:* 11000000 . 10101000 . 00000001 . 00001010 = 192 . 168 . 1 . 10 (notação decimal pontuada, para facilitar a leitura humana). Comprimento total: 32 bits (2³² ≈ 4,3 bilhões de endereços).

**1. Estrutura binária**
- Um IPv4 tem exatamente 32 bits de comprimento.
- É dividido em 4 octetos (blocos de 8 bits / 1 byte).
- Cada octeto pode assumir valores decimais de 0 a 255.

**2. Divisão hierárquica**
- Todo IP é dividido logicamente em duas partes (separadas pela máscara):
  - **Prefixo (rede):** identifica a sub-rede (o "bairro").
  - **Sufixo (host):** identifica a interface específica (a "casa").

## Slide 28/36 — Fragmentação e Remontagem IP
- **MTU (Maximum Transmission Unit):** limite físico do quadro de enlace (Ethernet = 1500 bytes).
- **Processo:** datagramas maiores são divididos nos roteadores; a remontagem ocorre apenas no destino final.

*Exemplo da figura (Origem → R1 → R2 → Destino, com remontagem no destino), enlace com MTU = 1500 bytes:*
- Datagrama original: **ID = 777, MF = 0, Off = 0 (4000 B)**.
- **1º fragmento:** ID = 777, MF = 1, Off = 0 (1500 B: 20 B + 1480 B).
- **2º fragmento:** ID = 777, MF = 1, Off = 185 (1500 B: 20 B + 1480 B).
- **3º fragmento:** ID = 777, MF = 0, Off = 370 (1040 B: 20 B + 1020 B).
- (1480/8 = 185.)

**Por que Off = 185?** O campo Offset tem 13 bits e conta blocos de 8 bytes de dados (1480 bytes de dados ÷ 8 = 185).

**No IPv6:** roteadores não fragmentam mais! Se o pacote excede o MTU, o roteador descarta e envia um **ICMPv6 Packet Too Big** para a origem ajustar o tamanho.

## Slide 29/36 — Endereçamento IPv4: Interfaces de Rede
O endereço IP não identifica o computador em si, mas sim a **interface de rede** (a fronteira física ou lógica entre o dispositivo e o enlace).

**Características de interfaces**
- **Hosts:** geralmente possuem 1 ou 2 interfaces (ex.: placa Ethernet cabeada + placa Wi-Fi).
- **Roteadores:** obrigatoriamente possuem múltiplas interfaces, pois sua função é interligar redes distintas.
- **Regra fundamental:** cada interface do roteador pertence a uma sub-rede diferente!

*Figura:* roteador R com três sub-redes — **223.1.1.0/24** (interfaces 223.1.1.1 [roteador], 223.1.1.2, 223.1.1.4), **223.1.2.0/24** (223.1.2.1 [roteador], 223.1.2.2, 223.1.2.9) e **223.1.3.0/24** (223.1.3.1 [roteador], 223.1.3.27).

## Slide 30/36 — A Hierarquia do IP: A Analogia Postal
O endereçamento IP funciona exatamente como o sistema de correios. Os roteadores no núcleo da Internet não precisam saber onde está o seu computador, apenas onde está o seu país ou provedor.

| Analogia postal | Equivale a (IP) |
|---|---|
| País — Brasil | Continente / RIR (LACNIC) — **200.0.0.0/8** |
| Estado / Cidade — Paraná / Curitiba | Provedor regional (ISP) — **200.17.0.0/16** |
| Instituição / Empresa — Universidade Tecnológica | Rede principal da instituição — **200.17.98.0/20** |
| Departamento — Engenharia de Computação | Sub-rede (VLAN) interna — **200.17.98.0/24** |
| Destino final — Computador do laboratório | Endereço IP do host — **200.17.98.45** |

O prefixo vai ficando mais longo e específico (**agregação de rotas**).

**A mágica da agregação de rotas:**
- Um roteador no Japão não tem a rota para 200.17.98.45. Ele tem apenas uma rota genérica dizendo: "Tudo que começa com 200.0.0.0/8, envie para a América Latina".
- O IP vai sendo afunilado a cada salto, até chegar ao roteador local da Engenharia.

## Slide 31/36 — O que é uma Sub-rede (Subnet)?
Uma sub-rede é um agrupamento lógico de interfaces que partilham o mesmo prefixo de rede e se comunicam diretamente sem passar por um roteador.

**Para identificar as sub-redes:** desconecte mentalmente cada interface do roteador e dos hosts. Cada "ilha" isolada resultante constitui uma sub-rede independente.

**A regra de ouro**
- **Mesma sub-rede:** resolvido na Camada 2 (switches).
- **Sub-redes diferentes:** exige a Camada 3 (roteador).

*Figura:* Sub-rede 1 — 223.1.1.0/24 (hosts 223.1.1.2 e 223.1.1.3 ligados ao Switch 1); Sub-rede 2 — 223.1.2.0/24 (hosts 223.1.2.2 e 223.1.2.3 ligados ao Switch 2); o roteador R com interfaces 223.1.1.1 e 223.1.2.1 liga as duas.

## Slide 32/36 — Endereçamento IP: CIDR
- **CIDR:** Classless InterDomain Routing.
- **Formato:** a.b.c.d/x, onde x é o número de bits do prefixo de rede.
- *Exemplo ilustrado:* 11001000 . 00010111 . 0001000|0 . 00000000 — parte da sub-rede (prefixo: 23 bits) | parte do host (9 bits).

**Análise técnica para 200.23.16.0/23**
- Máscara de rede: **255.255.254.0**.
- Total de IPs: 2^(32−23) = 2⁹ = **512 endereços**.
- IPs úteis: 512 − 2 = **510 hosts**.

**Nota:** o corte no bit 23 significa que o último bit do terceiro octeto e todos os bits do quarto octeto pertencem aos hosts.

## Slide 33/36 — Máscaras de Sub-rede: A Operação AND
Como o equipamento descobre o endereço da rede a que um IP pertence? Ele utiliza a **máscara de sub-rede** executando uma operação lógica **AND bit-a-bit** com o endereço IP.

**Exemplo prático: encontrando a sub-rede**

| Campo | Decimal | Representação binária (32 bits) |
|---|---|---|
| Endereço IP | 200.23.16.14 | 11001000 00010111 00010000 00001110 |
| Máscara (/23) | 255.255.254.0 | 11111111 11111111 11111110 00000000 |
| Rede (AND) | 200.23.16.0 | 11001000 00010111 00010000 00000000 |

**Regra do AND lógico em hardware**
- Onde a máscara tem **1**, o bit do IP original "desce" intacto e é preservado (porção de rede — 23 bits).
- Onde a máscara tem **0**, o resultado é forçado a zero (porção de host eliminada — 9 bits).

## Slide 34/36 — A Decisão Crítica: Entrega Local vs. Remota
Quando um Host A quer enviar um pacote para um Host B, o sistema operacional de A faz **duas contas de AND lógico** para decidir o destino do pacote:
1. Aplica a sua máscara ao seu próprio IP → **Minha Rede**.
2. Aplica a sua máscara ao IP de B → **Rede de Destino**.

**Cenário 1: Minha Rede == Rede de Destino**
- **Significado:** o destino está na mesma sub-rede.
- **Ação:** o host envia o quadro diretamente para o MAC do destino através do switch local (Camada 2). O roteador não é envolvido.

**Cenário 2: Minha Rede ≠ Rede de Destino**
- **Significado:** o destino está numa sub-rede diferente (ex.: na Internet).
- **Ação:** o host empacota o datagrama num quadro endereçado ao MAC do seu **Gateway Padrão** (o roteador). O roteador assume a entrega a partir daí.

## Slide 35/36 — Na Prática: O Papel da Interface do Gateway
O Host A não envia pacotes "para o roteador" de forma genérica. Ele envia para a **interface específica** do roteador que pertence à sua mesma sub-rede (10.0.0.1).

*Figura:* Sub-rede local 10.0.0.0/24 com Host A (10.0.0.2), Host B (10.0.0.5), Switch e Roteador (interface local/gateway 10.0.0.1; interface externa) ligado ao Servidor Web (8.8.8.8).
- **Cenário 1 (10.0.0.5):** fica dentro da própria sub-rede.
- **Cenário 2: destino 8.8.8.8 (rede diferente):** o quadro Ethernet vai para o MAC da interface 10.0.0.1.

**A regra de ouro do encaminhamento:** o Host A só consegue alcançar na Camada 2 a interface do roteador que partilha o mesmo prefixo de rede (10.0.0.x).

## Slide 36/36 — Ponto de Controle: A Camada de Rede
Os quatro pilares fundamentais que constroem a Internet:

**1. Arquitetura e hardware**
- **Plano de Dados:** focado no encaminhamento local em velocidade de hardware (*line rate*), usando cópias descentralizadas da tabela de rotas.
- **Enfileiramento:** buffers absorvem gargalos. Políticas (prioridade, RR, WFQ) decidem a ordem de saída.

**2. O datagrama IPv4**
- O "envelope" padrão da Internet, carregando os IPs de origem e destino (com 20 bytes de overhead).
- **Fragmentação:** divide pacotes grandes para caberem no link físico (MTU). A remontagem é feita apenas no destino.

**3. Sub-redes e interfaces**
- O IP está sempre atrelado à placa de rede (interface).
- **Sub-redes:** são "ilhas" isoladas. O tráfego interno flui pelo switch. Tráfego externo exige a intervenção do gateway padrão (roteador).

**4. CIDR e roteamento**
- A máscara atua via AND lógico, separando a porção de rede da porção de host.
- **Hierarquia:** IPs funcionam como CEPs postais. Isso permite agrupar rotas e usar o prefixo mais longo (LPM) para acelerar a busca.

**O Grande Quadro:** o núcleo da rede tem uma única e veloz missão: ler o IP de destino, bater com o prefixo mais longo na tabela, e comutar o pacote para a interface de saída antes que o próximo pacote chegue.

---

# AULA 8 — Camada de Rede: DHCP, NAT, Escassez de IPv4 e IPv6
*(Camada 3 do Modelo OSI · Profa. Anelise Munaretto e Prof. Mauro Fonseca · DAINF – UTFPR · Referência: Kurose & Ross. O arquivo dos slides mantém na capa o título "Camada de Rede: Plano de Dados".)*

## Roteiro da aula (slide 2/45)
1. Como o Host Obtém seu IP: DHCP e Automação
2. Como Lidar com a Escassez: Hierarquia, NAT e o Fim do IPv4
3. Para Onde Vamos: O Protocolo IPv6

## Slide 3/45 — Revisão da Aula 7: Plano de Dados
**O que já vimos**
- Funções da camada de rede: encaminhamento (plano de dados) vs. roteamento (plano de controle).
- Plano de dados: tabelas e Longest Prefix Match; roteador (portas de entrada/saída), buffers e escalonamento (prioridade, RR, WFQ).
- Plano de controle: tradicional (algoritmos nos roteadores) vs. SDN (controlador centralizado).
- Endereçamento IPv4: sub-redes, CIDR, máscaras (AND) e o papel do gateway.

**Nesta aula (8)**
- DHCP: como o host obtém seu IP automaticamente.
- Escassez de endereços: hierarquia global, NAT e o esgotamento do IPv4.
- IPv6: o protocolo que resolve a escassez.

---

# PARTE 1 — Como o Host Obtém seu IP: DHCP e Automação

## Slide 4/45 — Como um host obtém um endereço IP?
Para participar da rede, um host precisa de uma identidade única. Existem dois caminhos principais para essa atribuição:

**Configuração estática**
- **Manual:** o administrador grava o IP em arquivos ou janelas do sistema.
- **Onde encontrar:** Windows — Central de Rede → Propriedades TCP/IPv4; UNIX/Linux — arquivos como `/etc/network/interfaces` ou `nmcli`.
- **Uso:** comum em servidores e equipamentos de infraestrutura.

**Configuração dinâmica**
- **DHCP (Dynamic Host Configuration Protocol).**
- **Plug-and-Play:** o host "pede" um IP ao entrar na rede e o recebe automaticamente.
- **Vantagens:** *mobilidade* (perfeito para notebooks e celulares) e *eficiência* (reutiliza IPs de dispositivos desconectados).

**Onde fica o servidor DHCP?** Na prática, em redes domésticas ou pequenas empresas, o servidor DHCP não é um servidor dedicado, mas um **serviço embutido no roteador Wi-Fi**.

## Slide 5/45 — Cenário DHCP cliente-servidor
*Figura:* um roteador R liga três sub-redes: 223.1.1.0/24 (interfaces 223.1.1.1, 223.1.1.2, 223.1.1.3, 223.1.1.4), 223.1.2.0/24 (223.1.2.1, 223.1.2.2, 223.1.2.9, onde está o **Servidor DHCP**) e 223.1.3.0/24 (223.1.3.1, 223.1.3.2, 223.1.3.27). Um **cliente DHCP chegando** precisa de endereço nesta rede.

## Slide 6/45 — O Processo DHCP: O Ciclo DORA
Como um host recém-conectado (que ainda não tem IP) consegue falar com o servidor? Ele utiliza **mensagens de broadcast** ("grita" para toda a rede local).

*Troca entre o Cliente recém-chegado (IP: 223.1.2.5 na figura) e o Servidor DHCP:*
1. **DHCP Discover** (broadcast): "Tem algum servidor DHCP aí?"
2. **Offer** (broadcast): "Sou um servidor! Tenho este IP para você."
3. **Request** (broadcast): "Eu aceito esse endereço IP oferecido!"
4. **ACK** (broadcast): "Confirmado! O IP é seu. Pode usar."

## Slide 7/45 — DHCP: Muito mais que um simples IP
O DHCP não entrega apenas o endereço IP. Para que o host consiga navegar na rede perfeitamente, o servidor envia um "pacote de configuração" completo na sua mensagem de resposta.

**Parâmetros adicionais fornecidos pelo DHCP**
- **A máscara de sub-rede:** informa ao cliente qual é a porção de rede e qual é a porção de host do seu novo IP.
- **Endereço do roteador (gateway padrão):** o IP do roteador de primeiro salto para onde o cliente deve enviar o tráfego destinado a outras redes.
- **Nome e IP do servidor DNS:** para que o cliente consiga traduzir URLs (como www.utfpr.edu.br) em endereços IP válidos.

**Atenção crítica: o IP não tem validade sem a máscara!**
- Se o DHCP entregasse apenas o IP, a máquina não teria como calcular o seu próprio endereço de rede.
- Sem saber onde a sua rede começa e termina, o host não consegue distinguir se um destino é local ou remoto. O resultado é que ele ficaria incapaz de comunicar até mesmo com os equipamentos conectados no mesmo switch físico.

## Slide 8/45 — O Encapsulamento do DHCP: Camada por Camada
Embora o DHCP sirva para configurar o IP (Camada de Rede), ele próprio é um **protocolo de Aplicação**. Para viajar pelo cabo, a sua mensagem é "embrulhada" em sucessivos cabeçalhos pelas camadas inferiores:
- 5. **Aplicação:** Mensagem DHCP
- 4. **Transporte:** UDP + Mensagem DHCP
- 3. **Rede:** IP + UDP + Mensagem DHCP
- 2. **Enlace:** Ethernet + IP + UDP + Mensagem DHCP

**Lendo o pacote (o roteador faz o inverso)**
- **Enlace:** lê o MAC de destino (identifica o broadcast FF:FF:FF:FF:FF:FF).
- **Rede:** lê o IP de destino (identifica o broadcast 255.255.255.255).
- **Transporte:** lê a porta UDP de destino (porta 67 indica que é tráfego DHCP).
- **Aplicação:** só então a mensagem DHCP limpa é entregue ao serviço.

## Slide 9/45 — Exemplo Prático: A Viagem do Pacote DHCP
Quando um dispositivo se conecta, ele precisa enviar a mensagem DHCP, mas ainda não tem IP e não sabe quem é o servidor. A solução é encapsular o pedido utilizando endereços de broadcast.

*Cenário:* Notebook cliente (ainda sem IP) e Roteador (servidor DHCP, IP 192.168.1.1) na rede local (LAN).
- **Ethernet:** Dest MAC = FF:FF:FF:FF:FF:FF (broadcast).
- **IP:** Origem = 0.0.0.0 → Dest = 255.255.255.255.
- **UDP:** Porta origem 68 → Porta destino 67.
- **Payload DHCP:** pedido de parâmetros de rede.

**DHCP ACK (resposta do servidor)**
- Seu novo IP: **192.168.1.101**.
- Máscara de sub-rede: **255.255.255.0**.
- Roteador (gateway): **192.168.1.1**.
- Servidor DNS: **68.87.71.226**.

**A mágica do encapsulamento**
- O switch recebe o MAC FF:FF:FF:FF:FF:FF e inunda todas as portas (exceto a de origem).
- O roteador recebe o quadro, extrai o pacote UDP e entrega ao serviço DHCP, que gera o "contrato de aluguel" (ACK) para o cliente.

## Slide 10/45 — DHCP na Prática: Análise do Wireshark
Ao capturar o tráfego da rede com o Wireshark, podemos ler o interior exato dos pacotes. Contraste entre o que o cliente pede e o que o servidor devolve:

**1. Mensagem do cliente (Boot Request)**
- Message type: Boot Request (1)
- Client IP address: 0.0.0.0
- Client MAC: 00:16:03:23:68:8a
- Option (53) DHCP Message Type = Request
- Option (50) Requested IP = 192.168.1.101
- Option (55) Parameter Request List: Item 1: Subnet Mask · Item 3: Router · Item 6: Domain Name Server

**2. Resposta do servidor (Boot Reply)**
- Message type: Boot Reply (2)
- Client IP address: 192.168.1.101
- Next server IP: 192.168.1.1
- Option (53) DHCP Message Type = ACK
- Option (1) Subnet Mask = 255.255.255.0
- Option (3) Router = 192.168.1.1
- Option (6) DNS = 68.87.71.226

**Destaques da captura**
- O IP inicial do cliente é 0.0.0.0 porque ele ainda não possui uma identidade.
- A "mágica" acontece na Opção 55: o cliente não espera os dados passivamente; ele envia uma lista requisitando ativamente a máscara, o roteador e o DNS.

---

# PARTE 2 — Como Lidar com a Escassez: Hierarquia, NAT e o Fim do IPv4

## Slide 11/45 — Endereços IP: como obter um?
**Pergunta:** como uma rede (por exemplo, uma universidade ou empresa) obtém a sua parte da sub-rede do endereço IP?
**Resposta:** ela obtém uma parte alocada do espaço de endereços do seu provedor de serviços (ISP).

**Exemplo de divisão CIDR (o provedor dividindo o seu bloco)**
- O ISP possui o grande bloco **200.23.16.0/20** (20 bits de prefixo).
- Ele decide dividir esse espaço em **8 sub-redes** menores para 8 clientes (organizações).
- Para criar 8 blocos (2³ = 8), ele "empresta" 3 bits da porção de host. A nova máscara será **/23**.

| Entidade | Endereço IP (binário) | Notação CIDR |
|---|---|---|
| ISP | 11001000 00010111 00010000 00000000 | 200.23.16.0/20 |
| Organização 0 | 11001000 00010111 00010000 00000000 | 200.23.16.0/23 |
| Organização 1 | 11001000 00010111 00010010 00000000 | 200.23.18.0/23 |
| Organização 2 | 11001000 00010111 00010100 00000000 | 200.23.20.0/23 |
| ... | ... | ... |
| Organização 7 | 11001000 00010111 00011110 00000000 | 200.23.30.0/23 |

**Entendendo a mágica:** os 20 bits iniciais mantiveram-se idênticos para todos (pois pertencem ao ISP). Os 3 bits adicionais variam de 000 a 111, criando as 8 sub-redes distintas.

## Slide 12/45 — Endereçamento hierárquico: rotas mais específicas
O endereçamento hierárquico permite a propagação eficiente de informação de roteamento. A Internet não precisa conhecer as rotas individuais de cada organização, a menos que haja uma exceção.

*Figura:* o **Fly-By-Night-ISP** anuncia à Internet "Envie-me tudo começando com 200.23.16.0/20" e atende as organizações Org 0 (200.23.16.0/23), Org 2 (200.23.20.0/23), … Org 7 (200.23.30.0/23). O **ISPs-R-Us** anuncia "Envie-me tudo começando com 199.31.0.0/16 **ou a rota específica 200.23.18.0/23**" e atende a Org 1 (200.23.18.0/23).

**A exceção (rotas mais específicas):** o provedor ISPs-R-Us possui uma rota mais específica para a Organização 1. Devido à regra de Correspondência de Prefixo Mais Longo (LPM), o tráfego destinado a 200.23.18.0/23 será direcionado pela Internet para o ISPs-R-Us, ignorando o bloco genérico do Fly-By-Night.

## Slide 13/45 — Endereçamento IP: A Hierarquia no Brasil
Vimos como o provedor divide um bloco para os seus clientes. Mas de onde o próprio ISP tira esses endereços? Existe uma cadeia de delegação rigorosa desde a autoridade global até chegarmos à nossa rede.

*Cadeia:* **ICANN / IANA** (autoridade global) → **LACNIC** (América Latina / Caribe) → **NIC.br / Registro.br** (nacional, Brasil) → **Provedores (ISPs)** comerciais (ex.: Copel, Vivo) e **RNP** (rede acadêmica) → usuário doméstico, **UTFPR** (campus Curitiba) etc.

**O caminho do IP na prática**
- A ICANN gerencia o espaço global e entrega grandes blocos para os registros regionais (LACNIC).
- O NIC.br administra os recursos no Brasil e repassa blocos menores para provedores comerciais e sistemas autônomos (como a RNP, que conecta as universidades públicas).

## Slide 14/45 — De onde vêm os endereços IP no Brasil? (NIC.br)
Vimos como um provedor de acesso (ISP) distribui IPs localmente via DHCP. Mas como o próprio ISP brasileiro consegue o seu grande bloco inicial de endereços de forma legalizada?

**A hierarquia de delegação**
- A ICANN gerencia o espaço global e entrega grandes blocos aos registros regionais, como o LACNIC (América Latina e Caribe).
- No Brasil, o **NIC.br** (através do departamento **Registro.br**) é a entidade nacional exclusiva que recebe os blocos do LACNIC e os administra.
- É o NIC.br quem aloca blocos de IPv4 e IPv6 para os provedores comerciais (ISPs) e para a rede acadêmica (RNP).

**Agregação e eficiência global**
- O Registro.br também gerencia a infraestrutura raiz do DNS nacional (todos os domínios terminados em .br).
- **Agregação de rotas:** se o NIC.br delega o grande bloco **177.0.0.0/15** para um ISP brasileiro, os roteadores no Japão ou na Europa precisam de uma única rota na tabela para alcançar todos os milhares de clientes desse ISP.

**Sistemas Autônomos (AS):** para que uma universidade ou provedor possa solicitar um bloco próprio de IPs diretamente ao Registro.br, ela precisa registrar-se como um Sistema Autônomo, recebendo um **ASN (Autonomous System Number)**.

## Slide 15/45 — A Escassez do IPv4 e Endereços Privados
O IPv4 possui cerca de 4,3 bilhões de endereços. Com a explosão de dispositivos globais, os IPs públicos esgotaram rapidamente. A primeira solução paliativa foi a criação dos **endereços privados**.

**Intervalos reservados (não roteáveis na Internet)**
- **Classe A:** 10.0.0.0 a 10.255.255.255 (prefixo /8)
- **Classe B:** 172.16.0.0 a 172.31.255.255 (prefixo /12)
- **Classe C:** 192.168.0.0 a 192.168.255.255 (prefixo /16)

**A regra de ouro dos IPs privados**
- Qualquer pessoa pode usar estes endereços livremente na sua rede local (empresa, laboratório, casa).
- Contudo, eles não permitem acesso direto à Internet global. Roteadores de núcleo descartam imediatamente qualquer pacote com IP de origem privado.
- Para acessar a Internet usando um IP privado, é obrigatório passar por um mecanismo de tradução na borda da rede (**NAT**).

## Slide 16/45 — A Fronteira: Rede Privada vs. Internet
Dispositivos com endereços privados não são visíveis ou roteáveis na rede global. O roteador atua como um tradutor (NAT), permitindo que múltiplos dispositivos internos compartilhem um único IP público.

*Figura:* Rede local (privada) com PC 1 (192.168.1.2), PC 2 (192.168.1.3) e Celular (192.168.1.4) ligados a um **Roteador NAT** que tem uma **interface LAN** (servidor DHCP) e uma **interface WAN** (cliente DHCP) para a Internet (rede pública) com **IP público dinâmico (DHCP do provedor)**.

**Transparência na LAN**
- O roteador atua como servidor DHCP.
- PCs e celulares recebem IPs privados automaticamente ao conectar.
- O usuário não precisa configurar nada ("plug-and-play").

**Dinâmica na WAN**
- O roteador atua como cliente DHCP perante o ISP.
- O IP público pode mudar, mas o NAT mantém as conexões internas ativas.
- A complexidade da troca de IPs é invisível para quem navega.

## Slide 17/45 — NAT: Network Address Translation
Com a escassez de IPs públicos e a criação dos endereços privados, surgiu um problema: pacotes com IP privado não podem navegar na Internet. O NAT resolve isso agindo como um "tradutor" na borda da rede.

**A ilusão do IP único**
- Para o mundo exterior (Internet), a rede local inteira parece ser um único dispositivo com um único endereço IP público.
- O provedor (ISP) precisa fornecer apenas um IP público, economizando drasticamente o espaço de endereçamento.

**Vantagens práticas do NAT**
- **Flexibilidade:** pode-se mudar os IPs dos dispositivos na rede local sem notificar o mundo exterior.
- **Independência:** pode-se trocar de provedor (mudar o IP público) sem reconfigurar a rede local.
- **Segurança passiva:** dispositivos internos não são explicitamente endereçáveis ou visíveis de fora.

**O desafio lógico:** se todos os computadores do laboratório partem para a Internet com o mesmo IP de origem, como é que o roteador sabe para qual computador deve entregar a resposta que volta do servidor web?

## Slide 18/45 — Como o NAT funciona? (A Tabela de Tradução)
Para distinguir as conexões de diferentes hosts que partilham o mesmo IP público, o roteador NAT altera não apenas o IP, mas também o **número da porta** (camada de transporte) dos pacotes.

**A regra de implementação (o que o roteador faz)**
1. **Pacotes de saída:** substitui o par (IP privado, porta original) pelo par (IP público do NAT, nova porta gerada). Exemplo: 10.0.0.1, 3345 vira 138.76.29.7, 5001.
2. **Armazenamento:** guarda essa relação exata na sua tabela NAT (138.76.29.7, 5001 ↔ 10.0.0.1, 3345).
3. **O servidor remoto:** recebe o pacote e responde para o endereço público e porta gerada (138.76.29.7, 5001), sem saber que o NAT existe.
4. **Pacotes de entrada:** o roteador recebe a resposta, consulta a tabela pela porta (5001), identifica o solicitante original (10.0.0.1, 3345) e reescreve o pacote para entrega interna.

**A tabela de tradução NAT**

| Lado WAN (Internet) | Lado LAN (rede local) | Aplicação |
|---|---|---|
| 138.76.29.7, Porta 5001 | 10.0.0.1, Porta 3345 | Navegador do Host 1 |
| 138.76.29.7, Porta 5002 | 10.0.0.2, Porta 3345 | Navegador do Host 2 |

**Nota:** observe que mesmo se dois PCs usarem a mesma porta interna (3345), o NAT os diferencia na Internet usando portas externas únicas (5001 e 5002).

## Slide 19/45 — Visualizando o Fluxo do NAT
O Host 10.0.0.1 solicita uma página web do Servidor 128.119.40.186. Acompanhe as mudanças no cabeçalho.

*Elementos:* Host local 10.0.0.1 — Roteador NAT (interface LAN 10.0.0.4, interface WAN 138.76.29.7) — Servidor Web 128.119.40.186.
1. **Saída original:** Origem: 10.0.0.1, 3345 → Destino: 128.119.x.x, 80.
2. **NAT altera a origem:** Origem: 138.76.29.7, 5001 → Destino: 128.119.x.x, 80.
3. **Resposta do servidor:** Origem: 128.119.x.x, 80 → Destino: 138.76.29.7, 5001.
4. **NAT desfaz a alteração:** Origem: 128.119.x.x, 80 → Destino: 10.0.0.1, 3345.

**Transparência total:** o NAT é completamente transparente para as pontas:
- O cliente (10.0.0.1) não percebe a troca de IP e acredita estar conectado diretamente ao servidor.
- O servidor acredita estar respondendo ao IP público 138.76.29.7.

**Capacidade:** graças ao campo de porta de 16 bits, o NAT suporta mais de 60.000 conexões por IP público.

## Slide 20/45 — A Arquitetura Comprometida: A Polêmica do NAT
Embora tenha salvo a Internet do colapso no final dos anos 90, o NAT é considerado uma "gambiarra" indesejada pelos puristas de redes.

**Violação de camadas**
- Pela teoria estrita, roteadores devem processar pacotes apenas até a Camada 3 (Rede / IPs).
- O NAT quebra esta regra, pois o roteador é forçado a ler e alterar os cabeçalhos TCP/UDP da Camada 4 (portas).

**Quebra do princípio fim-a-fim**
- A Internet foi desenhada para que qualquer host pudesse falar diretamente com outro (end-to-end).
- Como os hosts atrás de NAT não são visíveis externamente, criar servidores ou redes peer-to-peer (P2P) por trás de um NAT exige técnicas complexas de "travessia" (NAT Traversal).

**A verdadeira solução:** a falta de endereços não deveria ser mascarada por remendos como o NAT. A solução definitiva, projetada para a arquitetura da Internet, é a adoção em massa do **IPv6**.

---

# PARTE 3 — Para Onde Vamos: O Protocolo IPv6

## Slide 21/45 — A Evolução Necessária: O Protocolo IPv6
A principal motivação para o IPv6 foi puramente matemática: os 32 bits do IPv4 (4,3 bilhões) acabaram. O IPv6 expande o endereço para **128 bits**.

**Mudanças drásticas no formato**
- **Cabeçalho fixo:** o cabeçalho base do IPv6 tem exatos 40 bytes. Não há campo de opções variável (opções viraram extensões).
- **Sem checksum:** removido totalmente para reduzir o tempo de processamento em cada salto (a camada de transporte já faz essa verificação).

**Fim da fragmentação intermediária**
- No IPv4, os roteadores perdem tempo fragmentando pacotes.
- No IPv6, a fragmentação não é permitida nos roteadores. Se o pacote for muito grande, o roteador descarta e envia uma mensagem de erro "Pacote Muito Grande" via ICMPv6 para a origem ajustar o tamanho.

**Representação do endereço:** o IPv6 é escrito com 8 grupos de 16 bits em notação hexadecimal, por exemplo `2001:0DB8:AD1F:25E2:CADE:CAFE:F0CA:84C1`.

## Slide 22/45 — Formato do Datagrama IPv6
Diferente do IPv4, o cabeçalho IPv6 possui um comprimento fixo de 40 bytes. Isso agiliza o processamento nos roteadores, sem campos de comprimento variável no cabeçalho principal.

*Campos (da figura):* Ver · Prioridade · Flow Label (rótulo de fluxo) · Payload Length · Next Header · Hop Limit · Endereço de Origem (128 bits) · Endereço de Destino (128 bits) · Dados (payload).

**Campos principais**
- **Prioridade (Priority):** identifica a prioridade entre datagramas no fluxo.
- **Flow Label:** identifica datagramas que pertencem ao mesmo fluxo (conceito para QoS).

**Controle**
- **Next Header:** identifica o protocolo da camada superior (como TCP ou UDP).
- **Hop Limit:** equivalente ao TTL do IPv4; decrementado a cada salto.

## Slide 23/45 — IPv6: O que mudou em relação ao IPv4?
Para aumentar a velocidade de processamento nos roteadores (encaminhamento via hardware), o IPv6 removeu ou simplificou diversos campos do cabeçalho IPv4.

| Campo IPv4 | Situação no IPv6 | Justificativa técnica |
|---|---|---|
| Checksum | Removido | Redundante (camadas 2 e 4 já verificam) |
| Fragmentação | Removido | Roteadores não fragmentam; apenas os hosts |
| Opções | Alterado | Movidas para cabeçalhos de extensão externos |
| Tam. Cabeçalho | Removido | Desnecessário, pois o cabeçalho é fixo (40 B) |

- **Sem checksum de cabeçalho:** no IPv4, cada roteador precisava recomputar o checksum ao alterar o TTL. No IPv6, o roteador apenas decrementa o Hop Limit, agilizando o repasse.
- **Sem fragmentação intermediária:** se um pacote IPv6 é grande demais para o enlace, o roteador o descarta e avisa o host (ICMP Packet Too Big). O host deve ajustar o MTU.

**Conclusão:** o IPv6 foi desenhado para o pior caso: roteamento em altíssima velocidade. Menos campos para processar significa menor latência nos backbones.

## Slide 24/45 — Transição de Protocolos: Dual Stack
A transição total levará décadas. A abordagem mais comum hoje é o **Dual Stack (pilha dupla)**: os nós da rede rodam ambas as pilhas de protocolos simultaneamente.

*Figura:* um nó dual stack se comunica por IPv6 com um servidor IPv6-only e por IPv4 com um servidor IPv4-only.

**Como o nó escolhe?**
- O host consulta o DNS.
- Se o DNS retorna um registro **AAAA**, ele tenta usar IPv6.
- Se retorna apenas um registro **A**, ele usa IPv4.

**O desafio:** se um pacote IPv6 encontra um roteador que só entende IPv4 no meio do caminho, o pacote é descartado. Exige que todos os roteadores do caminho sejam atualizados.

**Limitação do Dual Stack:** embora seja o ideal, o Dual Stack não resolve o problema quando a "espinha dorsal" (core) da rede ainda é apenas IPv4. Para isso, precisamos do **tunelamento**.

## Slide 25/45 — Transição de Protocolos: Tunelamento
O tunelamento é a técnica de transportar datagramas IPv6 como payload (carga útil) de datagramas IPv4 para atravessar roteadores legados.

*Figura:* Host IPv6 (A) → Roteador de borda → [Túnel IPv4 na infraestrutura IPv4-only] → Roteador de borda → Host IPv6 (B). Dentro do túnel: Cabeçalho IPv4 + pacote IPv6 original.

**Visão dentro do túnel**
1. **Encapsulamento:** o roteador de entrada envolve o pacote IPv6 em um cabeçalho IPv4 (**protocolo 41**).
2. **Encaminhamento:** a rede IPv4 trata o pacote como um tráfego comum de dados.
3. **Desencapsulamento:** o roteador de saída remove o "envelope" IPv4 e entrega o IPv6 original.

**Ponto fundamental:** os roteadores no meio do caminho (na nuvem IPv4) não precisam saber nada sobre IPv6; eles apenas veem um datagrama IPv4 padrão.

## Slide 26/45 — Representação de Endereços IPv6
O IPv6 utiliza endereços de 128 bits, representados em hexadecimal. Para facilitar a leitura, dividimos o endereço em 8 grupos de 16 bits (hextetos) separados por dois-pontos (:).

`2001 : 0DB8 : AD1F : 25E2 : CADE : CAFE : F0CA : 84C1` — os 4 primeiros grupos formam o **prefixo de rede (64 bits)**; os 4 últimos, o **Interface ID (64 bits)**. Cada grupo tem 16 bits (4 dígitos hexadecimais).

**Regras de escrita**
- Hexadecimal (0–F).
- Case insensitive (A = a).
- **Zeros à esquerda:** podem ser omitidos. Ex.: `:0DB8:` → `:DB8:`.
- **Compressão de zeros (::):** um ou mais grupos consecutivos de zeros podem ser substituídos por `::`. **Atenção:** só pode ser usado uma única vez por endereço!

**Exemplo de simplificação:** `2001:0db8:0000:0000:0000:0000:0000:0001` → `2001:db8::1`.

## Slide 27/45 — Máscaras no IPv6: Notação de Prefixo
O IPv6 utiliza exclusivamente a notação CIDR para indicar o comprimento do prefixo (bits de rede).

*Exemplo:* `2001:0DB8:ABCD:0001 : 0000:0000:0000:0001 /64` — prefixo de rede (64) e Interface ID, com o tamanho do prefixo no final.

| Contexto | Prefixo | Escopo típico |
|---|---|---|
| Alocação global | /32 | Blocos para provedores (ISPs) |
| Designação de site | /48 | Empresas e campi universitários |
| Sub-rede local | /64 | Padrão para uma única rede LAN |

**SLAAC e o /64:** o prefixo /64 é o padrão absoluto para redes de usuários finais. Ele é obrigatório para que a autoconfiguração sem estado (SLAAC) funcione, permitindo que o host crie seu IP automaticamente.

## Slide 28/45 — Atribuição de IPs: O Método SLAAC
O SLAAC (Stateless Address Autoconfiguration) permite que um host obtenha sua configuração global de rede de forma totalmente autônoma, eliminando a necessidade de um servidor DHCPv6.

**Como funciona (independência de DHCP)**
- **Autossuficiência:** o host não busca um servidor; ele ouve os anúncios da rede.
- **RS (Router Solicitation):** o host "pergunta" se há roteadores presentes.
- **RA (Router Advertisement):** o roteador envia o prefixo (/64).
- **Auto-geração:** o host combina o prefixo com seu Interface ID (via EUI-64 ou aleatório) para formar seu IP global.
- *Figura:* Host IPv6 ↔ Roteador trocando RS e RA — "NÃO precisa de DHCPv6".

**Conceito "stateless" (sem estado):** no SLAAC, nenhum servidor central controla a rede. O roteador apenas "anuncia" as regras (o prefixo), e os hosts decidem seus próprios endereços finais.

**A máscara no SLAAC:** a máscara /64 é mandatória para garantir que o host tenha bits suficientes para gerar um ID único sem colisões.

## Slide 29/45 — Identificador de Interface: O Método EUI-64
O EUI-64 (Extended Unique Identifier) permite que um host gere a segunda metade do seu endereço IPv6 (64 bits) automaticamente a partir do seu endereço MAC (48 bits).

*Passo a passo da figura:*
1. **MAC address (48 bits):** `00:11:22 : 33:44:55` — OUI do fabricante + ID do dispositivo.
2. **Inserção do "recheio":** `0011:22` **FF:FE** `33:4455`.
3. **Inversão do 7º bit (U/L):** `0211:22FF:FE33:4455` — 00 (hex) = 0000 0000 (bin) ↓ 02 (hex) = 0000 0010 (bin).
4. **Interface ID final (64 bits):** `0211:22FF:FE33:4455`.

- **Bit U/L (Universal/Local):** invertido para indicar que o endereço foi gerado a partir de um MAC universal.
- **Privacidade:** como o MAC é único, o EUI-64 permite o rastreamento do hardware. Por isso, sistemas modernos preferem IDs aleatórios.

## Slide 30/45 — Privacidade no IPv6: Endereços Temporários
Para evitar que um host seja rastreado na Internet pelo seu endereço MAC, os sistemas operacionais modernos (RFC 4941) geram **dois endereços globais** simultâneos:

**1. Endereço público (SLAAC)**
- Estático e baseado no hardware (MAC) ou fixo.
- Uso: servidores, DNS, e para ser "encontrado" na rede.
- Registrado no DNS (registro AAAA).

**2. Endereço temporário**
- Randômico e com tempo de vida curto (muda diariamente).
- Uso: navegação web e iniciar conexões de saída.
- Protege a privacidade do usuário contra rastreio.

*Figura:* meu computador usa IP randômico para o site do banco e para a chamada de vídeo e usa o IP do DNS (fixo) para ser encontrado.

**A lógica da dualidade:** o banco vê seu IP temporário (você é anônimo para rastreadores). Porém, se alguém precisa enviar um arquivo ou iniciar uma conexão, usará o seu IP "oficial" que está apontado no DNS.

## Slide 31/45 — Atribuição de IPs: DHCPv6 (Stateful vs Stateless)
Quando o SLAAC não é suficiente ou quando se deseja controle centralizado, entra o **DHCPv6 (RFC 8415)**.

**Os dois modos de operação**
- **DHCPv6 Stateless (sem estado):** o host obtém o IP via SLAAC, mas usa o DHCPv6 apenas para pegar o DNS, domínio e outras opções (flags A = 1, O = 1).
- **DHCPv6 Stateful (com estado):** o servidor DHCPv6 controla tudo. Ele entrega o endereço IP e mantém o registro de qual host recebeu qual endereço (flag M = 1).

| Método | SLAAC | DHCPv6 | Controle do IP |
|---|---|---|---|
| Só SLAAC | Sim | Não | Host decide |
| Stateless DHCP | Sim | Sim | Host decide + opções |
| Stateful DHCP | Não | Sim | Servidor decide |

**Dica de prova:** no IPv6, você pode ter múltiplos endereços IP na mesma interface (um link-local e um ou mais globais), algo que não era comum no IPv4.

## Slide 32/45 — SLAAC: Além do Endereço IP
Se o host gera o próprio IP, como ele descobre para onde enviar os pacotes (gateway) e como traduzir nomes (DNS)?

**1. Descoberta do roteador (gateway)**
- É automático. O host identifica o endereço link-local (fe80::/10) do roteador que enviou o Router Advertisement.
- Esse endereço de origem torna-se o gateway padrão na tabela de roteamento do host.

**2. Descoberta do DNS (duas rotas possíveis)**
- **Via RA (RFC 8106):** o roteador inclui a opção RDNSS diretamente no anúncio do prefixo. O host aprende o DNS no mesmo pacote que aprende a rede.
- **Via DHCPv6 stateless:** o roteador avisa no RA (flag O = 1) que o host deve consultar um servidor DHCP apenas para informações adicionais (DNS, domínio etc.).

**Conclusão:** no IPv6, o host é muito mais independente. Ele utiliza as mensagens de controle da rede (ICMPv6) para se auto-configurar sem depender de um servidor central de endereços.

## Slide 33/45 — Endereços Especiais: O Link-Local (fe80::/10)
Todo dispositivo IPv6 deve gerar um endereço link-local para cada interface ativa. Ele é usado para comunicação dentro da mesma rede física (enlace).

*Estrutura:* prefixo /10 fixo `1111 1110 10` (FE80) + 54 bits zero + Interface ID (64 bits, identificador do dispositivo).

**Características do link-local**
- **Não roteável:** os roteadores nunca encaminham pacotes com origem ou destino link-local para fora do enlace.
- **Automático:** criado assim que a interface sobe (via EUI-64 ou aleatório).

**Para que serve?**
- Descoberta de vizinhos (Neighbor Discovery).
- Protocolos de roteamento (next-hop em tabelas de rotas).
- Configuração inicial antes de obter um IP global.

**Curiosidade técnica:** como o mesmo endereço link-local pode existir em interfaces diferentes, o SO usa um **Zone ID** (ex.: `fe80::1%eth0`) para saber por qual porta enviar o pacote.

## Slide 34/45 — Endereços Especiais e o Fim do Broadcast
No IPv6, não existe mais o endereço de broadcast. Ele foi substituído por grupos específicos de **multicast**, evitando que todos os hosts da rede processem pacotes desnecessários.

| Tipo | Endereço | Função / equivalente IPv4 |
|---|---|---|
| Loopback | ::1/128 | Teste local (equivale ao 127.0.0.1) |
| Não especificado | ::/128 | Host sem IP (equivale ao 0.0.0.0) |
| Multicast (todos) | ff02::1 | O substituto do broadcast |
| Multicast (roteadores) | ff02::2 | Fala apenas com os roteadores do segmento |

- **IPv4 broadcast:** todos processam o pacote, mesmo que não queiram (gera "tempestades").
- **IPv6 multicast:** apenas os membros do grupo processam. Os demais descartam na placa de rede.

**Por que o broadcast morreu?** O broadcast interrompia a CPU de todos os dispositivos na rede local. No IPv6, usamos o **Multicast de Nó Solicitado (Solicited-Node Multicast)**, que é muito mais cirúrgico: apenas o host alvo (ou poucos outros) realmente recebe a interrupção.

## Slide 35/45 — Endereços Multicast Bem Conhecidos
No IPv6, os endereços de multicast começam com o prefixo **ff00::/8**. A estrutura do endereço define não apenas o grupo, mas também o seu alcance (escopo).

*Estrutura:* FF (8 bits) · Flags · Scope · Group ID (112 bits). Flags: 0 = fixo. Scope: 1 = link, 2 = local, 5 = site.

| Endereço | Grupo de destino |
|---|---|
| ff02::1 | Todos os nós do enlace (All Nodes) |
| ff02::2 | Todos os roteadores do enlace (All Routers) |
| ff02::5 / ff02::6 | Roteadores OSPF |
| ff02::a | Roteadores EIGRP |
| ff02::1:2 | Agentes/servidores DHCPv6 |
| ff02::1:ffxx:xxxx | Solicited-Node Multicast (usado pelo NDP — Neighbor Discovery Protocol) |

**O Solicited-Node Multicast:** este é o endereço mais importante para substituir o ARP. Ele é gerado automaticamente a partir dos **últimos 24 bits** do endereço unicast do host. Quando você quer falar com um IP específico, você "chama" por este grupo de multicast reduzido.

## Slide 36/45 — Por que usar Multicast para achar um IP Unicast?
Para enviar um pacote unicast, o host precisa do endereço MAC do destino. Se ele não tem o MAC, como enviar a pergunta sem usar broadcast?

**O dilema do ovo e da galinha**
- Não posso usar unicast porque ainda não conheço o MAC de destino.
- Não quero usar broadcast para não interromper todos os hosts da rede local.

*Figura:* Host A (quer falar com IP_B) → Switch → Host B (alvo) recebe o **Neighbor Solicitation**; outros hosts (dormindo) têm o multicast descartado pelo hardware.

**A lógica do Solicited-Node (RFC 4291):** o IPv6 mapeia os últimos 24 bits do IP unicast para um grupo multicast. Isso garante que a pergunta chegue ao destino de forma quase unicast no nível de enlace, pois apenas o dono do IP (e quem tiver o mesmo final) processará o quadro.

**Resultado:** eficiência total. O switch encaminha o multicast apenas para as portas interessadas e as CPUs dos vizinhos não são interrompidas.

## Slide 37/45 — IPv6: O Cenário no Brasil e Motivações
O Brasil é um dos destaques globais na transição, ocupando posições de liderança na América Latina.

**Brasil na liderança**
- Adoção nacional superior a 45%.
- ISPs e operadoras brasileiras adotaram o dual-stack de forma agressiva nos últimos 5 anos.

**Por que a transição acelerou?**
- **Esgotamento do IPv4:** não há mais novos blocos para alocação.
- **Custo do CGNAT:** manter caixas de tradução de IPs é caro e complexo. O CGNAT (Carrier-Grade NAT), ou Large-Scale NAT (LSN), é uma camada adicional de NAT no ISP, e não apenas no roteador da sua casa.

**Eficiência na rede:** navegar em IPv6 costuma ser mais rápido! Sem a necessidade de passar pelo NAT do provedor, a latência diminui e o processamento é simplificado.

## Slide 38/45 — IPv6 no Mundo: Panorama 2026
Em 2026, a adoção global ultrapassou os 50%. O IPv6 tornou-se a camada primária de transporte, com o IPv4 operando como legado.

*Adoção por região (figura):* Ásia 58% · América do Norte 55% · Brasil 52% · Europa 50% · África 22%.

**Impulsionadores globais**
- China e Índia: redes 100% IPv6-only em larga escala.
- IoT industrial: bilhões de dispositivos novos usando apenas IPv6.

**Realidade brasileira**
- Estabilidade acima de 50% de adoção.
- Otimização de rotas em Curitiba e SP reduz latência em jogos e streaming.

**Status em 2026:** o tráfego de saída do Google e da Meta via IPv6 agora é o padrão; o IPv4 é mantido apenas via túneis ou CGNAT para compatibilidade.

## Slide 39/45 — O IPv6 e o "Fim" do NAT
O NAT foi criado como uma solução temporária para a escassez do IPv4. Com o IPv6, o NAT (como o conhecemos) torna-se desnecessário e até indesejado.

**O problema do NAT (IPv4)**
- Quebra o princípio end-to-end.
- Aumenta a latência (processamento de tradução).
- Dificulta aplicações P2P, VoIP e jogos online.
- **NAT não é firewall!** É apenas tradução.

**A solução IPv6**
- Cada dispositivo recebe um IP global único.
- Comunicação direta entre qualquer nó da rede.
- Segurança é feita por firewalls de estado (stateful), não por falta de endereço.

*Figura:* IPv4 — NAT requerido (gargalo e complexidade) × IPv6 — conexão direta (simplicidade e performance).

**NAT64: a exceção.** O único "NAT" comum no IPv6 é o NAT64, usado apenas para permitir que máquinas IPv6-only acessem servidores que ainda estão presos ao mundo IPv4.

## Slide 40/45 — Resumo Comparativo: IPv4 vs. IPv6

| Característica | IPv4 | IPv6 |
|---|---|---|
| Tamanho do endereço | 32 bits (2³²) | 128 bits (2¹²⁸) |
| Configuração de IP | Manual ou DHCP | SLAAC ou DHCPv6 |
| Checksum no cabeçalho | Sim (lento) | Não (mais rápido) |
| Fragmentação | Roteadores e hosts | Apenas os hosts |
| Tráfego "um para todos" | Broadcast | Multicast (mais eficiente) |
| Segurança (IPsec) | Opcional / adicional | Nativo (RFC 4301) |
| Mobilidade e anycast | Limitada | Nativa e otimizada |

**O legado (IPv4):** dependência crítica de NAT; cabeçalho de tamanho variável (opções); broadcast gera ruído na rede local.
**O padrão (IPv6):** hierarquia de endereçamento global; cabeçalho fixo (40 bytes) simplificado; fim do NAT e restauração do end-to-end.

O IPv6 não é apenas "mais endereços"; é uma reconstrução do protocolo para suportar a escala da Internet das Coisas (IoT) e altíssimas velocidades de roteamento.

## Slide 41/45 — Desenvolvimento Agnóstico: O Algoritmo Happy Eyeballs
Em um mundo dual-stack, o aplicativo não deve "escolher" um protocolo estaticamente. Ele deve ser capaz de usar o que for mais eficiente no momento.

- **Happy Eyeballs (RFC 8305):** algoritmo que tenta conexões IPv4 e IPv6 simultaneamente (com uma pequena vantagem de milissegundos para o IPv6).
- **Objetivo:** evitar que o usuário sofra com falhas de conectividade caso um dos protocolos esteja mal configurado na rede.
- *Figura:* Aplicação → DNS (resolve hostname) → tentativa IPv6 e tentativa IPv4 em paralelo → vencedor (menor latência).

**Regra para o desenvolvedor:** o IPv6 deve ser a preferência primária. Se a conexão falhar ou for significativamente mais lenta, o app faz o fallback transparente para IPv4.

## Slide 42/45 — Transparência na Camada de Transporte
Embora o TCP e o UDP funcionem de forma idêntica nas duas versões, existe uma dependência crítica no cálculo da integridade dos dados.

- **O pseudo-cabeçalho:** o checksum do TCP/UDP inclui o IP de origem e destino para garantir que o pacote não foi entregue ao host errado.
- **Impacto no desenvolvimento:** as bibliotecas de sistema (sockets) precisam ser informadas sobre a família de endereços para montar esse cabeçalho corretamente.

| Característica | AF_INET (IPv4) | AF_INET6 (IPv6) |
|---|---|---|
| Endereço | 32 bits | 128 bits |
| Estrutura C | sockaddr_in | sockaddr_in6 |
| Checksum | Usa 32 bits no pseudo-hdr | Usa 128 bits no pseudo-hdr |

**Boa prática: `getaddrinfo()`.** Evite funções legadas como `gethostbyname()`. Use `getaddrinfo()`, que é independente de protocolo e retorna uma lista de estruturas prontas para serem usadas tanto em IPv4 quanto em IPv6.

## Slide 43/45 — Requisitos de Mercado e Mobile
O desenvolvimento moderno exige compatibilidade total, especialmente no ecossistema mobile e redes operadoras (4G/5G).

**Exigência da Apple (iOS)**
- Desde 2016, todo app submetido à App Store deve suportar redes IPv6-only.
- Aplicativos que usam IPs fixos (hardcoded) são rejeitados.

**O problema do hardcoding**
- IPs fixos quebram em redes com NAT64/DNS64.
- Solução: use sempre nomes de domínio (FQDN). Ex.: `api.utfpr.edu.br`.

**Checklist do desenvolvedor**
1. Não use strings literais de IP (192.168...).
2. Não assuma que endereços IP têm sempre 32 bits de comprimento.
3. Teste seu app em um ambiente IPv6-only (NAT64).
4. Utilize bibliotecas de rede de alto nível (URLSession, OkHttp, Axios).

## Slide 44/45 — Resumo: O Plano de Dados na Camada de Rede
Concluímos nossa análise de como os dados são movidos localmente dentro dos roteadores e como as identidades (IPs) são atribuídas.
- **Encaminhamento:** baseado em tabelas de repasse (forwarding tables) e Longest Prefix Match.
- **IPv4:** legado funcional, mas limitado pela escassez e dependente de NAT/CGNAT.
- **IPv6:** o padrão atual. Traz simplicidade de cabeçalho, autoconfiguração (SLAAC) e escala massiva.
- **Desenvolvimento:** a transparência entre camadas permite a evolução do IP sem quebrar o TCP, desde que as aplicações sigam padrões agnósticos.

**Próxima aula: Plano de Controle** (algoritmos de roteamento, OSPF, BGP e SDN).

## Slide 45/45 — Tarefa de Casa: Revisão dos Conceitos
Para aprofundar o entendimento sobre endereçamento que discutimos hoje, é fundamental que você assista aos vídeos complementares abaixo. Eles detalham a diferença prática entre os tipos de endereços na Internet.
- **Atividade principal:** assistir ao vídeo "Os endereços IP não são todos iguais – parte 2" (https://youtu.be/63M61wttuMk).
- **Requisito prévio:** se ainda não assistiu ao vídeo anterior (parte 1), veja-o em https://youtu.be/jnuHODaLcO8.

**Dica de estudo:** ao assistir aos vídeos, tente identificar os conceitos de IP público, IP privado e o papel do NAT que discutimos em sala. Estes vídeos são essenciais para a compreensão sobre IPv6.

---

# AULA 9 — Camada de Rede: Plano de Controle
*(Camada 3 do Modelo OSI · Profa. Anelise Munaretto e Prof. Mauro Fonseca · DAINF – UTFPR · Referência: Kurose & Ross)*

## Roteiro da aula (slide 2/31)
1. O que é o Plano de Controle: Roteamento Fim-a-Fim
2. Quais as Funções da Camada de Rede: Encaminhamento e Roteamento
3. Como Escalar o Roteamento: Hierarquia e Sistemas Autônomos
4. Como Rotear Dentro do AS: OSPF e RIP (IGP)
5. Como Diagnosticar a Rede: ICMP (ping e traceroute)
6. Para Onde Vai o Controle: SDN
7. Síntese: O que Vimos e os Próximos Passos

## Slide 3/31 — Camada de Rede: Plano de Dados vs. Controle
A camada de rede pode ser dividida em duas funções fundamentais que operam em escalas e tempos diferentes:

**Plano de Dados (local)** — focado na função de **Encaminhamento (Forwarding)**
- Ação rápida em hardware.
- Move pacotes da entrada para a saída.
- Baseia-se em uma Tabela Local.

**Plano de Controle (global)** — focado na função de **Roteamento (Routing)**
- Determina a rota fim a fim.
- Lógica complexa em software.
- Abordagens: 1. Tradicional: no roteador. 2. SDN: no servidor.

**Resumo:** o Plano de Dados encaminha (local) — o Plano de Controle planeja a rota (global).

---

# PARTE 1 — O que é o Plano de Controle: Roteamento Fim-a-Fim

## Slide 4/31 — Objetivos: Plano de Controle da Camada de Rede
Explorar a inteligência distribuída e centralizada que gerencia o fluxo de dados na Camada 3 do modelo OSI.
- **Princípios e abstrações:** compreender a separação entre plano de dados e controle, além da abstração de grafos para o cálculo de rotas.
- **Algoritmos de roteamento:** determinação de caminhos ótimos (menor custo, maior velocidade); estudo de algoritmos de **Estado de Enlace** e **Vetor de Distância**.
- **Mensagens ICMP:** o papel do protocolo de controle no diagnóstico e relatório de erros de rede.
- **Implementações reais na Internet:** **OSPF (Open Shortest Path First)** — roteamento interno em sistemas autônomos; **BGP (Border Gateway Protocol)** — a base do roteamento entre domínios na Internet.

**Visão geral:** o objetivo é entender como os roteadores interagem para construir as *forwarding tables* que guiam os datagramas da origem ao destino.

---

# PARTE 2 — Quais as Funções da Camada de Rede: Encaminhamento e Roteamento

## Slide 5/31 — Abordagem Tradicional: Controle por Roteador
Nesta arquitetura clássica, o "cérebro" da rede é distribuído. Cada roteador é responsável por calcular sua própria visão do melhor caminho.

**Lógica distribuída**
- **Autonomia:** cada roteador executa um algoritmo de roteamento (ex.: OSPF, BGP).
- **Interação:** componentes individuais trocam mensagens para atingir a convergência.
- **Ciclo de vida:** 1. troca de mensagens → 2. cálculo do algoritmo → 3. preenchimento da tabela local.
- *Figura:* dois roteadores, cada um com "Algoritmo de Roteamento" (CONTROLE) e uma tabela (DADOS: 0110→3, 1001→2 e 0110→1, 1111→4), trocando "Mensagens de Protocolo".

**Consequência técnica:** como não há uma visão centralizada, a rede depende da colaboração mútua. Um erro em um único algoritmo pode propagar rotas incorretas por todo o sistema (problema de robustez distribuída).

## Slide 6/31 — Abordagem SDN: Controle Logicamente Centralizado
No paradigma SDN, a inteligência é extraída do hardware e movida para um **Controlador Remoto**, que possui uma visão global da rede.

**Cérebro da rede (SDN)**
- **Controlador distinto:** geralmente remoto, executa a lógica de roteamento em servidores.
- **Agente de Controle (CA):** componente local no roteador que apenas recebe e executa ordens.
- **Fluxo de controle:** 1. CA envia estado local → 2. controlador calcula rotas → 3. controlador instala regras nas tabelas.
- *Figura:* Remote Controller ("cérebro da rede") no plano de CONTROLE, ligado a três CAs que atuam sobre o plano de DADOS.

**Vantagem estratégica:** ao centralizar a lógica, é mais fácil implementar políticas de rede complexas e realizar o balanceamento de carga, pois o controlador conhece o estado de todos os links simultaneamente.

## Slide 7/31 — Protocolos de Roteamento: O Desafio do Caminho Ótimo
O objetivo fundamental de qualquer protocolo de roteamento é determinar o "melhor" caminho entre a origem e o destino através da malha de roteadores.

**Definições essenciais**
- **Caminho (path):** sequência de roteadores que um datagrama atravessa do host de origem ao host de destino.
- **O que é um caminho "bom"?** *Menor custo* (baseado em métricas financeiras ou administrativas); *mais rápido* (menor latência ou maior largura de banda); *menor congestionamento* (evita gargalos na rede).

**A abstração do problema**
- *Figura:* S, R1, R2, R3, D com custos de enlace (5, 2, 1, 8, 10, 2). Caminho de menor custo: **(5 + 1 + 2 = 8)**.

**Um desafio "top-10" em redes:** o roteamento é considerado um dos maiores desafios da computação, pois precisa lidar com redes dinâmicas (links que caem), escalabilidade (bilhões de destinos) e políticas de tráfego complexas.

## Slide 8/31 — Abstração de Rede: A Internet como um Grafo
Para aplicar algoritmos de busca de caminho, abstraímos a topologia da rede para a estrutura matemática de um **grafo G = (N, E)**.

**Definições do grafo**
- **N = conjunto de nós (roteadores):** N = {u, v, w, x, y, z}.
- **E = conjunto de arestas (links):** conexões físicas ou lógicas entre os nós: E = {(u,v), (u,x), (v,x), …, (y,z)}.
- **Peso/custo:** valor associado a cada aresta, representando métricas de rede.

**Versatilidade da abstração:** esta mesma lógica é aplicada em P2P (nós são pares e arestas são conexões TCP) e em redes sociais (nós são pessoas e arestas são amizades).

*Figura: exemplo de topologia G(N,E) com nós u, v, x, w, y, z e custos de enlace.*

**O próximo passo:** uma vez definido o grafo e seus custos, o problema de roteamento torna-se um problema clássico de **caminho de custo mínimo**.

## Slide 9/31 — Abstração de Grafo: Custos e Caminhos
O objetivo do algoritmo é encontrar o caminho que minimiza a função de custo total entre a origem e o destino.

**Definição de custo**
- **c(x, x′):** custo do enlace entre os nós x e x′.
- **Métricas comuns:** *inversa da banda* (privilegia links mais rápidos); *congestionamento* (dinâmico conforme o tráfego); *unitário* (minimiza o número de saltos).

**Exemplo: menor custo de u para z** — caminho **u → x → y → z**, custo total 1 + 1 + 2 = **4**.

**Custo do caminho:** soma dos custos de cada enlace no trajeto (x₁, x₂, …, x_p): **Custo = Σ_{i=1}^{p−1} c(xᵢ, xᵢ₊₁)**.

## Slide 10/31 — Classificação dos Algoritmos de Roteamento
Os algoritmos podem ser classificados segundo dois critérios principais: o conhecimento da topologia e a frequência de atualização.

**1. Quanto à informação**
- **Global (Link State):** todos os roteadores possuem a topologia completa e os custos dos links. Ex.: algoritmo de **Dijkstra**.
- **Descentralizada (Distance Vector):** o roteador conhece apenas os vizinhos diretos; processo iterativo de troca com vizinhos. Ex.: algoritmo de **Bellman-Ford**.

**2. Quanto à mudança**
- **Estático:** rotas mudam muito lentamente; geralmente configurado manualmente por administradores.
- **Dinâmico:** rotas mudam rapidamente em resposta a falhas ou tráfego; atualizações periódicas ou disparadas por eventos.

**Resumo de aplicação**
- **LS (global):** consome mais memória (mapa total), mas converge rápido e sem loops.
- **DV (local):** simples de implementar, mas pode sofrer com o problema da "contagem ao infinito".

**Conceito-chave: Link State = "Mapa da Cidade" — Distance Vector = "Placas na Esquina".**

## Slide 11/31 — Algoritmo de Estado de Enlace: Dijkstra
O algoritmo de Dijkstra permite que um nó calcule o caminho de custo mínimo para todos os outros nós da rede de forma iterativa.

**Funcionamento e propriedades**
- **Visão global:** todos os nós conhecem a topologia via *Link State Broadcast*.
- **Cálculo centralizado:** realizado localmente para gerar a Tabela de Repasse.
- **Iterativo:** após k iterações, conhecemos o caminho mínimo para k destinos.

**Notação matemática**
- **c(x, y):** custo do link de x para y (∞ se não são vizinhos).
- **D(v):** custo atual do caminho da origem até v.
- **p(v):** nó predecessor de v no caminho.
- **N′:** nós cujo caminho mínimo já é definitivo.

**Objetivo final:** construir a *Shortest Path Tree* (árvore de caminhos mínimos) tendo o nó local como raiz.

**Premissa fundamental:** diferente do Vetor de Distância, aqui o roteador não confia na "fofoca" dos vizinhos; ele calcula tudo sozinho com base no mapa (LSAs).

## Slide 12/31 — Dijkstra: O Pseudocódigo do Algoritmo
O algoritmo é estruturado em uma inicialização simples seguida por um laço que "relaxa" as arestas até encontrar o caminho mínimo para todos os nós.

**Algoritmo de Dijkstra (G, u)**
1. **Inicialização:** N′ = {u} (origem). Para cada nó v ∈ G: se v é adjacente a u, então D(v) = c(u, v); senão D(v) = ∞.
2. **Laço (iteração):** repita — encontre w ∉ N′ tal que D(w) é mínimo; adicione w ao conjunto N′; atualize D(v) para todo v adjacente a w, v ∉ N′: **D(v) = min(D(v), D(w) + c(w, v))** — até que todos os nós da rede estejam em N′.

**Entendendo a lógica**
- **Exploração:** a cada passo, "conquistamos" o nó mais próximo que ainda não é definitivo.
- **Relaxamento:** verificamos se passar por este novo nó (w) oferece um atalho para os vizinhos dele.

**Complexidade teórica**
- **Comparações:** para n nós, temos aproximadamente n(n+1)/2.
- **Big-O:** O(n²).
- **Otimização:** com heaps de prioridade, pode chegar a O(E + n log n).

**Regra de ouro: D(v) nunca aumenta, diminui conforme novos caminhos são descobertos.**

## Slide 13/31 — Dijkstra: Exemplo de Execução
Acompanhamento dos custos (D) e predecessores (p) a partir do nó u.

| Passo | N′ | D(v),p(v) | D(w),p(w) | D(x),p(x) | D(y),p(y) | D(z),p(z) |
|---|---|---|---|---|---|---|
| 0 | u | 7, u | **3, u** | 5, u | ∞ | ∞ |
| 1 | uw | **6, w** | | 5, u | 11, w | 8, w |
| 2 | uwv | | | **5, u** | 10, v | 8, w |
| 3 | uwvx | | | | 10, v | **8, w** |
| 4 | uwvxz | | | | **10, v** | |
| 5 | uwvxzy | | | | | |

**Lógica de atualização**
- Valores em vermelho (aqui em negrito) indicam o nó com menor custo atual (D) escolhido para entrar no conjunto definitivo N′.
- A atualização ocorre se: D_novo = D(w) + c(w, v) < D_atual.

*Grafo de referência (figura):* nós u, v, w, x, y, z com custos de enlace 7, 3, 5, 3, 8, 5, 7, 9, 4 e 2.
**Caminho para z:** z ← w ← u. **Custo mínimo: 8.**

## Slide 14/31 — Dijkstra: Exemplo Prático de Reforço
Neste cenário, observamos como o algoritmo se comporta em uma topologia onde os caminhos indiretos possuem custos menores que os enlaces diretos.

| Passo | N′ | D(v),p(v) | D(x),p(x) | D(w),p(w) | D(y),p(y) | D(z),p(z) |
|---|---|---|---|---|---|---|
| 0 | u | 2, u | **1, u** | 5, u | ∞ | ∞ |
| 1 | ux | 2, u | | 4, x | **2, x** | ∞ |
| 2 | uxy | **2, u** | | 3, y | | 4, y |
| 3 | uxyv | | | **3, y** | | 4, y |
| 4 | uxyvw | | | | | **4, y** |
| 5 | uxyvwz | | | | | |

**Observações técnicas**
- No passo 1, o caminho u → x → y (custo 2) é preferível a qualquer outro caminho para y.
- No passo 2, o nó v é escolhido por ter o menor custo acumulado (D(v) = 2).
- Note que o caminho para z (u → x → y → z) ignora o link direto w → z (custo 5) em favor de uma rota mais barata (custo 4).

*Topologia analisada (figura):* nós u, v, x, w, y, z com custos 2, 5, 1, 2, 3, 1, 1, 2 e 5.
**Caminho mínimo para z:** u → x → y → z. **Custo total: 4.**

## Slide 15/31 — Dijkstra: O Problema das Oscilações
Quando os custos dos enlaces são dinâmicos e baseados na carga (congestionamento), o algoritmo de Dijkstra pode causar instabilidade crônica na rede.

**Causa e consequência**
- **Custo variável:** c(e) = f(carga).
- **O ciclo vicioso:** 1. tráfego é movido para o caminho "mais barato"; 2. o novo tráfego congestiona esse caminho, aumentando seu custo; 3. o algoritmo recalcula e move o tráfego para a outra rota; 4. o ciclo se repete infinitamente.

**Impacto:** oscilações constantes causam *jitter* (variação de atraso) e instabilidade nas sessões de transporte (TCP).

*Figura "Exemplo de oscilação de rotas": nós A, B, C, D com custos 1+e, 0, 1, e — "Fluxo oscila".*

**Solução possível:** métricas estáticas — usar banda larga fixa em vez de carga momentânea.
**Conceito:** se todos os roteadores calcularem a mesma rota ao mesmo tempo, a rede "balança" de um lado para o outro.

---

# PARTE 3 — Como Escalar o Roteamento: Hierarquia e Sistemas Autônomos

## Slide 16/31 — BGP: Vetor de Caminho (Path Vector)
Para a escala da Internet, métricas simples de custo não bastam. O BGP utiliza a lógica de **vetor de caminho** para evitar loops e aplicar políticas comerciais.

**Diferença crucial:** diferente do Vetor de Distância (que envia apenas o custo), o BGP envia o **AS-PATH**: a lista completa de Sistemas Autônomos no caminho.

**Seleção de rotas:** a escolha não é apenas pelo "menor caminho", mas baseada em:
- **Local Preference:** preferência administrativa.
- **AS-PATH length:** menor número de saltos AS.
- **Políticas de peering:** acordos comerciais.

*Figura:* AS 100, AS 200, AS 300 — anúncios com Path: [300, 200] e Path: [300, 200, 100].
**Anúncio de rota:** o vetor de caminho previne loops verificando se o próprio ID do AS já está na lista.

## Slide 17/31 — Tornando o Roteamento Escalável
Até agora, estudamos o roteamento em um cenário idealizado: todos os roteadores são idênticos e a rede é "plana". Na prática, isso é impossível por dois motivos principais:

**1. O desafio da escala** — com bilhões de destinos na Internet:
- **Memória:** não é viável armazenar todos os destinos em tabelas de roteamento.
- **Overhead:** a troca de tabelas completas inundaria os enlaces de comunicação.
- **Processamento:** o cálculo de caminhos mínimos (O(n²)) consumiria toda a CPU dos roteadores.

**2. Autonomia administrativa** — a Internet é uma "rede de redes":
- Cada administrador de rede quer controlar o tráfego em seu próprio domínio.
- Desejo de esconder a topologia interna de terceiros.
- Necessidade de aplicar políticas comerciais (quem pode ou não transitar dados).

*Figura:* modelo idealizado (flat) → escala → modelo real (AS 1 e AS 2 ligados por BGP).

## Slide 18/31 — Escalando a Rede: Sistemas Autônomos (AS)
Na prática, a Internet não é um grafo único. Ela é organizada em uma hierarquia de **Sistemas Autônomos (AS)** por dois motivos: escala e autonomia.

**Por que hierarquia?**
- **Escalabilidade:** impossível armazenar bilhões de destinos em uma única tabela. A agregação de rotas é vital.
- **Autonomia administrativa:** cada ISP quer controlar seu próprio roteamento (políticas e custos) sem interferência externa.

**Tipos de roteamento**
- **Intra-AS (IGP):** focado em desempenho e caminho mínimo dentro de uma organização (ex.: OSPF, IS-IS).
- **Inter-AS (EGP):** focado em políticas e acordos comerciais entre ISPs (ex.: BGP).

*Figura "Interação entre ASes": AS 1 (UTFPR), AS 2 (ISP A), AS 3 (ISP B), ligados por Inter-AS; lógica Intra-AS dentro de cada um. Roteadores de borda (gateway) executam tanto protocolos internos quanto externos.*

**O papel do gateway:** o roteador de borda é a "ponte": ele precisa saber como chegar em cada sub-rede interna (via OSPF) e como anunciar essas redes para o mundo (via BGP).

---

# PARTE 4 — Como Rotear Dentro do AS: OSPF e RIP (IGP)

## Slide 19/31 — Roteamento Intra-AS: Protocolos IGP
Também conhecidos como *Interior Gateway Protocols* (IGP), esses protocolos determinam as rotas entre hosts e roteadores dentro do mesmo Sistema Autônomo.

**Principais protocolos da Internet**
- **RIP (Routing Information Protocol):** baseado em vetor de distância; utiliza contagem de saltos como métrica.
- **OSPF (Open Shortest Path First):** padrão atual; baseado em estado de enlace (link-state). O protocolo **IS-IS** é essencialmente idêntico.
- **IGRP (Interior Gateway Routing Protocol):** proprietário Cisco por décadas (aberto em 2016).

*Figura "Domínio de operação": fronteira do AS com o gateway (GW). IGP: mesma lógica interna. Roteadores em ASes diferentes podem rodar protocolos intra-domínio distintos.*

**Unidade de gerência:** o gateway (GW) interconecta o AS ao mundo exterior, mas internamente ele deve participar do processo de roteamento IGP para garantir a conectividade total.

## Slide 20/31 — Roteamento Intra-AS: OSPF
O OSPF é um protocolo de estado de enlace (link state) que utiliza o algoritmo de Dijkstra para construir a árvore de caminhos mínimos.

**Características técnicas**
- **Aberto:** especificação pública (RFC 2328).
- **Métrica:** baseada em custo (geralmente inversamente proporcional à banda).
- **Anúncios (LSA):** roteadores inundam a rede com o estado de seus enlaces.
- **Segurança:** suporta autenticação de mensagens para evitar ataques de injeção de rotas.

**Estrutura hierárquica OSPF** *(figura: Área 0 (backbone) ligada às Áreas 1 e 2 por ABRs)*: a hierarquia reduz o processamento do Dijkstra. O roteador só precisa conhecer a topologia de sua área.

**Hierarquia de áreas**
- **Área 0 (backbone):** área central que conecta todas as outras áreas.
- **ABR (Area Border Router):** roteadores que resumem as rotas de uma área para o restante do AS.

**Por que usar áreas?** Em redes grandes, o custo computacional do Dijkstra (O(n²)) torna-se proibitivo.

---

# PARTE 5 — Roteamento Inter-AS: BGP

## Slide 21/31 — Roteamento Inter-AS: BGP
O BGP é o protocolo de "cola" da Internet. Ele não busca apenas o caminho mais curto, mas o caminho que respeita as políticas comerciais.

**Sessões BGP**
- **eBGP (External):** troca informações de acessibilidade entre ASes vizinhos.
- **iBGP (Internal):** propaga as informações aprendidas externamente para todos os roteadores dentro do próprio AS.

**Atributos de rota:** uma rota BGP é composta por um prefixo IP e atributos:
- **AS-PATH:** lista de ASes por onde o anúncio passou (evita loops).
- **NEXT-HOP:** endereço IP da interface que inicia o caminho para o prefixo.

*Interação eBGP vs iBGP (figura):* AS 100 (R1, GW1) e AS 200 (GW2, R2). O gateway GW1 aprende o prefixo via eBGP e o repassa para R1 via iBGP.

**Importante: BGP é vetor de caminho.** Ao receber um anúncio, o roteador verifica se o seu próprio número de AS está no AS-PATH. Se estiver, ele descarta a rota para evitar loops de roteamento inter-domínio.

## Slide 22/31 — Atributos de Caminho e Rotas BGP
No BGP, um anúncio de prefixo não viaja sozinho; ele é acompanhado por atributos que definem a política e a validade da rota.

**O que é uma rota BGP?** Diferente do roteamento interno: **Rota = Prefixo + Atributos**.

**Atributos essenciais**
- **AS-PATH:** lista de todos os ASes por onde o anúncio passou. Essencial para prevenção de loops.
- **NEXT-HOP:** o endereço IP específico (geralmente do roteador de borda) que representa o próximo salto para aquele prefixo.

**Roteamento baseado em políticas:** o roteador de borda (gateway) utiliza filtros para decidir:
- **Import policy:** aceitar ou rejeitar uma rota (ex.: "nunca trafegar pelo AS Y").
- **Export policy:** decidir se deve anunciar uma rota aprendida para seus vizinhos.

*Figura:* AS 1, AS 2, AS 3 com os atributos "Attr" e "Attr′" — o AS-PATH cresce a cada salto.

**Autonomia administrativa:** a política de roteamento permite que um ISP ignore o "caminho mais curto" se ele for economicamente desvantajoso ou politicamente indesejado.

## Slide 23/31 — BGP: Propagação de Anúncios de Caminho
O processo de anúncio permite que um AS informe aos seus vizinhos sobre a existência e a rota para alcançar um determinado prefixo X.

**Passo a passo da propagação**
1. **eBGP (AS3 → AS2):** o roteador 3a anuncia o caminho "AS3, X" para o gateway 2c.
2. **iBGP (dentro do AS2):** com base na política local, 2c aceita a rota e a propaga para todos os roteadores internos do AS2 (incluindo 2a).
3. **eBGP (AS2 → AS1):** o roteador 2a anuncia o caminho expandido "AS2, AS3, X" para o roteador 1c do AS1.

**O atributo AS-PATH:** note que cada AS que reanuncia a rota via eBGP adiciona seu próprio número de AS à lista, permitindo que o receptor saiba a rota completa.

*Figura "Crescimento do caminho": AS 3 (3a, X) → eBGP (AS3, X) → AS 2 (2c, 2a, iBGP) → eBGP (AS2, AS3, X) → AS 1 (1c).*

**Decisão por política:** a propagação não é automática. O AS2 só envia o anúncio para o AS1 se sua política de exportação permitir.

## Slide 24/31 — BGP: Critérios de Seleção de Rotas
Um roteador pode aprender múltiplos caminhos para o mesmo AS de destino. A escolha da "melhor" rota segue uma hierarquia de eliminação:

**Ordem de preferência (prioridade)**
1. **Local Preference:** atributo de valor local. É uma decisão de política administrativa (maior é melhor).
2. **Shortest AS-PATH:** se houver empate, escolhe-se a rota que atravessa o menor número de ASes.
3. **Closest NEXT-HOP:** seleciona o roteador de saída com o menor custo intra-AS (conhecido como **Hot Potato Routing**).
4. **Critérios adicionais:** como o ID do roteador ou a antiguidade da rota.

**Hot Potato Routing** *(figura: AS local com R1, gateways GW1 (custo 2) e GW2 (custo 5), destino X)*: R1 escolhe GW1 pelo menor custo. O roteador tenta "se livrar" do pacote o mais rápido possível para economizar recursos internos.

**Conclusão lógica:** a política administrativa (Local Pref) sempre precede a eficiência técnica (AS-PATH), permitindo total controle sobre o fluxo de tráfego do AS.

## Slide 25/31 — BGP: Implementando Políticas via Anúncios
As políticas de roteamento permitem que um ISP controle quais caminhos deseja oferecer, baseando-se em relações de cliente-provedor e peering.

**Cenário de trânsito:** um ISP geralmente só deseja carregar tráfego de ou para seus próprios clientes.
- **A anuncia Aw para B e C:** A informa que pode chegar em seu cliente w.
- **B recebe Aw:** B agora sabe como chegar em w via A.
- **A decisão de B:** B escolhe não anunciar o caminho BAw para o vizinho C.

**Motivação financeira:** B não ganha receita ao rotear tráfego entre C e A para chegar em w (CBAw), pois nenhum deles é seu cliente.

**Supressão de anúncios** *(figura: ISPs A, B e C; clientes w e y)*: B não anuncia BAw para C. C não aprende o caminho via B e é forçado a usar o link direto CAw.

**Conclusão: o BGP é "pão-duro".** Se um caminho não gera receita (trânsito entre pares), ele é ocultado. Isso garante que cada rede mantenha o controle sobre os custos de sua infraestrutura.

## Slide 26/31 — BGP: Políticas em Redes Dual-Homed
Uma rede dual-homed está conectada a dois ou mais provedores para garantir redundância, mas ela deve evitar carregar tráfego que não lhe pertence.

**Cenário dual-homed**
- **Provedores:** A, B e C. **Clientes:** W, X e Y.
- **Caso especial:** X é cliente de B e C simultaneamente.

**A política de X:** X não quer rotear tráfego que venha de B com destino a C (ou vice-versa).
- **Mecanismo:** X aprende a rota para C através do link direto.
- **Ação:** X não anuncia para B que possui uma rota para C.
- **Resultado:** B nunca enviará tráfego para C passando por X.

*Figura "Trânsito indesejado": ISPs B, C, A; clientes X, W, Y — "X não anuncia rota de C para B".* X utiliza o BGP para garantir que o link B–C não passe por sua infraestrutura privada.

**Por que o cliente faz isso?** Se X anunciasse a rota, ele estaria fornecendo "trânsito grátis" entre dois ISPs gigantes, consumindo toda a sua largura de banda com tráfego de terceiros.

## Slide 27/31 — Por que Protocolos Intra e Inter-AS Diferentes?
A distinção entre protocolos como OSPF e BGP não é arbitrária; ela reflete necessidades fundamentalmente distintas em diferentes níveis da hierarquia.

**1. Política (Policy)**
- **Inter-AS:** o administrador exige controle total sobre como o tráfego flui e quem tem permissão para transitar por sua rede.
- **Intra-AS:** sob uma única administração, o foco é a conectividade simples, sem necessidade de decisões de política complexas.

**2. Escalabilidade (Scale)**
- O roteamento hierárquico é vital para economizar espaço em tabelas de roteamento e reduzir o volume de mensagens de atualização.

**3. Desempenho (Performance)**
- **Intra-AS:** pode-se focar inteiramente na otimização técnica (menor atraso, maior banda).
- **Inter-AS:** a política administrativa e comercial frequentemente domina sobre o desempenho técnico.

*Figura:* Intra-AS (velocidade) × Inter-AS (política) — hierarquia.

**Conceito-chave:** enquanto o roteamento interno é uma questão de engenharia, o roteamento externo é, em grande parte, uma questão de economia e soberania administrativa.

---

# PARTE 6 — Como Diagnosticar a Rede: ICMP (ping e traceroute)

## Slide 28/31 — ICMP: Internet Control Message Protocol
O ICMP é utilizado por hosts e roteadores para comunicar informações do nível de rede, sendo essencial para relatórios de erro e diagnósticos.

**Natureza do protocolo**
- **Encapsulamento:** embora logicamente "acima" do IP, as mensagens ICMP são carregadas como carga útil (payload) de datagramas IP.
- **Campos principais:** Tipo, Código e os primeiros 8 bytes do datagrama IP que causou o erro.

**Tipos de mensagem**
- **Tipo 0/8:** Echo Reply/Request (ping).
- **Tipo 3:** destino inalcançável (rede, host ou porta).
- **Tipo 11:** tempo excedido (TTL expirado).

**Exemplo prático: Traceroute** *(figura: Origem → R1 → R2 → Destino)*: a origem envia UDP (TTL = 1) e recebe ICMP Tipo 11 (de R1); envia UDP (TTL = 2) e recebe ICMP Tipo 11 (de R2). O traceroute utiliza o erro de TTL expirado para descobrir cada salto (hop) no caminho até o destino.

**Conceito fundamental:** o ICMP não é um protocolo de transporte; ele é uma ferramenta de gerência e controle. Sem ele, a rede seria uma "caixa preta", tornando impossível identificar onde um datagrama foi descartado ou por que um host está inacessível.

---

# PARTE 7 — Para Onde Vai o Controle: SDN

## Slide 29/31 — SDN: O Novo Plano de Controle
A evolução da camada de rede caminha para o desacoplamento total entre o hardware de encaminhamento e a lógica de controle.

**Pilares da programabilidade**
- **Controle centralizado:** uma visão global lógica que simplifica a implementação de políticas.
- **Abstração de hardware:** o plano de dados torna-se "burro" e programável (via OpenFlow ou P4).
- **Agilidade:** mudanças de rota e segurança são feitas via software, sem reconfigurar cada dispositivo manualmente.

**Interfaces de controle**
- **Northbound API:** comunica o controlador com aplicações de rede (balanceamento, firewall).
- **Southbound API:** comunica o controlador com os switches (ex.: P4Runtime).

**A pilha de controle SDN (figura):** Aplicações de Rede (lógica de negócio) → *Northbound* → Controlador SDN (cérebro logicamente centralizado) → *Southbound* → Infraestrutura de Dados (switches programáveis) com fluxos/tabelas.

A rede deixa de ser uma coleção de caixas isoladas para se tornar um sistema distribuído programável.

**Conclusão da unidade:** o plano de controle evoluiu de algoritmos distribuídos rígidos (Dijkstra) para uma arquitetura flexível baseada em APIs, permitindo adaptação em tempo real às demandas de nuvem e 5G.

## Slide 30/31 — SDN: Redefinindo o Roteamento Intra e Inter-AS
O paradigma SDN transforma a rede de uma coleção de caixas isoladas em um sistema distribuído programável, orquestrando tanto a eficiência interna quanto as parcerias externas.

**SDN Intra-AS (IGP+)** — substitui a visão limitada por uma visão global em tempo real:
- **Engenharia de tráfego:** desvia fluxos de links saturados preventivamente, superando o Dijkstra estático.
- **QoS dinâmico:** políticas de prioridade aplicadas via software em todo o domínio de uma só vez.
- **Convergência:** reconfiguração de fluxos instantânea sem depender da inundação de LSA.

**SDN Inter-AS (BGP+)** — otimiza a borda da rede para além das políticas comerciais rígidas do BGP:
- **Peering inteligente:** escolha de vizinhos baseada em latência real, não apenas no comprimento do AS-PATH.
- **Segurança ativa:** mitigação de ataques como *BGP Hijacking* através de detecção centralizada.
- **SD-WAN:** orquestração de múltiplos links (Internet, 5G, MPLS) como um backbone virtual único.

**Conclusão: o salto de paradigma.** Enquanto o roteamento tradicional é reativo e limitado por protocolos específicos, o SDN é proativo e agnóstico, permitindo que a aplicação dite o comportamento da infraestrutura.

---

# PARTE 8 — Síntese: O que Vimos e os Próximos Passos

## Slide 31/31 — O Plano de Controle em Perspectiva
Nesta unidade, percorremos o caminho desde a lógica matemática pura até a orquestração moderna de redes.

**Conceitos fundamentais**
- **Dijkstra:** a base para o roteamento Link-State (OSPF).
- **Hierarquia:** Sistemas Autônomos (AS) garantem a escala da Internet.
- **BGP:** onde a política e a economia superam a métrica técnica.
- **ICMP:** os olhos do administrador para diagnóstico de falhas.

**Resumo comparativo**

| Atributo | Tradicional | SDN |
|---|---|---|
| Controle | Distribuído | Centralizado |
| Agilidade | Baixa (CLI) | Alta (APIs) |
| Visão | Local/Vizinho | Global |
| Hardware | Proprietário | P4 / Whitebox |
| Inovação | Lenta (IETF) | Rápida (DevOps) |

**O Plano de Controle é sobre decisão:** independente da tecnologia (OSPF, BGP ou SDN), o objetivo é o mesmo: transformar informações de estado em tabelas de repasse eficientes.

---

# AULA 10 — Camada de Enlace
*(Camada 2 do Modelo OSI · Profa. Anelise Munaretto e Prof. Mauro Fonseca · DAINF – UTFPR · Referência: Kurose & Ross)*

## Roteiro da aula (slide 2/37)
1. O que é a Camada de Enlace: Redes Locais (LANs)
2. Quais Serviços o Enlace Oferece: Entrega, Erros e Acesso ao Meio
3. Como o Enlace é Implementado: Adaptadores e Quadros
4. Como Acessar o Meio: MAC, CSMA/CD e Colisões

---

# PARTE 1 — O que é a Camada de Enlace: Redes Locais (LANs)

## Slide 3/37 — Camada de Enlace e LANs: Objetivos
Esta unidade explora os mecanismos que garantem a transferência de dados entre nós vizinhos e a organização das redes locais (LANs).

**Princípios e serviços**
- **Integridade de dados:** estudo de técnicas de detecção e correção de erros (CRC, checksum e FEC).
- **Acesso ao meio (MAC):** como compartilhar canais de broadcast de forma eficiente (acesso múltiplo).
- **Identificação física:** diferenciação entre endereçamento da camada de enlace (MAC) e rede (IP).

**Implementações e LANs**
- **Ethernet:** evolução, estruturas de quadros e comutação (switches).
- **VLANs:** segmentação lógica e isolamento de tráfego em infraestruturas físicas compartilhadas.

**Comunicação nó-a-nó** *(figura: Host — Link 1 (ex.: Wi-Fi) — Router — Link 2 (ex.: Ethernet) — Server, com um Frame L2 em cada enlace.)*
- **Plano de dados (foco anterior):** diferente da camada de rede (fim-a-fim), a camada de enlace opera no salto individual (*hop-by-hop*).

**Desafio central:** transformar um canal físico propenso a ruídos e colisões em um enlace de dados confiável para as camadas superiores.

## Slide 4/37 — Camada de Enlace: Introdução e Terminologia
A camada de enlace é responsável por gerenciar a comunicação básica entre dispositivos diretamente conectados.

**Terminologia base**
- **Nós (nodes):** dispositivos que executam protocolos de rede (hosts, roteadores, switches).
- **Enlaces (links):** canais de comunicação que conectam nós fisicamente adjacentes ao longo de um caminho. Exemplos: cabeados, sem fio ou redes locais (LANs).
- **Quadro (frame):** unidade de dados (PDU) da camada 2 que encapsula um datagrama da camada de rede.

**A visão salto-a-salto (hop-by-hop)** *(figura: Host — Enlace 1 — Router — Enlace 2 — Host, com um quadro em cada salto: Salto 1 e Salto 2)*. Cada enlace pode utilizar um protocolo diferente para transportar o quadro.

**Responsabilidade principal:** transferir um datagrama de um nó para outro nó adjacente através de um enlace físico.

## Slide 5/37 — Camada de Enlace: Contexto e Analogia
Um datagrama pode ser transportado por diferentes protocolos de enlace em diferentes segmentos de sua rota (ex.: Ethernet, fibra, 802.11).

**Analogia: viagem Joinville → Versalhes.** Para chegar ao destino, o turista utiliza múltiplos meios: ônibus (Joinville → Curitiba), avião (Curitiba → Paris), trem (Paris → Versalhes).

**Serviços variáveis:** assim como um avião oferece serviços diferentes de um ônibus, cada protocolo de enlace provê serviços específicos (ex.: transferência confiável ou não).

**Mapeamento técnico**

| Analogia | Técnico |
|---|---|
| Turista | Datagrama |
| Segmento de viagem | Enlace de comunicação |
| Modo de transporte | Protocolo de enlace |
| Agente de viagem | Protocolo de roteamento |

O datagrama (turista) permanece o mesmo, mas o protocolo (transporte) muda a cada salto.

---

# PARTE 2 — Quais Serviços o Enlace Oferece: Entrega, Erros e Acesso ao Meio

## Slide 6/37 — Serviços da Camada de Enlace
A camada de enlace não apenas transporta bits, mas oferece um conjunto de serviços para garantir que o datagrama chegue ao próximo nó de forma organizada e tratada.

**Enquadramento e MAC**
- **Framing:** encapsulamento do datagrama em um quadro, adicionando cabeçalho e trailer.
- **Acesso ao meio:** regras para compartilhar o canal se o meio for broadcast.
- **Endereçamento MAC:** identificador físico único (48 bits) gravado na placa de rede (NIC) na família Ethernet.

**Entrega confiável:** garante que o datagrama atravesse o enlace sem erros.
- **Uso em sem fio:** essencial devido às altas taxas de interferência e erro.
- **Uso em fibra:** raramente implementado em meios com baixíssima taxa de erro (*bit-error rate*).

*Estrutura do quadro (figura): Hdr + Datagrama (carga) + Trl.*

**MAC vs. IP:** o endereço IP identifica a localização lógica na rede global; o endereço MAC identifica a interface física no enlace local.

**Reflexão**
- **P:** por que ter transferência confiável no enlace e no transporte?
- **R:** recuperação local é mais rápida do que esperar por uma retransmissão fim-a-fim, especialmente em enlaces com ruídos (alta taxa de erros).

## Slide 7/37 — Serviços: Controle de Fluxo, Erros e Duplex
Além do enquadramento, a camada de enlace gerencia a velocidade de transmissão, a integridade dos dados e a direção do fluxo no canal físico.

**Controle de fluxo e erros**
- **Controle de fluxo:** garante que o transmissor não "afogue" o receptor, enviando dados mais rápido do que podem ser processados.
- **Detecção de erros:** identifica corrupção de bits causada por atenuação ou ruído. O receptor pode descartar ou pedir retransmissão.
- **Correção de erros (FEC):** o receptor identifica e corrige erros de bit sem necessidade de nova transmissão.

**Modos de transmissão**
- **Full-duplex:** ambos os nós transmitem simultaneamente (ex.: switches modernos).
- **Half-duplex:** ambos transmitem, mas não ao mesmo tempo (ex.: hubs, Wi-Fi antigo).
- *Figura: A↔B alternado em t1 e t2 (half-duplex) e simultâneo (full-duplex).*

---

# PARTE 3 — Como o Enlace é Implementado: Adaptadores e Quadros

## Slide 8/37 — Onde a Camada de Enlace é Implementada?
A implementação é híbrida: enquanto as camadas superiores rodam na CPU (software), a camada de enlace reside em um controlador dedicado (hardware).

**A natureza híbrida**
- **Lado software (SO):** o driver da placa de rede prepara o datagrama e gerencia as interrupções da CPU.
- **Lado hardware (NIC):** o chip controlador executa o enquadramento (*framing*) e o acesso ao meio (MAC).
- **Firmware:** microcódigo dentro do controlador que define a lógica de detecção de erros.

**Conexão física:** a NIC comunica-se com a memória do sistema via **DMA (Direct Memory Access)**, permitindo que os dados sejam movidos sem sobrecarregar a CPU.

*Interação host-adaptador (figura):* Sistema hospedeiro (software): CPU e memória (datagramas) — barramento de sistema (PCI-Express) — Adaptador de rede (hardware): controlador da camada de enlace (MAC, framing, erros) — transmissão física — meio físico.

## Slide 9/37 — Comunicação entre Adaptadores
A camada de enlace opera através da interação lógica entre os adaptadores (NICs) das extremidades de um enlace físico.

**Lado emissor**
- Encapsula o datagrama em um quadro (frame).
- Adiciona bits de verificação de erro (CRC) e controle de fluxo.

**Lado receptor**
- Verifica erros e processa o controle de fluxo.
- Extrai o datagrama e o passa para a camada superior.

*Visão lógica vs. física (figura): Host origem (controlador NIC) → fluxo de quadros → host destino (controlador NIC), sobre o meio físico (bits).*

**Responsabilidade do adaptador:** o adaptador é o componente que efetivamente implementa a lógica de transferir o datagrama sobre o enlace físico adjacente.

---

# PARTE 4 — Como Acessar o Meio: MAC, CSMA/CD e Colisões

## Slide 10/37 — Enlaces e Protocolos de Acesso Múltiplo
Existem dois tipos fundamentais de enlaces de comunicação, cada um exigindo estratégias diferentes para o controle de transmissão.

**1. Ponto-a-ponto (P2P)**
- Enlace exclusivo entre dois nós adjacentes.
- Exemplos: conexão entre switch e host, ou enlaces de longa distância (PPP).
- Não há necessidade de controle de colisão.

**2. Broadcast (meio compartilhado)**
- Múltiplos nós conectados ao mesmo canal físico.
- Exemplos: Ethernet clássica (cabo), Wi-Fi (RF), satélite.
- **O problema:** se dois nós transmitem ao mesmo tempo, ocorre colisão.

*Figura: nós A, B, C num meio compartilhado (broadcast). Analogia: humanos em uma festa (ar e acústica compartilhados).*

**Protocolo MAC:** é o algoritmo distribuído que determina como os nós compartilham o canal, decidindo quando um nó pode transmitir.

## Slide 11/37 — Antes do Protocolo: A Física da Colisão
Na camada física, dados são bits convertidos em sinais elétricos (tensões). O comportamento do meio é puramente analógico e governado pelas leis da eletricidade.

**O exemplo da superposição**
- Codificação simples: bit 1 = +5 V e bit 0 = −5 V.
- Host A envia bit 1 → injeta +5 V na linha. Host B envia bit 0 → injeta −5 V na linha.

**O cancelamento destrutivo**
- No ponto de encontro, as tensões somam-se algebricamente no fio metálico: Sinal = (+5 V) + (−5 V) = 0 V.
- **O erro:** o valor na linha passa a ser 0 V.
- **A perda:** para os circuitos receptores, 0 V representa ausência de transmissão, e não os bits originais. Os dados foram destruídos.

*Figura "Superposição de sinais (1 e 0)": A (+5 V), B (−5 V) e o meio (soma) = COLISÃO (0 V).*

## Slide 12/37 — Protocolos de Acesso Múltiplo e Colisões
Quando um canal de broadcast é compartilhado, o maior desafio técnico é coordenar as transmissões para evitar que os sinais se destruam.

**Interferência e colisão**
- **Transmissão simultânea:** ocorre quando dois ou mais nós tentam enviar quadros ao mesmo tempo.
- **Colisão:** o receptor recebe dois ou mais sinais sobrepostos, resultando em dados ilegíveis (ruído).

**Protocolo MAC:** algoritmo distribuído que determina como e quando os nós podem transmitir. Deve ser descentralizado; usa o próprio canal para coordenação (não há canal extra).

*Cenário de colisão (figura): A e B → COLISÃO — sinais sobrepostos = dados perdidos.*

**Restrição de coordenação:** a comunicação sobre o compartilhamento do canal deve usar o próprio canal! Não existe um "canal mestre" externo para organizar a fila.

## Slide 13/37 — O Protocolo de Acesso Múltiplo "Ideal"
Para um canal de broadcast com capacidade total de R bps, o protocolo MAC ideal deveria atender a quatro requisitos fundamentais de eficiência e simplicidade.

**Critérios de eficiência**
1. **Utilização total:** quando apenas um nó tem dados, ele deve transmitir à taxa máxima R.
2. **Equidade (fairness):** quando M nós querem transmitir, cada um deve operar a uma taxa média de R/M.

**Critérios de implementação**
3. **Descentralização total:** sem nó mestre para coordenação; sem sincronização global de clocks ou intervalos.
4. **Simplicidade:** baixo custo de processamento e memória.

*Divisão da capacidade (R): 1 nó recebe R; M nós recebem R/M cada.*

**O desafio real:** protocolos reais (como Ethernet e Wi-Fi) tentam se aproximar desta eficiência, mas perdem desempenho devido a colisões e gastos com coordenação (*overhead*).

## Slide 14/37 — Protocolos MAC: Uma Taxonomia
Os protocolos de acesso múltiplo podem ser classificados em três grandes categorias, cada uma lidando de forma distinta com o compartilhamento da largura de banda.

**1. Particionamento de canal**
- Divide o canal em "pedaços" menores (tempo, frequência ou código).
- Alocação exclusiva para cada nó (ex.: TDMA, FDMA).
- Elimina colisões, mas pode ser ineficiente com baixa carga.

**2. Acesso aleatório**
- O canal não é dividido e permite colisões.
- Protocolos focados em "detecção" e "recuperação" de colisões.
- Eficiente para tráfego em rajadas (ex.: ALOHA, CSMA).

**3. Revezamento (taking turns)**
- Nós se revezam no acesso, priorizando quem tem mais dados.
- Tenta unir o melhor dos dois mundos (ex.: Token Ring, Polling).

*Visão geral (figura): Protocolos MAC → Particionamento / Acesso aleatório / Revezamento. Métrica de comparação: a escolha da classe depende da carga da rede e da necessidade de garantias de atraso.*

## Slide 15/37 — Protocolos MAC: Particionamento TDMA
O TDMA (Time Division Multiple Access) organiza o acesso ao canal em rodadas periódicas, eliminando colisões através da reserva determinística de tempo.

**Acesso em rodadas**
- **Intervalos fixos:** cada estação recebe um slot de tempo exclusivo para transmitir exatamente um quadro.
- **Ciclo periódico:** após todos os nós terem sua chance, a rodada recomeça.
- **Sem colisões:** como o meio é particionado no tempo, não há sobreposição de sinais.

**Ineficiência com baixa carga:** se um nó não tem dados para enviar, o canal permanece ocioso durante seu slot. Esse tempo não pode ser reutilizado por outros nós ativos.

*Exemplo: rodada com 6 slots — slots 1, 3 e 4 ocupados; os demais vazios. "Apenas nós 1, 3 e 4 transmitem; capacidade desperdiçada nos demais."*

## Slide 16/37 — Protocolos MAC: Particionamento FDMA
O FDMA (Frequency Division Multiple Access) divide o espectro total do canal em bandas de frequência distintas, permitindo que múltiplos nós transmitam simultaneamente sem interferência.

**Divisão por frequência**
- **Canais dedicados:** o espectro é fatiado em bandas de largura fixa alocadas a cada nó.
- **Transmissão contínua:** ao contrário do TDMA, o nó pode transmitir a qualquer momento, desde que permaneça em sua faixa.
- **Isolamento físico:** a separação em frequência evita colisões de sinal no meio compartilhado.

**Limitações de eficiência**
- **Subutilização:** se uma estação não transmite, sua banda de frequência fica ociosa e não pode ser usada por outros.
- **Exemplo:** em uma LAN de 6 estações, se apenas 3 estão ativas, 50% da capacidade do canal é desperdiçada.

*Alocação no espectro (figura): Nó 1, 3 e 4 ativos; nós 2, 5 e 6 vazios — largura fixa por nó.*

**Curiosidade técnica:** o FDMA é a base das comunicações de rádio e TV, onde cada emissora possui sua "fatia" exclusiva do ar.

## Slide 17/37 — Protocolos de Acesso Aleatório: Introdução
Diferente do particionamento, no acesso aleatório não há divisão prévia do canal. Cada nó transmite à taxa máxima, lidando com os conflitos conforme eles ocorrem.

**Premissas de operação**
- **Taxa plena:** quando um nó tem um pacote, ele transmite na velocidade total do canal (R bps).
- **Sem coordenação:** não há sincronização prévia ou "nó mestre" organizando as permissões.

**O fenômeno da colisão:** se dois ou mais nós transmitem simultaneamente, ocorre uma colisão, invalidando os dados de todos os envolvidos.

**O que o protocolo define?**
- Como detectar colisões.
- Como recuperar-se (através de retransmissões após atrasos aleatórios).

*Figura: nós A, B, C num canal R — conflito: uso de R simultâneo.*

**Exemplos clássicos:** ALOHA (puro e slotted), CSMA, CSMA/CD (Ethernet com fio) e CSMA/CA (Wi-Fi 802.11).

## Slide 18/37 — Acesso Aleatório: Slotted ALOHA
O Slotted ALOHA aumenta a eficiência do canal ao exigir que todas as transmissões comecem sincronizadas no início de intervalos de tempo fixos (slots).

**Premissas do sistema**
- **Frames uniformes:** todos os quadros possuem o mesmo tamanho.
- **Slots sincronizados:** o tempo é fatiado em intervalos iguais ao tempo de transmissão de um quadro.
- **Início de slot:** os nós só podem iniciar a transmissão no começo de um slot.
- **Detecção:** todos os nós detectam a colisão antes do fim do slot.

**Operação do nó**
- **Sucesso:** se não houver colisão, o nó envia o próximo quadro no slot seguinte.
- **Colisão:** se houver conflito, o nó retransmite o quadro em cada slot subsequente com **probabilidade p** até obter sucesso.

*Figura: linha do tempo de slots (Slot 1, Slot 2…) com resultados Sucesso, Colisão, Vazio, Sucesso.*

**Vantagem estratégica:** ao forçar o sincronismo, o Slotted ALOHA reduz o tempo de exposição a colisões pela metade em comparação ao ALOHA puro, permitindo uma utilização teórica muito superior do canal.

## Slide 19/37 — Slotted ALOHA: Dinâmica e Avaliação
A eficiência do Slotted ALOHA depende do equilíbrio entre a tentativa de transmissão e o sorteio probabilístico para evitar novas colisões.

*Exemplo de transmissão (3 nós, figura):* os nós 1, 2 e 3 tentam transmitir (T) em slots consecutivos; o canal mostra Colisão, Colisão, Sucesso, Colisão.

**Sincronismo:** todos os nós devem saber exatamente quando cada slot começa e termina.

**Vantagens (prós)**
- Um único nó pode transmitir à taxa total R.
- Altamente descentralizado.
- Simples de implementar.

**Desvantagens (contras)**
- Colisões desperdiçam slots.
- Slots ociosos (vazios).
- Exige sincronização de clocks.

## Slide 20/37 — Eficiência do Slotted ALOHA
A eficiência é definida como a fração de slots que resultam em transmissões bem-sucedidas quando há muitos nós ativos, cada um com muitos quadros para enviar.

**Modelo probabilístico:** suponha N nós, onde cada um transmite em um slot com probabilidade p:
- Sucesso de um nó específico: **P(sucesso) = p(1 − p)^(N−1)**.
- Sucesso de qualquer um dos N nós: **P(qualquer sucesso) = N·p·(1 − p)^(N−1)**.

**Eficiência máxima:** para encontrar o valor ideal, maximizamos a função em relação a p. Para um grande número de nós (N → ∞):
- **Limite teórico: eficiência máxima = 1/e ≈ 0,37.**

*Curva de eficiência (figura): S × carga G, com máximo 0,37 em G = 1.*

**Resultado prático:** na melhor das hipóteses, o canal é utilizado para transmissões úteis apenas 37% do tempo. Os outros 63% são perdidos com colisões ou slots vazios.

## Slide 21/37 — Acesso Aleatório: ALOHA Puro
O ALOHA original (puro) é o supra-sumo da simplicidade: não há slots e não há sincronismo. No entanto, essa liberdade tem um preço alto na probabilidade de colisões.

**Princípio operacional**
- **Transmissão imediata:** quando um quadro chega da camada superior, o nó o transmite instantaneamente.
- **Sem espera:** não há necessidade de aguardar o início de um intervalo (slot).

**Janela de vulnerabilidade:** um quadro enviado em t₀ é vulnerável a qualquer outro quadro que comece no intervalo [t₀ − 1, t₀ + 1]. O período de exposição é o **dobro** do tempo de transmissão de um quadro.

*Por que a eficiência cai? (figura): janela de vulnerabilidade (2 × T) — quadro de i em t₀; outro quadro pode colidir no início (a partir de t₀ − 1) ou no final (até t₀ + 1).*

**Simplicidade vs. performance:** a ausência de sincronismo de clock facilita a implementação, mas dobra a chance de um "atropelamento" entre pacotes.

## Slide 22/37 — Eficiência do ALOHA Puro
A eficiência do ALOHA puro é severamente limitada pela janela de vulnerabilidade duplicada, que exige que o canal esteja livre por dois tempos de transmissão (2 × T).

**Probabilidade de sucesso:** para que um nó i tenha sucesso, nenhum outro nó pode transmitir em dois intervalos críticos: [t₀ − 1, t₀] (sobreposição no início) e [t₀, t₀ + 1] (sobreposição no fim).
- P(sucesso) = p · (1 − p)^(N−1) · (1 − p)^(N−1)
- **P(sucesso) = p · (1 − p)^(2(N−1))**

**Eficiência máxima:** ao otimizar p para N → ∞: **eficiência = 1/(2e) ≈ 0,18.**

**Comparação final:** o ALOHA puro é duas vezes menos eficiente que o Slotted ALOHA devido à falta de sincronismo, utilizando apenas 18% da capacidade teórica do canal.

## Slide 23/37 — Acesso Aleatório: CSMA
O protocolo CSMA (Carrier Sense Multiple Access) introduz a cortesia na rede através do princípio "ouça antes de falar", reduzindo significativamente a ocorrência de colisões.

**Lógica de operação:** ao ter um quadro pronto para enviar, o nó monitora a portadora (carrier):
- **Canal ocioso (idle):** o nó transmite o quadro inteiro imediatamente.
- **Canal ocupado (busy):** o nó adia a sua transmissão para um momento posterior.

**Analogia humana:** equivale a uma conversa educada em uma festa: você espera uma brecha no silêncio antes de começar a falar, evitando interromper os outros.

*Mecanismo de sensoriamento (figura): nó "Sensing…" — canal ocupado × ocioso.*

**O salto evolutivo:** diferente do ALOHA, o CSMA tenta evitar a colisão antes que ela ocorra, em vez de apenas reagir após o erro.

## Slide 24/37 — Colisões no CSMA: O Papel da Propagação
O sensoriamento de portadora reduz, mas não elimina as colisões. O limite fundamental é a velocidade física de propagação do sinal no meio.

**Por que as colisões ocorrem?**
- **Atraso de propagação:** o sinal leva tempo para viajar de um nó a outro (d_prop > 0).
- **Cegueira temporária:** um nó pode ouvir o canal como "ocioso" se a transmissão de outro nó ainda não o atingiu.

**Desperdício de recursos:** diferente do Slotted ALOHA, no CSMA clássico, se uma colisão ocorre, o tempo de transmissão do pacote inteiro é desperdiçado.

*Diagrama de espaço-tempo (figura): nó A inicia a transmissão em t₀; B ouve "vazio" em t₁ e transmite — ZONA DE COLISÃO.*

**Nota:** a probabilidade de colisão é determinada pela relação entre o atraso de propagação e o tempo de transmissão. Quanto maior a distância física entre os nós, maior a vulnerabilidade.

## Slide 25/37 — O "Inimigo" Fundamental: Atraso de Propagação (τ)
A eficiência de quase todos os protocolos MAC é inversamente proporcional ao atraso de propagação. τ não é apenas distância; é o tempo de "cegueira" da rede.

**Distância vs. tempo:** **τ = d / v**
- d: distância física entre os nós.
- v: velocidade do sinal no meio (≈ 2·10⁸ m/s).

O "inimigo" é o fato de que a informação sobre o estado do canal não é instantânea.

**O problema da escala**
- **LAN curta:** τ é pequeno — colisões são detectadas quase instantaneamente.
- **WAN / satélite:** τ é enorme. O CSMA torna-se ineficiente pois o "tempo de incerteza" é muito longo.

*A "cegueira" do sensoriamento (figura): A e B; sinal de A; zona de incerteza (B ainda ouve "vazio"); τ aumenta com a distância.*

**Consequência direta:** protocolos baseados em disputa (CSMA) "morrem" quando τ cresce demais. É por isso que não usamos Wi-Fi para conectar cidades, mas sim protocolos agendados ou ponto-a-ponto.

## Slide 26/37 — CSMA/CD: Detecção de Colisões
O CSMA/CD aprimora o protocolo ao adicionar a capacidade de "ouvir enquanto fala". Isso permite interromper transmissões inúteis assim que uma colisão é detectada.

**Lógica para abortar a transmissão**
1. **Ouve enquanto transmite:** o adaptador monitora a energia no cabo enquanto transmite.
2. **Detecção:** se a energia detectada for maior que a do seu próprio sinal, houve colisão.
3. **Interrupção:** o nó para de enviar o quadro imediatamente.

**Sinal de reforço (jam signal):** ao detectar a colisão, o nó transmite um jam signal de **48 bits** para garantir que todos os outros nós no enlace também percebam a colisão.

*Redução de desperdício (figura): CSMA (sem CD) — colisão, quadro inteiro desperdiçado; CSMA/CD — abortar, canal liberado.*

**Analogia:** é como dois humanos começando a falar juntos. Assim que percebem a sobreposição, ambos param instantaneamente, em vez de terminarem suas frases.

## Slide 27/37 — CSMA/CD: Backoff Binário Exponencial
Após abortar uma transmissão devido a uma colisão, o nó deve aguardar um tempo aleatório antes de tentar novamente. O algoritmo adapta esse tempo à intensidade do tráfego.

**Funcionamento:** após a n-ésima colisão consecutiva para um quadro:
- O nó escolhe um valor aleatório K do conjunto **{0, 1, 2, …, 2ⁿ − 1}**.
- O nó aguarda **K × 512 tempos de bit** (em Ethernet 10 Mbps).

**Crescimento da janela**
- 1ª colisão: n = 1, K ∈ {0, 1}.
- 2ª colisão: n = 2, K ∈ {0, 1, 2, 3}.
- 10ª colisão: n = 10, K ∈ {0, …, 1023}.

*Adaptação ao congestionamento (figura): n = 1 → 0–1; n = 2 → 0–3; n = 3 → 0–7.*

**Por que funciona?** Se poucos nós colidem, a janela pequena garante rapidez. Se muitos nós colidem, a janela cresce exponencialmente para reduzir a probabilidade de um novo choque.

## Slide 28/37 — Eficiência do CSMA/CD
Diferente do ALOHA, a eficiência do CSMA/CD é excelente em redes locais, sendo sensível à relação entre o "tempo de viagem" do sinal e o "tempo de fala" do nó.

**Expressão da eficiência (E):** a eficiência aproximada é dada por
**E = 1 / (1 + 5·d_prop / d_trans)**, onde:
- **d_prop:** tempo máximo de propagação entre os dois nós mais distantes.
- **d_trans:** tempo necessário para transmitir um quadro de tamanho máximo.

**Análise de limites**
- Se d_prop → 0: E → 1 (100%) — redes curtas.
- Se d_trans → ∞: E → 1 (100%) — quadros grandes.

*Sensibilidade do protocolo (figura): eficiência E em função de d_prop/d_trans — melhor desempenho em distâncias curtas; queda com atraso alto.*

**Conclusão prática:** o CSMA/CD é muito melhor que o ALOHA porque o "custo" da colisão é apenas d_prop, e não o tempo de um quadro inteiro (d_trans).

## Slide 29/37 — CSMA/CA: Prevenção de Colisões no Wi-Fi
Em redes sem fio, a detecção de colisão (CD) é inviável devido à alta potência de transmissão local e ao problema do nó escondido. O CSMA/CA utiliza um sistema de reservas e confirmações.

**Mecanismo de acesso**
1. **Sensoriamento:** se o canal estiver livre por um tempo **DIFS**, o nó transmite.
2. **Backoff:** se estiver ocupado, o nó escolhe um tempo aleatório e decrementa apenas enquanto o canal estiver livre.
3. **Confirmação (ACK):** como não há CD, o receptor deve enviar um ACK após um tempo **SIFS**. Sem ACK, o emissor assume colisão.

*Linha do tempo 802.11 (figura): DIFS → DATA → SIFS → ACK. RTS/CTS (opcional).* Para evitar o "nó escondido", usam-se quadros curtos de reserva (Request to Send / Clear to Send) para silenciar outros nós vizinhos.

**Diferença-chave:** o ACK é obrigatório no Wi-Fi. Na Ethernet (CSMA/CD), a camada de enlace não confirma o recebimento; o Wi-Fi faz isso para compensar a instabilidade do meio rádio.

## Slide 30/37 — Protocolo de Reserva: O Mecanismo RTS/CTS
Uma estratégia para evitar grandes colisões é realizar uma "reserva antecipada" do canal através de quadros de controle minúsculos antes do envio dos dados reais.

**O diálogo de reserva**
1. **RTS (Request to Send):** o emissor pede permissão e informa o tempo que necessita.
2. **CTS (Clear to Send):** o receptor confirma, reserva o tempo e avisa a vizinhança.
3. **DADOS:** o emissor transmite com exclusividade garantida no canal.

**Por que usar?**
- **Economia:** colisões só ocorrem nos pacotes RTS (que são muito curtos).
- **Terminal escondido:** resolve o problema de nós que não se ouvem, mas interferem no mesmo receptor.

*Cronograma de reserva (figura): Emissor → RTS; Receptor → CTS (ouvido também por "Outros", que ficam em **NAV**); Emissor → DADOS; Receptor → ACK.*

**Conceito-chave:** o CTS silencia todos os vizinhos do receptor (NAV), criando um "escudo de proteção" para o envio seguro do quadro de dados longo.

## Slide 31/37 — Wi-Fi: Por que o RTS/CTS é desativado por padrão?
Apesar de resolver o problema do terminal escondido, o mecanismo RTS/CTS introduz um overhead (atraso extra). Por isso, a maioria dos fabricantes o mantém desativado por default.

**O limite de RTS (threshold)**
- O RTS/CTS só é disparado se o pacote for maior que um limite (ex.: 2347 bytes).
- Como a maioria dos pacotes de Internet são pequenos, o mecanismo quase nunca é usado.

**Impacto em alta densidade:** em locais com muitos usuários:
- O "caos" do acesso aleatório prevalece.
- Sem RTS, dois nós distantes transmitem quadros longos simultaneamente.
- **Resultado:** colisões massivas de dados pesados, queda drástica na vazão e alta latência.

*O problema do terminal escondido (figura): Access Point, Host A e Host B enviando dados — COLISÃO — "A e B não se ouvem! (transmitem sem saber)".*

**Conclusão prática:** sem RTS, o canal Wi-Fi torna-se ineficiente sob carga alta. Ativar o RTS manualmente em roteadores pode melhorar redes instáveis com muitos vizinhos.

## Slide 32/37 — O Paradoxo do AP Central: Alcance vs. Performance
Instalar o Access Point (AP) no centro geométrico de um ambiente é uma armadilha clássica: maximiza o alcance da cobertura, mas cria o pior cenário para a performance.

**O melhor para o alcance**
- Ao ficar no meio, o AP minimiza a distância máxima até as extremidades do raio físico.
- Reduz zonas mortas de sinal (cobertura homogênea).

**O pior para a performance**
- Os hosts das pontas opostas operam no limite do alcance do sinal.
- **Criação de terminais escondidos:** os hosts conseguem ouvir o AP central, mas nunca se ouvem entre si.
- Sem RTS/CTS ativo, a rede colapsa em colisões de dados longos.

*Geometria do terminal escondido (figura): AP central com Host A e Host B em lados opostos.*

**Diretriz de infraestrutura:** em ambientes densos, prefira espalhar múltiplos APs de menor potência nas bordas (*células menores*) a usar um único AP central potente.

## Slide 33/37 — Protocolos MAC: Em busca do "Melhor de Dois Mundos"
Até agora, vimos dois extremos. O objetivo dos protocolos de revezamento é preencher a lacuna de eficiência entre eles.

**Particionamento de canal**
- **Carga alta:** justo e eficaz (sem colisões).
- **Carga baixa:** ineficaz. Atraso fixo e banda desperdiçada (1/N).

**Acesso aleatório**
- **Carga baixa:** eficaz. Único nó usa 100% da banda.
- **Carga alta:** ineficaz. Sobrecarga massiva de colisões.

*O equilíbrio desejado (figura): eficiência × carga para Aleatório, Particionamento e REVEZAMENTO.*

**Objetivo do "taking turns":** manter a eficiência alta independente da carga, eliminando colisões sem engessar a banda em slots fixos.

**Estratégia:** nós coordenam-se para que apenas quem precisa transmitir tenha a vez, evitando o silêncio do TDMA e o barulho do ALOHA.

## Slide 34/37 — Protocolos MAC: Revezamento (Taking Turns)
Os protocolos de revezamento buscam combinar a eficiência do particionamento em alta carga com a agilidade do acesso aleatório em baixa carga.

**O "melhor dos dois mundos":** alvo — evitar as colisões (desperdício) sem prender os nós a slots fixos e ociosos.

**Método 1: Seleção (Polling)**
- Um nó mestre convida os nós escravos a transmitirem, um por um.
- **Vantagem:** elimina colisões e slots vazios.
- **Desvantagem:** gasto com a sinalização (overhead) e dependência do mestre.

*Mecanismo de polling (figura): Mestre → "Poll" ao nó 1, 2, 3; "Dados"; "Vez do Nó 2".*

**Pontos de falha:** se o nó mestre falha, toda a rede para. Além disso, o tempo que o mestre leva perguntando "você tem dados?" cria um atraso (latência) inerente.

## Slide 35/37 — Protocolos MAC: Passagem de Bastão (Token Passing)
Na passagem de bastão, o direito de transmitir é passado sequencialmente entre os nós através de uma mensagem de controle especial chamada **Token**.

**O mecanismo**
- **Posse do token:** um nó só pode transmitir quadros se estiver segurando o token.
- **Transmissão e liberação:** após enviar seus dados (ou se não tiver nada a enviar), o nó passa o token para o próximo vizinho lógico.
- **Topologia lógica:** geralmente organiza os nós em um anel lógico.

**Vantagens**
- **Eficiência em alta carga:** o canal é usado de forma contínua sem colisões.
- **Determinismo:** é possível garantir um tempo máximo de espera pelo token.

*Anel lógico de tokens (figura): nós 1 a 5 em anel; o token circula constantemente.*

## Slide 36/37 — Resumo de Protocolos de Controle de Acesso (MAC)
A escolha do protocolo MAC ideal depende do meio físico (com ou sem fio) e do perfil de carga da rede.

**1. Particionamento de canal** — divisão estática e justa do recurso.
- Técnicas: TDMA (tempo), FDMA (frequência), CDMA (código).
- Perfil: eficaz sob alta carga; ineficiente sob baixa carga.

**2. Acesso aleatório (dinâmico)** — disputa livre pelo canal com detecção/recuperação.
- Protocolos: ALOHA, CSMA, CSMA/CD, CSMA/CA.
- Cenário: ótimo para tráfego em rajadas e baixa carga.
- Fatores: sensoriamento de portadora (fácil em redes cabeadas, complexo em redes sem fio).

**3. Revezamento (taking turns)** — coordenação centralizada ou distribuída.
- Técnicas: polling (seleção) e token passing (bastão).
- Objetivo: equilibrar latência e eficiência.

**Onde são usados?**

| Protocolo | Tecnologia |
|---|---|
| CSMA/CD | Ethernet |
| CSMA/CA | Wi-Fi 802.11 |
| Polling | Bluetooth |
| Token | Token Ring |
| FDMA/TDMA | 4G / 5G |

**Dica para prova:** lembre-se: redes com fio usam detecção de colisão (CD), enquanto redes sem fio focam na prevenção de colisão (CA) devido ao problema do nó escondido.

## Slide 37/37 — Resumo da Aula: Protocolos MAC e Acesso ao Meio
Sintetizamos as estratégias para compartilhar o canal e os mecanismos para lidar com as limitações físicas do meio.

**Taxonomia de protocolos**
- **Particionamento:** divisão estática (TDMA/FDMA). Ideal para carga constante e pesada.
- **Acesso aleatório:** disputa dinâmica (ALOHA/CSMA). Ótimo para tráfego em rajadas.
- **Revezamento:** equilíbrio via coordenação (polling/token).

**Mecanismo RTS/CTS**
- **Problema:** nó escondido (A e C não se ouvem, mas colidem em B).
- **Solução:** reserva do canal via Request to Send e Clear to Send.

**Conclusões técnicas**
- **Ethernet (CSMA/CD):** detecção de colisão é possível e eficiente no cabo.
- **Wi-Fi (CSMA/CA):** foca na prevenção (CA) e usa ACKs obrigatórios.
- **Eficiência:** o atraso de propagação (τ) é o inimigo fundamental do desempenho.

*Figura: A, B, C — RTS, CTS e "reserva global".*

---

# AULA 11 — Camada de Enlace e LANs: Endereçamento MAC e ARP
*(Profa. Anelise Munaretto e Prof. Mauro Fonseca · DAINF – UTFPR · Referência: Kurose & Ross)*

## Roteiro da aula (slide 2/25)
1. Como Identificar Interfaces: Endereço MAC e ARP
2. O que é Ethernet: Padrão e Equipamentos de LAN
3. Como Diferenciar os Níveis: Switch (L2) vs. Roteador (L3)
4. Como Segmentar a LAN: VLANs e Roteamento Inter-VLAN
5. Como Evitar Loops: Redundância e STP
6. Como Estender a Rede: VPN e Interfaces Virtuais
7. Síntese: A Camada de Enlace na Prática

---

# PARTE 1 — Como Identificar Interfaces: Endereço MAC e ARP

## Slide 3/25 — Endereçamento de Rede: O Endereço MAC
Enquanto a camada de rede gerencia o encaminhamento global, a camada de enlace resolve a entrega física local entre interfaces adjacentes.

**Endereço MAC (48 bits)**
- **Escopo local:** usado para mover quadros de uma interface para outra dentro da mesma sub-rede.
- **Formato flat:** representado por 6 bytes hexadecimais (ex.: 1A:2B:3C:4D:5E:6F).
- **Físico:** gravado na ROM do adaptador (NIC) pelo fabricante.

**Analogia construtiva**
- **MAC = CPF:** identidade única e permanente da interface.
- **IP = CEP/endereço:** localização lógica que muda conforme a rede.

*Estrutura do endereço Ethernet (figura): 1A:2B:3C = fabricante (OUI); 4D:5E:6F = número de série. Espaço total: 48 bits.*

**Dependência de escopo:** o endereço IP de 32 bits roteia o pacote entre sistemas autônomos; o MAC de 48 bits serve apenas para o salto local (hop).

## Slide 4/25 — Endereços MAC e IP na LAN
Cada interface de rede em uma rede local possui, simultaneamente, um endereço lógico (camada de rede) e um endereço físico (camada de enlace).

**Atribuição de endereços**
- **Endereço IP:** atribuído por software (administrador ou DHCP). Está vinculado à sub-rede lógica atual.
- **Endereço MAC:** permanente e embutido de fábrica na interface de hardware.

**O desafio da entrega:** para enviar um pacote a um vizinho na mesma LAN, o emissor precisa encapsular o datagrama IP num quadro de enlace. Como descobrir o MAC do destino sabendo apenas o seu IP?

*Interfaces na mesma rede local (figura): Host A — IP 192.168.1.1, MAC 1A:2B:3C; Host B — IP 192.168.1.2, MAC 4D:5E:6F; Host C — IP 192.168.1.3, MAC 7A:8B:9C.*

**Múltiplas interfaces:** se um dispositivo (como um roteador) possuir mais do que uma interface física ativa, cada uma terá o seu próprio par exclusivo de endereços IP e MAC.

## Slide 5/25 — O Protocolo ARP: Tabela de Mapeamento
O protocolo **ARP (Address Resolution Protocol)** funciona como um tradutor, permitindo mapear um endereço lógico de camada 3 (IP) para um endereço físico de camada 2 (MAC).

**A tabela ARP**
- Cada nó (host ou roteador) na LAN possui uma tabela ARP em cache na sua memória RAM.
- **Mapeamento:** a tabela armazena temporariamente as associações IP → MAC dos vizinhos da mesma sub-rede.
- **Plug-and-play:** a tabela é construída de forma totalmente automática; o administrador não precisa configurar os mapeamentos manualmente.

**Mapeamento em cache (exemplo) — tabela ARP em cache (Host A)**

| Endereço IP | Endereço MAC | TTL |
|---|---|---|
| 192.168.1.2 | 4D:5E:6F | 20 min |
| 192.168.1.3 | 7A:8B:9C | 14 min |

**O tempo de vida (TTL):** cada entrada na tabela possui um TTL (*Time To Live*). Após este período (tipicamente 20 minutos), o mapeamento expira e é apagado, garantindo a atualização caso um dispositivo mude de IP (via DHCP).

## Slide 6/25 — Funcionamento do ARP: Request e Reply
Quando um host quer enviar um pacote para um IP na mesma LAN e o endereço MAC não está na sua tabela, o ARP entra em ação através de duas etapas básicas.

**1. ARP Request (broadcast)**
- O emissor envia um quadro especial contendo o IP de destino.
- Endereço MAC de destino: **FF:FF:FF:FF:FF:FF**.
- Escopo: todos os nós da LAN recebem e processam este quadro.

**2. ARP Reply (unicast)**
- O nó que possui o IP solicitado responde diretamente ao emissor.
- Conteúdo: inclui o seu endereço MAC físico.
- Escopo: direto (unicast); os outros nós ignoram.

*Troca de mensagens na LAN (figura): Host A → "1. Request: Quem é 192.168.1.2?"; Host B → "2. Reply: Meu MAC é 4D:5E:6F".*

**Encapsulamento:** as mensagens ARP são enviadas **diretamente dentro de quadros da camada de enlace** (payloads Ethernet). Elas não possuem cabeçalho IP, pois operam estritamente abaixo da Camada 3.

## Slide 7/25 — ARP Fora da Sub-rede: O Papel do Roteador
Quando o IP de destino pertence a uma sub-rede diferente, o host não pode usar o ARP para procurar o MAC do destino diretamente. O quadro deve ser enviado ao Roteador (Default Gateway).

**Passo a passo (A enviando para B)**
1. O Host A compara o IP de B com a sua máscara e percebe que B é externo.
2. A consulta a sua tabela de roteamento e determina o IP do seu roteador (gateway).
3. A usa o ARP para descobrir o MAC do roteador na LAN local.
4. A envia o quadro para o MAC do roteador, mas preserva o IP final de B.

*Salto A → Roteador (figura):* [MAC Dst: MAC Roteador] [MAC Src: MAC Host A] ------- [IP Dst: IP Host B] [IP Src: IP Host A].

**Regra de ouro:** em uma viagem fim-a-fim, os endereços MAC mudam a cada salto físico (hop-by-hop), enquanto os endereços IP permanecem imutáveis da origem ao destino.

## Slide 8/25 — IPv6 e NDP: O Fim do Broadcast na LAN
O IPv6 elimina o uso de transmissões em broadcast. A resolução de endereços MAC passa a ser feita pelo protocolo **NDP (Neighbor Discovery Protocol)**, que utiliza mensagens multicast extremamente eficientes.

**O custo do IPv4 (ARP)**
- O ARP usa broadcast físico (FF:FF…).
- **Problema:** obriga todos os hosts na LAN a interromperem suas CPUs para processar a pergunta, mesmo que não sejam o destino.

**A engenharia do IPv6 (NDP)**
- O NDP usa mensagens ICMPv6 endereçadas a um grupo multicast (Solicited-Node).
- **Vantagem:** o endereço MAC de destino é derivado do IP procurado. A placa de rede (hardware) dos hosts irrelevantes descarta o quadro imediatamente, poupando a CPU do SO.

*Contraste de sobrecarga na LAN (figura): IPv4 ARP (broadcast) — emissor, alvo e "outro" (CPU acordada! processa e responde); IPv6 NDP (multicast) — o "outro" ignorado pela NIC; apenas o alvo processa e responde.*

---

# PARTE 2 — O que é Ethernet: Padrão e Equipamentos de LAN

## Slide 9/25 — A Estrutura do Quadro Ethernet
O formato do quadro Ethernet permaneceu notavelmente estável desde a sua criação, focando na simplicidade, na ausência de estados de conexão (*connectionless*) e no processamento rápido em hardware.

*Estrutura:* **Preâmbulo (8 bytes) | MAC Destino (6 bytes) | MAC Origem (6 bytes) | Tipo (2 bytes) | Dados/Payload (46–1500 bytes) | CRC (4 bytes)**.

**Cabeçalho (header)**
- **Preâmbulo:** padrão alternado de bits (101010…) usado para "acordar" a interface e sincronizar os relógios do emissor e do receptor.
- **Endereços MAC:** permitem ao adaptador de rede filtrar quadros indesejados em hardware, poupando a CPU do host.
- **Tipo:** indica o protocolo de camada superior (ex.: IPv4, ARP) para correta multiplexação.

**Carga e verificação (trailer)**
- **Dados (payload):** carrega o datagrama. O limite máximo é a MTU (1500 bytes). Se tiver menos de 46 bytes, recebe bits de preenchimento (*padding*).
- **CRC (FCS):** verificação de redundância cíclica. Permite ao receptor detectar erros físicos no nível dos bits; se corrompido, o quadro é silenciosamente descartado.

## Slide 10/25 — A Evolução Físico-Lógica: Hubs vs. Switches
A interligação de redes locais evoluiu de dispositivos de difusão física (hubs) para comutadores inteligentes (switches), eliminando os gargalos de colisões.

**Hub (Camada 1 — Física)**
- **Repetidor:** replica o bit recebido para todas as portas.
- **Domínio único:** meio compartilhado (half-duplex).
- **Desempenho:** sofre com colisões em alta carga.
- *Figura: Hub com Hosts A, B, C — "Colisão" — 1 domínio de colisão.*

**Switch (Camada 2 — Enlace)**
- **Encaminhamento:** lê o MAC de destino e envia apenas para a porta correta.
- **Microsegmentação:** portas isoladas (full-duplex).
- **Simultaneidade:** transmissões cruzadas sem interferência.
- *Figura: Switch com Hosts A, B, C — "A → B (isolado)" — múltiplos domínios isolados.*

## Slide 11/25 — O Cérebro do Switch: Self-Learning e Tabela MAC
Diferente do hub, o switch possui "memória". Este constrói dinamicamente uma tabela de mapeamento para encaminhar os quadros de forma cirúrgica e evitar colisões.

**1. Aprendizagem (MAC de origem):** quando um quadro chega a uma porta, o switch grava o endereço MAC de origem e a porta de entrada correspondente na sua Tabela MAC (com um timer de validade).

**2. Encaminhamento (MAC de destino):** de seguida, o switch lê o MAC de destino e consulta a tabela:
- **Se conhecido (hit):** envia o quadro apenas para a porta registrada na tabela (unicast).
- **Se desconhecido (miss):** faz **inundação (flooding)**, enviando o quadro para todas as portas (exceto aquela por onde o quadro chegou).

*Construção da tabela MAC (figura): Switch com portas P1, P2, P3 ligadas aos Hosts A, B, C; um quadro com origem A chega pela P1; Tabela MAC: MAC_A → P1; MAC_B → P2; <vazio>. "Aprende".*

**Plug-and-play:** o administrador não precisa configurar a tabela MAC manualmente. O switch é transparente: aprende a topologia passivamente apenas observando o tráfego que o atravessa.

## Slide 12/25 — Domínio de Broadcast: Alcance e Limites
Um domínio de broadcast é a área lógica da rede onde qualquer host pode enviar um quadro de difusão (MAC FF:FF…) e ser ouvido por todos os outros.

**Propagação (L2)**
- **Hubs e switches:** repassam o broadcast para todas as portas ativas.
- **Escopo:** por padrão, todos os dispositivos plugados em uma cascata de switches formam um único domínio.

**Barreira de contenção (L3)**
- **Roteadores:** são os limites naturais. Eles não repassam broadcast de uma interface para outra.
- **VLANs:** criam barreiras artificiais dentro do switch de Camada 2.

*O roteador como fronteira lógica (figura): Switch A — Domínio 1 — Roteador (barreira, "STOP") — Switch B — Domínio 2.*

**O problema da escala:** domínios muito grandes geram *broadcast storms* e excesso de interrupções de CPU em todos os hosts para processar tráfego ARP/DHCP irrelevante.

---

# PARTE 3 — Como Diferenciar os Níveis: Switch (L2) vs. Roteador (L3)

## Slide 13/25 — Comutadores (Switches) vs. Roteadores
Embora ambos os dispositivos operem no modelo **store-and-forward** (armazenam o pacote completo, verificam o CRC e depois encaminham), eles pertencem a mundos conceituais diferentes.

**Comutadores (switches L2)**
- **Camada de operação:** atuam estritamente na Camada 2 (enlace).
- **Identificação:** tomam decisões baseadas no endereço físico MAC.
- **Construção da tabela:** aprendizado passivo via autoaprendizagem (observação do tráfego local e inundação/flooding).
- **Escopo:** projetados para interconectar hosts dentro da mesma sub-rede (LAN).

**Roteadores (routers)**
- **Camada de operação:** atuam na Camada 3 (rede) do modelo OSI/Internet.
- **Identificação:** tomam decisões baseadas no endereço lógico IP.
- **Construção da tabela:** aprendizado ativo através de algoritmos de roteamento (OSPF, BGP, RIP) ou rotas estáticas.
- **Escopo:** projetados para interconectar redes distintas (WAN/Internet) e isolar broadcast.

**Conclusão de engenharia de redes:** o comutador é ideal para alta velocidade local (comutação em hardware via ASICs com latência próxima de zero), enquanto o roteador é essencial para escalabilidade, controle de tráfego global e segurança de fronteira.

## Slide 14/25 — SDN: Unificação e Generalização do Hardware
No paradigma de Redes Definidas por Software (SDN), a distinção rígida entre switches, roteadores e firewalls desaparece. O hardware é unificado em uma caixa genérica de **encaminhamento generalizado**.

**Abordagem tradicional (silos)** — cada função exige uma caixa proprietária verticalizada:
- Switch L2: comuta por endereço MAC.
- Roteador L3: encaminha por IP de destino.
- Firewall: bloqueia por portas L4 (TCP/UDP).
- NAT: traduz e modifica endereços IP.

**A visão SDN (caixa única):** o hardware torna-se um dispositivo programável comum (*white-box*). É o controlador SDN (via software) que define se a caixa atuará como switch, roteador ou firewall.

**Abstração match-plus-action — tabela de fluxo OpenFlow (SDN)**

| Regras de casamento (match) | Ações (action) |
|---|---|
| Camada 2: MAC Dst = X | Encaminhar porta 3 |
| Camada 3: IP Dst = Y | Modificar TTL e enviar |
| Camada 4: Port Dst = 22 | DROP (bloquear) |
| IP Src = Z | Modificar IP e enviar |

**Abstração multicamadas:** as tabelas de fluxo permitem casar cabeçalhos de forma combinada (L2 + L3 + L4) simultaneamente. Uma única regra pode validar o MAC, o IP e a porta TCP de um pacote para tomar uma decisão.

---

# PARTE 4 — Como Segmentar a LAN: VLANs e Roteamento Inter-VLAN

## Slide 15/25 — Redes Locais Virtuais (VLANs)
Apesar de os switches isolarem colisões, por padrão, eles formam um único domínio de broadcast. As VLANs permitem fatiar um switch físico em múltiplos switches lógicos e independentes.

**O problema da LAN única**
- **Desempenho:** tráfego de broadcast (como ARP e DHCP) inunda todas as portas, consumindo banda.
- **Segurança:** todos os hosts se enxergam na mesma sub-rede, independentemente do departamento.

**A solução (VLAN)**
- **Isolamento lógico:** agrupa portas do switch via software. O tráfego de uma VLAN não vaza para outra.
- **Flexibilidade:** o agrupamento ignora a disposição física (cabos). Mudar um host de rede exige apenas reconfigurar a porta, sem mover fios.

*Um hardware, duas redes lógicas (figura): switch físico único — portas 1–12 (VLAN 10: TI 1, TI 2) e portas 13–24 (VLAN 20: RH 1, RH 2) — isolado.*

**Roteamento inter-VLAN:** para que um host da VLAN 10 comunique com um da VLAN 20, o quadro não pode cruzar diretamente o switch. Ele deve passar por um **roteador (Camada 3)**, pois pertencem a sub-redes lógicas diferentes.

## Slide 16/25 — Trunking de VLANs e o Padrão IEEE 802.1Q
Quando as VLANs se estendem por múltiplos comutadores físicos, utiliza-se uma única ligação física dedicada chamada **Trunk (tronco)** para transportar o tráfego de todas as VLANs em simultâneo.

*Quadro 802.1Q (figura):* **MAC Dst (6 B) | MAC Src (6 B) | Tag 802.1Q (4 B) | Type (2 B) | Dados (payload) | CRC (4 B)**.

**Ligações de tronco (trunking)**
- **Eficiência:** evita a necessidade de passar um cabo físico diferente para cada VLAN entre os comutadores.
- **Agrupamento:** uma única porta configurada como trunk transporta dados isolados de todas as redes.

**O mecanismo de tagging**
- **Inserção:** o switch de origem insere a tag de 4 bytes com o **VLAN ID** (campo de 12 bits, até 4096 VLANs).
- **Remoção:** o switch de destino lê o ID, remove a tag e entrega o quadro limpo ao host final.

**Isolamento de escopo:** os hosts finais (computadores, servidores) não compreendem as tags 802.1Q. A inserção e a remoção da etiqueta são operações transparentes realizadas estritamente em hardware pelos comutadores.

---

# PARTE 5 — Como Evitar Loops: Redundância e STP

## Slide 17/25 — Redundância e o Protocolo Spanning Tree (STP)
Para evitar interrupções, as redes usam caminhos redundantes. Porém, ciclos físicos na Camada 2 causam loops infinitos, pois quadros Ethernet não possuem campo TTL.

**O perigo do loop**
- **Broadcast storm:** um único quadro ARP em broadcast circula infinitamente, consumindo toda a banda da LAN.
- **Instabilidade:** a tabela MAC do switch oscila constantemente, pois o mesmo endereço parece vir de portas diferentes.

**A solução: STP (IEEE 802.1D)** — o algoritmo desativa caminhos redundantes de forma lógica, mantendo apenas um caminho ativo por destino para eliminar o ciclo.

*Topologia com prevenção de loop (figura): Switch 1 (Root), Switch 2 e Switch 3, com um link bloqueado (X).*

**Recuperação automática:** se o link principal falhar, o STP detecta a queda e desbloqueia automaticamente o link reserva em poucos segundos, restaurando a conectividade da LAN.

## Slide 18/25 — Comunicação Inter-VLAN: A Barreira Lógica
Por definição, o switch bloqueia o tráfego entre VLANs diferentes para garantir isolamento. Para que elas se comuniquem, é obrigatório o uso de um dispositivo de Camada 3 (roteador).

**O isolamento de camada 2** — mesmo compartilhando o mesmo hardware:
- Um quadro da VLAN 10 nunca será entregue a uma porta da VLAN 20 pelo switch.
- Elas pertencem a domínios de broadcast e sub-redes IP distintas.

**A solução: o gateway.** O tráfego deve sair da VLAN de origem, ser processado por um roteador (ou switch L3) e ser reencapsulado para a VLAN de destino.

*Caminho do pacote (VLAN 10 → 20) (figura): Host A (portas VLAN 10) — switch único — link de tronco — Roteador (L3); passos "1. Sobe L3" e "2. Desce L3" até o Host B (portas VLAN 20).*

**Inter-VLAN routing:** sem o roteador fazendo o papel de "ponte lógica", as VLANs seriam ilhas de conectividade totalmente isoladas.

---

# PARTE 6 — Como Estender a Rede: VPN e Interfaces Virtuais

## Slide 19/25 — VPN: O Túnel de Camada 2 sobre a Internet
Uma VPN (Virtual Private Network) estende uma rede privada através de uma infraestrutura pública. Para os hosts, a VPN funciona como um link direto de camada 2, isolando o tráfego do resto da Internet.

**A ilusão da adjacência direta** — a beleza da VPN na perspectiva da camada de enlace:
- **Canal virtual:** dois hosts distantes geograficamente operam como se estivessem no mesmo domínio de broadcast/LAN.
- **Transparência:** aplicações locais não sabem (e não precisam saber) que os dados estão cruzando roteadores públicos globais.

**Mecanismo de encapsulamento:** o pacote original de dados (com IP privado) é tratado como *payload* comum e criptografado. Ele recebe um novo cabeçalho de transporte (IP público) para conseguir trafegar pela Internet até o gateway destino.

*Abstração do tunelamento seguro (figura): Host local (IP privado) — GW A — Internet pública — GW B — Rede matriz (IP privado); túnel VPN criptografado.*

**Os quatro pilares:** para garantir que essa "extensão de cabo virtual" seja segura, os protocolos de VPN (como IPsec ou OpenVPN) injetam obrigatoriamente: **autenticação, confidencialidade (criptografia), integridade e antirrepetição**.

## Slide 20/25 — Anatomia do Encapsulamento em uma VPN
Para trafegar com segurança pela Internet pública, o pacote original gerado pelo host sofre uma transformação profunda através do encapsulamento e da criptografia.

**O pacote original (IP privado):** contém o cabeçalho IP real com os IPs privados dos hosts e os dados da aplicação. Ele não pode trafegar diretamente na Internet.

**Modo túnel (o envelopamento)**
1. O pacote original é criptografado por completo (cabeçalho + dados).
2. Um cabeçalho de segurança (ESP/AH) é adicionado para garantir integridade.
3. Um novo cabeçalho IP (público) é inserido na frente, contendo os IPs dos gateways.

**Modificação do pacote de dados**
1. *Pacote original (antes da VPN):* [IP Orig. (privado)] [Dados da aplicação (TCP/UDP)].
2. *Pacote encapsulado no túnel VPN:* [Novo IP (público)] [Cab. ESP] [**ÁREA CRIPTOGRAFADA**: IP original + dados].

**Visão dos roteadores da Internet:** os roteadores intermediários na Internet pública analisam apenas o novo IP externo. Eles guiam o pacote até o destino sem ter acesso ao conteúdo original.

## Slide 21/25 — VPN: O Paradigma IP-sobre-IP
Diferente da entrega padrão, onde o pacote IP é colocado em um quadro local, na VPN o pacote é encapsulado em um novo pacote IP público para "viajar" pela Internet.

**1. Entrega local (padrão):** o pacote IP é colocado em um quadro Ethernet. O destino MAC é o vizinho ou o roteador local. O pacote não sai da LAN.

**2. Entrega VPN (tunelada)**
- **Encapsulamento:** o pacote IP privado é tratado como DADOS por um novo cabeçalho IP público.
- **Entrega remota:** somente ao chegar no destino (Gateway B), o IP externo é removido e o pacote original é finalmente colocado em um quadro Ethernet local da rede remota.

*A jornada do pacote: de LAN a LAN (figura): Host A (192.168.1.10) — Gateway VPN A (encapsula) — Internet pública (novo IP público externo [IP privado interno]) — Gateway VPN B (desencapsula) — Host B (192.168.2.50).*

**Conclusão prática:** para a Internet, o que circula é um pacote entre dois gateways (GW A para GW B). O conteúdo (pacote original) viaja como carga útil invisível, preservando o endereçamento privado da empresa.

## Slide 22/25 — A Visão do SO: Interfaces TUN/TAP
A ilusão de um "link direto" é criada no sistema operacional por meio de drivers de dispositivos virtuais: **TUN (Network Tunnel)** e **TAP (Network Tap)**.

**Interface TUN (Camada 3 — IP)**
- Atua ao nível da camada de rede.
- O SO envia pacotes IP para a tun0, onde um software (ex.: OpenVPN) os intercepta e criptografa.

**Interface TAP (Camada 2 — Ethernet)**
- Atua ao nível da camada de enlace.
- Funciona como uma placa física virtual, lidando com quadros Ethernet e permitindo pontes de rede (bridging).

*Fluxo interno no host (figura): Espaço de usuário (aplicações: browser/SSH; software VPN) — Kernel do SO (tabela de rotas) — interface tun0 — interface eth0: 1. tráfego IP; 2. intercepta; 3. IP público; 4. para a Web.*

**Conexão com enlace:** a distinção TUN/TAP prova ao aluno que podemos simular virtualmente os comportamentos de L2 ou L3 via software.

## Slide 23/25 — Interface TAP: Bridging e Extensão da Camada 2
Diferente da TUN, a interface TAP opera como uma placa Ethernet virtual pura. Ela permite "pendurar" máquinas virtuais ou usuários remotos diretamente no switch da LAN.

**O cenário de bridging (ponte)**
- A interface tap0 captura quadros Ethernet completos (incluindo preâmbulo e MAC).
- O SO cria uma bridge de software (ex.: br0) que une a placa física (eth0) à virtual (tap0).

**Vantagens na camada 2**
- **Transparência:** a VM recebe DHCP e ARP da rede física real.
- **Protocolos não-IP:** suporta tráfego que não seja IP (ex.: NetBIOS, IPX, AppleTalk) e tráfego de broadcast total.

*Exemplo: conectando uma VM à LAN (figura): Switch físico (LAN) — NIC (eth0) — Bridge L2 (br0) — TAP (tap0) — "cabo virtual" — Máquina virtual (MAC: AA:BB:CC…); ARP, DHCP e quadros Ethernet.*

**Conclusão prática:** usar TAP é o equivalente a usar um extensor de cabo Ethernet. A rede física não sabe que a VM é virtual; para o switch, ela é apenas mais um endereço MAC na porta.

## Slide 24/25 — Como a eth0 recebe quadros de outros MACs?
Por padrão, uma placa física descarta quadros destinados a outros MACs. Para viabilizar interfaces TAP e VMs, utilizamos o **modo promíscuo** e uma **bridge de software**.

**1. O modo promíscuo:** ao adicionar a eth0 a uma bridge, o SO desativa o filtro de hardware da NIC. A placa passa a capturar todos os quadros que chegam ao cabo, ignorando o MAC de destino.

**2. A bridge (switch em software):** a interface br0 funciona como um switch real:
1. Recebe o quadro "estranho" da eth0.
2. Consulta sua tabela CAM.
3. Encaminha o quadro para a tap0 baseada no MAC da VM.

*Fluxo de dados: cabo → VM (figura): cabo da LAN → NIC física (eth0, modo promíscuo!) → switch virtual (br0) — "encaminha pelo MAC de destino" — interface tap0 → máquina virtual (MAC próprio).*

**Analogia final:** a eth0 torna-se um "ouvido absoluto": ela escuta tudo o que passa na rede e entrega para o switch virtual (br0) decidir quem deve realmente receber a mensagem.

---

# PARTE 7 — Síntese: A Camada de Enlace na Prática

## Slide 25/25 — Resumo: Da LAN Física à Virtualização
A camada de enlace evoluiu de um transporte de bits para uma camada de abstração, permitindo que redes globais se comportem como adjacências locais seguras.

**Descoberta e identidade**
- **MAC vs. IP:** identidade física fixa vs. lógica móvel.
- **ARP/NDP:** tradução vital L3 → L2.

**Infraestrutura inteligente**
- **Switches:** microsegmentação e self-learning.
- **VLANs/Trunking:** fatiamento lógico do hardware.
- **STP:** redundância física sem loops fatais.

**Virtualização moderna**
- **VPN:** link virtual L2 sobre IP público.
- **TUN/TAP:** hardware emulado por software.
- **SDN:** hardware genérico programável.

*Hierarquia de abstração (figura): SDN / Software (lógica) → TUN / TAP / VPN (túneis) → VLAN / Switch (isolamento) → Ethernet / MAC (hardware).*

**Conclusão:** dominar a camada de enlace moderna é entender que o cabo é opcional, mas o MAC é a base de tudo.
