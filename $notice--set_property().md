(notice 3.0)

## Описание ##
```
#!php

<? set_property ( string $property, string $value ) ?>
```
Метод добавляет/изменяет псевдомеременные

## Список параметров ##
**property**  
Имя псевдопеременной   

**value**  
Значение псевдопеременной

## Примеры ##
**Пример #1 Пример использования метода set_property()**

```
#!php

<?
$notice = notice::get_object();

$notice->set_property('{message.Name}', $name);
?>
```