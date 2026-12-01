# Gabarito — ip.pdf (sub-redes)

> **Documento:** `Exercícios/ip.pdf`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

### 1. Empresa com redes em 4 cidades, 3 andares por cidade, 8 redes por andar. Como dividir **200.154.128.0/20** e quantas máquinas por rede?
**Raciocínio:**
- Nº de redes = 4 × 3 × 8 = **96**.
- Preciso de **2ˢ ≥ 96** sub-redes ⇒ s = **7** (2⁷ = 128). O bloco /20 tem 12 bits de host ⇒ empresto 7 ⇒ **/27** (20 + 7).
- Cada /27 tem 2⁵ = 32 endereços ⇒ **30 máquinas por rede** (32 − 2).
**Divisão hierárquica** (7 bits = 2 [cidade] + 2 [andar] + 3 [rede]):

| Nível | Máscara | Blocos |
|---|---|---|
| **Cidade** (4) | /22 (1024 end.) | 200.154.128.0/22 · 200.154.132.0/22 · 200.154.136.0/22 · 200.154.140.0/22 |
| **Andar** (3 de 4 usados) | /24 (256 end.) | p.ex. na cidade 1: 200.154.128.0/24 · 200.154.129.0/24 · 200.154.130.0/24 (o .131.0/24 fica livre) |
| **Rede** (8) | /27 (32 end.) | p.ex. no 1º andar: 200.154.128.0/27, .32/27, .64/27, .96/27, .128/27, .160/27, .192/27, .224/27 |
**Resposta:** máscara **/27 (255.255.255.224)**; **30 máquinas** por rede; usa-se 96 dos 128 blocos possíveis (sobram 32 para crescimento).
**Erro comum:** esquecer o −2 (rede e broadcast) ou escolher uma máscara mais longa do que o necessário (ex.: /28 também dá redes de sobra, mas só **14 hosts** por rede). O correto é pegar **o menor número de bits** que cobre as 96 redes (7) e, assim, **maximizar os hosts** (30).

### 2. Usando **200.10.128.0/25**, configure os IPs da rede da figura (44 computadores, 23 computadores, roteadores 1–4 e saída para a Internet 200.19.74.109)
**Figura (interpretação):** uma LAN com **44 PCs** ligada ao roteador 1; uma LAN com **23 PCs** ligada ao roteador 2/3; os roteadores 1→2→3→4 em cadeia com enlaces ponto-a-ponto (marcados 10.0.0.1/24 e 10.0.0.2/24); o roteador 4 sai para a Internet pelo IP **200.19.74.109** (dado pelo provedor).
**Raciocínio (VLSM, do maior para o menor):**
- O bloco **/25** tem **128 endereços** (200.10.128.0 – 200.10.128.127).
- **LAN de 44 PCs** (+1 interface do roteador = 45 endereços de host) ⇒ 2⁶ − 2 = 62 ≥ 45 ⇒ **/26 (64 endereços)**.
- **LAN de 23 PCs** (+ roteador = 24) ⇒ 2⁵ − 2 = 30 ≥ 24 ⇒ **/27 (32 endereços)**.
- Sobram 128 − 64 − 32 = **32 endereços** para os enlaces entre roteadores.
**Proposta de alocação (sem sobreposição):**

| Rede | Bloco | Faixa de hosts | Uso |
|---|---|---|---|
| LAN de 44 PCs | **200.10.128.0/26** | .1 – .62 (broadcast .63) | PCs: .2–.45 · gateway (roteador 1): **200.10.128.1** |
| LAN de 23 PCs | **200.10.128.64/27** | .65 – .94 (broadcast .95) | PCs: .66–.88 · gateway: **200.10.128.65** |
| Enlace R1–R2 | **200.10.128.96/30** | .97 – .98 | R1 = .97, R2 = .98 |
| Enlace R2–R3 | **200.10.128.100/30** | .101 – .102 | R2 = .101, R3 = .102 |
| Enlace R3–R4 | **200.10.128.104/30** | .105 – .106 | R3 = .105, R4 = .106 |
| R4 → Internet | — | — | **200.19.74.109** (do provedor) |
**Observação:** se o enunciado quiser **manter** os enlaces como na figura (10.0.0.1/24 e 10.0.0.2/24, **privados**), só as duas LANs precisam sair do /25 (**/26 e /27**). O essencial: **LAN grande /26, LAN menor /27, blocos sem sobreposição, gateway = interface do roteador na própria LAN**.
**Estude:** IP do Zero §5 (VLSM).

---

# Ver também (outros gabaritos desta pasta)

- [Lista de exercícios: revisão IP](Gabarito%20-%20Lista%20de%20exercícios_%20revisão%20IP.md)
- [Tarefa de revisão (CSMA/CD; hub × switch × roteador)](Gabarito%20-%20Tarefa%20de%20revisão.md)
- [Tarefa: ARP](Gabarito%20-%20Tarefa_%20ARP.md)
- [Tarefa: cálculo de melhor caminho (Dijkstra)](Gabarito%20-%20Tarefa_%20cálculo%20de%20melhor%20caminho.md)
- [2ª avaliação (CSR30) de 04/07/2019 — enunciado (prova2a-exemplo)](Gabarito%20-%20prova2a-exemplo.md)
- [prova2-2015 (1º sem. — conteúdo da P1)](Gabarito%20-%20prova2-2015.md)
- [prova2-2o2015 (2º sem. — conteúdo da P1)](Gabarito%20-%20prova2-2o2015%20(1).md)
