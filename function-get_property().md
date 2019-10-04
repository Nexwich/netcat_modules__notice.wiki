(notice 3.0)

## Описание ##
```
#!php

<? string get_property ( string $property ) ?>
```
Метод получает значение псевдопеременной `$property`

## Список параметров ##
**property**  
Название псевдопеременной  

## Возвращаемые значения ##

Возвращает значение псевдопеременной `property`

## Примеры ##
**Пример #1 Пример использования метода get_property()**

Для составления ответа в «действиях после добавления/изменения» необходимо отобразить сообщение c подменой

```
#!php

<?
$search = "{message.Name}"
$replace = $notice->get_property($search);
$message_after_add = "Спасибо {message.Name} что решили участвовать в нашем мероприятии";

$message_after_add = str_replace($search, $replace, $message_after_add);

echo $message_after_add;
?>
```