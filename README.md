<p align="center"><img src="docs/icon.png" width="96" alt="Goggles Live"></p>

# Goggles Live

**Live picture from DJI Goggles on a Windows PC: record it, stream it, use it as a webcam, send it over NDI or across your network, or out to a screen or video mixer.**

Free. [Русское описание ниже](#goggles-live-по-русски).

**[Download the latest version](https://github.com/AlBozi/goggles-live/releases/latest)**

## What it does

- Shows the goggles' live picture on the PC, with DJI Goggles 3 and DJI Goggles 2.
- Records it to MP4, with sound from a microphone if you want. Auto-record can save one file per flight on its own.
- Sends a clean picture to a second screen, a projector or a video mixer over HDMI.
- Streams live to YouTube, Twitch, Instagram or your own RTMP server.
- Acts as a virtual webcam ("Goggles Live") in OBS, Zoom, Discord, Google Meet and Teams.
- NDI output: sends video and audio to OBS, vMix and NDI-capable hardware on your network.
- Local network server: shares the picture over your LAN as RTSP, SRT, WebRTC and HLS (WebRTC and HLS open in a browser).
- All outputs can run at the same time.
- Frame formats 16:9, 9:16 and 4:3; you choose which part of the picture goes into an upright frame.
- Colour correction and your own LUT (.cube).
- Lens correction for the O3 Air Unit and O4 Air Unit (Lite / Wide / Pro).
- Light stabilisation for smooth flights (beta).
- Help inside the program in English and Russian: the white FAQ button.

## Which goggles, and how

| Goggles | Connection | Picture |
|---|---|---|
| DJI Goggles 3, factory firmware | USB-C cable, or the goggles' own Wi-Fi | up to about 10 Mbit/s |
| DJI Goggles 3 with the Visor mod | USB-C cable | about 60 Mbit/s |
| DJI Goggles 2 | through an Android phone with the Goggles Live Link app | 1080p, up to 60 fps, about 8 Mbit/s |

DJI Goggles N3 and other models are not supported.

## Install

1. Download `GogglesLiveInstaller.exe` from [Releases](https://github.com/AlBozi/goggles-live/releases/latest) and run it.
2. Windows may show "Windows protected your PC" because the installer has no paid signature. Press **More info**, then **Run anyway**.
3. Everything the program needs is inside the installer. Nothing is downloaded, and no administrator rights are needed.

Needs Windows 10 or 11, 64-bit. Tested on Windows 11.

To make sure the file was not altered on its way to you, compare its checksum with `SHA256.txt` from the same release:

```powershell
Get-FileHash .\GogglesLiveInstaller.exe -Algorithm SHA256
```

## First start with DJI Goggles 3

1. Turn on the drone and the goggles and wait for the picture in the goggles.
2. Plug the goggles into the PC with a USB-C cable.
3. Factory firmware: turn on **OTG Wired Connection**, then share **Liveview**. Visor: turn on **Native Video Output**.
4. The first time on a PC the program shows the button **Set up the connection**. Press it and answer Yes when Windows asks for permission.
5. The picture appears by itself in a few seconds.

The goggles send the picture to one program at a time, so close DJI Fly first.

## DJI Goggles 2

Goggles 2 do not give their picture to a PC directly. A small Android app, **Goggles Live Link**, takes it from the goggles and passes it to the PC over Wi-Fi. An iPhone will not do.

1. Install `GogglesLiveLink.apk` on the phone. It is in the release, and also in the program's folder after installing.
2. Put the phone and the PC on the same Wi-Fi network, or join the PC to the phone's hotspot.
3. Turn on the drone and the goggles, plug the goggles into the phone with a USB-C cable and agree to open Goggles Live Link.
4. In Goggles Live leave Source on Auto. The picture appears by itself.

Keep Goggles Live Link open on the phone's screen. If the picture is jerky through a Wi-Fi 6 router, switch off OFDMA for the 5 GHz band in the router, or use the phone's hotspot.

## Licence

Goggles Live is free for private and commercial use, such as live streams and events. You may pass on the original installer unchanged and free of charge. Selling it, distributing changed versions and removing the author's name are not allowed. The source code is not published. Full terms: [LICENSE.txt](LICENSE.txt).

The program comes with FFmpeg (GNU GPL v3) as a separate program and builds on the work of others: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

DJI is a trademark of its owner. Goggles Live is an independent program: it is not made, approved or supported by DJI.

## Author

Albo — [t.me/albofpv](https://t.me/albofpv). Questions and problems: write there and attach the file `GogglesLive.log` from the program's folder.

---

# Goggles Live по-русски

**Живая картинка с очков DJI на компьютере с Windows: запись, прямой эфир, виртуальная камера, вывод по NDI и по локальной сети, на экран или видеомикшер.**

Бесплатно.

**[Скачать последнюю версию](https://github.com/AlBozi/goggles-live/releases/latest)**

## Что умеет

- Показывает на компьютере живую картинку с очков DJI Goggles 3 и DJI Goggles 2.
- Записывает её в MP4, при желании со звуком с микрофона. Авто-запись может сама сохранять один файл на вылет.
- Выводит чистую картинку на второй экран, проектор или видеомикшер по HDMI.
- Ведёт прямой эфир на YouTube, Twitch, Instagram или свой сервер RTMP.
- Работает как виртуальная веб-камера («Goggles Live») в OBS, Zoom, Discord, Google Meet и Teams.
- Выход NDI: передаёт видео и звук в OBS, vMix и NDI-совместимое оборудование в вашей сети.
- Локальный сетевой сервер: раздаёт картинку по локальной сети как RTSP, SRT, WebRTC и HLS (WebRTC и HLS открываются в браузере).
- Все выходы могут работать одновременно.
- Форматы кадра 16:9, 9:16 и 4:3; для вертикального кадра вы сами выбираете нужную часть картинки.
- Цветокоррекция и свой LUT (.cube).
- Коррекция линзы для O3 Air Unit и O4 Air Unit (Lite / Wide / Pro).
- Лёгкая стабилизация для плавных полётов (бета).
- Справка внутри программы на русском и английском: белая кнопка FAQ.

## Какие очки и как подключаются

| Очки | Подключение | Картинка |
|---|---|---|
| DJI Goggles 3, заводская прошивка | кабель USB-C или собственная сеть Wi-Fi очков | до 10 Мбит/с |
| DJI Goggles 3 с модом Visor | кабель USB-C | около 60 Мбит/с |
| DJI Goggles 2 | через телефон на Android с приложением Goggles Live Link | 1080p, до 60 кадров в секунду, около 8 Мбит/с |

DJI Goggles N3 и другие модели не поддерживаются.

## Установка

1. Скачайте `GogglesLiveInstaller.exe` из раздела [Releases](https://github.com/AlBozi/goggles-live/releases/latest) и запустите.
2. Windows может показать «Система Windows защитила ваш компьютер»: у установщика нет платной подписи. Нажмите **Подробнее**, затем **Выполнить в любом случае**.
3. Всё нужное программе лежит внутри установщика. Ничего не скачивается, права администратора не нужны.

Нужна Windows 10 или 11, 64-разрядная. Проверено на Windows 11.

Чтобы убедиться, что файл не подменили по дороге, сравните его контрольную сумму с файлом `SHA256.txt` из того же релиза:

```powershell
Get-FileHash .\GogglesLiveInstaller.exe -Algorithm SHA256
```

## Первый запуск с DJI Goggles 3

1. Включите дрон и очки, дождитесь картинки в очках.
2. Соедините очки с компьютером кабелем USB-C.
3. Заводская прошивка: включите **OTG Wired Connection**, затем поделитесь **Liveview**. Visor: включите **Native Video Output**.
4. При первом подключении на компьютере программа покажет кнопку **Set up the connection**. Нажмите её и ответьте «Да», когда Windows спросит разрешение.
5. Картинка появится сама через несколько секунд.

Очки отдают картинку только одной программе, поэтому сначала закройте DJI Fly.

## DJI Goggles 2

Очки Goggles 2 не отдают картинку компьютеру напрямую. Небольшое приложение для Android, **Goggles Live Link**, берёт её у очков и передаёт компьютеру по Wi-Fi. iPhone не подойдёт.

1. Установите на телефон `GogglesLiveLink.apk`. Он есть в релизе, а после установки программы лежит и в её папке.
2. Подключите телефон и компьютер к одной сети Wi-Fi или подключите компьютер к точке доступа телефона.
3. Включите дрон и очки, соедините очки с телефоном кабелем USB-C и согласитесь открыть Goggles Live Link.
4. В Goggles Live оставьте Source на Auto. Картинка появится сама.

Держите Goggles Live Link открытым на экране телефона. Если через роутер Wi-Fi 6 картинка идёт рывками, отключите в роутере OFDMA для диапазона 5 ГГц или используйте точку доступа телефона.

## Лицензия

Goggles Live бесплатна для себя и для коммерческой работы: трансляций и мероприятий. Исходный установщик можно передавать другим без изменений и бесплатно. Продавать программу, распространять изменённые версии и убирать имя автора нельзя. Исходный код не публикуется. Полные условия: [LICENSE-ru.txt](LICENSE-ru.txt).

В состав входит FFmpeg (GNU GPL v3) отдельной программой, а сама программа опирается на чужую работу: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

DJI — товарный знак его владельца. Goggles Live — независимая программа: DJI её не создавала, не одобряла и не поддерживает.

## Автор

Albo — [t.me/albofpv](https://t.me/albofpv). Вопросы и проблемы пишите туда и прикладывайте файл `GogglesLive.log` из папки программы.
