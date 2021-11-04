# A. Схема БД
## SQL:
![sql_](https://user-images.githubusercontent.com/42918083/139962161-11b12f44-6092-4b82-a12e-01e9ffd4d209.png)
## NoSQL:
![](https://psv4.userapi.com/c532036/u187753500/docs/d48/8db0f8ff9699/Untitled_Diagram_drawio.png?extra=2rvcfZB_a10B7E5qrWU61maciSQTyM-ABEyZoHz0Vj97KetO7OKJZ-gXnMKHss4aeof0VOk82lIVs0PoZ6W_gINf-Pk8jguwNqomkoJworMnHQZaP2pwhKUXHnCSZGAuxu83SAbSHQuWzsbk5lBNZd1oVA)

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
* Коллекция `Car_catalog`: множество документов, содержащих информацию о марках машин, а именно: `_id`, `brand`, `models`. Множество моделей, относящихся к одной марке, представляется вложенными документами, хранящимися в поле `models` и имеющими следующий перечень полей: `modelName` (название модели), `firstYearProduction`, `engineType`, `style`, `generations`. Последнее поле представляет из себя вложенную коллекцию поколений машин конкретной модели с полями, перечисленными в разделе 3 описания реляционной СУБД.
* Коллекция `RTA_list`: множество документов, описывающих конкретные случаи дорожно-транспортных происшествий по следующим полям: `_id`, `year`, `brand`, `model`, `size`, `modelType`, `overallDeathRate`, `multivehicleCrashDeathRate`, `singlevehicleCrashDeathRate`. 

# B.C. Оценка удельного объема информации, хранимой в модели (сколько потребуется памяти, чтобы сохранить объекты, как объем зависит от количества объектов)
## SQL:
B - bytes \
**Таблица Cars**: \
`brand` название составляет до 17 символов &#8594; **varchar19B** \
Ключ: `id_brand` в нашей БД марок - 121 &#8594; **4B** \
Объем будет увеличиваться линейно по мере увеличения количества объектов \
\
**Таблица Models**: \
`modelName` название составляет до 35 символов &#8594; **varchar37B** \
`engineType`, `style` в среднем 20 символов &#8594; **varchar22B** \
`firstYearProduction` &#8594; **4B** \
Ключи: \
`id_brand` - **4B** \
`id_model` - в среднем приходится по 30 моделей на бренд &#8594; **4B** \
Объем будет увеличиваться линейно по мере увеличения количества объектов \
\
**Таблица Generations**: \
`fullName` название составляет до 40 символов &#8594; **varchar42B** \
`firstYearProduction`,`lastYearProduction` &#8594; **4B** \
`topSpeed`, `acceleration`, `lenght`,`width`, `height`, `wheelbase`, `wheelTrack`, `groundClearance`, `cargoVolume`, `aerodynamics`, `fuelCapacity` &#8594; **8B** \
`driveType`, `gearbox`, `fuel` в среднем 20 символов &#8594; **varchar22B** \
Ключ: `id_model` - в среднем приходится по 30 моделей на бренд &#8594; **4B** \
Объем будет увеличиваться линейно по мере увеличения количества объектов \
\
**Таблица RTA**: \
`carBrand` название составляет до 17 символов &#8594; **varchar19B** \
`size`, `modelType` в среднем 20 символов &#8594; **varchar22B** \
`year`,`overallDeathRate`, `multivehicleCrashDeathRate`,`singlevehicleCrashDeathRate` &#8594; **4B** \
Ключ: `carModel` &#8594; **varchar37B** \
Объем будет увеличиваться линейно по мере увеличения количества объектов

## NoSQL: 
Типы данных и необходимое количество памяти, для хранения (в Byte):\
Сущность `Cars` (марки машин):
- `_id` тип - ObjectID, размер - 12 Byte
- `brand` тип - String, размер - в кодировке UTF-8, используемой в Mongo DB, 1 символ латинского алфавита занимает 1 байт, следовательно, при среднем размере названия бренда, примерный размер ~ 17 Byte
- `models` тип - Array[Object], размер - пусть среднее число моделей для каждой марки `m`,  тогда размер = `m`*size(Object), где Object - Сущность `Models`. 

Сущность `Models` (модели машин):
- `modelName` тип - String, размер ~ 35 Byte
- `firstYearProduction` тип - Integer, размер - 4 Byte
- `engineType` тип - String, размер ~ 20 Byte
- `style` тип - String, размер ~ 20 Byte
- `generations` тип - Array[Object], размер - пусть среднее число поколений для каждой модели машины `l`, тогда размер = `l`*size(Object), где Object - Сущность `Generations`. 

Сущность `Generations` (поколения моделей машин):
- `fullName` тип - String, размер ~ 40 Byte 
- `firstYearProduction` тип - Integer, размер - 4 Byte
- `lastYearProduction` тип - Integer, размер - 4 Byte
- `topSpeed` тип - Double, размер - 8 Byte
- `acceleration` тип - Double, размер - 8 Byte
- `lenght` тип - Double, размер - 8 Byte
- `width` тип - Double, размер - 8 Byte
- `height` тип - Double, размер - 8 Byte
- `wheelbase` тип - Double, размер - 8 Byte
- `wheelTrack` тип - Double, размер - 8 Byte
- `groundClearance`: тип - Double, размер - 8 Byte
- `cargoVolume` тип - Double, размер - 8 Byte
- `aerodynamics` тип - Double, размер - 8 Byte
- `driveType` тип - String, размер ~ 20 Byte
- `gearbox` тип - String, размер ~ 20 Byte
- `fuel` тип - String, размер ~ 20 Byte
- `fuelCapacity` тип - Double, размер - 8 Byte

Сущность `RTA` (ДТП):
- `_id` тип - ObjectID, размер - 12 Byte
- `year` тип - Integer, размер - 4 Byte
- `brand` тип - String, размер ~ 17 Byte
- `model` тип - String, размер ~ 37 Byte
- `size` тип - String, размер ~ 20 Byte
- `modelType` тип - String, размер ~ 20 Byte
- `overallDeathRate` тип - Integer, размер - 4 Byte
- `multivehicleCrashDeathRate` тип - Integer, размер - 4 Byte
- `singlevehicleCrashDeathRate` тип - Integer, размер - 4 Byte

# B.D. Избыточность модели (отношение между фактическим объемом модели и “чистым” объемом данных)
## SQL:
Чистый объем данных: \
n - число марок, m - число моделей, l - число поколений, z - данные об аварии (== одна строка в таблице ДТП/RTA)\
V_clean = 19*n + (37 + 22 + 4)*m + (42 + 2*4 + 11*8 + 3*22)*l + (19 + 2*22 + 4*4)z = 19*n + 63*m + 204*l + 79*z \
Фактический объем данных: \
V_real = (19 + 4)*n + (8 + 37 + 22 + 4)*m + (4 + 42 + 2*4 + 11*8 + 3*22)*l + (37 + 19 + 2*22 + 4*4)z = 23*n + 71*m + 208*l + 116*z \
Избыточность: \
Выразим неизвестные m, n, l, z через одну неизвестную m.\
Примерные значения неизвестных: `n` &asymp; 118, `m` &asymp; 6671, `l` &asymp; 18000, `z` &asymp; 2400.\
Тогда n &asymp; (6671 / 118)m &asymp; 56.5m; m &asymp; (1800 / 6671)l &asymp; 2.7l; m &asymp; (2400 / 6671)z &asymp; 0.36z. \
V_clean = 19*n + 63*m + 204*l + 79*z = (19 * 56.5)m + 63m + (204 / 2.7)m + (79 / 0.36)m = 1431.5m.\
V_dirty = 23*n + 71*m + 208*l + 116*z = (23 * 56.5)m + 71m + (208 / 2.7)m + (116 / 0.36)m = 1769.76 m.\
V_dirty/V_clean = 1769.76m/1431.5m &asymp; 1.24.

## NoSQL: 
Вычисление чистого объема данных: \
Пусть n - число марок, m - число моделей, l - число поколений, z - количество записей о дорожно-транспортных происшествиях.\
Тогда V_clean = n * size(Cars) + m * size(Models) + l * size(Generations) + z * size(RTA) = n * `brand` + m * (`modelName` + `firstYearProduction` + `engineType` + `style`) + l * (`fullName` + ... + `fuelCapacity`) + z * (`year` + ... + `singlevehicleCrashDeathRate`) = n * 17 + m * (35 + 4 + 20 * 2) + l * (40 + 4 * 2 + 8 * 10 + 20 * 3 + 8) + z * (17 + 37 + 20 * 2 + 4 * 4) = 17n + 79m + 196l + 110z.
Поля: _id не учитываются.
  
Фактический объем модели:\
V_dirty = V_clean + V_keys = (17n + 79m + 196l + 110z) + (n * 12 + z +* 12) = 17n + 79m + 196l + 110z + 12n + 12z = 29n + 79m + 196l + 122z.
  
Избыточность: \
Выразим неизвестные m, n, l, z через одну неизвестную m.\
Примерные значения неизвестных: `n` &asymp; 118, `m` &asymp; 6671, `l` &asymp; 18000, `z` &asymp; 2400.\
Тогда n &asymp; (6671 / 118)m &asymp; 56.5m, m &asymp; (1800 / 6671)l &asymp; 2.7l, m &asymp; (2400 / 6671)z &asymp; 0.36z.
   
V_clean = 17n + 79m + 196l + 110z = (17 * 56.5)m + 79m + (196 / 2.7)m + (110 / 0.36)m = 1417m.\
V_dirty = 29n + 79m + 196l + 122z = (29 * 56.5)m + 79m + (196 / 2.7)m + (122 / 0.36)m = 2129m.\
V_dirty/V_clean = 2129m/1417m &asymp; 1.5.

# B.E. Направление роста модели при увеличении количества объектов каждой сущности
## SQL: 
При увеличении количества объектов каждой сущности рост модели будет происходить линейно.
## NoSQL: 
Добавление объекта сущности `Cars` (марки машины) не влечет за собой дополнительного добавления объектов в другие сущности. Добавление объекта сущности `Models` (модели машины) может потребовать добавления объекта в сущность `Cars`, в случае, когда модель машины относится к марке, которой нет в базе данных. Добавление объекта в сущность `Generation`: если марка и модель машины, к которым относится поколение машины, уже существуют в БД, то дополнительных добавлений в другие сущности не потребуется; если марка машины существует, а модель - нет, то потребуется добавление объекта в сущность `Models`; иначе, в худшем случае, потребуется добавление объектов в сущности `Cars`, `Models` и `Generation`. Так как сущность `Generation` является вложенной в сущность `Models`, которая в свою очередь вложена в `Cars`. При добавление объекта в сущность `RTA` дополнительных добавлений объектов в другие сущности не потребуется.
# B.F. Запросы к модели, с помощью которых реализуются сценарии использования
## i. Текст запросов
## SQL:
1. Добавление новой записи
```
INSERT INTO Cars (id_brand, brand) VALUES (103, 'AUDI');
INSERT INTO Models (id_brand, id_model, modelName, firstYearProduction, engineType, style) VALUES (103, 6, "AUDI S8", 1996, "Gasoline", "");
INSERT INTO Generations (id_model, fullName, firstYearProduction, lastYearProduction, topSpeed, acceleration, lenght, width, height, wheelBase, wheelTrack, cargoVolume, aerodynamics, driveType, gearBox, fuel) VALUES (6, "AUDI S8", 2019, 2021, 249, 3.8, 5179, 1946, 1473, 2997, 1,628, 504, 0.27, "All Wheel Drive", "8-speed automatic Tiptronic", "Gasoline");
```
2. Поиск по названию модели
```
SELECT Cars.brand, Models.modelName, Models.firstYearProduction, Models.engineType, Models.style 
FROM Cars
LEFT JOIN Models
ON Cars.id_brand = Models.id_brand
WHERE modelName == 'AUDI S8';
```
3. Обновление информации о поколении определенной модели
```
UPDATE Generations

SET id_model == (SELECT Models.id_model
                          FROM Models
                         WHERE Models.modelName = 'AUDI S8'),

    fullName = 'AUDI S8',
    firstYearProduction = 1999,
    lastYearProduction = 2003,
    topSpeed = 200,
    wheelbase = 2834,
WHERE id_model == (SELECT Models.id_model
                          FROM Models
                         WHERE Models.modelName = 'AUDI S8');
```
## NoSQL:
1. Добавление новой записи
```
db.cars.insertOne(
{
  brand: "AUDI"
	models: {
      "modelName": "AUDI S8",
      "firstYearProduction": 1996,
      "engineType": "Gasoline",
      "style": ""
      "generation":{
          "fullName": "AUDI S8",
          "firstYearProduction": 2019,
          "lastYearProduction": 2021,
          "topSpeed": 249,
          "acceleration": 3.8,
          "lenght": 5179,
          "width": 1946,
          "height": 1473,
          "wheelBase": 2997,
          "wheelTrack": 1,628,
          "cargoVolume": 504,
          "aerodynamics": 0.27,
          "driveType": "All Wheel Drive",
          "gearBox": "8-speed automatic Tiptronic",
          "fuel": "Gasoline"
       }
  }
})
```
2. Поиск по названию модели \
```
db.cars.find({brand:"AUDI", models:{modelName: 'AUDI S8'}})
```
3. Обновление информации о поколении определенной модели
```
db.cars.updateOne(
      { "brand": "AUDI", "models": {"modelName": "AUDI S8"}, "generations": 
{"fullName": "AUDI S8", "firstYearProduction": "1999", "lastYearProduction": "2003"}},
      { $set: {"models" : "generations": {"topSpeed": "200", "wheelBase": "2834"} },
      { upsert: true }
   );
```
## ii. Количество запросов
### Рассмотрим сценарий использования "Получение информации о конкретной модели". \
**SQL**: O(m + l + z), где m - размер таблицы Models, l - таблицы Cars, z - таблицы Generations \
**NoSQL**: O(n + m), где n - размер коллекции cars, m - размер массива Models\
Пояснение: сначала происходит поиск объекта с искомым значением поля brand, который затрачивает O(n), 
затем в этом объекте нужно пройти по всем элементам массива Models - O(m). В реляционной СУБД необходимо дополнительно выполнить поиск по таблице Generations (так как там хранятся все поколения машин). 

### Рассмотрим сценарий использования "Просмотр визуализации". 
**SQL**: O(m + l + z) \
Пояснение: аналогично поиску по модели. \
**NoSQL**: O(n), где n - размер коллекции cars, m - размер массива Models \
Пояснение: для визуализации диаграммы с полями Models/top speed достаточно найти объект с нужным значением поля brand.

### Рассмотрим сценарий использования "Получение информации о ДТП". 
**SQL**: O(z), где z - размер таблицы ДТП. \
**NoSQL**: O(n), где n - размер коллекции RTA. \
Пояснение: для визуализации диаграммы с полями Models/overall death rate достаточно найти объект с нужным значением поля brand в таблице RTA и взять оттуда значение поля overallDeathRate.

## iii. Количество задействованных коллекций
**NoSQL:** 
- 2 коллекции 

**SQL:** 
- 4 таблицы

# C. Сравнение моделей.
Удельный объем информации в SQL - 1769.76m, в Mongo DB - 2129m. Следовательно, с точки зрения потребления ресурсов, SQL является более предпочтительным инструментом. \
По количеству запросов реляционная модель сильно уступает нереляционной, так как информация о поколениях хранится в отдельной таблице, что увеличивает скорость работы при реализации Use-Cases. Кроме того SQL на большинстве запросов использует три таблицы против всего лишь одной коллекции в MongoDB.\
Время доступа к данным является преимуществом MongoDB, например в SQL данные хранятся в 4 таблицах, а в MongoDB 2 коллекции. Рассмотрим реализацию поиска данных для визуализации параметров модели - при использовании SQL потребуется задействовать сразу 3 таблицы против 1 коллекции в Mongo DB.  Следовательно, с точки зрения скорости работы (особенно при импорте пользовательской базы данных) преимущество на стороне Mongo DB. 
   
# D. Примеры хранения данных в БД.
## Коллекция Каталог машин (Car_catalog):
![](https://psv4.userapi.com/c520036/u187753500/docs/d1/5f6be5b11e76/Snimok_ekrana_2021-11-04_v_11_44_52.png?extra=5qfUFSuIs4NzfoFrnkSdIQx4rPTO4cQkLK9w0y00MXPLKT73pESiqx1KMszobkDl6Cc5gRUVeYa0NfltYx9-9PgepC8JdsPDJ-kjwnrUGC8a4c3166k0SW73HOPy1tKrVLol599pCJ1HyQMIvC_48vT7)
## Коллекция ДТП (RTA):
![](https://psv4.userapi.com/c532036/u187753500/docs/d2/f10d07666d43/Snimok_ekrana_2021-11-04_v_11_50_24.png?extra=yvtTyqqMCpW3ZjiyExBmKXb_GxonWlJjB70xn3IhtvwoZratrkvOz_tKXYnoZij7WvXD8vjZVTLKpQ8TF_J9t2Baj_CY16FLOoU88ZRHHV3qpOGaCBOEMI3pLhPXH3C64cAZVGTm8S68tEEkSs3BAuyB)