# DumbWhoIs for TOS 7

Open the app from App Center or visit `http://NAS:19382`. Enter a public domain, IP address or ASN to view its public registration or network information. The package uses upstream build 27.

The web service runs as UID and GID 1000. It rebuilds the browser manifests in a temporary container directory at each start. The package needs outbound access to public WHOIS and data services for lookups. Use an authenticated reverse proxy if remote access is required.

[Upstream documentation](https://github.com/DumbWareio/DumbWhoIs) · [Privacy policy](PRIVACY.md)
