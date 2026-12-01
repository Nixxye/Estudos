# Roteamento do zero — plano de controle, Dijkstra, vetor de distâncias, OSPF, BGP e ICMP

> **Objetivo:** entender **o que é roteamento**, executar o **Dijkstra** em qualquer grafo (tabela passo a passo), explicar **LS × DV**, **AS (intra × inter)**, **OSPF** e **BGP**, e usar **ICMP/traceroute**.
> Fonte: slides **A9** (+ A7 s.4–8 e A8). Itens *(além dos slides)* servem para entender melhor.
> Complementos: [Resumo_P2_Redes.md §7](Resumo_P2_Redes.md) · [Gabarito_P2_Redes.md Parte F](Gabarito_P2_Redes.md) (tarefa Dijkstra).

## Índice
1. Encaminhar × rotear (e os dois planos)
2. A rede como grafo
3. **Dijkstra (estado de enlace)** — passo a passo
4. **Vetor de distâncias** (Bellman-Ford)
5. LS × DV (a comparação de prova)
6. Hierarquia: Sistemas Autônomos
7. OSPF e RIP (intra-AS)
8. BGP (inter-AS)
9. Como tudo se junta numa tabela de repasse
10. ICMP, ping e traceroute
11. SDN
12. Exercícios resolvidos

---

# 1. Encaminhar × rotear

| | **Encaminhamento (forwarding)** | **Roteamento (routing)** |
|---|---|---|
| Pergunta | "por qual **saída** deste roteador vai **este** pacote?" | "qual **caminho** completo origem → destino?" |
| Escopo | **local** (um roteador) | **global** (vários) |
| Plano | **de dados** (hardware, ns) | **de controle** (software, ms–s) |
| Resultado | usa a **tabela de repasse** (LPM) | **preenche** a tabela de repasse |
- **Tradicional (distribuído):** **algoritmos de roteamento em cada roteador** (OSPF, BGP) trocam mensagens, calculam e atualizam a **tabela local**. **Desvantagem:** sem visão central; **um erro pode se propagar** (robustez).
- **SDN (centralizado):** um **controlador remoto** com **visão global** calcula e **instala** as regras nos roteadores via **agentes de controle (CA)**. **Vantagem:** políticas complexas e balanceamento de carga mais fáceis.

---

# 2. A rede como grafo

`G = (N, E)`: **N** = roteadores (`u, v, w, x, y, z`); **E** = enlaces; cada aresta tem **custo** `c(x,y)` (∞ se não são vizinhos).
- **Métricas possíveis:** **inverso da banda** (privilegia links rápidos), **congestionamento** (dinâmico), **unitário** (nº de saltos).
- **Custo do caminho** = **soma** dos custos dos enlaces. **Caminho de menor custo** é o objetivo.
- A mesma abstração serve para P2P e redes sociais.
- **Um desafio "top-10":** redes dinâmicas (links caem), escala (bilhões de destinos) e políticas.

---

# 3. Dijkstra (estado de enlace) — passo a passo

## 3.1 Ideias
- **LS (Link State):** todos os roteadores **conhecem a topologia e os custos** (por *broadcast* do estado dos enlaces: LSAs). Cada um roda **Dijkstra** localmente.
- Dijkstra calcula o **caminho mínimo da origem `u` a TODOS os outros nós**, de forma **iterativa**: após **k** iterações conhecemos os caminhos mínimos para **k** destinos.
- Produz a **árvore de caminhos mínimos** (raiz = `u`) ⇒ **tabela de repasse** de `u` (primeiro salto de cada caminho).
- O roteador **não confia em "fofoca" dos vizinhos**: calcula tudo sozinho a partir do mapa.

## 3.2 Notação
- `D(v)` = **custo atual** do menor caminho conhecido de `u` até `v`.
- `p(v)` = **predecessor** de `v` nesse caminho.
- `N'` = conjunto de nós cujo caminho mínimo já é **definitivo**.
- `c(x,y)` = custo do enlace (∞ se não são vizinhos).

## 3.3 Algoritmo
```
1. Inicialização:
     N' = { u }
     para todo nó v:  se v é vizinho de u:  D(v) = c(u,v), p(v) = u    senão  D(v) = ∞
2. Repita:
     escolha w ∉ N' com D(w) MÍNIMO;  coloque w em N'
     para cada vizinho v de w que NÃO está em N':
         D(v) = min( D(v) , D(w) + c(w,v) )        ← "relaxamento"; se melhorou, p(v) = w
   até que N' contenha todos os nós
```
**Regra de ouro:** `D(v)` **nunca aumenta**; só diminui quando se descobre um atalho. **Complexidade O(n²)** (com *heap*: O(E + n log n)).

## 3.4 Como montar a tabela (método)
Colunas: **Passo | N′ | D(v),p(v) | D(w),p(w) | … ** (uma coluna por destino). **Linha 0:** inicialização. **Em cada linha:** (1) escolha o nó de **menor D fora de N′**; (2) adicione-o a N′; (3) **relaxe** os vizinhos desse nó; (4) copie os demais valores sem mudar. **Convenção dos slides:** o valor do nó escolhido aparece em **vermelho/negrito** na linha em que ele é o mínimo, e ele **entra em N′ na linha seguinte**.

## 3.5 Exemplo 1 — o dos slides (u → z = 4)
**Grafo:** u–v **2** · u–x **1** · u–w **5** · v–x **2** · v–w **3** · x–w **3** · x–y **1** · w–y **1** · w–z **5** · y–z **2**.

| Passo | N′ | D(v),p | D(x),p | D(w),p | D(y),p | D(z),p |
|---|---|---|---|---|---|---|
| 0 | u | 2, u | **1, u** | 5, u | ∞ | ∞ |
| 1 | ux | 2, u | — | 4, x | **2, x** | ∞ |
| 2 | uxy | 2, u | — | 3, y | — | 4, y |
| 3 | uxyv | — | — | **3, y** | — | 4, y |
| 4 | uxyvw | — | — | — | — | **4, y** |
| 5 | uxyvwz | | | | | |
**Atualizações:** passo 1 (escolhe x=1): w = min(5, 1+3=4) = **4**, y = 1+1 = **2**. Passo 2 (escolhe y=2): w = min(4, 2+1=3) = **3**, z = 2+2 = **4**. Passo 3 (escolhe v=2 — empata com y; v não melhora ninguém: w = min(3, 2+3=5)). Passo 4 (w=3): z = min(4, 3+5=8) = 4.
**Resultado:** v **2** (u,v) · x **1** (u,x) · y **2** (u,x,y) · w **3** (u,x,y,w) · z **4** (u,x,y,z). **Caminho até z: u→x→y→z, custo 1+1+2 = 4** (o enlace direto w–z de custo 5 não compensa).

## 3.6 Exemplo 2 — a tarefa da P2 (u → todos)
**Grafo:** u–v **1** · u–w **5** · u–x **9** · v–w **2** · v–x **4** · w–x **6** · w–y **7** · w–z **5** · x–y **3** · y–z **1**.

| Passo | N′ | D(v),p | D(w),p | D(x),p | D(y),p | D(z),p |
|---|---|---|---|---|---|---|
| 0 | u | **1, u** | 5, u | 9, u | ∞ | ∞ |
| 1 | uv | — | **3, v** | 5, v | ∞ | ∞ |
| 2 | uvw | — | — | **5, v** | 10, w | 8, w |
| 3 | uvwx | — | — | — | **8, x** | 8, w |
| 4 | uvwxy | — | — | — | — | **8, w** |
| 5 | uvwxyz | | | | | |
**Caminhos:** v **1** (u,v) · w **3** (u,v,w) · x **5** (u,v,x) · y **8** (u,v,x,y) · z **8** (u,v,w,z). **Tabela de repasse de u:** para **todos** os destinos o próximo salto é **v**.

## 3.7 Como ler o resultado (o que a prova pede)
1. **Custo mínimo** até cada nó = `D(v)` final.
2. **Caminho:** siga `p(v)` **de trás para frente** até `u` (ex.: z ← w ← v ← u).
3. **Tabela de repasse de u:** destino → **próximo salto** (o 1º nó depois de `u` no caminho).
4. **Árvore de caminhos mínimos:** as arestas `(p(v), v)`.
**Erros comuns:** (a) esquecer de **relaxar** com o nó recém-adicionado; (b) escolher o nó errado (tem de ser o de **menor D fora de N′**); (c) não registrar o **predecessor**; (d) em empate, qualquer escolha é válida (o resultado final é o mesmo).

## 3.8 Oscilações (slide A9 s.15)
Se o custo do enlace depende da **carga**, o Dijkstra pode gerar **instabilidade crônica**: o tráfego vai para o caminho "mais barato", o **congestiona**, o custo sobe, o algoritmo recalcula e **move tudo para o outro caminho**, e o ciclo se repete ⇒ **jitter** e problemas no TCP. **Solução:** usar **métricas estáticas** (banda fixa) em vez da carga instantânea.

---

# 4. Vetor de distâncias (Bellman-Ford)

## 4.1 Ideia
- **DV (Distance Vector):** cada roteador conhece **só os custos aos vizinhos** e os **vetores de distâncias** que os vizinhos anunciam. Processo **iterativo e distribuído**. Analogia: **placas na esquina**.
- **Equação de Bellman-Ford** *(além dos slides)*: `D_x(y) = min_v { c(x,v) + D_v(y) }` (mínimo sobre os vizinhos `v` de `x`).
- **Algoritmo:** cada nó **anuncia seu vetor** aos vizinhos; ao receber um vetor novo, **recalcula**; se mudar, **anuncia de novo**; para quando não há mais mudanças.
- Slides: DV é **simples**, mas sofre de **contagem ao infinito**. Protocolo clássico: **RIP** (métrica = nº de saltos).

## 4.2 Exemplo *(além dos slides)* — 3 nós: c(x,y)=2, c(x,z)=7, c(y,z)=1
**Vetores iniciais** (distâncias conhecidas): `x = [x:0, y:2, z:7]`, `y = [x:2, y:0, z:1]`, `z = [x:7, y:1, z:0]`.
**Troca 1:** `x` recebe o vetor de `y` e recalcula `D_x(z) = min( c(x,z)=7 , c(x,y)+D_y(z) = 2+1 = 3 )` ⇒ **3 (via y)**. `z` recalcula `D_z(x) = min(7, c(z,y)+D_y(x) = 1+2 = 3)` ⇒ **3 (via y)**.
**Resultado estável:** `x = [0, 2, 3]` (para z, **via y**); `y = [2, 0, 1]`; `z = [3, 1, 0]` (para x, via y).

## 4.3 Contagem ao infinito *(além dos slides — o detalhe)*
Rede x–y (custo 4), y–z (1), x–z (50). `D_y(x)=4`, `D_z(x)=5` (via y). Se **c(x,y) sobe para 60**: y recalcula `D_y(x) = min(60, 1 + D_z(x) = 1+5) = 6 (via z)` — **errado**, porque o caminho de z passa por y! y avisa z (6), z recalcula `1+6 = 7`, avisa y (`1+7 = 8`)… os valores sobem de 1 em 1 até 50: **"más notícias viajam devagar"** (contagem ao infinito). **Mitigação:** *poison reverse* — z diz a y que sua distância a x é **∞** (porque roteia via y), e y escolhe o enlace direto (60) imediatamente.

---

# 5. LS × DV — a comparação de prova 🔥🔥

| | **Estado de enlace (LS)** | **Vetor de distâncias (DV)** |
|---|---|---|
| **Informação** | **global** (todos têm a topologia e os custos) | **local/descentralizada** (só vizinhos) |
| **Algoritmo** | **Dijkstra** | **Bellman-Ford** |
| **Como obtém dados** | **broadcast** do estado dos enlaces (LSAs) | **troca com vizinhos**, iterativa |
| **Quem calcula** | cada roteador, **sozinho**, a árvore de caminhos mínimos | cada roteador, com os vetores dos vizinhos |
| **Convergência** | **rápida** | lenta |
| **Loops/problemas** | sem loops; pode oscilar com custos dinâmicos | **contagem ao infinito** |
| **Memória** | **maior** (mapa total) | menor |
| **Protocolos** | **OSPF, IS-IS** | **RIP** |
| **Analogia** | **mapa da cidade** | **placas na esquina** |
**Outros eixos:** **estático** (rotas mudam devagar; configuradas por administradores) × **dinâmico** (mudam rápido com falhas/tráfego; atualizações periódicas ou por eventos).

---

# 6. Hierarquia: Sistemas Autônomos (AS)

## 6.1 Por que não uma rede plana? (dois motivos)
1. **Escala:** bilhões de destinos ⇒ **memória** das tabelas, **overhead** de trocar tabelas inteiras e **processamento** (Dijkstra O(n²)) inviáveis.
2. **Autonomia administrativa:** cada ISP/organização quer **controlar** seu tráfego, **esconder a topologia interna** e aplicar **políticas comerciais**.

## 6.2 AS, intra-AS e inter-AS
- **AS (Sistema Autônomo):** conjunto de roteadores sob **uma administração** (identificado por um **ASN**, ex.: a UTFPR/RNP).
- **Intra-AS (IGP):** roteamento **dentro** do AS — **desempenho** e caminho mínimo: **OSPF, IS-IS** (LS), **RIP** (DV).
- **Inter-AS (EGP):** **entre** ASes — **políticas** e acordos comerciais: **BGP**.
- O **roteador de borda (gateway)** roda **os dois**: IGP para chegar a cada sub-rede interna e BGP para anunciar redes ao mundo.

## 6.3 Por que protocolos diferentes? (P2 2019 Q9) 🔥

| Critério | Intra-AS | Inter-AS |
|---|---|---|
| **Política** | administração única; só interessa conectividade | exige **controle total** de quem transita e por onde; **economia/soberania** |
| **Escala** | a hierarquia reduz tabelas e mensagens | **agregação** de rotas |
| **Desempenho** | foco em **otimização técnica** (atraso, banda) | **política domina** o desempenho |
**Frase-chave:** "o roteamento interno é uma questão de **engenharia**; o externo é, em grande parte, **economia e soberania administrativa**".

---

# 7. OSPF e RIP (intra-AS)

- **RIP:** **vetor de distâncias**; métrica = **nº de saltos**. *(além dos slides: limite de 15 saltos; convergência lenta.)*
- **OSPF (Open Shortest Path First):** **estado de enlace**, usa **Dijkstra**.
  - **Aberto** (RFC 2328); **métrica = custo** (em geral **inverso da banda**).
  - **LSAs:** os roteadores **inundam** (flooding) o estado de seus enlaces; todos montam o mesmo mapa.
  - **Segurança:** suporta **autenticação** das mensagens (evita injeção de rotas falsas).
  - **Hierarquia de áreas:** **Área 0 (backbone)** conecta as demais; **ABR (Area Border Router)** **resume** as rotas de uma área para o resto do AS; cada roteador só conhece a topologia da **sua área** ⇒ reduz o custo do Dijkstra.
- **IS-IS:** essencialmente idêntico ao OSPF. **IGRP:** proprietário da Cisco (aberto em 2016).

---

# 8. BGP (inter-AS)

## 8.1 O que é
O **BGP (Border Gateway Protocol)** é a "cola da Internet". É um **vetor de caminho (path vector)**: além do custo/alcance, informa **a lista de ASes** pelos quais a rota passou (**AS-PATH**). Seleciona rotas por **política**, não só pelo menor caminho.

## 8.2 eBGP × iBGP

| | **eBGP** | **iBGP** |
|---|---|---|
| Entre | ASes **vizinhos** (gateways) | roteadores **dentro do mesmo AS** |
| Para quê | trocar acessibilidade de prefixos | **propagar internamente** o que foi aprendido por eBGP |
Exemplo (slide): o gateway **GW1** aprende o prefixo via **eBGP** e o repassa a **R1** via **iBGP**.

## 8.3 Rota BGP = prefixo + atributos
- **AS-PATH:** lista de ASes por onde o anúncio passou; **cresce a cada AS** que reanuncia; **prevenção de loop:** se o **próprio ASN já está** no AS-PATH, a rota é **descartada**.
- **NEXT-HOP:** IP da interface do roteador que inicia o caminho para o prefixo.
- **Propagação (slide):** AS3 anuncia **(AS3, X)** por eBGP ao gateway 2c do AS2 → 2c repassa por **iBGP** a 2a → 2a anuncia **(AS2, AS3, X)** por eBGP ao 1c do AS1. **Cada AS acrescenta o seu número.** O reanúncio depende da **política de exportação**.

## 8.4 Seleção de rotas (ordem de eliminação) 🔥
1. **Local Preference** (política local; **maior é melhor**) — **sempre precede** a eficiência técnica.
2. **Menor AS-PATH** (menos ASes).
3. **NEXT-HOP mais próximo** — **Hot Potato Routing**: escolhe o gateway de saída com **menor custo intra-AS** ("se livrar do pacote o quanto antes"). Exemplo: R1 escolhe **GW1 (custo 2)** em vez de **GW2 (custo 5)**.
4. Critérios adicionais (ID do roteador, antiguidade).
**Exemplo:** rota A (Local Pref 200, AS-PATH de 5 ASes) × rota B (Local Pref 100, AS-PATH de 2 ASes) ⇒ vence **A** (a Local Pref decide antes do tamanho do caminho).

## 8.5 Políticas via anúncios ("BGP é pão-duro")
- **Import policy:** aceitar/rejeitar uma rota (ex.: "nunca passar pelo AS Y"). **Export policy:** anunciar ou não a vizinhos.
- **Trânsito:** um ISP **só quer carregar tráfego de/para seus clientes**. O ISP **A** anuncia a rota **Aw** (cliente w) a **B** e a **C**; **B** **não** anuncia **BAw** a **C**, porque **não ganha receita** ao rotear tráfego entre dois não-clientes (C→B→A→w); C é forçado a usar o link direto **CAw**.
- **Rede dual-homed:** o cliente **X** é cliente de **B** e de **C**; para **não dar trânsito gratuito** entre os dois ISPs, X **não anuncia** a B a rota para C (nem vice-versa) ⇒ B nunca envia tráfego para C passando por X.

---

# 9. Como tudo se junta numa tabela de repasse

- **Dentro do AS:** o **IGP** (OSPF) dá a rota para **cada sub-rede interna** e para o **gateway** de borda.
- **Para prefixos externos:** o **BGP** informa ao gateway (e, via iBGP, a todos os roteadores) **por qual gateway de saída** chegar ao prefixo; o roteador usa o **IGP** para alcançar esse gateway (**NEXT-HOP**). Entre gateways de saída equivalentes, **hot potato**.
- **No plano de dados:** a tabela resultante é consultada por **LPM** (A7).
- **Inter-AS** é a "cola" da Internet; **intra-AS** otimiza o desempenho.

---

# 10. ICMP, ping e traceroute

- **ICMP (Internet Control Message Protocol):** **relatórios de erro e diagnóstico** entre hosts e roteadores. **Logicamente "acima" do IP**, mas **vai dentro de datagramas IP** (protocolo = **1**). **Não é protocolo de transporte** (é gerência/controle).
- **Campos:** **Tipo**, **Código** e os **primeiros 8 bytes** do datagrama que causou o erro.
- **Tipos principais:** **0/8** (Echo Reply/Request = **ping**) · **3** (destino inalcançável: rede/host/**porta**) · **11** (tempo excedido: **TTL expirado**).
- **Traceroute:** envia sondas (UDP) com **TTL = 1, 2, 3…**:
```
Origem → [TTL=1] → R1 : TTL chega a 0, R1 descarta e devolve  ICMP tipo 11  (revela R1)
Origem → [TTL=2] → R1 → R2 : TTL=0 em R2 ⇒ ICMP tipo 11 (revela R2)
… até o destino, que responde (ex.: ICMP "porta inalcançável", tipo 3, porque a porta UDP não existe)
```
Cada linha do traceroute = **1 salto**; `* * *` = o roteador não respondeu. **TTL** evita loops infinitos e é o "motor" do traceroute.
- **Ping:** envia **Echo Request (tipo 8)**, recebe **Echo Reply (tipo 0)** e mede o RTT.

---

# 11. SDN (resumo)
- **Controle centralizado** e **plano de dados programável** (OpenFlow/P4). **Northbound API** (apps ↔ controlador), **Southbound API** (controlador ↔ switches).
- **Match-plus-action:** casa campos de **L2 + L3 + L4** e aplica ação (encaminhar, modificar, **drop**) ⇒ a **mesma caixa** age como switch, roteador, firewall ou NAT.
- **Intra-AS:** engenharia de tráfego, QoS dinâmico, convergência instantânea. **Inter-AS:** peering inteligente (por latência), segurança contra **BGP hijacking**, **SD-WAN**.
- **Tradicional × SDN:** distribuído × centralizado · baixa agilidade (CLI) × alta (APIs) · visão local × global · inovação lenta (IETF) × rápida.

---

# 12. Exercícios resolvidos

**E1 (Dijkstra).** Grafo: A–B **2**, A–C **5**, B–C **2**, B–D **4**, C–D **1**, C–E **5**, D–E **2**. Origem **A**.

| Passo | N′ | D(B),p | D(C),p | D(D),p | D(E),p |
|---|---|---|---|---|---|
| 0 | A | **2, A** | 5, A | ∞ | ∞ |
| 1 | AB | — | **4, B** | 6, B | ∞ |
| 2 | ABC | — | — | **5, C** | 9, C |
| 3 | ABCD | — | — | — | **7, D** |
| 4 | ABCDE | | | | |
**R:** B **2** (A,B) · C **4** (A,B,C) · D **5** (A,B,C,D) · E **7** (A,B,C,D,E). Próximo salto de A para tudo: **B**.

**E2 (LS × DV).** "Qual deles exige que todos os roteadores conheçam a topologia completa?" **R:** **LS** (Dijkstra). "Qual sofre de contagem ao infinito?" **R:** **DV**.

**E3 (AS-PATH e loop).** O roteador do **AS 200** recebe um anúncio com **AS-PATH = [300, 200, 100]**. O que faz? **R:** **descarta**: o próprio ASN (200) já está no caminho ⇒ **loop**.

**E4 (seleção BGP).** Quatro rotas para X: (a) Local Pref 100, AS-PATH de 3 ASes, custo intra-AS até o NEXT-HOP 1; (b) Local Pref 100, AS-PATH de 2, custo 5; (c) Local Pref 100, AS-PATH de 2, custo 2; (d) Local Pref **50**, AS-PATH de 1, custo 1. **R:** 1) **Local Pref** (maior): elimina (d) (50 < 100). 2) **Menor AS-PATH**: elimina (a) (3 > 2). 3) **Hot potato** (menor custo até o NEXT-HOP) entre (b) e (c): **(c)** (2 < 5). **Vence (c).** Note que (d) tinha o menor caminho, mas perdeu na **política**.

**E5 (políticas).** "ISP B pode anunciar a C uma rota para o cliente w de A?" **R:** B **escolhe não anunciar** (CBAw), porque **não ganha receita** ao rotear tráfego entre C e A para w; C usa o link direto C–A.

**E6 (traceroute).** Para um destino a 3 saltos, quantas rodadas de sondas? **R:** TTL = 1, 2, 3 (**3 sondas "úteis"**; cada uma revela um roteador; a última chega ao destino).

**E7 (OSPF áreas).** Por que dividir um AS em áreas? **R:** O Dijkstra é O(n²); com áreas cada roteador só calcula sobre a **topologia da sua área**; os **ABRs** resumem as rotas; o **backbone (área 0)** conecta tudo.

**E8 (V/F).** (a) "O BGP escolhe sempre o menor caminho." **F** — decide primeiro por **Local Preference** (política). (b) "O OSPF é protocolo inter-AS." **F** — é **intra-AS** (IGP). (c) "No LS cada roteador calcula sozinho a árvore de caminhos mínimos." **V**. (d) "O traceroute usa mensagens ICMP tipo 11." **V**. (e) "O RIP é de estado de enlace." **F** — vetor de distâncias.
