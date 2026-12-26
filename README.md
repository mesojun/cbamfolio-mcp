# CBAMFolio MCP

Deterministic EU CBAM and UK CBAM 2027 cost calculator API and remote MCP server. CBAMFolio estimates embedded-emissions CBAM certificate liability from statutory default values, free-allocation benchmarks, the CBAM factor, and published certificate prices, compares default values against verified actual emissions, and checks CN codes against the proposed 2028 downstream scope. Every response carries the dataset version and the regulation citations behind each figure. The engine is deterministic: the same inputs return the same result, so an LLM does not have to do the regulatory arithmetic itself.

Live app: [https://cbamfolio.com](https://cbamfolio.com)

Developer docs and interactive sandbox: [https://cbamfolio.com/developers](https://cbamfolio.com/developers)

Remote MCP endpoint (Streamable HTTP, JSON-RPC 2.0): `https://cbamfolio.com/api/mcp`

Official MCP Registry name: `com.cbamfolio/cbamfolio`

Calculation and budgeting software only. CBAMFolio is not a customs broker, tax advisor, legal counsel, or accredited CBAM verifier, and it does not file or submit declarations to the EU CBAM Registry or UK HMRC.

## What CBAMFolio does

- **EU CBAM cost.** Certificates required and euro liability for an import, using default values and mark-ups (Implementing Regulation (EU) 2025/2621 as corrected by (EU) 2026/1740), free-allocation benchmarks (Implementing Regulation (EU) 2025/2620), the CBAM factor, and the published quarterly certificate price.
- **UK CBAM 2027.** Sterling liability from HMRC CBAM rates and UK default values, plus the £50,000 registration threshold check.
- **Default vs actual savings.** Compares the default-value cost with a verified actual direct-emissions intensity.
- **2028 downstream scope.** Checks whether a CN code appears on the proposed downstream extension lists.

The free sandbox needs no key and is rate-limited. Paid API and MCP quota is unlocked with a Gumroad license key.

## Free calculators

No login required:

- EU CBAM cost: [https://cbamfolio.com/calculators/eu-cbam-cost](https://cbamfolio.com/calculators/eu-cbam-cost)
- UK CBAM 2027: [https://cbamfolio.com/calculators/uk-cbam-2027](https://cbamfolio.com/calculators/uk-cbam-2027)
- Default vs actual savings: [https://cbamfolio.com/calculators/default-vs-actual-savings](https://cbamfolio.com/calculators/default-vs-actual-savings)
- CBAM cash-flow planner: [https://cbamfolio.com/calculators/cbam-cashflow-planner](https://cbamfolio.com/calculators/cbam-cashflow-planner)
- Downstream 2028 scope: [https://cbamfolio.com/calculators/downstream-2028-scope](https://cbamfolio.com/calculators/downstream-2028-scope)
- Batch CSV: [https://cbamfolio.com/calculators/batch-csv](https://cbamfolio.com/calculators/batch-csv)

## Remote MCP client setup

Use this remote server URL in Cursor, Claude Desktop, Windsurf, and other clients that support Streamable HTTP MCP:

```json
{
  "mcpServers": {
    "cbamfolio": {
      "type": "http",
      "url": "https://cbamfolio.com/api/mcp"
    }
  }
}
```

The same config is in [`mcp-config.json`](mcp-config.json). The registry metadata is in [`server.json`](server.json).

Handshake (no key):

```bash
curl -sS https://cbamfolio.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"example","version":"1.0"}}}'
```

The live server answers `initialize` with `serverInfo.name` `cbamfolio`, version `2026.12`, protocol `2025-03-26`.

List tools:

```bash
curl -sS https://cbamfolio.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## MCP tools

These four tools were returned by a live `tools/list` call to `POST https://cbamfolio.com/api/mcp`.

### `calculate_eu_cbam`

Calculate EU CBAM certificates and euro liability. REST equivalent: `POST /api/v1/eu-cbam`.

| Parameter | Type | Required |
| --- | --- | --- |
| `cnCode` | string | yes |
| `originCountry` | string | yes |
| `tonnes` | number | yes |
| `importYear` | number | yes |
| `importQuarter` | string | yes |
| `emissionsBasis` | string | yes |

```bash
curl -sS https://cbamfolio.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"calculate_eu_cbam","arguments":{"cnCode":"7208","originCountry":"TR","tonnes":1000,"importYear":2026,"importQuarter":"Q3","emissionsBasis":"default"}}}'
```

Verified result for this call: net liability **€109,901.32** (Turkey hot-rolled flat steel, CN 7208, 1,000 t, 2026 Q3, default basis; dataset `eu-cbam-2026.12`).

### `calculate_uk_cbam_2027`

Calculate UK CBAM 2027 liability and the £50,000 threshold. REST equivalent: `POST /api/v1/uk-cbam`.

| Parameter | Type | Required |
| --- | --- | --- |
| `cnCode` | string | yes |
| `originCountry` | string | no |
| `tonnes` | number | yes |
| `emissionsBasis` | string | yes |
| `annualImportValueGbp` | number | no |

```bash
curl -sS https://cbamfolio.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"calculate_uk_cbam_2027","arguments":{"cnCode":"7208","originCountry":"TR","tonnes":1000,"emissionsBasis":"default","annualImportValueGbp":75000}}}'
```

Verified result for this call: liability **£33,469.20** (CN 7208, 1,000 t, UK default basis, Q1 2027; dataset `uk-cbam-2027.q1`).

### `compare_default_vs_actual`

Compare default and verified actual CBAM cost. REST equivalent: `POST /api/v1/savings`.

| Parameter | Type | Required |
| --- | --- | --- |
| `cnCode` | string | yes |
| `originCountry` | string | yes |
| `tonnes` | number | yes |
| `actualDirectTco2PerT` | number | yes |

```bash
curl -sS https://cbamfolio.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"compare_default_vs_actual","arguments":{"cnCode":"7208","originCountry":"TR","tonnes":1000,"actualDirectTco2PerT":1.8}}}'
```

### `check_downstream_scope`

Check a CN code against the 2028 downstream proposal lists. REST equivalent: `POST /api/v1/downstream`.

| Parameter | Type | Required |
| --- | --- | --- |
| `cnCode` | string | yes |

```bash
curl -sS https://cbamfolio.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"check_downstream_scope","arguments":{"cnCode":"7208"}}}'
```

## REST API

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/v1/eu-cbam` | EU CBAM certificates and euro liability |
| POST | `/api/v1/uk-cbam` | UK CBAM 2027 liability and threshold |
| POST | `/api/v1/savings` | Default vs actual comparison |
| POST | `/api/v1/downstream` | 2028 downstream scope check |
| GET | `/api/mcp` | MCP endpoint metadata |
| POST | `/api/mcp` | MCP JSON-RPC 2.0 |

EU example:

```bash
curl -sS https://cbamfolio.com/api/v1/eu-cbam \
  -H "Content-Type: application/json" \
  -d '{"cnCode":"7208","originCountry":"TR","tonnes":1000,"importYear":2026,"importQuarter":"Q3","emissionsBasis":"default"}'
```

## Pricing

Plans are listed at [https://cbamfolio.com/pricing](https://cbamfolio.com/pricing). Checkout is on Gumroad, the merchant of record.

- Importer Pro, $79/month: [https://mesojunster.gumroad.com/l/cbamfolio-pro](https://mesojunster.gumroad.com/l/cbamfolio-pro)
- Trade & Customs Team, $199/month: [https://mesojunster.gumroad.com/l/cbamfolio-team](https://mesojunster.gumroad.com/l/cbamfolio-team)
- Batch & API Credits, $49 one-time for 1,000 calls: [https://mesojunster.gumroad.com/l/cbamfolio-credits](https://mesojunster.gumroad.com/l/cbamfolio-credits)

## Policies and contact

- Terms: [https://cbamfolio.com/terms](https://cbamfolio.com/terms)
- Privacy: [https://cbamfolio.com/privacy](https://cbamfolio.com/privacy)
- Refunds: [https://cbamfolio.com/refund](https://cbamfolio.com/refund)
- Contact: jun@cbamfolio.com

Operator: Jun Kim (CBAMFolio), Republic of Korea.

## License

The documentation and configuration files in this repository are MIT licensed. See [LICENSE](LICENSE). The hosted CBAMFolio service is governed by its own terms.
