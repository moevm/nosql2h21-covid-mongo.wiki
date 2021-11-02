# NoSQL база данных:

NoSQL содержит 3 коллекции:
- Country коллекцию
- Cases коллекцию
- Vaccinations коллекцию

## Country коллекция

```
{
  _id: ObjectId,
  iso_code: String,
  continent: String,
  location: String,
  population: Integer,
  population_density: Double,
  median_age: Double,
  aged_65_older: Double,
  aged_70_older: Double
}
```

## Cases коллекция

```
{
  _id: ObjectId,
  date: DateTime,
  iso_code: String,
  total_cases: Integer,
  new_cases: Integer,
  new_cases_smoothed: Double,
  total_cases_per_million: Double,
  new_cases_per_million: Double,
  new_cases_smoothed_per_million: Double
}
```

## Vaccinations коллекция

```
{
  _id: ObjectId,
  date: DateTime,
  iso_code: String,
  people_vaccinated: Integer,
  people_fully_vaccinated: Integer,
  new_vaccinations: Integer,
  new_vaccinations_smoothed: Double,
  total_vaccinations_per_hundred: Double,
  people_vaccinated_per_hundred: Double,
  people_fully_vaccinated_per_hundred: Double,
  new_vaccinations_smoothed_per_million: Double
}
```

## Оценка объема одного документа для каждой из коллекций
### Country коллекция
-  _id: ObjectId, 8 байт
-  iso_code: String, пусть максимальная длина iso_code равна 8, то 8 байт
-  continent: String, пусть максимальная длина iso_code равна 30, то 30 байт
-  location: String, пусть максимальная длина iso_code равна 30, то 30 байт
-  population: Integer, 8 байт
-  population_density: Double, 8 байт
-  median_age: Double, 8 байт
-  aged_65_older: Double, 8 байт
-  aged_70_older: Double, 8 байт

__Итого. Для одного документа коллекции country нужно:__ Vco = 8 + 8 + 30 + 30 + 8 + 8 + 8 + 8 + 8 = 116 байт


### Cases коллекция
-  _id: ObjectId, 8 байт
-  date: DateTime, 8 байт
-  iso_code: String, пусть максимальная длина iso_code равна 8, то 8 байт
-  new_cases: Integer, 8 байт
-  total_cases: Integer, 8 байт
-  new_cases_smoothed: Double, 8 байт
-  total_cases_per_million: Double, 8 байт
-  new_cases_per_million: Double, 8 байт
-  new_cases_smoothed_per_million: Double, 8 байт


__Итого. Для одного документа коллекции cases нужно:__ Vca = 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 = 72 байт


### Vaccinations коллекция
-  _id: ObjectId, 8 байт
-  date: DateTime, 8 байт
-  iso_code: String, пусть максимальная длина iso_code равна 8, то 8 байт
-  people_vaccinated: Integer, 8 байт
-  people_fully_vaccinated: Integer, 8 байт
-  new_vaccinations: Integer, 8 байт
-  new_vaccinations_smoothed: Double, 8 байт
-  total_vaccinations_per_hundred: Double, 8 байт
-  people_vaccinated_per_hundred: Double, 8 байт
-  people_fully_vaccinated_per_hundred: Double, 8 байт
-  new_vaccinations_smoothed_per_million: Double,  8 байт

__Итого. Для одного документа коллекции vaccinations нужно:__ Vv = 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 = 88 байт

***

Описания полей приведены ниже

***
##  Расчет объема данных MongoDB
Объем данных, требуемый для хранения Nco стран, Nca заболеваний и Nv вакцинаций 

V(Nco, Nca, Nv) = Nco * Vco + Nca * Vca + Nv * Vv

Каждый день добавляется по 1 записи каждой. В предположении, на одну страну нужно ~1000 записей (на 3 года), то `Nv = Nca = 1000 * Nco`

V(Nco) = Nco * Vco + 1000 * Nco * Vca + 1000 * Nco * Vv = Nco * (116 + 1000 * 72 + 1000 * 88) = 160116 * Nco

Пусть Nco равен 20, тогда

V(20) = 20 * 160116 = 3202320 байт = 3 Мб

***

## Расчёт чистого объема данных:
Объем данных, необходимых для country коллекции не будет изменён. Vco (pure) = 116 байт

Объем данных, необходимых для cases коллекции не должен учитывать объём поля `iso_code`. Другими словами Vca (pure) = 64 байт

Объем данных, необходимых для vaccinations коллекции не должен учитывать объём поля `iso_code`. Другими словами Vv (pure) = 80 байт

`V_pure / V = (Vco [pure] + Vca [pure] + Vv [pure]) / (Vco + Vca + Vv) = (116 + 64 + 80) / (116 + 72 + 88) = 0.94`

***

## Запросы:
- минимальное/среднее/максимальное количество новых заболевших в сутки за весь/заданный период пандемии

_Используется одна коллекция_
```
db.cases.aggregate([{
    $match: {
        iso_code: {
            $in: ['RU', 'USA']
        },
        date: {
            $gte: ISODate('2021-10-08'),
            $lte: ISODate('2021-10-09')
        }
    }
}, {
    $group: {
        _id: "$iso_code",
        max_disease_new_cases: {$max: "$new_cases"},
        min_disease_new_cases: {$min: "$new_cases"},
        avg_disease_new_cases: {$avg: "$new_cases"},
    }
}, {
    $project: {
        iso_code: '$_id',
        max_disease_new_cases: '$max_disease_new_cases',
        min_disease_new_cases: '$min_disease_new_cases',
        avg_disease_new_cases: '$avg_disease_new_cases',
        _id: 0
    }
}])
```
- максимальное количество новых вакцинированных в сутки за весь/заданный период вакцинации

_Используется одна коллекция_
```
db.vaccinations.aggregate([{
    $match: {
        iso_code: {
            $in: ['RU', 'USA']
        },
        date: {
            $gte: ISODate('2021-10-08'),
            $lte: ISODate('2021-10-09')
        }
    }
}, {
    $group: {
        _id: "$iso_code",
        max_new_vaccinations: {$max: "$new_vaccinations"}
    }
}, {
    $project: {
        iso_code: '$_id',
        max_new_vaccinations: '$max_new_vaccinations',
        _id: 0
    }
}])
```
- общее количество заболевших по миру/стране за весь/заданный период пандемии

_Используется одна коллекция_
```
db.cases.aggregate([{
    $match: {
        iso_code: {
            $in: ['RU', 'USA']
        },
        date: {
            $gte: ISODate('2021-10-08'),
            $lte: ISODate('2021-10-09')
        }
    }
}, {
    $group: {
        _id: "$iso_code",
        total_cases: {$sum: "$new_cases"}
    }
}, {
    $project: {
        iso_code: '$_id',
        total_cases: '$total_cases',
        _id: 0
    }
}])
```
- диаграммы общего количества новых заболевших в сутки за определённый период пандемии

_Используется одна коллекция_
```
db.cases.aggregate([{
    $match: {
        iso_code: {
            $in: ['RU', 'USA']
        },
        date: {
            $gte: ISODate('2021-10-08'),
            $lte: ISODate('2021-10-09')
        }
    }
}, {
    $group: {
        _id: "$date",
        sum_disease_new_cases: {
            $sum: "$new_cases"
        }
    }
}, {
    $project: {
        date: '$_id',
        sum_disease_new_cases: '$sum_disease_new_cases',
        _id: 0
    }
}])
```
- график зависимости заболевших в стране от плотности населения

_Используется две коллекции_
```
db.cases.aggregate([{
    $match: {
        date: {
            $gte: ISODate('2021-10-08'),
            $lte: ISODate('2021-10-09')
        }
    }
}, {
    $group: {
        _id: "$iso_code",
        total_cases: {
            $sum: "$new_cases"
        }
    }
}, {
    $project: {
        iso_code: '$_id',
        total_cases: '$total_cases',
        _id: 0
    }
}, {
    $lookup: {
        from: 'countries',
        localField: 'iso_code',
        foreignField: 'iso_code',
        as: 'countries'
    }
}, {
    $project: {
        iso_code: '$iso_code',
        total_cases: '$total_cases',
        country: {$arrayElemAt: ['$countries', 0]}
    }
}, {
    $project: {
        iso_code: '$iso_code',
        total_cases: '$total_cases',
        population_density: '$country.population_density'\
    }
}])
```

***

# SQL база данных:
![](https://raw.githubusercontent.com/moevm/nosql2h21-covid-mongo/pictures_for_wiki/sql-like.png)

## Таблицы:
### Country таблица:

| Поле               | Тип данных  | Описание                                                     |
| ------------------ | ----------- | ------------------------------------------------------------ |
| iso_code           | VarChar(8)  | ISO 3166-1 код страны                                        |
| continent          | VarChar(30) | Континент географического положения                          |
| location           | VarChar(30) | Географическое положение                                     |
| population         | Integer     | Население в 2020                                             |
| population_density | Double      | Плотность населения                                          |
| median_age         | Double      | Средний возраст населения, прогноз ООН на 2020 год           |
| aged_65_older      | Double      | Доля населения в возрасте 65 лет и старше, по данным за последний год |
| aged_70_older      | Double      | Доля населения в возрасте 70 лет и старше в 2015 г.          |

### Cases таблица:

| Поле                           | Тип данных | Описание                                                     |
| ------------------------------ | ---------- | ------------------------------------------------------------ |
| iso_code                       | VarChar(8) | ISO 3166-1 код страны                                        |
| date                           | DateTime   | Дата наблюдения                                              |
| total_cases                    | Integer    | Всего подтвержденных случаев COVID-19                        |
| new_cases                      | Integer    | Новые подтвержденные случаи COVID-19                         |
| new_cases_smoothed             | Double     | Новые подтвержденные случаи COVID-19 (сглаживание за 7 дней) |
| total_cases_per_million        | Double     | Всего подтвержденных случаев COVID-19 на 1.000.000 человек   |
| new_cases_per_million          | Double     | Новые подтвержденные случаи COVID-19 на 1.000.000 человек    |
| new_cases_smoothed_per_million | Double     | Новые подтвержденные случаи COVID-19 (сглаживание за 7 дней) на 1.000.000 человек |


### Vaccinations таблица:

| Поле                                | Тип данных | Описание                                                     |
| ----------------------------------- | ---------- | ------------------------------------------------------------ |
| iso_code                            | VarChar(8) | ISO 3166-1 код страны                                        |
| date                                | DateTime   | Дата наблюдения                                              |
| people_vaccinated                   | Integer    | Общее количество людей, получивших хотя бы одну дозу вакцины |
| people_fully_vaccinated             | Integer    | Общее количество людей, получивших все дозы, предписанные протоколом вакцинации |
| new_vaccinations                    | Integer    | Введены новые дозы вакцинации против COVID-19 (рассчитываются только для последовательных дней) |
| new_vaccinations_smoothed           | Double     | Введены новые дозы вакцинации против COVID-19 (7-дневное сглаживание). Для стран, которые не сообщают данные о вакцинации на ежедневной основе, мы предполагаем, что вакцинация менялась одинаково ежедневно в течение всех периодов, за которые данные не были представлены. Это дает полную серию ежедневных показателей, которые затем усредняются по скользящему 7-дневному окну. |
| total_vaccinations_per_hundred      | Double     | Общее количество доз вакцины против COVID-19 на 100 человек в общей численности населения |
| people_vaccinated_per_hundred       | Double     | Общее количество людей, получивших хотя бы одну дозу вакцины, на 100 человек в общей численности населения |
| people_fully_vaccinated_per_hundred | Double     | Общее количество людей, получивших все дозы, предписанные протоколом вакцинации, на 100 человек в общей численности населения |

***
## Оценка объема одного документа для каждой из коллекций
### Country таблица:
-  iso_code: VarChar(8), 8 байт
-  continent: VarChar(30), 30 байт
-  location: VarChar(30), 30 байт
-  population: Integer, 8 байт
-  population_density: Double, 8 байт
-  median_age: Double, 8 байт
-  aged_65_older: Double, 8 байт
-  aged_70_older: Double, 8 байт

__Summary:__ Vco = 8 + 30 + 30 + 8 + 8 + 8 + 8 + 8 = 108 байт

### Cases таблица:
-  iso_code: VarChar(8), 8 байт
-  date: DateTime, 8 байт
-  total_cases: Integer, 8 байт
-  new_cases: Integer, 8 байт
-  new_cases_smoothed: Double, 8 байт
-  total_cases_per_million: Double, 8 байт
-  new_cases_per_million: Double, 8 байт
-  new_cases_smoothed_per_million: Double, 8 байт

__Summary:__ Vca = 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 = 64 байт

### Vaccinations таблица:
-  iso_code: VarChar(8), 8 байт
-  date: DateTime, 8 байт
-  people_vaccinated: Integer, 8 байт
-  people_fully_vaccinated: Integer, 8 байт
-  new_vaccinations: Integer, 8 байт
-  new_vaccinations_smoothed: Double, 8 байт
-  total_vaccinations_per_hundred: Double, 8 байт
-  people_vaccinated_per_hundred: Double, 8 байт
-  people_fully_vaccinated_per_hundred: Double, 8 байт
-  new_vaccinations_smoothed_per_million: Double,  8 байт

__Summary:__ Vv = 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 + 8 = 80 байт


***
## Расчет объема данных SQL-like
Объем данных, требуемый для хранения Nco стран и Nca заболеваний и Nv вакцинаций 

V(Nco, Nca, Nv) = Nco * Vco + Nca * Vca + Nv * Vv

Каждый день добавляется по 1 записи каждой. В предположении, на одну страну нужно ~1000 записей (на 3 года), то `Nv = Nca = 1000 * Nco`

V(Nco) = Nco * Vco + 1000 * Nco * Vca + 1000 * Nco * Vv = Nco * (108 + 1000 * 64 + 1000 * 80) = 144108 * Nco

Пусть Nco равен 20, тогда

V(20) = 20 * 144108 = 2882160 байт = 2.8 Мб

***
## Расчёт чистого объема данных:
Объем данных, необходимых для таблицы country не будет изменён. Vco (pure) = 108 байт

Объем данных, необходимых для таблицы cases не должен учитывать объём поля `iso_code`. Другими словами Vca (pure) = 56 байт

Объем данных, необходимых для таблицы vaccinations не должен учитывать объём поля `iso_code`. Другими словами Vv (pure) = 72 байт

`V_pure / V = (V_co [pure] + Vca [pure] + Vv [pure]) / (V_co + Vca + Vv) = (108 + 56 + 72) / (108 + 64 + 80) = 0.94`

***

## Запросы:
- минимальное/среднее/максимальное количество новых заболевших в сутки за весь/заданный период пандемии
```
SELECT MAX(new_cases) AS max_cases, MIN(new_cases) AS min_cases, AVG(new_cases) AS avg_cases
FROM (
    SELECT Cases.date, Cases.iso_code, SUM(Cases.new_cases) AS new_cases FROM Cases
    WHERE (Cases.date >= DATE '2021-10-08') AND (Cases.date <= DATE '2021-10-09') AND (Cases.iso_code="RU")
    GROUP BY Cases.iso_code
)
```

- максимальное количество новых вакцинированных в сутки за весь/заданный период вакцинации
```
SELECT
MAX(new_vaccinations) AS max_new_vaccinations,
FROM (
    SELECT Vaccinations.date, Vaccinations.iso_code, SUM(Vaccinations.new_vaccinations) AS new_vaccinations
    FROM Vaccinations
    WHERE (Vaccinations.date >= DATE '2021-10-08') AND (Vaccinations.date <= DATE '2021-10-09') AND (Cases.iso_code="RU")
    GROUP BY Vaccinations.iso_code
)
```

- общее количество заболевших по миру/стране за весь/заданный период пандемии
```
SELECT Cases.date, Cases.iso_code, SUM(Cases.new_cases) AS total_cases FROM Cases
WHERE (Cases.date >= DATE '2021-10-08') AND (Cases.date <= DATE '2021-10-09') AND (Cases.iso_code == "RU")
```

- диаграммы общего количества новых заболевших в сутки за определённый период пандемии
```
SELECT Cases.date, Cases.iso_code, SUM(Cases.new_cases) FROM Cases
WHERE (Cases.date >= DATE '2021-10-08') AND (Cases.date <= DATE '2021-10-09') AND (Cases.iso_code == "RU")
GROUP BY Cases.date
```

- график зависимости заболевших в стране от плотности населения
```
SELECT Country.iso_code, Country.population_density, cases FROM Country
INNER JOIN (
    SELECT iso_code, SUM(Cases.new_cases) AS cases FROM Cases
    WHERE (Cases.date >= DATE '2021-10-08') AND (Cases.date <= DATE '2021-10-09')
    GROUP BY Cases.iso_code
) AS T
ON Country.iso_code=T.iso_code
```

***
# Сравнение реляционной и нереляционной БД
- Избыточность модели
    1) Для нереляционной БД - 0.94
    2) Для реляционной БД - 0.94

- Объем данных
    1) Для нереляционной БД - 3202320 Б = 3 МБ
    2) Для реляционной БД - 2882160 Б = 2.8 МБ

- Сложность запросов
    - Поиск максимального количество заболевших в день за определенный период
        1) Для нереляционной БД - _O(N)_, _N_ - количество наблюдений
        2) Для реляционной БД - _O(N)_, _N_ - количество наблюдений

    - Поиск зависимости количества заболевших от плотности населения за определенный период.
        1) Для нереляционной БД - _(N<sup>2</sup> * M)_, _N_ - количество наблюдений, _M_ - количество стран
        2) Для реляционной БД - _(N<sup>2</sup> * M)_, _N_ - количество наблюдений, _M_ - количество стран
***

# Вывод
Исходя из полученных во время сравнения значений можно сделать вывод, что для данной задачи нет принципиальной разницы для выбора СУБД.
Стоит исходить из удобства использования и надежности СУБД.

Плюсы использования РСУБД:
- Незначительно меньшее занимаемое пространство
- Более короткие запросы к БД.

Плюсы использования НСУБД MongoDB:
- Удобный инструментарий для просмотра содержимого и отладки запросов БД
- Гибкость документов, которая позволяет не занимать память для неиспользуемых полей.
- Интегрированность БД, которая защищает данные от разного рода инъекций.
***

# Примеры данных:
## Country коллекция
```
[
  {
    "iso_code": "RU",
    "continent": "Europe",
    "location": "Russia",
    "population": 145912022.0,
    "population_density": 8.823,
    "median_age": 39.6,
    "aged_65_older": 14.178,
    "aged_70_older": 9.393
  }
]
```

## Cases коллекция

```
[
  {
    "date": ISODate("2021-10-10"),
    "iso_code": "RU",
    "total_cases": 41793484,
    "new_cases": 154930,
    "new_cases_smoothed": 151413.0,
    "total_cases_per_million": 125537.974,
    "new_cases_per_million": 465.374,
    "new_cases_smoothed_per_million": 454.81
  }
]
```

## Vaccinations коллекция

```
[
  {
    "date": ISODate("2021-10-10"),
    "iso_code": "RU",
    "people_vaccinated": 210700361,
    "people_fully_vaccinated": 180086143,
    "new_vaccinations": 743608.0,
    "new_vaccinations_smoothed": 773763.0,
    "total_vaccinations_per_hundred": 113.89,
    "people_vaccinated_per_hundred": 62.65,
    "people_fully_vaccinated_per_hundred": 53.55,
    "new_vaccinations_smoothed_per_million": 2301.0
  }
]
```