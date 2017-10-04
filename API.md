Все запросы передаются по адресу `https://api.trickster.im`, например запрос `https://api.trickster.im/faces?access_token=someaccesstoken` выдаст список ликов для пользователя, `access_token` которого — `someaccesstoken`.

В списке принимаемых параметров жирным выделены обязательные параметры.

# Faces
## `/faces`
Тип запроса — `GET`.
### Возвращает
Список ликов пользователя, `access_token` которого передан.
### Принимает
- **`access_token`**

## `/faces/name`
Тип запроса — `GET`.
### Возвращает
Информацию о лике, именем которого является `name`.
### Принимает
- **`access_token`**

## `/faces/name`
Тип запроса — `POST`.
Создает лик с заданным `name`, `description` и `avatar`.
### Возвращает
HTTP статус `200` или код ошибки.
### Принимает
- **`access_token`**
- `description`
- `avatar`

## `/faces/name`
Тип запроса — `DELETE`.
Удаляет лик с заданным `name`.
### Возвращает
HTTP статус `200` или код ошибки.
### Принимает
- **`access_token`**