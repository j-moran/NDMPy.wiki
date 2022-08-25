## Base Creation
Inside your device template config file you will be setting up the various device defaults for each of the types of devices that you plan to use. This can be changed in the future as you add new device types into your environment or changes need to be made to a specific type.

An example device template looks like the following:
```
define host {
  name base_host
  check_command check_ping!200.0,20%!600.0,60%
  max_check_attempts 5
  check_interval 5
  retry_interval 1
  check_period 24x7
  contact_groups admins
  notification_interval 60
  notification_period 24x7
  notifications_enabled 1
  flap_detection_enabled 0
  register 0
}
```
There are a number of things for us to look at here:
- The name that we give the template will then be used for any other templates based off this one.
- The check command is the basic command we want to use in association with the host. In this case the ping command is used to verify the device is on the network.
- This template will attempt to ping the host 5 times before moving into a Failed state and will check on the device every 5 minutes in a Good state.
- This check runs 24/7 and will notify admins of any issues once per hour. This can be adjusted according to your policies.
- We make sure that we have notifications enabled.
- At the bottom we have to make sure that register is set to 0 so that Nagios does not think that this is a live machine and throws an error because of it.

Additional settings and options can be added as you see fit. They are outlined inside the Nagios Core documentation ([Object Definitions](https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/objectdefinitions.html)).

### Required Fields
There are a few items that are required for a host to be valid. They are:
- Host Name (host_name)
- IP Address or FQDN (address)
- Max attempts to run check command (max_check_attempts)
- Time period in which to check (check_period)
- Time period in which to notify (notification_period)

### Host Groups
It is also recommended to create groups for your hosts to be apart of. In Nagios these are simply called hostgroups. These allow for sorting inside the application and can make your life easier later when it comes to reporting. They are not required, but if you are going to use them then you will need to create a file and add that to your `nagios.cfg` file.

An example file could be called `hostgroups.cfg` and would probably be best located in:

`/usr/local/nagios/etc/objects/hostgroups.cfg`

An easy command for adding this to your `nagios.cfg` file is:

`echo cfg_file=/usr/local/nagios/etc/objects/hostgroups.cfg >> /usr/local/nagios/etc/nagios.cfg`

## Nested Templates

When creating a new host type we can also nest templates. So, if we needed to add additional settings to a different type of device we can do so by creating a new device template that looks like this:
```
define host {
  use base_host
  name base_windows_server
  host_groups windows-servers
}
```
- The first line `use base_host` will use all the settings of the base_host template
- We then assign a new name to the new template
- We also add new devices that use this template to the windows-servers groups

## Device Configuration

Once we have a template set up we can create a device configuration. This can easily be done using the NDMPy utility, but I will also include it here in case anything needs to be done manually.

A possible device configuration may look like:
```
define host {
host_name DC
address DC.yourdomain.local
use base_windows_server
register 1
}
```
- Here we assign it a name and then the address where Nagios can locate it. This can either be the direct IP address, or, assuming DNS settings are set up properly in your environment, this can be the FQDN of your device.
- We then tell the device config which template to use. In this case we are using our `base_windows_server` template.
- We then use the register setting to let Nagios know that the device is ready to be monitored.