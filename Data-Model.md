# A. Схема БД
## SQL:
![sql_scheme](https://user-images.githubusercontent.com/42918083/139738266-2bb609f2-5b64-46ae-9e5d-3cacc34121b0.png)
## NoSQL
![](https://drive.google.com/file/d/1q2hjx2bJ4uyClIUwvr0geUgghE9ayrQN/view?usp=sharing)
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