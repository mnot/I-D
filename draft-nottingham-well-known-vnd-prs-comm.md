---
title: Vendor, Personal and Community Well-Known URIs
abbrev: Well-Known vnd, prs and comm
docname: draft-nottingham-well-known-vnd-prs-comm-latest
date: draft-nottingham-well-known-vnd-prs-comm-date
category: std
updates: 8615

ipr: trust200902
keyword: Internet-Draft

stand_alone: yes
smart_quotes: no
pi: [toc, tocindent, sortrefs, symrefs, strict, compact, comments, inline]

venue:
  home: "https://projects.mnot.net/I-D/"
  repo: "https://github.com/mnot/I-D/labels/well-known-vnd-prs-comm"

github-issue-label: well-known-vnd-prs-comm

author:
 -
    ins: M. Nottingham
    name: Mark Nottingham
    organization:
    postal:
      - Melbourne
    country: Australia
    email: mnot@mnot.net
    uri: https://mnot.net/

normative:
  WELL-KNOWN: RFC8615
  URI: RFC3986
  SPEC-REQD: I-D.ietf-ianabis-spec-reqd
  IANA-POLICY: I-D.ietf-ianabis-rfc8126bis
  EARLY: I-D.ietf-ianabis-rfc7120bis

informative:
  MEDIA-TYPES: RFC6838


--- abstract

This document updates RFC 8615 to limit new registrations directly under "/.well-known/" to standards. It also defines the "vnd", "prs" and "comm" well-known URIs for vendors, individuals and communities, each with its own registration policy.

--- middle


# Introduction

{{WELL-KNOWN}} reserves the "/.well-known/" path prefix for some URI schemes, and establishes a registry for the names directly below it, managed with the Specification Required registration policy.

As well-known URI adoption has grown, it has become more difficult to manage and use this namespace. There are a growing number of registrations that request common or general terms, effectively consuming them for standards usage. Managing this load consumes Expert resources, and requires judgement calls to be made about each request.

Media types address a similar problem by clearly documenting registration trees, where the requirements depend upon who is registering and for what purpose {{MEDIA-TYPES}}. This document applies that idea to well-known URIs.

First, it limits the top level -- names directly under "/.well-known/" -- to standards ({{standards}}). Then, it defines well-known URIs under which vendors, individuals and communities can register names, each with its own registration policy ({{other-uses}}).

For example, under the policy in {{WELL-KNOWN}}, a person can set up a Web page on an inexpensive domain name, have an AI agent write a specification, and request a generic name like "agent.json". If it is registered, one person's use consumes that name, and others are likely to be confused by it. Under this document, a request like that does not qualify for the top level. Instead, that person -- say, Bob Smith -- can register "bsmith" under "prs", and use a well-known URI like "/.well-known/prs/bsmith/agent.json".


## Notational Conventions

{::boilerplate bcp14-tagged}


# The Top Level {#standards}

This section updates {{Section 3.1 of WELL-KNOWN}}.

New registrations directly under "/.well-known/", in the Well-Known URIs registry, are subject to the Specification Required (Standards) policy ({{Section 3.1 of SPEC-REQD}}).

Such registrations have a status of "permanent"; the "provisional" status is no longer assigned. Early allocations, as allowed by that policy, are made according to {{EARLY}}, which marks them as temporary, with an expiry date.

As an exception, the experts MAY register a well-known URI that does not meet these requirements when it is already widely deployed and cannot practically be moved under "vnd", "prs" or "comm".

The other requirements of {{WELL-KNOWN}} continue to apply.

Registrations made before the publication of this document are unaffected, including those with a status of "provisional".

Other specifications can register a name at the top level and set their own registration policy for the names below it. For example, a standards organisation could register "w3c" and manage the paths below it as it sees fit.


# Names for Non-Standard Uses {#other-uses}

Vendors, individuals and communities can register a *name* under one of these well-known URIs:

~~~
/.well-known/{vnd|prs|comm}/{name}
~~~

| URI Suffix | Use       | Registration Policy                |
|------------|-----------|------------------------------------|
| vnd        | Vendor    | Expert Review                      |
| prs        | Personal  | Expert Review                      |
| comm       | Community | Specification Required (Community) |


## Vendor Uses: "vnd" {#vnd}

A *vendor* is an entity that makes a product or service available to others, whether commercially or not; this includes open source projects. Names under "vnd" are subject to {{common}}.

Registration Policy:
: Expert Review ({{Section 2.3.5 of IANA-POLICY}}), following {{review}}.


## Personal Uses: "prs" {#prs}

"prs" is for individual humans. Names under it are subject to {{common}}.

Registration Policy:
: Expert Review ({{Section 2.3.5 of IANA-POLICY}}), following {{review}}.


## Community Uses: "comm" {#comm}

"comm" is for community specifications. Names under it are subject to {{common}}.

Registration Policy:
: Specification Required (Community) ({{Section 3.2 of SPEC-REQD}}).


## Common Requirements {#common}

Names MUST consist of lowercase ASCII letters, digits, "-", "." and "_", and MUST begin with a letter or digit. Names are compared character-by-character, as other URI paths are {{URI}}.

The registrant of a name manages the paths below it, and their query strings, as they see fit. For example, the registrant of "example" under "vnd" might define "/.well-known/vnd/example/config". An application that needs several well-known URIs ought to register one name and define paths below it.

Applications using these names are subject to the same requirements as other users of well-known URIs {{WELL-KNOWN}}, including those regarding URI schemes, ports, discovery of the hostname, and the scope of the information found. This document does not define a resource at "vnd", "prs" or "comm" themselves (e.g., "/.well-known/vnd/").

The IESG MAY reassign or remove a registration that impersonates another party, or that was made in order to deny others the use of a name.

The change controller of a registration can update it.

Registration of a name does not prevent later registration of a well-known URI at the top level, for example when a vendor's protocol is standardised. An application that moves to the top level needs to consider clients that use the old location.

Registration is not a way to propose something for standardisation, and does not imply endorsement.


## Reviewing Vendor and Personal Names {#review}

Registrations under "vnd" and "prs" record the registrant's name. A request includes the name, the identity of the registrant, contact details, and an explanation of how the name relates to the registrant.

A name needs to be evocative of its registrant; for example, their own name, a handle they are already known by, or (for vendors) a product or brand name or stock ticker symbol. "bsmith" is evocative of Bob Smith, but "ai" is not. Each registrant can have only one name.

Short names and common words are more desirable. The shorter or more common a name is, the stronger its connection to the registrant needs to be. For example, "ibm" is appropriate for IBM, but "bob" is not appropriate for Bob Smith.

The experts can refuse a name that, in their judgement, does not conform to these guidelines.

The experts can refuse a name that is, in their judgement, offensive, misleading, or easily confused with another registered name (for example, one that differs only by a file extension) or with a widely recognised entity.

Approval of a name is not an evaluation of what the registrant does under it, nor a determination of trademark or other rights.


# IANA Considerations

## Well-Known URIs

IANA is asked to change the registration procedure of the Well-Known URIs registry to Specification Required (Standards), with a reference to this document.

IANA is also asked to register the following entries in that registry:

| URI Suffix | Change Controller | Reference     | Status    |
|------------|-------------------|---------------|-----------|
| vnd        | IETF              | {{vnd}}       | permanent |
| prs        | IETF              | {{prs}}       | permanent |
| comm       | IETF              | {{comm}}      | permanent |


## Name Registries

IANA is asked to create the following registries in the Well-Known URIs registry group:

Vendor Well-Known URI Names:
: Registration procedure: Expert Review. Reference: {{vnd}}.

Personal Well-Known URI Names:
: Registration procedure: Expert Review. Reference: {{prs}}.

Community Well-Known URI Names:
: Registration procedure: Specification Required (Community). Reference: {{comm}}.

The designated experts for the Well-Known URIs registry also serve as experts for these registries.

Each registry has these fields:

Name:
: The name requested, conforming to the syntax in {{common}}

Change Controller:
: The name and email address of the registrant

Reference:
: The specification that describes the use of the name; optional in the Vendor and Personal registries

Status:
: Empty, "deprecated" or "obsoleted" ({{Section 3.3 of IANA-POLICY}})

All three registries are initially empty.


# Security Considerations

The security considerations in {{Section 4 of WELL-KNOWN}} apply to names registered under "vnd", "prs" and "comm".

Registration does not indicate that a use is secure, and expert review of a name does not verify the registrant's identity. Clients MUST NOT infer from a name that the named party operates or endorses an origin.

"vnd", "prs" and "comm" each group resources belonging to unrelated parties under one path prefix. Server configuration that grants an application or user control over "/.well-known/vnd/" (for example) gives them control over every name in it. Operators SHOULD grant access to individual names instead. Likewise, software that protects well-known locations by examining only the first path segment after "/.well-known/" needs to examine the name too.

