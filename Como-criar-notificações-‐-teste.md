<details>
<summary> Explaining details of the notification structure </summary>
1.
```php
'HelloWorldInvoiceCreated'
```

Notification code, this is mandatory and each notification code must be unique. This code is used internally to identify the notification.

```php
NotificationReportCategory::INVOICE
```

Defines the category used to log the notification in the system reports. If you do not want to save a specific category or leave it blank, just replace the entire field with `null`.

These are the accepted report categories:

```php
case INVOICE = 'invoice';
case TICKET  = 'ticket';
case SERVICE = 'service';
case ORDER   = 'order';
case DOMAIN  = 'domain';
```

```php
Hooks::INVOICE_CREATED,
```

Defines the WHMCS event that will trigger the notification. In this example, the notification will be executed automatically when an invoice is created.

[for more hooks](https://developers.whmcs.com/hooks/hook-index/)

Hook names follow the pattern: uppercase + underscore (e.g.: INVOICE_CREATED)

```php
new NotificationParameterCollection([
    new NotificationParameter(
        'invoice_id',
        lkn_hn_lang('Invoice ID'),
        fn (): int => $this->whmcsHookParams['invoiceid']
    ),
])
```
### Details:

- **`NotificationParameterCollection`**: collection that groups one or more notification parameters.
- **`NotificationParameter`**: defines a dynamic field that can be used in the message template.

Each parameter has:
1. **Code**: used in the template.  
   Example: `'invoice_id'`
2. **Translation**: function used to display the friendly name in the panel.  
   Example: `lkn_hn_lang('Invoice ID')`
3. **Value**: function that returns the value.  
   Example: `fn (): int => $this->whmcsHookParams['invoiceid']`

The available values come from the used hook. See:  
[https://developers.whmcs.com/hooks-reference/](https://developers.whmcs.com/hooks-reference/)

```php
$this->whmcsHookParams['invoiceid']
```
Returns a value related to the used hook. To know which parameter to pass, first determine which hook is used in the notification and check the list of accepted parameters.
[To see which parameters are accepted by each hook](https://developers.whmcs.com/hooks-reference/)

```php
    fn() => getClientIdByInvoiceId($this->whmcsHookParams['invoiceid'])
```
The final required step is to return the client ID in the notification. This can be done directly using `$this->whmcsHookParams['clientid']` *IF* the hook supports it. In this example, it is necessary to use the `getClientIdByInvoiceId()` function. There are other helper functions in the `AbstractNotification` class that you can check by cloning the repository. If no function returns the value, you will need to use `Capsule::table()` to retrieve the client directly from the database.

```php
fn() => $this->whmcsHookParams['invoiceid']
```
This part is responsible for the `categoryId` in the notification report. By default, it receives `null`.

There is still one more parameter that can be passed when creating a notification: the description. It is not required, but if you wish to add a description to your notification, just add a string after the `categoryID` containing the notification description.
</details>