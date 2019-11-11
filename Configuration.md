# mu.yaml

Mu's configuration is stored in `mu.yaml`. An exhaustive list of options can be found [here](http://54.175.86.194/docs/MuYAML.html).

Simple [gem-based Mu installations](https://github.com/cloudamatic/mu/wiki/Install#the-simple-way-install-the-gem) will look for `~/.mu.yaml` in the home of the invoking user.

If you've installed a [dedicated Mu Master](https://github.com/cloudamatic/mu/wiki/Install#a-bigger-pawprint-install-a-dedicated-mu-master), the main systemwide Mu configuration will be in `/opt/mu/etc/mu.yaml`. Non-root users on dedicated Mu Masters can customize some variables in their own personal `~/.mu.yaml` files. 

This file can be edited directly, but it's typically operated on by using `mu-configure`.

# mu-configure 

[install-time example of required input]

[adding a set of cloud provider credentials]

[passing CLI options instead of using the menu]

# Adding a Microsoft Azure account

The Azure subsection of the `mu-configure` menu:

```
1) Directory ID
2) Client ID
3) Client Secret
4) Default Subscription
5) Credentials File
6) Default Region - eastus (DEFAULT)
7) Is Default Account - false (DEFAULT)
9) Name - REQUIRED
```

We'll need a `Directory ID`, `Client ID`, `Client Secret`, and `Subscription` for credentials with sufficient privileges to create and destroy resources will be required. These can be entered directly, or saved in a JSON file with the values in a hash (keys `directory_id`, `client_id`, `client_secret`, `subscription`).

Azure credentials can be retrieved from the Azure web portal.

* `subscription` - A GUID string (ex. `8ba83ef5-96f3-8bc1-c16f-55b8950c4f8e`). Can be retrieved from the [Subscriptions](https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade) page.
* `directory_id` - A GUID string. Can be retrieved from the [Azure Active Directory Properties](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/Properties) page.

We suggest creating a [Managed Identity](https://portal.azure.com/#blade/HubsExtension/BrowseResourceBlade/resourceType/Microsoft.ManagedIdentity%2FuserAssignedIdentities) for Mu's application credentials. When creating, be sure to retrieve and save the `client_secret`, which can only be accessed once. Then, return to the [Subscriptions](https://portal.azure.com/#blade/Microsoft_Azure_Billing/SubscriptionsBlade) page and select your subscription to reach its dashboard. From there, `Access control (IAM)`, and choose `Add a role assignment` to grant Mu subscription-wide administrator privileges so that it can create and delete resources, modify users, etc.

# mu-user-manage