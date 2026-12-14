# Navegador e web

[← Voltar ao índice](../../README.pt-BR.md)

> Esta página é gerada a partir de `data/entries/` — não edite à mão.

- [Chrome DevTools MCP](#chrome-devtools-mcp) — Dá ao agente o Chrome DevTools: controla um Chrome real, inspeciona rede e console, grava traces de performanc…
- [Playwright MCP](#playwright-mcp) — Automação de navegador para agentes via snapshots de acessibilidade do Playwright: navegar, clicar, preencher …
- [Firecrawl web data skills](#firecrawl) — Skills oficiais do Firecrawl para sua API de scraping e busca na web: onboarding, scraping de página única, bu…
- [AI browser agent for web tasks](#browser-use-mcp) — Controla um navegador Chrome real para completar tarefas como preencher formulários, extrair dados e fazer res…
- [Agent browser automation CLI](#agent-browser) — CLI de automação de navegador feita para agentes de IA controlarem um navegador real: navegar, clicar, preench…
- [Firecrawl MCP](#firecrawl-mcp) — Scraping, crawling, busca e extração estruturada da web para agentes via API Firecrawl (requer chave de API).
- [Browser-Act automation skills](#skills) — Biblioteca de skills para um CLI de automação de navegador voltado a agentes de IA, com mais de 100 skills cob…
- [Exa MCP](#exa-mcp) — Busca e crawling na web pelo mecanismo Exa, incluindo busca de contexto de código.
- [Browserbase web access skills](#browserbase-skills) — Coleção oficial da Browserbase de agent skills para acessar e interagir com a web por meio de sua infraestrutu…
- [Web search for AI agents](#brave-search-mcp-server) — Servidor oficial do Brave Search: resultados web, imagens, vídeos, rich results e resumos de IA; exige BRAVE_A…
- [Web search for text-only agents](#dsh-modsearch) — Conecta buscas ao vivo na web e no X (Twitter) a agentes somente texto, retornando evidências estruturadas em …
- [Real browser automation and control](#dsh-dsh-browser) — Dá ao agente uma janela Electron nativa e compartilhada, controlada via CDP com 20 ferramentas (abrir páginas,…
- [Control the Tabbit Browser](#dsh-dsh-plugin) — Dá ao agente controle do Tabbit Browser: carrega automaticamente uma skill complementar, detecta versões quali…
- [Fetch pages as clean readable text](#dsh-dsh-read-url) — Lê qualquer página da web extraindo apenas o conteúdo principal: detecção automática de charset (GBK/GB2312/UT…
- [Control the Jiey Browser via MCP](#dsh-dsh-jiey-browser) — Controla o Jiey Browser a partir do DeepSeek Harness via MCP: navegar, capturar snapshots, agir sobre elemento…
- [Headless browser acceptance testing](#dsh-dsh-verify) — Executa testes de aceitação independentes sobre entregas feitas pelo agente: recebe uma especificação em JSON …
- [Fetch (reference)](#mcp-fetch) — Servidor de referência que busca uma URL e converte a página em Markdown para o agente.

<a id="chrome-devtools-mcp"></a>

### Chrome DevTools MCP

[Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) — `Servidor MCP` · ★ 64k · Licença: Apache-2.0 · Funciona com: Todos os clientes

Dá ao agente o Chrome DevTools: controla um Chrome real, inspeciona rede e console, grava traces de performance e depura páginas.

<details><summary>Instalar</summary>

**Claude Code**

```bash
claude mcp add --transport stdio chrome-devtools -- npx -y chrome-devtools-mcp@latest
```

**Codex CLI**

```bash
codex mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest
```

**Gemini CLI**

```bash
gemini mcp add chrome-devtools npx -y chrome-devtools-mcp@latest
```

**Cursor** — Arquivo: `.cursor/mcp.json (or ~/.cursor/mcp.json)`

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest"
      ]
    }
  }
}
```

**VS Code (Copilot)** — Arquivo: `.vscode/mcp.json`

```json
{
  "servers": {
    "chrome-devtools": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest"
      ]
    }
  }
}
```

**OpenCode** — Arquivo: `opencode.json`

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "chrome-devtools": {
      "type": "local",
      "command": [
        "npx",
        "-y",
        "chrome-devtools-mcp@latest"
      ],
      "enabled": true
    }
  }
}
```

**Cline** — Arquivo: `cline_mcp_settings.json (Cline → MCP Servers → Configure)`

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest"
      ]
    }
  }
}
```

**Windsurf** — Arquivo: `~/.codeium/windsurf/mcp_config.json`

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest"
      ]
    }
  }
}
```

**Zed** — Arquivo: `~/.config/zed/settings.json (or .zed/settings.json)`

```json
{
  "context_servers": {
    "chrome-devtools": {
      "source": "custom",
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest"
      ]
    }
  }
}
```

**Goose** — Arquivo: `~/.config/goose/config.yaml`

```yaml
extensions:
  chrome-devtools:
    type: stdio
    cmd: npx
    args: ["-y","chrome-devtools-mcp@latest"]
    enabled: true
```

**Kiro** — Arquivo: `.kiro/settings/mcp.json (or ~/.kiro/settings/mcp.json)`

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest"
      ]
    }
  }
}
```

**Roo Code** — Arquivo: `.roo/mcp.json`

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest"
      ]
    }
  }
}
```

**DeepSeek Harness** — Arquivo: `chrome-devtools.cordis.yml  →  dsh web --patch ./chrome-devtools.cordis.yml`

```yaml
- insert:
    - id: mcp-chrome-devtools
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: chrome-devtools
        transport: stdio
        command: npx
        args: ["-y","chrome-devtools-mcp@latest"]
        env: {}
        cwd: !!js process.cwd()
```

</details>

<a id="playwright-mcp"></a>

### Playwright MCP

[Playwright MCP](https://github.com/microsoft/playwright-mcp) — `Servidor MCP` · ★ 41k · Licença: Apache-2.0 · Funciona com: Todos os clientes

Automação de navegador para agentes via snapshots de acessibilidade do Playwright: navegar, clicar, preencher formulários e capturar telas sem modelo de visão.

**Alternativas:**

- [agent-qa](https://vostride.com) — QA em linguagem natural para web, Android e iOS, com memória persistente memidex e autoaperfeiçoamento baseado em evidências; FSL-1.1-ALv2, custos de modelo à parte.

<details><summary>Instalar</summary>

**Claude Code**

```bash
claude mcp add --transport stdio playwright -- npx @playwright/mcp@latest
```

**Codex CLI**

```bash
codex mcp add playwright -- npx @playwright/mcp@latest
```

**Gemini CLI**

```bash
gemini mcp add playwright npx @playwright/mcp@latest
```

**Cursor** — Arquivo: `.cursor/mcp.json (or ~/.cursor/mcp.json)`

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": [
        "@playwright/mcp@latest"
      ]
    }
  }
}
```

**VS Code (Copilot)** — Arquivo: `.vscode/mcp.json`

```json
{
  "servers": {
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "@playwright/mcp@latest"
      ]
    }
  }
}
```

**OpenCode** — Arquivo: `opencode.json`

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "playwright": {
      "type": "local",
      "command": [
        "npx",
        "@playwright/mcp@latest"
      ],
      "enabled": true
    }
  }
}
```

**Cline** — Arquivo: `cline_mcp_settings.json (Cline → MCP Servers → Configure)`

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": [
        "@playwright/mcp@latest"
      ]
    }
  }
}
```

**Windsurf** — Arquivo: `~/.codeium/windsurf/mcp_config.json`

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": [
        "@playwright/mcp@latest"
      ]
    }
  }
}
```

**Zed** — Arquivo: `~/.config/zed/settings.json (or .zed/settings.json)`

```json
{
  "context_servers": {
    "playwright": {
      "source": "custom",
      "command": "npx",
      "args": [
        "@playwright/mcp@latest"
      ]
    }
  }
}
```

**Goose** — Arquivo: `~/.config/goose/config.yaml`

```yaml
extensions:
  playwright:
    type: stdio
    cmd: npx
    args: ["@playwright/mcp@latest"]
    enabled: true
```

**Kiro** — Arquivo: `.kiro/settings/mcp.json (or ~/.kiro/settings/mcp.json)`

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": [
        "@playwright/mcp@latest"
      ]
    }
  }
}
```

**Roo Code** — Arquivo: `.roo/mcp.json`

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": [
        "@playwright/mcp@latest"
      ]
    }
  }
}
```

**DeepSeek Harness** — Arquivo: `playwright.cordis.yml  →  dsh web --patch ./playwright.cordis.yml`

```yaml
- insert:
    - id: mcp-playwright
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: playwright
        transport: stdio
        command: npx
        args: ["@playwright/mcp@latest"]
        env: {}
        cwd: !!js process.cwd()
```

</details>

<a id="firecrawl"></a>

### Firecrawl web data skills

[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) — `Agent Skills` · ★ 220k · Licença: AGPL-3.0 · Funciona com: Todos os clientes

Skills oficiais do Firecrawl para sua API de scraping e busca na web: onboarding, scraping de página única, busca multi-página e interação no navegador, para integrar dados da web ao vivo em agentes.

<details><summary>Instalar</summary>

**Claude Code**

```bash
npx skills add firecrawl/firecrawl -a claude-code -g
```

**Codex CLI**

```bash
npx skills add firecrawl/firecrawl -a codex -g
```

**Gemini CLI**

```bash
npx skills add firecrawl/firecrawl -a gemini-cli -g
```

**Cursor**

```bash
npx skills add firecrawl/firecrawl -a cursor -g
```

**VS Code (Copilot)**

```bash
npx skills add firecrawl/firecrawl -a github-copilot -g
```

**OpenCode**

```bash
npx skills add firecrawl/firecrawl -a opencode -g
```

**Cline**

```bash
npx skills add firecrawl/firecrawl -a cline -g
```

**Windsurf**

```bash
npx skills add firecrawl/firecrawl -a windsurf -g
```

**Zed**

```bash
npx skills add firecrawl/firecrawl -a zed -g
```

**Goose**

```bash
npx skills add firecrawl/firecrawl -a goose -g
```

**Kiro**

```bash
npx skills add firecrawl/firecrawl -a kiro-cli -g
```

**Roo Code**

```bash
npx skills add firecrawl/firecrawl -a roo -g
```

**DeepSeek Harness**

```bash
npx skills add firecrawl/firecrawl -a universal
```

</details>

<a id="browser-use-mcp"></a>

### AI browser agent for web tasks

[browser-use/browser-use](https://github.com/browser-use/browser-use) — `Servidor MCP` · ★ 123k · Licença: MIT · Funciona com: Todos os clientes

Controla um navegador Chrome real para completar tarefas como preencher formulários, extrair dados e fazer reservas.

**Alternativas:**

- [bytedance/UI-TARS-desktop/tree/main/packages/agent-infra/mcp-servers/browser](https://github.com/bytedance/UI-TARS-desktop/tree/main/packages/agent-infra/mcp-servers/browser) — Servidor de navegador do agent-infra UI-TARS (ByteDance) para o mesmo fluxo de clicar/digitar/extrair.
- [AIHawk](https://github.com/feder-cr/AIHawk) (★ 33k) — Navega, clica, digita e lê páginas reais a partir de instruções em linguagem natural.
- [Skyvern](https://github.com/Skyvern-AI/skyvern) (★ 24k) — Automação de navegador via nuvem; exige uma x-api-key.
- [SeleniumBase MCP](https://github.com/seleniumbase/SeleniumBase) (★ 13k) — Framework de automação e testes de navegador baseado em Selenium, com modo CDP.

<details><summary>Instalar</summary>

**Claude Code**

```bash
claude mcp add --transport stdio browser-use -- uvx browser-use
```

**Codex CLI**

```bash
codex mcp add browser-use -- uvx browser-use
```

**Gemini CLI**

```bash
gemini mcp add browser-use uvx browser-use
```

**Cursor** — Arquivo: `.cursor/mcp.json (or ~/.cursor/mcp.json)`

```json
{
  "mcpServers": {
    "browser-use": {
      "command": "uvx",
      "args": [
        "browser-use"
      ]
    }
  }
}
```

**VS Code (Copilot)** — Arquivo: `.vscode/mcp.json`

```json
{
  "servers": {
    "browser-use": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "browser-use"
      ]
    }
  }
}
```

**OpenCode** — Arquivo: `opencode.json`

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "browser-use": {
      "type": "local",
      "command": [
        "uvx",
        "browser-use"
      ],
      "enabled": true
    }
  }
}
```

**Cline** — Arquivo: `cline_mcp_settings.json (Cline → MCP Servers → Configure)`

```json
{
  "mcpServers": {
    "browser-use": {
      "command": "uvx",
      "args": [
        "browser-use"
      ]
    }
  }
}
```

**Windsurf** — Arquivo: `~/.codeium/windsurf/mcp_config.json`

```json
{
  "mcpServers": {
    "browser-use": {
      "command": "uvx",
      "args": [
        "browser-use"
      ]
    }
  }
}
```

**Zed** — Arquivo: `~/.config/zed/settings.json (or .zed/settings.json)`

```json
{
  "context_servers": {
    "browser-use": {
      "source": "custom",
      "command": "uvx",
      "args": [
        "browser-use"
      ]
    }
  }
}
```

**Goose** — Arquivo: `~/.config/goose/config.yaml`

```yaml
extensions:
  browser-use:
    type: stdio
    cmd: uvx
    args: ["browser-use"]
    enabled: true
```

**Kiro** — Arquivo: `.kiro/settings/mcp.json (or ~/.kiro/settings/mcp.json)`

```json
{
  "mcpServers": {
    "browser-use": {
      "command": "uvx",
      "args": [
        "browser-use"
      ]
    }
  }
}
```

**Roo Code** — Arquivo: `.roo/mcp.json`

```json
{
  "mcpServers": {
    "browser-use": {
      "command": "uvx",
      "args": [
        "browser-use"
      ]
    }
  }
}
```

**DeepSeek Harness** — Arquivo: `browser-use.cordis.yml  →  dsh web --patch ./browser-use.cordis.yml`

```yaml
- insert:
    - id: mcp-browser-use
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: browser-use
        transport: stdio
        command: uvx
        args: ["browser-use"]
        env: {}
        cwd: !!js process.cwd()
```

</details>

<a id="agent-browser"></a>

### Agent browser automation CLI

[vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) — `Agent Skills` · ★ 56k · Licença: Apache-2.0 · Funciona com: Todos os clientes

CLI de automação de navegador feita para agentes de IA controlarem um navegador real: navegar, clicar, preencher formulários e ler páginas.

**Alternativas:**

- [browser-use/browser-harness](https://github.com/browser-use/browser-harness) (★ 19k) — Harness de navegador autorreparável que permite a um LLM completar tarefas abertas de navegação mesmo quando o layout da página muda.
- [citrolabs/ego-lite](https://github.com/citrolabs/ego-lite) (★ 28k) — Permite que um agente compartilhe sua sessão de navegador já autenticada, em vez de automatizar um navegador novo e sem login.
- [SawyerHood/dev-browser](https://github.com/SawyerHood/dev-browser) (★ 6.8k) — Claude Skill minimalista que apenas dá a um agente a capacidade de abrir e usar um navegador web.
- [lackeyjb/playwright-skill](https://github.com/lackeyjb/playwright-skill) (★ 3.4k) — Skill de automação de navegador de propósito geral construída especificamente sobre o Playwright.

<details><summary>Instalar</summary>

**Claude Code**

```bash
npx skills add vercel-labs/agent-browser -a claude-code -g
```

**Codex CLI**

```bash
npx skills add vercel-labs/agent-browser -a codex -g
```

**Gemini CLI**

```bash
npx skills add vercel-labs/agent-browser -a gemini-cli -g
```

**Cursor**

```bash
npx skills add vercel-labs/agent-browser -a cursor -g
```

**VS Code (Copilot)**

```bash
npx skills add vercel-labs/agent-browser -a github-copilot -g
```

**OpenCode**

```bash
npx skills add vercel-labs/agent-browser -a opencode -g
```

**Cline**

```bash
npx skills add vercel-labs/agent-browser -a cline -g
```

**Windsurf**

```bash
npx skills add vercel-labs/agent-browser -a windsurf -g
```

**Zed**

```bash
npx skills add vercel-labs/agent-browser -a zed -g
```

**Goose**

```bash
npx skills add vercel-labs/agent-browser -a goose -g
```

**Kiro**

```bash
npx skills add vercel-labs/agent-browser -a kiro-cli -g
```

**Roo Code**

```bash
npx skills add vercel-labs/agent-browser -a roo -g
```

**DeepSeek Harness**

```bash
npx skills add vercel-labs/agent-browser -a universal
```

</details>

<a id="firecrawl-mcp"></a>

### Firecrawl MCP

[Firecrawl MCP](https://github.com/firecrawl/firecrawl-mcp-server) — `Servidor MCP` · ★ 8.1k · Licença: MIT · Funciona com: Todos os clientes

Scraping, crawling, busca e extração estruturada da web para agentes via API Firecrawl (requer chave de API).

<details><summary>Instalar</summary>

**Claude Code**

```bash
claude mcp add --transport stdio firecrawl --env FIRECRAWL_API_KEY='<FIRECRAWL_API_KEY>' -- npx -y firecrawl-mcp
```

**Codex CLI**

```bash
codex mcp add firecrawl --env FIRECRAWL_API_KEY='<FIRECRAWL_API_KEY>' -- npx -y firecrawl-mcp
```

**Gemini CLI**

```bash
gemini mcp add -e FIRECRAWL_API_KEY='<FIRECRAWL_API_KEY>' firecrawl npx -y firecrawl-mcp
```

**Cursor** — Arquivo: `.cursor/mcp.json (or ~/.cursor/mcp.json)`

```json
{
  "mcpServers": {
    "firecrawl": {
      "command": "npx",
      "args": [
        "-y",
        "firecrawl-mcp"
      ],
      "env": {
        "FIRECRAWL_API_KEY": "<FIRECRAWL_API_KEY>"
      }
    }
  }
}
```

**VS Code (Copilot)** — Arquivo: `.vscode/mcp.json`

```json
{
  "servers": {
    "firecrawl": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "firecrawl-mcp"
      ],
      "env": {
        "FIRECRAWL_API_KEY": "<FIRECRAWL_API_KEY>"
      }
    }
  }
}
```

**OpenCode** — Arquivo: `opencode.json`

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "firecrawl": {
      "type": "local",
      "command": [
        "npx",
        "-y",
        "firecrawl-mcp"
      ],
      "enabled": true,
      "environment": {
        "FIRECRAWL_API_KEY": "<FIRECRAWL_API_KEY>"
      }
    }
  }
}
```

**Cline** — Arquivo: `cline_mcp_settings.json (Cline → MCP Servers → Configure)`

```json
{
  "mcpServers": {
    "firecrawl": {
      "command": "npx",
      "args": [
        "-y",
        "firecrawl-mcp"
      ],
      "env": {
        "FIRECRAWL_API_KEY": "<FIRECRAWL_API_KEY>"
      }
    }
  }
}
```

**Windsurf** — Arquivo: `~/.codeium/windsurf/mcp_config.json`

```json
{
  "mcpServers": {
    "firecrawl": {
      "command": "npx",
      "args": [
        "-y",
        "firecrawl-mcp"
      ],
      "env": {
        "FIRECRAWL_API_KEY": "<FIRECRAWL_API_KEY>"
      }
    }
  }
}
```

**Zed** — Arquivo: `~/.config/zed/settings.json (or .zed/settings.json)`

```json
{
  "context_servers": {
    "firecrawl": {
      "source": "custom",
      "command": "npx",
      "args": [
        "-y",
        "firecrawl-mcp"
      ],
      "env": {
        "FIRECRAWL_API_KEY": "<FIRECRAWL_API_KEY>"
      }
    }
  }
}
```

**Goose** — Arquivo: `~/.config/goose/config.yaml`

```yaml
extensions:
  firecrawl:
    type: stdio
    cmd: npx
    args: ["-y","firecrawl-mcp"]
    envs:
      FIRECRAWL_API_KEY: "<FIRECRAWL_API_KEY>"
    enabled: true
```

**Kiro** — Arquivo: `.kiro/settings/mcp.json (or ~/.kiro/settings/mcp.json)`

```json
{
  "mcpServers": {
    "firecrawl": {
      "command": "npx",
      "args": [
        "-y",
        "firecrawl-mcp"
      ],
      "env": {
        "FIRECRAWL_API_KEY": "<FIRECRAWL_API_KEY>"
      }
    }
  }
}
```

**Roo Code** — Arquivo: `.roo/mcp.json`

```json
{
  "mcpServers": {
    "firecrawl": {
      "command": "npx",
      "args": [
        "-y",
        "firecrawl-mcp"
      ],
      "env": {
        "FIRECRAWL_API_KEY": "<FIRECRAWL_API_KEY>"
      }
    }
  }
}
```

**DeepSeek Harness** — Arquivo: `firecrawl.cordis.yml  →  dsh web --patch ./firecrawl.cordis.yml`

```yaml
- insert:
    - id: mcp-firecrawl
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: firecrawl
        transport: stdio
        command: npx
        args: ["-y","firecrawl-mcp"]
        env: {"FIRECRAWL_API_KEY":"<FIRECRAWL_API_KEY>"}
        cwd: !!js process.cwd()
```

</details>

<a id="skills"></a>

### Browser-Act automation skills

[browser-act/skills](https://github.com/browser-act/skills) — `Agent Skills` · ★ 6.5k · Licença: MIT · Funciona com: Todos os clientes

Biblioteca de skills para um CLI de automação de navegador voltado a agentes de IA, com mais de 100 skills cobrindo bypass de anti-bot, handoff para humanos e extração de dados de sites específicos (e-commerce, viagens, redes sociais).

**Alternativas:**

- [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) (★ 109k) — Adiciona skill de framework Python de scraping adaptativo para extração em código, de requisições simples a crawls completos.

<details><summary>Instalar</summary>

**Claude Code**

```bash
npx skills add browser-act/skills -a claude-code -g
```

**Codex CLI**

```bash
npx skills add browser-act/skills -a codex -g
```

**Gemini CLI**

```bash
npx skills add browser-act/skills -a gemini-cli -g
```

**Cursor**

```bash
npx skills add browser-act/skills -a cursor -g
```

**VS Code (Copilot)**

```bash
npx skills add browser-act/skills -a github-copilot -g
```

**OpenCode**

```bash
npx skills add browser-act/skills -a opencode -g
```

**Cline**

```bash
npx skills add browser-act/skills -a cline -g
```

**Windsurf**

```bash
npx skills add browser-act/skills -a windsurf -g
```

**Zed**

```bash
npx skills add browser-act/skills -a zed -g
```

**Goose**

```bash
npx skills add browser-act/skills -a goose -g
```

**Kiro**

```bash
npx skills add browser-act/skills -a kiro-cli -g
```

**Roo Code**

```bash
npx skills add browser-act/skills -a roo -g
```

**DeepSeek Harness**

```bash
npx skills add browser-act/skills -a universal
```

</details>

<a id="exa-mcp"></a>

### Exa MCP

[Exa MCP](https://github.com/exa-labs/exa-mcp-server) — `Servidor MCP` · ★ 5.3k · Licença: MIT · Funciona com: Todos os clientes

Busca e crawling na web pelo mecanismo Exa, incluindo busca de contexto de código.

<details><summary>Instalar</summary>

**Claude Code**

```bash
claude mcp add --transport http exa https://mcp.exa.ai/mcp
```

**Codex CLI**

```bash
codex mcp add exa --url https://mcp.exa.ai/mcp
```

**Gemini CLI**

```bash
gemini mcp add --transport http exa https://mcp.exa.ai/mcp
```

**Cursor** — Arquivo: `.cursor/mcp.json (or ~/.cursor/mcp.json)`

```json
{
  "mcpServers": {
    "exa": {
      "url": "https://mcp.exa.ai/mcp"
    }
  }
}
```

**VS Code (Copilot)** — Arquivo: `.vscode/mcp.json`

```json
{
  "servers": {
    "exa": {
      "type": "http",
      "url": "https://mcp.exa.ai/mcp"
    }
  }
}
```

**OpenCode** — Arquivo: `opencode.json`

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "exa": {
      "type": "remote",
      "url": "https://mcp.exa.ai/mcp",
      "enabled": true
    }
  }
}
```

**Cline** — Arquivo: `cline_mcp_settings.json (Cline → MCP Servers → Configure)`

```json
{
  "mcpServers": {
    "exa": {
      "type": "streamableHttp",
      "url": "https://mcp.exa.ai/mcp"
    }
  }
}
```

**Windsurf** — Arquivo: `~/.codeium/windsurf/mcp_config.json`

```json
{
  "mcpServers": {
    "exa": {
      "serverUrl": "https://mcp.exa.ai/mcp"
    }
  }
}
```

**Zed** — Arquivo: `~/.config/zed/settings.json (or .zed/settings.json)`

```json
{
  "context_servers": {
    "exa": {
      "source": "custom",
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.exa.ai/mcp"
      ]
    }
  }
}
```
_Remote server bridged through the mcp-remote stdio proxy._

**Goose** — Arquivo: `~/.config/goose/config.yaml`

```yaml
extensions:
  exa:
    type: streamable_http
    uri: https://mcp.exa.ai/mcp
    enabled: true
```

**Kiro** — Arquivo: `.kiro/settings/mcp.json (or ~/.kiro/settings/mcp.json)`

```json
{
  "mcpServers": {
    "exa": {
      "type": "streamable-http",
      "url": "https://mcp.exa.ai/mcp"
    }
  }
}
```

**Roo Code** — Arquivo: `.roo/mcp.json`

```json
{
  "mcpServers": {
    "exa": {
      "type": "streamable-http",
      "url": "https://mcp.exa.ai/mcp"
    }
  }
}
```

**DeepSeek Harness** — Arquivo: `exa.cordis.yml  →  dsh web --patch ./exa.cordis.yml`

```yaml
- insert:
    - id: mcp-exa
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: exa
        transport: streamable-http
        url: https://mcp.exa.ai/mcp
```

</details>

<a id="browserbase-skills"></a>

### Browserbase web access skills

[browserbase/skills](https://github.com/browserbase/skills) — `Agent Skills` · ★ 3.8k · Licença: ver repo · Funciona com: Todos os clientes

Coleção oficial da Browserbase de agent skills para acessar e interagir com a web por meio de sua infraestrutura de navegador hospedada.

<details><summary>Instalar</summary>

**Claude Code**

```bash
npx skills add browserbase/skills -a claude-code -g
```

**Codex CLI**

```bash
npx skills add browserbase/skills -a codex -g
```

**Gemini CLI**

```bash
npx skills add browserbase/skills -a gemini-cli -g
```

**Cursor**

```bash
npx skills add browserbase/skills -a cursor -g
```

**VS Code (Copilot)**

```bash
npx skills add browserbase/skills -a github-copilot -g
```

**OpenCode**

```bash
npx skills add browserbase/skills -a opencode -g
```

**Cline**

```bash
npx skills add browserbase/skills -a cline -g
```

**Windsurf**

```bash
npx skills add browserbase/skills -a windsurf -g
```

**Zed**

```bash
npx skills add browserbase/skills -a zed -g
```

**Goose**

```bash
npx skills add browserbase/skills -a goose -g
```

**Kiro**

```bash
npx skills add browserbase/skills -a kiro-cli -g
```

**Roo Code**

```bash
npx skills add browserbase/skills -a roo -g
```

**DeepSeek Harness**

```bash
npx skills add browserbase/skills -a universal
```

</details>

<a id="brave-search-mcp-server"></a>

### Web search for AI agents

[brave/brave-search-mcp-server](https://github.com/brave/brave-search-mcp-server) — `Servidor MCP` · ★ 1.6k · Licença: MIT · Funciona com: Todos os clientes

Servidor oficial do Brave Search: resultados web, imagens, vídeos, rich results e resumos de IA; exige BRAVE_API_KEY.

**Alternativas:**

- [tavily-ai/tavily-mcp](https://github.com/tavily-ai/tavily-mcp) (★ 2.5k) — Servidor de busca web voltado a IA; exige TAVILY_API_KEY.
- [SearXNG Search](https://github.com/ihor-sokoliuk/mcp-searxng) (★ 1.4k) — Busca que preserva privacidade via instância própria do SearXNG, com paginação e leitura de URLs.
- [spences10/mcp-omnisearch](https://github.com/spences10/mcp-omnisearch) (★ 361) — Combina múltiplos mecanismos de busca em um único servidor MCP.
- [TinySuiteHQ/TinySearch](https://github.com/TinySuiteHQ/TinySearch) (★ 247) — Busca de descoberta autogerenciada para agentes; suporta cabeçalhos opcionais de exportação OpenTelemetry.

<details><summary>Instalar</summary>

**Claude Code**

```bash
claude mcp add --transport stdio brave-search-mcp-server --env BRAVE_API_KEY='<BRAVE_API_KEY>' -- npx -y @brave/brave-search-mcp-server
```

**Codex CLI**

```bash
codex mcp add brave-search-mcp-server --env BRAVE_API_KEY='<BRAVE_API_KEY>' -- npx -y @brave/brave-search-mcp-server
```

**Gemini CLI**

```bash
gemini mcp add -e BRAVE_API_KEY='<BRAVE_API_KEY>' brave-search-mcp-server npx -y @brave/brave-search-mcp-server
```

**Cursor** — Arquivo: `.cursor/mcp.json (or ~/.cursor/mcp.json)`

```json
{
  "mcpServers": {
    "brave-search-mcp-server": {
      "command": "npx",
      "args": [
        "-y",
        "@brave/brave-search-mcp-server"
      ],
      "env": {
        "BRAVE_API_KEY": "<BRAVE_API_KEY>"
      }
    }
  }
}
```

**VS Code (Copilot)** — Arquivo: `.vscode/mcp.json`

```json
{
  "servers": {
    "brave-search-mcp-server": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@brave/brave-search-mcp-server"
      ],
      "env": {
        "BRAVE_API_KEY": "<BRAVE_API_KEY>"
      }
    }
  }
}
```

**OpenCode** — Arquivo: `opencode.json`

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "brave-search-mcp-server": {
      "type": "local",
      "command": [
        "npx",
        "-y",
        "@brave/brave-search-mcp-server"
      ],
      "enabled": true,
      "environment": {
        "BRAVE_API_KEY": "<BRAVE_API_KEY>"
      }
    }
  }
}
```

**Cline** — Arquivo: `cline_mcp_settings.json (Cline → MCP Servers → Configure)`

```json
{
  "mcpServers": {
    "brave-search-mcp-server": {
      "command": "npx",
      "args": [
        "-y",
        "@brave/brave-search-mcp-server"
      ],
      "env": {
        "BRAVE_API_KEY": "<BRAVE_API_KEY>"
      }
    }
  }
}
```

**Windsurf** — Arquivo: `~/.codeium/windsurf/mcp_config.json`

```json
{
  "mcpServers": {
    "brave-search-mcp-server": {
      "command": "npx",
      "args": [
        "-y",
        "@brave/brave-search-mcp-server"
      ],
      "env": {
        "BRAVE_API_KEY": "<BRAVE_API_KEY>"
      }
    }
  }
}
```

**Zed** — Arquivo: `~/.config/zed/settings.json (or .zed/settings.json)`

```json
{
  "context_servers": {
    "brave-search-mcp-server": {
      "source": "custom",
      "command": "npx",
      "args": [
        "-y",
        "@brave/brave-search-mcp-server"
      ],
      "env": {
        "BRAVE_API_KEY": "<BRAVE_API_KEY>"
      }
    }
  }
}
```

**Goose** — Arquivo: `~/.config/goose/config.yaml`

```yaml
extensions:
  brave-search-mcp-server:
    type: stdio
    cmd: npx
    args: ["-y","@brave/brave-search-mcp-server"]
    envs:
      BRAVE_API_KEY: "<BRAVE_API_KEY>"
    enabled: true
```

**Kiro** — Arquivo: `.kiro/settings/mcp.json (or ~/.kiro/settings/mcp.json)`

```json
{
  "mcpServers": {
    "brave-search-mcp-server": {
      "command": "npx",
      "args": [
        "-y",
        "@brave/brave-search-mcp-server"
      ],
      "env": {
        "BRAVE_API_KEY": "<BRAVE_API_KEY>"
      }
    }
  }
}
```

**Roo Code** — Arquivo: `.roo/mcp.json`

```json
{
  "mcpServers": {
    "brave-search-mcp-server": {
      "command": "npx",
      "args": [
        "-y",
        "@brave/brave-search-mcp-server"
      ],
      "env": {
        "BRAVE_API_KEY": "<BRAVE_API_KEY>"
      }
    }
  }
}
```

**DeepSeek Harness** — Arquivo: `brave-search-mcp-server.cordis.yml  →  dsh web --patch ./brave-search-mcp-server.cordis.yml`

```yaml
- insert:
    - id: mcp-brave-search-mcp-server
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: brave-search-mcp-server
        transport: stdio
        command: npx
        args: ["-y","@brave/brave-search-mcp-server"]
        env: {"BRAVE_API_KEY":"<BRAVE_API_KEY>"}
        cwd: !!js process.cwd()
```

</details>

<a id="dsh-modsearch"></a>

### Web search for text-only agents

[liustack/modsearch](https://github.com/liustack/modsearch) — `Plugin nativo` · ★ 1.1k · Licença: MIT · Funciona com: DeepSeek Harness apenas

Conecta buscas ao vivo na web e no X (Twitter) a agentes somente texto, retornando evidências estruturadas em JSON com resultados de busca, conteúdo de páginas e citações.

**Alternativas:**

- [DDDMUC/dsh-free-search](https://github.com/DDDMUC/dsh-free-search) (★ 2.1k) — Adiciona 7 motores gratuitos/pagos (DuckDuckGo, Bing, SearXNG, Exa, Perplexity, DeepSeek) com failover automático e UI para chaves de API.
- [anweat/dsh-web-search-pro](https://github.com/anweat/dsh-web-search-pro) (★ 95) — Adiciona cache de resultados SQLite+LRU e roteia buscas para mecanismos específicos de sites como GitHub, Bilibili, YouTube e Reddit.
- [A3Boy/dsh-web-tools](https://github.com/A3Boy/dsh-web-tools) (★ 49) — Adiciona pools de chaves próprias (BYOK) entre múltiplos provedores de busca, com monitoramento de saúde e fallback determinístico.
- [yinnho/aginxbrowser#dsh-aginxbrowser](https://github.com/yinnho/aginxbrowser/tree/main/dsh-aginxbrowser) — Adiciona busca agregada em 14 motores e uma URL de visualização ao vivo para que um humano acompanhe e assuma a navegação.

<details><summary>Instalar</summary>

**DeepSeek Harness**

```bash
dsh plugin --profile web add github:liustack/modsearch
```

</details>

<a id="dsh-dsh-browser"></a>

### Real browser automation and control

[wqty123/dsh-browser](https://github.com/wqty123/dsh-browser) — `Plugin nativo` · ★ 224 · Licença: MIT · Funciona com: DeepSeek Harness apenas

Dá ao agente uma janela Electron nativa e compartilhada, controlada via CDP com 20 ferramentas (abrir páginas, snapshots, formulários, screenshots, downloads, detecção de CAPTCHA), enquanto um humano pode acompanhar e assumir o controle.

**Alternativas:**

- [anweat/dsh-browser](https://github.com/anweat/dsh-browser) (★ 34) — Empacota Playwright e Chromium como dependências locais do plugin, com fallback de reuso global e 9 ferramentas de navegador.
- [stuarthu/dsh-chrome](https://github.com/stuarthu/dsh-chrome) (★ 13) — Adiciona um painel lateral no Chrome que permite ao agente ler a página atual e capturar tráfego HTTP.
- [Tencent/BrowserSkill#dsh-plugin-browserskill](https://github.com/Tencent/BrowserSkill/tree/main/packages/dsh-plugin-browserskill) — Controla janelas do Chrome/Edge com observações de acessibilidade e VOM, e sobreposição ao vivo na Web UI para controlar várias sessões.
- [Viger1/dsh-pilot](https://github.com/Viger1/dsh-pilot) (★ 1) — Navega e age sobre elementos usando referências de acessibilidade, aplicando a política de origem conforme a postura de aprovação da sessão.

<details><summary>Instalar</summary>

**DeepSeek Harness**

```bash
dsh plugin --profile web add github:wqty123/dsh-browser
```

</details>

<a id="dsh-dsh-plugin"></a>

### Control the Tabbit Browser

[Tabbit-Browser/dsh-plugin](https://github.com/Tabbit-Browser/dsh-plugin) — `Plugin nativo` · ★ 139 · Licença: MIT · Funciona com: DeepSeek Harness apenas

Dá ao agente controle do Tabbit Browser: carrega automaticamente uma skill complementar, detecta versões qualificadas do Tabbit (1.9.0+), verifica o runtime tabbit-cli e baixa o instalador oficial correspondente quando necessário.

<details><summary>Instalar</summary>

**DeepSeek Harness**

```bash
dsh plugin --profile web add github:Tabbit-Browser/dsh-plugin
```

</details>

<a id="dsh-dsh-read-url"></a>

### Fetch pages as clean readable text

[2672243194/dsh-read-url](https://github.com/2672243194/dsh-read-url) — `Plugin nativo` · ★ 25 · Licença: MIT · Funciona com: DeepSeek Harness apenas

Lê qualquer página da web extraindo apenas o conteúdo principal: detecção automática de charset (GBK/GB2312/UTF-8/Big5), remoção de ruído, continuação por offset, renderização opcional de SPA, leituras em lote e rastreamento de sites.

<details><summary>Instalar</summary>

**DeepSeek Harness**

```bash
dsh plugin --profile web add github:2672243194/dsh-read-url
```

</details>

<a id="dsh-dsh-jiey-browser"></a>

### Control the Jiey Browser via MCP

[jiewaigongxing/dsh-jiey-browser](https://github.com/jiewaigongxing/dsh-jiey-browser) — `Plugin nativo` · ★ 4 · Licença: MIT · Funciona com: DeepSeek Harness apenas

Controla o Jiey Browser a partir do DeepSeek Harness via MCP: navegar, capturar snapshots, agir sobre elementos, ler conteúdo, tirar screenshots e gerenciar abas em um perfil real do Chromium.

<details><summary>Instalar</summary>

**DeepSeek Harness**

```bash
dsh plugin --profile web add github:jiewaigongxing/dsh-jiey-browser
```

</details>

<a id="dsh-dsh-verify"></a>

### Headless browser acceptance testing

[263311487-ux/dsh-verify](https://github.com/263311487-ux/dsh-verify) — `Plugin nativo` · ★ 2 · Licença: MIT · Funciona com: DeepSeek Harness apenas

Executa testes de aceitação independentes sobre entregas feitas pelo agente: recebe uma especificação em JSON e retorna um veredito de aprovação/reprovação a partir de uma instância real do Chromium.

**Alternativas:**

- [Viger1/dsh-preview](https://github.com/Viger1/dsh-preview) (★ 0) — Abre a página recém-construída e lê o DOM renderizado, estilos computados, saída do console e uma captura de tela, via skill inclusa.

<details><summary>Instalar</summary>

**DeepSeek Harness**

```bash
dsh plugin --profile web add github:263311487-ux/dsh-verify
```

</details>

<a id="mcp-fetch"></a>

### Fetch (reference)

[Fetch (reference)](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch) — `Servidor MCP` · Licença: ver repo · Funciona com: Todos os clientes

Servidor de referência que busca uma URL e converte a página em Markdown para o agente.

<details><summary>Instalar</summary>

**Claude Code**

Pré-requisito: `Requires uv (https://docs.astral.sh/uv/).`

```bash
claude mcp add --transport stdio fetch -- uvx mcp-server-fetch
```

**Codex CLI**

Pré-requisito: `Requires uv (https://docs.astral.sh/uv/).`

```bash
codex mcp add fetch -- uvx mcp-server-fetch
```

**Gemini CLI**

Pré-requisito: `Requires uv (https://docs.astral.sh/uv/).`

```bash
gemini mcp add fetch uvx mcp-server-fetch
```

**Cursor** — Arquivo: `.cursor/mcp.json (or ~/.cursor/mcp.json)`

Pré-requisito: `Requires uv (https://docs.astral.sh/uv/).`

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": [
        "mcp-server-fetch"
      ]
    }
  }
}
```

**VS Code (Copilot)** — Arquivo: `.vscode/mcp.json`

Pré-requisito: `Requires uv (https://docs.astral.sh/uv/).`

```json
{
  "servers": {
    "fetch": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "mcp-server-fetch"
      ]
    }
  }
}
```

**OpenCode** — Arquivo: `opencode.json`

Pré-requisito: `Requires uv (https://docs.astral.sh/uv/).`

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "fetch": {
      "type": "local",
      "command": [
        "uvx",
        "mcp-server-fetch"
      ],
      "enabled": true
    }
  }
}
```

**Cline** — Arquivo: `cline_mcp_settings.json (Cline → MCP Servers → Configure)`

Pré-requisito: `Requires uv (https://docs.astral.sh/uv/).`

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": [
        "mcp-server-fetch"
      ]
    }
  }
}
```

**Windsurf** — Arquivo: `~/.codeium/windsurf/mcp_config.json`

Pré-requisito: `Requires uv (https://docs.astral.sh/uv/).`

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": [
        "mcp-server-fetch"
      ]
    }
  }
}
```

**Zed** — Arquivo: `~/.config/zed/settings.json (or .zed/settings.json)`

Pré-requisito: `Requires uv (https://docs.astral.sh/uv/).`

```json
{
  "context_servers": {
    "fetch": {
      "source": "custom",
      "command": "uvx",
      "args": [
        "mcp-server-fetch"
      ]
    }
  }
}
```

**Goose** — Arquivo: `~/.config/goose/config.yaml`

Pré-requisito: `Requires uv (https://docs.astral.sh/uv/).`

```yaml
extensions:
  fetch:
    type: stdio
    cmd: uvx
    args: ["mcp-server-fetch"]
    enabled: true
```

**Kiro** — Arquivo: `.kiro/settings/mcp.json (or ~/.kiro/settings/mcp.json)`

Pré-requisito: `Requires uv (https://docs.astral.sh/uv/).`

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": [
        "mcp-server-fetch"
      ]
    }
  }
}
```

**Roo Code** — Arquivo: `.roo/mcp.json`

Pré-requisito: `Requires uv (https://docs.astral.sh/uv/).`

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": [
        "mcp-server-fetch"
      ]
    }
  }
}
```

**DeepSeek Harness** — Arquivo: `fetch.cordis.yml  →  dsh web --patch ./fetch.cordis.yml`

Pré-requisito: `Requires uv (https://docs.astral.sh/uv/).`

```yaml
- insert:
    - id: mcp-fetch
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: fetch
        transport: stdio
        command: uvx
        args: ["mcp-server-fetch"]
        env: {}
        cwd: !!js process.cwd()
```

</details>
