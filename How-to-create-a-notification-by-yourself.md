# Creating customized a InvoiceCreated hook for WhatsApp

**1.** First, you need to add `InvoiceCreated` to the file of hooks: [hooks_labels.php](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/blob/dev/src/modules/addons/lknhooknotification/src/Custom/Config/hooks_labels.php).

Once done, you will be able to see "Fatura criada" for selection on "Associar message template" page:

![image](https://user-images.githubusercontent.com/84975603/228060461-7ec355ae-ff9c-4639-8816-c0351a371e5f.png)

**2.** Secondly, if your message template has any parameter {{1}} that the module does not support,
you can add it in [whatsapp_message_template_params_labels.php](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/blob/dev/src/modules/addons/lknhooknotification/src/Custom/Config/whatsapp_message_template_params_labels.php).

Currently, the module supports some parameters:

![image](https://user-images.githubusercontent.com/84975603/228063771-27ae921a-c3b5-41d8-b674-da79735b146f.png)

**3.** Then, you must copy the example file [OrderPaid.example.php](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/blob/dev/src/modules/addons/lknhooknotification/src/Custom/Platforms/WhatsApp/Hooks/OrderPaid.example.php) into the same folder it already is and rename it to `InvoiceCreated`, that is the name of the hook we are creating. Also, you must rename the class to `InvoiceCreated`.

In this step, you must copy the [OrderFactory.php](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/blob/dev/src/modules/addons/lknhooknotification/src/Custom/HooksData/Factories/OrderFactory.php) and rename to `InvoiceCreatedFactory.php`.

Also, copy [Order.php](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/blob/dev/src/modules/addons/lknhooknotification/src/Custom/HooksData/Order.php) and rename it to `Invoice.php`.

`InvoiceCreatedFactory.php` is responsible for taking $vars and parsing it to the appropriate types and making some specific things for your user case.

`Invoice.php` is responsible for holding the data that the Factory creates.

**4.** After that, open [hooks.php](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/blob/dev/src/modules/addons/lknhooknotification/src/Custom/hooks.php) and insert the following snippet.

```php
add_hook('InvoiceCreated', 1, function ($vars): void {
    $hookData = InvoiceCreatedFactory::fromHook($vars);

    Dispatcher::runHook('InvoiceCreated', $hookData);
});
```

In this snippet, InvoiceCreatedFactory is taking $vars and making any necessary treatment to the data. Then $hookData is being passed to the Dispatcher.
The Dispatcher will find `InvoiceCreated.php` and pass $hookData as parameter.

Now, you must open `InvoiceCreated.php` and make your implementation, reading the docs written on it.

Once you implementation is ready, you must update the Composer class map.

For this, you must open the root folder of the module and run `php composer.phar dump-autoload` and upload `vendor` folder to the folder of the module in your WHMCS.

After that, you must access the page "Associar message template" clicking on the WhatsApp menu. And associate the hook you created to the message template as follows:

![image](https://user-images.githubusercontent.com/84975603/228065498-657edc08-b5eb-43d6-a878-7e38c74e831c.png)

After this process, the module will automatically execute `InvoiceCreated.php` every time an invoice is created.