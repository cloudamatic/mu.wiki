# mu.yaml

Mu's configuration is stored in `mu.yaml`. An exhaustive list of options can be found [here](http://54.175.86.194/docs/MuYAML.html).

Simple [gem-based Mu installations](https://github.com/cloudamatic/mu/wiki/Install#the-simple-way-install-the-gem) will look for `~/.mu.yaml` in the home of the invoking user.

If you've installed a [dedicated Mu Master](https://github.com/cloudamatic/mu/wiki/Install#a-bigger-pawprint-install-a-dedicated-mu-master), the main systemwide Mu configuration will be in `/opt/mu/etc/mu.yaml`. Non-root users on dedicated Mu Masters can customize some variables in their own personal `~/.mu.yaml` files. 

This file can be edited directly, but it's generally recommended to operate on it using `mu-configure`.

# mu-configure 

[install-time example of required input]

[adding a set of cloud provider credentials]

[passing CLI options instead of using the menu]

# mu-user-manage