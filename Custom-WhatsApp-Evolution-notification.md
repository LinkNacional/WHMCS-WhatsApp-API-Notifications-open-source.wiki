This documentation is for the v3.0 of the module.

The process is similar for creating a new custom notification for the [WhatsApp Meta](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-open-source/wiki/How-to-create-a-notification-by-yourself).

This is the template:

```php
<?php

namespace Lkn\HookNotification\Notifications\WPEvolution;

use Lkn\HookNotification\Config\Hooks;
use Lkn\HookNotification\Config\ReportCategory;
use Lkn\HookNotification\Domains\Notifications\AbstractEvolutionNotification;
use Lkn\HookNotification\Domains\Platforms\Evolution\NotificationParam;
use Lkn\HookNotification\Domains\Platforms\Evolution\NotificationParamCollection;
use Lkn\HookNotification\Helpers\Lang;
use Lkn\HookNotification\Helpers\ParamParser;

final class HelloWorld extends AbstractEvolutionNotification
{
    public function __construct()
    {
        $notificationName = 'My Hello World Notification';

        parent::__construct(
            $notificationName,
            Hooks::INVOICE_CREATED,
            ReportCategory::INVOICE,
            new NotificationParamCollection(
                [
                    new NotificationParam(
                        'invoice_id',
                        Lang::text('invoice_id'),
                        fn () => $this->hookParams['invoiceid']
                    ),
                    new NotificationParam(
                        'invoice_balance',
                        Lang::text('invoice_balance'),
                        fn () => self::getInvoiceBalance($this->hookParams['invoiceid'])
                    ),
                    new NotificationParam(
                        'client_first_name',
                        Lang::text('client_first_name'),
                        fn () => ParamParser::getClientFirstNameByClientId($this->clientId)
                    ),
                    new NotificationParam(
                        'client_full_name',
                        Lang::text('client_full_name'),
                        fn () => ParamParser::getClientFullNameByClientId($this->clientId)
                    )
                ],
            ),
            fn (array $hookParams): int => $hookParams['invoiceid'],
            fn () => self::getClientIdByInvoiceId($this->reportCategoryId),
        );
    }
}
```

From this, you can create new methods and attributes for your custom notification class, then put it on the constructor call (`parent::__construct`).