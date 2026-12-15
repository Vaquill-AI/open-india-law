# Licensing

Indian primary law is **not** public domain the way US law is, so this file does not mirror the licensing of our US corpus.
Read it before you rely on anything here.

## The underlying legal text: Government work, reproducible by statute

Under **section 2(k)** of the Copyright Act 1957, a "Government work" includes a work made or published by or under the direction or control of the Government, any Legislature in India, **or any court, tribunal or other judicial authority in India**.
Under **section 17(d)**, the Government is the first owner of the copyright in a Government work.

So Indian statutes, judgments and tribunal orders **are** subject to copyright, and that copyright belongs to the Government.
India has no equivalent of the US government-edicts doctrine (*Georgia v. Public.Resource.Org*, 590 U.S. 255 (2020)).

Reproduction is nonetheless lawful, because **section 52(1)(q)** declares it non-infringing:

> (q) the reproduction or publication of -
> (i) any matter which has been published in any Official Gazette except an Act of a Legislature;
> (ii) any Act of a Legislature subject to the condition that such Act is reproduced or published together with any commentary thereon or any other original matter;
> (iii) the report of any committee, commission, council, board or other like body appointed by the Legislature, unless the reproduction or publication of such report is prohibited by the Government;
> (iv) any judgment or order of a court, Tribunal or other judicial authority, unless the reproduction or publication of such judgment or order is prohibited by the court, the Tribunal or other judicial authority, as the case may be.

Two consequences we take seriously:

1. **We are not the copyright owner of the legal text and therefore cannot license it to you.**
   We claim no rights in it and grant none.
   Your right to use it comes from section 52(1)(q), not from us.
2. **The section 52(1)(q)(iv) exemption is defeasible.**
   Where a court has prohibited publication, sealed a matter, or heard it in camera, the exemption does not apply by its own terms.
   Documents reciting such a direction are excluded from this corpus.

Section 52(1)(q)(ii) also attaches a condition to legislation: an Act is exempt when reproduced "together with any commentary thereon or any other original matter."
The section-level structure, hierarchy, stable identifiers, cross-references, amendment history and status classification this project adds are intended to satisfy that condition.
A byte-for-byte copy of a bare Act, on its own, likely would not.

## Our compilation: Open India Law Data License 1.0

From **15 December 2026**, the **compilation, structuring, normalization, hierarchy, stable identifiers, breadcrumbs, source-URL mapping, status classification, embeddings and other metadata** that this project adds on top of the legal text (together, the **Data**) are licensed by Aralsura Solutions LLP (Vaquill AI) (the **licensor**) under the following terms.
Material obtained before that date was released under CC BY 4.0; see [`LICENSE-HISTORY.md`](../LICENSE-HISTORY.md).

### 1. Acceptance

To get any licence under these terms, you must agree to them as both obligations and conditions of your licence.
Downloading, copying or using the Data on or after 15 December 2026 is agreement to these terms.

### 2. What you may do

The licensor grants you a worldwide, royalty-free, non-exclusive licence to use, copy and adapt the Data for any permitted purpose.
Any purpose is a permitted purpose except providing a Competing Product.
For example, you may use the Data for research, teaching and statistics, inside your own organization, to train or evaluate a model, and to build an application that shows individual provisions or judgments to its own users.

### 3. Competing Products

A **Competing Product** is any product or service, paid or free, that makes the Data, a substantial part of it, or anything derived from a substantial part of it, available to others as data.
That includes a data API, a bulk download or dataset, a data feed, a search or retrieval service offered to developers, an MCP server or other machine interface, and any product marketed as a substitute for a product the licensor or its affiliates provide.
A product competes even when it is provided free of charge, through a different kind of interface, or for a different platform.

### 4. Sharing

You may share the Data, or parts of it, within your organization and with contractors working for you, under these terms.
You may not publish or redistribute the Data, or a substantial part of it, to the public.
Anyone who gets any part of the Data from you must also get these terms.

### 5. Attribution

You must credit the corpus and its sources in any reasonable manner, for example:

> Structured Indian primary-law data from the Open India Law corpus by Vaquill AI
> (https://github.com/Vaquill-AI/open-india-law), used under the Open India Law Data License 1.0.

You must also preserve acknowledgement of the originating publisher (see below).
You may not suggest that the licensor endorses you or your use.

### 6. The legal text itself

These terms cover only the Data as defined above.
They do not restrict anything you are entitled to do with the underlying legal text under section 52(1)(q) of the Copyright Act 1957, or any other right you have under law.

### 7. Violations

The first time you are notified in writing that you have violated these terms, your licence continues if you come into full compliance, and take practical steps to correct past violations, within 32 days of the notice.
Otherwise your licence ends immediately.

### 8. Other licences

These terms do not stop the licensor from granting other licences.
To use the Data in a data product, write to **contact@vaquill.ai**.

## Why attribution is required

Two reasons, and they are both binding rather than stylistic.

First, we cannot waive rights in the underlying text, because we do not hold them (see above).

Second, our sources require attribution as a condition of reuse.
The eCourts and eSCR copyright policy permits reproduction only where the source is "duly and prominently acknowledged."
The NCLT and NCLAT copyright policies permit free reproduction "without requiring specific permission" but require that "the source must be prominently acknowledged."
Every licence we grant therefore keeps attribution as a condition.

## Attribution to the sources themselves

Redistribution of this corpus must preserve acknowledgement of the originating publisher.
The dataset card and the tables in the README name the issuing body for every corpus, and that is
where attribution currently lives.
As of snapshot **v2026.08.1** every legislation and regulator row also carries `source_publisher`,
the issuing body, and `source_url` resolves to the publisher's own page rather than to our mirror.
That covers 914,443 of 1,098,269 rows (83.3%).
The remainder carry `source_publisher` but an empty `source_url`, because MCA and CBIC store no
usable link at source and the Law Commission, State GST and TRAI sets are largely empty.
The previous mirror link is preserved on every row as `mirror_url`.
Judgment rows carry the issuing court in `court` rather than `source_publisher`.

## Not covered by the Government Open Data License (GODL-India)

We do not rely on GODL-India.
Its section 6 excludes "Personal Information" from the licence grant, defined broadly enough to cover material in judicial records, and its section 7(c) reserves a unilateral right to require "immediate retraction of the data set concerned from public access."
Section 52(1)(q) is a stronger and more stable basis, and carries no clawback.

## Excluded content

The following are deliberately excluded from this corpus, and their absence is not a coverage gap:

- Judgments and orders reciting an in-camera or non-publication direction (outside section 52(1)(q)(iv)).
- Matters where publication of identifying detail is barred by statute: **BNS section 72** (formerly IPC section 228A, sexual-offence victims), **Juvenile Justice (Care and Protection of Children) Act 2015 section 74** (children in conflict with law, children in need of care and protection, child victims and witnesses), the **POCSO Act**, and **HIV and AIDS (Prevention and Control) Act 2017 section 34**.
- Any material sourced from a commercial law reporter.
  Under *Eastern Book Company v. D.B. Modak*, (2008) 1 SCC 1, raw judgment text carries no publisher copyright, but copy-edited law-report versions (headnotes, editorial paragraph numbering, cross-references) can.
  Only court, tribunal and government publishers are used.

See the dataset card for the exact exclusion rules applied and the counts removed.

## Reporting a problem

If this corpus contains material that should not be public - a masking order we have not honoured, an identity that should have been redacted, or a document a court has since directed be withdrawn - write to **contact@vaquill.ai** with the subject line `Open India Law - redaction request`.

We honour directions of Indian courts and tribunals.
Because a published snapshot is a fixed artifact with published checksums, corrections are made by publishing a superseding snapshot and withdrawing the affected one, not by editing a release in place.

## No warranty; not legal advice

This dataset is provided "as is," without warranty of any kind.
Each snapshot is a **point-in-time archive**, not the current state of the law, and may be incomplete or contain errors.
It is **not legal advice**.
Always verify any provision or judgment against its official source before relying on it.

---

SPDX-License-Identifier: LicenseRef-Open-India-Law-Data-1.0

Copyright (c) 2026 Aralsura Solutions LLP (Vaquill AI) - compilation and metadata only.
The underlying legal text is a Government work under section 17(d) of the Copyright Act 1957, reproduced under section 52(1)(q).
