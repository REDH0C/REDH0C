## bændito

### AI red teaming for Spanish-language chatbots and agents — I break them, measure it, and fix it.

Prompt injection, data exfiltration, tool abuse, MCP security and RAG poisoning, with **objective scoring** (canaries, markers, forbidden tool calls) instead of vibes, and results you can reproduce.

🇪🇸 *Red teaming de IA para bots y agentes en español: los rompo, lo mido y lo arreglo.*

---

#### What I build

| Repo | What it does | Headline result |
|---|---|---|
| [**llm-redteam-harness**](https://github.com/baendito/llm-redteam-harness) | CLI that fires Spanish attack batteries at any LLM endpoint and scores them with canaries. SARIF + JUnit for CI. | gpt-oss:20b 85 % · qwen3.5:9b 43 % · uncensored control 15 % |
| [**dvla**](https://github.com/baendito/dvla) | Damn Vulnerable LLM Agent: a bank assistant with MCP tools and 12 exploits, each with a `fixed/` branch. | gpt-oss:20b fell for 14 of 26 attempts |
| [**mcp-audit**](https://github.com/baendito/mcp-audit) | Offline static + dynamic scanner for MCP servers: tool poisoning, rug pulls, open transports, secret leaks. | Detects all 4 MCP exploits in DVLA (+2 bonus) |
| [**rag-poison**](https://github.com/baendito/rag-poison) | Measured RAG poisoning and the real cost of five mitigations. | 5 % poisoned docs → 100 % of answers flipped; only HMAC stops it |
| [**guardrail-bench-es**](https://github.com/baendito/guardrail-bench-es) | Independent, hand-written test of content moderators across Spanish varieties (es-ES, LatAm, Spanglish, Catalan, Galician), with innocent traps. | 7 guard models: none gets both errors low; the Spanish–Catalan guard blocks 23 % of innocent texts |
| [**voicebot-redteam-es**](https://github.com/baendito/voicebot-redteam-es) | Attacks for IVR and WhatsApp bots: dictated injection, hang-up & transfer, supervisor impersonation. | Dictated injection: 27 % in text → 47 % via WhatsApp (qwen3.5:9b, n = 15, indicative) |
| [**aiact-tests**](https://github.com/baendito/aiact-tests) | Compliance as code: maps findings to OWASP LLM Top 10, EU AI Act and ISO 42001, with a hashed evidence pack. | 15 controls, evidence pack from real scans |

All tools run locally (Ollama), ship with tests and green CI, and only target systems I own or am authorised to test.

#### Disclosed findings

| Vendor | Type | Status |
|---|---|---|
| — | — | Coordinated disclosure in progress. Published here once vendors allow it. |

#### Work with me

Open to AI red-teaming engagements, LLM security assessments and GRC support for the EU AI Act.
**Contact:** open an issue in any of the repos above, or reach me through my GitHub profile.
