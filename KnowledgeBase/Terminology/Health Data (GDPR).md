# Health Data (GDPR)

> [!NOTE]
> **TLDR**
> "Personal data related to the physical or mental health of a natural person, including the provision of health care services, which reveal information about his or her health status" (GDPR Article 4(15)). It gets explicitly higher protection than ordinary [[Personal Data (GDPR)|personal data]], but Article 89 carves out a contested exemption for scientific research. See [[GDPR (General Data Protection Regulation)]].

## Why health data is treated differently

Recital 53 states health data "deserves (requires) higher protection." It sits in GDPR's special/prohibited category alongside racial/ethnic origin, political/religious belief, trade union membership, and biometric/genetic identification data — see [[Personal Data (GDPR)|special category data]].

## What counts as health data

- Information collected directly by a healthcare provider: medical history, treatments, etc.
- Information that **becomes** health data by cross-reference — long-term high blood pressure implying heart-attack risk, residence in a high-pollution area, a visit to a region during a disease outbreak.
- Information from a self-check survey, e.g. on symptoms.

## The Article 89 research exemption

Article 89 derogates some GDPR rights when scientific research is involved, *if* appropriate safeguards for the subject's rights and freedoms are in place — though GDPR itself doesn't specify what those safeguards must look like beyond requiring technical/organisational measures that respect **data minimisation**. One concrete derogation: the Article 14 right to information can be waived for data not collected directly from the subject. This doesn't lower existing ethical-review standards; if anything, GDPR can end up being the *lower* bar relative to them.

Recital 159 reads "processing of personal data for scientific research purposes" broadly — technological development and demonstration, fundamental research, applied research, privately funded research, and public-interest public-health studies all count — but the term can't be stretched past its ordinary meaning.

## In practice

The exemption is stated at a fairly abstract EU level, so national ethical and legal standards still apply on top of it — and they vary by country, which makes "standard shopping" (picking the most permissive jurisdiction for a study) possible and makes cross-border research projects genuinely contested. A lot of the compliance burden shows up as paperwork, with debatable real improvement to actual safety.

## GDPR as a cybersecurity question

A useful checklist the lecture frames as data questions:

- Does this personal data need to be stored at all (employee monitoring data, customer data)? → data minimisation.
- Is it stored and backed up securely? (GDPR and security interests align here.)
- Is a third party involved — especially a cloud provider? GDPR responsibility extends to them too.
- Can the company actually respond to a data request or a [[GDPR Data Subject Rights (Access, Erasure and Breach Notification)|right-to-be-forgotten]] request — has that been tested, or only assumed?

## See also

- [[GDPR (General Data Protection Regulation)]] · [[Personal Data (GDPR)]] · [[GDPR Data Subject Rights (Access, Erasure and Breach Notification)]]
- [[Cybersecurity Standards and Frameworks]] (HIPAA — the US equivalent sector-specific standard for health data)
- Reading: [[Week 10 - Law and Standards]]
