#**client**

Экземпляр точки доступа к API МойСклад

```js
var client = require('moysklad-client').createClient()
```

###client.from(type)
Возвращает объект [запроса][1] для типа сущности `type` привязанный к экзепляру клиента `client`
```js
var query = client.from('customerOrder');
```
[TODO Описать особенность возвращаемого query]

####Parameters
| Наименование| Тип        |   Описание             |
|-------------|------------|------------------------|   
|   type      | `String`   | тип объекта            |

####Return
`Object` - объект [запроса][2]

##Получение сущностей

###client.load(type, uuid [, callback])
Получение сущности по идентификатору 

```js
var invoiceUuid = '96a135f5-0290-11e4-37bb-002590a28eca';
var invoice = client.load('invioceOut', invoiceUuid);
```
Синхронный режим
```js
client.load('invioceOut', invoiceUuid, function (err, invoice) {
    if (err) // обработаем ошибку
    console.log(invoice.name);
})
```

####Parameters
| Наименование| Тип        |   Описание             | Обязательный  |
|-------------|------------|------------------------|---------------|
|   type      | `String`   | тип объекта            | да   |
|   uuid      | `String`   | идентификатор сущности | да   |
|   callback  | `Function` | асинхронный режим      | нет  |

####Return
`Object` - [сущность][3] МойСклад

-------

###client.load(type, uuids [, callback])
Получение коллекции сущностей по списку идентификаторов

```js
var demandsUuids = [
    '96a135f5-0290-11e4-37bb-002590a28eca',
    '3371f4e0-0274-11e4-6f3d-002590a28eca',
    '8a0cce03-01e9-11e4-ce99-002590a28eca'
];
var demands = client.load('demand', demandsUuids);
```

####Parameters
| Наименование| Тип        |   Описание             | Обязательный
|-------------|------------|------------------------|------------- |
|   type      | `String`   | тип объекта            | да |
|   uuids     | `Array`    | тассив идентификаторов | да |
|   callback  | `Function` | асинхронный режим      | нет |

####Return
`Array` - [коллекция объектов][4] МойСклад

------

###client.load([type,] query [, callback])
Возвращает коллекцию сущностей согласно указанному запросу

1. Предварительное создание и формирование запроса [TODO Test]

    ```js
    var query = require('moysklad-client').createQuery();
    
    query.select({ applicable: true })
        .count(10);
    
    var orders = client.load('customerOrder', query);
    ```
    
2. Запрос сформированный методом [client.from()](#clientfromtype)
    
    ```js
    var query = client.from('customerOrder')
        .select({ applicable: true })
        .count(10);
    
    var orders = client.load(query);
    ```

####Parameters
| Наименование| Тип        |   Описание             | Обязательный
|-------------|------------|------------------------|--------------
|   type      | `String`   | тип объекта. Необходимо указать если тип не определен в запросе.    | нет |
|   query     | `Object`   | [запрос][5] на выборку | да |
|   callback  | `Function` | асинхронный режим      | нет |

####Return
`Array` - [коллекция объектов][6] МойСклад

------

###client.chain([type,] query [, callback]) `[TODO]`
Возвращает коллекцию сущностей согласно указанному запросу, обернутую методом [lodash.chain()][7]

Пример с применением метода lodash [pluck()][8]
```js
var query = require('moysklad-client').createQuery()
    .select({ applicable: true })
    .count(3);

var ordersNames = client.chain('customerOrder', query)
    .pluck('name').value();
    
// ordersNames → ['000001', '000002', '000003']
```

####Parameters
Конфигурация параметров см. [client.load()](##clientloadtype-query--callback)

####Return
`Object` - объект обертка, см. [lodash.chain()][9]

-------

###client.first([type,] query [, callback])
Возвращает первый объект из коллекции соответствующей запросу

```js
var query = require('moysklad-client').createQuery()
    .select({ uuid: '96a135f5-0290-11e4-37bb-002590a28eca' });

var order = client.first('customerOrder', query);
```

####Parameters
Конфигурация параметров см. [client.load()](##clientloadtype-query--callback)

####Return
`Object` - [сущность][10] МойСклад

-------

###client.total([type,] query [, callback])
Возвращает кол-во элементов в коллекции соответствующей запросу

Пример получения общего кол-ва проведенных заказов:
```js
var query = require('moysklad-client').createQuery()
    .select({ applicable: true });

var totalOrders = client.total('customerOrder', query);
    
// totalOrders → 2442
```

####Parameters
Конфигурация параметров см. [client.load()](##clientloadtype-query--callback)

####Return
`Number` - количество сущностей

-------

##Сохранение сущностей

###client.save([type,] entity [, callback])
Сохранение новой или обновление [сущности МойСклад][11]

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

####Parameters
| Наименование| Тип        |   Описание             | Обязательный |
|-------------|------------|------------------------|--------------|
|   type      | `String`   | тип объекта. Необходимо указать если сохраняемый объект `entity` не содержит свойства `TYPE_NAME`.             | нет |
|   entity      | `Object`   | сохраняемая сущность МойСклад | да |
|   callback  | `Function` | асинхронный режим      | нет |

####Return
`Object` - сохраненная [сущность][12] МойСклад

-------

###client.save([type,] entities [, callback])
Создание или обновление [сущностей МойСклад][13]

```js
var newOrders = [
    { description: 'Заказ №1' },
    { description: 'Заказ №2' }
];

var ordersUuids = client.save('customerOrder', newOrders);

// ordersUuids → [массив идентификаторов созданных заказов]
```

####Parameters
| Наименование| Тип        |   Описание             |
|-------------|------------|------------------------|   
|   type      | `String`   | тип объекта. Необходимо указать если сохраняемые объекты не содержат свойства `TYPE_NAME`.             |
|   entities      | `Array`   | массив объектов [сущностей МойСклад][14] |
|   callback  | `Function` | асинхронный режим      |

####Return
`Array` - массив идентификаторов сохраненных объектов

-------

##Получение остатков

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

####Parameters
| Наименование| Тип        |   Описание             | Обязательный |
|-------------|------------|------------------------|--------------|
|   options      | `Object`   | параметры запроса остатков| нет |
|   callback  | `Function` | асинхронный режим      | нет |

#####Свойства объекта `options`:
| Наименование| Тип        |   Описание             | 
|-------------|------------|------------------------|   
|   moment      | `Date` или [moment][15]   | момент времени, на который необходимо получить остатки (текущий момент времени по умолчанию)            |
|   goodUuid      | `String`   | uuid товара или папки товаров, по которым необходимо получить остатки |
|   goodName  | `String` | название товара или часть названия товаров, по которым необходимо получить остатки      |
|   storeUuid  | `String` | uuid склада, в рамках которого необходимо получить остатки      |
|   stockMode  | `String` | позволяет задать ограничение по численному значению остатка (возможные значения [TODO])      |
|   showConsignments  | `Boolean` | определяет группировку результатов - если `true`, то группировка осуществляется по сериям (что позволяет отображать характеристики), если `false`, то группировка результатов осуществляется по товарам      |

#####Возможные значения параметра `stockMode`:
| Значение    | Описание        |  
|-------------|------------|
|   ALL_STOCK | все товары   | 
|  POSITIVE_ONLY  |  только положительные остатки, с учетом резерва  | 
|  NEGATIVE_ONLY  |  только отрицательные значения  | 
|  NON_EMPTY  |  отрицательные и положительные значения  | 
|  UNDER_MINIMUM_BALANCE_ONLY  | ниже неснижаемого остатка   | 
|  USE_RESERVES |  с учетом резерва  | 


####Return
`Object` - объект содержащий данные по остаткам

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

-------

###client.stockForGood(options [, callback])
Получение расшифровки остатков по указанному товару 

```js
var options = {
        goodUuid: '3edef692-9bd2-11e3-804e-002590a28eca',
        storeUuid: 'eed5fae7-c949-4258-8e27-69f306d7166c'
    };

    var stock = client.stockForGood(options);
```

####Parameters
| Наименование| Тип        |   Описание             | Обязательный |
|-------------|------------|------------------------|--------------|
|   options      | `Object`   | параметры запроса остатков| **да** |
|   callback  | `Function` | асинхронный режим      | нет |

#####Свойства объекта `options`:
| Наименование| Тип        |   Описание             | 
|-------------|------------|------------------------|   
|   moment      | `Date` или [moment][15]   | момент времени, на который необходимо получить остатки (текущий момент времени по умолчанию)            |
|   goodUuid      | `String`   | uuid товара, по которому запрошена детализация остатков (**пустое значение не допускается**) |
|   storeUuid  | `String` | uuid склада, в рамках которого необходимо получить остатки      |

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

-------

###client.slot(options [, callback])
Получение остатков на складе с детализацией по сериям и местам хранения (ячейкам)

```js
var options = {
        goodUuid: '3edef692-9bd2-11e3-804e-002590a28eca',
        storeUuid: 'eed5fae7-c949-4258-8e27-69f306d7166c'
    };

var slot = client.slot(options);
```

####Parameters
| Наименование| Тип        |   Описание             | Обязательный |
|-------------|------------|------------------------|--------------|
|   options      | `Object`   | параметры запроса остатков| **да** |
|   callback  | `Function` | асинхронный режим      | нет |

#####Свойства объекта `options`:
| Наименование| Тип        |   Описание             | 
|-------------|------------|------------------------|   
|   storeUuid  | `String` | uuid склада, в рамках которого необходимо получить остатки (**пустое значение не допускается**)     |
|   goodUuid      | `String` или `Array`   | uuid товара или массив uuid, по которым запрошена детализация остатков |


####Return
`Object` - объект содержащий данные по остаткам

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

-------


  [1]: /wmakeev/moysklad-client/wiki/query
  [2]: /wmakeev/moysklad-client/wiki/query
  [3]: /wmakeev/moysklad-client/wiki/entity
  [4]: /wmakeev/moysklad-client/wiki/collection
  [5]: /wmakeev/moysklad-client/wiki/query
  [6]: /wmakeev/moysklad-client/wiki/collection
  [7]: http://lodash.com/docs#chain
  [8]: http://lodash.com/docs#pluck
  [9]: http://lodash.com/docs#chain
  [10]: /wmakeev/moysklad-client/wiki/entity
  [11]: /wmakeev/moysklad-client/wiki/entity
  [12]: /wmakeev/moysklad-client/wiki/entity
  [13]: /wmakeev/moysklad-client/wiki/entity
  [14]: /wmakeev/moysklad-client/wiki/entity
  [15]: http://momentjs.com/
  [16]: /wmakeev/moysklad-client/wiki/entity