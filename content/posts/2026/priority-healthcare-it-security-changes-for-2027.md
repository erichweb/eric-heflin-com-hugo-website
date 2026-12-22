---
title: "Priority Healthcare IT Security Changes for 2027"
date: 2026-12-21T00:10:00-06:00
description: "Replace P-256 certificate chains before February 23, 2027; target hybrid TLS 1.3 deployment by end of Q1 2027; and prepare for post-quantum certificates by end of 2027."
build:
  list: never
  render: always
endnotes:
  - "Microsoft Trusted Root Program. (2026, December 4). *Announcements* - Microsoft to remove trust in ECDSA P-256 root certificates. **https://github.com/TrustedRootProgram/Program-Requirements/blob/main/Announcements.md** ✅"
  - "Chrome Root Program. (2026, December). *Chrome will soon block certificate chains that include P-256 CA keys*. CCADB public list. **https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o** ✅"
  - "Mozilla. (2026). *Accelerating Mozilla's post-quantum cryptography transition*. **https://blog.mozilla.org/en/mozilla/post-quantum-transition/** ✅"
  - "Office of the National Cyber Director, National Security Agency, & Cybersecurity and Infrastructure Security Agency. (2026, December 2). *Joint statement on recent advances in cryptographic and cybersecurity capabilities*. **https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities** ✅ *(also at nsa.gov, Article 4662453)*"
  - "Apple. (2026, December 10). *Apple Root Program Policy v2.1*. **https://github.com/apple/apple-root-program** ✅ - *§1.7.1: bars new subordinate CAs with P-256 keys (effective immediately); bars subscriber/precertificate P-256 signing from January 15, 2027.*"
  - "The New York Times. (2026, December 9). *How an encryption breakthrough by A.I. ignited a race to protect the internet*. **https://www.nytimes.com/2026/12/09/us/anthropic-ai-encryption-internet-security.htm** ✅ - *confirmed by Professor Heflin, 2026-12-21 (the .htm extension; the .html variant and the earlier Dec 7 candidate URL did not retrieve).* The in-text date is corrected to December 9th, 2026 accordingly."
  - "Cooley, D. (2022, April). *Commercial National Security Algorithm (CNSA) Suite profile for TLS and DTLS 1.2 and 1.3* (RFC 9151). National Security Agency. **https://www.rfc-editor.org/info/rfc9151** ✅ - *retrieved 2026-12-21; defines the CNSA 1.0 options: ECDSA/ECDH on P-384, RSA with 3072-bit or 4096-bit moduli.*"
  - "Mozilla Bugzilla. (2026, December 10). *Google Trust Services: Status of the transition away from P-256 TLS CA keys* (Bug 2104141). **https://bugzilla.mozilla.org/show_bug.cgi?id=2104141** ✅ - *retrieved and re-verified 2026-12-21; the GTS plan and burndown table confirm P-256 issuance stops no later than January 11, 2027 (burndown: planned January 14) with revocation planned for March 15, 2027.*"
  - "Adrian, D., Bhargavan, K., et al. (2015). *Imperfect forward secrecy: How Diffie-Hellman fails in practice* (the \"Logjam\" attack). **https://weakdh.org/** ✅"
  - "CheckPostQuantum. (2026). *What is X25519MLKEM768*. **https://checkpostquantum.com/blog/what-is-x25519mlkem768** ✅"
  - "Let's Encrypt. (2026, December 3). *Cryptographic algorithm plans and recommendations*. **https://letsencrypt.org/2026/12/03/crypto-algorithms/** ✅"
  - "National Security Agency. (2026, December 2). *NSA advises immediate transition to post-quantum cryptography to protect national security systems* [Press release]. **https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/** ✅ - *retrieved via browser 2026-12-21 (direct fetch is bot-blocked); announces the advisory \"Immediate Actions to Push Toward Post-Quantum\" and urges National Security Systems owners to accelerate the post-quantum transition.*"
  - "National Security Agency. (2026, December). *Immediate Actions to Push Toward Post-Quantum* [Cybersecurity advisory, 7 pp.]. **https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF** ✅ - *retrieved via browser 2026-12-21 (renders in the browser; plain fetch is bot-blocked); directs inventory of quantum-vulnerable cryptographic dependencies, TLS and trust/signing updates, and cryptographic agility.*"
  - "National Institute of Standards and Technology. (2026, October 27). *Transition to post-quantum cryptography standards* (NIST IR 8547). **https://csrc.nist.gov/pubs/ir/8547/final** ✅"
  - "National Institute of Standards and Technology. (2024, August 13). *Module-lattice-based key-encapsulation mechanism standard* (FIPS 203). **https://csrc.nist.gov/pubs/fips/203/final** ✅"
  - "National Institute of Standards and Technology. (2024, August 13). *Module-lattice-based digital signature standard* (FIPS 204). **https://csrc.nist.gov/pubs/fips/204/final** ✅"
  - "Cloudflare. (n.d.). *Post-quantum cryptography software support reference*. **https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/** ✅"
  - "Cloud Security Alliance. (2026, December 5). *Chrome's P-256 CA distrust: Mapping the Web PKI's hidden dependencies*. **https://labs.cloudsecurityalliance.org/research/csa-research-note-chrome-p256-ca-distrust-pki-dependency-202** ✅"
  - "Cloud Security Alliance. (n.d.). *PQC CISOs*. **https://cloudsecurityalliance.org/pqc-cisos** ✅"
  - "Cloud Security Alliance. (2026, December 18). *NSPM-19: Cybersecurity vs. super intelligence*. **https://cloudsecurityalliance.org/blog/2026/12/18/nspm-19-accelerating-cybersecurity-in-the-era-of-super-intelligence** ✅"
  - "Mozilla Bugzilla. (2026, December 10). *DigiCert: Status of the transition away from P-256 TLS CA keys* (Bug 2104140). **https://bugzilla.mozilla.org/show_bug.cgi?id=2104140** ✅"
  - "Oracle. (2026, December 9). *Oracle Security blog*. **https://blogs.oracle.com/security/** ◑ - *cited by the advisory; the blog landing page was not independently verified beyond retrieval.*"
  - "Google. (2026, December 10). *Post-quantum security on Android: From hardware to applications*. **https://blog.google/security/post-quantum-security-on-android/** ✅"
  - "Mozilla. (2026, December 10). *Mozilla's PQ Transition and Intent to Distrust P-256 CA Certificates for TLS in Firefox on March 15, 2027*. dev-security-policy mailing list. **https://mail-archive.com/dev-security-policy@mozilla.org/msg02574.html** ✅"
  - "Mozilla Bugzilla. (2026, December 11). *Amazon Trust Services: Status of the transition away from P-256 TLS CA keys* (Bug 2104139). **https://bugzilla.mozilla.org/show_bug.cgi?id=2104139** ✅"
  - "Cloudflare. (2026, December 11). *Ahead of the deadline: how Cloudflare is upgrading your domain's cryptography*. **https://blog.cloudflare.com/pq-your-domain/** ✅"
  - "Mozilla Bugzilla. (2026, December 10). *Sectigo: Status of the transition away from P-256 TLS CA keys* (Bug 2104145). **https://bugzilla.mozilla.org/show_bug.cgi?id=2104145** ✅"
  - "Mozilla Bugzilla. (2026, December 10). *SSL.com: Status of the transition away from P-256 TLS CA keys* (Bug 2104147). **https://bugzilla.mozilla.org/show_bug.cgi?id=2104147** ✅"
  - "Google Trust Services. (2026, December 16). *New default certificate chains for ECDSA and RSA*. **https://developers.google.com/public-key-infrastructure/updates/december2026-default-chains** ✅"
  - "Sectigo. (2026, December 16). *Sectigo helps accelerate PQC readiness for all*. **https://www.sectigo.com/resource-library/sectigo-helps-accelerate-pqc-readiness-for-all** ✅"
  - "Microsoft. (2026, December 18). *Microsoft responds to AI advances with an accelerated post-quantum cryptography timeline*. **https://news.microsoft.com/microsoft-responds/2026-12-18/microsoft-responds-to-ai-advances-with-an-accelerated-post-quantum-cryptography-timeline** ✅"
  - "Amazon Web Services. (2026). *ACME certificate automation* - ECDSA P-256 certificate support is ending. **https://docs.aws.amazon.com/acm/latest/userguide/acm-acme.html** ✅"
  - "Google Trust Services. (2026, December). *December 2026 - Issuing CA defaults and cryptographic updates*. **https://developers.google.com/public-key-infrastructure/updates/december2026-issuing-ca-defaults** ✅ - *retrieved 2026-12-21; states GTS will revoke all P-256 intermediates on or before March 15, 2027.*"
  - "LatticeScore. (n.d.). *Free post-quantum endpoint check*. **https://latticescore.com/check/** ✅"
  - "CheckPostQuantum. (n.d.). *Post-quantum TLS checker*. **https://checkpostquantum.com/** ✅"
  - "PQC Toolbox. (n.d.). *Website PQC & TLS checker*. **https://pqctoolbox.com/** ✅"

---
Advisory: **Priority Healthcare IT Security Changes for 2027: AI-Driven Certificate and TLS Updates to Quantum-Resistant Cryptography**

**Status:** For Public Distribution \
**Date:** December 21, 2026

**Subject: Replace P-256 certificate chains before February 23, 2027; target hybrid TLS 1.3 deployment by end of Q1 2027; and prepare for post-quantum certificates by end of 2027**

Dear colleagues in healthcare information technology (IT),

**Executive summary:** Recent news about artificial intelligence and cryptography sounds concerning, but no widely used encryption method has been publicly shown to be broken, and no organization needs to replace its systems overnight. **The right posture is urgency without panic:** begin promptly and work toward a specific schedule, but do not replace systems overnight or make untested changes that could disrupt patient care. The sensible response is to find out exactly where encryption is used, cost the move to newer hybrid methods that combine today's encryption with post-quantum encryption, acquire new certificates and update servers by the end of February and clients by the end of March while keeping systems flexible enough to change encryption methods quickly if advice changes. That work protects patient records with long lifetimes, without disrupting care. The hard external dates are set by the vendors: Windows stops trusting P-256 roots on February 23, 2027, and Chrome and Edge stop trusting any P-256 certification authority (CA) key on March 15, 2027.{{< sub >}}1,2{{< /sub >}} The immediate driver of this activity is an undisclosed weakness or other vulnerability in "classic" (non-quantum safe) public key cryptography. The specific weakness or algorithm has not been disclosed. But observing unprecedented rapid specific actions taken by most organizations briefed on this vulnerability can inform us. Mozilla has said it understands the advance to be in classical cryptanalysis (ordinary computers, not quantum ones) of at least one widely deployed public-key system.{{< sub >}}3{{< /sub >}} The government's stated assessment is that the advances "do not present an immediate and widespread threat."{{< sub >}}4{{< /sub >}} The actions of the major root programs are informative: Chrome, Microsoft, Apple and Mozilla have all set dates in Q1 2027 to stop trusting P-256 CA keys, and are working toward post-quantum certificates during 2027.{{< sub >}}1,2,3,5{{< /sub >}}

On December 2, 2026, the U.S. government stated that AI companies had disclosed discoveries affecting current cryptography in broad usage urging accelerated movement to post-quantum cryptography.{{< sub >}}4{{< /sub >}} The announcements were highly technical yet concerningly non-specific causing significant uncertainty and community concern.

I've drafted this advisory to offer a simple and sound path forward for healthcare organizations, given what is currently known and implied by these recent AI-driven cryptography activities. Please share this advisory with others as is indicated.

{{< lightbox src="/uploads/2026/p256-ca-actions-by-date.png" alt="Figure: P-256 CA actions by date - issuance stops, exceptions, and distrust deadlines (as of December 19, 2026)" id="fig-p256" >}}

*Figure: P-256 CA actions by date - issuance stops, exceptions, and distrust deadlines (as of December 19, 2026). Chart created by the author with the assistance of Meta Muse AI. (Click to enlarge)*

## My working conclusions (Bottom Line Up Front)

1. **I strongly suspect P-256 is weaker than previously understood.** This is my hypothesis, but evidence is accumulating to support this hypothesis. Vendor concrete actions, the New York Times report of a credible leak (see below){{< sub >}}6{{< /sub >}}, and consistency with long-standing National Security Agency (NSA) policy{{< sub >}}7{{< /sub >}} all support this hypothesis. I'm currently not aware of any evidence contradicting my hypothesis. Only time will tell, unfortunately. And if P-256 turns out not to be broken, the migrations the vendors have already begun still leave systems on stronger, more modern cryptography - a benefit either way.
2. **Inventory use of cryptography by January 31, 2027.** Vendors are rapidly setting dates they will "distrust" algorithms using P-256. See the below table and the above figure for details accurate as of the date of publication. *(See Goal 1.)*
3. **Remediate affected certificate chains before February 23, 2027.** Work with your CAs and hosting providers to replace affected chains before the earliest applicable vendor or CA deadline. Microsoft plans to remove trust in P-256 roots in its Trusted Root Program for Windows on February 23, 2027.{{< sub >}}1{{< /sub >}} Chrome plans to reject publicly trusted Transport Layer Security (TLS) chains containing a P-256 CA key on March 15, 2027; Microsoft Edge (including WebView2 apps), Firefox and Apple plan similar changes by that date. Apple also requires CAs to stop issuing from P-256 CA keys on January 15, 2027, and Google Trust Services says it will revoke its P-256 intermediates on or before March 15.{{< sub >}}5,8{{< /sub >}} Chrome has reportedly said it may move its date earlier. Check whether your CA has an earlier deadline, and confirm that renewals no longer chain to a P-256 CA key: a 90-day certificate issued from a P-256 CA after December 15, 2026 will stop working before it expires. *(See Goal 1.)*
4. **Treat P-256 as a migration priority, while recognizing uncertainty.** Mozilla lists P-256, Curve25519 and RSA-2048 (Rivest-Shamir-Adleman) among weaker cryptosystems,{{< sub >}}3{{< /sub >}} and the root programs are acting against P-256 first. This is an inference from vendor actions, not a publicly confirmed finding. The undisclosed discovery has not been publicly attributed to P-256. *(See Goal 1.)*
5. **Target hybrid TLS 1.3 key establishment by March 31, 2027.** Configure and verify a supported hybrid group such as X25519MLKEM768 on prioritized connections, after compatibility and clinical-workflow testing. Document exceptions and monitor connections that fall back to classical key establishment. This date is a recommended operational target, not a stated vendor deadline. *(See Goal 2.)*
6. **Use stronger classical certificates where appropriate.** Consider P-384 or RSA of 3072 bits or more (the Commercial National Security Algorithm (CNSA) 1.0 options the browsers point to){{< sub >}}7{{< /sub >}} for certificate keys as an interim measure where supported and tested. The immediate requirement is a trusted, compatible certificate chain: changing the server's own leaf key to P-384 does not by itself fix a chain that still contains a P-256 CA key. These options are not post-quantum resistant.
7. **Advance post-quantum authentication during 2027.** Track, test, and deploy post-quantum certificates (Merkle Tree Certificates) or other supported authentication approaches where vendors and relying systems are ready. Maintain transition plans for systems that are not yet compatible.

Hybrid TLS 1.3 key establishment (X25519MLKEM768) is already widely supported and should be adopted during Q1 2027. Hybrid exchange is designed to add protection against quantum attacks on key establishment. P-384 can be a useful interim classical option for certificates or TLS 1.3 key establishment where appropriate and supported, but it is not post-quantum resistant. Hybrid key establishment and certificate modernization address different risks and should proceed in parallel.

Healthcare organizations should take a practical, phased approach to post-quantum cryptography. The immediate priority is to protect sensitive information in transit using technology already available in many modern systems, while preserving patient safety and continuity of care.

**The January 31 inventory and March 31 hybrid TLS dates are recommended operational targets, not stated federal deadlines.** The certificate-chain dates in item 1 are vendor deadlines. Systems that cannot safely meet them should have documented exceptions and remediation plans.

A New York Times article published on December 9th, 2026, "How an Encryption Breakthrough by A.I. Ignited a Race to Protect the Internet" (paywalled at https://www.nytimes.com/2026/12/09/us/anthropic-ai-encryption-internet-security.htm{{< sub >}}6{{< /sub >}}), indicating that a credible leak has now occurred regarding the initial disclosure meeting between Anthropic and the NSA and other government agencies. Anthropic apparently disclosed that cracking a "weaker version of ECC" [elliptic-curve cryptography (ECC)] was now feasible for a budget ranging from several hundred million to several billion dollars.{{< sub >}}6{{< /sub >}} This innovation came from an unreleased Anthropic model. OpenAI largely replicated the finding in November, 2026. Both labs warned that "American labs are not the only research labs". NSA apparently asked both labs to restrict similar work in various ways. This leak did not establish which EC algorithm(s) is(are) at risk. Another significant gap in this leak is, does this mean the cost is billions of dollars to crack a single EC key or billions of dollars to crack all EC keys? (Some discrete-log attacks have a large one-time cost for each curve, after which cracking individual keys is relatively inexpensive (see the 2015 "Logjam" number field sieve algorithm attack for an example{{< sub >}}9{{< /sub >}}). The former implies risks to targeted communities, such as all certs by a given CA's intermediate certificate, or all software signed by given vendor. The latter implies risks to all cryptography using impacted ECC.

## Why act now?

Patient records and other healthcare information may remain sensitive for decades. An adversary could capture encrypted traffic today and retain it in the hope of decrypting it later, whether through advances in classical cryptanalysis or with a future quantum computer. This is known as **harvest now, decrypt later**. A weakness in a signature key is a different risk: it could allow impersonation which is the risk the P-256 CA changes address.

Hybrid post-quantum key establishment combines a conventional method with a post-quantum method. It is designed to protect the confidentiality of a connection even if one component is later broken, subject to the security of the other component and correct implementation.

Google (Chrome), Microsoft, Apple and Mozilla have announced plans to stop trusting certificate chains that contain a P-256 CA key during Q1 2027.{{< sub >}}1,2,3,5{{< /sub >}} This will likely impact consumer healthcare applications such as patient portals and certificate-exchange automated application programming interfaces (APIs) and interfaces, as well as applications and devices that pin a CA's intermediate certificate.

**Upgrading protects future connections; it cannot retroactively protect traffic already captured.**

## Goal 1. Create a cryptographic inventory by the end of January 2027

By **January 31, 2027**, create an inventory of all systems using cryptography, starting with internet-facing systems and including clinical and administrative applications, medical devices, network equipment, cloud services, certificates, and vendor-managed systems.

Check public-facing certificate chains first, without waiting for the full inventory, including CA intermediates and roots. Work with CAs, hosting providers, and vendors to replace affected chains before the earliest applicable platform or CA deadline. Verify the replacement chain and automated renewals. Include services that rely on Windows certificate validation (February 23), secure email certificates, and any application or device that pins an intermediate.

For each system, document its owner, purpose, cryptographic methods, dependencies, and the sensitivity of the information it protects. Identify gaps that require vendor assistance or further investigation, estimate any costs, and use the inventory to prioritize the steps below.

## Goal 2. Deploy hybrid TLS 1.3 by the end of Q1 2027

By **March 31, 2027**, enable and verify hybrid TLS 1.3 key establishment on supported, organization-controlled services and managed clients, prioritizing internet-facing and other high-risk connections carrying sensitive patient information. For vendor-controlled and unsupported connections, document status, ownership, and remediation plans.

Prioritize patient portals, external APIs, cloud connections, and other paths carrying sensitive, long-lived information. A widely supported example is **`X25519MLKEM768`**, which combines classical X25519 with post-quantum ML-KEM-768 (Module-Lattice-Based Key-Encapsulation Mechanism).{{< sub >}}10{{< /sub >}}

Implementation should include:

- **Inventory and prioritize:** Identify the services, clients, vendors, and connections that handle sensitive data.
- **Test and deploy:** Enable hybrid TLS 1.3 where the relevant products support it, after testing compatibility, performance, clinical workflows, and rollback procedures.
- **Verify actual use:** Confirm that connections negotiate a hybrid key-exchange group. TLS 1.3 alone does not establish post-quantum protection.
- **Check each connection segment:** Protection between a user and a gateway does not automatically protect the connection from that gateway to an application or database.
- **Manage fallback and exceptions:** Monitor connections that continue to use classical cryptography. Assign owners, safeguards, review dates, and remediation plans where hybrid support is unavailable or cannot yet be enabled safely.

Existing, otherwise acceptable RSA or elliptic-curve certificates **do not necessarily need to be replaced before hybrid key establishment can be deployed**. "Otherwise acceptable" excludes chains containing a P-256 CA key (see Goal 1). Note also that Mozilla groups RSA-2048 with the weaker options and Let's Encrypt now recommends 3072-bit RSA.{{< sub >}}3,11{{< /sub >}} Continue to manage certificates against applicable security requirements and verified vendor deadlines.

## Goal 3. Track and deploy post-quantum certificates during 2027

During 2027, organizations should:

- Inventory certificate authorities, certificate-dependent applications, trust stores, and key-management systems.
- Ask vendors which products and connection types support post-quantum certificates, including Merkle Tree Certificates, and when support is planned.
- Test certificate issuance, validation, renewal, and interoperability.
- **Deploy post-quantum certificates where supported, tested, and appropriate**, beginning with suitable controlled environments.
- Maintain existing certificate management and a transition plan for systems that are not yet compatible.

**Do not assume that all browsers, certificate authorities, devices, and applications will support the same post-quantum certificate approach during 2027.** Avoid changes that would interrupt clinical services or break trusted connections.

## Goal 4. Make systems crypto-agile

**Crypto-agility means being able to change cryptographic algorithms, keys, certificates, and configurations without replacing entire systems or disrupting care.**

Organizations should:

- Maintain an inventory of cryptographic dependencies and responsible owners.
- Favor supported products that can be updated and configured as standards evolve.
- Include post-quantum support, update pathways, and vendor timelines in procurement and renewal discussions.
- Test changes and maintain rollback plans, especially for clinical systems and medical devices.
- Track exceptions through the organization's security and clinical-risk processes.

## Goal 5. Monitor authoritative guidance and vendor support

Assign responsibility for reviewing updated cryptographic guidance, product support, and migration timelines. Relevant sources include:

- The NSA advisory and the joint U.S. government statement of December 2, 2026.{{< sub >}}4,12,13{{< /sub >}}
- Root program and browser announcements from Chrome, Microsoft (Trusted Root Program and Edge), Apple and Mozilla.{{< sub >}}1,2,3,5{{< /sub >}}
- [NIST IR 8547: Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/final) for NIST's transition guidance.{{< sub >}}14{{< /sub >}}
- [NIST FIPS 203: ML-KEM](https://csrc.nist.gov/pubs/fips/203/final) for the post-quantum key-encapsulation standard.{{< sub >}}15{{< /sub >}}
- [NIST FIPS 204: ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) for the post-quantum Module-Lattice-Based Digital Signature Algorithm (ML-DSA) standard.{{< sub >}}16{{< /sub >}}
- [Cloudflare's post-quantum cryptography (PQC) software-support reference](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/) for an overview of support across selected browsers, libraries, and servers.{{< sub >}}17{{< /sub >}}
- Cloud Security Alliance statements on this topic esp: [https://labs.cloudsecurityalliance.org/research/csa-research-note-chrome-p256-ca-distrust-pki-dependency-202](https://labs.cloudsecurityalliance.org/research/csa-research-note-chrome-p256-ca-distrust-pki-dependency-202){{< sub >}}18{{< /sub >}} and [https://cloudsecurityalliance.org/pqc-cisos](https://cloudsecurityalliance.org/pqc-cisos){{< sub >}}19{{< /sub >}} and [https://cloudsecurityalliance.org/blog/2026/12/18/nspm-19-accelerating-cybersecurity-in-the-era-of-super-intelligence](https://cloudsecurityalliance.org/blog/2026/12/18/nspm-19-accelerating-cybersecurity-in-the-era-of-super-intelligence){{< sub >}}20{{< /sub >}}
- Confirm details with each relevant product's vendor.

Also monitor applicable federal agency guidance, certificate authority announcements, and notices from the vendors responsible for your clinical systems, operating systems, browsers, gateways, and medical devices.

## Bottom line

Begin the transition now in a measured manner. Replace affected certificate chains before February 23, 2027, complete an inventory by the end of January 2027, target hybrid TLS 1.3 on supported systems by the end of Q1 2027, move certificate keys to P-384 or RSA 3072+ where supported, advance post-quantum certificates throughout 2027 as support permits, and keep systems flexible enough to respond to new guidance without compromising patient care.

Sincerely, \
**Eric Heflin,**

**Heflin Consultancy LLC**

**Vendor Timelines**

| **Date** | **Who** | **Action** | **Source** |
| --- | --- | --- | --- |
| Dec 3, 2026 | Let's Encrypt | No P-256 CA keys to retire: its Elliptic Curve Digital Signature Algorithm (ECDSA) roots and intermediates already use P-384. Recommends Automatic Certificate Management Environment (ACME) clients default to P-384 leaf keys and RSA-3072; RSA intermediates are still 2048-bit and may move to 3072/4096, no date. Aiming for post-quantum Merkle Tree Certificates generally available in early February 2027. | Let's Encrypt, Josh Aas, Dec 3, 2026 (letsencrypt.org/2026/12/03/crypto-algorithms.html){{< sub >}}11{{< /sub >}} |
| Dec 9, 2026 | DigiCert | Removes P-256 overrides from its own issuance. Its Apple external sub-CAs still issue, with no stop date published (its Amazon external sub-CAs are covered by Amazon's plan below). | DigiCert plan/burndown table, Mozilla Bugzilla bug 2104140, Dec 2026{{< sub >}}21{{< /sub >}} |
| Dec 9, 2026 | Oracle | Not a public CA owner in Chrome's P-256 list. Announces accelerated post-quantum plans across Oracle Cloud Infrastructure (OCI), Java, Oracle Linux, and Database, with no CA-specific date; OCI Certificates (private CAs) still offers ECDSA P-256 leaf keys alongside P-384. | Oracle Security blog, Dec 9, 2026 (blogs.oracle.com/security); Oracle OCI Certificates documentation (docs.oracle.com){{< sub >}}22{{< /sub >}} |
| Dec 10, 2026 | Google (Android) | Android is working to follow similar timelines to Chrome's March 15, 2027 P-256 CA distrust, so apps and backends transition smoothly; no separate firm Android date announced. | Google Security blog, Dec 10, 2026 (blog.google/security/post-quantum-security-on-android){{< sub >}}23{{< /sub >}} |
| Dec 10, 2026 | Apple; Mozilla | Apple bars signing any new subordinate CA certificate with a P-256 key, effective immediately. Mozilla announces Firefox will stop accepting P-256 CA chains on Mar 15, 2027. | Apple Root Program Policy v2.1, effective Dec 10, 2026, §1.7.1 (github.com/apple/apple-root-program); Mozilla dev-security-policy, Ben Wilson, Dec 10, 2026{{< sub >}}5,24{{< /sub >}} |
| Dec 11, 2026 | Amazon; Cloudflare | Amazon's N2 intermediate stops (its customer notice also mentions December 17 in one place). Cloudflare announces reissue of 100M+ managed certificates, chain and leaf key, P-256 to P-384. | Amazon plan table incl. AWS Certificate Manager (ACM) customer notice, Mozilla Bugzilla bug 2104139; Cloudflare blog, Dec 11, 2026 (blog.cloudflare.com/pq-your-domain){{< sub >}}25,26{{< /sub >}} |
| Week of Dec 14, 2026 | Sectigo; SSL.com | Sectigo migrates ECC issuance to P-384 (Apple external sub-CA excepted; emergency P-256 resumption before Jan 15 reserved). SSL.com plans to move Cloudflare ECC issuance to new P-384 CAs that week. | Sectigo plan/burndown tables, Mozilla Bugzilla bug 2104145; SSL.com plan/burndown tables, bug 2104147{{< sub >}}27,28{{< /sub >}} |
| Dec 15, 2026 | eHealth Exchange; Carequality; TEFCA (Trusted Exchange Framework and Common Agreement; Sequoia Project, Recognized Coordinating Entity) | No P-256 or post-quantum statement found as of Dec 15, 2026. Gateway certificates are issued by EMR Direct and MaxMD under the DirectTrust-operated Sequoia Initiatives Trust Bundle; browser distrust dates do not by themselves change that bundle. | DirectTrust / Sequoia Initiatives Trust Bundle documentation; search of eHealth Exchange, Carequality, and Sequoia Project (TEFCA Recognized Coordinating Entity) publications, Dec 15, 2026 - no statement found |
| Dec 15, 2026 | EMR Direct; MaxMD (Sequoia Initiatives Trust Bundle CAs) | No P-256 or post-quantum migration statement or date found as of Dec 15, 2026. | EMR Direct and MaxMD publications; search Dec 15, 2026 - no statement found |
| Dec 15, 2026 | DirectTrust | No P-256 statement; draft 2027 accreditation criteria (Sep 2026) add post-quantum requirements, and a 2027 Post-Quantum Cryptography Readiness Task Force is planned. No P-256 date. | DirectTrust accreditation criteria announcement, Sep 21, 2026; DirectTrust year-end post, Dec 2026; search Dec 15, 2026 - no P-256 statement found |
| Dec 15, 2026 | Google Trust Services | New P-384 intermediates WE6-WE10 issued; new default chains expected active across production by Dec 21, 2026 (announced Dec 16; its Dec 14 table said about Dec 18). P-256 issuance continues into January. | Google Trust Services plan/burndown tables, Mozilla Bugzilla bug 2104141; Google Trust Services, "New Default Certificate Chains for ECDSA and RSA," Dec 16, 2026 (developers.google.com/public-key-infrastructure/updates/december2026-default-chains){{< sub >}}8,29{{< /sub >}} |
| Dec 16, 2026 | Sectigo | Opens early access to post-quantum certificates: PQC Labs sandbox, private ML-DSA certificate testing in Sectigo Certificate Manager, and selected-customer domain validation (DV)-only ML-DSA evaluation in Microsoft's PQC pilot program. Sectigo Quantum Ready (cryptographic discovery) in early access, general availability early 2027. | Sectigo announcement, Dec 16, 2026 (sectigo.com/resource-library/sectigo-helps-accelerate-pqc-readiness-for-all){{< sub >}}30{{< /sub >}} |
| Dec 18, 2026 | Microsoft | Moves its target for transitioning critical products and services to hybrid post-quantum cryptography from 2029 to the end of 2027, citing frontier-AI findings; fuller roadmap promised late January 2027. Product-migration target, not a CA or distrust date. | Microsoft, "Microsoft responds to AI advances with an accelerated post-quantum cryptography timeline," Dec 18, 2026 (news.microsoft.com/microsoft-responds){{< sub >}}31{{< /sub >}} |
| Jan 1, 2027 | Mozilla / affected CAs | Fortnightly CA progress reports to Mozilla begin. | Mozilla dev-security-policy, Ben Wilson, Dec 10, 2026{{< sub >}}24{{< /sub >}} |
| Jan 6, 2027 | Amazon (ACM) | Stops P-256 issuance and rejects P-256 ACME requests. | Amazon plan table, Mozilla Bugzilla bug 2104139{{< sub >}}25,32{{< /sub >}} |
| Jan 11-14, 2027 | Google Trust Services | Stops P-256 issuance (plan says Jan 11; its table says Jan 14). 60-day validity cap means none outlive Mar 15. | Google Trust Services plan/burndown tables, Mozilla Bugzilla bug 2104141{{< sub >}}8,33{{< /sub >}} |
| Jan 15, 2027 | Apple; Cloudflare | Apple bars CAs from signing subscriber certificates or precertificates with a P-256 key. Cloudflare plans to finish its P-384 reissue by then. | Apple Root Program Policy v2.1, §1.7.1; Cloudflare blog, Dec 11, 2026{{< sub >}}5,26{{< /sub >}} |
| Feb 2027 (target) | Sectigo | General availability of post-quantum Merkle Tree Certificates targeted for February 2027, subject to Google Chrome approval. | Sectigo announcement, Dec 16, 2026 (sectigo.com/resource-library/sectigo-helps-accelerate-pqc-readiness-for-all){{< sub >}}30{{< /sub >}} |
| Feb 3, 2027 | Amazon (ACM) | Begins force-reissuing existing ACM P-256 certificates as P-384. | Amazon plan table, Mozilla Bugzilla bug 2104139{{< sub >}}25,32{{< /sub >}} |
| Feb 23, 2027 | Microsoft Windows | Distrusts ECDSA P-256 root certificates. | Microsoft Trusted Root Program announcement, "Microsoft to Remove Trust in ECDSA P-256 Root Certificates," Dec 4, 2026{{< sub >}}1{{< /sub >}} |
| Mar 15, 2027 | Chrome; Edge; Firefox; Apple | All four block P-256 CA keys/chains (Chrome and Edge state this as their plan) - Chrome, Edge, and Firefox for TLS, Apple for every trust purpose. Leaf P-256 keys are not the trigger. | Chrome Root Program announcement, Common CA Database (CCADB) public list, Dec 2026; Microsoft Edge blog, Dec 4, 2026; Mozilla dev-security-policy, Dec 10, 2026; Apple Root Program Policy v2.1, §1.7.1{{< sub >}}1,2,5,24{{< /sub >}} |
| End of 2027 (target) | Microsoft | Critical products and services transitioned to hybrid post-quantum cryptography (target moved Dec 18, 2026 from 2029). | Microsoft, Dec 18, 2026 (news.microsoft.com/microsoft-responds){{< sub >}}31{{< /sub >}} |

**Resources: These are third-party services, listed for convenience and not endorsed. Confirm your organization permits submitting endpoints to them.** These can be used to assess if a given endpoint is using Post Quantum or vulnerable groupings.

| **Service** | **URL** | **TLS Key Establishment Checks** | **Certificate Checks** |
| :--- | :--- | :--- | :--- |
| LatticeScore{{< sub >}}34{{< /sub >}} | [https://latticescore.com/check/](https://latticescore.com/check/) | Tests whether the endpoint completes an `X25519MLKEM768` handshake; checks TLS versions. | Reports key types for the server certificate and CA certificates in the presented chain, including P-256 CA keys. |
| CheckPostQuantum{{< sub >}}35{{< /sub >}} | [https://checkpostquantum.com/](https://checkpostquantum.com/) | Tests multiple ML-KEM hybrid groups and distinguishes supported from preferred under its browser-like probe. | Reports certificate information alongside the TLS results. |
| PQC Toolbox{{< sub >}}36{{< /sub >}} | [https://pqctoolbox.com/](https://pqctoolbox.com/) | Uses modern-client and hybrid-only probes; also checks selected legacy TLS settings. | Reports certificate-chain evidence; separates certificate signing from handshake signing; JavaScript Object Notation (JSON) download. |

---

## Endnotes

{{< endnotes >}}
