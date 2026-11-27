[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Shqip** | [Srpski](README.sr.md)

# Kërkim ligjor zyrtar për asistentin tuaj AI — Kosova (`xk-legal-mcp`)

Ky server falas Model Context Protocol (MCP) vetëm për lexim lidh aplikacionin tuaj AI (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) me fletoret zyrtare dhe bazat e vendimeve gjyqësore për **Kosova** (gjykatat e shkallës së parë / themelore, gjykatat e apelit dhe gjykatat e larta / supreme e kushtetuese).

**Falas & Open Source (MIT) · Vetëm lexim nga portalet zyrtare · Pa çelësa API · Nuk prek skedarët personalë · Çinstalim me 1 klik**

---

## Instalim i lehtë (Pa programim, pa ZIP)

> [!TIP]
> **Instalues me 1 skedar (Pa nevojë për ZIP):** Shkarkoni vetëm skedarin e mëposhtëm dhe klikoni dy herë — ai shkarkon automatikisht të gjithë skedarët e nevojshëm nga GitHub në sfond dhe hap dritaren vizuale të instalimit. ZIP-i i plotë (`<> Code` → `Download ZIP`) mbetet opsional.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/xk-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/xk-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Dëshironi më shumë se një vend? Përdorni **[Instaluesin e unifikuar për shumë vende (jurisatlas/cli)](https://github.com/jurisatlas/cli)** ose **[serverin e unifikuar (jurisatlas-mcp)](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Shkarkoni 1 skedar:** Klikoni lidhjen Windows (`.bat`) ose macOS (`.command`) më sipër (ose opsionalisht ZIP-in e plotë).
2. **Klikoni dy herë për ta nisur:** Nisësi shkarkon automatikisht skedarët e përditësuar nga GitHub në sfond dhe hap instaluesin vizual.
3. **Lidhja me aplikacionet AI:** Kontrolloni aplikacionet e zbuluara automatikisht (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), klikoni **Install to Selected AI Clients** dhe rinisni aplikacionin AI.

**Shënim për ChatGPT Desktop / Web & Claude Web:** Këto aplikacione lidhen përmes një URL-je HTTPS MCP në distancë (`--transport streamable-http`, shih më poshtë).

### Si të lidheni me lidhje MCP ose JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `xk-legal-mcp` via `https://github.com/jurisatlas/xk-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `xk-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Shihni paralajmërim Windows SmartScreen ose macOS Gatekeeper? (Normale & e Sigurt)</b></summary>

- **Windows (SmartScreen):** Klikoni **More info** → **Run anyway**.
- **macOS (Gatekeeper / Sequoia):** Hapni **System Settings → Privacy & Security** dhe klikoni **Open Anyway**.

</details>

**Siguria & Çinstalimi me 1 klik:** Funksionon vetëm në modalitetin e leximit në portalet publike zyrtare dhe nuk prek asnjë skedar personal. Për çinstalim, rihapni instaluesin dhe klikoni **Uninstall / Remove**.

---

## Provojeni menjëherë: 3 shembuj pyetjesh

1. > Verifiko citimin `AGJ 123/2024 or Ligji Nr. 08/L-123` në regjistrat zyrtarë për Kosova, trego nëse është konfirmuar zyrtarisht dhe përmblidh rregullin ligjor.
2. > Kërko legjislacionin në fuqi dhe praktikën gjyqësore për Kosova mbi një çështje konkrete ligjore me lidhje zyrtare.
3. > Paraqit hierarkinë gjyqësore me 3 shkallë për Kosova për një mosmarrëveshje civile ose administrative dhe gjej vendime të fundit të apelit.

---

## Shkallët e gjyqësorit dhe burimet zyrtare

| Shkalla gjyqësore | Gjykatat e mbuluara |
|:---|:---|
| **Shkalla e Parë** | 7 Gjykatat Themelore (Basic Courts: Prishtinë, Prizren, Pejë, Gjilan, Gjakovë, Mitrovicë, Ferizaj) & Gjykata Komerciale (First Instance Chambers) |
| **Gjykatat e Apelit** | Gjykata e Apelit e Kosovës (Court of Appeals in Prishtinë) & Gjykata Komerciale (Second Instance Chambers) |
| **Gjykata e Lartë / Supreme & Kushtetuese** | Gjykata Supreme e Kosovës (supreme.gjyqesori-rks.org) & Gjykata Kushtetuese (gjk-ks.org) |

- **Gazeta Zyrtare e Republikës së Kosovës (gzk.rks-gov.net Official Gazette):** [https://gzk.rks-gov.net](https://gzk.rks-gov.net) (`gzk.rks-gov.net`, `kuvendikosoves.org`, `rks-gov.net`)
- **Këshilli Gjyqësor i Kosovës - Regjistri i Vendimeve Gjyqësore (gjyqesori-rks.org):** [https://www.gjyqesori-rks.org/aktgjykimet/](https://www.gjyqesori-rks.org/aktgjykimet/) (`gjk-ks.org`, `gjyqesori-rks.org`, `rks-gov.net`)

---

<details>
<summary><b>Referenca teknike për zhvilluesit (6 mjete MCP, 3 prompts, uvx, JSON manual & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Kosovo. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Kosovo, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Court of Appeals (Gjykata e Apelit), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Kosovo. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Kosovo citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/xk-legal-mcp/archive/refs/heads/main.zip xk-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/xk-legal-mcp/archive/refs/heads/main.zip xk-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "xk-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/xk-legal-mcp/archive/refs/heads/main.zip",
        "xk-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "xk-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/xk-legal-mcp/archive/refs/heads/main.zip",
        "xk-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Jo këshillë ligjore:** JurisAtlas është mjet ndihmës kërkimi. Verifikoni gjithmonë tekstet në fletoret zyrtare. Vetëm `VERIFIED_OFFICIAL_RECORD` vjen nga një API zyrtare; `UNCONFIRMED_WEB_MATCH` kërkon verifikim manual. ([MIT License](../LICENSE))
