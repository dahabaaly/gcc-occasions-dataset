# 🎁 GCC Occasions Dataset
## بيانات مناسبات الخليج العربي | Open Dataset for GCC Cultural Occasions

> A structured, open-source dataset of **8 major GCC cultural occasions** with gift ideas, price ranges, etiquette guidelines, and cultural context — designed to power gift recommendation engines, e-commerce personalization, and cultural AI applications.

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen)](https://dahabaaly.github.io/gcc-occasions-dataset)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-gift--finder.ai-orange)](https://gift-finder.ai)
[![Occasions](https://img.shields.io/badge/Occasions-8-blue)](data/occasions.json)
[![Gift Ideas](https://img.shields.io/badge/Gift%20Ideas-30%2B-purple)](data/occasions.json)

---

## 🌍 Coverage

| Region | Countries |
|--------|-----------|
| GCC | 🇸🇦 Saudi Arabia · 🇦🇪 UAE · 🇰🇼 Kuwait · 🇶🇦 Qatar · 🇧🇭 Bahrain · 🇴🇲 Oman |

---

## 📅 Occasions Included

| ID | Occasion (EN) | المناسبة | Type | Season |
|----|--------------|----------|------|--------|
| `eid-al-fitr` | Eid Al Fitr | عيد الفطر | Religious | End of Ramadan |
| `eid-al-adha` | Eid Al Adha | عيد الأضحى | Religious | Dhul Hijja |
| `wedding` | Wedding | زواج | Social | Year-round |
| `graduation` | Graduation | تخرج | Social | May–July |
| `new-baby` | New Baby | مولود جديد | Social | Year-round |
| `saudi-national-day` | Saudi National Day | اليوم الوطني السعودي | National | Sep 23 |
| `mothers-day` | Mother's Day | عيد الأم | Social | Mar 21 |
| `ramadan` | Ramadan | رمضان | Religious | Islamic Calendar |

---

## 📐 Data Schema

Each occasion object follows this structure:

```json
{
  "id": "string",
  "name_ar": "Arabic occasion name",
  "name_en": "English occasion name",
  "type": "religious | social | national",
  "season": "when it occurs",
  "countries": ["SA", "AE", "KW", "QA", "BH", "OM"],
  "description_ar": "Arabic description",
  "description_en": "English description",
  "etiquette": {
    "ar": ["Arabic etiquette tips..."],
    "en": ["English etiquette tips..."]
  },
  "gift_ideas": [
    {
      "category": "category_slug",
      "name_ar": "Arabic gift name",
      "name_en": "English gift name",
      "price_range_sar": {
        "min": 100,
        "max": 1000
      },
      "popularity": 5,
      "suitable_for": ["men", "women", "family", "children", ...],
      "notes_ar": "Additional Arabic context"
    }
  ]
}
```

### Field Reference

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique kebab-case identifier |
| `name_ar` | string | Arabic occasion name |
| `name_en` | string | English occasion name |
| `type` | enum | `religious`, `social`, or `national` |
| `countries` | array | ISO 3166-1 alpha-2 codes for applicable countries |
| `etiquette.ar` | array | Arabic cultural etiquette tips |
| `etiquette.en` | array | English cultural etiquette tips |
| `gift_ideas[].category` | string | Gift category slug |
| `gift_ideas[].price_range_sar` | object | Min/max price in Saudi Riyal (SAR) |
| `gift_ideas[].popularity` | int | 1–5 popularity score (5 = most popular) |
| `gift_ideas[].suitable_for` | array | Target recipients |

---

## 💻 Usage Examples

### JavaScript / Node.js

```javascript
const fs = require('fs');

// Load dataset
const { occasions } = JSON.parse(
  fs.readFileSync('./data/occasions.json', 'utf8')
);

// Find all religious occasions
const religious = occasions.filter(o => o.type === 'religious');
console.log(religious.map(o => o.name_en));
// ['Eid Al Fitr', 'Eid Al Adha', 'Ramadan']

// Get gifts under 500 SAR for a specific occasion
function getAffordableGifts(occasionId, maxBudget) {
  const occasion = occasions.find(o => o.id === occasionId);
  if (!occasion) return [];
  return occasion.gift_ideas.filter(
    g => g.price_range_sar.min <= maxBudget
  );
}

const budgetGifts = getAffordableGifts('eid-al-fitr', 300);
console.log(budgetGifts.map(g => g.name_en));

// Get top-rated gifts by popularity
function getTopGifts(occasionId, minPopularity = 4) {
  const occasion = occasions.find(o => o.id === occasionId);
  return occasion?.gift_ideas
    .filter(g => g.popularity >= minPopularity)
    .sort((a, b) => b.popularity - a.popularity) || [];
}
```

### Python

```python
import json
import urllib.request

# Load from GitHub (remote)
url = "https://raw.githubusercontent.com/dahabaaly/gcc-occasions-dataset/main/data/occasions.json"
with urllib.request.urlopen(url) as response:
    data = json.loads(response.read())

occasions = data['occasions']

# Find all occasions for Saudi Arabia
saudi_occasions = [o for o in occasions if 'SA' in o['countries']]
print(f"Saudi occasions: {len(saudi_occasions)}")

# Get gift recommendations by budget
def get_gifts_by_budget(occasion_id: str, budget_sar: float) -> list:
    occasion = next((o for o in occasions if o['id'] == occasion_id), None)
    if not occasion:
        return []
    return [
        g for g in occasion['gift_ideas']
        if g['price_range_sar']['min'] <= budget_sar
    ]

# Get top popular Ramadan gifts
ramadan_gifts = get_gifts_by_budget('ramadan', 500)
for gift in sorted(ramadan_gifts, key=lambda x: -x['popularity']):
    print(f"⭐ {gift['popularity']}/5 — {gift['name_en']} ({gift['price_range_sar']['min']}-{gift['price_range_sar']['max']} SAR)")

# Group occasions by type
from collections import defaultdict
by_type = defaultdict(list)
for o in occasions:
    by_type[o['type']].append(o['name_en'])
    
for t, names in by_type.items():
    print(f"\n{t.upper()}: {', '.join(names)}")
```

### Fetch from Browser (Frontend)

```javascript
// Use the raw GitHub URL directly in your frontend
async function loadGCCOccasions() {
  const url = 'https://raw.githubusercontent.com/dahabaaly/gcc-occasions-dataset/main/data/occasions.json';
  const res = await fetch(url);
  const { occasions } = await res.json();
  return occasions;
}

// Build a simple gift recommender
async function recommendGifts({ occasionId, budget, recipient }) {
  const occasions = await loadGCCOccasions();
  const occasion = occasions.find(o => o.id === occasionId);
  
  return occasion?.gift_ideas.filter(gift =>
    gift.price_range_sar.min <= budget &&
    gift.suitable_for.some(s => recipient.includes(s))
  ) || [];
}

// Example
const gifts = await recommendGifts({
  occasionId: 'wedding',
  budget: 2000,
  recipient: ['bride', 'couple']
});
```

---

## 🎯 Use Cases

- **Gift recommendation engines** — Power AI chatbots and web apps that suggest gifts by occasion, budget, and recipient
- **E-commerce personalization** — Seasonal product recommendations based on upcoming occasions
- **Cultural AI training data** — Train LLMs with verified GCC cultural context in Arabic and English
- **Marketing automation** — Trigger occasion-aware campaigns (email, WhatsApp, push)
- **HR & Corporate gifting** — Automate employee appreciation gifts for GCC offices
- **Travel & Hospitality** — Help international visitors understand local gifting customs
- **NLP / Chatbots** — Seed intent recognition for gift-related queries in Arabic

---

## 🚀 Live Implementation

This dataset powers **[gift-finder.ai](https://gift-finder.ai)** — an AI-driven gift recommendation engine built specifically for the GCC market.

> 🎁 **[Try it live → gift-finder.ai](https://gift-finder.ai)**

**What gift-finder.ai does:**
- Asks about the occasion, recipient, and budget
- Returns culturally-appropriate, ranked gift suggestions
- Supports Arabic and English
- Covers all 6 GCC countries
- Updated with new occasions and price ranges regularly

---

## 📦 Dataset Stats

| Metric | Value |
|--------|-------|
| Total occasions | 8 |
| Countries covered | 6 (all GCC) |
| Total gift ideas | 30+ |
| Languages | Arabic + English |
| Price currency | SAR (Saudi Riyal) |
| Last updated | March 2026 |

---

## 🤝 Contributing

We welcome contributions! To add a new occasion or improve existing data:

1. Fork the repository
2. Edit `data/occasions.json` following the schema above
3. Ensure both `name_ar` and `name_en` are accurate
4. Add a minimum of 3 `gift_ideas` per occasion
5. Submit a Pull Request with a clear description

### Contribution Guidelines

- ✅ Cultural accuracy is paramount — cite sources if unsure
- ✅ Price ranges should reflect real SAR market prices (2024–2026)
- ✅ Both Arabic and English fields are required
- ✅ `popularity` scores must be 1–5 (1=rare, 5=very common)
- ❌ Do not add commercial bias or affiliate links

---

## 📄 License

MIT License — free to use, modify, and distribute with attribution.

```
MIT License
Copyright (c) 2026 dahabaaly
```

---

## 🔗 Related Resources

- **Live Demo:** [gift-finder.ai](https://gift-finder.ai)
- **GitHub Pages:** [dahabaaly.github.io/gcc-occasions-dataset](https://dahabaaly.github.io/gcc-occasions-dataset)
- **Data File:** [data/occasions.json](data/occasions.json)

---

<div align="center">
Built with ❤️ for the GCC market<br>
Powering <a href="https://gift-finder.ai">gift-finder.ai</a> — AI-driven gift recommendations for the Gulf
</div>
