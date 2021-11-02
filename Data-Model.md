# A. Схема БД
## SQL:
![sql_](https://user-images.githubusercontent.com/42918083/139962161-11b12f44-6092-4b82-a12e-01e9ffd4d209.png)
## NoSQL
![](https://psv4.userapi.com/c536236/u187753500/docs/d44/48c60e031696/Untitled_Diagram_drawio.png?extra=K3kXMf18vbVL_Ezt6Xac9-8mKPR1uYJLtNMzsy4yYVavNHi7CNOoFpC6_gkI4jNHY22efOQjhOpVpreeL_lmv0dhsQnf1lz7yxjDRviIl8DkHU9L9FKiLX_6gV0-fqwhG-PRe7R4I57k37Yukw0swZ_B)

# B. Описание назначений коллекций, типов данных и сущностей
## SQL: 
1. Cars:
* `id_brand` - идентификатор марки, тип - `int`
* `brand` - название марки, тип - `string`
2. Models:
* `id_brand` - идентификатор марки, тип - `int`
* `id_model` - идентификатор модели, тип - `int`
* `modelName` - название модели, тип - `string`
* `firstYearProduction` - первый год выпуска, тип - `int`
* `engineType` - типы двигателей, тип - `string`
* `style` - стиль модели (SEDANS, etc), тип - `string`
3. Generations:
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
4. RTA:
* `year` - идентификатор аварий (год, когда они случились), тип - `int`
* `carBrand` - марка машины, тип - `string`
* `carModel` - модель машины, тип - `string`
* `size` - размер, тип - `string`
* `modelType` - тип (стиль машины), тип - `string`
* `overallDeathRate` - общая смертность, тип - `int`
* `multivehicleCrashDeathRate` - ДТП с несколькими машинами, тип - `int`
* `singlevehicleCrashDeathRate` - ДТП с одной машиной, тип - `int`


## NoSQL: 
1. Сущности:
* `Cars` (марки машин) - множество всех марок машин, представленных в каталоге.
* `Models` (модели машин) - множества  моделей машин, относящихся к конкретным маркам. То есть 1 марке соответствует n моделей.
* `Generations` (поколения моделей машин) - множества поколений моделей машин, относящиеся к конкретным маркам. То есть 1 модели соответствует n марок.
* `RTA` (ДТП) - список ДТП, произошедших за некоторый временной промежуток.
2. Коллекции:
* Коллекция `Car_catalog`: множество документов, содержащих информацию о марках машин, а именно: `_id`, `brand`, `models`. Множество моделей, относящихся к одной марке, представляется вложенными документами, хранящимися в поле `models` и имеющими следующий перечень полей: `_id`, `modelName` (название модели), `firstYearProduction`, `engineType`, `style`, `generations`. Последнее поле представляет из себя вложенную коллекцию поколений машин конкретной модели с полями, перечисленными в разделе 3 описания реляционной СУБД.
* Коллекция `RTA_list`: множество документов, описывающих конкретные случаи дорожно-транспортных происшествий по следующим полям: `_id`, `year`, `brand`, `model`, `size`, `modelType`, `overallDeathRate`, `multivehicleCrashDeathRate`, `singlevehicleCrashDeathRate`. 

# D. Примеры хранения данных в БД.
## База данных Каталог машин (Car_catalog):
![](https://psv4.userapi.com/c532036/u187753500/docs/d17/7585c1b3ffc5/Snimok_ekrana_2021-11-02_v_22_58_00.png?extra=nyabXW4I0br4O9_oWMmqoehHuIolDMC-ZZIz1XMXyb_QWMp3qJDeABmx9RCsiuX45LCUq1SupCSAMEBDLq8kRJRa8j45x2Uh0nrZLmy-_zxQMqu92HbaDq9OyzmfjXqyxjIQgmGZzS3bjwaGaWfGx5lr)
## База данных ДТП (RTA):
![](https://psv4.userapi.com/c532036/u187753500/docs/d15/0d600908fb85/exapmle_RTA.jpg?extra=J54dHDHoDy8jKVrqMd9M0knMDg9MOAze4U4d_tMRD5Ly0q6u5b_9-3at3TEVtnf5yGGtCkTQBBUb8uBALG2q-IeJEFk_Ni5pxYmpoHwXz3_iDKNbcSuLUzvJ3K50NIbQNwca7GZxLD-y31g71kj7Ohl8)