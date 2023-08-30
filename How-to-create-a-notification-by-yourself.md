The repository utilizes a Dev Container in VSCode, which ensures the correct PHP version and provides helpful extensions to streamline the development process.

[Module API Reference](https://linknacional.github.io/whmcs-whatsapp-api-notifications-open-source/indices/files.html/)

## Setup development environment

***

1. Start by cloning this repository onto your local machine.

2. Before proceeding, ensure that Docker is installed on your system. If you don't have Docker installed, you can download it from [here](https://www.docker.com/products/docker-desktop/).

   If you are using Windows, it is recommended to install WSL for Docker Desktop. Detailed instructions for installation can be found [here](https://learn.microsoft.com/en-us/windows/wsl/install).

3. The repository employs an FTP extension that automatically uploads files to WHMCS upon saving. You will find a file named `.vscode/sftp.example.json` within the repository. Rename this file to `sftp.json` and configure it accordingly.

   For more information on using this extension, refer to the documentation available [here](https://marketplace.visualstudio.com/items?itemName=Natizyskunk.sftp#usage).

4. Next, install the necessary Dev Container extensions in your VSCode. You can find these extensions in the Visual Studio Code Marketplace [here](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).

5. Open the command palette in VSCode by pressing CTRL + Shift + P. Type "Reopen in Container" and select it from the options that appear, then press Enter.

***

By following these steps, you will have successfully set up the development environment.

## Create the notification

To familiarize yourself with the process of creating a notification, you can open one of the existing notification folders in the repository and explore its structure and components.

Furthermore, the repository includes the `stubs.php` file, which not only provides information about the available classes and methods of the module but also enables VSCode to display method and class previews as you type.

Additionally, you can access the documentation of the available classes and methods [here](addgithubpages).

If you intend to contribute your own notification to this repository, you can make and push your commits to the `dev` branch and then initiate a pull request from the `dev` branch to the `main` branch.

### Tutorial

We will be using a notification that runs when a order is created in WHMCS:

```php
<?php
/**
 * Name: Pedido criado
 * Code: OrderCreated
 * Platform: WhatsApp
 * Version: 1.0.0
 * Author: Link Nacional
 */

namespace Lkn\HookNotification\Notifications\WhatsApp\OrderCreated;

use Lkn\HookNotification\Config\Hooks;
use Lkn\HookNotification\Domains\Platforms\WhatsApp\AbstractWhatsAppNotifcation;

final class OrderCreatedNotification extends AbstractWhatsAppNotifcation
{
    public string $notificationCode = 'OrderCreated';
    public Hooks $hook = Hooks::AFTER_SHOPPING_CART_CHECKOUT;

    public function run(): void
    {
        $this->setClientId($this->getClientIdByInvoiceId($this->hookParams['InvoiceID']));

        $response = $this->sendMessage();

        $this->report($response, 'order', $this->hookParams['OrderID']);

        if (isset($response['messages'][0]['id'])) {
            $this->events->sendMsgToChatwootAsPrivateNote(
                $this->clientId,
                "Notificação: pedido criado #{$this->hookParams['OrderID']}"
            );
        }
    }

    public function defineParameters(): void
    {
        $this->parameters = [
            'order_id' => [
                'label' => 'ID do pedido',
                'parser' => fn () => $this->hookParams['OrderID'],
            ],
            'order_items_descrip' => [
                'label' => 'Items do pedido',
                'parser' => fn () => self::getOrderItemsDescripByOrderId(
                    $this->hookParams['OrderID']
                )
            ],
            'client_first_name' => [
                'label' => 'Primeiro nome do cliente',
                'parser' => fn () => $this->getClientFirstNameByClientId($this->clientId),
            ],
            'client_full_name' => [
                'label' => 'Nome completo do cliente',
                'parser' => fn () => $this->getClientFullNameByClientId($this->clientId),
            ]
        ];
    }
}
```

1. Note that the notification must have docblock on the top of the file:

![image](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/assets/84975603/2c946d9f-83ef-4b30-9b6c-3595749b68e6)

* Name is the friendly name used for displaying the notification in module settings.
* Code is the unique identifier of the notification.
* Platform must be WhatsApp or Chatwoot
* The others two items are optional.

2. Then, note that the notifications extends from `AbstractWhatsAppNotifcation` and must set these two properties `$notificationCode` and `$hook` as defined in step 1:

![image](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/assets/84975603/716c5151-3d82-4de9-a8dc-b7781e5ad965)

3. After that, you should set the parameters that the notification will support using the `defineParameters` method.

Ensure your notification follows the structure below of the parameters array.

`AbstractWhatsAppNotifcation` uses the `NotificationParamParseTrait` for getting the parameters values later.

![image](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/assets/84975603/6e63e3c1-e404-4cec-b375-46eadbcf6b03)

The labels will appear when setting up the notification:

![image](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/assets/84975603/03b5e16a-b39b-4e43-9d21-8d0bd76a079f)

4. Then, the notification has the `run` method that is automatically called when, in this case, a order is created.

![image](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/assets/84975603/a1ff07f8-ead5-46e3-ae08-a490154fce6d)

The `sendMessage` method above is the default, but you can implement your own method if you need to do any customization not priveded by the module by taking as example `sendMessage` implementation:

![image](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/assets/84975603/ccd8e4d1-d2fa-48c8-aadc-e8f756808e8e)

5. Finally, each notification has a `hooks.php` file in its folder as follow:

You should use the Messenger class in order to the notification work properly when active.

![image](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/assets/84975603/a05934dd-1cfa-4e10-b47d-f48c050800c0)

6. Now, to activate the notification, go to the module settings page and access the page below to setup the notification with a message template from WhatsApp.

![image](https://github.com/LinkNacional/whmcs-whatsapp-api-notifications-custom/assets/84975603/1efe3265-77c9-4752-a590-50a7c59f6b4d)


To test the notification, you must perform the action that activates the hook of the notification.