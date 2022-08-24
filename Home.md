## Getting Started
*This is assuming that you have already installed Nagios Core and have not yet configured it (https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/quickstart.html)*

### Installing Dependencies on Your Local System
1. Install Python 3.10+ from python.org (https://www.python.org/downloads/)
2. Install Paramiko via Pip
    - `pip install paramiko`
3. Download the latest release of NDMPy from [here](https://github.com/j-moran/NDMPy/releases)

### Configuring Your Setup for Management
1. Start [here](https://github.com/j-moran/NDMPy/wiki/Nagios-Core-Templates-Setup) to get your configuration files set up
2. Set up your [Host Templates](https://github.com/j-moran/NDMPy/wiki/Creating-Host-Templates) on your Nagios Core instance
3. Set up your [Service Templates](https://github.com/j-moran/NDMPy/wiki/Creating-Service-Templates) on your Nagios Core instance
4. [Configure NDMPy](https://github.com/j-moran/NDMPy/wiki/Configure-NDMPy) on your local system