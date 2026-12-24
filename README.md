# Video-to-Prompt Cookbook, n8n Templates & Remote HTTP MCP (`PromptVV`)

Practical schemas, **n8n automation templates**, and **Remote HTTP MCP** examples for turning reference videos (up to 10 min / 1 GB) into structured shot-by-shot prompts for **Sora, Google Veo, Runway, Kling, Seedance, and Hailuo**.

- **Web Workbench (First video up to 90s free)**: [https://promptvv.com/en](https://promptvv.com/en)
- **Video to Prompt Generator**: [https://promptvv.com/en/video-to-prompt](https://promptvv.com/en/video-to-prompt)
- **Video-to-Prompt Tools Compared**: [https://promptvv.com/en/compare/video-to-prompt-tools](https://promptvv.com/en/compare/video-to-prompt-tools)
- **API & Remote HTTP MCP Docs**: [https://promptvv.com/en/developers](https://promptvv.com/en/developers)
- **USD Pricing (Monthly / Annual / $9.90 30-Day Pass)**: [https://promptvv.com/en/pricing](https://promptvv.com/en/pricing)

---

## 1. Remote HTTP MCP Configuration (Claude, Cursor, ChatGPT, n8n)

Connect any MCP-compatible client directly to PromptVV's hosted HTTP MCP endpoint:

```json
{
  "mcpServers": {
    "promptvv": {
      "url": "https://promptvv.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

Get your API key at [https://promptvv.com/en/developers#api-key](https://promptvv.com/en/developers#api-key).

---

## 2. Included in This Repo

- [`templates/n8n-video-to-prompt-product-swap.json`](templates/n8n-video-to-prompt-product-swap.json) — Importable **n8n workflow**: takes an uploaded video `upload_key` → submits an async PromptVV job → polls until `done` → adapts the prompt for a new product via `/api/v1/jobs/{id}/refine`.
- `examples/` — Real video → reverse-engineered 4-layer / 6-dimension structured prompt outputs.
- `guide/` & [`pitfalls.md`](pitfalls.md) — Practical guides on structured shot-by-shot prompting, character consistency, and long-video segmentation.

---

## 3. Quick REST API Example

```bash
# 1. Start an analysis job (English output, 15s clip segmentation)
curl -X POST https://promptvv.com/api/v1/analyze \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Idempotency-Key: demo-001" \
  -H "Content-Type: application/json" \
  -d '{"upload_key":"YOUR_UPLOAD_KEY","prompt_language":"en","segment_seconds":15,"target_model":"allRef"}'

# 2. Refine / swap product conversationally
curl -X POST https://promptvv.com/api/v1/jobs/JOB_ID/refine \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"instruction":"Keep camera moves and lighting, swap the beverage to iced matcha latte."}'
```

---

## 中文案例库与教程（Video-to-Prompt Cookbook）

把视频反推成结构化提示词，再喂即梦、可灵复刻。真实案例加实操教程。

在线工具：**[promptvv.com](https://promptvv.com)** — 贴抖音 / 小红书 / B站链接或传视频，30 秒出结构化提示词。

### 真实案例（真视频 → 真反推 prompt 全文）

- [古风战争 · 拟人动物短片](examples/01-guofeng-war-anthropomorphic.md) — 23s
- [奇幻冒险 · 巨龙与王子](examples/02-fantasy-dragon-prince.md) — 22s
- [武侠搞笑 · 宗师与猫](examples/03-wuxia-master-and-cat.md) — 31s
- [古风戏腔 · 古典舞翻跳](examples/04-guzheng-classical-dance.md) — 24s
- [3D 卡通 · 形象情绪口播](examples/05-3dcartoon-talking.md) — 9s

每个案例都是一条真视频，由 promptvv 自动反推出的 6 维结构化提示词（故事 / 分镜 / 镜头 / 表演 / 声音 / 叙事），可直接喂即梦 / Seedance / 可灵。

### 教程

- [反推六维怎么拆](guide/反推六维拆解.md) — 把视频拆成故事 / 分镜 / 镜头 / 表演 / 声音 / 叙事
- [怎么喂即梦 / 可灵](guide/喂即梦可灵.md) — 生图提示词 + 视频提示词两层结构
- [常见翻车点](pitfalls.md) — 一句话描述为什么不行、人物一致性、长视频拆段

---
案例由 [promptvv](https://promptvv.com) 自动反推生成。想自己反推一条，贴链接到 promptvv.com。
