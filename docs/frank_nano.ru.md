# FRANK Nano

<p align="center">
  <img src="./boards/3d/frank_nano-iso.png" alt="FRANK Nano, 3D-рендер" width="640">
</p>

- **Размер платы:** 42,0 × 35,0 мм, 4 слоя
- **Проект KiCad:** [`hardware/frank_nano/`](../hardware/frank_nano)
- **Гербер-файлы:** [`hardware/frank_nano/gerbers/`](../hardware/frank_nano/gerbers/) (`frank_nano_1_00.zip`, с файлами BOM и расстановки для JLCPCB)
- **BOM, схема в PDF, сборочный чертёж:** [`hardware/frank_nano/docs/1/00/`](../hardware/frank_nano/docs/)

## Сборка

Всё по шагам, от деталей до первого запуска, — на странице [сборки](https://frank2350.com/ru-ru/hardware/frank-nano/build).

## Что на плате

| Узел | Компоненты | Примечания |
|------|------------|------------|
| Вычислитель | RP2350A (QFN-60), флеш W25Q128JV 16 МБ, PSRAM APS6404L 8 МБ | PSRAM на GPIO8 |
| Видео | HDMI | HSTX, GPIO12–19 |
| Звук | Звук по HDMI | Аналогового выхода нет |
| Накопитель | microSD, SPI | GPIO4–7 |
| USB | Два USB-C: собственный порт («USB») и хост PIO-USB («PIO») | Защита USBLC6 на обоих |
| Питание | От порта «USB»: диоды Шоттки на плату (и дальше на устройство порта «PIO») и на 5 В HDMI; стабилизатор 3,3 В ME6211 | |
| Индикация | Синий светодиод на GPIO25, зелёный — питание | |

## Разъёмы и органы управления

| Разъём или орган | Назначение |
|------------------|------------|
| HDMI | Изображение и звук |
| USB-C «USB» | Питание; прошивка и консоль |
| USB-C «PIO» | Хост USB для клавиатуры, мыши или геймпада (D+ GPIO20, D− GPIO21) |
| microSD | ПЗУ, образы дисков, WAD |
| BOOT, RST | BOOTSEL и сброс |

## Карта GPIO

| GPIO | Назначение |
|------|------------|
| 4–7 | microSD: DAT0, CS (DAT3), CLK, CMD |
| 8 | Выбор PSRAM |
| 12–19 | HDMI: пара тактов, D0, D1, D2 (N перед P) |
| 20, 21 | PIO-USB: D+, D− |
| 25 | Синий светодиод |

## Прошивки

Собирайте под плату frank-sdk **FN**. Хост клавиатуры — PIO-USB на GPIO20/21, поэтому собственный порт остаётся свободным для консоли USB.
