# AmneziaWG для Windows с выбором сетевого адаптера

Это неофициальная версия [AmneziaWG для Windows](https://github.com/amnezia-vpn/amneziawg-windows-client). В ней можно выбрать, через какое подключение AmneziaWG будет связываться со своим сервером: например, по Wi-Fi или через сетевой кабель.

## Зачем это нужно

У меня v2rayN работает для интернета, а AmneziaWG даёт доступ к удалённой сети через сервер в России. AmneziaWG по умолчанию выбирает сетевой адаптер по основному маршруту Windows. Если этот маршрут идёт через v2rayN, AmneziaWG может подключиться через него даже при наличии отдельного маршрута до своего сервера через Wi-Fi. Из-за этого пинг до устройств за туннелем заметно растёт.

В этой версии можно вручную выбрать Wi-Fi или Ethernet. Тогда AmneziaWG подключается к серверу напрямую через выбранный адаптер, а v2rayN продолжает работать как раньше. В моём случае пинг до устройств за туннелем снизился примерно с 450 до 37 мс.

## Как настроить

1. Добавьте свой конфиг в AmneziaWG.
2. Выберите подключение в списке и нажмите **Изменить**.
3. В поле **Outbound adapter** выберите **Беспроводная сеть** для Wi-Fi или **Ethernet** для кабеля.
4. Нажмите **Сохранить** и включите подключение.

![Раскрытый список Outbound adapter в окне изменения подключения](docs/outbound-adapter-picker.png)

**Automatic** оставляет обычное поведение AmneziaWG. Если выбрать адаптер вручную и потом отключить его, AmneziaWG будет ждать, пока он снова станет доступен. На другое подключение она сама не переключится.

## Как собрать установщик

Откройте PowerShell в папке проекта и выполните:

```powershell
.\build.bat
.\installer\build.bat
```

Установщик появится в `installer\dist`. Для Windows x64 нужен файл с `amd64` в названии. Если сборка остановилась при распаковке `go.zip`, установите 7-Zip в папку по умолчанию и запустите сборку снова.

При сборке клиент сам скачивает [библиотеку, которая применяет выбор адаптера](https://github.com/Mifody-07/amneziawg-windows). Отдельно устанавливать её не нужно. Для настройки через окно AmneziaWG консольная утилита `awg.exe` не нужна.

## Документация для разработчиков

Документы из оригинального проекта на английском:

- [`adminregistry.md`](docs/adminregistry.md) &ndash; A list of registry keys settable by the system administrator for changing the behavior of the application.
- [`attacksurface.md`](docs/attacksurface.md) &ndash; A discussion of the various components from a security perspective, so that future auditors of this code have a head start in assessing its security design.
- [`buildrun.md`](docs/buildrun.md) &ndash; Instructions on building, localizing, running, and developing for this repository.
- [`enterprise.md`](docs/enterprise.md) &ndash; A summary of various features and tips for making the application usable in enterprise settings.
- [`netquirk.md`](docs/netquirk.md) &ndash; A description of various networking quirks and "kill-switch" semantics.
- [`userregistry.md`](docs/userregistry.md) &ndash; A list of registry keys settable by the user for changing the behavior of the application.

## Лицензия

Лицензия MIT:

```text
Copyright (C) 2018-2022 WireGuard LLC. All Rights Reserved.

Permission is hereby granted, free of charge, to any person obtaining a
copy of this software and associated documentation files (the "Software"),
to deal in the Software without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.
```
