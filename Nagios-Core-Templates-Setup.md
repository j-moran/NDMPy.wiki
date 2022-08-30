Templates are used as a way to save yourself time and energy when setting up new devices inside Nagios. NDMPy makes use of these templates in order to further simplify the creating and managing of device configurations on your system.

## Setting Up Nagios User
- Create Nagios Management user
- Add user to Nagios Group
- Add user to sudoers file for minor commands
- Create SSH keys for user (For later update of NDMPy)

## Configuring the template files
Your templates can be placed anywhere as long as they are declared in the nagios.cfg file. I would recommend setting up your own services file and a separate file for your base machine templates. An example location for these files could be:

`/usr/local/nagios/etc/`

You can then name these whatever you want. You will just want to make sure you are pointing to these files inside your Nagios config so that Nagios knows to use them.

We can use the following commands to create the two of the new files that you will need:

`cd /usr/local/nagios/etc`

`touch host_templates.cfg service_templates.cfg`

Next you will need to create the file that will house the services you create based off your templates.

`cd objects`

`touch services.cfg`


Inside nagios.cfg you would have lines like:
```
cfg_file=/usr/local/nagios/etc/service_templates.cfg
cfg_file=/usr/local/nagios/etc/host_templates.cfg
cfg_file=/usr/local/nagios/etc/objects/services.cfg
```

These make sure that Nagios knows where to look for the files.

You can copy your filepaths into this file using the following commands. Just substitute your filenames for the ones in the example:

EXAMPLE:
```
echo '# Custom config files' >> /usr/local/nagios/etc/nagios.cfg
echo cfg_file=/usr/local/nagios/etc/host_templates.cfg >> /usr/local/nagios/etc/nagios.cfg
echo cfg_file=/usr/local/nagios/etc/service_templates.cfg >> /usr/local/nagios/etc/nagios.cfg
echo cfg_file=/usr/local/nagios/etc/objects/services.cfg >> /usr/local/nagios/etc/nagios.cfg
```

## Setup Continued...
From here we need to continue setting up our host and service templates for use later.

[Host Template Setup]()

[Service Template Setup]()