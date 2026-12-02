# Копійка

Трекер Monobank для Mac і Windows: рахунки, витрати, аналітика, бюджети й підписки, а також готівка та рахунки в інших банках, які ви ведете самі. Дані Monobank Копійка лише читає: переказати гроші чи щось змінити в банку з неї неможливо.

## [ Завантажити для Mac](https://github.com/bohdanikolaiev/kopiyka-releases/releases/latest/download/Kopiyka.dmg)

Kopiyka.dmg · macOS 26 або новіша

## [⊞ Завантажити для Windows](https://github.com/bohdanikolaiev/kopiyka-releases/releases/latest/download/Kopiyka-Windows-x64-Setup.exe)

Kopiyka-Windows-x64-Setup.exe · Windows 10 або 11. Для ноутбуків на Snapdragon (ARM) — [Kopiyka-Windows-ARM64-Setup.exe](https://github.com/bohdanikolaiev/kopiyka-releases/releases/latest/download/Kopiyka-Windows-ARM64-Setup.exe).

---

## Як встановити на Mac

1. Відкрий завантажений **Kopiyka.dmg**.
2. Перетягни **Kopiyka** у папку **Програми**.
3. Відкрий Копійку з Програм. macOS скаже, що не може перевірити програму. Натисни **Готово**.
4. Відкрий  → **Системні параметри** → **Конфіденційність і безпека**, прокрути вниз і натисни **Все одно відкрити**.
5. Встав токен Monobank. Його видають на [api.monobank.ua](https://api.monobank.ua). Токен зберігається лише у «Зв'язці ключів» твого Mac.

Кроки 3–4 потрібні лише один раз.

<details>
<summary>Не виходить відкрити?</summary>

Відкрий Термінал, встав цю команду й натисни Return, потім відкрий Копійку ще раз:

```
xattr -dr com.apple.quarantine /Applications/Kopiyka.app
```

</details>

## Як встановити на Windows

1. Запусти завантажений **Kopiyka-Windows-x64-Setup.exe**.
2. Якщо Windows покаже «Windows захистив ваш ПК», натисни **Докладніше** → **Усе одно запустити**. Це потрібно лише один раз.
3. Копійка встановиться й відкриється сама, ярлик з'явиться на робочому столі та в «Пуску». Права адміністратора не потрібні.
4. Встав токен Monobank. Він зберігається лише в «Диспетчері облікових даних» Windows.

Хрестик ховає Копійку в трей біля годинника, щоб нагадування про списання надходили далі. «Вийти» — у меню значка.

---

Детальна інструкція лежить поруч із кожною версією в [Releases](https://github.com/bohdanikolaiev/kopiyka-releases/releases). Нові версії Копійка знаходить сама.
