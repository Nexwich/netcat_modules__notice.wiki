(notice 3.0)

## Описание ##
```
#!php

<? set_properties ( array $values ) ?>
```
Метод добавляет/изменяет псевдомеременные


## Список параметров ##
**values**  
Ассоциативный массив состоящий, где ключ имя переменной, а значение является значением этой переменной

## Примеры ##
**Пример #1 Пример использования метода set_properties()**

```
#!php

<?
$notice = notice::get_object();

$fields = array(
  '{message.Name}' => $name,
  '{message.Email}' => $email,
);
$notice->set_properties($fields);
?>
```