# Gabarito — Tarefa de revisão (CSMA/CD; hub × switch × roteador)

> **Documento:** `Exercícios/Tarefa de revisão.pdf`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

### 1. Funcionamento do **CSMA/CD** (Ethernet)
**Resposta:** ver **A2** (carrier sense → transmitir ouvindo → detectar colisão → abortar + jam 48 bits → backoff exponencial binário K ∈ {0..2ⁿ−1} × 512 tempos de bit → tentar de novo).

### 2. Diferenças entre **Hub, Comutador (switch) e Roteador**
**Resposta:** ver **A9** (camadas 1/2/3; repetidor × MAC × IP; domínios de colisão e de broadcast; self-learning × algoritmos de roteamento; escopo LAN × redes diferentes).

---

# Anexo — respostas-modelo citadas acima

## A2. CSMA/CD e backoff *(Resumo §8.2)* 🔥🔥
**Pergunta:** "como é feito o compartilhamento do meio em uma rede Ethernet?" / "qual o mecanismo em caso de colisão?"
**Resposta completa:**
- Em um meio **compartilhado (broadcast)**, se dois nós transmitem ao mesmo tempo ocorre **colisão** (os sinais se somam e os dados são destruídos). O método de acesso da Ethernet é o **CSMA/CD** (*Carrier Sense Multiple Access with Collision Detection*) — **CSMA/CA** nas redes sem fio.
- **Funcionamento:**
  1. **Carrier sense:** o adaptador **ouve** o canal; se **livre**, transmite o quadro; se **ocupado**, espera.
  2. **Collision detection:** **continua ouvindo enquanto transmite**; se a energia no cabo for maior que a do seu sinal, **houve colisão**.
  3. **Aborta** a transmissão e envia um **jam signal de 48 bits** para que todos percebam a colisão.
  4. **Backoff exponencial binário:** após a **n-ésima colisão** consecutiva do mesmo quadro, escolhe **K aleatório em {0, 1, 2, …, 2ⁿ−1}** e espera **K × 512 tempos de bit** antes de tentar de novo.
     - 1ª colisão: K ∈ {0,1} · 2ª: K ∈ {0,1,2,3} · … · 10ª (e seguintes): K ∈ {0,…,1023}.
- **Objetivo do backoff:** **adaptar as retransmissões à carga estimada**: carga leve ⇒ janela pequena ⇒ pouca espera; carga pesada (muitas colisões) ⇒ janela cresce ⇒ **espera aleatória maior** ⇒ menos chance de novo choque.
- **Eficiência:** `E = 1/(1 + 5·d_prop/d_trans)` ≈ 1 em redes curtas.
**Erros comuns:** dizer que o CD "evita" colisões (ele **detecta e reage**; quem tenta evitar é o CA); esquecer o **jam**; esquecer que o intervalo **dobra** a cada colisão (2ⁿ).
**Exemplo numérico:** 3ª colisão ⇒ K ∈ {0..7}; se K = 5 em Ethernet 10 Mbps (512 tempos de bit = 51,2 µs) ⇒ espera 5 × 51,2 = **256 µs**.

## A9. Hub × Switch × Roteador *(Resumo §9.4)* 🔥🔥

| | Hub | Switch | Roteador |
|---|---|---|---|
| Camada | 1 | 2 | 3 |
| Encaminha por | repete o sinal (todas as portas) | **MAC destino** | **IP destino** |
| Colisões | **um domínio de colisão** | **uma por porta** | uma por interface |
| Broadcast | repassa | **repassa** (um domínio) | **bloqueia** (separa domínios) |
| Tabela | nenhuma | **MAC** (auto-aprendizagem) | **roteamento** (algoritmos/estático) |
| Uso | LAN antiga (half-duplex) | **mesma sub-rede** | **redes diferentes** |


---

# Ver também (outros gabaritos desta pasta)

- [Lista de exercícios: revisão IP](Gabarito%20-%20Lista%20de%20exercícios_%20revisão%20IP.md)
- [ip.pdf (sub-redes)](Gabarito%20-%20ip.md)
- [Tarefa: ARP](Gabarito%20-%20Tarefa_%20ARP.md)
- [Tarefa: cálculo de melhor caminho (Dijkstra)](Gabarito%20-%20Tarefa_%20cálculo%20de%20melhor%20caminho.md)
- [2ª avaliação (CSR30) de 04/07/2019 — enunciado (prova2a-exemplo)](Gabarito%20-%20prova2a-exemplo.md)
- [prova2-2015 (1º sem. — conteúdo da P1)](Gabarito%20-%20prova2-2015.md)
- [prova2-2o2015 (2º sem. — conteúdo da P1)](Gabarito%20-%20prova2-2o2015%20(1).md)
