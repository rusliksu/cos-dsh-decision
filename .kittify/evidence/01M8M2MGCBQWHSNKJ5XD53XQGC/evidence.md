# Решение: не подключать Chat On Steroids к DSH

- **Дата:** 2026-11-29 (Europe/Moscow)
- **Статус:** Принято
- **Governed Op:** `01M8M2MGCBQWHSNKJ5XD53XQGC` (spec-kitty dispatch, action=`specify`, profile=`generic-agent`, governance_context_hash=`7deccb5fad0cf007`)
- **Границы проверки:** решение основано на GitHub API, README/SECURITY репозитория и поисковом ответе AI Mode. Приложение не устанавливалось и не запускалось.

## Вопрос

Можно ли взять дешёвую подписку ChatGPT (Plus), подключить её к DeepSeek Harness через проект
[totec448-spec/chat-on-steroids](https://github.com/totec448-spec/chat-on-steroids) и получить
«почти безлимитный» доступ к GPT-6.2, как утверждает вирусный пост?

## Проверенные факты

1. **Репозиторий реальный и активный.** GitHub API на 2026-11-29: 5 719 звёзд, лицензия MIT, TypeScript,
   создан 2026-08-22, последний push 2026-11-29. Есть релизы под Windows/macOS/Linux. Это десктоп-приложение
   + расширение для Chrome/Edge/Brave, которое через MCP даёт веб-чату ChatGPT доступ к локальным файлам
   и терминалу.

2. **«Безлимита» проект не обещает.** README прямо говорит:
   > «Uses your ChatGPT conversation rather than invoking Codex directly. ChatGPT Work and Codex share
   > usage limits. Your account's model availability, usage and context limits still apply.»
   > «It is not intended to bypass usage limits, account restrictions or safety controls.»

   То есть квота Codex не обходится, а тратится квота чата, которая, по формулировке самого проекта,
   общая с Codex.

3. **Безопасность.** SECURITY.md: расширение «наблюдает и автоматизирует UI ChatGPT и записывает
   содержимое переписки локально»; это не публичный API автоматизации; условия OpenAI ограничивают
   автоматическую/программную экстракцию данных и вывода.

4. **Лимиты OpenAI (AI Mode, вторичный источник).** 17.11.2026 выпущены GPT-6.2 Astra/Sol и пересчитаны
   лимиты Codex; по справке OpenAI от 27.11.2026 с декабря 2026 лимиты объединяют. Официальную страницу
   не открывал — статус: не перепроверено вручную.

5. **CoS — не провайдер DSH.** DSH-провайдеру нужен модельный API. CoS управляет браузерной вкладкой
   ChatGPT в собственном приложении и не предоставляет API-эндпоинт, который можно подключить как
   `openai`/`openai-codex`-провайдер.

## Решение

**Не подключать CoS к DSH и не использовать его для обхода лимитов Codex.**

Причины:

- дополнительной квоты нет: квоты чата и Codex по официальной формулировке общие, а с декабря 2026 их
  объединяют;
- автоматизация UI ChatGPT ограничена условиями OpenAI → риск блокировки аккаунта;
- стороннее приложение + расширение получают доступ к папкам, терминалу и переписке; бинарь не
  проверялся, а устанавливать такое без ревью исходников запрещено правилами workspace;
- «почти безлимит» из поста — маркетинговое преувеличение, не подтверждённое README проекта.

## Что использовать вместо этого

- **Штатный путь DSH:** встроенный провайдер `openai-codex` + Sign in with ChatGPT — для подписки
  ChatGPT по правилам workspace.
- **API по потреблению** — если нужна предсказуемая квота без подписки.

## Условия пересмотра

- OpenAI официально разрешит automation/API доступ к веб-чату на условиях подписки;
- CoS выпустит обычный API-провайдер, совместимый с DSH;
- в DSH появится поддерживаемый провайдер для подписки ChatGPT иной конструкции.

## Аудируемый след

- Op: `01M8M2MGCBQWHSNKJ5XD53XQGC`, governance context hash `7deccb5fad0cf007` (charter не сгенерирован —
  `governance_context_available=false`, это раскрыто намеренно);
- артефакт: `decisions/2026-11-29-cos-dsh.md` (этот файл);
- evidence: `evidence/2026-11-29-sources.md`;
- git-коммит в этом репозитории;
- проверка: `spec-kitty doctor ops` (нет открытых Op) и `git log`.
