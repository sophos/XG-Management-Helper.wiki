Import allows a list of firewalls to be added in bulk to the application. The list should be a plain text format, with one firewall hostname or IP address per line. If each firewall requires a unique password, you may add a space after the hostname or IP, then enter the password on the same line as the firewall. Any characters following the first space found on a line will be treated as a password. 

Example:
```
firewall1.address AFirewallPassword
10.20.30.40 AnotherFirewallPassword
firewall3.address
```
In the above example, lines 1 and 2 will be imported wit a password, while line 3 will be imported without a password. If no password is supplied for a firewall, one can be added by double-clicking the firewall in the list, or right-clicking and selecting edit. Or, if multiple firewalls use the same shell password, you may set it once, in the Common Shell Password field. All firewalls without their own password set will use the Common Shell Password.