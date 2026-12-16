# AI Standards

Переиспользуемые стандарты работы с ChatGPT и другими AI-инструментами.

## Standards

- [Session Coordination Protocol](SESSION_COORDINATION.md) — координация независимых рабочих сессий: роли, иерархия, планы, дистилляты, интеграция результатов и завершение.

Стандарты не заменяют инструкции конкретного проекта, его исходный код или источники истины.

## Skills

- [verify](skills/verify/SKILL.md) — проверка перед «готово» и перед коммитом: сначала доказательство, потом утверждение. Основа — `verification-before-completion` из [obra/superpowers](https://github.com/obra/superpowers) (MIT).

Скилл подключается ссылкой, одна копия на Claude Code и Codex (путь к клону подставь свой):

```sh
mkdir -p ~/.claude/skills ~/.agents/skills
ln -s ~/fun/ai-standards/skills/verify ~/.claude/skills/verify
ln -s ~/fun/ai-standards/skills/verify ~/.agents/skills/verify
```

Codex с версии 0.176.0 по умолчанию не показывает модели описания скиллов. Чтобы `verify` срабатывал по описанию, в `~/.codex/config.toml` в разделе `[features]` поставить `omit_skill_descriptions = false`.

## Adoption

1. Выбрать стандарт и проверить его совместимость с действующими правилами проекта.
2. Добавить копию документа в ChatGPT Project Sources или явно передать нужную версию в рабочую сессию.
3. Добавить короткую ссылку на документ в Project Instructions. Не копировать в них весь протокол.
4. Проверить поведение на небольшом пилоте перед регулярным использованием.

См. раздел «Adoption in another project» в [Session Coordination Protocol](SESSION_COORDINATION.md).

## Maintenance

- Эталонные документы хранятся здесь, а изменения отслеживаются через историю Git.
- Копии в других ChatGPT Projects не обновляются автоматически.
- Для применения новой редакции в другом проекте требуется отдельное явное действие.
- При переносе можно указывать конкретный commit SHA для однозначной фиксации редакции.
- Проектные дополнения и ограничения остаются локальными. Не переносите их в общий стандарт без отдельного решения.

Отдельный release-процесс, CI/CD и автоматическая синхронизация пока не вводятся.
