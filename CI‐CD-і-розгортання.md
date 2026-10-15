# CI-CD і розгортання

## Розгортання

Сайт розгортається на Vercel через інтеграцію з GitHub. У блоці "Розгортання" репозиторію видно статус Production і Preview.

Збірка: генерація sitemap, `tsc -b`, `build.js`.

## Робочі процеси GitHub Actions

Каталог `.github/workflows/`:

- `ci.yml` — чотири завдання: Lint, Typecheck, Tests, Build. Окреме E2E-завдання працює лише для `pull_request`.
- `keep-alive.yml` — пінгує REST-ендпоінт Supabase (вівторок і п'ятниця о 08:00, плюс ручний запуск), щоб безкоштовний план не призупинявся.
- `daily-reminders.yml` — щодня о 08:00 за Києвом викликає `api/daily-reminders.ts` із секретом `PUSH_SEND_SECRET` у заголовку.
- `indexnow-submit.yml` — після успішного Production-розгортання (`deployment_status`) надсилає адреси сторінок до IndexNow.

## Щоденні нагадування

`api/daily-reminders.ts` перевіряє на завтра:

- `matings.control_date` і `matings.expected_birth`;
- `litters.litter_control_date` і `litters.litter_expected_birth` (повторні злучки після попереднього окролу);
- `vaccinations.next_date`.

Потім `api/send-push.ts` розсилає Web Push (VAPID, власний хостинг) підписникам із таблиці `push_subscriptions`. Підписки доступні лише авторизованим користувачам кабінету.

## Гілки та PR

- Нові можливості йдуть у гілках `feature/...` і зливаються в `main` через pull request.
- Не видаляйте гілки та файли без погодження (див. [[Правила для розробки]]).

## Безпека

Заголовки безпеки та CSP задані у `vercel.json` (дозволені: self, Supabase, Google Analytics, Google Tag Manager, open-meteo тощо). Секрети зберігаються в Vercel та GitHub Secrets, не в коді.