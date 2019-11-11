# mu.yaml

Mu's configuration is stored in `mu.yaml`. An exhaustive list of options can be found [here](http://54.175.86.194/docs/MuYAML.html).

Simple [gem-based Mu installations](https://github.com/cloudamatic/mu/wiki/Install#the-simple-way-install-the-gem) will look for `~/.mu.yaml` in the home of the invoking user.

If you've installed a [dedicated Mu Master](https://github.com/cloudamatic/mu/wiki/Install#a-bigger-pawprint-install-a-dedicated-mu-master), the main systemwide Mu configuration will be in `/opt/mu/etc/mu.yaml`. Non-root users on dedicated Mu Masters can customize some variables in their own personal `~/.mu.yaml` files. 

This file can be edited directly, but it's typically operated on by using `mu-configure`.

# mu-configure 

[install-time example of required input]

[adding a set of cloud provider credentials]

[passing CLI options instead of using the menu]


# Google Cloud Project accounts:

The Google subsection of the `mu-configure` menu:

```
1) Default Project - REQUIRED
2) Credentials Vault:Item
3) Credentials File
4) Base64-Encoded Credentials
5) Default Region - us-east4 (DEFAULT)
6) Log and Secret Bucket Name - REQUIRED
7) GSuite Masquerade User
8) GSuite Customer ID
9) Is Default Account - false (DEFAULT)
11) Name - REQUIRED
```

The Google Cloud layer uses the credentials of a GCP Service Account. Navigate to the [Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts) page of the GCP console in your project, and choose `Create Service Account`. Under most circumstances, you will want to grant `Project => Owner` permissions to this service account. Be sure to select `Create Key` (JSON), which should generate and automatically download a JSON file with service credentials.

These credentials can be inserted into Mu in any of several ways:

* If in a Chef environment (such as a full Mu Master install), create a vault from the JSON credentials file, e.g. `knife vault create secrets google -J my-google-service-account.json`. Then set the `Credentials Vault:Item` option.
* Place the JSON credentials file in a file and set the path to that file with the `Credentials File` option.
* Base64 encode the contents of the JSON credentials file, perhaps with the `base64` utility, then select the `Base64-Encoded Credentials` option and paste the resulting string.


### GSuite and Cloud Identity

If you are in a GSuite or Cloud Identity environment, with multiple projects, choose or create a project intended for long-term administrative use when creating your service account. You can later grant access to multiple projects one of several ways:

* Grant domain-wide access to Mu by selecting your whole organization from the drop-down menu at the top of the page. Go to the `IAM` pane and add the service account user from your administrative project to the domain. You may also wish to add `Resource Manager => Organization Administrator`, if Mu will be expected to have full dominion over all organization resources.
* Navigate to a folder which contains projects which Mu will be permitted to manage. Go to the `IAM` pane and add the service account user from your administrative project to this folder (and thus all child folders/projects), with the `Project => Owner` role. You may also wish to add `Resource Manager => Folder Admin`, if Mu will be creating and deleting folders.
* Navigate to each individual project which Mu will be permitted to manage. Go to the `IAM` pane and add the service account user from your administrative project to this project, with the `Owner` role.

Mu can also manage GSuite-level GCP resources, such as users and groups. This requires a special [delegation of directory-level privileges](https://developers.google.com/identity/protocols/OAuth2ServiceAccount#delegatingauthority) to Mu's GCP service account. Certain folder and project management API calls also require this delegation.

1. On the `Service Accounts` management tab, click on your service account to view its details. In the `Unique ID` field, there should be a long numeric string. Save this string.
2. As a GSuite domain administrative user, log into [admin.google.com]. Choose `Security`, the `Single Sign On`, and look for the `Entity ID` field. The value after `idpid= in the URL there should be the `Customer ID`. Save this string.
3. 


# Microsoft Azure accounts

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