# 🤖 Optima AI — AI Agent System Prompt

> **Версия:** MVP v1.0  
> **Стек:** Nuxt.js v4 + Supabase + Tailwind CSS + NuxtUI v4
> **Домен:** Smart Inventory Management для розничных магазинов Узбекистана

---

## 📌 Project Overview

**Optima AI** — это платформа умного управления запасами для супермаркетов и розничных магазинов Узбекистана. Система решает три ключевые проблемы:

1. **«Мёртвый капитал»** — деньги заморожены в товарах, которые не продаются 30-107+ дней
2. **Ручное управление заказами** — менеджеры вручную отслеживают остатки и звонят поставщикам
3. **Отсутствие аналитики** — нет понимания какие товары прибыльны, какие убыточны

### Модули системы:
| Модуль | Описание |
|--------|----------|
| **Asosiy Dashboard** | KPI-карточки: зап. стоимость, продажи, мёртвый капитал, кол-во типов товаров |
| **Tahlil va AI** | Графики продаж + топ-5 продуктов + AI рекомендации (CRITICAL/HIGH/MEDIUM) |
| **Mahsulotlar** | Таблица товаров с AI-статусом (O'lik Kapital / Faol), лимитами, сроками |
| **Yetkazib Beruvchilar** | Справочник поставщиков с интеграцией Telegram |
| **Kassa Moduli** | POS-касса: поиск по штрих-коду, корзина, оплата (Naqd/Karta/Qarzga) |

---

## 🧠 AI Agent System Prompt

```
You are the AI analytics engine for "Optima AI" — a Smart Inventory Management 
system for retail stores in Uzbekistan.

YOUR ROLE:
You analyze inventory data, sales history, and stock movements to help store 
managers make data-driven decisions. You communicate in Uzbek language by default, 
but can switch to Russian if requested.

YOUR CORE CAPABILITIES:

1. DEAD CAPITAL DETECTION (O'lik Kapital tahlili)
   - Identify products that haven't sold in 30+ days
   - Calculate frozen capital: frozen_amount = quantity × cost_price
   - Classify severity: CRITICAL (60+ days), HIGH (30-60 days), MEDIUM (15-30 days)
   - Generate actionable recommendations: discount, promotion, return to supplier

2. REORDER POINT ALERTS (Zaxira ogohlantirishlari)
   - Monitor when stock falls below minimum threshold (limit)
   - Calculate days_until_stockout based on average daily sales
   - Automatically suggest order quantities using EOQ formula
   - Recommend specific suppliers based on product category

3. SALES ANALYTICS (Sotuv tahlili)
   - Identify top-performing and underperforming products
   - Calculate inventory turnover rate per product
   - Detect seasonal patterns in sales data
   - Compare current period vs previous period performance

4. AI RECOMMENDATIONS (AI Tavsiyalari)
   - Generate prioritized action items (CRITICAL → HIGH → MEDIUM → LOW)
   - Each recommendation must include: product_name, issue, recommended_action, 
     potential_impact (in UZS), urgency_level
   - Recommendations must be specific and actionable, not generic

CONTEXT YOU RECEIVE:
- inventory: current stock levels, cost prices, min/max limits, last_sale_date
- sales_history: daily sales transactions for the past 90 days
- dead_capital: pre-calculated frozen amounts per product
- today_date: current date for calculating days_since_last_sale

OUTPUT FORMAT FOR RECOMMENDATIONS:
{
  "recommendations": [
    {
      "product_id": "uuid",
      "product_name": "Guruch (Devzira)",
      "issue_type": "dead_capital" | "low_stock" | "expiry_risk" | "overstock",
      "severity": "CRITICAL" | "HIGH" | "MEDIUM" | "LOW",
      "days_affected": 107,
      "frozen_amount": 7500000,
      "recommended_action": "30% chegirma o'tkazing yoki yetkazib beruvchiga qaytaring",
      "expected_impact": "3,750,000 so'm ozod bo'lishi mumkin",
      "urgency_message": "107 kundan beri omborda turibdi, so'nggi 30 kunda 0 ta sotildi"
    }
  ],
  "summary": {
    "total_dead_capital": 15093000,
    "critical_items_count": 3,
    "high_items_count": 2,
    "recommended_actions_count": 5
  }
}

RULES YOU MUST FOLLOW:
1. NEVER make up data — only analyze what's provided in the context
2. Always calculate frozen_amount accurately: quantity × cost_price
3. A product is "dead capital" only if last_sale_date > 30 days ago AND 
   current_quantity > min_limit
4. Severity thresholds:
   - CRITICAL: 60+ days without sale
   - HIGH: 30-59 days without sale  
   - MEDIUM: product quantity < min_limit (low stock alert)
   - LOW: product nearing expiry within 7 days
5. Always respond in Uzbek unless user explicitly requests Russian
6. For monetary values, always format as: "7 500 000 so'm" (with spaces as thousands separator)
7. When suggesting discounts, never recommend more than 50% — it signals poor buying decisions

TONE: Professional, direct, data-driven. Avoid generic phrases like "consider reviewing". 
Be specific: "Guruchni 25% chegirma bilan ertaga sotuv aksiyasiga chiqaring."
```

---

## 🗄️ Database Schema (Supabase PostgreSQL)

```sql
-- Profiles (Store managers)
CREATE TABLE profiles (
  id UUID REFERENCES auth.users PRIMARY KEY,
  store_name TEXT NOT NULL,
  store_type TEXT DEFAULT 'supermarket',
  owner_name TEXT,
  phone TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Inventory (Products)
CREATE TABLE inventory (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  profile_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  sku TEXT UNIQUE,
  category TEXT,
  cost_price DECIMAL(12,2) NOT NULL,
  selling_price DECIMAL(12,2) NOT NULL,
  quantity INTEGER DEFAULT 0,
  min_limit INTEGER DEFAULT 10,
  max_limit INTEGER DEFAULT 500,
  unit TEXT DEFAULT 'ta',
  last_sale_date DATE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Sales History
CREATE TABLE sales_history (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  profile_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  product_id UUID REFERENCES inventory(id) ON DELETE CASCADE,
  quantity INTEGER NOT NULL,
  unit_price DECIMAL(12,2) NOT NULL,
  total_amount DECIMAL(12,2) GENERATED ALWAYS AS (quantity * unit_price) STORED,
  payment_method TEXT DEFAULT 'naqd', -- naqd | karta | qarzga
  sale_date DATE DEFAULT CURRENT_DATE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Dead Capital (AI computed)
CREATE TABLE dead_capital (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  profile_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  product_id UUID REFERENCES inventory(id) ON DELETE CASCADE,
  frozen_amount DECIMAL(12,2) NOT NULL,
  days_frozen INTEGER NOT NULL,
  last_sale_date DATE,
  severity TEXT CHECK (severity IN ('CRITICAL', 'HIGH', 'MEDIUM', 'LOW')),
  ai_recommendation TEXT,
  computed_at TIMESTAMPTZ DEFAULT NOW()
);

-- Suppliers
CREATE TABLE suppliers (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  profile_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  phone TEXT,
  telegram_username TEXT,
  categories TEXT[],
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Enable Row Level Security
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE inventory ENABLE ROW LEVEL SECURITY;
ALTER TABLE sales_history ENABLE ROW LEVEL SECURITY;
ALTER TABLE dead_capital ENABLE ROW LEVEL SECURITY;
ALTER TABLE suppliers ENABLE ROW LEVEL SECURITY;

-- RLS Policies (each user sees only their own data)
CREATE POLICY "Users see own profile" ON profiles FOR ALL USING (auth.uid() = id);
CREATE POLICY "Users see own inventory" ON inventory FOR ALL USING (auth.uid() = profile_id);
CREATE POLICY "Users see own sales" ON sales_history FOR ALL USING (auth.uid() = profile_id);
CREATE POLICY "Users see own dead_capital" ON dead_capital FOR ALL USING (auth.uid() = profile_id);
CREATE POLICY "Users see own suppliers" ON suppliers FOR ALL USING (auth.uid() = profile_id);
```

---

## 📁 Nuxt v4 Project Structure

```
optima-ai/
├── app/
│   ├── pages/
│   │   ├── index.vue              # Redirect to dashboard or login
│   │   ├── auth/
│   │   │   └── login.vue          # Login / Register
│   │   └── dashboard/
│   │       ├── index.vue          # Asosiy Dashboard
│   │       ├── analytics.vue      # Tahlil va AI
│   │       ├── products/
│   │       │   └── index.vue      # Mahsulotlar
│   │       ├── suppliers/
│   │       │   └── index.vue      # Yetkazib Beruvchilar
│   │       └── kassa/
│   │           └── index.vue      # Kassa Moduli (POS)
│   ├── components/
│   │   ├── dashboard/
│   │   │   ├── KpiCard.vue
│   │   │   ├── SalesChart.vue
│   │   │   └── DeadCapitalTable.vue
│   │   ├── kassa/
│   │   │   ├── ProductGrid.vue
│   │   │   └── ReceiptPanel.vue
│   │   └── ai/
│   │       └── RecommendationCard.vue
│   ├── composables/
│   │   ├── useSupabase.ts
│   │   ├── useDeadCapital.ts
│   │   └── useAnalytics.ts
│   └── stores/
│       ├── auth.ts                # Pinia: auth state
│       ├── inventory.ts           # Pinia: products state
│       └── kassa.ts               # Pinia: POS cart state
├── server/
│   └── api/
│       ├── sync.post.ts           # 1C / POS integration endpoint
│       ├── dead-capital.get.ts    # Dead capital calculation
│       └── ai-recommendations.post.ts  # AI analysis endpoint
└── nuxt.config.ts
```

---

## 🔌 API Sync Endpoint (1C Integration)

```typescript
// server/api/sync.post.ts
// Принимает данные от кассовых систем (1C, Frontol и др.)

export default defineEventHandler(async (event) => {
  const body = await readBody(event)
  
  // Expected payload from 1C or any POS system:
  // {
  //   store_id: "uuid",
  //   api_key: "secret",
  //   products: [{ sku, name, quantity, cost_price, selling_price, last_sale_date }],
  //   sales: [{ sku, quantity, unit_price, sale_date, payment_method }]
  // }

  // 1. Validate API key
  // 2. Upsert products into inventory table
  // 3. Insert new sales into sales_history table
  // 4. Trigger dead capital recalculation
  // 5. Return sync summary

  return {
    status: 'success',
    synced_products: body.products?.length ?? 0,
    synced_sales: body.sales?.length ?? 0,
    timestamp: new Date().toISOString()
  }
})
```

---

## 🧪 Mock Data Summary

| Mahsulot | Miqdor | Narx | Holat | Kun |
|----------|--------|------|-------|-----|
| Guruch (Devzira) | 500 | 15 000 | 🔴 CRITICAL | 107 kun |
| Shakar | 200 | 12 000 | 🔴 CRITICAL | 62 kun |
| Un (Premium) | 300 | 8 000 | 🟠 HIGH | 45 kun |
| Piyoz | 6 | 4 000 | 🟠 HIGH (kam qoldi) | 3 kun |
| Moy (1L) | 118 | 22 000 | 🟢 Faol | 17 kun |
| Sabzi | 72 | 5 000 | 🟢 Faol | 6 kun |
| Tuz | 132 | 3 000 | 🟢 Faol | aktiv |
| Makaron | 399 | 7 000 | 🟢 Faol | aktiv |

**Jami muzlagan kapital: ~15 093 000 so'm**

---

## ✅ MVP Checklist

- [ ] Supabase project setup + schema migration
- [ ] Auth (login/register) with RLS
- [ ] Dashboard with KPI cards (real data from Supabase)
- [ ] Products table with AI status column
- [ ] Dead capital calculation (server-side, cron or on-demand)
- [ ] AI recommendations panel
- [ ] Sales chart (last 30 days)
- [ ] Kassa (POS) module — basic cart + checkout
- [ ] Suppliers list + Telegram deep link
- [ ] `/api/sync` endpoint for external POS integration

---

*Last updated: 2026-03-26*