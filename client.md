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
|   type      | `String`   | Тип объекта            |

####Return
`Object` - объект [запроса][1]

##Загрузка сущностей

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
| Наименование| Тип        |   Описание             |
|-------------|------------|------------------------|   
|   type      | `String`   | Тип объекта             |
|   uuid      | `String`   | Идентификатор сущности |
|   callback  | `Function` | Асинхронный режим      |

####Return
`Object` - [сущность][3] МойСклад

####Callback
function(err, data)
Указывается при асинхронном режиме выполнения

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
| Наименование| Тип        |   Описание             |
|-------------|------------|------------------------|   
|   type      | `String`   | Тип объекта             |
|   uuids     | `Array`    | Массив идентификаторов |
|   callback  | `Function` | Асинхронный режим      |

####Return
`Array` - [коллекция объектов][2] МойСклад

####Callback
function(err, data)
Указывается при асинхронном режиме выполнения

------

###client.load([type,] query [, callback])
Получение коллекции сущностей согласно указанному запросу

1. Предварительное создание и формирование запроса

    ```js
    var query = client.createQuery();
    query.select({ applicable: true }).count(10);
    
    var orders = client.load('customerOrder', query);
    ```

2. Запрос задается ввиде простого объекта

    ```js
    var orders = client.load('customerOrder', { applicable: true });
    ```
3. Запрос сформированный методом client.from
    
    ```js
    var query = client.createQuery();
    query.select({ applicable: true }).count(10);
    
    var orders = client.load('customerOrder', query);
    ```

####Parameters
| Наименование| Тип        |   Описание             |
|-------------|------------|------------------------|   
|   type      | `String`   | Тип объекта. Необходимо указать если тип не определен в запросе.    |
|   query     | `Object`   | [Запрос][1] на выборку |
|   callback  | `Function` | Асинхронный режим      |

####Return
`Array` - [коллекция объектов][2] МойСклад

####Callback
function(err, data)
Указывается при асинхронном режиме выполнения

------

###client.first([type,] query [, callback])
Возвращает первый объект из коллекции сформированной согласно запросу
####Parameters
| Наименование| Тип        |   Описание             |
|-------------|------------|------------------------|   
|   type      | `String`   | Тип объекта. Необходимо указать если тип не определен в запросе.    |
|   query     | `Object`   | [Запрос][1] на выборку |
|   callback  | `Function` | Асинхронный режим      |

####Return
`Object` - [сущность][3] МойСклад

####Callback
function(err, data)
Указывается при асинхронном режиме выполнения

-------



  [1]: /query
  [2]: /collection
  [3]: /entity