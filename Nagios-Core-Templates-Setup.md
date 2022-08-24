Templates are used as a way to save yourself time and energy when setting up new devices inside Nagios. NDMPy makes use of these templates in order to further simplify the creating and managing of device configurations on your system.

## Configuring the template files
Your templates can be placed anywhere as long as they are declared in the nagios.cfg file. I would recommend setting up your own services file and a separate file for your base machine templates. An example location for these files could be:

`/usr/local/nagios/etc/`

You can then name these whatever you want. You will just want to make sure you are pointing to these files inside your Nagios config so that Nagios knows to use them.

We can use the following commands to create the two new files that you will need:

`cd /usr/local/nagios/etc`

`touch host_templates.cfg service_templates.cfg`

Inside nagios.cfg you would have lines like:
```
cfg_file=/usr/local/nagios/etc/service_templates.cfg
cfg_file=/usr/local/nagios/etc/host_templates.cfg
```

These make sure that Nagios knows where to look for the files.

## Setup Continued...
[Setting Up Host Templates](https://github.com/j-moran/NDMPy/wiki/Creating-Host-Templates)