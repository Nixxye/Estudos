# Camada de enlace do zero — MAC, CSMA/CD, ARP, Ethernet, switch, VLAN

> **Objetivo:** entender como **vizinhos diretos** trocam quadros: como se **compartilha o meio** (colisões, backoff), como se **identifica** cada interface (MAC) e se descobre o MAC de um IP (**ARP**), como funciona o **switch** (aprende e inunda), o que são **VLANs**, **STP** e **VPN**, e resolver as questões de **"quais endereços aparecem no quadro?"**.
> Fonte: slides **A10** e **A11**, Tarefa ARP, Tarefa de revisão e prova 2019. Itens *(além dos slides)* ajudam a entender.
> Complementos: [Resumo_P2_Redes.md §8–§9](Resumo_P2_Redes.md) · [Gabarito_P2_Redes.md](Gabarito_P2_Redes.md) · [Fluxo_Completo_P2.md](Fluxo_Completo_P2.md).

## Índice
1. O que é a camada de enlace (e o que ela **não** é)
2. Serviços do enlace
3. Meio compartilhado e colisão
4. Protocolos MAC: particionamento, aleatório, revezamento
5. CSMA/CD (Ethernet) — a fundo
6. CSMA/CA (Wi-Fi), terminal escondido e RTS/CTS
7. Endereço MAC e ARP
8. O quadro Ethernet
9. Hub × Switch × Roteador e o switch por dentro
10. Domínios de colisão e de broadcast
11. VLAN, trunk, STP e VPN
12. MAC e IP em cada salto (a regra mais cobrada)
13. Exercícios resolvidos

---

# 1. O que é a camada de enlace

- **Nós:** hosts, roteadores, switches. **Enlaces:** canais entre **nós adjacentes** (cabo, fibra, rádio). **Quadro (frame):** PDU da camada 2 — encapsula **um datagrama**.
- **Salto-a-salto (hop-by-hop):** diferente da camada de rede (fim-a-fim), o enlace leva o datagrama **de um nó até o vizinho**. Em cada salto o quadro é **desmontado e refeito** (com novo cabeçalho/MAC) e pode usar **protocolos de enlace diferentes** (Wi-Fi no 1º salto, Ethernet no 2º…).
- **Analogia (slide):** turista Joinville → Versalhes: ônibus, avião, trem. O **datagrama (turista)** é o mesmo; o **protocolo de enlace (meio de transporte)** muda a cada trecho.

---

# 2. Serviços do enlace

| Serviço | O que faz |
|---|---|
| **Enquadramento (framing)** | encapsula o datagrama: **cabeçalho + trailer** |
| **Acesso ao meio (MAC)** | regras para compartilhar um canal broadcast |
| **Endereçamento MAC** | identificador físico de **48 bits** da interface |
| **Entrega confiável** | útil em enlaces **ruidosos** (sem fio); **rara** em fibra |
| **Controle de fluxo** | o transmissor não "afoga" o receptor |
| **Detecção de erros** (CRC) | descobre bits corrompidos (descarta ou pede reenvio) |
| **Correção de erros (FEC)** | corrige sem retransmitir |
| **Half-duplex × full-duplex** | alternado (hub, Wi-Fi antigo) × simultâneo (switch moderno) |
- **Por que confiabilidade no enlace e no transporte?** **Recuperação local é mais rápida** que esperar uma retransmissão fim-a-fim, sobretudo em enlaces ruidosos.
- **Implementação:** híbrida. **Software:** driver no SO prepara o datagrama e trata interrupções. **Hardware:** o **adaptador (NIC)** faz **framing, MAC e CRC**; comunica-se com a memória por **DMA** (sem sobrecarregar a CPU).

---

# 3. Meio compartilhado e colisão

- **Dois tipos de enlace:** **ponto-a-ponto** (exclusivo; **sem colisão**; ex.: switch↔host, PPP) × **broadcast/compartilhado** (vários nós no mesmo canal: Ethernet clássica, Wi-Fi, satélite).
- **Colisão:** quando 2 ou mais nós transmitem **ao mesmo tempo**, os sinais **se somam algebricamente** e os dados são **destruídos**. Exemplo (slide): A envia +5 V (bit 1), B envia −5 V (bit 0) ⇒ no fio, **0 V** = "ausência de transmissão" ⇒ dados perdidos.
- **Protocolo MAC:** **algoritmo distribuído** que decide **quando cada nó pode transmitir**. Restrição: a coordenação usa **o próprio canal** (não há "canal mestre").
- **Protocolo ideal (canal de R bps):** (1) **1 nó ⇒ taxa R**; (2) **M nós ⇒ R/M cada**; (3) **descentralizado** (sem mestre, sem clock global); (4) **simples**.

---

# 4. Protocolos MAC

| Família | Ideia | Exemplos | Boa em... | Ruim em... |
|---|---|---|---|---|
| **Particionamento** | fatias exclusivas | **TDMA** (tempo), **FDMA** (frequência), CDMA (código) | **alta carga** (justo, sem colisão) | **baixa carga** (fatias ociosas; banda 1/N) |
| **Acesso aleatório** | canal inteiro; tolera e resolve colisões | **ALOHA, CSMA, CSMA/CD, CSMA/CA** | **baixa carga** (1 nó usa 100%) / rajadas | **alta carga** (colisões) |
| **Revezamento** | vez controlada | **Polling**, **Token passing** | equilíbrio: sem colisão e sem fatia fixa | overhead / dependência do mestre |

## 4.1 TDMA e FDMA
- **TDMA:** o tempo é dividido em **rodadas** de **slots**; cada nó tem **um slot por rodada**. **Sem colisão**, mas se o nó não tem dado, **o slot fica ocioso** (exemplo: 6 slots, só 3 nós ativos ⇒ metade desperdiçada).
- **FDMA:** o espectro é fatiado em **faixas fixas** por nó (rádio/TV). Mesmo problema: faixa sem uso **não é reaproveitada** (6 estações, 3 ativas ⇒ 50% perdido).

## 4.2 ALOHA
- **Slotted ALOHA** (quadros iguais; **slots sincronizados**; transmissão só no início do slot): sucesso ⇒ próximo quadro no slot seguinte; **colisão ⇒ retransmite em cada slot seguinte com probabilidade p** até conseguir.
  - Probabilidade de um nó específico ter sucesso: **p(1−p)^(N−1)**; de **qualquer** nó: **N·p·(1−p)^(N−1)**.
  - Maximizando (p = 1/N, N → ∞): **eficiência máxima = 1/e ≈ 0,37** (37% dos slots úteis; 63% perdidos em colisões/ociosos).
  - **Prós:** 1 nó pode usar R inteira; descentralizado; simples. **Contras:** slots perdidos (colisão/vazio) e **exige sincronização de clock**.
- **ALOHA puro** (sem slots): transmite **imediatamente**. **Janela de vulnerabilidade = 2 × T** (um quadro enviado em t₀ colide com qualquer outro que comece em [t₀−1, t₀+1]).
  - P(sucesso) = p(1−p)^(2(N−1)) ⇒ eficiência máxima **1/(2e) ≈ 0,18**: **metade** do Slotted ALOHA.

## 4.3 CSMA ("ouça antes de falar")
- **Canal ocioso ⇒ transmite o quadro inteiro; ocupado ⇒ adia.** Tenta **evitar** a colisão antes que ocorra.
- **Mesmo assim colide**, por causa do **atraso de propagação τ = d/v** (v ≈ 2×10⁸ m/s): o nó B ouve "vazio" porque o sinal de A **ainda não chegou** (zona de colisão no diagrama espaço-tempo). **No CSMA puro o quadro inteiro é desperdiçado** numa colisão.
- **O "inimigo" é o τ:** quanto **maior a distância**, maior a vulnerabilidade. Em **WAN/satélite** o CSMA fica ineficiente ("não usamos Wi-Fi para conectar cidades").

## 4.4 Revezamento
- **Polling (seleção):** um **mestre** convida cada escravo a transmitir. **Sem colisões nem slots vazios**, mas **overhead** de consultar e **ponto único de falha** (mestre). Ex.: Bluetooth.
- **Token passing:** um **token** circula em um **anel lógico**; **só quem tem o token transmite**. Eficiente sob carga alta, **determinístico**. Ex.: Token Ring.

---

# 5. CSMA/CD (Ethernet com fio) — a fundo

## 5.1 O algoritmo
1. **Carrier sense:** o adaptador **ouve** o canal. Se **livre**, começa a transmitir; se **ocupado**, aguarda.
2. **Transmite e ouve ao mesmo tempo (collision detection):** se a energia no cabo **superar** a do próprio sinal ⇒ **colisão**.
3. **Aborta** imediatamente (não gasta o quadro inteiro) e envia um **jam signal de 48 bits** (garante que **todos** percebam).
4. **Backoff exponencial binário:** após a **n-ésima colisão consecutiva** do mesmo quadro, escolhe **K ∈ {0, 1, …, 2ⁿ − 1}** ao acaso e **espera K × 512 tempos de bit**; depois **volta ao passo 1**.
   - n = 1 ⇒ K ∈ {0,1} · n = 2 ⇒ {0..3} · n = 3 ⇒ {0..7} · **n ≥ 10 ⇒ {0..1023}** (o expoente para em 10).
   - *(além dos slides)* após **16 tentativas** o adaptador desiste.

## 5.2 Por que o backoff é "exponencial"?
**Adapta o tempo de espera à carga estimada.** Se poucas estações colidem, uma janela pequena resolve rápido; se **muitas** colidem, a janela **dobra a cada colisão**, reduzindo a probabilidade de novo choque.
**Numérico:** duas estações que colidem uma vez escolhem K ∈ {0,1}; a chance de **escolherem o mesmo valor** (e colidirem de novo) é **1/2**. Na 2ª colisão, K ∈ {0..3}: chance de coincidir **1/4**; na 3ª, **1/8**, e assim por diante.

## 5.3 Contas úteis
- **Tempo de bit** em Ethernet 10 Mbps = **0,1 µs** ⇒ **512 tempos de bit = 51,2 µs**.
- **Exemplos:** 3ª colisão, K = 5 ⇒ espera **5 × 51,2 = 256 µs**. Máximo após 10 colisões: K = 1023 ⇒ **≈ 52,4 ms**.
- **Eficiência do CSMA/CD:** `E = 1 / (1 + 5·d_prop/d_trans)`
  - Rede curta (LAN): d_prop = 2,5 µs (500 m), d_trans (1500 B a 10 Mbps = 12 000 bit) = 1,2 ms ⇒ `E = 1/(1 + 5×0,00208) ≈ 0,99` (**99%**).
  - Satélite: d_prop = 250 ms ⇒ `E = 1/(1 + 5×208) ≈ 0,001` (**0,1%**).
  - Conclusão: `E → 1` se **d_prop → 0** (redes curtas) ou **d_trans → ∞** (quadros grandes). **O custo de uma colisão no CSMA/CD é só ~d_prop** (aborta cedo), não um quadro inteiro.
- *(além dos slides)* o quadro mínimo (**64 B** = 512 bits) garante que a estação **ainda esteja transmitindo** quando a colisão volta, para poder detectá-la.

---

# 6. CSMA/CA (Wi-Fi 802.11)

## 6.1 Por que não usar CD no sem fio?
Em rádio, **a potência do próprio transmissor "ensurdece" o receptor local** (não dá para ouvir a colisão enquanto se transmite) e existe o problema do **terminal escondido**. Por isso o Wi-Fi **previne** (CA) em vez de detectar.

## 6.2 Mecanismo
1. **Sensoriamento:** se o canal estiver **livre por um tempo DIFS**, transmite.
2. **Backoff:** se **ocupado**, escolhe um tempo aleatório e **decrementa apenas enquanto o canal estiver livre**.
3. **ACK obrigatório:** o receptor responde com **ACK após SIFS**; **sem ACK, o emissor assume colisão** e repete.
```
[canal livre DIFS] ── DATA ── (SIFS) ── ACK
```
**Diferença-chave:** na **Ethernet (CD)** o enlace **não confirma**; no **Wi-Fi (CA)** o **ACK é obrigatório** (compensa a instabilidade do rádio).

## 6.3 Terminal escondido e RTS/CTS
- **Terminal escondido:** A e B **não se ouvem**, mas ambos transmitem para o AP ⇒ **colidem no AP** (cada um "acha" o canal livre).
- **RTS/CTS (reserva):** o emissor envia **RTS** (Request to Send, curto, informa o tempo necessário); o receptor responde **CTS** (Clear to Send), que **silencia toda a vizinhança do receptor (NAV)**; só então vão os **dados** e o **ACK**. **Colisões ficam restritas aos RTS** (pequenos).
- **Por que vem desligado por padrão?** gera **overhead**; só dispara acima de um **limite de tamanho** (ex.: 2347 B). Em ambientes densos, ligá-lo pode melhorar a rede.
- **Paradoxo do AP central:** maximiza o alcance mas cria **terminais escondidos** nas pontas; melhor **várias células menores**.

## 6.4 Regra de prova
**Redes com fio ⇒ CSMA/CD (detecção). Redes sem fio ⇒ CSMA/CA (prevenção + ACK).**

---

# 7. Endereço MAC e ARP

## 7.1 MAC × IP

| | IP | MAC |
|---|---|---|
| Camada | 3 | 2 |
| Tamanho | 32 bits (v4) / 128 (v6) | **48 bits**, 6 bytes em hexa (`1A:2B:3C:4D:5E:6F`) |
| Quem atribui | software (admin/DHCP), **muda com a rede** | **fábrica** (gravado na ROM da NIC): OUI (fabricante) + nº de série |
| Escopo | **fim-a-fim** | **local** (o salto) |
| Analogia | CEP/endereço | **CPF** |
Cada **interface** tem **um par** (IP, MAC); um roteador com 2 interfaces tem 2 pares. O **MAC de broadcast** é **FF:FF:FF:FF:FF:FF**.

## 7.2 ARP (Address Resolution Protocol)
**Para quê:** descobrir o **MAC** de um vizinho na **mesma LAN** conhecendo só o **IP**.
- **Tabela ARP** (em RAM de cada nó): `IP → MAC → TTL` (≈ **20 min**; depois expira, para acompanhar mudanças de IP por DHCP). Montada **automaticamente**.
- **ARP Request** — quadro **broadcast** (MAC dst FF:FF…): "quem tem o IP *X*? responda com o MAC". **Todos** na LAN recebem.
- **ARP Reply** — quadro **unicast** ao solicitante com o **MAC** do dono do IP. Os demais ignoram.
- As mensagens ARP vão **direto em quadros Ethernet** (tipo = ARP), **sem cabeçalho IP**.

**Por que request em broadcast e reply em unicast? 🔥**
- **Request em broadcast:** o solicitante **não conhece o MAC** do destino (é o que ele procura) ⇒ não pode endereçar a ninguém específico.
- **Reply em unicast:** o respondente **já conhece o MAC do solicitante** (veio no request) ⇒ responde só a ele.
- **Efeito colateral útil:** quem **recebe** o request também **aprende** o par (IP, MAC) do solicitante (e o switch aprende a porta). Por isso **B não precisa fazer ARP de A** para responder.

## 7.3 ARP fora da sub-rede (o roteador)
Se o destino está em **outra sub-rede**, o host **não** faz ARP do destino:
1. Compara o IP de destino com a **máscara** ⇒ é externo.
2. Consulta a **tabela de roteamento** ⇒ descobre o **gateway padrão** (IP do roteador).
3. Faz **ARP do gateway** (se ainda não conhece o MAC).
4. Envia o quadro ao **MAC do roteador** (da interface na **sua** sub-rede), **mantendo o IP de destino final**.

## 7.4 IPv6: NDP
Sem broadcast: o **NDP** usa **ICMPv6 multicast (solicited-node)**; a **NIC descarta em hardware** os quadros dos grupos que não lhe interessam (a CPU nem acorda).

---

# 8. O quadro Ethernet

```
| Preâmbulo 8 B | MAC destino 6 B | MAC origem 6 B | Tipo 2 B | Dados 46–1500 B | CRC 4 B |
```
- **Preâmbulo:** `101010…` — "acorda" a interface e **sincroniza os relógios**.
- **MAC dst/src:** permitem à NIC **filtrar quadros não destinados a ela, em hardware** (poupa a CPU).
- **Tipo:** protocolo da camada superior (**IPv4, ARP**…) ⇒ multiplexação.
- **Dados:** o datagrama; **máximo = MTU 1500 B**; **mínimo 46 B** (menos que isso ⇒ **padding**).
- **CRC (FCS):** detecta erros de bit; se corrompido, o quadro é **descartado silenciosamente**.
- Ethernet é **sem conexão** e **não confirma** o recebimento.
- *(além dos slides)* tamanhos: **cabeçalho 14 B + dados + CRC 4 B**; quadro mínimo **64 B**, máximo **1518 B** (sem preâmbulo).

---

# 9. Hub × Switch × Roteador e o switch por dentro

## 9.1 Evolução
- **Hub (camada 1):** **repetidor**; copia o bit para **todas as portas**; **um só domínio de colisão** (half-duplex; sofre sob carga).
- **Switch (camada 2):** lê o **MAC de destino** e envia **só pela porta correta**; **microsegmentação** (cada porta é um domínio de colisão; **full-duplex**); transmissões cruzadas **simultâneas** (A→B e C→D ao mesmo tempo).

## 9.2 Switch: autoaprendizagem (self-learning) 🔥🔥
Tabela MAC `MAC → porta` (com **timer de validade**), construída **passivamente** (plug-and-play; transparente aos hosts).
1. **Aprender:** ao chegar um quadro, grava **MAC de origem → porta de entrada**.
2. **Encaminhar** (pelo **MAC de destino**):
   - **conhecido (hit):** envia **somente pela porta** da tabela (**filtragem**); se a porta é a **mesma de chegada**, **descarta**;
   - **desconhecido (miss)** ou **broadcast:** **inunda (flooding)**: todas as portas **exceto a de chegada**.

**Exemplo (switch de 4 portas; A na 1, B na 2, C na 3, D na 4; tabela inicial vazia):**

| # | Evento | O switch aprende | Encaminha para | Tabela depois |
|---|---|---|---|---|
| 1 | A → B (B desconhecido) | A = porta 1 | **inunda**: 2, 3, 4 | A:1 |
| 2 | B → A | B = porta 2 | A é conhecido ⇒ **só 1** | A:1, B:2 |
| 3 | C → B | C = porta 3 | B conhecido ⇒ **só 2** | A:1, B:2, C:3 |
| 4 | D → **broadcast** (ARP) | D = porta 4 | **inunda**: 1, 2, 3 | A:1, B:2, C:3, D:4 |
| 5 | A → D | (A já está) | D conhecido ⇒ **só 4** | igual |
**Do ARP:** A pergunta por B em broadcast (inunda); B responde em unicast (só a A). Com a tabela vazia, o 1º broadcast **sempre inunda**.

## 9.3 Switch × Roteador

| | **Switch (L2)** | **Roteador (L3)** |
|---|---|---|
| Decide por | **MAC** | **IP** |
| Tabela | **auto-aprendida** | por **algoritmos de roteamento** ou estática |
| Escopo | mesma **sub-rede** (LAN) | **redes diferentes** (WAN/Internet) |
| Broadcast | **repassa** | **bloqueia** (fronteira do domínio) |
| Comum | **store-and-forward** (recebe o quadro inteiro, verifica CRC, encaminha) | idem |
Switch: alta velocidade local (ASIC, latência ~0). Roteador: escalabilidade, controle de tráfego, segurança de fronteira.

---

# 10. Domínios de colisão e de broadcast

- **Domínio de colisão:** região onde duas transmissões simultâneas **colidem**. **Hub: um só.** **Switch: um por porta** (full-duplex ⇒ praticamente sem colisão).
- **Domínio de broadcast:** região alcançada por um quadro **FF:FF…**. **Hubs e switches repassam** o broadcast ⇒ uma **cascata de switches = 1 domínio**. **Roteadores e VLANs** **dividem**.
- **Problema:** domínios grandes ⇒ **broadcast storm** (ARP/DHCP irrelevantes interrompem a CPU de todos).
**Exemplo:** 2 switches de 4 portas (3 PCs + 1 *uplink* para o roteador cada). **Domínios de broadcast:** **2** (um por interface do roteador). **Domínios de colisão:** **8** (um por enlace, pois com switch cada enlace é ponto-a-ponto). Se os switches fossem **hubs:** **2** domínios de colisão.

---

# 11. VLAN, trunk, STP e VPN

## 11.1 VLAN (Virtual LAN)
- **Problema da LAN única:** broadcast (ARP/DHCP) inunda **todas as portas**; **todos se enxergam** (segurança fraca).
- **Solução:** a VLAN **fatia um switch físico em vários switches lógicos**, agrupando **portas por software** (ex.: portas 1–12 = VLAN 10 (TI); 13–24 = VLAN 20 (RH)). O tráfego de uma VLAN **não vaza** para outra; **flexibilidade**: mudar um host de VLAN = reconfigurar a porta, sem mover cabos.
- **Cada VLAN = domínio de broadcast = sub-rede IP própria.** **Comunicação inter-VLAN exige um roteador (camada 3)**: o quadro **sobe** ao roteador (L3) e **desce** reencapsulado para a outra VLAN (*inter-VLAN routing*, "roteador no pau").

## 11.2 Trunk e 802.1Q
- **Trunk:** **um único link físico** entre switches que transporta **todas as VLANs**.
- **802.1Q:** o switch de origem insere uma **tag de 4 bytes** (**VLAN ID de 12 bits** ⇒ até **4096 VLANs**) entre MAC origem e Type:
```
| MAC dst 6 | MAC src 6 | Tag 802.1Q 4 | Type 2 | Dados | CRC 4 |
```
O switch de destino **lê o ID, remove a tag** e entrega o quadro limpo. **Hosts não entendem tags** (operação transparente em hardware).

## 11.3 STP — evitando loops
- **Redundância** protege contra falhas, mas **ciclos na camada 2** causam **loops infinitos**, pois **quadros Ethernet não têm TTL**: um broadcast **circula para sempre** (**broadcast storm**) e a **tabela MAC oscila** (o mesmo MAC "aparece" em portas diferentes).
- **STP (IEEE 802.1D):** monta uma **árvore** a partir de um **switch raiz** e **bloqueia logicamente** os links redundantes, mantendo **um só caminho ativo** por destino. Se o link principal falha, o STP **desbloqueia** o reserva em poucos segundos.

## 11.4 VPN, TUN/TAP
- **VPN:** estende uma rede privada pela Internet; para os hosts é um **"link L2/L3 direto"**: dois hosts distantes agem como se estivessem na mesma LAN. **Encapsulamento IP-sobre-IP (modo túnel):** o pacote original (IP privado + dados) é **criptografado por inteiro**, recebe um cabeçalho de segurança (**ESP/AH**) e um **novo cabeçalho IP público** (entre os **gateways**). Os roteadores da Internet só veem o **IP externo**. **Pilares:** **autenticação, confidencialidade, integridade, antirrepetição** (IPsec, OpenVPN).
- **TUN × TAP:** **TUN** (camada 3) lida com **pacotes IP**; **TAP** (camada 2) lida com **quadros Ethernet** (permite *bridging*, VMs recebendo DHCP/ARP da rede real). Para a **eth0** capturar quadros de outros MACs usa-se o **modo promíscuo** + uma **bridge** em software (**br0**, um "switch virtual" com sua tabela).

---

# 12. MAC e IP em cada salto (a regra mais cobrada) 🔥🔥

**Regra:** **IPs nunca mudam** (sem NAT) · **MACs mudam a cada salto**.
**Algoritmo para escrever os endereços de um quadro:**
1. O destino está na **mesma sub-rede** do emissor? (compare os **prefixos**.)
   - **Sim:** quadro **direto**: MAC dst = **MAC do destino** (ARP do destino).
   - **Não:** quadro ao **gateway**: MAC dst = **MAC da interface do roteador na sub-rede do emissor** (ARP do gateway).
2. **MAC src** = a interface que **transmite aquele quadro**.
3. **IP src/dst** = hosts originais.
4. **No roteador:** sai por **outra interface**: **MAC src = MAC dessa interface de saída**; **MAC dst = MAC do próximo salto** (host destino ou próximo roteador).

**Exemplo (figura da Tarefa ARP):** B (111.111.111.112) → C (222.222.222.221), roteador R1.

| Quadro | MAC src | MAC dst | IP src | IP dst |
|---|---|---|---|---|
| B → R1 | MAC de B | **MAC da interface esquerda de R1** | 111.111.111.112 | 222.222.222.221 |
| R1 → C | **MAC da interface direita de R1** | MAC de C | 111.111.111.112 | 222.222.222.221 |
**Pegadinhas da prova de 2019:** (1) o quadro que **chega ao roteador** tem MAC dst **do roteador**, não do destino final; (2) o que **sai do roteador** tem MAC src da **interface de saída** (não da de entrada); (3) o **IP não muda**; (4) no mesmo segmento, **sem roteador**: MAC src/dst = os próprios hosts.

---

# 13. Exercícios resolvidos

**E1. (switch, tabela vazia).** A envia ARP request (broadcast) para B. O switch envia só a B? **R:** **Não**: **inunda** (todas as portas menos a de A) e aprende A.
**E2. (switch, depois).** B responde ao ARP (unicast). **R:** o switch **já conhece A**: encaminha **só pela porta de A** e **aprende B**.
**E3. (ARP).** B recebe um ARP request de A. Precisa fazer ARP de A para responder? **R:** **Não**: o MAC de A está **no request** (e B o grava na tabela).
**E4. (mesma LAN?).** Hosts 192.168.1.10/24 e 192.168.1.200/24: precisam de roteador? **R:** mesma rede (192.168.1.0/24) ⇒ **não**. Com **192.168.2.5** ⇒ **sim** (gateway).
**E5. (colisão).** Após a 3ª colisão, entre quais valores a estação sorteia K e qual o maior tempo de espera a 10 Mbps? **R:** K ∈ {0..7}; maior espera = 7 × 51,2 µs = **358,4 µs**.
**E6. (CSMA/CD × CA).** "Qual protocolo usa ACK obrigatório no enlace?" **R:** **CSMA/CA (Wi-Fi)**. "Qual detecta colisões?" **R:** **CSMA/CD (Ethernet)**.
**E7. (VLAN).** Dois hosts em VLANs diferentes no mesmo switch podem se comunicar sem roteador? **R:** **Não**; são sub-redes e domínios de broadcast diferentes: é preciso **roteamento inter-VLAN (L3)**.
**E8. (STP).** Por que loops na camada 2 são perigosos? **R:** **quadros Ethernet não têm TTL** ⇒ broadcast circula para sempre (**broadcast storm**) e a tabela MAC fica instável.
**E9. (MAC/IP).** Quadro A → E atravessando R1: o que muda ao sair de R1? **R:** **MAC origem** (passa a ser o da interface de saída de R1) e **MAC destino** (passa a ser o de E). **IPs não mudam.** O **TTL** diminui 1 e o **checksum IP** é recalculado.
**E10. (hub × switch).** Em uma LAN com hub, A→B e C→D ao mesmo tempo? **R:** **colidem** (um domínio de colisão). Com switch, **ocorrem simultaneamente**.
