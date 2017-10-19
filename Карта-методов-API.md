# Легенда для поля "параметры"
| Обозначение                | Расшифровка                                  |
|----------------------------|----------------------------------------------|
| **Полужирное начертание**  | Обязательный параметр                        |
| *Курсивное начертание*     | Обязательный в определенных случаях параметр |
| =                          | Значение по умолчанию                        |

# Лики
| Uri                                     | Метод | Параметры                                              | Описание                                                        |
|-----------------------------------------|-------|--------------------------------------------------------|-----------------------------------------------------------------|
| api.trickster.im/faces                  | GET   | **access_token**                                       | Возвращает все лики пользователя                                |
| api.trickster.im/faces/{id}             | GET   | **access_token**                                       | Возвращает лик с переданным `id`                                |
| api.trickster.im/faces/                 | POST  | **access_token**, **name**, description, avatar, color | Создает лик                                                     |
| api.trickster.im/faces/{id}/{parameter} | PATCH | **access_token**, **value**                            | Устанавливает `parameter` лика с переданным `id` равным `value` |

# Доски
| URI                                      | Метод | Параметры                                                                | Описание                                                         |
|------------------------------------------|-------|--------------------------------------------------------------------------|------------------------------------------------------------------|
| api.trickster.im/boards                  | GET   | **access_token**, **type**, count = 100, offset = 0, filter = popularity | Возвращает доски определенного `type`                            |
| api.trickster.im/boards/{id}             | GET   | **access_token**                                                         | Возвращает доску с переданным `id`                               |
| api.trickster.im/boards/{id}/threads     | GET   | **access_token**, count = 100, offset = 0, filter = popularity           | Возвращает темы доски с переданным `id`                          |
| api.trickster.im/boards/                 | POST  | **access_token**, **name**, description, avatar                          | Создает доску                                                    |
| api.trickster.im/boards/{id}/{parameter} | PATCH | **access_token**, **value**                                              | Устанавливает `parameter` доски с переданным `id` равным `value` |

# Темы
| URI                                    | Метод | Параметры                                                | Описание                                   |
|----------------------------------------|-------|----------------------------------------------------------|--------------------------------------------|
| api.trickster.im/threads               | GET   | **access_token**, filter = popularity                    | Возвращает отфильтрованные темы            |
| api.trickster.im/threads/{id}          | GET   | **access_token**                                         | Возвращает тему с переданным`id`           |
| api.trickster.im/threads/{id}/messages | GET   | **access_token**, count = 100, offset = 0, filter = time | Возвращает сообщения темы с переданным`id` |
| api.trickster.im/threads/              | POST  | **access_token**, text = "", image                       | Создает тему                               |

Добавить:
- [ ] Оставшиеся методы в "темы"
- [ ] Параметр "шаг" во все методы, где есть параметр `count`
- [ ] Методы для сообщений