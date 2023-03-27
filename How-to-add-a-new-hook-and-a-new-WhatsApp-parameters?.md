# Creating a InvoiceCreated hook for WhatsApp

**1.** First, you need to add "InvoiceCreated" to file of hooks: [hooks_labels.php](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/blob/dev/src/modules/addons/lknhooknotification/src/Custom/Config/hooks_labels.php).

Once done, you will be able to see "Fatura criada" for selection on "Associar message template" page:

![image](https://user-images.githubusercontent.com/84975603/228060461-7ec355ae-ff9c-4639-8816-c0351a371e5f.png)

**2.** Secondly, if your message template has any parameter {{1}} that the module does not support,
you can add it in [whatsapp_message_template_params_labels.php](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/blob/dev/src/modules/addons/lknhooknotification/src/Custom/Config/whatsapp_message_template_params_labels.php).

Currently, the module supports some parameters:

![image](https://user-images.githubusercontent.com/84975603/228061502-70745072-1e58-4a4c-a043-5d1c01e11529.png)

**3.** Then, you must copy the example file [OrderPaid.example.php](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/blob/dev/src/modules/addons/lknhooknotification/src/Custom/Platforms/WhatsApp/Hooks/OrderPaid.example.php) into the same folder it already is and rename it to "InvoiceCreated", that is the name of the hook we are creating. Also, you must rename the class to "InvoiceCreated".

In this step, you must copy the [OrderFactory.php](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/blob/dev/src/modules/addons/lknhooknotification/src/Custom/HooksData/Factories/OrderFactory.php) and rename to `InvoiceCreatedFactory.php`.

Also, copy [Order.php](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/blob/dev/src/modules/addons/lknhooknotification/src/Custom/HooksData/Order.php) and rename it to `Invoice.php`.

`InvoiceCreatedFactory.php` is responsible for taking $vars and parsing it to the appropriate types and making some specific things for your user case.

**4.** After that, open [hooks.php](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/blob/dev/src/modules/addons/lknhooknotification/src/Custom/hooks.php) and insert the following snippet.

```php
add_hook('InvoiceCreated', 1, function ($vars): void {
    $hookData = InvoiceCreatedFactory::fromHook($vars);

    Dispatcher::runHook('InvoiceCreated', $hookData);
});
```
