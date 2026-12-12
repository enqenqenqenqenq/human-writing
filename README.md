# human-writing

Скилл для LLM-агентов, который блокирует нейросетевые штампы, канцелярит и воду в момент генерации текста на русском и английском языках. Он работает со статьями, документацией, README, письмами, PR-описаниями и комментариями в коде, а также не даёт модели подменять живой язык трюками «хьюманайзеров».

В корне лежит [SKILL.md](./SKILL.md) с основными правилами, в папке `references/` лежат три справочника: каталог из 45+ шаблонов ИИ, словарь замен русского канцелярита и разбор ловушек «хьюманайзеров» вместе с правилами для кода и документации.

## Установка

Через CLI `skills`:

```bash
npx skills add enqenqenqenqenq/human-writing
```

Вручную для Antigravity: скопируйте `SKILL.md` и папку `references/` в `~/.gemini/config/skills/human-writing/` (на Windows это `%USERPROFILE%\.gemini\config\skills\human-writing\`) или в `.gemini/skills/human-writing/` внутри проекта.

Вручную для Claude: в Claude Code скопируйте `SKILL.md` и папку `references/` в `~/.claude/skills/human-writing/` или в `.claude/skills/human-writing/` внутри проекта. В Claude Desktop и веб-версии загрузите архив с `SKILL.md` и `references/` в разделе `Settings → Capabilities → Skills`.

Вручную для ChatGPT Desktop или веб-версии: прикрепите `SKILL.md` и файлы из `references/` в чат или в раздел `Knowledge` при настройке своего GPT, а основные правила при необходимости вставьте в `Custom Instructions`.

## Первоисточники

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing). Поведенческие, структурные и лексические маркеры текстов LLM.
- [tropes.fyi](https://tropes.fyi) и скилл `writing-whip` (Ossama Chaib, [ossama.is](https://ossama.is)). Каталог риторических конструкций ИИ и подход к их блокировке при генерации.
- [Detecting AI-Humanized Text: How GPTZero Stays Ahead](https://gptzero.me/news/detecting-ai-humanized-text-how-gptzero-stays-ahead) (GPTZero, Edwin Thomas). Почему поверхностный рерайт и замена синонимов не убирают каркас модели.
- [How to Detect AI Humanizer Output](https://its-ai.org/en/blog/detect-ai-humanizer-output) (It's AI). Признаки искусственного «очеловечивания» текста.
- [5 Signs Your Content Was Processed by an AI Humanizer](https://justdone.com/blog/ai/how-to-detect-humanized-ai-content) (JustDone). Вычурные синонимы и сбитый ритм после работы хьюманайзеров.
- [How to spot when writing is AI: 6 elements of a robot's style](https://huntingthemuse.net/library/how-to-tell-if-writing-is-ai) (Hunting the Muse, Thomas Cox). Типовые приёмы композиции и стиля моделей.
- [How to Check if Code Is AI-Generated: 7 Common Tells](https://www.greptile.com/content-library/how-to-detect-ai-generated-code) (Greptile). Маркеры сгенерированного кода и комментариев.
- [AI Code Detection: How to Spot LLM-Generated Programming](https://www.textsight.ai/blog/ai-code-detection-how-to-spot-llm/) (TextSight). Отличия LLM-кода от написанного человеком.
