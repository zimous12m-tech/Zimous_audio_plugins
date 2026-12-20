# 🎛️ ZIMOUS AUDIO PLUGINS — Independent Audio Engineering

![Status](https://img.shields.io/badge/Release-Open_Beta-orange?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-blue?style=for-the-badge&logo=windows)
![Format](https://img.shields.io/badge/Format-VST3-green?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B)
![Framework](https://img.shields.io/badge/Framework-JUCE-red?style=for-the-badge)

Ferramentas de áudio de nível profissional desenvolvidas em **C++** e **JUCE**, criadas para explorar novas abordagens à mistura, dinâmica, espacialização, finalização e processamento sonoro.

O objetivo da **Zimous** é construir ferramentas práticas para o fluxo de trabalho real de estúdio, focadas na clareza da mistura e na resposta musical.

> ⚠️ **AVISO DE OPEN BETA**
> Este é o primeiro lançamento público. Embora os plugins tenham sido testados, podem existir comportamentos inesperados dependendo da sua DAW ou sistema. **A sua participação e feedback são fundamentais para a evolução destes projetos.**

---

## 📋 Compatibilidade e Requisitos

-   **Sistema Operativo:** 🖥️ **Apenas Windows** (Versão macOS em desenvolvimento).
-   **Formato:** Exclusivamente **VST3**.
-   **Instalação:** Os ficheiros estão compactados em `.rar`. É necessário um descompactador (WinRAR, 7-Zip).

---

## 📦 Plugins, Downloads e Manuais do Utilizador

| Interface | Plugin | Categoria | Download (.rar / VST3) | Manual do Utilizador (PDF) | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <img src="img/img_ehcu_bom.png" width="160" alt="EhCu_Bom" /> | **EhCu_Bom** | EQ 8 Bandas / Dynamic EQ / Multiband / Harmónicos | [Download .rar](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/EhCu_Bom.vst3.rar) | [Manual PDF](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/manuals/EhCu_Bom%20Manual%20do%20Utilizador.pdf) | 🟢 **Estável** |
| <img src="img/img_d_ass_r.png" width="160" alt="Zimous D-ass-R" /> | **Zimous D-ass-R** | Limpeza Vocal / De-Ess, De-Hum, De-Click & EQ Harmónico | [Download .rar](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/Zimous%20D-ass-R.vst3.rar) | [Manual PDF](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/manuals/Manual%20do%20Utilizador%20-%20Zimous%20D-ass-R.pdf) | 🟢 **Estável** |
| <img src="img/img_tape.png" width="160" alt="ZIMOUS TAPE" /> | **ZIMOUS TAPE** | Saturação / Fita Magnética | [Download .rar](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/ZIMOUS%20TAPE.vst3.rar) | [Manual PDF](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/manuals/ZIMOUS%20TAPE%20%E2%80%94%20Manual%20do%20Utilizador.pdf) | 🟢 **Estável** |
| <img src="img/img_unfairkid.png" width="160" alt="Zimous_unfairKid" /> | **Zimous_unfairKid** | Compressor Vari-Mu / Dinâmica | [Download .rar](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/Zimous_unfairKid.vst3.rar) | [Manual PDF](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/manuals/Manual%20de%20Utilizador%20%E2%80%94%20Zimous_unfairKid.pdf) | 🟢 **Estável** |
| <img src="img/img_sum_in_g.png" width="160" alt="Zimous Sum in G" /> | **Zimous Sum in G** | *Summing* Híbrido de 8 Nós | [Download .rar](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/Zimous%20Sum%20in%20G.vst3.rar) | [Manual PDF](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/manuals/Manual%20do%20Utilizador%20%E2%80%94%20Zimous%20Sum%20in%20G.pdf) | 🟢 **Estável** |
| <img src="img/img_stage.png" width="160" alt="Zimous Stage" /> | **Zimous Stage** | Análise Multi-Pista & Correção | [Download .rar](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/Zimous%20Stage.vst3.rar) | [Manual PDF](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/manuals/Manual%20de%20Utilizador%20%E2%80%94%20Zimous%20Stage.pdf) | 🟢 **Estável** |
| <img src="img/img_psico_comfort.png" width="160" alt="Zimous Psico Comfort" /> | **Zimous Psico Comfort** | Psicoacústica / Conforto | [Download .rar](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/Zimous%20Psico%20Comfort.vst3.rar) | [Manual PDF](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/manuals/Manual%20do%20Utilizador%20%E2%80%94%20Zimous%20Psico%20Comfort.pdf) | 🟢 **Estável** |
| <img src="img/img_ardowhere.png" width="160" alt="ARDOWHERE" /> | **ARDOWHERE** | Canal Analógico Híbrido / Caráter | [Download .rar](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/ARDOWHERE.vst3.rar) | [Manual PDF](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/manuals/ARDOWHERE%20-%20Manual%20do%20Utilizador.pdf) | 🟢 **Estável** |
| <img src="img/zs_stage.png" width="80" alt="ZS Stage" /> <img src="img/zs_node.png" width="80" alt="ZS Node" /> | **ZS Stage / Spatial Node** *(1 plugin · 2 instâncias)* | Orquestração Espacial & Palco XY | [Stage .rar](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/ZS%20Acoustic%20Stage.vst3.rar) · [Node .rar](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/ZS%20Spatial%20Node.vst3.rar) | [Manual PDF](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/manuals/ZS%20Acoustic%20Stage%20v0.1.0%20%E2%80%94%20Manual%20do%20Utilizador.pdf) | 🟢 **Estável** |
| <img src="img/img_dual_dynamics.png" width="160" alt="Zimous Dual Dynamics" /> | **Zimous Dual Dynamics** | Dinâmica Dupla (Optical + Discrete) | [Download .rar](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/Zimous%20Dual%20Dynamics.rar) | [Manual PDF](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/manuals/Zimous%20Dual%20Dynamics%20%E2%80%94%20User%20Manual.pdf) | 🟢 **Estável** |
| <img src="img/img_ultimate_limiter.png" width="160" alt="Zimous Ultimate Limiter" /> | **Zimous Ultimate Limiter** | Limiter & Finalizador Híbrido (Master) | [Download .rar](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/Zimous%20Ultimate%20Limiter.vst3.rar) | [Manual PDF](https://github.com/zimous12m-tech/Zimous_audio_plugins/raw/main/manuals/Zimous%20Ultimate%20Limiter%20%E2%80%94%20Manual%20do%20Utilizador.pdf) | 🟡 **Beta / Fase 8** |

### Detalhes dos Plugins

-   **EhCu_Bom:** Equalizador paramétrico de 8 bandas com analisador FFT e curva interativa, modos de fase (`Zero Latency`, `Minimum Phase`, `Natural Phase`, `Linear Phase`), modos estéreo (`Stereo`, `MidSide`, `DualMono`), `Sidechain` interno/externo, `Dynamic EQ`, `Multiband`, saturação harmónica `Harmonic EQ (H1–H5)`, monitorização `Isolation / Monitor` (`Isolated` ou `Delta`), `Master` e *oversampling* (`Off`, `2x`, `4x`, `8x`).
-   **Zimous D-ass-R:** Processador integrado com cadeia interna `De-Click` → `De-Hum` (`Auto` / `50 Hz` / `60 Hz`) → `Harmonic f0 Nasal EQ` (com deteção de fundamental e `HOLD f0`) → `De-Ess & Pain` (`SIBILANCE`, `PAIN 2-5K` e `THRESH`), medição VU (`0 VU = -18 dBFS`), medidor `REDUC dB` e *oversampling* até 8x.
-   **ZIMOUS TAPE:** Emulação de gravação magnética em seis estágios (`RecordHead`, histerese magnética, `PlaybackHead`, transporte de fita, ruído magnético e saída) com velocidades `15 IPS` (bronze), `30 IPS` (prata) e `45 IPS` (grafite), controlos de `INPUT`, `SAT`, `MIX`, `OUTPUT` e *oversampling* até 8x.
-   **Zimous_unfairKid:** Compressor/limitador estilo Vari-Mu com deteção híbrida pico/RMS, filtro de sidechain a 95 Hz, constantes temporais (incluindo modos `Prog`), saturação Tape/Tube e *oversampling* até 16x.
-   **Zimous Sum in G:** Somador analógico híbrido de 8 nós (`16-in / 2-out`) com controlo individual por grupo, VU calibrado a $0\text{ VU} = -18\text{ dBFS}$, modo `Reference` para comparação limpa e *oversampling* até 8x.
-   **Zimous Stage:** Monitorização multi-pista, deteção de conflitos e mascaramento, tabela de hierarquia por pista, modos Assistido/Autónomo, correção dinâmica/espectral/estéreo e *oversampling* em tempo real e offline.
-   **Zimous Psico Comfort:** Analisa tensões psicoacústicas em 5 bandas (`B1` a `B5`, de 45 Hz a 3,8 kHz) com `Auto EQ` multibandas suave, indicadores `Pre` e `Post` comfort index e *oversampling* até 4x.
-   **ARDOWHERE:** *Channel strip* analógico híbrido com percursos `Mic`/`Line`, seleção de impedância (`150R`, `600R`, `2k`), calibração automática por RMS (`AUTO dB` e `RE-CAL`), vozes `Velvet`/`Bite`, `Drive`, `Organic L/R`, `Noise Floor` e *oversampling* até 4x.
-   **ZS Stage / Spatial Node (1 plugin · 2 instâncias):** Plugin único com duas instâncias ligadas pela mesma sessão — o **ZS Spatial Node** nas pistas (envia posição e nível) e o **ZS Acoustic Stage** (palco XY, organização por estilo, bloqueio manual `[MAN]`, `Room Size` e `Room Mix`).
-   **Zimous Dual Dynamics:** Dois estágios de compressão em série (`Optical` e `Discrete` classe A) com comutação de ordem, modo Stereo ou `Mid/Side`, transformadores (`Nickel`, `Iron`, `Steel`), `Drive`, `Valve` e *oversampling*.
-   **Zimous Ultimate Limiter:** Limiter e finalizador híbrido (Fase 8) com `INPUT`, `THRESHOLD`, `CEILING`, `TP CEILING`, `OUTPUT`, modos `SOFT`/`MODERATE`/`AGGRESSIVE`, `Auto Gain`, *oversampling* até 8x, alerta `ISP` e quatro blocos modulares: **Spectral** (`AMOUNT`, `TILT`, `DEHARSH` ~3,2 kHz), **Analog** (`DRIVE`, `WARMTH`, `TRANSFORMER`, `MIX`), **Clipper** (`TANH`, `CUBIC`, `QUINTIC`, `SOFTNESS`) e **Envelope** (`ATTACK`, `RELEASE`, `KNEE`).

---

## 💻 Instalação (Windows / VST3)

1. Faça o download do ficheiro `.rar` do plugin pretendido na tabela acima ou na secção de [Releases](https://github.com/zimous12m-tech/Zimous_audio_plugins/releases).
2. Extraia o ficheiro `.rar` usando o WinRAR ou 7-Zip.
3. Copie a pasta/ficheiro `.vst3` para o diretório padrão de VST3 do seu sistema:
    - `C:\Program Files\Common Files\VST3`
4. Abra a sua DAW (Reaper, Ableton, FL Studio, etc.) e faça um *rescan* de plugins.

---

## 🛠️ Tecnologias e Arquitetura

-   **Linguagem:** C++
-   **Framework:** JUCE
-   **Build System:** CMake
-   **Destaques Técnicos:** *Oversampling* configurável (menor latência na mistura ao vivo e maior sobreamostragem para *render*/*export*) e otimização de CPU para uso prático em DAW.

---

## 📝 Histórico de Atualizações (Changelog)

-   **2026-12-18 — Zimous Ultimate Limiter (Fase 8)**
    -   Adição do pacote `.rar` e entrada na suíte para o **Zimous Ultimate Limiter** (Windows / VST3).
-   **v1.0.0 (Open Beta)**
    -   Lançamento público inicial da suite com pacotes `.rar` e manuais do utilizador em PDF.
    -   Inclusão dos plugins estáveis (`EhCu_Bom`, `Zimous D-ass-R`, `ZIMOUS TAPE`, `Zimous_unfairKid`, `Zimous Sum in G`, `Zimous Stage`, `Zimous Psico Comfort`, `ARDOWHERE`, `ZS Stage / Spatial Node` e `Zimous Dual Dynamics`).

---

## 🐛 Feedback e Suporte (Ajuda a melhorar a Zimous!)

Este é um projeto independente e o teu feedback é o que dita o seu futuro.

-   **Encontraste um Bug?** Por favor, abre uma [Issue](https://github.com/zimous12m-tech/Zimous_audio_plugins/issues) detalhando a tua DAW, sistema operativo e o problema.
-   **Tens sugestões de melhorias?** Podes usar as *Issues* ou entrar em contacto.
-   **Testaste noutra DAW?** Partilha a tua experiência!

**Contacto Direto:** [Adicionar o teu email ou link para redes sociais, ex: Instagram/X]

---
*Desenvolvido por Zimous. Focado em fluxo de trabalho real, clareza e resposta musical.*
