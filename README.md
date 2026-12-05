# 🎛️ ZIMOUS AUDIO PLUGINS — Independent Audio Engineering

![Status](https://img.shields.io/badge/Release-Open_Beta-orange?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-blue?style=for-the-badge&logo=windows)
![Format](https://img.shields.io/badge/Format-VST3-green?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B)
![Framework](https://img.shields.io/badge/Framework-JUCE-red?style=for-the-badge)

Ferramentas de áudio de nível profissional desenvolvidas em **C++** e **JUCE**, criadas para explorar novas abordagens à mistura, dinâmica, espacialização e processamento sonoro.

O objetivo da **Zimous** é construir ferramentas práticas para o fluxo de trabalho real de estúdio, focadas na clareza da mistura e na resposta musical.

> ⚠️ **AVISO DE OPEN BETA**
> Este é o primeiro lançamento público. Embora os plugins tenham sido testados, podem existir comportamentos inesperados dependendo da sua DAW ou sistema. **A sua participação e feedback são fundamentais para a evolução destes projetos.**

---

## 📋 Compatibilidade e Requisitos

*   **Sistema Operativo:** 🖥️ **Apenas Windows** (Versão macOS em desenvolvimento).
*   **Formato:** Exclusivamente **VST3**.
*   **Instalação:** Os ficheiros estão compactados em `.rar`. É necessário um descompactador (WinRAR, 7-Zip).

---

## 📦 Plugins e Estado de Desenvolvimento

| Plugin | Categoria | Estado |
| :--- | :--- | :--- |
| **Zimous UnfairKid** | Compressor / Dinâmica | 🟢 **Estável** |
| **StageNodeSystem** (`ZS Spatial Node` & `ZS Acoustic Stage`) | Espacialização / Palco | 🟢 **Estável** |
| **ARDOWHERE** | Processamento Analógico / Caráter | 🟢 **Estável** |
| **Zimous Psico Comfort** | Psicoacústica / Conforto | 🟢 **Estável** |
| **Zimo Stage (M/S)** | Processamento Mid/Side | 🟢 **Estável** |
| **Multi-Bus Summing Mixer** | *Summing* / Bus de Mistura | 🟢 **Estável** |
| **Compressor Estilo Fairchild** | Dinâmica / Emulação Valvulada | 🟡 **Em Desenvolvimento** |

### Detalhes dos Plugins

*   **Zimous UnfairKid:** Compressor com caráter analógico, estágios de transformador e *oversampling* integrado (modos para mistura em tempo real e maior qualidade no *export*).
*   **StageNodeSystem:** Sistema de dois módulos para trabalhar profundidade, posicionamento espacial e sensação de palco, separando planos sonoros com clareza.
*   **ARDOWHERE:** Modelação de caráter e cor sonora com interface temática e otimizações de desempenho.
*   **Zimous Psico Comfort:** Focado no conforto psicoacústico e equilíbrio de escuta, reduzindo a fadiga auditiva em sessões prolongadas.
*   **Zimo Stage (M/S):** Resolve conflitos de frequência e espaço entre o centro (*Mid*) e as laterais (*Side*).
*   **Multi-Bus Summing Mixer:** Aglutina e soma barramentos com caráter e coesão de mistura.
*   **Compressor Estilo Fairchild:** Inspirado na arquitetura clássica, focado em suavidade e calor harmónico.

---

## 💻 Instalação (Windows / VST3)

1. Faça o download do ficheiro `.rar` do plugin pretendido na secção de [Releases](https://github.com/zimous12m-tech/Zimous_audio_plugins/releases) (ou na página principal).
2. Extraia o ficheiro `.rar` usando o WinRAR ou 7-Zip.
3. Copie a pasta/ficheiro `.vst3` para o diretório padrão de VST3 do seu sistema:
   * `C:\Program Files\Common Files\VST3`
4. Abra a sua DAW (Reaper, Ableton, FL Studio, etc.) e faça um *rescan* de plugins.

---

## 🛠️ Tecnologias e Arquitetura

*   **Linguagem:** C++
*   **Framework:** JUCE
*   **Build System:** CMake
*   **Destaques Técnicos:** *Oversampling* configurável (menor latência na mistura ao vivo e maior sobreamostragem para *render*/*export*) e otimização de CPU para uso prático em DAW.

---

## 📝 Histórico de Atualizações (Changelog)

*   **v1.0.0 (Open Beta) - [Data Atual]**
    *   Lançamento público inicial da suite.
    *   Inclusão dos plugins estáveis (UnfairKid, StageNodeSystem, ARDOWHERE, Psico Comfort, Zimo Stage, Summing Mixer).
    *   Disponibilização do protótipo do Compressor Fairchild para testes.

*(Nota: À medida que atualizar os plugins, adicione novas linhas aqui para gerar confiança nos utilizadores).*

---

## 🐛 Feedback e Suporte (Ajuda a melhorar a Zimous!)

Este é um projeto independente e o teu feedback é o que dita o seu futuro.

*   **Encontraste um Bug?** Por favor, abre uma [Issue](https://github.com/zimous12m-tech/Zimous_audio_plugins/issues) detalhando a tua DAW, sistema operativo e o problema.
*   **Tens sugestões de melhorias?** Podes usar as *Issues* ou entrar em contacto.
*   **Testaste noutra DAW?** Partilha a tua experiência!

**Contacto Direto:** [Adicionar o teu email ou link para redes sociais, ex: Instagram/X]

---
*Desenvolvido por Zimous. Focado em fluxo de trabalho real, clareza e resposta musical.*
