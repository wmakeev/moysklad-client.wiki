#**client**
Объект включающий базовые методы для обмена данными с МойСклад.


- [Создание клиента](/wmakeev/moysklad-client/wiki/client#%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82%D0%B0)
    - [createClient](/wmakeev/moysklad-client/wiki/client#moyskladcreateclientlogin-password)
- [Авторизация](#%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)
    - [setAuth](#clientsetauthlogin-password)
- [Создание запроса](#%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D0%B0)
    - [from](#clientfromtype)
- [Получение сущностей](#%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D1%81%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D0%B5%D0%B9)
    - [load](#clientloadtype-uuiduuidsquery--options--callback)
    - [chain](#clientchaintype-uuiduuidsquery--options--callback)
    - [first](#clientfirsttype-query--options--callback)
    - [total](#clienttotaltype-query--options--callback)
- [Сохранение сущностей](#%D0%A1%D0%BE%D1%85%D1%80%D0%B0%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D1%81%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D0%B5%D0%B9)
    - [save](#clientsavetype-entityentities--callback)
- [Опции `client.options`](#%D0%9E%D0%BF%D1%86%D0%B8%D0%B8-clientoptions)
    - [filterLimit](#optionsfilterlimit)
- [Получение остатков](#%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BE%D1%81%D1%82%D0%B0%D1%82%D0%BA%D0%BE%D0%B2)
    - [stock](#clientstockoptions-callback)
    - [stockForGood](#clientstockforgoodoptions--callback)
    - [slot](#clientslotoptions--callback)
- [Взаиморасчеты](#%D0%92%D0%B7%D0%B0%D0%B8%D0%BC%D0%BE%D1%80%D0%B0%D1%81%D1%87%D0%B5%D1%82%D1%8B)
    - [mutualSettlement](#clientmutualsettlementoptions--callback)
    - [mutualSettlementForCustomer](#clientmutualsettlementforcustomercustomeruuid--options--callback)

##Создание клиента

###moysklad.createClient([login, password])
Создает экземпляр клиента - точка доступа к API МойСклад

```js
var moysklad = require('moysklad-client');
var client = moysklad.createClient('login@account', 'password');
```

####Параметры
| Наименование| Тип        |   Описание             | Обязательный  |
|-------------|------------|------------------------|---------------|
|   `login`   | `String`   | логин пользователя с правами доступа к обмену данными            | нет
|   `password`| `String`   | пароль            | нет

[перейти к заголовку](#client)

##Авторизация

####client.setAuth([login, password])
Логин и пароль для доступа к сервису можно указать при [создании экзепляра клиента][1] либо после через вызов метода `client.setAuth`.
```js
var moysklad = require('moysklad-client');
var client = moysklad.createClient();
..
client.setAuth('login@account', 'password');
```

####Параметры
| Наименование| Тип        |   Описание             | Обязательный  |
|-------------|------------|------------------------|---------------|
|   `login`   | `String`   | логин пользователя с правами доступа к обмену данными            | да
|   `password`| `String`   | пароль            | да

Кириллическое имя пользователя и пароль не подходят для авторизации. Чтобы обойти это ограничение, вы можете использовать вместо имени пользователя почтовый адрес, указанный при регистрации учетной записи. Если почтовый адрес указан в более чем одной учетной записи пользователя, то в качестве логина его использовать уже нельзя.

####Node.js
Логин и пароль можно задать в переменных окружения `MOYSKLAD_LOGIN` и `MOYSKLAD_PASSWORD` соответственно. Во время авторизации библиотека считает логин и пароль из указанных переменных.

####Google Script
Логин и пароль можно сохранить в [пользовательских настройках][2] скрипта с ключами `MOYSKLAD_LOGIN` и `MOYSKLAD_PASSWORD` соответственно.
```js
var userProperties = PropertiesService.getUserProperties();

// Сохранить пароль в пользовательском контексте скрипта (один раз для каждого скрипта)
userProperties.setProperties({
    'MOYSKLAD_LOGIN'    : login,
    'MOYSKLAD_PASSWORD' : password
});
    
// Прочитать логин и пароль и установить данные в клиенте перед началом работы
client.setAuth(
  userProperties.getProperty('MOYSKLAD_LOGIN'),
  userProperties.getProperty('MOYSKLAD_PASSWORD')
);
```

####Taist (Браузер)
При подключении библиотеки к контексту рабочей вкладки приложения МойСклад логин и пароль указывать не обязательно (см. раздел [Быстрый старт - Taist][3]). Обращение к сервису будет осуществляться в рамках прав текущего пользователя.

####Return
`this` - для цепочки вызовов

[перейти к заголовку](#client)

##Создание запроса

###client.from(type)
Возвращает объект [запроса][4] для типа сущности `type`, привязанный к текущему экзепляру клиента `client`. Используется для краткой записи сложных запросов.
```js
var query = client.from('customerOrder');
```
Запрос, полученный методом `client.from`, отличается от простого запроса, созданного с помощью [`createQuery`](/wmakeev/moysklad-client/wiki/query#clientcreatequeryqueryobj--options), тем, что расширен [методами клиента]() `client`: 

 - [`load`][5]
 - [`first`][6]
 - [`total`][7]
 - [`chain`][8]
 
и содержит информацию о типе запрашиваемой сущности. 

Поэтому, при вызове перечисленных выше методов из сформированного запроса, передавать тип сущности `type` и запрос `query` не требуется,

```js
var order = client.from('customerOrder').first();
```

но могут быть переданы остальные необязательные параметры `options` и `callback`.

```js
var order = client.from('customerOrder')
    .first({ fileContent: true }, function (err, data) {
        if (err) throw err;
        console.log(data.name);
    });
```

Подробная информация о составлении запросов представлена в разделе [`Query`][9].

####Параметры
| Наименование| Тип        |   Описание             |
|-------------|------------|------------------------|   
|   `type`      | `String`   | тип объекта            |

####Return
`Object` - объект [запроса][10]

[перейти к заголовку](#client)

##Получение сущностей

- [load](#clientloadtype-uuiduuidsquery--options--callback)
- [chain](#clientchaintype-uuiduuidsquery--options--callback)
- [first](#clientfirsttype-query--options--callback)
- [total](#clienttotaltype-query--options--callback)

###client.load([type,] {uuid|uuids|query} [, options] [, callback])
Получение сущности по идентификатору `uuid`, списку идентификаторов `uuids` или [запросу][11] `query`.

#### Получение сущности по идентификатору `uuid`
`client.load(type, uuid [, options] [, callback])`

```js
var invoiceUuid = '96a135f5-0290-11e4-37bb-002590a28eca';
var invoice = client.load('invioceOut', invoiceUuid);
```

#### Получение сущностей по списку идентификаторов `uuids`
`client.load(type, uuids [, options] [, callback])`

```js
var demandsUuids = [
    '96a135f5-0290-11e4-37bb-002590a28eca',
    '3371f4e0-0274-11e4-6f3d-002590a28eca',
    '8a0cce03-01e9-11e4-ce99-002590a28eca'
];
var demands = client.load('demand', demandsUuids);
```

#### Получение сущностей по запросу `query`
`client.load([type,] query [, options] [, callback])`

1. Предварительное создание и формирование запроса

    ```js
    var query = require('moysklad-client').createQuery();
    
    query.select({ applicable: true })
        .count(10);
    
    var orders = client.load('customerOrder', query);
    ```
    
2. Запрос сформированный методом [`client.from`][12]
    
    ```js
    var query = client.from('customerOrder')
        .select({ applicable: true })
        .count(10);
    
    var orders = client.load(query);
    ```


####Параметры
| Наименование| Тип        |   Описание             | Обязательный  |
|-------------|------------|------------------------|---------------|
|   `type`      | `String`   | тип объекта            | тип сущности указывать не обязательно, если указан запрос сформированный методом [`client.from`][13]   |
|   `uuid`, `uuids` или `query`      | `String`, `Array` или [`Query`][14]  | идентификатор сущности, массив идентификаторов или [запрос][15] | да   |
|   `options`   | `Object`   | [Параметры запроса][16] можно указать если передан список идентификаторов `uuids` или запрос `query`. При получении сущности по идентификатору допускается только один параметр - [`fileContent`][17] в формате `{fileContent: true}`, по умолчанию `false`.       | нет   |
|   `callback`  | `Function` | `function (err, data)`      | нет  |

####Return
 1. `Object` - [сущность][18] МойСклад, если указан идентификатор `uuid`
 2. `Array` - [коллекция объектов][19] МойСклад, если указан список идентификаторов `uuids` или запрос `query`

[перейти к заголовку](#client)


###client.chain([type,] {uuid|uuids|query} [, options] [, callback])
Получает сущность или коллекцию сущностей согласно параметрам и возвращает результат обернутый методом [`lodash.chain`][20].

Пример с применением метода [`lodash.pluck`][21]
```js
var query = require('moysklad-client').createQuery()
    .select({ applicable: true })
    .count(3);

var ordersNames = client.chain('customerOrder', query)
    .pluck('name').value();
    
// ordersNames → ['000001', '000002', '000003']
```

####Параметры
Конфигурация параметров аналогична методу [`client.load`][22]

####Return
`Object` - объект обертка, см. [`lodash.chain`][23]

[перейти к заголовку](#client)

###client.first([type,] query [, options] [, callback])
Возвращает первый объект из коллекции соответствующей запросу

```js
var query = require('moysklad-client').createQuery()
    .select({ uuid: '96a135f5-0290-11e4-37bb-002590a28eca' });

var order = client.first('customerOrder', query);
```

####Параметры
Описание параметров см. [`client.load`][24]

####Return
`Object` - [сущность][25] МойСклад

[перейти к заголовку](#client)


###client.total([type,] query [, options] [, callback])
Возвращает кол-во элементов в коллекции соответствующей запросу

Пример получения общего кол-ва проведенных заказов:
```js
var query = require('moysklad-client').createQuery()
    .select({ applicable: true });

var totalOrders = client.total('customerOrder', query);
    
// totalOrders → 2442
```

####Параметры
Описание параметров см. [`client.load`][26]

####Return
`Number` - количество сущностей

[перейти к заголовку](#client)

##Сохранение сущностей

###client.save([type,] {entity|entities} [, callback])
Сохранение новой или обновление [сущности МойСклад][27]

```js
var newOrder = {
    description: 'Это примечание для нового заказа'
};

var newOrder = client.save('customerOrder', newOrder);

console.log(newOrder.name); // → 0002345
```

или

```js
var newOrder = {
    TYPE_NAME: 'moysklad.customerOrder' // или 'customerOrder'
    description: 'Это примечание для нового заказа'
};

var newOrder = client.save(newOrder);
```

или

```js
var order = client.load('customerOrder', '258b1bbe-034a-11e4-d6db-002590a28eca');

order.description += '\nЗаказ обновлен через API';

var order = client.save(order);
```
Сохранение нескольких объектов
```js
var newOrders = [
    { description: 'Заказ №1' },
    { description: 'Заказ №2' }
];

var ordersUuids = client.save('customerOrder', newOrders);

// ordersUuids → [массив идентификаторов созданных заказов]
```

####Параметры
| Наименование| Тип        |   Описание             | Обязательный |
|-------------|------------|------------------------|--------------|
|   `type`      | `String`   | тип объекта. Необходимо указать если сохраняемый объект(ы) не содержит свойства `TYPE_NAME`.             | нет |
|   `entity` или `entities`      | `Object` или `Array`  | сохраняемая сущность или массив сущностей МойСклад.| да |
|   `callback`  | `Function` | `function (err, data)`      | нет |

####Return
`Object` - сохраненная [сущность][28] МойСклад или массив `Array` идентификаторов сохранненных сущностей.

[перейти к заголовку](#client)

##Опции `client.options`
Дополнительные настройки клиента

###options.filterLimit
Максимальное кол-во элементов [в фильтре по списку значений][29] при составлении запроса к сервису. Если кол-во элементов больше установленного лимита, то запрос будет автоматически разбит на несколько составных запросов.

```js
var uuids = [ ... ]; // массив из 70 идентификаторов

client.options.filterLimit = 40;

// 70 заказов будут загружены за 2 запроса по 40 и 30 элементов на первый и второй запрос соответственно.
var orders = client.from('customerOrder').uuids(uuids).load();
```

Значение по умолчанию - **50**

Для [GoogleScript][30], учитывая низкую производительность и ряд ограничений, для надежной работы рекомендуется установить значение в среднем от 20 до 30, в зависимости от размера получаемых сущностей. 

[перейти к заголовку](#client)

##Получение остатков

- [stock](#clientstockoptions-callback)
- [stockForGood](#clientstockforgoodoptions--callback)
- [slot](#clientslotoptions--callback)

> Методы получения остатков работают на основе JSON сервисов, поэтому результаты ответа сервера возвращаются без каких-либо преобразований со стороны библиотеки.

###client.stock([options, callback])
Получение остатков по товарам или сериям 

```js
var options = {
        goodUuid: 'd2d332ff-e191-11e3-d0c0-002590a29eca',
        showConsignments: true
    };

var stock = client.stock(options);
```

####Параметры
| Наименование| Тип        |   Описание             | Обязательный |
|-------------|------------|------------------------|--------------|
|   `options`      | `Object`   | параметры запроса остатков| нет |
|   `callback`  | `Function` | `function (err, data)`      | нет |

#####Свойства объекта `options`:
| Наименование| Тип        |   Описание             | 
|-------------|------------|------------------------|   
|   `moment`      | `Date` или [`moment`][31]   | момент времени, на который необходимо получить остатки (текущий момент времени по умолчанию)            |
|   `goodUuid`      | `String`   | uuid товара или папки товаров, по которым необходимо получить остатки |
|   `goodName`  | `String` | название товара или часть названия товаров, по которым необходимо получить остатки      |
|   `storeUuid`  | `String` | uuid склада, в рамках которого необходимо получить остатки      |
|   `stockMode`  | `String` | позволяет задать ограничение по численному значению остатка (возможные значения [TODO])      |
|   `showConsignments`  | `Boolean` | определяет группировку результатов - если `true`, то группировка осуществляется по сериям (что позволяет отображать характеристики), если `false`, то группировка результатов осуществляется по товарам      |

#####Возможные значения параметра `stockMode`:
| Значение    | Описание        |  
|-------------|------------|
|   `ALL_STOCK` | все товары   | 
|  `POSITIVE_ONLY`  |  только положительные остатки, с учетом резерва  | 
|  `NEGATIVE_ONLY`  |  только отрицательные значения  | 
|  `NON_EMPTY`  |  отрицательные и положительные значения  | 
|  `UNDER_MINIMUM_BALANCE_ONLY`  | ниже неснижаемого остатка   | 
|  `USE_RESERVES` |  с учетом резерва  | 


####Return
`Array` - массив содержащий данные по остаткам

Пример параметров `options`:
```
{
    goodUuid: 'd2d332ff-e191-11e3-d0c0-002590a29eca',
    showConsignments: true
}
```
результат
```
[
    { 
        goodRef: {
            name: 'Сумка женская TSD (601631 DENIM) #5539',
            code: '5539',
            objectType: 'Good',
            uuid: 'd2d332ff-e191-11e3-d0c0-002590a29eca'
        },
        storeRef: null,
        realGoodRef: null,
        productCode: '601631 denim #5539',
        uomName: 'шт',
        consignmentName: 'Сумка женская TSD (601631 DENIM) #5539',
        quantity: 6,
        reserve: 0,
        reserveForSelectedAgent: null,
        inTransit: 0,
        inTransitForSelectedAgent: null,
        stock: 6,
        sumTotal: 575931,
        saleAmount: 822000,
        minimumBalance: 3,
        category: 'Товары в обороте/TSD',
        externalCode: 'TYK7rwyDhOurk6LkZgYUb3',
        defaultConsignment: true,
        salePrice: 137000,
        consignmentUuid: 'd2d33d62-e191-11e3-db10-002590a29eca',
        parentUuid: 'd2c7e9a8-e191-11e3-981a-002590a29eca'
    }
]
```

[перейти к заголовку](#client)

###client.stockForGood(options [, callback])
Получение расшифровки остатков по указанному товару 

```js
var options = {
        goodUuid: '3edef692-9bd2-11e3-804e-002590a28eca',
        storeUuid: 'eed5fae7-c949-4258-8e27-69f306d7166c'
    };

    var stock = client.stockForGood(options);
```

####Параметры
| Наименование| Тип        |   Описание             | Обязательный |
|-------------|------------|------------------------|--------------|
|   `options`      | `Object`   | параметры запроса остатков| **да** |
|   `callback`  | `Function` | `function (err, data)`      | нет |

#####Свойства объекта `options`:
| Наименование| Тип        |   Описание             | 
|-------------|------------|------------------------|   
|   `moment`      | `Date` или [`moment`][32]   | момент времени, на который необходимо получить остатки (текущий момент времени по умолчанию)            |
|   `goodUuid`      | `String`   | uuid товара, по которому запрошена детализация остатков (**пустое значение не допускается**) |
|   `storeUuid`  | `String` | uuid склада, в рамках которого необходимо получить остатки      |

####Return
`Object` - объект содержащий данные по остаткам

Пример параметров `options`:
```
{
    goodUuid: 'd2d332ff-e191-11e3-d0c0-002590a29eca'
}
```
результат
```
// TODO
```

[перейти к заголовку](#client)

###client.slot(options [, callback])
Получение остатков на складе с детализацией по сериям и местам хранения (ячейкам)

```js
var options = {
        goodUuid: '3edef692-9bd2-11e3-804e-002590a28eca',
        storeUuid: 'eed5fae7-c949-4258-8e27-69f306d7166c'
    };

var slot = client.slot(options);
```

####Параметры
| Наименование| Тип        |   Описание             | Обязательный |
|-------------|------------|------------------------|--------------|
|   `options`      | `Object`   | параметры запроса остатков| **да** |
|   `callback`  | `Function` | `function (err, data)`      | нет |

#####Свойства объекта `options`:
| Наименование| Тип        |   Описание             | 
|-------------|------------|------------------------|   
|   `storeUuid`  | `String` | uuid склада, в рамках которого необходимо получить остатки (**пустое значение не допускается**)     |
|   `goodUuid`      | `String` или `Array`   | uuid товара или массив uuid, по которым запрошена детализация остатков |


####Return
`Array` - массив содержащий данные по остаткам

Пример параметров `options`:
```
{
    goodUuid: '3edef692-9bd2-11e3-804e-002590a28eca',
    storeUuid: 'eed5fae7-c949-4258-8e27-69f306d7166c'
}
```
результат
```
[
    {
        "consignmentRef": {
            "name": null, 
            "code": null, 
            "objectType": "Consignment", 
            "uuid": null
        }, 
        "goodRef": {
            "name": "Сумка женская TSD (601631 DENIM)", 
            "code": "5311", 
            "objectType": "Good", 
            "uuid": "3edef692-9bd2-11e3-804e-002590a28eca"
        }, 
        "productCode": "39423 grey/blue #5311", 
        "uomName": "шт", 
        "quantity": 0.0, 
        "category": "Товары в обороте/TSD",
        "slotRef": {
            "name": "M0443", 
            "code": null, 
            "objectType": "Slot", 
            "uuid": "a2f3d4f4-984c-4be1-aed9-a13f06c744bc"
        }, 
        "warehouseRef": {
            "name": "00 Основной склад", 
            "code": "M", 
            "objectType": "Warehouse", 
            "uuid": "eed5fae7-c949-4258-8e27-69f306d7166c"
        }, 
        "consignmentName": null, 
        "defaultConsignment": false, 
        "goodUuid": "3edef692-9bd2-11e3-804e-002590a28eca"
    },
    ...
]
```

[перейти к заголовку](#client)

##Взаиморасчеты

- [mutualSettlement](#clientmutualsettlementoptions--callback)
- [mutualSettlementForCustomer](#clientmutualsettlementforcustomercustomeruuid--options--callback)

> Методы получения взаиморасчетов на основе JSON сервисов, поэтому результаты ответа сервера возвращаются без каких-либо преобразований со стороны библиотеки.

###client.mutualSettlement([options] [, callback])
Получить список контрагентов, по которым есть взаиморасчеты.

Возвращает список, каждым элементом которого будет суммарная информация по взаиморасчетам с контрагентом — его идентификатор, имя, баланс на начало периода, баланс на окончание периода, приход и расход.

Пример получения взаиморасчетов для указанного контрагента за прошлый месяц:
```js
var moment = require('moment');

var options = {
    from: moment().add('month', -1).startOf('month'),
    to: moment().add('month', -1).endOf('month'),
    agentUuid: 'ac6d8ca5-ba93-4dd4-8221-e419e2b55cd6',
    includeCustomersWithZeroTurnover: true
};

var mutualSettlement = client.mutualSettlement(options);
```

####Параметры
| Наименование| Тип        |   Описание             | Обязательный |
|-------------|------------|------------------------|--------------|
|   `options`      | `Object`   | параметры запроса остатков | нет |
|   `callback`  | `Function` | `function (err, data)`      | нет |

В случае если параметры `options` не указаны, будут возвращены взаиморасчеты по всем контрагентам с не нулевыми оборотами за последний месяц (предыдущие 30 дней).

#####Свойства объекта `options`:
| Наименование| Тип        |   Описание             |
|-------------|------------|------------------------|
|   `from`      | `Date` или [`moment`][33]    | дата начала периода| 
|   `to`      | `Date` или [`moment`][34]    | дата начала периода|
|   `organizationUuid`      | `String`    | идентификатор организации| 
|   `agentUuid`      | `String`    | идентификатор контрагента| 
|   `contractUuid`      | `String`    | идентификатор договора| 
|   `projectUuid`      | `String`    | идентификатор проекта|
|   `includeCustomersWithZeroTurnover`      | `Boolean`    | флаг (`true` или `false`), позволяющий управлять попаданием в результат данных по контрагентам с нулевыми оборотами| 



####Return
`Array` - массив содержащий данные взаиморасчетов

результат:
```
[ 
    { 
        name: 'ИП Иванов И.А.',
        archived: false,
        beginningBalance: 96000,
        finalBalance: 96000,
        incoming: 3371205,
        outcoming: 3371205,
        uuid: 'ac6d8ca4-ba97-4dd4-8221-e219f2b55cd6' 
    },
    ...
]
```

[перейти к заголовку](#client)

###client.mutualSettlementForCustomer(customerUuid [, options] [, callback])
Получение детальной информации по взаиморасчетам с контрагентом за последние 30 дней (месяц) в детализации по документам.

```js
var moment = require('moment');

var options = {
    projectId: 'ac6d8ca4-ba97-4dd4-8221-e219f2b55cd6'
};

var mutualSettlement = client.mutualSettlement('ac6d8ca5-ba93-4dd4-8221-e419e2b55cd6', options);
```

####Параметры
| Наименование| Тип        |   Описание             | Обязательный |
|-------------|------------|------------------------|--------------|
| `customerUuid` | `String` | идентификатор контрагента | **да** |
|   `options`      | `Object`   | параметры запроса остатков | нет |
|   `callback`  | `Function` | `function (err, data)`      | нет |

#####Свойства объекта `options`:
| Наименование| Тип        |   Описание             |
|-------------|------------|------------------------|
|   `projectUuid`      | `String`    | идентификатор проекта| 
|   `contractUuid`      | `String`    | идентификатор договора |

####Return
`Array` - массив содержащий информацию о документах

результат:
```
[ 
    { 
        version: 0,
        readMode: null,
        changeMode: null,
        name: 'MI-pmt-00331',
        description: '',
        externalCode: null,
        code: null,
        applicable: true,
        sourceAgentRef: { 
            name: null,
            code: null,
            objectType: 'Agent',
            uuid: 'ac6d8ca5-ba93-4dd4-8221-e215e2b55cd6' 
        },
        sourcePlaceRef: { 
            name: null, 
            code: null, 
            objectType: null, 
            uuid: null 
        },
        targetAgentRef: { 
            name: null,
            code: null,
            objectType: 'Agent',
            uuid: 'e3cbd312-07ba-4e38-883a-9b79767514c7' 
        },
        targetPlaceRef: { 
            name: null, 
            code: null, 
            objectType: null, 
            uuid: null 
        },
        retailStoreRef: { 
            name: null, 
            code: null, 
            objectType: null, 
            uuid: null 
        },
        moment: 1405335480000,
        stateRef: null,
        sumTO: { 
            sum: 1334160, 
            sumLongValue: 1334160 
        },
        projectRef: { 
            name: null, 
            code: null, 
            objectType: null, 
            uuid: null 
        },
        contractRef: { 
            name: null, 
            code: null, 
            objectType: null, 
            uuid: null 
        },
        createdBy: null,
        rate: 1,
        effectiveDiscount: 0,
        updated: null,
        created: null,
        deleted: null,
        employeeRef: { 
            name: null, 
            code: null, 
            objectType: null, 
            uuid: null 
        },
        uuid: '5ade729e-0da1-11e4-9088-002590a21eca',
        accountUuid: null,
        groupUuid: null,
        related: null 
    },
    ...
]
```

[перейти к заголовку](#client)


  [1]: #moyskladcreateclientlogin-password
  [2]: https://developers.google.com/apps-script/reference/properties/properties-service
  [3]: /wmakeev/moysklad-client/wiki/quick-start#taist---httptaist
  [4]: /wmakeev/moysklad-client/wiki/query
  [5]: #clientloadtype-uuiduuidsquery--options--callback
  [6]: #clientfirsttype-query--options--callback
  [7]: #clienttotaltype-query--options--callback
  [8]: #clientchaintype-uuiduuidsquery--options--callback
  [9]: /wmakeev/moysklad-client/wiki/query
  [10]: /wmakeev/moysklad-client/wiki/query
  [11]: /wmakeev/moysklad-client/wiki/query
  [12]: #clientfromtype
  [13]: /wmakeev/moysklad-client/wiki/client#clientfromtype
  [14]: /wmakeev/moysklad-client/wiki/query
  [15]: /wmakeev/moysklad-client/wiki/query
  [16]: /wmakeev/moysklad-client/wiki/query#%D0%9F%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D0%B0
  [17]: /wmakeev/moysklad-client/wiki/query#queryfilecontentbool
  [18]: /wmakeev/moysklad-client/wiki/entity
  [19]: /wmakeev/moysklad-client/wiki/collection
  [20]: http://lodash.com/docs#chain
  [21]: http://lodash.com/docs#pluck
  [22]: #clientloadtype-query--callback
  [23]: http://lodash.com/docs#chain
  [24]: #clientloadtype-query--callback
  [25]: /wmakeev/moysklad-client/wiki/entity
  [26]: #clientloadtype-query--callback
  [27]: /wmakeev/moysklad-client/wiki/entity
  [28]: /wmakeev/moysklad-client/wiki/entity
  [29]: /wmakeev/moysklad-client/wiki/query#%D0%92%D0%AB%D0%91%D0%9E%D0%A0%D0%9A%D0%90-%D0%9F%D0%9E-%D0%A1%D0%9F%D0%98%D0%A1%D0%9A%D0%A3-%D0%97%D0%9D%D0%90%D0%A7%D0%95%D0%9D%D0%98%D0%99-or
  [30]: https://developers.google.com/apps-script/
  [31]: http://momentjs.com/
  [32]: http://momentjs.com/
  [33]: http://momentjs.com/
  [34]: http://momentjs.com/