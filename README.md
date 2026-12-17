# certificate-watch

If you run a Certificate Transparency log and found this address in a User-Agent, this is the program that was reading
your log.

It is a personal, non-commercial project that reads public logs through the static-ct-api and checks signatures,
consistency and inclusion. It keeps only host names, issuer, serial number and validity dates.

It makes at most four requests at a time per log, and looks for a new head about every five seconds once it has caught
up. It runs now and then, not continuously.

If it causes you trouble, please open an issue here, and I will slow it down or stop it.
