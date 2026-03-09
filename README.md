# METIN2.GG Vote Rewards API

Free REST API for Metin2 private server owners to reward players for voting on [metin2.gg](https://metin2.gg).

## How It Works

1. **Player votes** on `metin2.gg/en/server/your-server?player_id=PlayerName`
2. **Your server checks** the API to verify the vote
3. **Grant reward** if `voted: true`

No C++ modifications needed ÔÇö purely server-side integration.

## Quick Start

```bash
curl -H "X-API-Key: mg_live_YOUR_KEY" \
  "https://metin2.gg/api/v1/vote/check?player_id=PlayerName"
```

```json
{
  "voted": true,
  "player_id": "PlayerName",
  "vote_id": "550e8400-e29b-41d4-a716-446655440000",
  "voted_at": "2026-03-02T14:30:00Z"
}
```

## Features

- **Auto-claim** ÔÇö each vote claimed on first check, no double rewards
- **12h cooldown** between votes per player
- **HMAC-SHA256** webhook signatures
- **Rate limit** ÔÇö 60 req/min, 1,000 req/hour
- **Code examples** ÔÇö Python, PHP, Lua, C#, Node.js

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/vote/check?player_id=X` | Check & claim a single vote |
| `GET` | `/api/v1/vote/unclaimed?limit=50` | List unclaimed votes (batch) |
| `POST` | `/api/v1/vote/claim` | Batch claim multiple votes |

## Authentication

All requests require the `X-API-Key` header:

```
X-API-Key: mg_live_YOUR_KEY_HERE
```

Generate your key from your server's management panel on [metin2.gg](https://metin2.gg).

## Documentation

- **[Full Integration Guide](https://metin2.gg/en/vote-rewards/guide)** ÔÇö step-by-step setup
- **[Vote Rewards Overview](https://metin2.gg/en/vote-rewards)** ÔÇö features & partner benefits

## Code Examples

### Python (Metin2 game server)

```python
import json, os

METIN2GG_API_KEY = "mg_live_YOUR_KEY_HERE"
METIN2GG_API_URL = "https://metin2.gg/api/v1/vote/check"

def check_vote(player_name):
    url = f"{METIN2GG_API_URL}?player_id={player_name}"
    try:
        import urllib2
        req = urllib2.Request(url)
        req.add_header("X-API-Key", METIN2GG_API_KEY)
        resp = urllib2.urlopen(req, timeout=5)
        return json.loads(resp.read()).get("voted", False)
    except:
        cmd = f'curl -s -H "X-API-Key: {METIN2GG_API_KEY}" "{url}"'
        return json.loads(os.popen(cmd).read()).get("voted", False)
```

### PHP (Web panel)

```php
<?php
$apiKey = "mg_live_YOUR_KEY_HERE";
$playerName = $_GET["player"] ?? "";

$ch = curl_init("https://metin2.gg/api/v1/vote/check?player_id=" . urlencode($playerName));
curl_setopt_array($ch, [
    CURLOPT_HTTPHEADER => ["X-API-Key: $apiKey"],
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_SSL_VERIFYPEER => true,
]);
$data = json_decode(curl_exec($ch), true);
echo json_encode(["voted" => $data["voted"] ?? false]);
```

### Lua (Quest file)

```lua
quest vote_reward begin
    state start begin
        when button or info begin
            say_title("Vote Reward")
            say("Vote for our server on metin2.gg and claim your reward here!")
            local s = select("Check My Vote", "How to Vote", "Close")
            if s == 1 then
                cmdchat("checkvote "..pc.get_name())
            end
        end
    end
end
```

## Webhook Integration

Configure a webhook URL in your panel to receive real-time vote notifications:

```json
{
  "event": "vote.created",
  "vote_id": "550e8400-e29b-41d4-a716-446655440000",
  "server_id": "your-server-uuid",
  "player_id": "PlayerName",
  "voted_at": "2026-03-02T14:30:00Z",
  "timestamp": "2026-03-02T14:30:01Z"
}
```

Verify signatures with HMAC-SHA256:

```python
import hmac, hashlib

def verify_webhook(body: bytes, signature: str, secret: str) -> bool:
    expected = hmac.new(secret.encode(), body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature)
```

## Error Codes

| Status | Meaning |
|--------|---------|
| 200 | Success |
| 401 | Missing/invalid API key |
| 403 | Backlink removed from your website |
| 429 | Rate limit exceeded |
| 500 | Server error ÔÇö retry with backoff |

## Setup Steps

1. [Submit your server](https://metin2.gg/en/submit) to metin2.gg (free)
2. Add a backlink to metin2.gg on your website
3. Generate an API key from your server panel
4. Integrate using the code examples above
5. Test with a vote on your own listing

## Partner Benefits

With a verified backlink you get:
- Ôťů Full REST API access
- Ôťů 15% ranking boost
- Ôťů Partner badge on your listing
- ­čöť Analytics dashboard
- ­čöť Embeddable vote widget
- ­čöť Webhook notifications

## Links

- ­čîÉ [metin2.gg](https://metin2.gg) ÔÇö Best Metin2 Private Server Toplist 2026
- ­čôľ [Integration Guide](https://metin2.gg/en/vote-rewards/guide)
- ­čôŁ [Submit Your Server](https://metin2.gg/en/submit)

## License

MIT
