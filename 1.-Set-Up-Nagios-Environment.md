## Setting Up Nagios User
- Create Nagios Management user

`useradd -G nagios [YOUR USERNAME HERE]`

- Add user to Nagios Group (if not done when creating user)

`usermod -a -G nagios`

- Add user to sudoers file for minor commands

`echo "[YOUR USERNAME HERE] ALL=(ALL) NOPASSWD: /bin/systemctl restart nagios.service" > /etc/sudoers.d/nagios`

- Create SSH keys for user (For later update of NDMPy)
- Add Sticky Bit to directories