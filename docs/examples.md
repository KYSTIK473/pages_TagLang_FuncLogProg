---
layout: page
title: Примеры кода
permalink: /docs/examples/
---

# 💻 Примеры использования TagLang

Ниже приведены практические сценарии, демонстрирующие мощь тегов и функциональную природу языка.

## 🏦 Пример 1: AML-система (Банковский контроль)
Сценарий: "Чистые" деньги складываются с "грязным" переводом. Математика отрабатывает, но итог помечается как подозрительный.
```lisp
(define bank-balance (with-tag true 100000))
(define darknet-transfer (with-tag false 8000))

;; Операция выполняется, но тег Failure распространяется
(define final-balance (+ bank-balance darknet-transfer))

(print final-balance)
;; Вывод: 108000 (Тег: Failure)
```
## Пример 2: Рекурсия и списки
Классический факториал и работа с коллекциями.

```
(define temp (with-tag false 36.6))
(define pressure (with-tag true 1013))

;; Расчёт индекса комфорта
(define comfort-index (+ temp pressure))
(print comfort-index) ; 1049.6 (Тег: Failure)

;; Извлечение "чистых" данных для логирования
(define raw-value (value comfort-index))
(define tag-status (tag comfort-index))
```

## Пример 3:  Файловый ввод-вывод

```
(define data (read-file "input.txt"))
(define processed (with-tag true data))
(write-file "output.txt" processed)
(print "Данные успешно сохранены!")
```

[Об авторах](about.md)

