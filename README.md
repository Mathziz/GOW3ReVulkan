<div align="center">

  <a href="https://github.com/Mathziz/GOW3ReVulkan/releases/latest"><img src="https://img.shields.io/github/v/release/Mathziz/GOW3ReVulkan?label=latest&color=b31b1b" alt="Latest release"></a>

  <p><strong>Camada Nativa de Compatibilidade e Tradução Vulkan para God of War III Remastered</strong><br>Desenvolvida para GPUs antigas de 2 GB (GTX 750 Ti / Maxwell) e hardware moderno Vulkan 1.3+.</p>
<img width="3840" height="2100" alt="download" src="https://github.com/user-attachments/assets/3c9e7cc0-c812-43d0-8cf8-b214995ea82b" />
  <p>
    <a href="https://github.com/Mathziz/GoW3ReVulkan/releases/latest"><img src="https://img.shields.io/github/v/release/Mathziz/GoW3ReVulkan?style=flat-square&label=release&color=b31b1b" alt="Última versão"></a>
    <a href="https://github.com/Mathziz/GoW3ReVulkan/releases"><img src="https://img.shields.io/github/downloads/Mathziz/GoW3ReVulkan/total?style=flat-square&color=1E293B" alt="Downloads"></a>
    <img src="https://img.shields.io/badge/plataforma-Windows%2010%2F11%20%7C%20Linux-1E293B?style=flat-square" alt="Windows 10/11 e Linux">
    <img src="https://img.shields.io/badge/Vulkan-1.3%2B-1E293B?style=flat-square" alt="Vulkan 1.3+">
    <a href="licenses/GPL-2.0-or-later.txt"><img src="https://img.shields.io/badge/licen%C3%A7a-GPL--2.0--or--later-1E293B?style=flat-square" alt="Licença: GPL-2.0-or-later"></a>
  </p>

  <p><a href="#pt-br"><strong>Português (Brasil)</strong></a> &nbsp;&nbsp;&middot;&nbsp;&nbsp; <a href="#english"><strong>English</strong></a></p>

</div>

---

<a id="pt-br"></a>
## Português (Brasil)

### Visão Geral

**GoW3ReVulkan** é uma camada nativa de compatibilidade e tradução Vulkan para Windows e Linux dedicada a **God of War III Remastered** (PS4), construída sobre o [GOW3rehooked](https://github.com/cuesta4/GOW3rehooked) de cuesta4. Enquanto o projeto original exige placas GTX 950 ou superiores—falhando em GPUs mais antigas com `Create Vulkan device failed: -8`—o GoW3ReVulkan desativa requisitos não suportados em tempo de execução e aplica *fallbacks* determinísticos de memória para rodar tanto em hardware antigo quanto em placas modernas.

> [!IMPORTANT]
> **Nenhum arquivo do jogo está incluído neste repositório.** Você precisa da sua própria cópia legal de *God of War III Remastered*, versão europeia (`CUSA01715`) ou americana (`CUSA01623`), atualizada para a versão **1.02**.

### Recursos Atuais (Implementados)

| Recurso | Implementação Técnica |
| --- | --- |
| **Compatibilidade com GPUs Antigas** | Roda na GeForce GTX 750 Ti (Maxwell de 1ª geração) e outras placas sem `sparseResidencyBuffer` ou `samplerFilterMinmax`, eliminando o erro Vulkan `-8`. |
| **Controle de VRAM de 2 GB** | Libera dados de *staging* após o envio à GPU e move texturas inativas para a RAM do sistema próximo ao limite do heap, evitando travamentos nas trocas de cena em placas de 2 GB. |
| **Anti-Aliasing Geométrico (GoW3 AA)** | Lê o buffer de profundidade do jogo para traçar silhuetas reais dos objetos e suavizar bordas (`x1`, `x2`, `x4`) sem borrar texturas, legendas ou o HUD. |
| **Pipeline Gráfico Expandido** | Adiciona controle de resolução de sombras (`Off`, `Low`, `Medium`, `High`), `FXAA`, `CMAA2`, `AMD FSR 1` e `Lanczos 2`. |
| **Teclado, Mouse e Saves Nativos** | Ícones dinâmicos de teclas na tela, esquiva no `Shift Esquerdo`, contador de FPS integrado (`F10`), pré-compilação AOT/Lazy AOT de shaders, **64 slots manuais de save** e importação de saves do **shadPS4** / **SpartanPort**. |

### Roadmap do Próximo Lançamento Oficial (Em Desenvolvimento)

- **Renderizador Adaptativo por GPU (*GPU Tiering*):** Detecção automática no boot da arquitetura da GPU, do orçamento real de VRAM (`VK_EXT_memory_budget`) e do suporte a memória esparsa para calibrar despejo de texturas, ritmo de *staging* e *presets* gráficos iniciais.
- **Menu Unificado de Opções e Diretório `_revulkan_` Limpo:** Reunir gráficos, tela, controles, cheats/patches, gerenciamento de saves e diagnóstico em um único menu por abas, migrando `_rehooked_` para `_revulkan_` com caches e logs separados.
- **Ícones para Múltiplos Controles:** Prompts nativos de **Xbox**, **PlayStation** e **Nintendo Switch** com detecção automática via SDL3.
- **Slider de Nitidez AMD FidelityFX RCAS:** Passe dedicado de *sharpening* adaptativo (`0%`–`100%`) para recuperar detalhes finos em conjunto com `GoW3 AA` ou `FSR 1`.
- **Ferramenta de Benchmark Automático:** Modo de replay determinístico de rota com relatório objetivo (FPS médio, `1%` / `0.1%` lows, percentis de *frametime* `p50`/`p95`/`p99`, pico de VRAM e contagem de *restages*).
- **Estabilidade de Física em Alto FPS (240 Hz+):** Auditoria de `delta_time` e ajustes de *sub-step* no motor para eliminar anomalias em pulos, correntes/tecidos, câmera e QTEs a `120`–`240+` FPS.
- **Hardening do Executável PE:** Transições estritas `W^X` (`PAGE_READWRITE` -> `PAGE_EXECUTE_READ`) e metadados/manifesto PE completos para minimizar falsos positivos no Windows Defender.

<div align="center">
  <a href="https://github.com/Mathziz/GoW3ReVulkan/releases/latest"><img src="assets/download-button.svg" alt="Baixar última versão" width="272" height="55"></a>
  <br><br>
  <img src="assets/screenshots/title-menu.png" alt="Menu inicial" width="84%">
</div>

### GoW3 AA: Anti-Aliasing Baseado na Geometria

Filtros tradicionais de pós-processamento tentam adivinhar bordas pelo contraste de cores, borrando texturas e elementos de interface. O **GoW3 AA** consulta o buffer de profundidade que o próprio jogo calcula para sombras e profundidade de campo, acompanha o contorno real de cada objeto e mistura apenas os pixels de borda.

<div align="center">
  <img src="assets/screenshots/gow3aa-comparison.png" alt="Comparação GoW3 AA" width="88%">
</div>

Medido contra referência *supersampled* 8x8 em superfícies texturizadas do jogo:

| Método de Anti-Aliasing | Erro de Borda *(menor é melhor)* | Características |
| --- | --- | --- |
| Sem Anti-Aliasing | 100% | Serrilhado bruto em silhuetas e reflexos |
| MSAA 2x | 62% | Amostragem 2x por hardware; maior custo de *fillrate* e VRAM |
| **GoW3 AA (x1 / x2 / x4)** | **48%** | Texturas e HUD nítidos; `x4` adiciona suavização extra em correntes, cordas e espinhos |
| MSAA 4x | 37% | Melhor estabilidade em linhas finas sub-pixel; exige 4 GB+ de VRAM em 1440p |

### Início Rápido e Perfis Recomendados

1. Baixe o arquivo ZIP do seu sistema em [Releases](https://github.com/Mathziz/GoW3ReVulkan/releases/latest) (`...-Windows-x86_64.zip` ou `...-Linux-x86_64.zip`).
2. Extraia todo o conteúdo na pasta do jogo, ao lado de `eboot.bin`, substituindo os arquivos existentes ao atualizar.
3. Execute `gow3.exe` (Windows) ou `./gow3.AppImage` (Linux). As primeiras execuções preparam os shaders atrás de uma barra de progresso; depois disso o jogo abre rapidamente.
4. Pressione **F10** durante o jogo para exibir o contador de FPS.

| Classe de GPU | Configuração Recomendada |
| --- | --- |
| **2 GB de VRAM** *(GTX 750 Ti, GTX 950, GTX 1050)* | **1080p** ou **1440p**, MSAA **Off**, Pós-Efeitos **GoW3 AA x4**, Sombras **High** *(use Sombras **Medium** ou **1080p + FSR 1** em monitor 1440p para folga extra)*. |
| **4 GB ou mais de VRAM** *(GPUs dedicadas modernas)* | MSAA **2x** + **GoW3 AA x4**, ou MSAA **4x** para máxima estabilidade em bordas finas como correntes e cordas. |

> [!WARNING]
> Evite **MSAA 4x em 1440p em placas de 2 GB**—os alvos de renderização ultrapassam a VRAM física e podem travar sessões longas.
> **Benchmark de referência (GTX 750 Ti 2 GB + Core i5-6400):** **60 FPS** em 720p e **mediana de ~46 FPS** em 1440p com `MSAA Off` e `GoW3 AA x4`.

### Requisitos do Sistema

| Componente | Especificação Mínima / Suportada |
| --- | --- |
| **Sistema Operacional** | Windows 10 / 11 (x64) ou Linux x86-64 |
| **Processador (CPU)** | Intel Core de 4ª geração (Haswell) ou AMD Ryzen 1000+ (`x86-64-v3`: AVX2, BMI1/2, FMA, F16C, LZCNT, MOVBE). 6+ núcleos recomendados. |
| **GPU NVIDIA** | GeForce GTX 750 Ti (Maxwell 1ª geração) ou superior |
| **GPU AMD** | Radeon RX 5300 (RDNA 1) ou superior *(Vega e Polaris: experimental)* |
| **GPU Intel** | UHD Graphics *(experimental)*; Arc / Xe *(não testado)* |
| **RAM / VRAM** | 16 GB de RAM recomendados · 2 GB de VRAM mínimos (`MSAA Off`/`2x`), 4 GB+ para `MSAA 4x` em 1440p |
| **Driver Vulkan** | Driver atualizado com suporte a Vulkan 1.3 (`depthClipControl`, `pushDescriptor`, `conditionalRendering`). Placas sem `sparseResidencyBuffer` ou `samplerFilterMinmax` usam *fallbacks* automáticos. |
| **Versão do Jogo** | *God of War III Remastered* — `CUSA01715` (Europa) ou `CUSA01623` (América), versão **1.02** |

<details>
<summary><strong>Instalação, Atalhos e Compilação a partir do Código-Fonte</strong></summary>

- **Windows:** Extraia `...-Windows-x86_64.zip` ao lado de `eboot.bin` e execute `gow3.exe` (`gow3_debug.cmd` para diagnóstico com **F9**). Os dados de execução ficam em `_revulkan_/`.
- **Linux:** Extraia `...-Linux-x86_64.zip` ao lado de `eboot.bin` e execute `./gow3.AppImage` (`chmod +x gow3*.AppImage` se necessário, ou `APPIMAGE_EXTRACT_AND_RUN=1 ./gow3.AppImage` sem FUSE).
- **Atalhos:** `Shift Esquerdo` Esquiva · `F10` Contador de FPS · `F11` Tela Cheia · `F8` Recarregar Controles · `F9` Dump de Debug · `Ctrl + Shift + End` Sair.
- **Compilação:** Requer Clang/LLD, C++23 (`libstdc++ 14+` ou MSVC STL), CMake, Ninja, NASM, cabeçalhos Vulkan `1.4.328+`, `glslc`, `shaderc`, `glslang`, `SPIRV-Tools` e `libunwind` (Linux). Consulte [`.github/workflows/windows.yml`](.github/workflows/windows.yml).

</details>

### Créditos e Licença

- **[cuesta4](https://github.com/cuesta4/GOW3rehooked)** — Autor do *GOW3rehooked*, base sobre a qual este projeto foi construído.
- **[SpartanPort](https://github.com/FelipePrado0/SpartanPort)** — Abordagem de execução sem *sparse buffer residency* e referência para os prompts de teclado.
- **[shadPS4](https://github.com/shadps4-emu/shadPS4)** — Kernel Orbis, bibliotecas de sistema e carregador de módulos.
- **kvicken** &amp; **Celogamez** — Patches originais de resolução e jogabilidade.
- **Bibliotecas de Terceiros:** [SDL3](https://github.com/libsdl-org/SDL), [Dear ImGui](https://github.com/ocornut/imgui), [FFmpeg](https://ffmpeg.org), [AMD FidelityFX FSR 1](https://github.com/GPUOpen-Effects/FidelityFX-FSR), [Intel CMAA2](https://github.com/GameTechDev/CMAA2), [shaderc](https://github.com/google/shaderc), [glslang](https://github.com/KhronosGroup/glslang), [SPIRV-Tools](https://github.com/KhronosGroup/SPIRV-Tools), [Zydis](https://github.com/zyantific/zydis), [Xbyak](https://github.com/herumi/xbyak), [xxHash](https://github.com/Cyan4973/xxHash), [Zstandard](https://github.com/facebook/zstd), [fmt](https://github.com/fmtlib/fmt), [magic_enum](https://github.com/Neargye/magic_enum), [stb](https://github.com/nothings/stb), [LibAtrac9](https://github.com/Thealexbarney/LibAtrac9), and [Cinzel](https://github.com/NDISCOVER/Cinzel).

Licenciado sob a **GNU General Public License v2.0 or later** ([`licenses/GPL-2.0-or-later.txt`](licenses/GPL-2.0-or-later.txt)). *God of War* is a trademark of Sony Interactive Entertainment; this project is not affiliated with Sony Interactive Entertainment or Santa Monica Studio and contains no game code or assets.

<div align="right"><a href="#pt-br"><strong>&uarr; Voltar ao topo</strong></a></div>

---

<a id="english"></a>
## English

### Overview

**GoW3ReVulkan** is a native Windows and Linux compatibility and Vulkan translation layer for **God of War III Remastered** (PS4), built upon [GOW3rehooked](https://github.com/cuesta4/GOW3rehooked) by cuesta4. While the upstream project targets GTX 950 and newer architectures—halting on older cards with `Create Vulkan device failed: -8`—GoW3ReVulkan strips unsupported device requirements at runtime and implements deterministic memory fallbacks so the game runs across both legacy and modern GPUs.

> [!IMPORTANT]
> **No game files are distributed in this repository.** You must provide your own legally dumped copy of *God of War III Remastered*, European (`CUSA01715`) or American (`CUSA01623`) release, updated to version **1.02**.

### Current Features (Implemented)

| Feature | Technical Implementation |
| --- | --- |
| **Legacy GPU Compatibility** | Runs on the GeForce GTX 750 Ti (1st-gen Maxwell) and other cards without hardware `sparseResidencyBuffer` or `samplerFilterMinmax`, eliminating Vulkan error `-8`. |
| **2 GB VRAM Residency Control** | Releases staging texture uploads after transfer and spills inactive textures to system RAM near the heap budget, preventing scene-transition freezes on 2 GB cards. |
| **Geometry-Aware Anti-Aliasing (GoW3 AA)** | Reads the game's depth buffer to trace true object silhouettes and blend edges (`x1`, `x2`, `x4`) without blurring textures, subtitles, or the HUD. |
| **Expanded Graphics Pipeline** | Adds configurable shadow map resolution (`Off`, `Low`, `Medium`, `High`), `FXAA`, `CMAA2`, `AMD FSR 1`, and `Lanczos 2` scaling. |
| **Native Keyboard, Mouse & Saves** | Dynamic in-game key prompts, `Left Shift` evade, built-in FPS overlay (`F10`), AOT/Lazy AOT shader pre-compilation, **64 manual save slots**, and save import from **shadPS4** / **SpartanPort**. |

### Upcoming Official Release Roadmap (In Development)

- **Adaptive GPU Tiering:** Automatic boot-time detection of GPU architecture, real physical VRAM budget (`VK_EXT_memory_budget`), and sparse memory support to dynamically calibrate texture eviction thresholds, staging cadence, and recommended graphics presets.
- **Unified Settings Menu & Clean `_revulkan_` Directory:** Consolidating graphics, display, controls, cheats/patches, save tools, and diagnostics into a single tabbed menu, migrating `_rehooked_` to `_revulkan_`, and isolating caches/logs cleanly.
- **Multi-Controller Icon Atlases:** Native **Xbox**, **PlayStation**, and **Nintendo Switch** button prompts with automatic controller detection via SDL3.
- **AMD FidelityFX RCAS Sharpening Slider:** Dedicated contrast-adaptive sharpening pass (`0%`–`100%`) to restore crisp surface detail alongside `GoW3 AA` or `FSR 1`.
- **Deterministic Auto-Benchmark Tool:** Built-in route replay mode outputting average FPS, `1%` / `0.1%` lows, `p50`/`p95`/`p99` frametimes, peak VRAM usage, and restage count.
- **High-FPS Physics Stability (240 Hz+):** Engine `delta_time` audit and sub-step fixes to eliminate jump, cloth/chain, camera, and QTE anomalies at `120`–`240+` FPS.
- **PE Binary Hardening:** Strict `W^X` (`PAGE_READWRITE` -> `PAGE_EXECUTE_READ`) memory transitions and complete Windows PE manifest/version metadata to minimize false-positive antivirus alerts.

<div align="center">
  <a href="https://github.com/Mathziz/GoW3ReVulkan/releases/latest"><img src="assets/download-button.svg" alt="Download latest release" width="272" height="55"></a>
  <br><br>
  <img src="assets/screenshots/title-menu.png" alt="Title menu" width="84%">
</div>

### GoW3 AA: Geometry-Driven Anti-Aliasing

Post-process filters infer edges from color contrast, softening textures and UI elements. **GoW3 AA** reads the depth buffer that the game already generates for shadows and depth of field, traces true geometric silhouettes, and computes sub-pixel coverage along object borders.

<div align="center">
  <img src="assets/screenshots/gow3aa-comparison.png" alt="GoW3 AA comparison" width="88%">
</div>

Measured against an 8x8 supersampled reference on textured surfaces:

| Anti-Aliasing Mode | Edge Error *(lower is better)* | Characteristics |
| --- | --- | --- |
| No Anti-Aliasing | 100% | Raw aliasing on silhouettes and specular edges |
| MSAA 2x | 62% | Hardware 2-sample coverage; higher fillrate and VRAM cost |
| **GoW3 AA (x1 / x2 / x4)** | **48%** | Sharp textures and HUD; `x4` adds extra smoothing on chains, ropes, and spikes |
| MSAA 4x | 37% | Best sub-pixel thin-line stability; requires 4 GB+ VRAM at 1440p |

### Quick Start & Recommended Profiles

1. Download the archive for your OS from [Releases](https://github.com/Mathziz/GoW3ReVulkan/releases/latest) (`...-Windows-x86_64.zip` or `...-Linux-x86_64.zip`).
2. Extract all files into your game directory alongside `eboot.bin`, overwriting existing files if updating.
3. Launch `gow3.exe` (Windows) or `./gow3.AppImage` (Linux). Initial boots compile shaders behind a progress screen; subsequent launches start immediately.
4. Press **F10** in-game to toggle the frame-rate counter.

| GPU Class | Recommended Configuration |
| --- | --- |
| **2 GB VRAM** *(GTX 750 Ti, GTX 950, GTX 1050)* | **1080p** or **1440p**, MSAA **Off**, Post Effects **GoW3 AA x4**, Shadows **High** *(use Shadows **Medium** or **1080p + FSR 1** on a 1440p monitor for extra headroom)*. |
| **4 GB+ VRAM** *(Modern discrete GPUs)* | MSAA **2x** + **GoW3 AA x4**, or MSAA **4x** for maximum sub-pixel edge stability on chains and ropes. |

> [!WARNING]
> Avoid **MSAA 4x at 1440p on 2 GB graphics cards**—the render targets exceed physical VRAM capacity and can stall long sessions.
> **Reference benchmark (GTX 750 Ti 2 GB + Core i5-6400):** **60 FPS** at 720p and **~46 FPS median** at 1440p with `MSAA Off` and `GoW3 AA x4`.

### System Requirements

| Component | Minimum / Supported Specification |
| --- | --- |
| **OS** | Windows 10 / 11 (x64) or Linux x86-64 |
| **CPU** | Intel 4th-Gen Core (Haswell) or AMD Ryzen 1000+ (`x86-64-v3`: AVX2, BMI1/2, FMA, F16C, LZCNT, MOVBE). 6+ cores recommended. |
| **NVIDIA GPU** | GeForce GTX 750 Ti (Maxwell 1st Gen) or newer |
| **AMD GPU** | Radeon RX 5300 (RDNA 1) or newer *(Vega and Polaris: experimental)* |
| **Intel GPU** | UHD Graphics *(experimental)*; Arc / Xe *(untested)* |
| **System RAM / VRAM** | 16 GB RAM recommended · 2 GB VRAM minimum (`MSAA Off`/`2x`), 4 GB+ for `MSAA 4x` at 1440p |
| **Vulkan Runtime** | Up-to-date driver supporting Vulkan 1.3 (`depthClipControl`, `pushDescriptor`, `conditionalRendering`). Missing `sparseResidencyBuffer` or `samplerFilterMinmax` features fall back automatically. |
| **Game Build** | *God of War III Remastered* — `CUSA01715` (EU) or `CUSA01623` (US), version **1.02** |

<details>
<summary><strong>Installation, Shortcuts &amp; Building from Source</strong></summary>

- **Windows:** Extract `...-Windows-x86_64.zip` next to `eboot.bin` and run `gow3.exe` (`gow3_debug.cmd` for diagnostic dumps with **F9**). Runtime data lives in `_revulkan_/`.
- **Linux:** Extract `...-Linux-x86_64.zip` next to `eboot.bin` and run `./gow3.AppImage` (`chmod +x gow3*.AppImage` if needed, or `APPIMAGE_EXTRACT_AND_RUN=1 ./gow3.AppImage` without FUSE).
- **Shortcuts:** `Left Shift` Evade · `F10` FPS Counter · `F11` Fullscreen · `F8` Reload Controls · `F9` Debug Dump (in debug launcher) · `Ctrl + Shift + End` Quit.
- **Building from Source:** Requires Clang/LLD, C++23 (`libstdc++ 14+` or MSVC STL), CMake, Ninja, NASM, Vulkan headers `1.4.328+`, `glslc`, `shaderc`, `glslang`, `SPIRV-Tools`, and `libunwind` (Linux). See [`.github/workflows/windows.yml`](.github/workflows/windows.yml).

</details>

### Credits & License

- **[cuesta4](https://github.com/cuesta4/GOW3rehooked)** — Author of *GOW3rehooked*, on which this project is built.
- **[SpartanPort](https://github.com/FelipePrado0/SpartanPort)** — Non-sparse residency execution approach and keyboard prompt design.
- **[shadPS4](https://github.com/shadps4-emu/shadPS4)** — Orbis kernel, system libraries, and ELF/module loader foundation.
- **kvicken** &amp; **Celogamez** — Original resolution and gameplay patches.
- **Third-Party Libraries:** [SDL3](https://github.com/libsdl-org/SDL), [Dear ImGui](https://github.com/ocornut/imgui), [FFmpeg](https://ffmpeg.org), [AMD FidelityFX FSR 1](https://github.com/GPUOpen-Effects/FidelityFX-FSR), [Intel CMAA2](https://github.com/GameTechDev/CMAA2), [shaderc](https://github.com/google/shaderc), [glslang](https://github.com/KhronosGroup/glslang), [SPIRV-Tools](https://github.com/KhronosGroup/SPIRV-Tools), [Zydis](https://github.com/zyantific/zydis), [Xbyak](https://github.com/herumi/xbyak), [xxHash](https://github.com/Cyan4973/xxHash), [Zstandard](https://github.com/facebook/zstd), [fmt](https://github.com/fmtlib/fmt), [magic_enum](https://github.com/Neargye/magic_enum), [stb](https://github.com/nothings/stb), [LibAtrac9](https://github.com/Thealexbarney/LibAtrac9), and [Cinzel](https://github.com/NDISCOVER/Cinzel).

Licensed under the **GNU General Public License v2.0 or later** ([`licenses/GPL-2.0-or-later.txt`](licenses/GPL-2.0-or-later.txt)). *God of War* is a trademark of Sony Interactive Entertainment; this project is not affiliated with Sony Interactive Entertainment or Santa Monica Studio and contains no game code or assets.

<div align="right"><a href="#pt-br"><strong>&uarr; Voltar ao topo / Back to top</strong></a></div>
