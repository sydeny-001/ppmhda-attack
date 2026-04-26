# PPM-HDA Vulnerability Demonstration

This repository contains a Java implementation of the **PPM-HDA** scheme (Han et al., IEEE TIFS 2016,PPM-HDA: Privacy-preserving and multifunctional health data aggregation with fault tolerance) and a practical attack demonstrating its critical privacy vulnerability. The attack shows that **any cloud server participating in the threshold decryption can obtain \(\hat{g}=g^p\) and subsequently decrypt any individual user's ciphertext using the bilinear pairing**, completely breaking the claimed privacy guarantee.

## 🔍 Vulnerability Overview

In the original PPM-HDA scheme, the threshold decryption process reveals \(\hat{g}=g^p\) to the coordinating server. With this value, an adversary can compute:

\[
e(C,\hat{g}) = e(g,\hat{g})^{m}
\]

for any individual ciphertext \(C = g^{m}h^{\theta r}\). Since the plaintext space is small (e.g., health data values 0–100), the adversary can recover \(m\) by brute-force enumeration of the discrete logarithm, or Pollard's lambda method. This attack requires no additional secret shares and invalidates the threshold security model.

## 📁 Code Description

- **`PPMHDAVulnerability.java`** – Main implementation:
  - System setup using JPBC Type A1 pairing (512-bit primes)
  - User encryption, aggregation, and threshold decryption (original scheme)
  - Attack simulation where a single cloud server:
    1. Obtains \(\hat{g}=g^p\) from a decryption session
    2. Intercepts a single user's ciphertext
    3. Uses bilinear pairing to recover the plaintext
  - Outputs correctness of the attack (expected vs. recovered plaintext)

## ⚙️ Requirements

- **Java 8 or higher**
- **JPBC library** (Java Pairing-Based Cryptography) – version 2.0.0
- JPBC native libraries (automatically loaded; if issues occur, set `java.library.path`)

## 📊 Expected Output

```javascript
===== SYSTEM INITIALIZATION =====
Generated composite order N = 98364436376411398470972099315582676526355041140217126809466882103971487588319065351527477342018696966184477199234015687856713868613525933026935477853014590009521603456121776386840840948835500530505882015610221759240627516413325719663737458753881778384443037548306632036191899545406874106426301746643584927687
p = 12443304517295232416011048260455601018118890313783601136894160952912730202338078833650252383298415933088241030211121257826780205027388352023940016231071373
q = 7905009174989845144336295596090907732154800464644029815829253106547139702684342324122167633180722950425980078324410818080784801541618619737417082479789219
Secret shares of p distributed to 5 cloud servers.

===== USER ENCRYPTION =====

===== AGGREGATION AT SOCIAL SPOT =====
Aggregated ciphertext (encrypted sum) = 12771590733248661847209232220274782819806309975149457417936049683747679744352517535251007596254272900263490110655788353514116799710767233136349806304274057954078237462467297794779846316901825029519840964629361209100357858946604770240173305291732156608322565648039061991168752705516320095497963299738229261409323,3174152949366838972265749692148969861675044997408704535473134429045375268289724585117070090697400728402148777349210115668075805549920979370128176719530389112904756061768624888990209875103502992969043562449526841105971871050654507319183568439305493849620373899296570845861802272218097675161670724262574615758662,0

===== THRESHOLD DECRYPTION (Correctness Check) =====
Expected sum = 48038
Decrypted sum = 48038
✓ Original scheme works correctly.

===== ATTACK: RECOVER INDIVIDUAL PLAINTEXT USING ĝ =====
Adversary obtains ĝ = g^p (e.g., from participating in decryption).
ĝ = 12816294813925808530634814762143376571689903877929184813068131316314918279516110427155042972844124926982176740038949007272830937734993073261860827788817082488044985447541591887069554730969599027756950630080564624563286581330857154598934443375197434389513550600891077396207865546152530388136071217799442612694043,1285672807567946152177722409230078919773745489122103924377146317214469188950790373280795439734481045550152192952432167448619476634659184490068511297904142233518777114196359904014175210245274169545545819829579200307576143841015758832045786653557882253226372647797971866259961552979204039652287315587455099843428,0
Target plaintext (user 1) = 86
Recovered by adversary = 86
Attack decryption time: 160 ms
✓ Attack successful: individual privacy is breached.

