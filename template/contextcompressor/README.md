# ContextCompressor

**ContextCompressor** is an AI-powered context compression service that intelligently reduces the token count of long prompts and conversation histories before sending them to Large Language Models (LLMs). By preserving core semantics while eliminating redundancy, it can reduce token usage by up to 80%, significantly cutting your LLM API costs.

## Key Features

**Smart Semantic Compression**: Uses NLP-based extractive and abstractive summarization to retain the most important information while removing redundant content.

**Entity & Keyword Preservation**: Automatically identifies and protects critical entities such as names, dates, technical terms, and code identifiers from being compressed away.

**Adjustable Compression Levels**: Choose from three compression modes to balance cost savings with information retention:
- `light`: Retains ~80% of original content — minimal information loss
- `medium`: Retains ~50% of original content — balanced cost savings (default)
- `heavy`: Retains ~20% of original content — maximum cost savings

**Code-Aware Processing**: A dedicated `preserve_code` mode ensures that code blocks remain intact and syntactically valid during compression.

**Real-Time Savings Metrics**: Every API response includes `original_tokens`, `compressed_tokens`, and `savings_percentage` so you can track exactly how much you're saving.

## Pricing

ContextCompressor uses a transparent, usage-based pricing model designed to ensure your total cost (compression fee + LLM API fee) is always lower than calling the LLM directly without compression.

| Tier | Monthly Input Tokens | Rate |
|---|---|---|
| Free | 0 – 100,000 | Free |
| Basic | 100,001 – 1,000,000 | $0.001 / 1,000 tokens |
| Enterprise I | 1,000,001 – 10,000,000 | $0.0008 / 1,000 tokens |
| Enterprise II | > 10,000,000 | $0.0005 / 1,000 tokens |

**Example ROI**: Compressing a 10,000-token context to 40% (4,000 tokens) before sending to GPT-4 saves 50% of total API costs, even after paying the compression fee.

## API Usage

### Compress Context

```
POST /api/v1/compress
Content-Type: application/json

{
  "text": "Your long context or conversation history here...",
  "level": "medium",
  "preserve_code": false
}
```

### Response

```json
{
  "compressed_text": "Compressed version of your context...",
  "original_tokens": 10000,
  "compressed_tokens": 4800,
  "savings_percentage": 52.0
}
```

## Environment Variables

| Variable | Description | Required |
|---|---|---|
| `OPENAI_API_KEY` | OpenAI API key for LLM-based compression | Yes |
| `DEFAULT_COMPRESSION_LEVEL` | Default compression level (`light`/`medium`/`heavy`) | No (default: `medium`) |

## Use Cases

ContextCompressor is ideal for developers building AI chatbots with long conversation histories, RAG (Retrieval-Augmented Generation) pipelines with large document contexts, automated agents that accumulate extensive tool call histories, and any application where LLM API costs are a concern.
