# Gabarito — Tarefa: ARP

> **Documento:** `Exercícios/Tarefa_ ARP.pdf`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

**Convenção de nomes (figura da Q3):** A = 111.111.111.111 (MAC 74-29-9C-E8-FF-55) · B = 111.111.111.112 (CC-49-DE-D0-AB-7D) · R1 **esq.** = 111.111.111.110 (E6-E9-00-17-BB-4B) · R1 **dir.** = 222.222.222.220 (1A-23-F9-CD-06-9B) · C = 222.222.222.221 (88-B2-2F-54-1A-0F) · D = 222.222.222.222 (49-BD-D2-C7-56-2A). C1 = comutador entre A, B e R1; C2 = comutador entre C, D e R1. Duas sub-redes: **111.111.111.0/24** e **222.222.222.0/24**.

### 1. PING de PC0 para PC3 com **tabelas ARP vazias** (Switch0 — Router0 — Switch1)
**Topologia:** PC0, PC1 e Server0 ligados ao **Switch0**, que se liga ao **Router0 (interface esquerda)**; o **Router0 (interface direita)** liga ao **Switch1**, que se liga ao **PC3**. Há **duas sub-redes** (esquerda e direita). PC0 e PC3 estão em sub-redes diferentes.
**Sequência de pacotes (8 passos, 2 trocas ARP):**

| # | Quadro / pacote | Eth. origem → destino | IP origem → destino |
|---|---|---|---|
| 1 | **ARP Request** (broadcast) "quem tem o IP do gateway (Router0-esq)?" | MAC PC0 → **FF:FF:FF:FF:FF:FF** | (ARP não tem cabeçalho IP) |
| 2 | **ARP Reply** (unicast) "o IP do gateway está no MAC do Router0-esq" | MAC R0-esq → MAC PC0 | — |
| 3 | **ICMP Echo Request** (ping) | MAC PC0 → **MAC R0-esq** | PC0 → **PC3** |
| 4 | **ARP Request** na sub-rede direita "quem tem o IP do PC3?" | MAC R0-dir → **FF:…** | — |
| 5 | **ARP Reply** | MAC PC3 → MAC R0-dir | — |
| 6 | **Echo Request** encaminhado (TTL−1, checksum recalculado) | MAC R0-dir → **MAC PC3** | PC0 → PC3 |
| 7 | **Echo Reply** | MAC PC3 → MAC R0-dir | **PC3 → PC0** |
| 8 | **Echo Reply** encaminhado | MAC R0-esq → **MAC PC0** | PC3 → PC0 |
**Observações:**
- **PC0 não faz ARP de PC3** (sub-rede diferente): faz ARP do **gateway**.
- No passo 1, o **Switch0 inunda** o broadcast e **aprende** PC0; o **Router0 também aprende** o MAC de PC0 ao receber o request (por isso não precisa de novo ARP no passo 8). No passo 4, o **PC3 aprende** o MAC do roteador (por isso não precisa de ARP no passo 7).
- Os **IPs não mudam** ao longo dos passos 3, 6, 7, 8; os **MACs mudam a cada salto**.
- (Em simuladores, o 1º ping costuma "perder" um pacote por causa do ARP; os demais passam.)

### 2. Por que o ARP request é enviado em quadro **broadcast** e o reply em quadro **unicast**?
- **Request em broadcast:** quem pergunta **não conhece o MAC** do host com aquele IP (é exatamente o que procura). Logo, não pode endereçar o quadro a ninguém em particular: usa **FF:FF:FF:FF:FF:FF** para **todos** na LAN receberem, e só o dono do IP responde.
- **Reply em unicast:** o respondente **já conhece o MAC de quem perguntou** (vem no campo de origem do request, e ele grava na sua tabela). Basta endereçar o quadro **a esse MAC**; não há razão para incomodar os demais nós.

### 3. Figura A, B, C, D, R1, C1, C2
**a) A → B:** **Não**, A **não** pede ajuda a R1: B está na **mesma sub-rede** (111.111.111.x). A (que pode precisar de ARP para obter o MAC de B) envia diretamente.
Quadro Ethernet: **IP origem 111.111.111.111**, **IP destino 111.111.111.112**, **MAC origem 74-29-9C-E8-FF-55**, **MAC destino CC-49-DE-D0-AB-7D**.

**b) B → C (cache ARP de B sem o MAC de C):** **Não**: B **não** prepara um ARP para o MAC de **C**, porque C está em **outra sub-rede** (222.222.222.x). B envia ao **gateway** (R1) e, se não souber o MAC de R1, faz **ARP do IP de R1 (111.111.111.110)**, não de C.
Quadro entregue à interface esquerda de R1: **IP origem 111.111.111.112**, **IP destino 222.222.222.221**, **MAC origem CC-49-DE-D0-AB-7D (B)**, **MAC destino E6-E9-00-17-BB-4B (interface esquerda de R1)**.

**c) A → B com ARP vazio em A e em B; C1 só tem entradas para B e R1:**
- **C1** recebe o ARP request (broadcast FF:FF…) e **aprende A** (MAC de A → porta de A). Como é broadcast, **inunda**: envia por **todas as portas menos a de A** (ou seja, para **B** e para **R1**).
- **R1 recebe** o request (está na LAN), **mas não o encaminha** para a outra sub-rede: **roteadores não repassam broadcast** (e o ARP é de camada 2, sem IP).
- **B responde** ao request **sem fazer nova consulta ARP para A**: o MAC de A **já veio no request** (campos de origem), e B o grava na sua tabela; o reply é **unicast** para A.
- Quando **C1 recebe o reply de B** (MAC destino = A), consulta a tabela: A já foi aprendido ⇒ encaminha **somente pela porta de A** (e **atualiza/mantém** a entrada de B).

---

# Ver também (outros gabaritos desta pasta)

- [Lista de exercícios: revisão IP](Gabarito%20-%20Lista%20de%20exercícios_%20revisão%20IP.md)
- [ip.pdf (sub-redes)](Gabarito%20-%20ip.md)
- [Tarefa de revisão (CSMA/CD; hub × switch × roteador)](Gabarito%20-%20Tarefa%20de%20revisão.md)
- [Tarefa: cálculo de melhor caminho (Dijkstra)](Gabarito%20-%20Tarefa_%20cálculo%20de%20melhor%20caminho.md)
- [2ª avaliação (CSR30) de 04/07/2019 — enunciado (prova2a-exemplo)](Gabarito%20-%20prova2a-exemplo.md)
- [prova2-2015 (1º sem. — conteúdo da P1)](Gabarito%20-%20prova2-2015.md)
- [prova2-2o2015 (2º sem. — conteúdo da P1)](Gabarito%20-%20prova2-2o2015%20(1).md)
