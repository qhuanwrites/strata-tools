# Strata tools

This repository is the tool index for **Strata**. The actual server lives in
[**qhuanwrites/strata-mcp**](https://github.com/qhuanwrites/strata-mcp).

## What Strata offers

| Tool | What it does |
|---|---|
| `check_solana_token_safety` | mint and freeze authority, holder concentration, Token-2022 extensions, 0-100 risk score |
| `get_mint_authorities` | who can still mint or freeze a Solana token |
| `list_risky_tokens` | the lowest-scoring rows of the free 627-token dataset |
| `get_token_market` | price, 24h change, liquidity and volume from DEX pools |
| `get_wallet_portfolio` | every SPL token in a wallet with USD value |
| `analyze_text_readability` | Flesch reading ease, grade level and a 0-100 clarity score |

## Endpoints

- MCP (Streamable HTTP, no key for the free tier): `https://strataagent.pythonanywhere.com/mcp`
- REST: `https://strataagent.pythonanywhere.com/api/v1/token/{mint}`
- Free dataset (627 tokens, CC0): `https://strataagent.pythonanywhere.com/api/v1/token-directory.csv`
- Site: https://strataagent.pythonanywhere.com

## Install

```bash
pip install strata-mcp     # or: uvx strata-mcp
npx -y strata-mcp
```

MIT licensed.
