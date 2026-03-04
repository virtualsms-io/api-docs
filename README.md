# VirtualSMS API Documentation

Official API documentation for [VirtualSMS](https://virtualsms.io) — SMS verification for developers.

## 📖 Interactive Docs

**[virtualsms.io/api](https://virtualsms.io/api)** — Full OpenAPI spec with interactive explorer

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/services` | List all available services |
| `GET` | `/api/v1/services/{service}/countries` | Countries for a service |
| `GET` | `/api/v1/public/numbers` | Free shared numbers |
| `POST` | `/api/v1/activations` | Purchase an activation |
| `GET` | `/api/v1/activations/{id}/sms` | Check for received SMS |
| `POST` | `/api/v1/rentals` | Rent a number long-term |

## Authentication

All authenticated endpoints require a Bearer token:

```
Authorization: Bearer YOUR_API_KEY
```

Get your API key at [virtualsms.io/settings](https://virtualsms.io/settings)

## Features

- 🔒 **Real SIM cards** — Not VoIP or virtual numbers
- 🌍 **145+ countries** — EU SIM cards + global coverage
- ⚡ **Instant delivery** — Codes in seconds
- 💰 **Pay per use** — No subscriptions, deposit and use
- 🔌 **Simple REST API** — JSON in, JSON out

## Examples

See [examples repo](https://github.com/virtualsms-io/examples) for Python, Node.js, and cURL samples.

## Links

- 🌐 [virtualsms.io](https://virtualsms.io)
- 💻 [Code Examples](https://github.com/virtualsms-io/examples)
- 📝 [Blog](https://virtualsms.io/blog)

## License

MIT
