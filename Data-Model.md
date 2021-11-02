# A. Схема БД
## SQL:
![sql_scheme](https://user-images.githubusercontent.com/42918083/139738266-2bb609f2-5b64-46ae-9e5d-3cacc34121b0.png)
## NoSQL
![](https://psv4.userapi.com/c520036/u187753500/docs/d8/d9f448d7dcda/Untitled_Diagram_drawio.png?extra=FZIpS4ia175LF5mMhlwlxe1aLKGUXESCUM1o7jgPewlxj5I7PDq48yW4s7U-c26DtQXiDjkcbtzMFJS2YiNOnsw7waqFMGt1hxP8mCy8mwxLeZXgDgta-P1HueVj4bluHdrMQ7AcWXAlYOHz0bmF056Z)

# B. Описание назначений коллекций, типов данных и сущностей
## SQL: 
1. Cars (Машины):
* `id_brand` - идентификатор марки, тип - `int`
* `brand` - название марки, тип - `string`
2. Models (Модели):
* `id_brand` - идентификатор марки, тип - `int`
* `id_model` - идентификатор модели, тип - `int`
* `firstYearProduction` - первый год выпуска, тип - `int`
* `engineType` - типы двигателей, тип - `string`
* `style` - стиль модели (SEDANS, etc), тип - `string`
3. Generations (Поколения):
* `id_model` - идентификатор модели, тип - `int`
* `fullName` - полное название для конкретного поколения данной модели, тип - `string`
* `firstYearProduction` - первый год выпуска, тип - `int`
* `lastYearProduction` - последний год выпуска, тип - `int`
* `topSpeed` - максимальная скорость, тип - `float`
* `acceleration` - разгон, тип - `float`
* `lenght` - длина, тип - `float`
* `width` - ширина, тип - `float`
* `height` - высота, тип - `float`
* `wheelbase` - расстояние между передними и задними колесами, тип - `float`
* `wheelTrack` - расстояние между передними/задними колесами (именно по одной оси), тип - `float`
* `groundClearance` - дорожный просвет, тип - `float`
* `cargoVolume` - объем багажника, тип - `float`
* `aerodynamics` - аэродинамика, тип - `float`
* `driveType` - тип привода, тип - `string`
* `gearbox` - коробка передач, тип - `string`
* `fuel` - тип топлива, тип - `string`
* `fuelCapacity` - вместимость топливных баков, тип - `float`
## NoSQL: 
База данных каталога машин представляет собой коллекцию документов,  содержащих информацию о марках машин, а именно: "_id", "brand", "models". Множество моделей, относящихся к одной марке, представляется вложенными документами, хранящимися в поле "models" и имеющими следующий перечень полей: "_id", "modelName" (название модели), "firstYearProduction", "engineType", "style", "generations". Последнее поле представляет из себя вложенную коллекцию поколений машин конкретной модели с полями, перечисленными в разделе 3 описания реляционной СУБД.

D. Примеры хранения данных в БД.
##База данных Каталог машин (Car_catalog):
![](https://psv4.userapi.com/c534536/u187753500/docs/d28/d61cb479e8a7/Snimok_ekrana_2021-11-02_v_17_38_21.png?extra=x0odgn9yk2GgPN0L0Yq0Q7KYme7UIUyd90J52SbK6r7lvQgEbm81yjXbfBN6VDIiUKVfLKyudssHnEDgS8ZpgFEnvZEM5coGARl7TL3u5CUlyTDHRkZJYdEccStQrGy8hNFzR7kWl5oHl77VKrrGnb0E)
##База данных ДТП (RTA):
![](https://psv4.userapi.com/c536132/u187753500/docs/d5/3c153507a76a/Snimok_ekrana_2021-11-02_v_19_56_09.png?extra=8VlVJStosiIgddcqU3pzr-tDAQvpJtKEwfNhn9wxWAzsijff37Ud-qDBWaRCNUwG8BFSA7CM4KhSmqTJkVitt_bJ4Rr85TU-e9YGCOCbPibZKDy4lQ63CIlEnzGdGhuJRfyhwq3uObH3RTKpw0jX4kCR)