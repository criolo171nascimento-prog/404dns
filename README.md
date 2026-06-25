# ◈ 404DNS — Security Hub ◈

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![OS: Windows](https://img.shields.io/badge/OS-Windows-blue.svg)
![Python: 3.10+](https://img.shields.io/badge/Python-3.10+-cyan.svg)

**404DNS** é um hub de segurança completo e moderno projetado para Windows com uma interface premium em estilo **Cyber-Neon**. O utilitário foi desenhado para mitigar rastreamentos, ocultar a identidade de rede do dispositivo e gerenciar conexões de maneira inteligente e segura.

---

## ⚡ Principais Recursos

- 🛡️ **Network Shield**:
  - Alteração dinâmica de endereço MAC (MAC Spoofing).
  - Roteamento e criptografia de tráfego usando a rede Tor de forma nativa.
- ⟳ **Dynamic Proxy Rotation**:
  - Rotação automática de proxies SOCKS5/HTTP a partir de múltiplos provedores e listas públicas.
  - Suporte para carregamento e validação de listas de proxies manuais (formato `IP:Porta`).
  - Ajuste personalizado de intervalo de rotação.
- 🔒 **Proteção contra Vazamento (Anti-Leaks)**:
  - Bloqueio nativo de IPv6 e vazamentos de WebRTC no Windows.
  - Firewall Kill Switch integrado.
- 🌍 **Virtualização de Localidade**:
  - Alteração temporária e spoofing de fuso horário do sistema (Timezone para UTC).
- 🔓 **Spoon Fingerprinting**:
  - Mascaramento e alteração de assinaturas de hardware do computador (HWID, GUIDs de registro) para evitar rastreamento físico de hardware.
- ✦ **Auto-Updater Integrado**:
  - Verificação silenciosa de novas versões na inicialização.
  - Interface customizada para downloads de atualizações diretamente pelo repositório do GitHub.

---

## 📋 Requisitos do Sistema

- **Sistema Operacional**: Windows 10 ou Windows 11.
- **Privilégios**: É obrigatório executar a ferramenta como **Administrador** para que as funções de alteração de rede, MAC e chaves do registro do Windows funcionem perfeitamente.

---

## 🔧 Instalação e Execução (Código-Fonte)

Se você deseja executar o projeto a partir do código-fonte:

1. **Clone o repositório**:
   ```bash
   git clone https://github.com/criolo171nascimento-prog/404dns.git
   cd 404dns
   ```

2. **Crie e ative um ambiente virtual (recomendado)**:
   ```powershell
   python -m venv .venv
   .venv\Scripts\activate
   ```

3. **Instale as dependências necessárias**:
   ```powershell
   pip install -r requirements.txt
   ```

4. **Execute a aplicação**:
   ```powershell
   python src/interface.py
   ```

---

## 📦 Como Compilar para Executável (.exe)

O projeto pode ser empacotado em um executável autônomo do Windows usando o PyInstaller. Com o seu ambiente virtual ativado, execute:

```powershell
pyinstaller src/interface.spec --clean
```

O arquivo executável compilado estará localizado dentro do diretório `dist/404dns.exe`.

---

## ☁️ Configurando o Sistema de Atualização Automática

O auto-updater do aplicativo está configurado para ler o arquivo `update.json` hospedado no seu repositório GitHub.

Para configurar as atualizações:
1. Crie o arquivo `update.json` no repositório da seguinte maneira:
   ```json
   {
     "version": "3.0.0",
     "url": "https://github.com/criolo171nascimento-prog/404dns/releases/latest/download/404dns.exe",
     "changelog": "• Lançamento oficial da versão 3.0.0 com Auto-Updater integrado."
   }
   ```
2. Crie uma nova **Release** no seu GitHub com a tag correspondente (ex: `v3.0.0`) e suba o executável compilado `dist/404dns.exe` nela.
3. Ao alterar a versão no `update.json` na branch `main` do GitHub para uma versão superior (ex: `3.0.1`), todos os clientes rodando versões anteriores serão notificados automaticamente com a tela de atualização.

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
