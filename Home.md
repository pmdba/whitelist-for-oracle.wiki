Welcome to the whitelist-for-oracle wiki!

The whitelist-for-oracle is a tool designed to allow a database administrator to restrict access to a database based on a the complete set of parameters available in the sys_context. It is important to note that most of these parameters can be spoofed by a savvy intruder, and that the whitelist logon trigger itself can be bypassed by any user with sysdba credentials, so it should not be expected that this tool will be a complete security solution. Rather, it should be used in concert with other tools like the local system firewall, Oracle Connection Manager, Valid Node checking, User Profiles, Secure Application Roles, and the like to provide depth to your security posture. It is one more method by which an intruder can be slowed down and the chances of timely discovery increased.

The other pages on this wiki describe how to install and update the whitelist, how to configure it, and how to monitor for events.
