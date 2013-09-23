Bitrig maintains a public IRC server for those willing to discuss our current and potential projects.<br />
We hang out in channel #bitrig and handle all sorts of queries there.<br>

Sample IRSSI configuration
<pre>
servers = (
 {
  address = "irc.mindcry.org";
  chatnet = "bitrig";
  port = "6697";
  use_ssl = "yes";
  ssl_verify = "yes";
  ssl_cafile = "/home/username/.irssi/certs/bitrig.pem";
  autoconnect = "yes";
 }
);

chatnets = {
 bitrig = {
  type = "IRC";
 };
};

channels = (
 { name = "#bitrig"; chatnet = "bitrig"; autojoin = "yes"; }
);
</pre>

Certificate file: save to ~/.irssi/certs/bitrig.pem
<pre>
-----BEGIN CERTIFICATE-----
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
-----END CERTIFICATE-----
</pre>

SHA1 Fingerprint=50:94:C6:FF:14:82:D0:A9:39:19:5C:B5:46:EF:FB:9F:7B:6C:09:BD
