# Gabarito — Tarefa: cálculo de melhor caminho (Dijkstra)

> **Documento:** `Exercícios/Tarefa_ cálculo de melhor caminho.pdf`
> **Observação:** não há gabarito oficial do professor para este documento; as respostas foram elaboradas a partir dos slides e da teoria da disciplina, com raciocínio e erros comuns. Onde há mais de uma leitura possível, está sinalizado com ⚠️.
> As respostas-modelo citadas como **A1, A2…** estão no **Anexo** ao final deste arquivo.

**Grafo (da figura):** u–v **1** · u–w **5** · u–x **9** · v–w **2** · v–x **4** · w–x **6** · w–y **7** · w–z **5** · x–y **3** · y–z **1**.

**Tabela do algoritmo** (a cada passo, `D(destino), predecessor`; **negrito** = o nó de **menor D entre os que estão fora de N′**, que **entra em N′ na linha seguinte**, como nos slides):

| Passo | N′ | D(v),p | D(w),p | D(x),p | D(y),p | D(z),p |
|---|---|---|---|---|---|---|
| 0 | u | **1, u** | 5, u | 9, u | ∞ | ∞ |
| 1 | uv | — | **3, v** | 5, v | ∞ | ∞ |
| 2 | uvw | — | — | **5, v** | 10, w | 8, w |
| 3 | uvwx | — | — | — | **8, x** | 8, w |
| 4 | uvwxy | — | — | — | — | **8, w** |
| 5 | uvwxyz | | | | | |
**Atualizações (relaxamento) passo a passo:**
- **Passo 0:** vizinhos de u: v=1, w=5, x=9; y, z = ∞.
- **Passo 1 (escolhe v=1):** w: min(5, 1+2=3) = **3 (via v)**; x: min(9, 1+4=5) = **5 (via v)**.
- **Passo 2 (escolhe w=3):** x: min(5, 3+6=9) = 5; y: 3+7 = **10 (via w)**; z: 3+5 = **8 (via w)**.
- **Passo 3 (escolhe x=5):** y: min(10, 5+3=8) = **8 (via x)**.
- **Passo 4 (escolhe y=8; empata com z=8):** z: min(8, 8+1=9) = **8 (via w)**.
- **Passo 5 (z=8):** fim.
**Caminhos mínimos de u:**

| Destino | Custo | Caminho |
|---|---|---|
| v | **1** | u → v |
| w | **3** | u → v → w |
| x | **5** | u → v → x |
| y | **8** | u → v → x → y |
| z | **8** | u → v → w → z |
**Tabela de repasse de u:** para **todos** os destinos (v, w, x, y, z) o **próximo salto é v** (o enlace u–v, de custo 1, é o primeiro de todos os caminhos mínimos). **Árvore de caminhos mínimos:** u→v; v→w; v→x; x→y; w→z.
**Erros comuns:** esquecer de **recalcular** `D(v)` com o novo nó (relaxamento); escolher o nó errado (sempre o de **menor D** fora de N′); esquecer o **predecessor**.
**Estude:** Roteamento_do_Zero §2.

---

# Ver também (outros gabaritos desta pasta)

- [Lista de exercícios: revisão IP](Gabarito%20-%20Lista%20de%20exercícios_%20revisão%20IP.md)
- [ip.pdf (sub-redes)](Gabarito%20-%20ip.md)
- [Tarefa de revisão (CSMA/CD; hub × switch × roteador)](Gabarito%20-%20Tarefa%20de%20revisão.md)
- [Tarefa: ARP](Gabarito%20-%20Tarefa_%20ARP.md)
- [2ª avaliação (CSR30) de 04/07/2019 — enunciado (prova2a-exemplo)](Gabarito%20-%20prova2a-exemplo.md)
- [prova2-2015 (1º sem. — conteúdo da P1)](Gabarito%20-%20prova2-2015.md)
- [prova2-2o2015 (2º sem. — conteúdo da P1)](Gabarito%20-%20prova2-2o2015%20(1).md)
