# SHUD Server Manager

Программа для Windows, которая поднимает серверы CS2 и проводит на них матчи: вето по ссылке, запуск карт, счёт, статистика и демки. Консоль открывать не нужно.

[Страница программы и скачивание](https://shud.dev/server-manager) · [Документация](https://shud.dev/docs) · [Поддержка в Telegram](https://t.me/shuddev) · [English](#english)

## Как проходит матч

1. **Создайте матч.** Команды, BO1, BO3 или BO5 и правила. Сервер поднимется сам.
2. **Отправьте ссылки.** Капитаны банят карты и выбирают стороны в браузере, зрители смотрят по своей ссылке.
3. **Играйте.** Игроки пишут `.ready`, и сервер начинает карту. После неё включает следующую.

## Что умеет

- **Серверы.** Скачивает и обновляет CS2, поднимает сервер после падения и возвращает матч на то же место. Игра на диске одна, сколько бы ни было серверов.
- **Вето.** На каждый ход даётся время. Не успели, карта выбирается случайно.
- **Управление матчем.** Пауза, тайм-аут, откат к раунду, техническое поражение.
- **Статистика.** K/D, ADR, хедшоты, ELO и профиль каждого игрока с историей.
- **Демки и GOTV.** Каждая карта записывается, задержка и пароль трансляции настраиваются в матче.
- **Чат сервера.** Свои тексты и цвета: приветствие, счёт, правила, реклама спонсора.

## Что нужно

- Windows 10 или 11.
- Около 60 ГБ на диске под серверную CS2.
- Для игры через интернет: открытые порты и бесплатный токен Steam для сервера (GSLT). Для локальной сети они не нужны.

| Что | Порт | Протокол |
| --- | --- | --- |
| Сервер CS2 | 27015, у каждого следующего +10 | UDP и TCP |
| Вето и страница игроков | 8780 | TCP |

## Доступ

Server Manager входит в подписку [SHUD Pro](https://shud.dev/pricing). Войдите через аккаунт shud.dev, и программа откроется. Бета-тестеры могут пользоваться своими кодами.

Без интернета программа работает 3 дня после последней проверки. Идущий матч не прерывается, даже если подписка закончилась.

## Что в этом репозитории

Здесь лежат служебные файлы для проверки доступа. Исходного кода программы тут нет, установщик скачивайте только с [shud.dev](https://shud.dev/server-manager).

Нашли ошибку? Напишите в [Telegram](https://t.me/shuddev) и приложите версию программы и описание того, что произошло.

---

## English

SHUD Server Manager is a Windows app that runs CS2 servers and the matches on them: map veto by link, map launch, score, stats and demos. You never have to open a console.

[Product page and download](https://shud.dev/server-manager) · [Docs](https://shud.dev/docs) · [Telegram support](https://t.me/shuddev)

### How a match goes

1. **Create a match.** Teams, BO1, BO3 or BO5, and the rules. The server starts by itself.
2. **Send the links.** Captains ban maps and pick sides in the browser, viewers watch by their own link.
3. **Play.** Players type `.ready` and the server starts the map, then moves on to the next one.

### Features

- **Servers.** Downloads and updates CS2, restarts a crashed server and returns the match to where it was. One copy of the game on disk for all servers.
- **Veto.** Every turn is timed. Miss it and the map is picked at random.
- **Match control.** Pause, timeout, round rollback, forfeit.
- **Stats.** K/D, ADR, headshots, ELO and a profile with history for every player.
- **Demos and GOTV.** Every map is recorded, broadcast delay and password are set in the match.
- **Server chat.** Your own texts and colors: welcome, score, rules, sponsor ads.

### Requirements

- Windows 10 or 11 and about 60 GB of disk space for the CS2 server.
- To play over the internet: open ports (27015 UDP and TCP, +10 for each next server; 8780 TCP) and a free Steam server token (GSLT). Neither is needed on a local network.

### Access

Server Manager is included in [SHUD Pro](https://shud.dev/pricing). Sign in with your shud.dev account to unlock it. Beta testers can keep using their codes. The app works offline for 3 days after the last check, and a running match is never interrupted.

This repository only holds service files for the access check. It has no source code, and the installer should be downloaded only from [shud.dev](https://shud.dev/server-manager).

---

© 2026 SHUD. Counter-Strike 2 и Steam принадлежат Valve. SHUD с Valve не связан. / Counter-Strike 2 and Steam belong to Valve. SHUD is not affiliated with Valve.
