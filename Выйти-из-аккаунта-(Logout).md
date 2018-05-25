```php
require $_SERVER["DOCUMENT_ROOT"] . '/bitrix/modules/main/include/prolog_before.php';
CUser::Logout();

echo json_encode(['result' => true]);

```