\# Словарь данных базы `pm11\_v01` (Вариант 01 — Магазин спортивной обуви)



Все таблицы используют движок `InnoDB`, кодировку `utf8mb4` и сопоставление `utf8mb4\_bin`.



\## Предметные таблицы (3НФ)

\- \*\*`category`\*\* (`category\_id` PK, `name` UNIQUE) — укрупнённые категории товаров (Обувь, Одежда).

\- \*\*`subcategory`\*\* (`subcategory\_id` PK, `category\_id` FK -> `category`, `name`, UNIQUE `(category\_id, name)`) — подкатегории товаров.

\- \*\*`manufacturer`\*\* (`manufacturer\_id` PK, `name` UNIQUE) — справочник производителей.

\- \*\*`size`\*\* (`size\_id` PK, `label` UNIQUE) — справочник размерных маркировок (`38`, `39`).

\- \*\*`product`\*\* (`product\_id` PK, `subcategory\_id` FK, `manufacturer\_id` FK, `name`, `image\_path`, `description`, `composition`, `price` `DECIMAL(12,2) CHECK(price>0)`, UNIQUE `(name, manufacturer\_id)`) — карточки моделей и актуальный прайс.

\- \*\*`stock\_item`\*\* (`item\_id` PK, `product\_id` FK, `size\_id` FK, `available` `INT CHECK(available>=0)`, UNIQUE `(product\_id, size\_id)`) — складские остатки по сочетанию модели и размера.

\- \*\*`app\_role`\*\* (`role\_id` PK, `name` UNIQUE) — справочник ролей пользователей.

\- \*\*`customer`\*\* (`customer\_id` PK, `login` UNIQUE, `last\_name`, `first\_name`, `patronymic`, `role\_id` FK -> `app\_role`) — зарегистрированные клиенты.

\- \*\*`sales\_order`\*\* (`order\_id` PK, `customer\_id` FK -> `customer`, `ordered\_at`) — заголовки оформленных заказов.

\- \*\*`order\_line`\*\* (`order\_id` PK/FK -> `sales\_order` `ON DELETE CASCADE`, `item\_id` PK/FK -> `stock\_item` `ON DELETE RESTRICT`, `quantity` `INT CHECK(quantity>0)`, `unit\_price` `DECIMAL(12,2) CHECK(unit\_price>0)`) — позиции заказов с фиксацией исторической цены.



\## Буферные таблицы и аудит загрузки

\- \*\*`stg\_products`, `stg\_sizes`, `stg\_stock`, `stg\_users`, `stg\_orders`\*\* — временные таблицы для приёма необработанных CSV-строк с фиксацией `source\_file` и `source\_row`.

\- \*\*`import\_issue`\*\* — журнал диагностических проверок процедуры `import\_checked()` (`source\_file`, `source\_row`, `issue\_code`, `reason`, `disposition`).



