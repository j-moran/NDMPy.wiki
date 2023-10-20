## Getting Started
*This is assuming that you have already installed Nagios Core and have not yet configured it (https://assets.nagios.com/downloads/nagioscore/docs/nagioscore/4/en/quickstart.html)*

### Installing Dependencies on Your Local System
1. Install Python 3.10+ from python.org (https://www.python.org/downloads/)
2. Install Paramiko via Pip
    - `pip install paramiko`
3. Download the latest release of NDMPy from [here](https://github.com/j-moran/NDMPy/releases)
4. Extract NDMPy to whichever location you would like to run it from.

#### If using Python 3.12
5. Install setuptools
    - `pip install setuptools`

### Configuring Your Setup for Management
1. Start [here](https://github.com/j-moran/NDMPy/wiki/1.-Set-Up-Nagios-Environment) to set up your Nagios environment
2. Then go [here](https://github.com/j-moran/NDMPy/wiki/2.-Nagios-Core-Templates-Setup) to get your configuration files set up
3. Set up your [Host Templates](https://github.com/j-moran/NDMPy/wiki/3.-Creating-Host-Templates) on your Nagios Core instance
4. Set up your [Service Templates](https://github.com/j-moran/NDMPy/wiki/4.-Creating-Service-Templates) on your Nagios Core instance
5. [Configure NDMPy](https://github.com/j-moran/NDMPy/wiki/5.-Configure-NDMPy) on your local system