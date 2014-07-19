#**moysklad-client**


- [createClient](#moyskladcreateclientlogin-password)
- [logger](#moyskladlogger)
- [Инструменты `moysklad.tools`](#%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B-moyskladtools)
    - [clone](#toolscloneobj)
    - [description](#toolsdescriptionentity)
    - [reserve](#toolsreserveorder)
    - [getAttr](#toolsgetattrentity-metadatauuid)
    - [getAttrValue](#toolsgetattrvalueentity-metadatauuid)
    - [getPrice](#toolsgetpriceentity-pricetypeuuid)
    - [getPriceValue](#toolsgetpricevalueentity-pricetypeuuid)
    - [getProperty](#toolsgetpropertyentity-propertyname--defaultvalue)
    - [getPositions](#toolsgetpositionsentity)
    - [instanceOf](#toolsinstanceofentity-typename)

Получение библиотеки для работы с API МойСклад

```js
var moysklad = require('moysklad-client');
```

###moysklad.createClient([login, password])

Создание экземпляра точки доступа к API МойСклад.

```js
var client = moysklad.createClient();
```
Подробнее в разделе [client][1]

[перейти к заголовку](#moysklad-client)

###moysklad.logger
Логгер по умолчанию. Реализация логгера отличается в зависимости от сборки.

####moysklad.logger.{log|info|debug}
Аналог `console.log`

####moysklad.logger.{time|timeEnd}(name)
Аналог `console.time` и `console.timeEnd`

[перейти к заголовку](#moysklad-client)

##Инструменты `moysklad.tools`

- [clone](#toolscloneobj)
- [description](#toolsdescriptionentity)
- [reserve](#toolsreserveorder)
- [getAttr](#toolsgetattrentity-metadatauuid)
- [getAttrValue](#toolsgetattrvalueentity-metadatauuid)
- [getPrice](#toolsgetpriceentity-pricetypeuuid)
- [getPriceValue](#toolsgetpricevalueentity-pricetypeuuid)
- [getProperty](#toolsgetpropertyentity-propertyname--defaultvalue)
- [getPositions](#toolsgetpositionsentity)
- [instanceOf](#toolsinstanceofentity-typename)

Набор методов автоматизирующих ряд рутинных операций в процессе работы с сущностями МойСклад

```js
var tools = moysklad.tools;
```

###tools.clone(obj)
Клонирует объект МойСклад и обнуляет идентификаторы в новом объекте.
```js
var clonedOrder = tools.clone(order);
```
[перейти к заголовку](#moysklad-client)

###tools.description(entity)
Методы для работы с полем `description`.

####tools.description(entity).value()
Возвращает значение поля `description` сущности `entity`

####tools.description(entity).append(text)
Добавляет значение `text` в конец комментария `description` сущности `entity`

####tools.description(entity).prepend(text)
Добавляет значение `text` в начало комментария `description` сущности `entity`

[перейти к заголовку](#moysklad-client)

###tools.reserve(order)
Резервирует все товары в заказе `order`. 
Может быть передан любой документ наследник класса `order`.

[перейти к заголовку](#moysklad-client)

###tools.getAttr(entity, metadataUuid)
Возвращает объект `attributeValue` с определенным `metadataUuid` из массива `entity.attribute`. Если атрибут с указанным `metadataUuid` не найден, то метод создаст и вернет пустой объект атрибута и **добавит** созданный объект в массив `entity.attribute`.

> **ВНИМАНИЕ!** 
> Учитывая особенность работы метода его не следует использовать в качестве проверки наличия атрибута. Для этих целей можно применять `tools.getAttrValue`.

[перейти к заголовку](#moysklad-client)

###tools.getAttrValue(entity, metadataUuid)
Возвращает значение атрибута `attributeValue` с определенным `metadataUuid` из массива `entity.attribute`.

[перейти к заголовку](#moysklad-client)

###tools.getPrice(entity, priceTypeUuid)
Возвращает объект `price` с определенным `priceTypeUuid` из массива `entity.salePrices`. Если цена с указанным `priceTypeUuid` не найдена, то метод создаст и вернет пустой объект цены и **добавит** созданный объект в массив `entity.salePrices`.

> **ВНИМАНИЕ!** 
> Учитывая особенность работы метода его не следует использовать в качестве проверки наличия цены. Для этих целей можно применять `tools.getPriceValue`.

[перейти к заголовку](#moysklad-client)

###tools.getPriceValue(entity, priceTypeUuid)
Возвращает значение цены продажи с определенным `priceTypeUuid` из массива `entity.salePrices`. Значение возвращается в основных единицах валюты (напр. в рублях, а не в копейках, как оно сохранено изначально в объекте цены МойСклад).

[перейти к заголовку](#moysklad-client)

###tools.getProperty(entity, propertyName [, defaultValue])
Возвращает значение свойства `propertyName` сущности `entity`. Если свойство `propertyName` не определено, то метод вернет значение `defaultValue`.

Метод удобен для получения значений вложенных свойств без необходимости проверки родителей на `undefined`.

```js
var bankName = tools.getProperty(entity, 'requisite.bankAccount.bankName');

var companyName = tools.getProperty(entity, 'requisite.legalTitle', company.name);
```

[перейти к заголовку](#moysklad-client)

###tools.getPositions(entity)
Универсальный метод для получения массива с позициями документа.
Наименование поля с позициями может отличатся в зависимости от типа сущности МойСклад (к примеру, `customerOrderPosition` в заказе покупателя и `shipmentOut` в отгрузке).

###tools.instanceOf(entity, typeName)
Проверяет является сущность `entity` наследником `typeName` (согласно объектной модели МойСклад).

```js
var customerOrder = client.from('customerOrder').first();

tools.instanceOf(customerOrder, 'order'); // → true
tools.instanceOf('demand', 'infoEntity'); // → true
```
####Return
`Boolean` - `true` или `false`

[перейти к заголовку](#moysklad-client)


  [1]: /wmakeev/moysklad-client/wiki/client