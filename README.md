<div align="center">

# ⚡ CoreClear — Systems Booster

**Otimizador de Sistemas, Limpeza Inteligente e Monitoramento de Hardware em Tempo Real para Windows 10/11**

[![Versão](https://img.shields.io/badge/Vers%C3%A3o-1.2.1-38BDF8?style=for-the-badge)](../../releases)
[![Plataforma](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D4?style=for-the-badge&logo=windows11&logoColor=white)](../../releases)
[![Tecnologia](https://img.shields.io/badge/.NET%209.0-Fluent%20Design%20Mica-818CF8?style=for-the-badge&logo=dotnet&logoColor=white)](../../releases)
[![Licença](https://img.shields.io/badge/Licen%C3%A7a-Freeware%20Propriet%C3%A1rio-34D399?style=for-the-badge)](./LICENSE)

Desenvolvido por **[Hugo de O. Silva](https://instagram.com/hugo.xpack)** • **HSoft**

[📥 Baixar Última Versão (Releases)](../../releases/latest) • [✨ Recursos](#-principais-módulos) • [🛡️ Privacidade](#️-privacidade-e-segurança) • [📄 Licença](#-licença-e-direitos-autorais)

</div>

---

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

### 8. 🔌 Atualizador de Drivers
- Analisa dispositivos do sistema com verificação oficial via **Windows Update / WHQL**, com opção de criar **Ponto de Restauração** antes de atualizar.

### 9. 🗑️ Desinstalador de Apps & Caçador de Sobras
- Lista aplicativos Win32 clássicos e Microsoft Store (UWP/MSIX) com **ícones originais** e tamanho em disco.
- Após desinstalar, realiza varredura profunda em `AppData` e no Registro para eliminar pastas e chaves residuais (*leftovers*).

### 10. ⚙️ Configurações, 15 Idiomas & Auto-Update
- Mudança dinâmica de **Idioma (15 idiomas)** e **Tema (Escuro / Claro)**, acesso rápido à pasta raiz e backups, **Termos de Privacidade** e **Atualização Automática via GitHub Releases**.

---

## 📥 Download e Instalação

1. Acesse a página oficial de **[Releases](../../releases/latest)** deste repositório.
2. Baixe o instalador **`CoreClear_Setup_v1.2.1.exe`**.
3. Execute o instalador e siga o assistente *(o runtime necessário já vai embutido no instalador — não requer instalação prévia do .NET)*.

### Requisitos do Sistema
- **Sistema Operacional:** Windows 10 ou Windows 11 (64-bit)
- **Arquitetura:** `x64`

> [!NOTE]
> Como o **CoreClear** ainda não possui assinatura digital comercial e acessa recursos avançados de sistema (memória RAM, registro e sensores de hardware), alguns antivírus podem exibir um aviso preventivo (falso positivo) na primeira execução. Basta adicionar a pasta de instalação às exceções caso necessário.

---

## 🛡️ Privacidade e Segurança

- **Zero Coleta de Dados:** Todo o processamento ocorre localmente na sua máquina.
- **Atualizações Transparentes:** O sistema de Auto-Update consulta apenas as releases públicas oficiais deste repositório no GitHub.

---

## 👤 Autor & Contato

- **Criador:** Hugo de O. Silva
- **Empresa:** **HSoft**
- **Instagram:** [@hugo.xpack](https://instagram.com/hugo.xpack)

---

## 📄 Licença e Direitos Autorais

Este software é distribuído sob a licença **Freeware Proprietário — Todos os Direitos Reservados**.

- ✅ **Permitido:** Baixar, instalar e utilizar gratuitamente para uso pessoal ou profissional.
- ❌ **Proibido:** Copiar, modificar, editar, descompilar, fazer engenharia reversa ou redistribuir versões modificadas sem autorização expressa do autor.

Leia os termos completos no arquivo **[LICENSE](./LICENSE)**.

<div align="center">
  <sub>© 2026 Hugo de O. Silva (HSoft). Todos os direitos reservados.</sub>
</div>
