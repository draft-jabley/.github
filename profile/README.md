# draft-jabley

Internet-Drafts written by Joe Abley, some of them with co-authors,
each in its own repository. Joe acts as principal cat-herder, or occasionally as a cat.

Each repository builds its draft with Martin Thompson's
[i-d-template](https://github.com/martinthomson/i-d-template). The
editor's copy is the latest text; the Datatracker has what was last
submitted. Contributions are welcome as issues or pull requests in the
draft's repository, on the mailing list the draft names, or by mail to
the authors.

<!-- drafts:begin -->

## DNS and Other Stories

### The BUNDLE Pseudo Query Type

`draft-jabley-dnsop-bundle-query`<br>
Joe Abley (Cloudflare)

[Editor's copy](https://draft-jabley.github.io/draft-jabley-dnsop-bundle-query/draft-jabley-dnsop-bundle-query.html) · [Datatracker](https://datatracker.ietf.org/doc/draft-jabley-dnsop-bundle-query/): -00, 2026-12-24 · [Source](https://github.com/draft-jabley/draft-jabley-dnsop-bundle-query)

> A DNS client that wants to use a domain name usually needs several RRSets associated with it, such as A and AAAA for addresses, HTTPS for web services, or MX for mail. Today the client has to decide for itself which RRSets to ask for, and asks for each of them using a specific QTYPE.
>
> This document specifies BUNDLE, a pseudo query type. A query with QTYPE=BUNDLE asks the responder to return the RRSets that it considers most useful for the query name, in a single response. The selection is made by the responder, which may have context about the name that the client lacks.
>
> Existing DNS software does not handle unknown query types in this range consistently, so initiators discover support before using BUNDLE, and fall back to separate queries whenever a response suggests that support is missing.

### The Empty Name in DNS Resource Record Data

`draft-jabley-dnsop-empty-name`<br>
Joe Abley (Cloudflare), Peter Thomassen (deSEC, Secure Systems Engineering)

[Editor's copy](https://draft-jabley.github.io/draft-jabley-dnsop-empty-name/draft-jabley-dnsop-empty-name.html) · not yet submitted · [Source](https://github.com/draft-jabley/draft-jabley-dnsop-empty-name)

> Many DNS resource records include a field that contains a domain name, such as the name of a host. Several specifications use the empty name, written as a single ".", to say that there is no such thing to name. Others give the empty name a different meaning, or do not say what it means.
>
> This document describes a general rule for interpreting the empty name in such fields, which is that nothing is specified. It lists existing specifications that are consistent with the rule and those that are exceptions to it, and gives advice to the authors of future specifications, including those with good reason to do something different.
>
> This document also specifies the meaning of an empty name in the MNAME and RNAME fields of the SOA record. It updates RFC 1035 and RFC 2181 to allow those fields to be empty, and RFC 2136 to specify what a Dynamic Update client does when it finds an empty MNAME. It also requires that the root zone contain no address records for the empty name itself.

### Continuing to Reduce Support for ANY Queries in the DNS

`draft-jabley-dnsop-no-longer-support-any`<br>
Joe Abley (Cloudflare), Brian Haberman (Fastly)

[Editor's copy](https://draft-jabley.github.io/draft-jabley-dnsop-no-longer-support-any/draft-jabley-dnsop-no-longer-support-any.html) · [Datatracker](https://datatracker.ietf.org/doc/draft-jabley-dnsop-no-longer-support-any/): -00, 2026-08-06 · [Source](https://github.com/draft-jabley/draft-jabley-dnsop-no-longer-support-any)

> The DNS specification from its earliest day supported a special query type (QTYPE) ANY. The handling of queries with QTYPE=ANY is observed to vary between implementations. Queries with QTYPE=ANY are known to facilitate amplification that can be abused and used by malicious actors to attack third parties, and minimally-sized responses are often constructed in order to mitigate those security risks.  While queries with QTYPE=ANY can be used for troubleshooting in some cases, the substantial inconsistency in how such queries are handled makes them at best an unreliable signal. This document continues a careful and gradual process of dropping support for QTYPE=ANY from the DNS.
>
> This document updates RFC 1034, RFC 1035, RFC 8482 and RFC 8906.

### Ordering of RRSets in CNAME Responses in the DNS

`draft-jabley-dnsop-ordered-answer-section`<br>
Joe Abley (Cloudflare), Sebastiaan Neuteboom (Cloudflare)

[Editor's copy](https://draft-jabley.github.io/draft-jabley-dnsop-ordered-answer-section/draft-jabley-dnsop-ordered-answer-section.html) · [Datatracker](https://datatracker.ietf.org/doc/draft-jabley-dnsop-ordered-answer-section/): -03, 2026-12-24 · [Source](https://github.com/draft-jabley/draft-jabley-dnsop-ordered-answer-section)

> In the DNS, recursive resolvers receive queries and formulate corresponding  responses by reference to data obtained from authoritative servers. In the case where the query name (QNAME) and class (QCLASS) in the query matches an owner name in the DNS where a canonical name (CNAME) resource record is published, the response includes both the CNAME record and the resource record set corresponding to the request's query type (QTYPE) published at the CNAME target. The ordering of these two different RRSets has not previously been clearly specified, but operational experience based on real-world client implementations confirms that the order is important.  This document updates RFC 1034 to provide a clearer specification, consistent with deployed implementations.

### DNS Names for Multicast Addresses

`draft-jabley-multicast-ptr`<br>
Joe Abley (Cloudflare), Tim Wicinski, Peter Koch (DENIC eG), Leo Vegoda

[Editor's copy](https://draft-jabley.github.io/draft-jabley-multicast-ptr/draft-jabley-multicast-ptr.html) · [Datatracker](https://datatracker.ietf.org/doc/draft-jabley-multicast-ptr/): -00, 2014-04-21 · [Source](https://github.com/draft-jabley/draft-jabley-multicast-ptr)

> At the time of writing, some of the IPv4 multicast addresses assigned by the IANA have names in the Domain Name System (DNS), but many do not, and no IPv6 multicast address has one.
>
> This document adds a DNS label to the IANA's multicast address registries, and specifies how those labels are used to publish names for individually assigned multicast addresses in both address families. The names are published in a new domain, MCAST.ARPA, which replaces MCAST.NET. This document updates RFC 3307, RFC 5771 and RFC 7346.

### An SVCB Service Parameter for Opportunistic Operator-led Transport Signaling (oots)

`draft-johani-dnsop-svcb-oots`<br>
Johan Stenstam (The Swedish Internet Foundation), Philip Homburg (NLnet Labs), Joe Abley (Cloudflare)

[Editor's copy](https://draft-jabley.github.io/draft-johani-dnsop-svcb-oots/draft-johani-dnsop-svcb-oots.html) · [Datatracker](https://datatracker.ietf.org/doc/draft-johani-dnsop-svcb-oots/): -00, 2026-12-18 · [Source](https://github.com/draft-jabley/draft-johani-dnsop-svcb-oots)

> Operators of authoritative DNS servers can use SVCB records to publish the encrypted transports that a nameserver accepts. An operator that is still building capacity might want only some of its queries to arrive over those transports.
>
> This document specifies "oots", a Service Parameter Key for SVCB records that allows an operator to publish the approximate share of queries that resolvers should send using each transport. It is intended for experiments with load during the transition to encrypted transports, and not for permanent use in production.

### Authoritative DNS Transport Signaling

`draft-johani-dnsop-transport-signaling`<br>
Johan Stenstam (The Swedish Internet Foundation), Leon Fernandez (The Swedish Internet Foundation), Erik Bergström (The Swedish Internet Foundation), Philip Homburg (NLnet Labs), Sara Dickinson (Sinodun IT), Joe Abley (Cloudflare)

[Editor's copy](https://draft-jabley.github.io/draft-johani-dnsop-transport-signaling/draft-johani-dnsop-transport-signaling.html) · [Datatracker](https://datatracker.ietf.org/doc/draft-johani-dnsop-transport-signaling/): -03, 2026-11-02 · [Source](https://github.com/draft-jabley/draft-johani-dnsop-transport-signaling)

> Operators of authoritative DNS servers can offer DNS service over encrypted transports as well as over UDP and TCP. This document describes how an operator uses SVCB records to publish the encrypted transports that a nameserver accepts, and how a recursive resolver obtains and uses those records.

### Handling Verification Failures of TSIG-Signed DNS Messages

`draft-sury-dnsop-tsig-clarify`<br>
Ondrej Sury (ISC), Joe Abley (Cloudflare)

[Editor's copy](https://draft-jabley.github.io/draft-sury-dnsop-tsig-clarify/draft-sury-dnsop-tsig-clarify.html) · [Datatracker](https://datatracker.ietf.org/doc/draft-sury-dnsop-tsig-clarify/): -01, 2026-12-20 · [Source](https://github.com/draft-jabley/draft-sury-dnsop-tsig-clarify)

> Transation Signatures (TSIG) provide a standard mechanism to sign DNS messages, so that the authenticity of messages can be verified by the system that receives them. This document updates the required behaviour of a system that receives a signed message that fails verification.

## Post-Quantum DNSSEC

### Supporting Post-Quantum Algorithms in DNSSEC with Local Resolver Policy

`draft-jabley-dnsop-local-signing-algorithm-policy`<br>
Joe Abley (Cloudflare)

[Editor's copy](https://draft-jabley.github.io/draft-jabley-dnsop-local-signing-algorithm-policy/draft-jabley-dnsop-local-signing-algorithm-policy.html) · [Datatracker](https://datatracker.ietf.org/doc/draft-jabley-dnsop-local-signing-algorithm-policy/): -02, 2026-12-28 · [Source](https://github.com/draft-jabley/draft-jabley-dnsop-local-signing-algorithm-policy)

> Security-aware resolvers validate signatures, where available, in order to protect their clients from inauthentic data. DNSSEC treats all algorithms as equal when it comes to validation, such that a single valid signature is considered sufficient proof of authenticity, and data are only to be judged to be inauthentic if all available signatures are found to be invalid.
>
> However, a resolver might have a different local policy, e.g. in its handling of post-quantum signatures. This document discusses such local policy and defines an Extended DNS Error that a resolver can use to indicate to a client that a response failed validation because of it.

### A Transition Plan for Post-Quantum DNSSEC

`draft-jabley-dnsop-pq-dnssec-transition`<br>
Joe Abley (Cloudflare)

[Editor's copy](https://draft-jabley.github.io/draft-jabley-dnsop-pq-dnssec-transition/draft-jabley-dnsop-pq-dnssec-transition.html) · [Datatracker](https://datatracker.ietf.org/doc/draft-jabley-dnsop-pq-dnssec-transition/): -01, 2026-12-28 · [Source](https://github.com/draft-jabley/draft-jabley-dnsop-pq-dnssec-transition)

> The cryptographic algorithms in common use with DNSSEC are expected to be vulnerable to a cryptographically relevant quantum computer. Post-quantum signature algorithms have been assigned codepoints for use with DNSSEC, but they have much larger keys or signatures, are not widely supported by validators, and cannot simply replace the algorithms in use today without leaving most validators unable to authenticate anything.
>
> This document describes a pragmatic, incremental plan for moving DNSSEC to post-quantum algorithms using mechanisms that exist or are being proposed separately: acceptance of new algorithms by registries, dual signing with selective inclusion of signatures in responses, an opt-in validation policy for resolvers that want post-quantum protection, and the eventual retirement of traditional algorithms. The first three are workstreams that can proceed in parallel.
>
> This document is open about what each part does and does not protect against. The plan does not choose a post-quantum algorithm.

### Selective Inclusion of DNSSEC Signatures in Authoritative Responses

`draft-jabley-dnsop-selective-rrsig`<br>
Joe Abley (Cloudflare)

[Editor's copy](https://draft-jabley.github.io/draft-jabley-dnsop-selective-rrsig/draft-jabley-dnsop-selective-rrsig.html) · [Datatracker](https://datatracker.ietf.org/doc/draft-jabley-dnsop-selective-rrsig/): -01, 2026-12-28 · [Source](https://github.com/draft-jabley/draft-jabley-dnsop-selective-rrsig)

> Signatures made with post-quantum algorithms are much larger than those made with the traditional algorithms in common use with DNSSEC. A zone that is signed with both kinds of algorithm during a transition produces responses that some resolvers, and some of the networks between them and authoritative servers, cannot receive reliably over UDP.
>
> This document allows an authoritative server to omit some of the RRSIG records that cover an RRSet in a response sent over UDP, provided that at least one signature remains that every conforming validator is able to use. Responses with omitted signatures are marked with an Extended DNS Error, and are never sent over stream transports, so that a resolver that wants every signature can always obtain them.
>
> Zone signing requirements are unchanged, and validators need no change to validate the responses. This document updates RFC 4035.

### Acceptance of DNSSEC Parameters in EPP

`draft-jabley-regext-allowable-dnssec-parameters`<br>
Joe Abley (Cloudflare)

[Editor's copy](https://draft-jabley.github.io/draft-jabley-regext-allowable-dnssec-parameters/draft-jabley-regext-allowable-dnssec-parameters.html) · [Datatracker](https://datatracker.ietf.org/doc/draft-jabley-regext-allowable-dnssec-parameters/): -04, 2026-12-28 · [Source](https://github.com/draft-jabley/draft-jabley-regext-allowable-dnssec-parameters)

> The Extensible Provisioning Protocol (EPP) is used to submit DNSSEC parameters for domain names to domain name registries. Registries and registrars often restrict the values they accept, and those restrictions vary from registry to registry. The resulting uncertainty makes it difficult for DNS operators to adopt new algorithms.
>
> This document recommends that registries and registrars base their acceptance policies on the IANA registries for DNSSEC algorithms and digest types, and distinguishes between values that can be accepted without any local implementation, which are to be accepted unless denied, and values that require the registry to implement something first, which may be rejected until it has done so. It also describes how this policy relates to existing recommendations for CDS and CDNSKEY processing.

## Routing

### Operation of Anycast Services

`draft-jabley-grow-rfc4786bis`<br>
Joe Abley (Cloudflare), Kurtis Lindqvist (ICANN), Bryton Herdes (Cloudflare)

[Editor's copy](https://draft-jabley.github.io/draft-jabley-grow-rfc4786bis/draft-jabley-grow-rfc4786bis.html) · not yet submitted · [Source](https://github.com/draft-jabley/draft-jabley-grow-rfc4786bis)

> As the Internet has grown, many services with high availability requirements have come to be distributed using anycast. RFC 4786 described the operation of such services at a time when anycast was used mainly for the Domain Name System (DNS), and when stateful services on anycast IP addresses were less commonly deployed.
>
> Twenty years later anycast carries long-lived, stateful, encrypted sessions, is used for the source addresses of outbound traffic as well as for the destination addresses of services, and is deployed by operators who engineer flow stability rather than hope for it. This document updates the guidance accordingly. It retains the routing and operational advice of RFC 4786 that remains sound, adds guidance on anticipating, measuring and repairing flows disrupted by routing change, and revisits the use of anycast in routing security and in the mitigation of denial-of-service attacks.
>
> This document obsoletes RFC 4786 and RFC 6382.

<!-- drafts:end -->

This list is rebuilt each night from the drafts' sources by
[profile.yml](https://github.com/draft-jabley/.github/blob/main/.github/workflows/profile.yml).
