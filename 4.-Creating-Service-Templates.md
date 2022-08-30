Service templates are what are going to be referenced inside of your device configurations and will be part of how you later configure NDMPy.

## Service Groups
Service groups will allow you to group different services based on whatever organizational structure you would like. For the purposes of using NDMPy though we will need to set up some groups in a particular way. Some examples have been laid out below:

### Standard Service Groups
It is important when creating your service groups that you follow the following pattern (special service groups excluded - see below):

`[OS]_[platform]_services`

As an example, if you want to offer some services just to Windows servers we would want to make sure that we have a group labeled:

`windows_server_services`

### Special Service Groups

For something that we would want to be available to every device that we craft a configuration for we would want to make sure we label services with the service group:

`general_services`

For services that are going to be available on a per OS basis we would label in the following manner:

`[OS]_services`

EXAMPLE:

`windows_services`

or

`linux_services`

## Services
Services can be set up in a similar manner to your host templates. You have the option of creating a single base template for most of your services in the following format:

```
define service {
  name agent_version
  service_description NCPA Agent Version
  check_command check_ncpa! -P 5693 -M system/agent_version
  max_check_attempts 5
  check_interval 5
  retry_interval 1
  check_period 24x7
  notification_interval 60
  notification_period 24x7
  contact_groups admins
  register 0
}
```

One thing to know is that this template does not include all the needed elements to create a valid service. There will still be some things that need to be added to make this usable in a configuration. Services require that you have the following items at a bare minimum:
- A host name (host_name)
- A description (service_description)
- A check command (check_command)
- Max check attempts (max_check_attempts)
- A time period in which to check the service (check_period)
- How often to notify (notification_period)

As long as theses items are included in your base template, in subsequent templates, or in your final configuration Nagios will not complain.

### Example Service Template File
```
define service {
  name base_service
  max_check_attempts 5
  check_interval 5
  retry_interval 1
  check_period 24x7
  notification_interval 60
  notification_period 24x7
  contact_groups admins
  register 0
}

define service {
  name check_agent_version
  service_description Check NCPA Agent Version
  check_command check_ncpa! -P 5693 -M system/agent_version
  use base_service
  register 0
}
```

In this example we have defined a base service that we can expand on. We have then created a single new service that takes that base and adds some more required information to it.

Then, in our device configuration we would have an entry like the following:
```
define service {
  host_name example-host
  use check_agent_version
  register 1
}
```

This now reaches out to our check_agent_version service and registers it on that host. Thus fulfilling all requirements for a functioning service. If you open a configuration file that comes out of NDMPy you will see entries like this for any services you add to a configuration.