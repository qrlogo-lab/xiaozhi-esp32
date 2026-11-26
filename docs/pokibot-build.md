# Сборка своей прошивки Покебота

Плата: `nologo/xingzhi-cube-1.54tft-wifi`
Чип: ESP32-S3, **16 МБ flash (N16R8)**, 8 МБ PSRAM **octal** 80 МГц (проверено boot-логом живого устройства)

## Как собрать

```bash
# в контейнере espressif/idf:release-v6.1
source $IDF_PATH/export.sh
python scripts/build.py nologo/xingzhi-cube-1.54tft-wifi \
  --name xingzhi-cube-1.54tft-wifi --language ru-RU --wake-word hiesp --zip
```

Готова сборка в CI: `.github/workflows/pokibot.yml` (ручной запуск + push в `pokibot/*`).
Артефакт `merged-binary.bin` кладётся в artifacts, им же прошиваем через esptool.

## Раскладка разделов (совпадает с вендорской прошивкой устройства)

| Раздел | Тип | Смещение | Размер |
|---|---|---|---|
| nvs | data/nvs | 0x9000 | 16 КБ |
| otadata | data/ota | 0xD000 | 8 КБ |
| phy_init | data/phy | 0xF000 | 4 КБ |
| ota_0 | app | 0x20000 | 3,94 МБ |
| ota_1 | app | 0x410000 | 3,94 МБ |
| assets | data/spiffs | 0x800000 | 8 МБ |

Сток v2.6.0 занимает 2,54 МБ из 3,94 МБ слота — около 1,4 МБ запаса на доработки.

## Прошивка (Windows, устройство на COM5)

```powershell
esptool --chip esp32s3 --port COM5 -b 460800 write-flash 0x0 merged-binary.bin
```

Откат на вендорскую прошивку — полный дамп 16 МБ:

```powershell
esptool --chip esp32s3 --port COM5 -b 460800 write-flash 0x0 vendor-full16mb.bin
```

## Важно

- Не менять `partitions/v2/16m.csv` без нужды: расхождение с вендорской таблицей ломает откат и OTA.
- `CONFIG_SPIRAM_MODE_OCT` обязателен, иначе PSRAM не поднимется.
- Язык по умолчанию в CI — `ru-RU`.
