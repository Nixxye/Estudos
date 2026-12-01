# Leituras prioritárias (ordem de leitura sugerida)

Datas de acesso: 2026-11-29. Todas foram abertas ou resumidas na pesquisa; o grau de leitura está em `relatorio_pesquisa.md`.

1. **Epic Games, "Game engines and shader stuttering: Unreal Engine's solution to the problem" (2025-02-04).**
   https://www.unrealengine.com/tech-blog/game-engines-and-shader-stuttering-unreal-engines-solution-to-the-problem
   É a definição do problema e do baseline que o trabalho precisa superar. Traz números concretos (Fortnite compila ~30.000 PSOs e usa ~10.000), os buracos que ainda existem (troca de material, global graphics shaders, mobile) e o plano da Epic de uma API de "dicas" de PSO, que é o encaixe natural da ideia A.

2. **Epic, "PSO Precaching for Unreal Engine" (doc UE 5.9).**
   https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine
   Lista as cvars (`r.PSOPrecache.*`, `r.PSOPrecache.Validation`), `stat PSOPrecache`, o log `PSO PRECACHING MISS` e os timers do Insights. É a fonte para instrumentar a coleta de traces e para definir as categorias Missed/Too Late da avaliação.

3. **Epic, "Manually Creating Bundled PSO Caches" e "Avoiding Runtime Shader Compilation" (doc UE 5.9).**
   https://dev.epicgames.com/documentation/unreal-engine/manually-creating-bundled-pso-caches-in-unreal-engine e https://dev.epicgames.com/documentation/unreal-engine/avoiding-runtime-shader-compilation-in-unreal-engine
   Têm o fluxo exato de `-logPSO`, `ShaderPipelineCacheTools expand`, formatos (`.rec.upipelinecache`, `.shk`, `.spc`) e as limitações declaradas (sem ray tracing, só PSOs gráficos). Necessárias para saber que dados a UE já grava e que dados faltam (ordem temporal).

4. **Hashemi et al., "Learning Memory Access Patterns", ICML 2018.**
   https://proceedings.mlr.press/v80/hashemi18a.html (arXiv 1803.02329)
   A base metodológica. Mostra prefetching como classificação sobre vocabulário grande, uso de deltas, truncamento da saída em 50.000 itens, LSTM de 2 camadas, métricas precisão/recall@10 e os baselines. Leia a Seção 4 com atenção para decidir o vocabulário e o tratamento de itens raros.

5. **Dolphin Team, "Ubershaders: A Ridiculous Solution to an Impossible Problem" (2017-07-30, atualizado 2023).**
   https://dolphin-emu.org/blog/2017/07/30/ubershaders/
   O melhor argumento *contra* prever shaders ("prever o que o jogo quer fazer simplesmente não é viável"). O trabalho precisa responder a isso, e a resposta (espaço de PSOs estruturado pelo conteúdo da UE) deve estar no relatório.

6. **Shi et al., "A Hierarchical Neural Model of Data Prefetching" (Voyager), ASPLOS 2021.**
   https://www.doi.org/10.1145/3445814.3446752
   Evolução do Hashemi com decomposição página + offset e custo muito menor. A ideia de decompor o item em partes é análoga a decompor um PSO em atributos, e resolve parte do vocabulário grande e do cold start.

7. **Microsoft, "Advanced Shader Delivery: What's New at GDC 2026" (2026-03-12) e "Introducing ASD" (2025-08-20).**
   https://devblogs.microsoft.com/directx/advanced-shader-delivery-whats-new-at-gdc-2026/ e https://devblogs.microsoft.com/directx/introducing-advanced-shader-delivery/
   Mostra a alternativa da indústria (SODB/PSDB), a dependência de playthrough para cobertura e a admissão de que alguns jogos têm PSOs demais para enumerar. Posiciona a ideia A frente à solução de distribuição.

8. **Khronos, proposta `VK_EXT_graphics_pipeline_library`.**
   https://docs.vulkan.org/features/latest/features/proposals/VK_EXT_graphics_pipeline_library.html
   Explica por que o PSO monolítico gera hitches e como a API tenta resolver. Útil para a seção de contexto e para delimitar o que continua sendo problema mesmo com GPL.

9. **AppStreamer: Reducing Storage Requirements of Mobile Games through Predictive Streaming (arXiv 2001.08169).**
   https://arxiv.org/abs/2001.08169
   O análogo mais próximo em jogos: previsão Markoviana de blocos de arquivo sem acesso ao código do jogo. É o baseline clássico para comparar com LSTM/Transformer e uma referência para a tolerância de latência de jogos.

10. **Srinath, Mutlu, Kim, Patt, "Feedback Directed Prefetching", HPCA 2007.**
    https://users.ece.cmu.edu/~omutlu/pub/srinath_hpca07.pdf
    Fonte das métricas padrão de prefetching (acurácia, pontualidade/lateness, poluição). Ancora a seção de avaliação; releia a Seção 3 para as definições exatas antes de citar fórmulas.

## Leituras complementares (depois das 10)
- Peled, Weiser, Etsion, "A Neural Network Prefetcher for Arbitrary Memory Access Patterns", ACM TACO 2019: https://dl.acm.org/doi/fullHtml/10.1145/3345000 (features de contexto, treino online).
- Braun & Litz, "Understanding Memory Access Patterns for Prefetching" (venue e ano não verificados).
- Epic, "Neural Network Engine Overview": https://dev.epicgames.com/documentation/en-us/unreal-engine/neural-network-engine-overview-in-unreal-engine (viabilidade da inferência).
- PresentMon README do console: https://raw.githubusercontent.com/GameTechDev/PresentMon/main/README-ConsoleApplication.md (medição de frame time).
- Survey de prefetching inteligente, arXiv 2606.09955 (apareceu na busca; não aberto), para seguir citações.
