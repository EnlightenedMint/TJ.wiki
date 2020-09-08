DNS types:
A  - Address Record used to resolve a name to an IPv4 address (the most common record) | Name to IPv4 ADR
CNAME - Canonical Name Record used to alias one name to another
AAAA - Address Record used to resolve a name to an IPv6 address | Name to IPv6 ADR
PTR - Pointer Record used to resolve IPv4 address to a name (inverse query) | IP to Name
MX - Mail Exchange used to identify the email servers for a domain
SRV - Service locator used to locate services such as SIP servers, Conference Servers or other services

Set Reverse DNS:
 In DNS manager: 
Right click 'Reverse Lookup Zones' -> New Zone
Network ID: 10.0.5.(blank)
Leave rest default
2. Create a new PTR record from the A record of fw01-yourname and ad01-yourname by unchecking, applying checking the update PTR record check box and re-applying fw01's properties.

***This is important: Anytime you have a new system that needs to join the domain, it needs to refer to the domain’s DNS server.  This concept may trip you up in follow on assessments if you neglect this …***


