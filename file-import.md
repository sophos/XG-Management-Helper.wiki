Import allows a list of firewalls to be added in bulk to the application. The list should be a plain text format, with one firewall hostname or IP address per line. If each firewall requires a unique password, you may add a space after the hostname or IP, then enter the password on the same line as the firewall. Any characters following the first space found on a line will be treated as a password. 

Example:

***

> firewall1-address AFirewallPassword
> 10.20.30.40 AnotherFirewallPassword
> firewall3.fqdn