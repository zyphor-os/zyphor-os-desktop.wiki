Zyphor OS uses UFW (Uncomplicated Firewall) to provide a simple and reliable way to manage firewall rules and protect your system from unauthorized network access.

== UFW Firewall Management ==

=== Enable the Firewall ===
Turn on the firewall to start protecting your system from unauthorized incoming connections.

<code>sudo ufw enable</code>

=== Check Firewall Status ===
Check whether the firewall is active and view the currently configured firewall rules.

<code>sudo ufw status</code>

=== Allow a Port ===
Allow incoming connections to a specific port. For example, the following command allows SSH connections on port 22.

<code>sudo ufw allow 22/tcp</code>

=== Deny a Port ===
Block incoming connections to a specific port.

<code>sudo ufw deny 22/tcp</code>

=== Remove a Firewall Rule ===
Remove an existing firewall rule when it is no longer needed.

<code>sudo ufw delete allow 22/tcp</code>

=== Disable the Firewall ===
Temporarily disable UFW if firewall protection is not required.

<code>sudo ufw disable</code>

=== Warning ===
<div style="padding: 12px; border: 1px solid #f0ad4e; background-color: #fcf8e3; border-radius: 4px; color: #8a6d3b;">
'''Warning:''' Before enabling UFW on a remote server, make sure the required management ports, such as SSH (port 22), are allowed. Otherwise, you may lose remote access to the system.
</div>