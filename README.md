# CPFHub.io for Swift: CPF lookup API for Brazil

🇺🇸 English · [🇧🇷 Português](#-português)

Look up a CPF, Brazil's individual taxpayer ID, and get the name, gender and date of birth in JSON.

> **There is no Swift package yet.** This repository only holds the draft manifest and planned examples, so nothing here can be installed. The API is plain HTTP and works from Swift today: use any HTTP client and follow the [CPF lookup reference](https://www.cpfhub.io/en/documentation/reference/cpf).

**10,000+ companies · 50M+ validations · Free plan: 50 credits/month, no credit card**

## Quick start

```bash
# Look up a CPF you are authorized to check
curl "https://api.cpfhub.io/cpf/$CPF" -H "x-api-key: $CPFHUB_API_KEY"
```

```json
{
  "success": true,
  "data": {
    "cpf": "12345678909",
    "name": "Fulano de Tal",
    "nameUpper": "FULANO DE TAL",
    "gender": "M",
    "birthDate": "15/06/1990",
    "day": 15,
    "month": 6,
    "year": 1990
  }
}
```

- 1 credit per CPF found. A CPF that is not found (404) uses no credits.
- On `429`, wait the number of seconds in the `Retry-After` header.
- Call the API from your server only. Never ship the key in a browser or mobile app.

## Also with the same API key

Real-time CPF status at Receita Federal, bulk lookup, CNPJ lookup and identity verification. See the [documentation](https://www.cpfhub.io/en/documentation/getting-started).

## Links

[Get an API key](https://app.cpfhub.io) · [Pricing](https://www.cpfhub.io/en/pricing) · [OpenAPI](https://www.cpfhub.io/openapi.yaml) · [MCP server for AI agents](https://github.com/CPFHub-io/cpfhub-mcp) · [All repositories](https://github.com/CPFHub-io)

CPFHub.io is a private company and is not affiliated with Receita Federal. Every lookup requires a legitimate purpose and a legal basis under LGPD, Brazil's data protection law.

---

## 🇧🇷 Português

API de consulta de CPF da [CPFHub.io](https://www.cpfhub.io): envie o CPF e receba nome, gênero e data de nascimento em JSON.

**Ainda não existe pacote para Swift.** Este repositório guarda só o rascunho do manifesto e exemplos planejados. A API é HTTP simples e já funciona em Swift: use qualquer cliente HTTP e siga a [referência da Consulta Simples](https://www.cpfhub.io/documentacao/referencia/cpf).

O plano Grátis tem 50 créditos por mês, sem cartão. CPF não encontrado não consome crédito. [Criar conta grátis](https://app.cpfhub.io) · [Documentação](https://www.cpfhub.io/documentacao/inicio) · [Preços](https://www.cpfhub.io/precos)
