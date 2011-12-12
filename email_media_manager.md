 Central configuration point for OpenACD's Email processing.

# Configuration

As a fully functional email server, this has many options.  OpenACD uses sensible defaults, so the most one needs to do to use email is enable it.  Of course, this means a minimalist functionality.  Configuration is split into two sections:  Server and Mail Mappings

## Server

<table>
<tr><th>Option</th><th>Default</th><th>Description</th></tr>
<tr><td>Port</td><td>2525</td><td>Port the server listens on</td></tr>
<tr><td>Host</td><td>FQDN()</td><td>Hostname of the server.  The FQDN() is a best guess.</td></tr>
<tr><td>IP</td><td>0.0.0.0</td><td>Which IP address to listen on.  0.0.0.0 means to listen on all interfaces.</td></tr>
<tr><td>Bare Newline</td><td>Error</td><td>When an email comes in that doesn't have a carriage return and linefeed for the line endings, the server can either fix it (append what is needed), strip it (remove what is there), ignore it (do nothing), or throw an error, rejecting the email.</td></tr>
<tr><td>Inbound Relays</td><td>""</td><td>If set, only the given servers will be able to send email to OpenACD.</td></tr>
<tr><td>Outbound Relay</td><td>""</td><td>If set, OpenACD sends outbound email to the given server rather than directly to the internet</td></tr>
<tr><td>Port</td><td>25</td><td>The port second port is the port to connect to the outbound relay</td></tr>
<tr><td>Use Authentication</td><td>Never</td><td>When to try authentication for the outbound relay.  If Always, gives the username and password.  If available, provides it if prompted.  Never means there's no authentication expected.</td></tr>
<tr><td>Username</td><td>""</td><td>Username to use with the outbound relay.</td></tr>
<tr><td>Password</td><td>""</td><td>Password to use with the outbound relay.</td></tr>
<tr><td>SSL</td><td>false</td><td>If enabled, connects to the outbound relay over SSL</td></tr>
<tr><td>TLS</td><td>Never</td><td>If using SSL, whether to use TLS or not.  Can be Always, If available, or Never.</td></tr>
</table>

## Mail Mappings

FreeSWITCH has the dialplan to route calls to queues, email has Mail Mappings.  When an email comes in, the "To" field is checked.  If it mataches one of the mail mapping entries, the appropriate fields are set, otherwise it is put into the default queue.

Each mail mapping has the email address to map, the queue to route to, the client id the media will be for, and a list of additional skills to apply to the media.

# Future Improvements

* move to its own plugin

Back to [[Configuring Modules]]