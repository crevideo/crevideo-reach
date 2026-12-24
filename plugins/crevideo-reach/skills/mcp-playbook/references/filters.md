# Filter cheat sheet — `preview_target_collab`

Choose channel=tc for TC or TC+DM, dm for DM without TC, email for email alone. Limit requests to 1-10000. The effective submission count is min(requested, pagination.total, 10000). A total of 10000 is capped; missing/zero stops creation. Never use sample-page length. A preview is not exact evidence of eligible mail recipients.

Filter fields are **spread flat** into preview's input (no nested `filter` object). Schema is `.strict()` — unknown keys are rejected. Everything optional; omit what you don't need.

| Field | Shape | Notes |
|---|---|---|
| `has_email` | number `1` or `0` | With or without email, respectively. Omit for all. For email use `1` at preview and creation. |
| `count_range` | `{ min?, max? }` integers, follower counts | MCP clamps `max` to shop's `creatorFollowerCntMax` if set (new shops have outreach caps) |
| `age_ranges` | `['AGE_RANGE_18_24', ...]` enum array | 5 buckets: `_18_24` / `_25_34` / `_35_44` / `_45_54` / `_55_AND_ABOVE` |
| `gender_distribution` | `{ gender: 'MALE' \| 'FEMALE', percentage_ge: 0–100 }` | MCP ×100 on the wire — pass **raw percent**. `percentage_ge: 60` = "≥ 60%" |
| `gmv_ranges` | enum array | Market-specific buckets. Select `region` first; US, JP, ID/VN and standard-currency markets have different enum boundaries. |
| `units_sold_ranges` | enum array | 4 buckets: `UNITS_SOLD_RANGE_0_10` / `_10_100` / `_100_1000` / `_1000_AND_ABOVE` |
| `creator_categorys` | `string[]` or `number[]` of category IDs | Get IDs from `list_creator_categories`. MCP coerces to string for the wire |
| `avg_video_views_range` | `{ min?, max? }` integers | Video views, **not** followers |
| `fulfillment_rate_range` | `{ min?, max? }` raw percent 0–100 | **No** ×100 (differs from gender). `{ min: 1 }` = "≥ 1%" |

GMV and GPM boundaries are local-currency values. Use the market presets exposed by the current Brand/MCP schema; do not translate a US dollar range into another currency or assume the same labels.
| `keyword` | `string` | Creator nickname LIKE match |

### Email and showcase selection

- Use the shop's market. For a new direct email, always use `search_affiliate_creators(mode="email_recipients", shop_cipher=...)`. This selects with email only. For creators without email use discovery with `has_email=0` and a shop, not recipient mode. Presence is not proof of deliverability.
- Ordinary email or combined automation: preview with `has_email=1`, using channel `tc` when a TC is included, otherwise `dm` for DM + email or `email` for email only. Use the same condition at creation. Changing the filter requires a new preview. A missing/zero total blocks creation. Pick the minimum of requested, matched and 10,000. A reported 10,000 is capped.
- Compass: `recommend_creators(has_email=1)` counts distinct UIDs before pagination. Use the selected IDs with the Compass source, not a second filter. For saved lists, `manage_creator_lists(action="list", has_email=1)` returns a list count and individual matching creator counts, including zeros. Lists overlap. Use `source="list"`, selected IDs and `has_email=1` at creation. Never apply this option to triggers or manual/Compass creation.
- For showcase membership, `manage_creator_lists(action="show", list_id=..., creator_status=1)` selects enabled, `0` disabled, omission all. This is independent of email.

**Natural-language → filter example.** User: "美妆类目、粉丝 10k–50k、女性占比 ≥ 70%、履约率 ≥ 90%":

```ts
preview_target_collab({
  shop_cipher: '...', first_count: 50,
  // ...product fields...
  creator_categorys: [/* category IDs from list_creator_categories */],
  count_range:        { min: 10_000, max: 50_000 },
  gender_distribution: { gender: 'FEMALE', percentage_ge: 70 },
  fulfillment_rate_range: { min: 90 }
})
```

If the user asks for something not in the table (e.g., "GMV 趋势" / "活跃度"), say the filter doesn't support it. **Don't fabricate a wire field** — the canonical UI curl is the truth source; the strict schema will reject unknown keys anyway.
