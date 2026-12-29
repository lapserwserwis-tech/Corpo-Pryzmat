# Corpo Pryzmat 1.0.0 beta (r13) — Provider tests

[User guide](User-guide.md) · [PDF](User-guide.pdf) · [Release notes](Release-notes.md)

**Evidence reviewed on 29 December 2026.** The following results are historical. No live provider run on r13 is confirmed here. The separate MCP project creation and readback test used no model. Mixed means outcomes or conditions varied between trials. A catalog entry does not guarantee current availability, pricing or support for every route.

## Local Ollama measurements, 29 December 2026

These timings come from r12, an internal pre-release test build. The first public beta (r13) is for fresh installations only. Do not install over an existing copy.

Three requests returned text. The second continued the first conversation. The first run used `qwen2.5:0.5b-instruct`. Three screenshots documented that single cold start. Later prompts differed and their startup conditions were not established.

| Request | First text | Completed | Response quality |
|---|---:|---:|---|
| 1 · cold start | 84.12 s | 92.76 s | The model did not follow the instruction to reply only with OK. |
| 2 · different question | 2.12 s | 4.46 s | A reply arrived. Correctness was not assessed. |
| 3 · different question | 2.12 s | 8.21 s | The Polish reply was incoherent and referred back to the earlier OK request. |

The first run recorded 36 ms in the queue, 92.73 s of execution, 36.41 s loading and 7.08 s generating at 3.81 tokens/s. The second recorded 1.69 s loading and 103.78 ms generating at 269.8 tokens/s. These timings overlap. Do not add them together or infer a speedup, GPU usage or the cause of the delay. These observations do not establish r13 performance or answer quality.

## Real calls and local runs, 27–28 December 2026

| Service and model | Outcome | Observation |
|---|---|---|
| Groq · `openai/gpt-oss-120b` | Success | A full answer arrived after approval. Short tasks also returned correct answers. |
| Google · `gemini-3.1-flash-lite` | Success | The correct result `LAS-37` was also read by a second client. |
| Google Gemini · model unspecified | Response | A separate record contained `133`. The record does not identify the model. |
| NVIDIA · `nvidia/nemotron-3.5-lightning-30b-a3b` | Mixed | At 256 tokens the stream ended without text with `STREAM_TOKEN_LIMIT`. A later short answer was correct. The latest 1,024-token change has no confirmed live retest on the final beta. |
| NVIDIA · `nemotron-3-ultra-550b-a55b` | Failed | The tested route returned `PROVIDER_MODEL_NOT_FOUND`. |
| NVIDIA · `nemotron-3.5-bolt-e4b` | Timeout | The request timed out and was not retried. |
| Hugging Face · Llama-3.3-70B through SambaNova | Failed | The route rejected the request with `invalid_request_error`. Other routes were not established by this result. |
| Local Ollama · `qwen2.5:1.5b` and `qwen3:1.7b` | Mixed | Both answered, sometimes outside the requested format. See the separate checks below. |

### Local Ollama — complete answers and correct answers

An earlier isolated run used the real local engine. Thinking was disabled for Qwen3 at limits up to 256 tokens. Three questions and three randomness settings per model produced **18 complete answers in 18 attempts**. Only **8 of 18** met the requirements, including 5 of 9 for Qwen2.5 and 3 of 9 for Qwen3.

In later trials Qwen3 sometimes returned an empty answer at 256 tokens. The subsequent change addressing this case was checked only with a simulated response. The earlier complete answers do not validate that change.

## Simulated provider checks, 26 December 2026

An isolated copy passed **15 of 15** checks with simulated responses. The record lists four NVIDIA cases, one Groq case, OpenRouter, local Ollama and one each for Cerebras, Gemini, Hugging Face, Mistral, Together and Fireworks. It does not map every case to a route.

Only simulated evidence is available here for `z-ai/glm-5.3-flash`. OpenRouter used a fictional `:free` model. Neither online success nor the price of an actual model follows from that check.

## How to repeat a model check

Use your own account and key. Check rates, balance and limits before approving an online request. Use a short fictional example. Record date, version, model, route, token limit, time and result. Score text received, instructions followed and second-client read separately. After a timeout, check the original job and provider usage before retrying. Keep keys and account details out of the results.
