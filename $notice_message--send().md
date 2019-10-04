(notice 3.0)

## Описание ##
```
#!php

<? send ( array $arguments[, notice $notice] ) ?>
```
Метод отправляет уведомления

## Список параметров ##
**arguments**  
id сущностей для получения переменных  
*catalogue_id, subdivision_id, catalogue_id, class_id, sub_class_id, message_id, user_id*

**notice**  
класс notice

## Примеры ##
**Пример #1 Пример использования метода send()**

```
#!php

<?
$notice_message = new notice_message();
$notice_message->load(1);

$arguments = array(
  'catalogue_id' => $catalogue,
  'subdivision_id' => $sub,
  'class_id' => $classID,
  'sub_class_id' => $cc,
  'message_id' => $message,
  'user_id' => $AUTH_USER_ID
);
$notice_message->send($arguments);
?>
```