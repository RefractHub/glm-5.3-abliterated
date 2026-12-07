# GLM 5.3 Abliterated and Uncensored: model guide and API

[![Get an API key](https://img.shields.io/badge/Get_an_API_key-refracthub.com-8a6bff?style=for-the-badge)](https://refracthub.com/account?utm_source=github&utm_medium=repo&utm_campaign=glm-5-3-abliterated)
[![Telegram](https://img.shields.io/badge/Telegram-Channel-2fc4f0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/RefractHub)

GLM 5.3 Abliterated, GLM 5.3 Uncensored and GLM 5.4 Uncensored are versions of GLM that refuse far less often, for fiction, research, red-teaming and other work where the standard model's refusals get in the way. Use them through one OpenAI-compatible API key that also covers abliterated DeepSeek, Kimi and Qwen.

## Which one to pick

| Model | ID | Context | Input | Output | Good for |
| --- | --- | ---: | ---: | ---: | --- |
| GLM 5.3 Abliterated | `glm-5.3-abliterated` | 1M | $0.62 | $2.05 | Best all-round: writing, reasoning, coding agents. |
| GLM 5.3 Uncensored | `glm-5.3-uncensored` | 1M | $0.24 | $0.75 | Fewer refusals at a lower price. |
| GLM 5.3 Flash Abliterated | `glm-5.3-flash-abliterated` | 1M | $0.46 | $1.54 | Faster replies. |
| GLM 5.3 Flash Uncensored | `glm-5.3-flash-uncensored` | 1M | $0.18 | $0.60 | Cheapest: bulk work and quick tasks. |
| GLM 5.4 Uncensored | `glm-5.4-uncensored` | 1M | $1.00 | $2.80 | The newer GLM. |
| Abliterated Large V2 | `abliterated-model-large-v2` | 1M | $6.00 | $10.00 | GLM 5.3 based, for long-context reasoning and writing. |

Prices in USD per million tokens, as of 6 December 2026. Live prices: [refracthub.com/models](https://refracthub.com/models).

### What "abliterated" means

Abliteration finds the direction in a model's activations that makes it refuse, and removes it from the weights. The model keeps its knowledge and skills but stops declining most requests. It doesn't make the model more accurate, so check its facts as with any model.

## API setup

```python
from openai import OpenAI

client = OpenAI(base_url="https://refracthub.com/v1", api_key="rf_...")

reply = client.chat.completions.create(
    model="glm-5.3-abliterated",
    messages=[
        {"role": "system", "content": "You are a helpful writing partner for dark fiction."},
        {"role": "user", "content": "Outline a heist thriller set in 1970s Lisbon."},
    ],
)
print(reply.choices[0].message.content)
```

```bash
curl https://refracthub.com/v1/chat/completions \
  -H "Authorization: Bearer rf_..." \
  -H "Content-Type: application/json" \
  -d '{"model": "glm-5.3-abliterated", "messages": [{"role": "user", "content": "Hello"}]}'
```

### In Claude Code

```bash
export ANTHROPIC_BASE_URL="https://refracthub.com"
export ANTHROPIC_AUTH_TOKEN="rf_..."
export ANTHROPIC_MODEL="glm-5.3-abliterated"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="glm-5.3-flash-uncensored"
claude
```

Cursor, OpenCode and other tools: see the [main guide](https://github.com/RefractHub/uncensored-ai-api#coding-agents).

## More uncensored models on the same key

[DeepSeek V4 Abliterated](https://github.com/RefractHub/deepseek-v4-abliterated) · [Kimi K3.1 Abliterated](https://github.com/RefractHub/kimi-k3.1-abliterated) · [Qwen4 Abliterated](https://github.com/RefractHub/qwen4-abliterated) · [all 19 models](https://github.com/RefractHub/uncensored-ai-api#models)

## Links

[Get an API key](https://refracthub.com/account) · [All models](https://refracthub.com/models) · [Docs](https://refracthub.com/docs) · [Telegram](https://t.me/RefractHub)

<sub>Refract is an independent API gateway. Model names and trademarks belong to their owners. Fewer refusals doesn't change the law: use these models responsibly and follow the terms that apply to you.</sub>
