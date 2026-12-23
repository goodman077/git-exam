# Отчёт по экзаменационной практике Git и GitHub

- ФИО: Гурняк Михаил Михайлович
- Группа: ПИ-265
- Билет №: 1
- Репозиторий: https://github.com/goodman077/git-exam

## Как я выполнил задание

Проверил локальную копию в VS Code и создал стартовый коммит с README.md и config.txt.

В ветке `feature/logging` включил логирование и установил промежуточный порт 8080. В ветке `feature/port` установил порт 9000 и дополнил README.md строкой о запуске сервиса на этом порту.

Сначала объединил `feature/logging`, затем `feature/port`.

## Разрешение конфликта

Конфликт возник в `config.txt`: обе ветки изменили первую строку с портом, а ветка логирования также включила логирование. В итоговом файле сохранены `port=9000` из `feature/port` и `logging=on` из `feature/logging`.

## Проверка результата

В `main` проверены `config.txt` (`port=9000`, `logging=on`) и README.md со строкой «Сервис запускается на порту 9000.» Задача #1 связана со вторым PR через `Closes #1` и закрывается при его слиянии.

## Ссылки

- Pull request по логированию: https://github.com/goodman077/git-exam/pull/2
- Pull request по порту: https://github.com/goodman077/git-exam/pull/3
- Issue: https://github.com/goodman077/git-exam/issues/1
