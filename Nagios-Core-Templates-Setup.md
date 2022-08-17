## Configuring the template files
Your templates can be placed anywhere as long as they are declared in the nagios.cfg file. I would recommend setting up your own services file and a separate file for your base machine templates. An example location could be:

`/usr/local/nagios/etc/`

You can then name these whatever you want. You will just want to make sure you are pointing to these files inside your Nagios config so that Nagios knows to use them.

Inside nagios.cfg you would have lines like:
```
cfg_file=/usr/local/nagios/etc/custom_services.cfg
cfg_file=/usr/local/nagios/etc/device_defaults.cfg
```

These make sure that Nagios knows where to look for the files.