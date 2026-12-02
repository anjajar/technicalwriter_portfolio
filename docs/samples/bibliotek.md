---
title: API reference
description: REST API reference and getting-started tutorial for [project].
---

# API reference – [Project]

!!! info "About this sample"
    | | |
    |---|---|
    | **Audience** | [e.g. Developers integrating with the API for the first time] |
    | **Document type** | [Reference + getting-started tutorial] |
    | **Tools** | [e.g. OpenAPI 3.1, Markdown, Postman] |
    | **My role** | [Sole author] |
    | **Context** | [e.g. Written for a public API with no existing docs] |

---

<!-- ===== The sample itself starts here ===== -->

## Getting started

### Authentication

[How to get and use a token.]

```bash
curl -H "Authorization: Bearer $TOKEN" https://api.example.com/v1/items
```

## Endpoints

### List items

`GET /v1/items`

Returns a paginated list of items.

**Query parameters**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `limit` | integer | No | Maximum number of items to return. Default: `20`. |
| `cursor` | string | No | Pagination cursor from a previous response. |

**Example request**

```bash
curl "https://api.example.com/v1/items?limit=2" \
  -H "Authorization: Bearer $TOKEN"
```

**Example response**

```json
{
  "items": [
    { "id": "itm_123", "name": "Example" }
  ],
  "next_cursor": "abc"
}
```

**Errors**

| Status | Meaning |
|--------|---------|
| `401` | Missing or invalid token. |
| `429` | Rate limit exceeded. Retry after the time in the `Retry-After` header. |

<!-- ===== The sample itself ends here ===== -->

---

## Notes on approach

- **[Decision]:** [Why.]

## What I would do differently

[One or two sentences.]
