# cos-dsh-decision

Governed-запись решения: можно ли подключить дешёвую подписку ChatGPT к DeepSeek Harness через
[Chat On Steroids](https://github.com/totec448-spec/chat-on-steroids).

**Опубликовано:** [github.com/rusliksu/cos-dsh-decision](https://github.com/rusliksu/cos-dsh-decision)

## Итог

**Решение: не подключать.** CoS не даёт дополнительной квоты (квоты чата и Codex общие), требует
автоматизации UI ChatGPT в обход условий OpenAI и получает доступ к локальным файлам/терминалу и
переписке. Для подписки ChatGPT в DSH используется штатный `openai-codex` (Sign in with ChatGPT).

## Структура

- `decisions/2026-11-29-cos-dsh.md` — решение, факты, риски, условия пересмотра.
- `evidence/2026-11-29-sources.md` — источники и выдержки.
- `.kittify/` — конфигурация Spec Kitty (проект инициализирован 2026-11-29).
- `.agents/skills/`, `.claude/` — сгенерированные command-skills для codex/claude.

## Аудируемый след

- Governed Op: `01M8M2MGCBQWHSNKJ5XD53XQGC` (dispatch, action `specify`, profile `generic-agent`,
  governance context hash `7deccb5fad0cf007`, charter отсутствует — отражено в решении).
- Git-история: `git log --oneline`.
- Проверка отсутствия открытых Op: `spec-kitty doctor ops`.

## Воспроизведение

```powershell
spec-kitty -C C:\Users\Ruslan\cos-dsh-decision doctor ops
git -C C:\Users\Ruslan\cos-dsh-decision log --stat -1
```
