<div align="center">

# ⚡ CoreClear — Systems Booster

**Otimizador de Sistemas, Limpeza Inteligente e Monitoramento de Hardware em Tempo Real para Windows 10/11**  
*All-in-One System Optimizer, Smart Cleaner & Real-Time Hardware Monitor for Windows 10/11*

[![Versão](https://img.shields.io/badge/Version-1.4.0-38BDF8?style=for-the-badge)](../../releases)
[![Plataforma](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D4?style=for-the-badge&logo=windows11&logoColor=white)](../../releases)
[![Tecnologia](https://img.shields.io/badge/.NET%209.0-Fluent%20Design%20Mica-818CF8?style=for-the-badge&logo=dotnet&logoColor=white)](../../releases)
[![Licença](https://img.shields.io/badge/License-Proprietary%20Freeware-34D399?style=for-the-badge)](./LICENSE)

Desenvolvido por / Developed by **[Hugo de O. Silva](https://instagram.com/hugo.xpak)** • **HSoft**

🇧🇷 [Português](#-português) • 🇺🇸 [English](#-english) • [📥 Download (Releases)](../../releases/latest) • [📄 License](./LICENSE)

</div>

---

# 🇧🇷 Português

## 🎯 Objetivo & Identidade Visual

O **CoreClear** nasceu com o objetivo de unir **manutenção profunda do Windows**, **otimização de desempenho** e **telemetria completa de hardware** em um único aplicativo leve, seguro e visualmente alinhado ao **Windows 11 Fluent Design (efeito Mica)**.

- **100% Local e Privado:** Nenhuma coleta de dados, sem anúncios, sem telemetria externa e sem processos invasivos em segundo plano.
- **Identidade Visual Moderna:** Interface fluida responsiva com cartões arredondados, ícones temáticos por módulo, alternância entre **Tema Escuro e Claro**, suporte a **15 idiomas** e animações suaves.
- **Segurança em Primeiro Lugar:** Backups automáticos `.reg` antes de alterar o Registro, criação de Pontos de Restauração para drivers e envio seguro de arquivos para a Lixeira.

---

## ✨ Principais Módulos

### 1. 🖥️ Painel Geral — Central de Monitoramento de Hardware
Monitoramento em tempo real (com sensores **LibreHardwareMonitor**, **WMI**, **ACPI** e **S.M.A.R.T.**):
- **Processador (CPU):** Modelo, arquitetura (`x64`/`x86`/`ARM64`), soquete, núcleos/threads, clock em tempo real, uso (%) e temperatura.
- **Memória RAM:** Marca/fabricante, modelo (`PartNumber`), tipo e canal (`Single` / `Dual-Channel`), slots utilizados, frequência e uso ao vivo.
- **Placa Gráfica (GPU):** Modelo, VRAM, resolução/taxa de atualização, clocks de núcleo/memória, temperatura, uso (%) e driver.
- **Armazenamento (Multi-Disco):** Exibe **todos os SSDs, NVMe e HDDs** conectados, com saúde S.M.A.R.T., temperatura, partições e espaço livre/total.
- **Placa-Mãe & Chipset:** Fabricante, modelo, chipset, soquete, versão da BIOS e temperatura.
- **Voltagens & Energia (ATX):** Leitura de `VCore`, `+12V`, `+5V` e `+3.3V` com validação comparativa da faixa ATX normal (±5%).
- **Refrigeração & Ventoinhas (Multi-Fan):** Leitura individual de todas as saídas detectadas (`CPU Fan`, `GPU Fan`, `SYS_FAN 1/2/3...`), permitindo personalizar rótulos para controladoras (ex.: *Controladora • 8x Fans*).
- **Painéis Expansíveis & Animações Fluidas:** Cada card de hardware conta com botão **Mais detalhes** expansível com animação suave, espaçamento uniforme e transições fluidas entre páginas e redimensionamentos.

### 2. 🧠 Otimizador de Memória RAM
- Mapeamento completo de **todos os processos ativos** no sistema (inclusive serviços em segundo plano) com uso de RAM, pico de memória, PID e threads.
- Liberação imediata de memória ociosa por processo individual ou otimização global em um clique.

### 3. 🚀 Gerenciador de Inicialização
- Lista programas configurados no Registro (`Run`) e nas pastas de Inicialização com **ícone original do aplicativo** e classificação de **Impacto no Boot** (*Alto*, *Médio*, *Baixo*).
- Ativa ou bloqueia aplicativos usando o controle oficial do Windows (`StartupApproved`), sem apagar entradas — permitindo reativar a qualquer momento.

### 4. 🧹 Limpeza Avançada de Sistema
- Limpeza segura de `%TEMP%`, `Windows Temp`, caches de navegadores (**Chrome, Edge, Firefox, Brave**), Lixeira, Relatórios de Erros/Crash Dumps e cache do Windows Update.
- Relatório detalhado expansível por categoria, ações rápidas e janela de progresso animada com resumo do espaço liberado.

### 5. 📦 Detector de Arquivos Parados & Gestor de Downloads
- Localiza arquivos pesados esquecidos (`.iso`, `.zip`, `.rar`, `.exe`, instaladores) sem uso há **+15, +30, +60 ou +90 dias** na Área de Trabalho e Downloads.
- Envio seguro para a Lixeira do Windows com relatório de espaço recuperado.

### 6. 🔧 Reparador de Registro Seguro
- Identifica entradas inválidas de inicialização, desinstaladores órfãos e DLLs compartilhadas ausentes.
- Gera **backup automático `.reg`** datado antes de qualquer correção.

### 7. 🔄 Atualizador de Softwares (`winget` + Microsoft Store)
- Detecta programas desatualizados e executa atualizações em janela flutuante moderna com barra de progresso em 4 etapas e console expansível opcional.

### 8. 🔌 Atualizador de Drivers (Motor Duplo WHQL)
- Busca inteligente por **Hardware ID** combinando **Windows Update Agent** e **Microsoft Update Catalog** online para localizar sempre as versões WHQL mais recentes.
- Download real de pacotes `.cab` para pasta local acessível (**Downloads**), validação de assinatura Authenticode, extração automática e instalação via **`pnputil.exe`**, com opção de **Ponto de Restauração**.
- Filtro automático que oculta drivers já atualizados/mesma versão e dois botões dedicados: **Novas Atualizações** e **Drivers Instalados** (com ações de **Reverter** para versão anterior, **Desinstalar** e reiniciar pelo próprio app).

### 9. 🗑️ Desinstalador de Apps & Caçador de Sobras
- Lista aplicativos Win32 clássicos e Microsoft Store (UWP/MSIX) com **ícones originais**, tamanho em disco, **ordenação alfabética automática** e botões de classificação rápida (**A–Z / Z–A** e **Maior ↔ Menor**).
- Após desinstalar, realiza varredura profunda em `AppData` e no Registro para eliminar pastas e chaves residuais (*leftovers*).

### 10. ⚙️ Configurações, 15 Idiomas & Auto-Update
- Mudança dinâmica de **Idioma (15 idiomas)** e **Tema (Escuro / Claro)**, acesso rápido à pasta raiz e backups, **Termos de Privacidade** e **Atualização Automática via GitHub Releases**.

---

## 📋 Histórico de Versões (Resumo)

Veja as mudanças principais de cada versão. Para a lista completa de correções, detalhes técnicos e hashes SHA-256, acesse a página de **[Releases](../../releases)**.

| Versão | Resumo das Mudanças | Detalhes |
| :--- | :--- | :--- |
| **`v1.4.0`** | **Novo Motor de Drivers:** busca dupla por Hardware ID (`Windows Update` + `Microsoft Update Catalog WHQL`), download real `.cab` + instalação via `pnputil.exe`, correção do deadlock de extração e script WUA UTF-8, filtro de versões já instaladas, botões **Novas Atualizações / Drivers Instalados**, **Reverter / Desinstalar driver** e reinício pelo app. | [Ver Release](../../releases/tag/v1.4.0) |
| **`v1.2.5`** | **Painel, Animações & Desinstalador:** cards de hardware expansíveis (**Mais detalhes**), espaçamento uniforme, limpeza de dados de RAM/JEDEC, animações Fluent fluidas entre páginas e cards, ordenação alfabética automática + botões **A–Z / Tamanho** no Desinstalador e correção de sobreposição em todas as janelas pop-up e confirmações. | [Ver Release](../../releases/tag/v1.2.5) |
| **`v1.2.1`** | **Lançamento Inicial Público:** central de monitoramento em tempo real (`LibreHardwareMonitor`, WMI, S.M.A.R.T., multi-disco, ATX e multi-fan), Otimizador de RAM, Gerenciador de Inicialização, Limpeza de Sistema, Arquivos Parados, Reparador de Registro seguro, Atualizador de Softwares/Drivers, Desinstalador com Caçador de Sobras, 15 idiomas e Auto-Update via GitHub Releases. | [Ver Release](../../releases/tag/v1.2.1) |

---

## 📥 Download e Instalação (PT-BR)

1. Acesse a página oficial de **[Releases](../../releases/latest)** deste repositório.
2. Baixe o instalador **`CoreClear_Setup_v1.4.0.exe`**.
3. Execute o instalador e siga o assistente *(o runtime necessário já vai embutido no instalador — não requer instalação prévia do .NET)*.

### Requisitos do Sistema
- **Sistema Operacional:** Windows 10 ou Windows 11 (64-bit)
- **Arquitetura:** `x64`

> [!NOTE]
> Como o **CoreClear** ainda não possui assinatura digital comercial e acessa recursos avançados de sistema (memória RAM, registro e sensores de hardware), alguns antivírus podem exibir um aviso preventivo (falso positivo) na primeira execução. Basta adicionar a pasta de instalação às exceções caso necessário.

---
---

# 🇺🇸 English

## 🎯 Purpose & Visual Identity

**CoreClear** was built to combine **deep Windows maintenance**, **performance optimization**, and **real-time hardware telemetry** in a single lightweight, secure application crafted with native **Windows 11 Fluent Design (Mica)**.

- **100% Local & Private:** Zero data collection, no ads, no external telemetry, and no intrusive background processes.
- **Modern Visual Identity:** Responsive card-based interface with themed module badges, **Dark & Light Mode** toggle, **15 languages**, and smooth animations.
- **Safety First:** Automatic `.reg` backups before modifying the Registry, automatic Restore Points for drivers, and safe Recycle Bin deletion for files.

---

## ✨ Key Modules

### 1. 🖥️ Dashboard — Real-Time Hardware Monitoring Center
Real-time telemetry powered by **LibreHardwareMonitor**, **WMI**, **ACPI**, and **S.M.A.R.T.**:
- **Processor (CPU):** Model, architecture (`x64`/`x86`/`ARM64`), socket, cores/threads, live clock, usage (%), and temperature.
- **Memory (RAM):** Manufacturer, part number, type & channel (`Single` / `Dual-Channel`), used slots, frequency, and live usage.
- **Graphics (GPU):** Model, VRAM, resolution/refresh rate, core/memory clocks, temperature, usage (%), and driver version.
- **Storage (Multi-Disk):** Displays **all connected SSDs, NVMe, and HDDs** with S.M.A.R.T. health, temperature, drive letters, and free/total capacity.
- **Motherboard & Chipset:** Manufacturer, model, chipset, socket, BIOS version, and temperature.
- **Voltages & Power (ATX):** Live `VCore`, `+12V`, `+5V`, and `+3.3V` readings with ATX normal-range validation (±5%).
- **Cooling & Fans (Multi-Fan):** Individual readings for all detected fan headers (`CPU Fan`, `GPU Fan`, `SYS_FAN 1/2/3...`), including custom labels for fan hubs/controllers (e.g., *Controller • 8x Fans*).
- **Expandable Panels & Smooth Animations:** Every hardware card includes an animated **More details** expandable panel, uniform spacing, and fluid Fluent transitions across pages and window resizes.

### 2. 🧠 Advanced RAM Optimizer
- Maps **all active processes** (including background services) with live RAM usage, peak memory, PID, and thread count.
- One-click idle memory release per process or system-wide optimization.

### 3. 🚀 Startup Manager
- Lists Registry (`Run`) and Startup Folder entries with **original app icons** and **Boot Impact** rating (*High*, *Medium*, *Low*).
- Enables or disables startup items via official Windows `StartupApproved` control without deleting entries — reversible at any time.

### 4. 🧹 Advanced System Cleaner
- Safely cleans `%TEMP%`, `Windows Temp`, browser caches (**Chrome, Edge, Firefox, Brave**), Recycle Bin, Crash Dumps, and Windows Update cache.
- Expandable per-category report, quick actions, and animated progress window showing total space freed.

### 5. 📦 Stale Files Detector & Downloads Manager
- Detects large forgotten files (`.iso`, `.zip`, `.rar`, `.exe`, installers) unused for **+15, +30, +60, or +90 days** on Desktop and Downloads.
- Safely moves selected files to the Windows Recycle Bin.

### 6. 🔧 Safe Registry Fixer
- Scans invalid startup keys, orphaned uninstallers, and missing shared DLLs.
- Automatically creates a timestamped **`.reg` backup** before applying any fix.

### 7. 🔄 Software Updater (`winget` + Microsoft Store)
- Detects outdated apps and upgrades them in a modern floating 4-step progress window with an optional expandable console.

### 8. 🔌 Driver Updater (Dual WHQL Engine)
- Smart **Hardware ID** matching combining **Windows Update Agent** and the online **Microsoft Update Catalog** to always find the newest WHQL-compatible drivers.
- Real `.cab` package downloading to an accessible local folder (**Downloads**), Authenticode signature check, extraction, and **`pnputil.exe`** installation with optional **System Restore Point**.
- Automatically filters out already-installed/same-version packages and features dedicated **Novas Atualizações / Drivers Instalados** mode buttons, with **Rollback**, **Uninstall**, and in-app restart support.

### 9. 🗑️ App Uninstaller & Leftover Hunter
- Lists classic Win32 and Microsoft Store (UWP/MSIX) apps with **original icons**, disk footprint, **automatic alphabetical sorting**, and quick sort buttons (**A–Z / Z–A** and **Largest ↔ Smallest**).
- Performs a deep scan of `AppData` and Registry after uninstallation to eliminate leftover files and keys.

### 10. ⚙️ Settings, 15 Languages & Auto-Update
- Dynamic **15-language** switcher, **Dark / Light Theme**, quick root/backup folder access, **Privacy Terms**, and built-in **Auto-Update via GitHub Releases**.

---

## 📋 Version History (Summary)

Key highlights per release. For complete release notes, technical details, and SHA-256 checksums, visit the **[Releases](../../releases)** page.

| Version | Highlights | Details |
| :--- | :--- | :--- |
| **`v1.4.0`** | **New Driver Engine:** dual Hardware ID lookup (`Windows Update` + `Microsoft Update Catalog WHQL`), real `.cab` download + `pnputil.exe` install, fixed `expand.exe` extraction deadlock & WUA UTF-8 script, already-installed filter, dedicated **Updates / Installed Drivers** buttons, **Rollback / Uninstall driver**, and in-app restart prompt. | [View Release](../../releases/tag/v1.4.0) |
| **`v1.2.5`** | **Dashboard, Animations & Uninstaller:** expandable hardware cards (**More details**), uniform card spacing, cleaner RAM/JEDEC labels, smooth Fluent page/card transitions, automatic alphabetical sorting + **A–Z / Size** sort buttons in App Uninstaller, and layout fixes across all popups and confirmation dialogs. | [View Release](../../releases/tag/v1.2.5) |
| **`v1.2.1`** | **Initial Public Release:** real-time hardware monitoring dashboard (`LibreHardwareMonitor`, WMI, S.M.A.R.T., multi-disk, ATX & multi-fan), RAM Optimizer, Startup Manager, System Cleaner, Stale Files Detector, safe Registry Fixer, Software/Driver Updaters, App Uninstaller & Leftover Hunter, 15 languages, and GitHub Auto-Update. | [View Release](../../releases/tag/v1.2.1) |

---

## 📥 Download & Installation (EN)

1. Visit the official **[Releases](../../releases/latest)** page of this repository.
2. Download **`CoreClear_Setup_v1.4.0.exe`**.
3. Run the installer and follow the setup wizard *(the required .NET runtime is bundled — no separate installation needed)*.

### System Requirements
- **Operating System:** Windows 10 or Windows 11 (64-bit)
- **Architecture:** `x64`

> [!NOTE]
> Because **CoreClear** does not yet have a commercial code-signing certificate and accesses low-level system resources (RAM, Registry, and hardware sensors), some antivirus programs may trigger a false-positive warning on first launch. If needed, add the installation folder to your exclusions.

---

## 👤 Author & Contact / Autor & Contato

- **Author / Criador:** Hugo de O. Silva
- **Company / Empresa:** **HSoft**
- **Instagram:** [@hugo.xpak](https://instagram.com/hugo.xpak)

---

## 📄 License & Copyright / Licença & Direitos Autorais

Distributed under a **Proprietary Freeware License — All Rights Reserved**.  
*Distribuído sob licença **Freeware Proprietário — Todos os Direitos Reservados**.*

- ✅ **Allowed / Permitido:** Free download, installation, and personal or business use.
- ❌ **Prohibited / Proibido:** Copying, modifying, editing, decompiling, reverse engineering, or redistributing modified versions without explicit permission from the author.

Read the full terms in **[LICENSE](./LICENSE)**.

<div align="center">
  <sub>© 2026 Hugo de O. Silva (HSoft). All rights reserved / Todos os direitos reservados.</sub>
</div>
