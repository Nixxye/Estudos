# Treino P2 — V/F e problemas com gabarito

> Faça **primeiro sem consultar** e só depois confira. Cada item indica o tema e onde estudar. As provas recentes da P1 foram em estilo **V/F e múltipla escolha**; por isso há muito V/F aqui. Complementa [Gabarito_P2_Redes.md](Gabarito_P2_Redes.md) e [Temas_Importantes_Referencias_P2.md](Temas_Importantes_Referencias_P2.md).

---

# PARTE 1 — Verdadeiro ou Falso (55 itens)

## 1A. IP, sub-redes, NAT, DHCP, IPv6 (itens 1–20)

| # | Afirmação | Gab. | Por quê |
|---|---|---|---|
| 1 | Todas as interfaces de um roteador pertencem à mesma sub-rede. | **F** | Cada interface de roteador pertence a uma sub-rede **diferente**. |
| 2 | O IP 192.168.1.1 precisa ser registrado para ser usado. | **F** | É **privado**; uso livre em redes locais (mas não roteável na Internet). |
| 3 | O DHCP funciona sobre UDP (portas 68 e 67). | **V** | Cliente 68 → servidor 67. |
| 4 | No DHCP Discover o IP de origem é 0.0.0.0. | **V** | O cliente ainda não tem IP. |
| 5 | O DHCP entrega ao host somente o endereço IP. | **F** | Também **máscara, gateway e DNS**. |
| 6 | O NAT altera apenas o IP, nunca a porta. | **F** | Altera **IP e porta**; a **porta** é a chave da tabela. |
| 7 | Com NAT, dois hosts internos podem usar a mesma porta de origem. | **V** | O NAT os diferencia por **portas externas distintas**. |
| 8 | O NAT é um firewall. | **F** | É só tradução (segurança "passiva"). |
| 9 | O IPv6 não tem checksum no cabeçalho. | **V** | Removido (camadas 2 e 4 já verificam). |
| 10 | Roteadores IPv6 fragmentam pacotes grandes. | **F** | Descartam e enviam ICMPv6 *Packet Too Big*; só o host fragmenta. |
| 11 | A máscara 255.255.255.224 equivale a /27. | **V** | 24 + 3 bits. |
| 12 | Uma rede /24 oferece 256 endereços para hosts. | **F** | 254 úteis (rede e broadcast reservados). |
| 13 | O endereço 172.32.0.1 é privado. | **F** | O privado é 172.16.0.0 – 172.31.255.255. |
| 14 | O TTL é decrementado a cada roteador. | **V** | Evita loops; o checksum IP é recalculado. |
| 15 | Os fragmentos IP são remontados pelos roteadores intermediários. | **F** | **Só no destino final.** |
| 16 | No LPM vence o prefixo mais curto. | **F** | Vence o **mais longo** (mais específico). |
| 17 | 0.0.0.0/0 representa a rota padrão. | **V** | Casa com tudo, com o menor comprimento. |
| 18 | Protocolo = 17 no cabeçalho IP indica UDP. | **V** | 6 = TCP, 1 = ICMP. |
| 19 | Sem a máscara, o host não consegue distinguir destino local de remoto. | **V** | Precisa do AND com a máscara. |
| 20 | 10.0.0.5/24 e 10.0.1.5/24 estão na mesma sub-rede. | **F** | Redes 10.0.0.0/24 e 10.0.1.0/24. |

## 1B. Roteamento (itens 21–35)

| # | Afirmação | Gab. | Por quê |
|---|---|---|---|
| 21 | O roteamento por estado de enlace usa Bellman-Ford. | **F** | Usa **Dijkstra**. |
| 22 | O OSPF é um protocolo de vetor de distâncias. | **F** | É **estado de enlace**. |
| 23 | O RIP usa contagem de saltos como métrica. | **V** | DV, hop count. |
| 24 | O BGP é um protocolo inter-AS. | **V** | "Cola da Internet". |
| 25 | O BGP escolhe sempre o caminho com menor AS-PATH. | **F** | **Local Preference** (política) vem antes. |
| 26 | O AS-PATH ajuda a evitar loops no BGP. | **V** | Se o próprio ASN já consta, descarta a rota. |
| 27 | No hot potato routing escolhe-se o gateway de saída de menor custo intra-AS. | **V** | "Livrar-se do pacote rapidamente". |
| 28 | No Dijkstra, D(v) pode aumentar durante a execução. | **F** | Só diminui. |
| 29 | A contagem ao infinito é um problema típico do vetor de distâncias. | **V** | Más notícias viajam devagar. |
| 30 | O OSPF usa áreas para reduzir o custo do cálculo. | **V** | Backbone (área 0) + ABRs. |
| 31 | O traceroute usa mensagens ICMP tipo 11. | **V** | TTL expirado revela cada salto. |
| 32 | O ICMP é um protocolo de transporte. | **F** | É de gerência/controle da camada de rede. |
| 33 | Em SDN o plano de controle é distribuído em cada roteador. | **F** | É **logicamente centralizado**. |
| 34 | O plano de dados opera em hardware, na escala de nanossegundos. | **V** | Encaminhamento local. |
| 35 | Custos de enlace baseados em carga podem causar oscilações de rota. | **V** | O tráfego "pula" de caminho. |

## 1C. Enlace, ARP, switch, VLAN (itens 36–55)

| # | Afirmação | Gab. | Por quê |
|---|---|---|---|
| 36 | O CSMA/CD é usado no Wi-Fi. | **F** | Wi-Fi usa **CSMA/CA**; CD é da Ethernet com fio. |
| 37 | No Wi-Fi o ACK de camada de enlace é obrigatório. | **V** | Sem ACK, assume colisão. |
| 38 | Após a 2ª colisão, o K do backoff é sorteado em {0,1,2,3}. | **V** | {0..2ⁿ−1}, n = 2. |
| 39 | A eficiência máxima do Slotted ALOHA é 1/e (≈ 37%). | **V** | |
| 40 | O ALOHA puro é mais eficiente que o Slotted ALOHA. | **F** | 1/(2e) ≈ 18% (metade). |
| 41 | Em um hub, cada porta é um domínio de colisão independente. | **F** | Hub = **um único** domínio. |
| 42 | A tabela de um switch é construída por algoritmos de roteamento. | **F** | **Autoaprendizagem** (MAC de origem → porta). |
| 43 | Um switch com tabela vazia encaminha um broadcast a todas as portas, exceto a de chegada. | **V** | Inundação. |
| 44 | Roteadores repassam quadros de broadcast entre suas interfaces. | **F** | São a fronteira do domínio de broadcast. |
| 45 | O ARP Reply é enviado em um quadro unicast. | **V** | O Request é que é broadcast. |
| 46 | As mensagens ARP possuem cabeçalho IP. | **F** | Vão direto no quadro Ethernet. |
| 47 | Quadros Ethernet possuem campo TTL. | **F** | Por isso loops na L2 são graves (STP). |
| 48 | O STP evita loops bloqueando logicamente links redundantes. | **V** | Árvore com raiz. |
| 49 | Hosts em VLANs diferentes se comunicam por meio de um roteador. | **V** | Roteamento inter-VLAN (L3). |
| 50 | A tag 802.1Q tem 4 bytes e um VLAN ID de 12 bits. | **V** | Até 4096 VLANs. |
| 51 | Ao atravessar um roteador (sem NAT), o IP de origem do datagrama muda. | **F** | **IPs nunca mudam.** |
| 52 | No quadro de A para um host E em outra sub-rede, o MAC de destino é o de E. | **F** | É o MAC da **interface do roteador** (gateway). |
| 53 | O endereço MAC e o endereço IPv4 têm o mesmo tamanho. | **F** | MAC 48 bits; IPv4 32 bits. |
| 54 | A tabela ARP guarda associações IP → MAC com um tempo de vida. | **V** | ≈ 20 min. |
| 55 | O RTS/CTS ajuda a resolver o problema do terminal escondido. | **V** | O CTS silencia a vizinhança (NAV). |

---

# PARTE 2 — Problemas (20) com resolução

**P1. Faixa de 192.168.5.77/26.**
**R:** máscara 255.255.255.192; bloco 64; 77 ∈ [64, 127] ⇒ rede **192.168.5.64**; broadcast **192.168.5.127**; hosts **.65 – .126** (62).

**P2. Faixa de 10.20.30.40/20.**
**R:** /20 ⇒ máscara 255.255.240.0; bloco 16 no 3º octeto; 30 ∈ [16, 31] ⇒ rede **10.20.16.0**; broadcast **10.20.31.255**; hosts **10.20.16.1 – 10.20.31.254** (4094).

**P3. Faixa de 150.10.200.9/17.**
**R:** /17 ⇒ máscara 255.255.128.0; bloco 128 no 3º octeto; 200 ∈ [128, 255] ⇒ rede **150.10.128.0**; broadcast **150.10.255.255**; hosts 32 766.

**P4. Dividir 172.16.0.0/16 em 10 sub-redes iguais.**
**R:** 2⁴ = 16 ≥ 10 ⇒ 4 bits ⇒ **/20** (4094 hosts). Primeiras: 172.16.0.0/20, 172.16.16.0/20, 172.16.32.0/20, 172.16.48.0/20, …, 172.16.144.0/20 (10ª).

**P5. VLSM: 192.168.10.0/24 para 120, 60, 28 e 10 hosts.**
**R:** 120 ⇒ /25 (126) · 60 ⇒ /26 (62) · 28 ⇒ /27 (30) · 10 ⇒ /28 (14). Alocação: **192.168.10.0/25** (.0–.127) · **192.168.10.128/26** (.128–.191) · **192.168.10.192/27** (.192–.223) · **192.168.10.224/28** (.224–.239). Sobra .240–.255.

**P6. LPM.** Tabela: `0.0.0.0/0 → A`; `192.168.0.0/16 → B`; `192.168.1.0/24 → C`; `192.168.1.128/25 → D`. Destinos: (a) 192.168.1.200 (b) 192.168.1.50 (c) 192.168.7.7 (d) 8.8.8.8.
**R:** (a) casa /25 (.128–.255), /24, /16, /0 ⇒ **D** (/25). (b) casa /24, /16, /0 ⇒ **C**. (c) casa /16, /0 ⇒ **B**. (d) só /0 ⇒ **A**.

**P7. Fragmentação.** Datagrama de 2020 B (20 B de cabeçalho + 2000 B de dados), MTU 820.
**R:** máx. dados por fragmento = 800 (múltiplo de 8 ✓) ⇒ 800, 800, **400**. **Tamanhos:** 820, 820, 420. **Offsets:** 0, **100**, **200** (800/8, 1600/8). **MF:** 1, 1, 0.

**P8. Tabela NAT.** IP público 200.1.1.1. (i) 192.168.0.10:4000 → 93.184.216.34:80 · (ii) 192.168.0.11:4000 → 93.184.216.34:80 · (iii) 192.168.0.10:4001 → 93.184.216.34:443.
**R:** `200.1.1.1,6001 ↔ 192.168.0.10,4000` · `200.1.1.1,6002 ↔ 192.168.0.11,4000` · `200.1.1.1,6003 ↔ 192.168.0.10,4001`. (As portas externas são distintas — as duas conexões com porta de origem 4000 não conflitam.)

**P9. Dijkstra** de **s**: s–a 4, s–b 1, a–b 2, a–c 5, b–c 8, b–d 10, c–d 2.

| Passo | N′ | D(a),p | D(b),p | D(c),p | D(d),p |
|---|---|---|---|---|---|
| 0 | s | 4, s | **1, s** | ∞ | ∞ |
| 1 | sb | **3, b** | — | 9, b | 11, b |
| 2 | sba | — | — | **8, a** | 11, b |
| 3 | sbac | — | — | — | **10, c** |
| 4 | sbacd | | | | |
**R:** b **1** (s,b) · a **3** (s,b,a) · c **8** (s,b,a,c) · d **10** (s,b,a,c,d). Próximo salto de s: **b** para todos.

**P10. Backoff.** Na 4ª colisão, entre quais valores sorteia K e qual o maior tempo de espera a 10 Mbps?
**R:** K ∈ {0..15}; máx. = 15 × 51,2 µs = **768 µs**.

**P11. Eficiência do CSMA/CD** com d_prop = 10 µs e d_trans = 1 ms.
**R:** E = 1/(1 + 5×0,01) = 1/1,05 ≈ **0,952 (95,2%)**.

**P12. Switch.** Switch de 3 portas (A na 1, B na 2, C na 3), tabela vazia. Eventos: (1) A→B; (2) C→A; (3) B→C; (4) A→C. Descreva o switch.

| # | Evento | Aprende | Encaminha | Tabela |
|---|---|---|---|---|
| 1 | A→B | A:1 | B desconhecido ⇒ **inunda** (2, 3) | A:1 |
| 2 | C→A | C:3 | A conhecido ⇒ **só 1** | A:1, C:3 |
| 3 | B→C | B:2 | C conhecido ⇒ **só 3** | A:1, B:2, C:3 |
| 4 | A→C | (A já está) | C conhecido ⇒ **só 3** | igual |

**P13. Endereços no quadro (figura da Tarefa ARP).** A (111.111.111.111) → D (222.222.222.222) via R1.
**R:**

| Trecho | MAC src | MAC dst | IP src | IP dst |
|---|---|---|---|---|
| A → R1 | 74-29-9C-E8-FF-55 (A) | **E6-E9-00-17-BB-4B** (R1 esq.) | 111.111.111.111 | 222.222.222.222 |
| R1 → D | **1A-23-F9-CD-06-9B** (R1 dir.) | 49-BD-D2-C7-56-2A (D) | 111.111.111.111 | 222.222.222.222 |

**P14. Domínios.** Um roteador R tem 3 interfaces; cada uma liga a um switch com 4 hosts (4 portas de host + 1 de uplink, em cada switch). Quantos domínios de **broadcast** e de **colisão**?
**R:** **Broadcast: 3** (um por interface do roteador). **Colisão:** com switches, **cada enlace é um domínio**: 3 uplinks + 12 hosts = **15**.

**P15. Slotted ALOHA.** N = 3 estações, p = 0,4. Probabilidade de **algum** sucesso num slot?
**R:** N·p·(1−p)^(N−1) = 3 × 0,4 × 0,6² = 3 × 0,4 × 0,36 = **0,432**.

**P16. EUI-64.** MAC 3C:5A:B4:12:34:56.
**R:** insere FFFE ⇒ `3C5A:B4FF:FE12:3456`; inverte o 7º bit do 1º byte (0x3C = 0011 1100 → 0011 1110 = 0x3E) ⇒ **`3E5A:B4FF:FE12:3456`**.

**P17. Compressão IPv6.** `2001:0DB8:0000:0042:0000:0000:0000:0001`.
**R:** a maior sequência de grupos zero é a de 3 grupos ⇒ **`2001:db8:0:42::1`**.

**P18. Buffer.** Enlace de 40 Gbps, RTT 250 ms. Buffer pela regra clássica? E com N = 10 000 fluxos?
**R:** RTT×C = 0,25 × 40 Gbps = **10 Gbit**; com N: 10 Gbit/√10 000 = 10 Gbit/100 = **100 Mbit**.

**P19. WFQ.** Enlace 200 Mbps; classes com pesos 5, 3 e 2 (todas com tráfego).
**R:** soma = 10 ⇒ **100 Mbps**, **60 Mbps** e **40 Mbps**.

**P20. PING com ARP vazio entre duas LANs ligadas por um roteador: quantos quadros no total?**
**R:** 2 trocas ARP (request + reply em cada LAN) = **4 quadros ARP**; **Echo Request em 2 saltos** e **Echo Reply em 2 saltos** = **4 quadros ICMP**; total **8** (como na Tarefa ARP, Q1).

---

# PARTE 3 — Perguntas curtas (respostas-modelo em 1–2 linhas)

1. **Por que o DHCP Discover é broadcast?** O cliente não tem IP nem conhece o servidor.
2. **Por que o ARP Request é broadcast e o Reply, unicast?** O solicitante não sabe o MAC do alvo; o respondente já sabe o do solicitante.
3. **Qual a regra de ouro dos endereços por salto?** IPs não mudam; MACs mudam a cada salto.
4. **O que o switch faz com um quadro cujo destino não está na tabela?** Inunda todas as portas, exceto a de chegada.
5. **Por que o Wi-Fi não usa CD?** A potência do próprio transmissor impede de ouvir a colisão e há terminal escondido; usa CA com ACK.
6. **Para que serve o backoff exponencial?** Adaptar as retransmissões à carga: quanto mais colisões, maior a janela de espera aleatória.
7. **Por que intra-AS e inter-AS têm protocolos diferentes?** Política, escala e desempenho.
8. **O que o BGP prioriza?** Local Preference (política), depois menor AS-PATH, depois hot potato.
9. **Por que o NAT viola o fim-a-fim?** Hosts atrás do NAT não são endereçáveis de fora; servidores/P2P exigem NAT traversal.
10. **O que é o plano de dados e o de controle?** Dados: encaminhamento local em hardware; controle: roteamento global (algoritmos/SDN).
