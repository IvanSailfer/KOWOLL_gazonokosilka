# Как разобрать, перевести и собрать APK заново

## Инструменты

- **apktool 2.10.0** — разбор и сборка APK
- **zipalign** (Android SDK build-tools) — выравнивание
- **apksigner** (Android SDK build-tools) — подпись
- **keytool** (JDK) — создание ключа подписи
- **Python 3** — обработка JSON со строками

## 1. Разбор APK

```bash
java -jar apktool.jar d KOWOLL_1.6.3.apk -o apk_src
```

Это распаковывает ресурсы, манифест, smali-байткод и нативные библиотеки.

## 2. Где находятся строки интерфейса

Приложение написано на **Flutter**, поэтому реальные тексты интерфейса
хранятся НЕ в `res/values/strings.xml` (там только системные строки),
а в JSON-файлах языковых ресурсов:

```
apk_src/assets/flutter_assets/assets/lans/
├── lan_en.json   ← английский (1415 строк) — его и переводим
├── lan_zh.json   ← китайский
├── lan_es.json   ← испанский
└── lan_keys.json ← служебный
```

> Языки `de` (немецкий) и др. могут подгружаться по тем же ключам.
> Пути к языковым файлам жёстко зашиты в `lib/arm64-v8a/libapp.so`,
> поэтому добавить новый файл `lan_ru.json` и «подключить» его в меню
> нельзя без правки нативного кода. Решение — заменить содержимое
> существующего файла (`lan_en.json`) русским переводом.

## 3. Перевод

Формат файла: JSON-объект `{ "ключ": "строка" }`, 1415 ключей.

Правила перевода — в [`../02_translation/RULES_перевода.md`](../02_translation/RULES_перевода.md).
Ключевое:

- Количество и имена ключей не менять (ровно 1415).
- Плейсхолдеры `@name`, `@password`, `@pinCode`, `@pinKey`, `@progress`
  (в т. ч. вариант с пробелом `@ name`) — сохранять дословно.
- Спецсимволы `\n`, `%`, числа, ведущие номера пунктов — сохранять.
- Аббревиатуры (GPS, RTK, Wi-Fi, Bluetooth, GNSS, APNs и т. п.),
  названия языков и брендов — не переводить.

Проверка результата:

```python
import json, re
en = json.load(open('lan_en_original.json'))
ru = json.load(open('lan_ru.json'))
assert set(en) == set(ru)
ph = re.compile(r'@\s?\w+')
bad = [k for k in en if sorted(ph.findall(en[k])) != sorted(ph.findall(ru[k]))]
print('keys:', len(ru), 'placeholder_mismatch:', bad)
```

## 4. Подмена строк в APK

Записать русский перевод поверх английского файла:

```bash
cp lan_ru.json apk_src/assets/flutter_assets/assets/lans/lan_en.json
```

## 5. Сборка

```bash
java -jar apktool.jar b apk_src -o KOWOLL_1.6.3_ru_unsigned.apk
```

## 6. Выравнивание и подпись

```bash
# выравнивание
zipalign -f -p 4 KOWOLL_1.6.3_ru_unsigned.apk KOWOLL_1.6.3_ru.apk

# создание ключа (один раз)
keytool -genkeypair -v -keystore kowoll_ru.keystore -alias kowoll \
  -keyalg RSA -keysize 2048 -validity 10000

# подпись
apksigner sign --ks kowoll_ru.keystore --ks-key-alias kowoll KOWOLL_1.6.3_ru.apk

# проверка подписи
apksigner verify --print-certs KOWOLL_1.6.3_ru.apk
```

Готово — `KOWOLL_1.6.3_ru.apk` можно устанавливать.

## Примечание о полном дереве декомпиляции

Полная распаковка `apktool d` весит ~178 МБ (нативные библиотеки `.so`,
smali-байткод, ресурсы). В репозитории намеренно НЕ хранится целиком —
для локализации значимы только языковые JSON-файлы (см.
[`../02_translation/`](../02_translation/)). Чтобы получить полное дерево,
выполните шаг 1 на оригинальном APK из [`../01_original_apk/`](../01_original_apk/).
