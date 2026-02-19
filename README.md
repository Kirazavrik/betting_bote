Нарисую полную картину.

Уровень 1: Пользователь
Telegram App
     ↓ пишет сообщение
Telegram Bot API
     ↓ webhook
n8n Workflow 4 (Роутер)
Всё начинается здесь. Пользователь — единственная точка входа.

Уровень 2: Маршрутизация
Workflow 4: Роутер
        ↓
   Switch Node
   ↙  ↓  ↘  ↓
/start /pay /stats [текст матча]
  ↓     ↓     ↓        ↓
  W5   W3    W7        W6
Роутер никогда не делает бизнес-логику сам. Только определяет куда идти и передаёт управление.

Уровень 3: Бизнес-логика
W5: Онбординг          W3: Оплата             W6: Прогноз            W7: Статистика
─────────────          ──────────             ───────────            ──────────────
Telegram Trigger       Pre-Checkout Query     Webhook от роутера     Webhook от роутера
      ↓                       ↓                      ↓                      ↓
Supabase (проверка)    Answer Pre-Checkout    Supabase (подписка?)   Supabase (агрегация)
      ↓                       ↓               ↙           ↘                 ↓
IF: новый/старый       Supabase (запись)   Нет            Да         Code (форматирование)
      ↓                       ↓              ↓             ↓                 ↓
Telegram (ответ)       Telegram (чек)    Invoice      matches_cache    Telegram (ответ)
                                                           ↓
                                                      Code (промпт)
                                                           ↓
                                                      Gemini Node
                                                           ↓
                                                    Code (парсинг JSON)
                                                           ↓
                                                 Supabase (сохранение прогноза)
                                                           ↓
                                                    Telegram (ответ)

Уровень 4: Фоновые процессы
W1: Сборщик матчей          W2: Обновление результатов
──────────────────          ──────────────────────────
Schedule (каждые 2ч)        Schedule (23:00 ежедневно)
        ↓                              ↓
  HTTP Request                  Supabase (прогнозы дня)
  API-Sports                         ↓
        ↓                      HTTP Request (результаты)
  Code Node                          ↓
  (форматирование)             Code (сравнение прогноз vs результат)
        ↓                            ↓
  Supabase                     Supabase (обновление WIN/LOSS + win_rate)
  matches_cache
Пользователь никогда не видит эти workflows. Они работают сами по себе 24/7.

Уровень 5: База данных
Supabase
├── users
│   ├── telegram_id
│   ├── subscription_type
│   ├── subscription_expires_at
│   └── created_at
│
├── matches_cache          ← пишет W1, читает W6
│   ├── match_id
│   ├── home_team / away_team
│   ├── match_date
│   ├── statistics (JSON)
│   └── odds (JSON)
│
└── predictions            ← пишет W6, читает W2 и W7
    ├── telegram_id
    ├── match_id
    ├── verdict
    ├── confidence
    ├── recommended_bet
    ├── analysis_text
    ├── result (WIN/LOSS/SKIP/null)
    └── created_at

Уровень 6: Внешние сервисы
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  API-Sports  │     │   Gemini    │     │  Telegram   │
│  матчи, xG  │     │  Flash API  │     │  Bot API    │
│  составы    │     │  анализ     │     │  Stars      │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       ↓                   ↓                   ↓
       W1                  W6            W3,W5,W6,W7

Итоговая схема одним взглядом
ПОЛЬЗОВАТЕЛЬ
     ↓
TELEGRAM BOT API
     ↓
─────────────────────────────────────
         n8n (dev/prod)
─────────────────────────────────────
РОУТЕР (W4)
  ├── Онбординг (W5)
  ├── Оплата (W3)
  ├── Прогноз (W6) ←── matches_cache
  └── Статистика (W7)

ФОН:
  ├── Сборщик (W1) ──→ matches_cache
  └── Результаты (W2) ──→ predictions
─────────────────────────────────────
SUPABASE
  ├── users
  ├── matches_cache
  └── predictions
─────────────────────────────────────
ВНЕШНИЕ API
  ├── API-Sports
  ├── Gemini Flash
  └── Telegram Stars

Ключевые принципы которые держат всё вместе
Единственная точка входа — Telegram, единственный роутер — W4. Фоновые процессы никогда не взаимодействуют с пользователем напрямую. База данных — единственное место где workflows обмениваются данными между собой. Каждый workflow делает одну вещь и делает её хорошо.
