---
title: "A Discovery Mechanism for DNS Transparency Services"
abbrev: "Zonetap"
category: info

docname: draft-fernandez-dnsop-zonetap-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Domain Name System Operations"
keyword:
 - DNS
venue:
  group: "Domain Name System Operations"
  type: "Working Group"
  mail: "dnsop@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/dnsop/"
  github: "zluudg/draft-fernandez-dnsop-zonetap"
  latest: "https://zluudg.github.io/draft-fernandez-dnsop-zonetap/draft-fernandez-dnsop-zonetap.html"

author:
 -
    fullname: "Leon Fernandez"
    organization: The Swedish Internet Foundation
    email: "leon.fernandez@internetstiftelsen.se"

normative:

informative:
  CZDS:
    title: "Centralized Zone Data Service"
    author:
      org: ICANN
    target: https://czds.icann.org
  SAC025:
    title: "SSAC Advisory on Fast Flux Hosting and DNS"
    author:
      org: ICANN Security and Stability Advisory Committee
    date: 2008-01
    seriesinfo:
      SSAC: SAC025

...

--- abstract

This document defines the ZONETAP DNS resource record (RR) type. A zone
operator publishes a ZONETAP RR at the apex of a zone to announce that
the contents of the zone are available from a zone transparency service,
and to describe where and how that data can be retrieved and how it is
formatted. This allows researchers, security analysts, and other
interested parties to discover zone data for zones at any level of the
DNS tree, rather than only for the top-level domains that participate in
existing centralized services such as ICANN's Centralized Zone Data
Service (CZDS).


--- middle

# Introduction {#intro}

ICANN's Centralized Zone Data Service (CZDS) {{CZDS}} provides access to
zone data that is fundamental to understanding how malicious actors
operate on the Internet. However, it has several limitations:

* Recent research shows that CZDS data is updated too infrequently,
  which allows some attackers to evade detection (TODO-ref).

* While participation in CZDS is mandatory for generic top-level
  domains (gTLDs), many country-code top-level domains (ccTLDs) do not
  offer a similar service.

* CZDS only covers TLD zones. It gives no insight into the zones
  below them, which is where most names are actually used. For example,
  it lets researchers see changes within the .com zone, but not within
  its child zones (such as example.com).

This document defines a mechanism that lets the operator of any zone
advertise a zone transparency service for that zone. Such a service may
provide more frequent or more detailed data than CZDS does, and is not
limited to TLDs.


# Conventions and Definitions

{::boilerplate bcp14-tagged}

This document uses DNS terminology as defined in {{?RFC9499}}.

Zone Transparency Service:
: A service that provides information about the contents of a zone,
  such as the records it currently contains, or which records have been
  added and deleted, if the zone has been transferred to a new registrar
  or if the registrant has changed.

<!-- WK: Registrar transfers and registrant changes are registration
     data, not DNS zone data, and are usually only known to the
     registry/registrar (not the zone operator). Should the definition be
     narrowed to DNS zone contents and changes, with registration data
     (e.g., from RDAP) mentioned as an optional enrichment? -->

Discoverer:
: An entity trying to discover a zone transparency service. This could
  be a human performing a forensic investigation or troubleshooting a
  network issue, or an automated tool that is looking for a source of
  zone data.


# Zone Transparency Discovery

To discover the zone transparency service for a zone, for example
example.com, a discoverer sends a DNS query for the name of the zone
apex (example.com) with the query type set to ZONETAP. If the zone
has a zone transparency service, the response contains a ZONETAP RR
that tells the discoverer where it can retrieve the zone contents
(see {{service-id}}) and how that data is formatted (see {{format}}).

The discoverer can then use the data, for instance, to look for A
records that contain IP addresses known to be part of a botnet.

# The ZONETAP Resource Record

The ZONETAP RR is used to signal the availability of a zone transparency
service, how to connect to it, and how to interpret the data it serves.
A ZONETAP RR MUST only be published at the apex of a zone, so that a
particular zone's transparency service can be easily discovered by
interested parties. Discoverers SHOULD ignore ZONETAP RRs found at
other names.

<!-- WK: The original text said "It MUST exist at the apex", which could
     be read as requiring every zone to publish one. I assume the intent
     is that it may only appear at the apex. Please check. -->

The RR Type code for the ZONETAP RR is TBD.


## The ZONETAP RDATA Format

The RDATA of the ZONETAP RR consists of two fields: SERVICE-ID, which
tells the discoverer where to find the zone transparency service, and
FORMAT, which tells it what kind of content to expect.

TODO some ASCII art showing the wire encoding.

<!-- WK: The wire format needs to be decided. In particular, is FORMAT
     a number (1/2) or a string ("SIGNED" / a media type)? The "dns"
     case uses numeric values with mnemonics, while the "http(s)" case
     uses a string. Two <character-string>s (each limited to 255 octets)
     would be simplest, but long URLs may not fit. -->


### The SERVICE-ID Field {#service-id}

The SERVICE-ID field contains a URI {{!RFC3986}} that tells the
discoverer where and how to fetch the zone data. This document defines
the use of the following URI schemes:

| Scheme | Description |
|--------|-------------|
| dns    | Zone data available via zone transfer ({{!RFC5936}}, {{!RFC1995}}); URI syntax as defined in {{!RFC4501}} |
| http   | Zone data available via HTTP {{!RFC9110}} |
| https  | Zone data available via HTTP over TLS {{!RFC9110}} |

For SERVICE-ID URIs with the "dns" scheme, the "dnsauthority" component
identifies the server from which the zone can be transferred, and the
"dnsname" component identifies the zone. The "dnstypeval" component
SHOULD be AXFR or IXFR (or the corresponding numeric value) to indicate
which transfer type(s) the server allows. If no port is given in the
"dnsauthority", the default DNS port (53) is assumed, as per
{{!RFC4501}}. The "dnsclassval" component SHOULD be "IN" or omitted,
which is equivalent.

<!-- WK: The original text said the default port was TCP 853. That is
     the port for zone transfer over TLS (XoT, RFC 9103), not plain
     AXFR/IXFR. If XoT is intended to be supported (the TLSA example in
     Security Considerations suggests it is), we need to say how a
     discoverer knows to use TLS - a port number alone is not a great
     signal. A separate scheme or parameter might be cleaner. -->

For SERVICE-ID URIs with the "http" or "https" scheme, the URI
identifies the resource from which the zone data can be fetched.

The SERVICE-ID field can also be set to a single period (".", hex
value 0x2E) to explicitly state that no zone transparency service is
available for the zone.


### The FORMAT Field {#format}

The FORMAT field describes how the zone data provided by the service is
represented. Its allowed values depend on the scheme used in the
SERVICE-ID field. For records with the "dns" scheme, the FORMAT field
MUST have one of the following values:

| Value | MNEMONIC | Description |
|-------|----------|-------------|
| 1     | SIGNED   | A signed version of the zone is provided  |
| 2     | UNSIGNED | An unsigned version of the zone is provided |

<!-- WK: What does SIGNED mean for a zone that is not DNSSEC-signed?
     Presumably a service for an unsigned zone would always use
     UNSIGNED. Worth saying explicitly. -->

For records with the "http" or "https" scheme, the FORMAT field SHOULD
be a media type {{!RFC6838}}. For example, it could be set to
"text/plain" for a service that publishes the zone as a text file.
A discoverer MAY try to interpret values that are not media types.
For example, if the value is a URL that points to a JSON Schema
(TODO-ref), the discoverer can use that schema as its data model.

If the SERVICE-ID field is set to a single period (indicating that no
zone transparency service exists), the FORMAT field can be set to any
value, and discoverers SHOULD ignore it.


## The ZONETAP Presentation Format

The following examples show ZONETAP RRs in presentation format.

A service that exposes the signed zone and supports incremental zone
transfers:

```
example.  86400  IN  ZONETAP  dns://zonetap.example/example?TYPE=IXFR  SIGNED
```

A service that exposes an unsigned version of the zone on a non-standard
port and only supports AXFR:

```
example.  86400  IN  ZONETAP  dns://zonetap2.example:20000/example?TYPE=AXFR  UNSIGNED
```

<!-- WK: RFC 4501 separates query elements with ";" (e.g.,
     ?CLASS=IN;TYPE=AXFR), but ";" starts a comment in zone files. The
     presentation format needs to say how such values are quoted or
     escaped. -->

A service that publishes the zone contents as a text file (i.e., a zone
file as it often appears on disk):

```
example.    86400   IN  ZONETAP     https://zonetap3.example/example.zone     text/plain
```

A service that encodes the zone contents and enriches it with, for
instance, registration data according to a specific data model:

```
example.  86400  IN  ZONETAP  https://zonetap4.example/example.json  https://schemas.example/zone-transparency.json
```

# For Zone Owners

Zone owners may wish to provide a zone transparency service for their
zone for a number of different reasons. For instance, it may offload
authoritative nameservers that are subject to zone walking, subdomain
enumeration via dictionary attacks or similar. It can also improve the
reputation of a zone by showing that it is not involved in malicious
activities such as fast-flux {{SAC025}} or, if the zone is a public
suffix (a zone under which third parties register names), domain-flux
(TODO-ref).


# For DNS Providers

DNS providers, either dedicated ones or registrars who offer DNS services
to their registrants, could let their customers, i.e. the zone owners,
opt in to a dedicated transparency service. If the zone owner opts in,
the provider can add the ZONETAP record to the zone and set up the
underlying infrastructure without the zone owner having to be aware of
any of the implementation details. Opting in could be as simple as
ticking a checkbox in a web GUI.


# For Registries

Registries, typically operators of TLD zones, can also offer a
transparency service. While much malicious activity happens one or two
levels below the TLD, fine-grained and frequently updated data from TLDs
is still valuable. For instance, it makes it easier for security
researchers to detect newly registered domains or large batch
registrations, both of which are associated with malicious activity. It
also provides operational insight for the wider Internet community, such
as the extent to which best practices are followed when delegation
records are updated or when KSK rollovers are performed.

Some ccTLDs already offer zone transparency services comparable to the
CZDS (for example, .se, .nu, .ee and .ch) but with no standardized way
of discovering them, they are at risk of being overlooked by security
researchers.


# Security Considerations {#security}

A zone transparency service SHOULD provide the data in an authenticated
manner. For services using the "https" scheme, relying on the Web PKI
{{?RFC9525}} is most likely sufficient. Services using the "dns" scheme
with zone transfer over TLS {{?RFC9103}} can publish a TLSA record
{{!RFC6698}}. For instance, the service:

```
example.  86400  IN  ZONETAP  dns://zonetap5.example:853/example?TYPE=AXFR  UNSIGNED
```

would publish the following TLSA record:

```
_853._tcp.zonetap5.example. IN  TLSA 3 0 0 30820307308201efa003020102020...
```

<!-- WK: For a SIGNED zone, the discoverer can also validate the zone
     contents with DNSSEC, which authenticates the data regardless of
     transport. Worth mentioning. ZONEMD (RFC 8976) is also relevant
     here. -->

Of course, even with authenticated access to a zone transparency service,
it can still "lie" about the zone contents. For example, it can omit
A records with low-reputation IP addresses. A ZONETAP record on its own
is not enough to guarantee that a zone is not involved in malicious
activities. But over time, if the transparency service does not disagree
with what is observed by other actors on the Internet, such as resolver
operators, then the service will eventually become trusted. That way,
DNS providers can distinguish themselves by having a reliable
transparency service that their customers can opt in to.

<!-- WK: Missing topics that reviewers will likely raise: (1) Privacy -
     publishing zone contents makes enumeration trivial, which some
     operators deliberately prevent (e.g., with NSEC3); the draft
     should say this is purely opt-in and discuss the trade-off.
     (2) Open AXFR/IXFR load and abuse (rate limiting, amplification).
     (3) A forged ZONETAP RR in an unsigned zone could point
     discoverers at a fake service; DNSSEC validation of the ZONETAP
     RR should be recommended. Probably needs a Privacy Considerations
     section too. -->


# IANA Considerations {#iana}

IANA is requested to update the "Resource Record (RR) TYPEs" registry
under the "Domain Name System (DNS) Parameters" registry group as follows:

| Type    | Value | Meaning                              | Reference       |
|---------|-------|--------------------------------------|-----------------|
| ZONETAP | TBD   | Zone Transparency Service Discovery  | (this document) |


# TODO (unfinished thoughts)

Add another RDATA field if there is some kind of license related to
the zone data or "zone file"?

Add another RDATA field that indicates some kind of periodicity with
which the data is updated?

Worth having a "mailto" scheme?


--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
