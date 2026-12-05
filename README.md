# 🎛️ Zimous VST3 Audio Plugins Suite

![Platform](https://img.shields.io/badge/Platform-Windows-blue?style=for-the-badge&logo=windows)
![Format](https://img.shields.io/badge/Format-VST3-green?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B)
![Framework](https://img.shields.io/badge/Framework-JUCE-orange?style=for-the-badge)

Coleção de plugins de áudio **VST3** desenvolvidos em **C++** com o framework **JUCE** e **CMake**. Focados em mistura, espacialização, dinâmica, saturação/transformadores e conforto psicoacústico para produção musical e pós-produção.

> ⚠️ **Status de Compatibilidade:**
> * 🖥️ **Atualmente:** Apenas para **Windows** (arquivos compactados em `.rar`).
> * 🍎 **Em breve:** Versão para **macOS**.
> * 🎚️ **Formato:** Exclusivamente **VST3**.

---

## 📦 Plugins Incluídos

### 1. Zimous UnfairKid 🎚️
* **Categoria:** Compressor / Dinâmica com estágios analógicos.
* **Descrição:** Compressor com caráter analógico, estágios de transformador e *oversampling* integrado (com modos para mistura em tempo real e maior qualidade no *export*), concebido para dar densidade e controlo dinâmico sem perder musicalidade.

### 2. StageNodeSystem (`ZS Spatial Node` & `ZS Acoustic Stage`) 🌌
* **Categoria:** Espacialização e Palco Acústico.
* **Descrição:** Sistema composto por dois módulos complementares para trabalhar profundidade, posicionamento espacial e sensação de espaço/palco na mistura, ajudando a separar planos sonoros com clareza.

### 3. ARDOWHERE 🎸
* **Categoria:** Processamento analógico / Caráter e modelação.
* **Descrição:** Plugin focado em modelação de caráter e cor sonora com interface temática personalizada e otimizações de desempenho para sessões de mistura.

### 4. Zimous Psico Comfort 🧠
* **Categoria:** Psicoacústica / Conforto auditivo.
* **Descrição:** Ferramenta orientada para o conforto psicoacústico e equilíbrio de escuta, ajudando a reduzir fadiga auditiva e asperezas durante sessões prolongadas ou na fase de mistura/masterização.

### 5. Zimo Stage (M/S) ↔️
* **Categoria:** Processamento Mid/Side (M/S).
* **Descrição:** Processador/emulador Mid/Side pensado para resolver conflitos de frequência e espaço entre o centro (*Mid*) e as laterais (*Side*), preservando a intenção estética da mistura.

### 6. Multi-Bus Summing Mixer (Zimous Sum in G) 🔊
* **Categoria:** *Summing* / Bus de mistura.
* **Descrição:** Plugin de *summing* para aglutinar e somar barramentos/canais com caráter e coesão de mistura.

### 7. Compressor Estilo Fairchild 🚧 *(Em Desenvolvimento)*
* **Categoria:** Dinâmica / Emulação valvulada clássica.
* **Descrição:** Projeto de compressor inspirado na arquitetura clássica tipo Fairchild, focado em suavidade, resposta dinâmica orgânica e calor harmónico.

---

## 🛠️ Tecnologias e Arquitetura

* **Linguagem:** C++
* **Framework:** JUCE
* **Build System:** CMake
* **Formato Principal:** VST3
* **Destaques Técnicos:** *Oversampling* configurável (menor latência/consumo na mistura ao vivo e maior sobreamostragem para *render*/*export*) e otimização de CPU para uso prático em DAW.

---

## 💻 Instalação (Windows / VST3)

Como os arquivos estão em formato `.rar`, siga os passos abaixo:

1. Faça o download do arquivo `.rar` do plugin desejado.
2. Extraia o conteúdo usando um descompactador (como **WinRAR** ou **7-Zip**).
3. Copie a pasta/ficheiro `.vst3` extraído para o diretório padrão de VST3 do seu sistema:
   * `C:\Program Files\Common Files\VST3`
4. Abra a sua DAW (ex.: Reaper, FL Studio, Ableton) e faça um *rescan* aos plugins para que ele apareça na lista.

---

## 🚀 Roadmap / Próximas Atualizações

- [x] Lançamento da versão inicial (Windows / VST3)
- [x] *Zimous UnfairKid*, *ZS Spatial Node*, *ARDOWHERE*, *Zimo Stage*, *Multi-Bus Summing Mixer* e *Zimous Psico Comfort* prontos a usar.
- [ ] Finalização do **Compressor estilo Fairchild**.
- [ ] Lançamento da versão para **macOS**.
- [ ] Migração dos arquivos de `.rar` para `.zip` (para facilitar a extração nativa no Windows).

---

## 🤝 Feedback e Suporte

Desenvolvido por **Zimous** com foco prático em fluxo de trabalho real de estúdio, clareza na mistura e resposta musical. 

Encontrou algum *bug*? Tem alguma sugestão de melhoria? 
Sinta-se à vontade para abrir uma **[Issue](https://github.com/seu-usuario/seu-repositorio/issues)** ou entrar em contacto. O feedback de testes é sempre muito bem-vindo!

---
*Feito com ☕ e C++ por Zimous.*
