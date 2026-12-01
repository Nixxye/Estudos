# Pesquisa bibliográfica: stutter por compilação de shaders/PSOs e previsão de uso de PSOs com deep learning

Data de acesso das fontes: 2026-11-29. Versão de referência da UE: a documentação da Epic lida traz o cabeçalho "Unreal Engine 5.9 Documentation" (as três páginas de PSO e a de NNE). O post técnico da Epic é de 2025-02-04 e trata da UE 5.5.

**Convenção de confiança.** `[V]` = li a fonte primária inteira ou a parte relevante. `[S]` = fonte secundária (imprensa, fórum, resumo de busca). `[NV]` = não verificado. Nada marcado `[NV]` deve ir para o relatório final sem checagem.

**Limites desta pesquisa.** As buscas foram feitas em um buscador web geral e por leitura direta de páginas. Não consultei Google Scholar, ACM DL, IEEE Xplore nem Semantic Scholar diretamente. A afirmação "não existe trabalho acadêmico" vale, portanto, como "não encontrei", e precisa de uma checagem final nessas bases (ver seção de riscos). Alguns sites devolveram 403 ao leitor automático (blog do RPCS3, páginas do gamedev.net); o blog da Epic e o do Dolphin foram lidos pelo navegador embutido. O blog do RPCS3 ficou atrás de um desafio do Cloudflare e não o contornei.

---

## Resumo executivo

**O que existe.** O problema é tratado hoje em quatro frentes, todas sem aprendizado de máquina:

1. **Precaching por análise estática no load.** A UE 5.2+ examina materiais, tipo de malha e estado global ao carregar um objeto e compila em segundo plano um *superconjunto* dos PSOs possíveis. No Fortnite Battle Royale são compilados cerca de 30.000 PSOs por partida e usados cerca de 10.000, de um espaço de milhões ([blog da Epic, 2025-02-04](https://www.unrealengine.com/tech-blog/game-engines-and-shader-stuttering-unreal-engines-solution-to-the-problem)) `[V]`.
2. **Caches empacotados a partir de playthroughs.** O Bundled PSO Cache da UE, o SODB do Advanced Shader Delivery da Microsoft e os `.foz` do Fossilize/Steam dependem de alguém jogar para registrar o que é usado `[V]`.
3. **Mudança de API.** `VK_EXT_graphics_pipeline_library` e `VK_EXT_shader_object` quebram ou eliminam o PSO monolítico `[V]`.
4. **Fallback em runtime.** Ubershaders (Dolphin, Godot 4.4), interpretador de shader (RPCS3) e compilação assíncrona que pula o draw (Cemu, UE) `[V]`/`[S]`.

**A lacuna.** Em todas as buscas (Q1) não encontrei nenhum artigo, tese, palestra ou post técnico que use ML, nem uma previsão sequencial aprendida, para antecipar *quais PSOs serão usados nos próximos N segundos*. A previsão existente é uma regra estática (material + malha + estado global) sem noção de tempo ou de comportamento do jogador. O mais próximo são: (a) a patente de predição de *desempenho* de PSO por ML (não prevê uso), (b) o ShaderTransformer (prevê *qualidade* de variante de shader, não uso) e (c) o AppStreamer (previsão Markoviana de blocos de arquivo em jogos móveis, não de shaders).

**Um contra-argumento que o trabalho precisa enfrentar.** O blog do Dolphin (2017) afirma que "tentar prever o que o jogo quer fazer simplesmente não é viável" e que a previsão cega não funciona porque "configurações passadas não nos dizem nada sobre configurações futuras" `[V]`. Isso vale para um emulador, onde a configuração é arbitrária. Num jogo de UE o espaço é muito mais estruturado (PSOs derivam de materiais e malhas que existem no conteúdo), então o argumento não se transfere diretamente, mas deve ser discutido no relatório.

**A ideia A é original e viável?**
- **Original:** até onde consegui verificar, sim. A ressalva é a limitação de busca descrita acima.
- **Viável como pesquisa:** sim, mas o recorte importa. A própria Epic afirma que o precaching "elimina o stutter de compilação de PSO para materiais" e que os buracos restantes são: PSOs gráficos *globais* (até a UE 5.5), troca de material em malha já visível, PSOs de ray tracing, e casos móveis com timeout `[V]`. O ganho de um modelo aprendido está nesse **resíduo**, não no problema inteiro. Isso muda o desenho: o baseline forte é o próprio precaching da UE, e o modelo precisa ser avaliado sobre o que o precaching erra (`PSO PRECACHING MISS`, "Too Late").
- **Risco central:** o resíduo pode ser pequeno demais ou não-sequencial (ver riscos e plano B).

---

## Q1. A lacuna

**Buscas feitas (termos em inglês):** "pipeline prediction", "shader prefetching", "speculative shader compilation", "PSO prediction", "pipeline cache warming", "hitch prediction", "predict upcoming shaders", combinações com LSTM, neural network, dissertation. Resultado: nenhum trabalho que preveja uso de shader/PSO em runtime.

**Itens próximos, mas que não resolvem o problema:**

| Item | O que faz | Por que não é a ideia A | Fonte |
|---|---|---|---|
| ShaderTransformer (ZJU, ACM 2022) | Transformer que prediz a *qualidade* de variantes de shader para simplificação | Prediz qualidade visual, não uso em runtime | [ACM DL](https://dl.acm.org/doi/fullHtml/10.1145/3528233.3530722) `[V]` (resumo); venue exata `[NV]` |
| Patente "Shader source code performance prediction" | ML prediz *desempenho* de um shader sem executá-lo | Prediz custo, não sequência de uso | [USPTO 11868759](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11868759) `[S]` (resumo da busca; a patente que você citou como "AMD" não tive como confirmar o titular) |
| Colbert, Daly, Rubin (AMD), arXiv 2111.12055 | RL para gerar heurísticas de um compilador de GPU de produção | Otimiza o compilador, não prevê uso | [arXiv](https://arxiv.org/pdf/2111.12055) `[V]` (resumo) |
| AppStreamer (arXiv 2001.08169) | Cadeia de Markov de tempo contínuo prevê blocos de arquivo de jogos móveis e os baixa antecipadamente; não precisa de código-fonte do jogo | Prediz blocos de dados, não PSOs; é o análogo mais próximo em *jogos* | [arXiv](https://arxiv.org/pdf/2001.08169) `[V]` (resumo); autores `[NV]` |
| Unity 6.5 `GraphicsStateCollection.cacheMissCollection` | Registra variantes não presentes na coleção durante o warm-up e as anexa | Reativo (só depois do miss); não prevê | [Unity docs](https://docs.unity3d.com/ScriptReference/Rendering.GraphicsStateCollection-cacheMissCollection.html) `[V]` (resumo) |
| Trino issue #101 | Proposta de warm-up por conjunto finito conhecido de pipelines | Sem aprendizado | [GitHub](https://github.com/vitorjordao/Trino/issues/101) `[S]` |

**Itens que NÃO encontrei e que você citou:** "ShaderNet" e o trabalho de graph mining de shaders (Zhao, Khan, Luo, AMD). Buscas direcionadas devolveram apenas o artigo de heurísticas por RL. Marque ambos como `[NV]` até localizar a referência.

**Palestras (GDC/SIGGRAPH/HPG/I3D/Vulkanised/Digital Dragons/Reboot):** não encontrei nenhuma palestra sobre previsão de PSOs. Encontrei palestras sobre ASD (GDC 2026, Microsoft) e a sessão *Inside Unreal* de 2025-02-06 anunciada no blog da Epic (conteúdo não assisti, `[NV]`). Vale uma busca manual no GDC Vault e no YouTube dos canais Vulkanised/Khronos antes de afirmar ausência.

**Ideia vizinha já existente dentro da Epic:** o blog diz que estão desenvolvendo "uma API para que código de jogo e Blueprints *sugiram* ao sistema com antecedência" quais PSOs adicionais pré-cachear, e querem manter o material anterior renderizando enquanto o novo compila `[V]`. Isso é exatamente o ponto de entrada natural para um preditor: ele automatizaria a sugestão.

---

## Q2. Estado da arte sem ML

Fontes principais: [Epic, PSO Precaching](https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine), [Epic, Bundled PSO Caches](https://dev.epicgames.com/documentation/unreal-engine/manually-creating-bundled-pso-caches-in-unreal-engine), [Epic, Avoiding Runtime Shader Compilation](https://dev.epicgames.com/documentation/unreal-engine/avoiding-runtime-shader-compilation-in-unreal-engine), [blog Epic 2025-02-04](https://www.unrealengine.com/tech-blog/game-engines-and-shader-stuttering-unreal-engines-solution-to-the-problem). Todas `[V]`, lidas na versão 5.9 da doc, exceto o blog (UE 5.5).

### UE: Bundled PSO Cache
- Grava PSOs em playtests (`-logPSO`), expande com `ShaderPipelineCacheTools` e empacota um `.stable.upipelinecache`. Recomendação oficial até a UE 5.2.
- Limitações declaradas: coleta cara e precisa ser refeita quando o conteúdo muda; pode não descobrir PSOs em mundos muito dinâmicos (ex.: objetos que trocam de material por ação do jogador); o cache cresce com a variação entre sessões (muitos mapas, skins); mal-adequado ao Fortnite e a conteúdo de usuário. Cache D3D12 não serve para Vulkan; **ray tracing não é suportado**; só PSOs gráficos são coletados (compute entra no cook).

### UE: PSO Precaching (desde a UE 5.2; padrão ligado na 5.5 segundo o anúncio da versão)
- Ao carregar um primitivo (PostLoad), itera os *mesh pass processors* e compila de forma assíncrona o conjunto de PSOs possíveis, usando materiais, tipo de malha e estado global (ex.: qualidade de vídeo). Deleta o PSO após compilar e confia no cache do driver.
- Objetos que entram em streaming podem esperar o PSO ou usar o material default (`r.PSOPrecache.ProxyCreationDelayStrategy`).
- Limitações declaradas pela Epic: trocar o material de uma malha já visível (em desenvolvimento); *global graphics shaders* não cobertos até a UE 5.5, podendo causar hitches únicos; "fetch" do cache do driver ainda pode gerar micro-stutters; manter PSOs na memória pode custar mais de 1 GB; no mobile algumas permutações raras são puladas e há timeout, então ainda há hitches.
- **PSOs de ray tracing: nem precaching nem ASD os suportam** (doc "Avoiding Runtime Shader Compilation").
- Evolução 5.4 a 5.7: a nota de versão da 5.4 descreve "Programmatic PSO Precaching" e caching sob demanda de PSO no Android `[S]` (via busca; [release notes 5.4](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5.4-release-notes?application_version=5.4)). O anúncio da 5.5 diz que o precaching automático passou a ser padrão `[S]` ([fórum Epic](https://forums.unrealengine.com/t/unreal-engine-5-5-released/2117936)). **Não consegui verificar o que mudou especificamente nas 5.6 e 5.7**; leia as release notes dessas versões antes de escrever essa parte. A doc 5.9 mostra a lista atual de cvars (Q4).

### Microsoft Advanced Shader Delivery (ASD)
- SODB (SQLite3 com shaders e agrupamento em PSOs/state objects) é coletado com `d3dconfig.exe` durante um playthrough (ou gerado programaticamente a partir da GDC 2026); compiladores offline dos fabricantes geram o PSDB para uma família de GPU sem a GPU presente. Posts de [2025-08-20](https://devblogs.microsoft.com/directx/introducing-advanced-shader-delivery/), [2025-09-25 (Agility SDK 1.618)](https://devblogs.microsoft.com/directx/agility-sdk-1-618/), [2026-03-12](https://devblogs.microsoft.com/directx/advanced-shader-delivery-whats-new-at-gdc-2026/), [2026-09-15](https://developer.microsoft.com/games/articles/2026/09/prepare-your-game-for-advanced-shader-delivery-asd/) `[V]`.
- Limitações: cobertura depende do playthrough (a Microsoft cita o objetivo de "quase 100% de hit rate" do cache); a coleta tem sobrecarga porque serializa I/O; PSDBs só para famílias de GPU e drivers suportados; disponibilidade no PC restrita ao app Xbox no momento da última página lida; os próprios posts admitem que alguns títulos têm PSOs demais para serem enumerados e introduzem *partial graphics programs* ("em breve"). A doc da Epic diz que o suporte da Epic Games Store é "planejado para o início de 2027" e que a UE só suporta ASD em D3D12 SM6.
- Que a UE 5.8.4 integra ASD veio de um resultado de busca sobre um post da Microsoft: `[NV]`.

### `VK_EXT_graphics_pipeline_library` (GPL) e `VK_EXT_shader_object`
Fonte: propostas oficiais em [docs.vulkan.org (GPL)](https://docs.vulkan.org/features/latest/features/proposals/VK_EXT_graphics_pipeline_library.html) e [(shader object)](https://docs.vulkan.org/features/latest/features/proposals/VK_EXT_shader_object.html). A leitura da segunda metade das duas páginas foi por resumo, então as frases abaixo marcadas `[S]` merecem checagem.
- GPL divide o pipeline em quatro partes (vertex input, pre-raster, fragment shader, fragment output) compiláveis separadamente e ligadas depois. *Fast link* é barato, mas o pipeline resultante pode ser mais lento (estimativa de até 50% de penalidade `[S]`); *optimized link* exige criar com `RETAIN_LINK_TIME_OPTIMIZATION_INFO` e recompilar. O custo de compilação continua existindo, apenas é deslocado.
- Shader object remove o pipeline: cada estágio é um `VkShaderEXT`, quase todo o estado vira dinâmico. Elimina o PSO monolítico, mas depende de suporte de driver e de o motor ser reescrito em torno de estado dinâmico.
- Ambos exigem mudança no motor; não ajudam jogos D3D12 existentes.

### Ubershaders (Dolphin, Godot)
- **Dolphin** ([blog 2017-07-30](https://dolphin-emu.org/blog/2017/07/30/ubershaders/), atualizado 2023) `[V]`: um shader "interpretador" que cobre toda a configuração do pipeline gráfico do GameCube/Wii. No *Hybrid Mode*, usa o ubershader quando aparece uma configuração nova e compila o shader especializado em segundo plano. Custo: o ubershader é muito mais pesado na GPU (por isso o modo híbrido). Também depende de cache do driver.
- **Godot 4.4** ([docs](https://docs.godotengine.org/en/4.4/tutorials/performance/pipeline_compilations.html)) `[S]` (resumo da busca): ubershaders via constantes de especialização permitem pré-compilar pipelines cedo (ao carregar malhas, ao adicionar nós) e as variantes otimizadas depois; a doc admite que "não é uma solução perfeita", que 2D não tem precompilação e que algumas features só são detectáveis em runtime. Só Forward+ e Mobile.

### Fossilize
[README oficial](https://github.com/ValveSoftware/Fossilize) `[V]`: biblioteca e layer Vulkan (`VK_LAYER_fossilize`) que serializam objetos persistentes (samplers, layouts, render passes, shader modules, pipelines) em `.foz` (JSON/SPIR-V deflate). Variáveis: `FOSSILIZE=1`, `FOSSILIZE_DUMP_PATH`. `fossilize-replay` é "pipeline driver cache warming tool". O README **não** menciona o pré-cache do Steam nem predição; o fato de o Steam usar `.foz` por jogo vem de resultados de busca `[S]` ([Mesa shader-db](https://gitee.com/mirrors_community_gitlab_freedesktop/shader-db)).

### DXVK e VKD3D-Proton
- DXVK: com `VK_EXT_graphics_pipeline_library` os shaders são compilados "quando o jogo carrega seus shaders D3D, em vez de no draw", mas jogos que só carregam no draw "ainda terão algum stutter"; `DXVK_HUD=compiler` mostra a compilação [[README](https://github.com/doitsujin/dxvk)] `[V]`. As notas da v2.7 dizem que o *state cache* legado estava "praticamente sem uso" desde a introdução do GPL na 2.0 e foi removido `[S]` (extraído por resumo da página de releases; confirme em [releases](https://github.com/doitsujin/dxvk/releases)). A v3.0 passou a guardar em disco a representação intermediária própria dos shaders `[V]`.
- VKD3D-Proton: mantém seu próprio cache de conversão DXBC/DXIL para SPIR-V (`vkd3d-proton.cache`, `VKD3D_SHADER_CACHE_PATH`), reduz a necessidade de `ID3D12PipelineLibrary` da aplicação; logs com `VKD3D_DEBUG`, `VKD3D_SHADER_DEBUG`, `VKD3D_LOG_FILE` [[README](https://github.com/HansKristian-Work/vkd3d-proton)] `[V]`.

### Compilação assíncrona
UE: `r.PSOPrecache.ProxyCreationDelayStrategy` (pular o draw até ficar pronto, ou usar material default) `[V]`. Cemu: "Async Shader Compile" e a própria equipe chama de "hack" ([guia Cemu](https://cemu.cfw.guide/optimizing-cemu)) `[S]`. RPCS3: ver Q3.

### Casos que continuam sem solução (síntese, com a fonte de cada um)
1. Troca de material em malha já visível em runtime (a Epic diz que está trabalhando nisso) `[V]`.
2. PSOs de ray tracing (precaching, ASD e bundled cache não cobrem) `[V]`.
3. Global graphics shaders (até a UE 5.5) `[V]`.
4. Mobile: permutações puladas e timeout de precaching `[V]`.
5. Custo de buscar o PSO no cache do driver ("micro-stutters") e driver cache vazio/invalidado a cada atualização de driver `[V]`.
6. Jogos com PSOs demais para enumerar (ASD) `[V]`.
7. Cobertura de playthroughs para caches empacotados `[V]`.

### Tabela comparativa

| Solução | Quando compila | O que cobre | O que não cobre | Exige ação do dev? |
|---|---|---|---|---|
| Bundled PSO Cache (UE) | Startup/load, a partir de arquivo pré-gravado | PSOs vistos nos playtests | PSOs não visitados; RT; precisa recoletar a cada mudança de conteúdo | Sim: coletar, expandir, empacotar |
| PSO Precaching (UE 5.2+) | Load/spawn do objeto, assíncrono | Materiais x malhas x estado global (superconjunto) | Troca de material em malha visível, RT, global gráficos (≤5.5), mobile | Pouca: ligado por padrão; precisa tratar mesh passes customizados |
| ASD (Microsoft) | Na instalação, via PSDB por família de GPU | PSOs do SODB | Fora do SODB; RT não confirmado; só D3D12; depende de loja/driver | Sim: coletar SODB e enviar |
| GPL (Vulkan) | Compila partes antes, linka no uso | Partes independentes do estado | Ainda há compilação; fast-link pode ser mais lento | Sim: reescrever backend |
| `VK_EXT_shader_object` | Sem PSO | Estágios individuais | Estado dinâmico; requer suporte e redesenho | Sim |
| Ubershaders (Dolphin, Godot) | Shader genérico imediato; especializado em background | Qualquer configuração | Custo de GPU do ubershader; Godot sem 2D | Motor/emulador |
| Fossilize / Steam | Replay offline para aquecer o cache do driver | Pipelines Vulkan já vistos | Pipelines não vistos | Não (Steam) |
| DXVK / VKD3D-Proton | GPL no load do shader D3D; caches próprios | Shaders carregados cedo | Jogos que carregam no draw | Não |
| Async skip (UE/Cemu) | Em background, pula o draw | Qualquer | Artefato visual temporário | Configuração |
| **Ideia A (preditor)** | Antes do primeiro uso, guiado por previsão | O resíduo temporal/comportamental | Itens nunca vistos (cold start) | Treino por jogo/sessão |

---

## Q3. Emuladores

Resumo: nenhum emulador que eu tenha encontrado usa ML; todos usam cache em disco e/ou um fallback imediato enquanto o shader compila.

- **Dolphin** `[V]` (blog oficial): cache de shaders por UID, compilação assíncrona e ubershaders (modo híbrido). A equipe rejeita explicitamente a predição: "prever o que o jogo quer fazer simplesmente não é viável", prever por "fast-forward e prever entradas" custaria demais, e "previsão cega" não funciona. O cache dependia de horas de jogo e era invalidado por troca de GPU, driver ou versão. Há também o compartilhamento de arquivos UID entre usuários como paliativo.
- **RPCS3** `[S]`: a [PR #8106 "rsx: Implement shader interpreters"](https://github.com/RPCS3/rpcs3/pull/8106) (mesclada em 2020-04-30, segundo resumo de busca) usa o interpretador para renderizar enquanto o shader compila em segundo plano. O blog "Eliminating Stutter with Asynchronous Shader Implementation" ([rpcs3.net/blog/?p=1423](https://rpcs3.net/blog/?p=1423)) existe segundo o resultado da busca, mas não consegui lê-lo (Cloudflare); `[NV]` quanto ao conteúdo e à data.
- **Ryujinx** `[S]`: cache de shaders em disco desde 2020 ([wccftech](https://wccftech.com/ryujinx-nintendo-switch-emulator-now-has-disk-based-shader-cache/)), reconstruído quando muda driver ou versão.
- **Yuzu** `[S]`: relatório de progresso de julho/2021 sobre invalidação de caches após o rework Vulkan ([yuzu-mirror](https://yuzu-mirror.github.io/entry/yuzu-progress-report-jul-2021)); shaders ARB para OpenGL/NVIDIA ([wccftech](https://wccftech.com/nintendo-switch-emulator-yuzu-arb-shaders/)).
- **Cemu** `[S]` ([guia](https://cemu.cfw.guide/optimizing-cemu)): caches de shader e de pipeline (Vulkan) e *Async Shader Compile*, que a equipe chama de "hack" por poder causar falsos negativos e artefatos de longa duração.
- **Xenia**: uma única fonte antiga (fórum RPCS3, 2018) diz que não usa cache de shader. `[NV]`; verifique a documentação do Xenia.
- **Citra**: nada relevante encontrado.

**Por que isso importa para o trabalho:** o contra-argumento do Dolphin é forte para emuladores, mas o espaço de configurações de um jogo de UE é finito e derivado do conteúdo cozinhado; esse é o argumento de que a previsão pode funcionar aqui.

---

## Q4. Dados: como obter traces de PSO com timestamp

### 4.1 UE5

**Fato central a verificar cedo:** a documentação não diz se os arquivos `.rec.upipelinecache` preservam a **ordem temporal** de primeiro uso. As referências de API listam `FPipelineCacheFileFormatPSO` (descritores), `FPipelineCachePSOHeader` (hash e hashes de shader) e `FShaderPipelineCache` (log em runtime) `[V]` (páginas de referência de API), mas nada sobre timestamp. Pela forma como o sistema trabalha (conjunto de PSOs com máscara de uso, agregado entre sessões), **assuma que não há ordem temporal** até provar o contrário no código-fonte (`PipelineFileCache.cpp`, `[NV]`). Por isso o plano abaixo usa três fontes de timestamp: o log, o Unreal Insights e instrumentação própria.

**Passo a passo (cada comando com a fonte; todos da doc UE 5.9, exceto onde indicado)**

*A. Configuração do projeto (Bundled cache)* — [doc Bundled PSO Caches](https://dev.epicgames.com/documentation/unreal-engine/manually-creating-bundled-pso-caches-in-unreal-engine)
1. `DefaultEngine.ini`, seção `[DevOptions.Shaders]`: `NeedsShaderStableKeys=true`.
2. `DefaultGame.ini`, seção `[/Script/UnrealEd.ProjectPackagingSettings]`: `bShareMaterialShaderCode=True` e `bSharedMaterialNativeLibraries=True`.
3. Garanta que `(Projeto)/Build/(Plataforma)/PipelineCaches` esteja vazio se começa do zero.
4. `r.ShaderPipelineCache.Enabled=1`.
5. Empacote o jogo (build de Development para poder usar a linha de comando e o Insights).

*B. Gravação de uso de PSO*
6. Rode o pacote com `-logPSO`. A doc escreve também `-logpso` no teste de cobertura; a doc não diz que é case-insensitive, mas é o comportamento usual de flags da UE `[NV]`. Os arquivos gravados ficam em `Saved/CollectedPSOs` (doc usa o nome `rec.pipelinecache` num passo e `*.rec.upipelinecache` no comando de expansão).
7. Para teste de "primeira vez", use `-clearPSODriverCache` (doc de PSO Precaching e blog da Epic: mostra a experiência do jogador novo ou depois de atualizar o driver).

*C. Telemetria de hitches e misses com tempo* — [doc PSO Precaching](https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine)
8. `r.PSOPrecache.Validation=2` (0 desliga, 1 números agregados leves, 2 rastreio detalhado e log de misses). Requer `r.PSOPrecache.Validation.TrackMinimalPSOs` para estatísticas de "shader-only" e "minimal PSOs".
9. Log de miss: linhas iniciadas por `PSO PRECACHING MISS:` com Type, PSOPrecachingState, Material, VertexFactoryType, MDCStatsCategory, MeshPassName e Shader Hashes. O log do UE tem timestamp por linha (o formato padrão de `Saved/Logs` inclui hora; confirme no seu build `[NV]`).
10. `stat PSOPrecache` mostra grupos (Shader-only, Minimal, Full) e contadores `Missed`, `Untracked`, `Hit`, `Too late`, `Used`, `Precached`.
11. Unreal Insights: timers `PSOPrecache: Missed` e `PSOPrecache: Too Late` na série do frame do jogo. Só corretos com a validação ligada. A [thread do fórum](https://forums.unrealengine.com/t/various-questions-about-pso-precaching-misses/2709328) `[S]` indica que a Epic pede traces com canais default, task e contextswitch para diagnosticar.
12. `r.PSO.RuntimeCreationHitchThreshold` (padrão 20 ms) define o limiar de "hitch de criação em runtime" na doc; verifique no código o que ele registra `[NV]`.
13. Para ter um *trace completo de sequência* (o que a ideia A precisa), inclua instrumentação própria: compile a UE a partir do código-fonte (acesso via GitHub da Epic) e grave `(timestamp, hash do PSO, tipo, material, mesh pass, posição do jogador)` no primeiro uso e na criação de cada PSO. Os pontos de gancho candidatos são o ponto de uso do PSO na RHI e os pontos de coleta do precaching (`FMeshPassProcessor::CollectPSOInitializers`, `IPSOCollector`, citados na doc como pontos de extensão). A escolha exata da função `[NV]`.

*D. Expansão e verificação (opcional, para o cache empacotado)*
14. Copie os `.shk` de `(Projeto)/Saved/Cooked/(Plataforma)/(Projeto)/Metadata/PipelineCaches` para a pasta com os `.rec.upipelinecache`.
15. `Engine\Binaries\Win64\UnrealEditor-Cmd.exe [Projeto] -run=ShaderPipelineCacheTools expand C:\PSOCache\*.rec.upipelinecache C:\PSOCache\*.shk C:\PSOCache\[Prefixo][Projeto][FormatoShader].spc`
16. Coloque o `.spc` em `Build/Windows/PipelineCaches` e empacote de novo; o log deve dizer algo como `Wrote N binary PSOs (graphics: ... compute: ... RT: ...)`; no runtime, `-logpso` deve imprimir `Opened FPipelineCacheFile ... with N entries`, e linhas `Encountered a new graphics PSO` indicam cache incompleto.

*E. Medição de frame time*
17. PresentMon 2.3.1: `PresentMon-2.3.1-x64.exe --process_name <jogo>.exe --output_file trace.csv --timed 600` (flags da [README do console](https://raw.githubusercontent.com/GameTechDev/PresentMon/main/README-ConsoleApplication.md) `[V]`). Coluna de frame time: `MsBetweenPresents`; também `MsBetweenDisplayChange` e `MsUntilDisplayed`. A CSV tem a hora de início da CPU em `CPUStartTime`/`CPUStartQPC`/`CPUStartDateTime` conforme as flags (`--qpc_time`, `--date_time`), o que permite **alinhar o trace de PSO com o hitch** por tempo QPC. Exige o grupo "Performance Log Users" ou admin. O alinhamento entre as duas fontes de relógio é parte do trabalho e deve ser validado `[NV]`.

### 4.2 Jogos comerciais sem código-fonte
- **Fossilize layer** (Vulkan): `FOSSILIZE=1`, `FOSSILIZE_DUMP_PATH=...`; grava `.foz` ao destruir o device. É um *conjunto* de objetos; o README não menciona timestamps `[V]`/`[NV]`, e a ordem de gravação pode existir dentro do arquivo mas não a li.
- **DXVK**: `DXVK_HUD=compiler` mostra compilação; `DXVK_LOG_LEVEL=debug` e `DXVK_LOG_PATH` para logs `[V]`. **VKD3D-Proton**: `VKD3D_DEBUG=trace`, `VKD3D_LOG_FILE` `[V]` (volumosos; verifique o que registram de criação de pipeline `[NV]`).
- **PIX, Nsight, RenderDoc**: servem para capturar frames e inspecionar PSOs por frame; não verifiquei se registram o instante de criação de PSO. `[NV]`.
- **Associar hitches a criações de PSO:** com PresentMon + log/trace de criação de PSO alinhados por QPC é viável em tese; sem código-fonte a dificuldade é obter o log de criação. Em D3D12 isso passa por interceptar `CreateGraphicsPipelineState` (hook); não verifiquei ferramenta pronta `[NV]`.

### 4.3 Datasets públicos
Não encontrei dataset público acadêmico de traces de PSO. Há `.foz` de jogos em coleções de ferramentas de compilador (Mesa shader-db inclui uma seleção de fossils [[repositório](https://gitee.com/mirrors_community_gitlab_freedesktop/shader-db)] `[S]`) e caches por jogo do Steam em `shadercache/<appid>/fozpipelinesv4/` `[S]`. Nenhum tem sequência temporal documentada. **Conclusão: você precisará gerar o seu dataset**, e isso é uma contribuição em si.

### 4.4 Projetos de exemplo da Epic
Todos gratuitos, via Fab ([lista oficial](https://dev.epicgames.com/documentation/unreal-engine/sample-game-projects-for-unreal-engine)) `[V]`: Lyra (jogo multiplayer de exemplo, bom para sessões repetíveis e bots), City Sample (cidade da demo Matrix Awakens; muito conteúdo e travessia, é o melhor para variação de PSOs), Valley of the Ancient (showcase UE5), Electric Dreams (PCG, Substrate), Stack O Bot (atual construído na UE 5.6). A doc diz que os exemplos só aparecem na Fab Library com a versão de motor compatível instalada. Não verifiquei quantos PSOs cada um gera; meça com `stat PSOPrecache`.

---

## Q5. Modelagem

**Modelos-base para adaptar (todos verificados, resumo de busca ou leitura parcial):**
- **Hashemi et al. 2018** (ICML 80, pp. 1919–1928; [PMLR](https://proceedings.mlr.press/v80/hashemi18a.html), [arXiv 1803.02329](https://arxiv.org/abs/1803.02329)) `[V]`: prefetching como classificação sobre um vocabulário discreto grande; usa *deltas* em vez de endereços; LSTM de 2 camadas; **trata o vocabulário grande restringindo a saída aos 50.000 deltas mais frequentes** e a entrada a deltas vistos ao menos 10 vezes; admite que "lidar com deltas raros não é trivial" e cita softmax hierárquico como trabalho futuro; segundo modelo: k-means no espaço de endereços + LSTM multitarefa com pesos compartilhados; avalia precisão@10 e recall@10 contra *stream prefetcher* e GHB PC/DC (SPEC CPU2006 e Google web search). Os números da tabela do apêndice vieram de resumo e não devem ser citados sem checar.
- **Voyager (Shi et al., ASPLOS 2021)** ([DOI](https://www.doi.org/10.1145/3445814.3446752), [Google Research](https://research.google/pubs/a-hierarchical-neural-model-of-data-prefetching/)) `[V]` (resumo): modelo hierárquico que separa página e offset do endereço; reporta cobertura de 79,6% contra 57,9% do ISB e redução de 15–20x no custo computacional e 110–200x no armazenamento em relação a modelos neurais anteriores. A decomposição "página + offset" é análoga a decompor um PSO em (material, mesh pass, vertex factory, estado).
- **Peled, Weiser, Etsion (TACO 2019)** ([ACM](https://dl.acm.org/doi/fullHtml/10.1145/3345000)) `[V]` (resumo): prefetcher neural que correlaciona contexto de programa e de máquina com padrões de acesso, com treino online; speedup médio de 21,3% no SPEC2006. É o modelo para a ideia de **features de contexto**.
- **Braun & Litz, "Understanding Memory Access Patterns for Prefetching"**: usa microbenchmarks e treina LSTMs para ver quais padrões são aprendíveis `[S]`; venue e ano `[NV]`.
- **AppStreamer** (EWSN 2020 segundo o nome do arquivo `[NV]`; [arXiv 2001.08169](https://arxiv.org/abs/2001.08169)) `[V]` (resumo): Cadeia de Markov de tempo contínuo sobre uso de blocos, agnóstica ao jogo, com prefetching agressivo por causa da tolerância de poucas dezenas de ms. É o baseline "clássico" mais honesto para jogos.
- **Web/Cache/GPU:** LSTM de intenção para prefetching web (SAC '23, ICNP 2019 posters) [[arXiv listing/poster](https://icnp19.cs.ucr.edu/proceedings/PostersAndDemos/icnp2019-final13.pdf)] `[S]`; Transformer para páginas de GPU em memória unificada ([arXiv 2203.12672](https://arxiv.org/pdf/2203.12672)) `[S]`; BERT4Cache ([PMC11419663](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11419663/)) `[S]`; SeLeP, que mostra que entradas semânticas superam endereços lógicos em prefetching de banco de dados ([arXiv 2310.14666](https://arxiv.org/html/2310.14666)) `[S]`. Há também um survey recente de prefetching inteligente ([arXiv 2606.09955](https://arxiv.org/pdf/2606.09955)) que apareceu na busca e que **não abri** `[NV]`; é um bom ponto de partida para seguir citações.

**Vocabulário grande e cold start (o ponto metodologicamente mais delicado):**
- Hashemi: truncar a saída ao top-K e ignorar o que é raro; erro garantido para itens fora do vocabulário.
- Proposta de adaptação (hipótese minha, não verificada na literatura de prefetching): representar cada PSO por **atributos** (hash de material, mesh pass, vertex factory, flags de estado) em vez de um id opaco, e prever *atributos* ou fazer *ranking por similaridade* com os candidatos fornecidos pelo precaching da UE. Assim o modelo funciona como **reordenador/priorizador** sobre o superconjunto que o precaching já gera, e o problema de itens nunca vistos some em grande parte, porque o conjunto de candidatos vem do conteúdo do nível, não do histórico. A literatura de recomendação em cold start usa abordagens análogas com conteúdo do item ([survey arXiv 1907.08674](https://arxiv.org/pdf/1907.08674)) `[S]`.

**Features de contexto sugeridas (hipóteses de projeto, não resultados da literatura):** nível/mapa e célula do *World Partition* ou de streaming; posição e direção da câmera (discretizada); velocidade; atores/primitivos visíveis ou em raio; materiais carregados; qualidade de vídeo ativa; eventos de gameplay (arma equipada, habilidade usada); tempo desde o último spawn; últimos K PSOs. Para a Epic, o próprio blog diz que o que determina o conjunto de PSOs é "material, tipo de malha e estado global" `[V]`; as features de câmera/posição são o que o precaching não usa.

---

## Q6. Avaliação

**Métricas de prefetching na literatura:**
- Hashemi: precisão@10 e recall@10 `[V]`.
- Srinath et al. (HPCA 2007, "Feedback Directed Prefetching", pp. 63–74; [PDF CMU](https://users.ece.cmu.edu/~omutlu/pub/srinath_hpca07.pdf)): **acurácia** (fração dos prefetches usados), **pontualidade/timeliness** (a doc trabalha com *lateness*) e **poluição de cache** `[S]` (resumo de busca; a definição exata está na Seção 3 do PDF, `[NV]`). Cobertura (fração das demandas atendidas pelo prefetch) é usada em Voyager `[S]`.
- Baselines típicos: stream, GHB PC/DC (Hashemi), ISB e Domino (Voyager) `[S]`, Markov/n-gram (Hashemi relaciona prefetch a n-gramas), frequência. Para PSO adicione: **precaching da UE sozinho**, **bundled cache** e **"sem nada"** (compila no uso).

**Mapeamento para PSOs (proposta):**
- *Coverage*: % dos primeiros usos de PSO em que o PSO já estava compilado ou em compilação no momento do uso.
- *Timeliness*: dos acertados, % cuja compilação terminou *antes* do uso (o resto é "Too Late", mesma classificação da UE `[V]`).
- *Desperdício (waste)*: compilações disparadas e nunca usadas na janela, e custo de CPU/memória associado. O baseline da Epic é concreto: 30.000 compiladas para ~10.000 usadas no Fortnite `[V]`, ou seja, precisão ≈ 1/3 no sentido de uso por partida.
- *Accuracy@k* para o top-k em horizonte N.
- *Hitches/min* e *tempo total de hitch*, medidos com PresentMon.

**Como medir stutter com confiança:**
- Defina hitch de forma explícita. Não há limiar padronizado; a Epic usa 20 ms como padrão de `r.PSO.RuntimeCreationHitchThreshold` `[V]` (a unidade que mede é a criação do PSO, não o frame). Uma definição possível (proposta): frame com `MsBetweenPresents` > máx(2 x mediana móvel, 33 ms), reportando contagem e duração.
- Percentis 1% e 0,1% *lows* (média dos piores 1% e 0,1% dos frames) são práticas de revisores desde 2014 e ainda são médias, podendo suavizar picos [[GamersNexus](https://gamersnexus.net/gpus-gn-extras-cpus/problem-gpu-benchmarks-reality-vs-numbers-animation-error-methodology-white)] `[S]`; a NVIDIA argumenta que valores absolutos de frame time importam mais que razões ([NVIDIA dev](https://developer.nvidia.com/content/analysing-stutter-%E2%80%93-mining-more-percentiles-0)) `[S]`.
- Controle de ruído: use `-clearPSODriverCache` em todas as rodadas (a Epic recomenda), mesma sessão scriptada (bots ou replay), várias repetições, mesma versão de driver, `-corelimit` e `-processaffinity` para testar em CPUs com muitos núcleos (doc) `[V]`.
- Cuidado: o blog da Epic alerta que PSO não é a única causa de hitch (carga síncrona, spawn, scene capture) `[V]`; separe causas com o Insights.

---

## Q7. Viabilidade

**NNE (Neural Network Engine)** ([doc, UE 5.9](https://dev.epicgames.com/documentation/en-us/unreal-engine/neural-network-engine-overview-in-unreal-engine)) `[V]`:
- API comum para runtimes de rede neural; **Beta** ("use com cautela ao distribuir").
- Interfaces: `INNERuntimeCPU` (tensores em memória da CPU; pode rodar na game thread, como task assíncrona ou em qualquer thread, com responsabilidade de thread-safety do chamador), `INNERuntimeGPU` (tipicamente para uso apenas no editor, segundo a doc) e `INNERuntimeRDG` (inferência dentro do RDG, chamada da render thread).
- Modelos ONNX importados viram assets de dados do modelo. O módulo a adicionar é `NNE`; a doc só mostra `NNERuntimeORTCpu` em código.
- O plugin `NNERuntimeORT` é ONNX Runtime com CPU e DirectML `[S]` (docs de API: [NNERuntimeORT](https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/NNERuntimeORT)); existe runtime OpenVINO da Intel `[S]` ([Intel](https://www.intel.com/content/www/us/en/developer/articles/guide/accelerated-ai-inference-for-unreal-engine-5.html)).

**Orçamento:** o preditor roda numa janela de segundos (não por frame), então a inferência pode rodar de forma assíncrona numa thread de trabalho de CPU a ~1–10 Hz, sem concorrer com a GPU de renderização. Isso é um argumento de projeto; **não encontrei medições publicadas de latência de LSTM pequeno no NNE** `[NV]`. O que precisa de medição sua: latência de inferência por chamada (esperada na faixa de microssegundos a poucos milissegundos para uma LSTM de 2x128, estimativa minha sem fonte) e custo de CPU extra somado ao pool de compilação (`r.pso.PrecompileThreadPoolSize`, padrão de 75% das threads de hardware `[V]`).

**Relatos de integração de ML na UE:** só encontrei a documentação oficial e o artigo da Intel; não encontrei relato de terceiros específico a este caso. Para o prazo do trabalho, **a integração real no motor é opcional**: avaliar offline (replay de traces) já responde às perguntas de pesquisa.

---

## Passo a passo resumido para coletar traces (UE5)

Ver Q4.1 (itens 1–17). Ordem prática para a dupla:
1. Instalar a UE (versão com doc 5.9 ou a que a dupla escolher; registre a versão e o driver).
2. Baixar City Sample e Lyra pela Fab.
3. Empacotar em Development com `r.PSOPrecache.Validation=2` ligado.
4. Rodar com `-clearPSODriverCache -logPSO`, com um script de percurso repetível.
5. Capturar em paralelo Unreal Insights, o log e PresentMon.
6. Alinhar relógios e conferir se o log tem tempo suficiente; se não, partir para a instrumentação própria do item 13.

---

## Riscos e plano B

| Risco | Efeito | Mitigação |
|---|---|---|
| O precaching da UE já cobre quase tudo; o resíduo (misses/late) é minúsculo | O modelo não tem o que melhorar | Medir o resíduo logo na semana 1-2 com `stat PSOPrecache`. Se for desprezível, reformule como estudo comparativo e resultado negativo bem argumentado |
| Não há ordem temporal em `.rec.upipelinecache` | Sem dataset de sequência | Instrumentação própria na UE (requer fonte) ou log de Validation=2 + Insights |
| Sessões scriptadas dão sequências repetitivas (modelo "decora") | Avaliação otimista | Separar treino e teste por sessão e por mapa; testar em rota nova |
| Cold start: PSOs novos em nível não visto | Cobertura baixa | Representação por atributos e reordenação do superconjunto do precaching |
| Hardware/driver variam o resultado | Comparações não reproduzíveis | Fixar driver, `-clearPSODriverCache`, repetições |
| Contra-argumento do Dolphin | Críticos podem dizer que a previsão é inviável | Discutir; mostrar que o espaço da UE é estruturado |
| Tempo (2,5 meses) | Escopo | Usar o recorte 1 ou 2 abaixo |
| Lacuna "não encontrei" pode ser falsa | Perda de originalidade | Busca final em Scholar/ACM/IEEE/Semantic Scholar e no GDC Vault |
| NNE é Beta | Integração instável | Executar o modelo em C++ simples (n-gram/tabela ou LSTM pequena exportada) |

**Plano B:** (1) se os traces da UE forem difíceis, gerar traces de jogos Vulkan/D3D12 via Fossilize/DXVK/VKD3D e prever sequência de pipelines usando só o log (com a limitação de timestamp); (2) se o resíduo for pequeno, transformar o trabalho em *análise de limite superior*: usando o trace real, calcular o ganho máximo possível de um preditor oráculo (e de preditores simples) sobre o precaching, e comparar com LSTM/Transformer.

---

## Recomendações de recorte (≈2,5 meses, dupla)

1. **Avaliação offline em traces reais (recomendado como núcleo).** Gerar traces de 2–3 projetos (City Sample, Lyra) e comparar frequência, n-gram/Markov, LSTM e Transformer em coverage, timeliness@N e waste, sem integrar nada no motor. Cabe com folga.
2. **Foco no resíduo do precaching.** Treinar e avaliar somente sobre eventos `Missed`/`Too Late` (log de validação) e sobre trocas de material em runtime, mostrando o ganho incremental sobre a UE. É o ponto de maior originalidade e o mais defensável.
3. **Simulador de fila de compilação com latência.** Replay do trace por um simulador (latência de compilação amostrada de medições reais) para estimar hitches/min sem tocar no motor, calibrado por uma única validação real com PresentMon.
4. **Cold start com representação por atributos.** Comparar id opaco vs. embedding por atributos (material, pass, vertex factory) em teste com mapa/sessão nunca vistos.
5. **(Só se sobrar tempo)** Integração mínima: LSTM pequena rodando em thread de CPU via NNE ou C++ puro, disparando `PrecachePSOs` por componente, e medir hitches/min.

---

## Lista de fontes por pergunta (resumo)

Q1: [blog Epic](https://www.unrealengine.com/tech-blog/game-engines-and-shader-stuttering-unreal-engines-solution-to-the-problem), [ShaderTransformer](https://dl.acm.org/doi/fullHtml/10.1145/3528233.3530722), [AppStreamer](https://arxiv.org/pdf/2001.08169), [Unity cacheMissCollection](https://docs.unity3d.com/ScriptReference/Rendering.GraphicsStateCollection-cacheMissCollection.html), [Dolphin](https://dolphin-emu.org/blog/2017/07/30/ubershaders/).
Q2: ver links na seção. Q3: Dolphin, PR RPCS3 #8106, guia Cemu. Q4: docs Epic (3 páginas), PresentMon, Fossilize, DXVK, VKD3D-Proton. Q5-6: Hashemi, Voyager, Peled, Srinath, AppStreamer. Q7: doc NNE.
