_(Migrated from CodePlex)_ [https://archive.codeplex.com/?p=dndns](https://archive.codeplex.com/?p=dndns)

# A .NET DNS Client Resolver Library

A DNS protocol library written completely in managed code (C#). Supports common DNS records types like A, CNAME, MX, SRV, and more. Works on Windows .NET 2.0, 3., Mono 2.0, and .NET CF 2.0 for Pocket PC / Windows Mobile. Supports DNS resoluiton using both UDP and TCP protocols.

## Quick HOWTO Reference (Code Samples)
* [How to do a basic name lookup - A Record Lookup](How-to-do-a-DNS-Name-Lookup)
* [How to do a reverse name lookup - PTR Record Lookup](How-to-do-a-Reverse-Name-Lookup-(PTR))
* [How to lookup SPF Records - TXT Record Lookup](How-to-Lookup-SPF-Records-for-a-Domain)
* [How to discover Mail server for a particular Domain - MX Record Lookup](How-to-discover-Mail-Servers-for-a-particular-Domain)

For an extensive RFC reference for DNS: http://www.dns.net/dnsrd/rfc/

## Background Information (my blog)
http://securitythroughabsurdity.com/2008/02/dndns-net-dns-client-library-resolver.html.

On Pocket DnDns (my blog)
http://securitythroughabsurdity.com/2008/12/pocket-dndns-release-1.html.

## DnDns Supported Record Types
AAAA, AFSDB, A, ATMA, CNAME, HINFO, ISDN, LOC, MB, , MG, MINFO, MR, MX, NS, PTR, RP, RT, SOA, SRV, TXT, WKS, X25, TSIG

## Acknowledgments
* N. Young - Provided initial code for TCP support.
* A. Westerhold - linux/unix DNS server detection
* Stefano - for finding a series of bugs casting from bytes to short
* dgoslin - for adding support for TSIG
* RobIII - Improved slow DNS resolution & added support for retrieving multiple DNS servers
* and others for reporting bug fixes. Thanks!
