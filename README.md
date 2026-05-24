# Лабораторная работа №8

## Работа с MapKit, CoreLocation и CoreData в iOS

---

# Цель работы

Изучить работу с:

* MapKit
* CoreLocation
* CoreData
* UITableView
* SQLite
* интерфейсом iOS-приложений в Xcode

Создать приложение поиска авиарейсов с отображением маршрута на карте.

---

# Используемые технологии

В проекте использовались следующие технологии и библиотеки:

* Swift
* UIKit
* MapKit
* CoreLocation
* CoreData
* UITableView
* Xcode
* iOS Simulator

---

# Ход выполнения работы

## 1. Создание проекта

Был создан новый проект в Xcode:

* тип проекта — App
* язык — Swift
* интерфейс — Storyboard

---

## 2. Подключение Framework

В проект были подключены библиотеки:

<img width="1920" height="1080" alt="10 mapkit" src="https://github.com/user-attachments/assets/a0d44397-8de3-4045-9749-219eb5448b4f" />

* MapKit
* CoreLocation
* CoreData

---

## 3. Добавление карты

На главный экран приложения был добавлен компонент:

<img width="1920" height="1080" alt="11 karta" src="https://github.com/user-attachments/assets/18c18672-1388-4869-ab73-108e83f8c188" />


```swift id="rep1"
MKMapView
```

Карта отображает текущее местоположение пользователя и маршруты между городами.

---

## 4. Работа с CoreLocation

Для определения местоположения пользователя использовался:

```swift id="rep2"
CLLocationManager
```

Приложение запрашивает разрешение на использование геолокации.

---

## 5. Создание базы данных CoreData

Была создана Entity:

```swift id="rep3"
Record
```

Поля таблицы:

| Поле        | Тип    |
| ----------- | ------ |
| cityFrom    | String |
| cityTo      | String |
| aviaCompany | String |
| price       | Double |

---

## 6. Заполнение базы данных

<img width="1463" height="966" alt="12 didfinishlaunchwithoptions" src="https://github.com/user-attachments/assets/12c5cf10-5069-4423-9c95-5d9f82c34f4f" />


В файле `AppDelegate.swift` была реализована автоматическая загрузка тестовых данных при первом запуске приложения.

Для этого использовался метод:

```swift id="rep4"
didFinishLaunchingWithOptions
```

---

## 7. Поиск рейсов

<img width="1920" height="972" alt="13 ╨│╨╛╤В╨╛╨▓╤Л╨╕╠Ж ╨╝╨░╤А╤И╤А╤Г╤В" src="https://github.com/user-attachments/assets/8acaae3f-383c-4b5c-939c-c251510a20bf" />


Пользователь вводит:

* город отправления
* город назначения

После нажатия кнопки выполняется поиск в базе данных CoreData.

Для поиска использовался:

```swift id="rep5"
NSFetchRequest
```

и:

```swift id="rep6"
NSPredicate
```

---

## 8. Вывод результатов

<img width="1470" height="956" alt="14 kone yone isleya " src="https://github.com/user-attachments/assets/b5e64618-a523-44ca-ae8d-c24ffe5968d8" />

<img width="1470" height="956" alt="15 cykaryan zady tablicny" src="https://github.com/user-attachments/assets/19783a79-b4ea-414e-8c0b-0499df0c930a" />


Найденные рейсы отображаются в:

```swift id="rep7"
UITableView
```

В таблице выводятся:

* авиакомпания
* маршрут
* цена билета

---

## 9. Построение маршрута

<img width="1470" height="956" alt="16 polny tayyn" src="https://github.com/user-attachments/assets/7a8de9d6-ec39-4c8c-9a72-6be285776dab" />


Для построения маршрута между двумя точками использовался:

```swift id="rep8"
MKDirections
```

На карте отображается линия маршрута между выбранными городами.

---

# Результат работы программы

Приложение позволяет:

* определять местоположение пользователя
* отображать карту
* выбирать города
* искать авиарейсы
* хранить данные в CoreData
* отображать список рейсов
* строить маршрут на карте

---

## Рисунок 8 — Код AppDelegate.swift

📌 Вставить скрины:

<img width="1470" height="956" alt="kod appdelegate 1" src="https://github.com/user-attachments/assets/e452759d-9afc-4d21-a030-1a8bd8c08bf8" />

<img width="1470" height="956" alt="kod appdelegate 2" src="https://github.com/user-attachments/assets/32d6e391-2e59-48dd-b0c9-e2ebb1391c42" />

<img width="1470" height="956" alt="kod appdelegate 3" src="https://github.com/user-attachments/assets/b07e9566-c07c-4974-9da6-e4486c86a17c" />

<img width="1470" height="956" alt="kod appdelegate 4" src="https://github.com/user-attachments/assets/d9a16565-c972-44f3-97c7-0dab76a59728" />


---

## Рисунок 9 — Код ViewController.swift

<img width="1470" height="956" alt="kod viewController 1" src="https://github.com/user-attachments/assets/20e0d03c-5bac-4443-b7ab-3a46259757a3" />
---
<img width="1470" height="956" alt="kod viewController 2" src="https://github.com/user-attachments/assets/0bcbf1a5-3c82-421a-ae57-4112968f6e0b" />
---
<img width="1470" height="956" alt="kod viewController 3" src="https://github.com/user-attachments/assets/b4cf24ce-1e3b-4c83-9541-9008b9b7e222" />
---
<img width="1470" height="956" alt="kod viewController 4" src="https://github.com/user-attachments/assets/5b6cc572-d251-4b9f-bb8f-74aaa53d221f" />
---
<img width="1470" height="956" alt="kod viewController 5" src="https://github.com/user-attachments/assets/b3b3a2a2-74a2-4042-8af7-346c835b2d83" />
---
<img width="1470" height="956" alt="kod viewController 6" src="https://github.com/user-attachments/assets/c02893c1-0dff-41b3-8581-383fb698369d" />
----

---

## Рисунок 10 — Главный экран проекта в Xcode

<img width="1470" height="956" alt="main" src="https://github.com/user-attachments/assets/88f5c33f-05db-4869-959b-b26fd450fa15" />


---

# Контрольные вопросы

## 1. Что такое CoreLocation?

CoreLocation — это framework для работы с геолокацией в iOS. Он позволяет определять координаты пользователя, скорость движения и направление.

---

## 2. Что такое MapKit?

MapKit — это framework для отображения карт, маршрутов, аннотаций и навигации в iOS-приложениях.

---

## 3. Как сохранить или прочитать данные из NSUserDefaults?

Сохранение:

```swift id="rep9"
UserDefaults.standard.set(value, forKey: "key")
```

Чтение:

```swift id="rep10"
UserDefaults.standard.string(forKey: "key")
```

NSUserDefaults используется для хранения небольших настроек приложения.

---

## 4. Опишите файлы формата .plist и для каких задач используются?

Файлы `.plist` используются для хранения настроек приложения в формате XML.
Они содержат конфигурации, разрешения и параметры программы.

---

## 5. Как в Swift осуществляется сетевое взаимодействие?

Сетевое взаимодействие выполняется через:

```swift id="rep11"
URLSession
```

С его помощью можно отправлять HTTP-запросы и получать данные с серверов.

---

## 6. Из каких компонент состоит графический интерфейс программ для платформы iOS на Swift?

Интерфейс iOS-приложений состоит из:

* ViewController
* UIButton
* UILabel
* UITextField
* UITableView
* UIImageView
* MKMapView
* StackView

---

## 7. Какие настройки необходимо включить в файле настроек проекта для определения местоположения?

Необходимо добавить разрешение:

```swift id="rep12"
Privacy - Location When In Use Usage Description
```

в файл:

```swift id="rep13"
Info.plist
```

---

## 8. Что такое CoreData?

CoreData — это framework для хранения данных в iOS.
Он используется как объектно-ориентированная оболочка над SQLite.

---

## 9. Как произвести вставку записей в базу данных?

Создаётся объект Entity:

```swift id="rep14"
let record = Record(context: context)
```

После чего значения сохраняются через:

```swift id="rep15"
try context.save()
```

---

## 10. Как произвести поиск по базе данных?

Поиск выполняется через:

```swift id="rep16"
NSFetchRequest
```

и:

```swift id="rep17"
NSPredicate
```

---

# Вывод

В ходе лабораторной работы было разработано iOS-приложение поиска авиарейсов с использованием MapKit, CoreLocation и CoreData.

Были изучены:

* работа с картами
* определение местоположения
* хранение данных
* поиск по базе данных
* отображение маршрутов
* работа с интерфейсом iOS-приложений

Получены практические навыки разработки мобильных приложений на Swift в среде Xcode.
