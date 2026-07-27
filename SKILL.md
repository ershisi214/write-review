---
name: write-review
description: Write or polish natural Chinese consumer-experience reviews from user-provided notes about a restaurant, hotel, attraction, shop, product, service, activity, or other consumption experience, including quality, price, staff, environment, queueing, discounts, and an existing draft. Use for review copy intended for Meituan, Dianping, Ctrip, maps, ecommerce, booking services, merchant platforms, or an unspecified review channel when the user asks to 写点评, 写评价, 写探店短评, 写使用感受, 润色点评, 扩写消费体验, or turn fragmented impressions into a balanced review. Do not use for code review, academic peer review, performance review, media criticism, or general analytical review; default to one concrete 100-120 Chinese-character paragraph without invented details or advertising language.
---

# Write Review

Turn the user's real observations into a concise consumer review. Preserve their judgment, make the wording natural, and never add an experience they did not report.

## Workflow

1. Extract only supplied facts and impressions: target platform if named, venue type, items tried, taste or quality, price, service, environment, queue, discount, and overall attitude.
2. Apply platform-specific length or formatting only when the user states it or supplies clear requirements. Treat a platform name as destination context, not as a mandatory writing style.
3. Identify the strongest supported highlight. Use exactly one main highlight by default; retain important drawbacks without letting them overwhelm the review.
4. Draft one coherent paragraph in the voice of a normal adult customer. Connect details naturally instead of listing keywords.
5. End with a fair overall judgment, such as whether the visit felt worthwhile, whether the price was acceptable, or who may enjoy it. Do not force a recommendation when the notes do not support one.
6. Check every concrete detail against the user's input before returning the review.

If the notes are sparse but usable, write a restrained short review without asking follow-up questions. If essential meaning is ambiguous or contradictory, ask one focused question rather than choosing a favorable interpretation.

## Output Contract

- Return only the finished review by default, with no heading, explanation, rating, hashtags, or quotation marks.
- Use one paragraph of about 100-120 Chinese characters by default. Follow the user's requested length or format when provided.
- Do not mention the destination platform inside the review unless it is part of the experience being described.
- Do not assume undocumented character limits, rating formats, hashtags, or platform conventions merely from a brand name.
- Preserve the user's positive, neutral, or negative stance when polishing an existing draft.
- Mention 2-3 concrete supported details when available, then give the overall judgment.
- Keep one main highlight unless the user explicitly requests several selling points.

## Voice and Style

- Write like a real consumer, not an advertisement, influencer script, merchant reply, or generic template.
- Prefer conversational, specific wording and varied sentence rhythm.
- Avoid empty openings such as `这家店真的很不错` when a concrete impression can lead.
- Avoid exaggerated or promotional phrases such as `绝绝子`, `冲就完了`, `爆炸好吃`, `必打卡`, `闭眼冲`, and `天花板`.
- Avoid unsupported absolutes such as `全网最好`, `百分百新鲜`, or `服务无可挑剔`.
- Do not invent dishes, products, prices, discounts, queue times, service interactions, decor, location, or repeat-visit history.

## Handle Common Details

### Price and discounts

- State discount-versus-original-price contrast clearly when provided, for example `打完折还可以接受，但原价会偏贵`.
- Use `性价比高` only when the user's facts support it.
- Distinguish `价格不低但体验匹配` from `便宜`.

### Food and product quality

- Translate observations into restrained experience: freshness may support `吃得出比较新鲜`, but not an unverified claim about sourcing or preparation time.
- Describe texture concretely, such as `外层酥脆`, `肉质偏柴`, `口感不够厚实`, or `甜度比较克制`, only when supplied.
- Keep dish-level praise separate from the overall venue judgment.

### Service, environment, and queueing

- Report what happened rather than assigning motives to staff or merchants.
- Treat waiting time, noise, seating, cleanliness, and service speed as separate observations when provided.
- Do not turn the absence of a complaint into praise.

### Non-food venues

- Replace taste-focused details with the applicable experience: room comfort, facilities, staff response, result quality, product selection, activity design, or value.
- Keep the same evidence rule and balanced consumer voice.

## Quality Gate

Before responding, verify that:

- Every factual detail comes from the user's notes.
- The review retains meaningful pros, cons, and price judgment.
- The main highlight is clear but not repeated mechanically.
- The ending follows from the evidence instead of forcing praise.
- The wording sounds like one specific visit rather than reusable marketing copy.
- The default answer is one paragraph near the requested length.
