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

# D. Примеры хранения данных в БД.
## База данных Каталог машин (Car_catalog):
![](https://psv4.userapi.com/c532036/u187753500/docs/d48/5298fa49fad2/example_carcat.jpg?extra=Z9uAPyHwyaZ0G1qa5Z6JBVny1SqqzeuHX3vMASD-FvyUqfXKkHSs0Xo5LiAc02HnbsfyNp-8F_pZOWKJpTAvJnAP1M7MveXwFBgJf3zWuhCk8Ymt3JTmRCNX5zcYRefiipnr_GN7z0zoMLphSCRzsiPV)
## База данных ДТП (RTA):
![](https://psv4.userapi.com/c532036/u187753500/docs/d15/0d600908fb85/exapmle_RTA.jpg?extra=J54dHDHoDy8jKVrqMd9M0knMDg9MOAze4U4d_tMRD5Ly0q6u5b_9-3at3TEVtnf5yGGtCkTQBBUb8uBALG2q-IeJEFk_Ni5pxYmpoHwXz3_iDKNbcSuLUzvJ3K50NIbQNwca7GZxLD-y31g71kj7Ohl8)