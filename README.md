# Write Review

Turn fragmented dining, shopping, travel, product, or service notes into natural and balanced Chinese consumer reviews without tying the writing to one platform.

把真实消费体验整理成自然、具体、中肯的点评文案，可用于美团、大众点评、携程、电商、地图、预订服务或其他评价渠道。

## What it does

- Writes or polishes restaurant, hotel, attraction, shop, product, service, and other consumer-experience reviews.
- Converts keywords into a coherent consumer paragraph.
- Preserves both strengths and drawbacks instead of producing advertising copy.
- Handles price, discounts, food or product quality, service, environment, and queueing.
- Supports named or unspecified review platforms without forcing a platform-branded voice.
- Defaults to one concise 100-120 Chinese-character paragraph.

## Install

### Codex quick install

Install for the current user so Codex can use the skill in every project:

```bash
npx skills add ershisi214/write-review --skill write-review --agent codex -g -y
```

Codex detects new skills automatically. If it does not appear, restart Codex.

### Interactive install

Use the interactive installer to choose another supported agent or installation scope:

```bash
npx skills add ershisi214/write-review --skill write-review -g
```

## Use

```text
Use $write-review to write a Meituan review from these notes:
烤鱼很嫩，配菜一般，服务不错，打折后人均 80 元，原价偏贵。
```

It also triggers naturally for requests such as:

```text
帮我把这些关键词写成一段自然的消费点评，不限定平台：环境安静，咖啡偏酸，甜品不错，周末等位二十分钟。
```

## License

[MIT](LICENSE)
