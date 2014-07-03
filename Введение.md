#Введение

**moysklad-client** - JavaScript библиотека для взаимодействия с API сервиса МойСклад.

> Для интеграции с сервисом МойСклад существует официальный API:
> 
>  - [REST-сервис синхронизации данных][1]
>  - [Фильтрация данных в REST-сервисе][2]
>  - [Выгрузка остатков][3]
>  - [Взаиморасчеты][4]
>  - [XSD схема данных сервиса][5]
>  - [Поддержка API][6]

**moysklad-client** разработан с целью обеспечить максимально удобный интерфейс взаимодействия с МойСклад.

***Особенности:***

 - Взаимодействие с МойСклад на любой платформе и среде где может выполнятся JavaScript код.
 - Поддержка синхронного (браузер, [Google Script][7]) и асинхронного ([node.js][8]) режима разработки.
 - Поддержка всех возможностей официального API МойСклад.
 - Реализуется полная объектная модель сервиса на основе официальной [схемы данных][9].
 - Описание объектной модели отделено от программного кода библиотеки, что сокращает расходы на поддержку при обновлениях МойСклад.

> **ВНИМАНИЕ:** Библиотека находится в активной стадии разработки. Часть функционала может работать не в полной мере. 



  [1]: http://wiki.moysklad.ru/wiki/REST-%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81_%D1%81%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B8_%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85
  [2]: http://wiki.moysklad.ru/wiki/%D0%A4%D0%B8%D0%BB%D1%8C%D1%82%D1%80%D0%B0%D1%86%D0%B8%D1%8F_%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85_%D0%B2_REST-%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%B5
  [3]: http://wiki.moysklad.ru/wiki/%D0%92%D1%8B%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B0_%D0%BE%D1%81%D1%82%D0%B0%D1%82%D0%BA%D0%BE%D0%B2
  [4]: http://wiki.moysklad.ru/wiki/API_%D0%92%D0%B7%D0%B0%D0%B8%D0%BC%D0%BE%D1%80%D0%B0%D1%81%D1%87%D0%B5%D1%82%D1%8B
  [5]: https://online.moysklad.ru/exchange/schema/MOYsklad.xsd
  [6]: https://moysklad.zendesk.com/forums/20732298-API-%D0%B8-%D0%BE%D0%B1%D0%BC%D0%B5%D0%BD-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%BC%D0%B8
  [7]: https://developers.google.com/apps-script/
  [8]: http://nodejs.org/
  [9]: https://online.moysklad.ru/exchange/schema/MOYsklad.xsd
  [10]: https://online.moysklad.ru/exchange/schema/MOYsklad.xsd