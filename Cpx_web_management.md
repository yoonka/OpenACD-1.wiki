The configuration for the OpenACD web management.  Enabled on port 9999 by default.  Updating this causes the management process to restart, thus losing any active logins.

## Enabled

Turn it on or off.  Turning this off means the only way to turn it back on is via the [[shell]].  It also means all other settings are lost.

## Port

The port to run on.

## IP Peers and Http peers

OpenACD has a limited management api available.  It is available on the same address and port as the web management with the path of json_api.  If the request either comes from a listed ip or provides one of the listed http basic authentication username/password pairs, it is allowed.

---

Back to [[Configuring Modules]]

Back to [[Admin Manual]]