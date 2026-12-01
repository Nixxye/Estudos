# Gabarito — Lista de exercícios: revisão IP

> **Documento:** `Exercícios/Lista de exercícios_ revisão IP.pdf`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

### 1. Explique como funciona o IPv4
**O que testa:** visão geral de endereçamento + datagrama + encaminhamento.
**Resposta completa:**
- É o protocolo da **camada de rede** da Internet: serviço de **datagramas "melhor esforço"** (não confiável; a confiabilidade é do TCP).
- **Endereços de 32 bits** (4 octetos em decimal pontuado) que identificam **interfaces**; divididos em **prefixo (rede)** e **sufixo (host)**; a **máscara/CIDR** (`a.b.c.d/x`) define a divisão. Hierarquia → agregação de rotas.
- **Datagrama:** cabeçalho de **20 B** (versão, IHL, ToS, **comprimento**, **ID/flags/offset** para fragmentação, **TTL**, **protocolo**, **checksum**, **IP origem**, **IP destino**) + dados.
- **Encaminhamento:** cada roteador lê o **IP destino**, faz **longest prefix match** na tabela e envia pela interface de saída; **TTL** é decrementado (evita loops) e o checksum recalculado; em **sub-rede igual** a entrega é direta (L2), em sub-rede diferente passa pelo **gateway**.
- **Fragmentação:** se o datagrama excede a **MTU** (Ethernet 1500 B), é fragmentado nos roteadores e **remontado só no destino**.
- Serviços de apoio: **DHCP** (obtém o IP), **NAT** (esgotamento do IPv4; IPs privados), **ICMP** (erros/diagnóstico).
**Estude:** Resumo §2–§5.

### 2. O que é uma máscara de sub-rede? Como é representada? Exemplos
**Resposta:** é um padrão de **32 bits** com **1s nos bits do prefixo de rede** e **0s nos bits de host**. Aplicada ao IP por **AND bit a bit** dá o **endereço da rede** (e permite saber se um destino é local ou remoto).
- **Representações:** **decimal pontuada** (`255.255.255.0`) ou **notação CIDR** (`/24` = nº de bits 1).
- **Exemplos:** `255.0.0.0` = **/8** · `255.255.0.0` = **/16** · `255.255.255.0` = **/24** · `255.255.254.0` = **/23** · `255.255.255.192` = **/26** · `255.255.192.0` = **/18**.
- **Exemplo de uso:** 200.23.16.14 AND 255.255.254.0 = **200.23.16.0**.
**Estude:** Resumo §3; IP do Zero §2.

### 3. Sub-rede 214.97.254.0/23: faixa total de endereços
**Raciocínio:** /23 ⇒ máscara **255.255.254.0**. O corte cai no **3º octeto** (254 = `1111 1110`): o último bit desse octeto + os 8 do 4º octeto são de host (9 bits) ⇒ 2⁹ = **512 endereços**; tamanho do bloco no 3º octeto = 256 − 254 = **2** ⇒ o bloco vai de .254 a .255.
**Resposta:** **214.97.254.0 a 214.97.255.255**.
- Endereço de rede: **214.97.254.0**
- 1º host: **214.97.254.1** · último host: **214.97.255.254**
- Broadcast: **214.97.255.255** · hosts úteis: **510**.

### 4. Endereço IP — V/F (justifique as falsas)

| Afirmação | Gab. | Justificativa |
|---|---|---|
| O IP **192.168.0.1** deve ser registrado para ser utilizado | **F** | É **endereço privado** (192.168.0.0/16): pode ser usado livremente em redes locais **sem registro**; só não é roteável na Internet (precisa de NAT). |
| O IP **234.20.10.10** deve ser registrado para ser utilizado | **V** (⚠️ ver nota) | **Não é privado**: é um endereço **público**, que precisa ser **alocado/registrado** (RIR/ISP) para ser usado na Internet. ⚠️ Nota técnica: 224.0.0.0–239.255.255.255 é a faixa **multicast (classe D)**, não de hosts; a intenção da questão é contrastar **público (registrado)** × **privado (livre)**. |
| As máscaras servem para indicar qual é o endereço de rede de um endereço IP | **V** | IP AND máscara = endereço da rede; separa prefixo e host. |
| A máscara 255.0.0.0 pode ser representada como /8 | **V** | 8 bits 1. |
| A máscara 255.255.192.0 pode ser representada como /18 | **V** | 8 + 8 + 2 bits (192 = 1100 0000) = 18. |

### 5. Exercício NAT (roteador com WAN 24.34.112.235; rede doméstica 192.168.1.0/24)
**Figura:** 3 hosts na LAN (no original 10.0.0.1/.2/.3) e interface LAN do roteador (10.0.0.4).
**a) Endereços das interfaces da rede local (192.168.1.0/24):** qualquer conjunto distinto dentro da faixa 192.168.1.1–192.168.1.254, evitando .0 (rede) e .255 (broadcast). Por analogia com a figura:
- **Hosts:** 192.168.1.1, 192.168.1.2, 192.168.1.3 (máscara 255.255.255.0)
- **Interface LAN do roteador (gateway):** **192.168.1.4**
- **Interface WAN do roteador:** **24.34.112.235** (dada pelo ISP)
**b) Seis entradas da tabela NAT** (cada host com 2 conexões TCP para **128.119.40.86:80**; as portas de origem dos hosts são escolhidas por eles, p.ex. 3345 e 3346; o NAT atribui portas **externas únicas**):

| Lado WAN (IP público, porta) | Lado LAN (IP privado, porta) |
|---|---|
| 24.34.112.235, **5001** | 192.168.1.1, 3345 |
| 24.34.112.235, **5002** | 192.168.1.1, 3346 |
| 24.34.112.235, **5003** | 192.168.1.2, 3345 |
| 24.34.112.235, **5004** | 192.168.1.2, 3346 |
| 24.34.112.235, **5005** | 192.168.1.3, 3345 |
| 24.34.112.235, **5006** | 192.168.1.3, 3346 |
O destino (128.119.40.86, 80) é o mesmo para todas; **a porta externa é que identifica cada conexão**. (As portas 5001–5006 são exemplos; o que importa é serem **distintas**.)
**Estude:** Resumo §5; IP do Zero §7.

---

# Ver também (outros gabaritos desta pasta)

- [ip.pdf (sub-redes)](Gabarito%20-%20ip.md)
- [Tarefa de revisão (CSMA/CD; hub × switch × roteador)](Gabarito%20-%20Tarefa%20de%20revisão.md)
- [Tarefa: ARP](Gabarito%20-%20Tarefa_%20ARP.md)
- [Tarefa: cálculo de melhor caminho (Dijkstra)](Gabarito%20-%20Tarefa_%20cálculo%20de%20melhor%20caminho.md)
- [2ª avaliação (CSR30) de 04/07/2019 — enunciado (prova2a-exemplo)](Gabarito%20-%20prova2a-exemplo.md)
- [prova2-2015 (1º sem. — conteúdo da P1)](Gabarito%20-%20prova2-2015.md)
- [prova2-2o2015 (2º sem. — conteúdo da P1)](Gabarito%20-%20prova2-2o2015%20(1).md)
