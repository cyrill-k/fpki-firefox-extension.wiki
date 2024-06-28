Welcome to the fpki-firefox-extension wiki!

# Introduction
First we'll give a simple explanation of the core concepts of this extension and then a more in-depth explanation for a more technical audience:

## Explanation (simple)
Today most website visits are secure, which is often indicated by a lock icon next to the website name at the top of the browser.
This security comes from the actions of several trusted third parties called certificate authorities (CAs), which protect each website.
However, this list of CAs is bundled together with the browser and cannot easily be modified if the user disagrees with whom is trusted and whom is not trusted.

The flexible public key infrastructure (F-PKI) browser extension allows the user to specify that some CAs are trusted more than others by assigning each CA a trust level.
These trust levels can be individual to each user and are referred to as the user's *trust preference*.
The extension ensures that if a website is protected by a more highly trusted CA then no less trusted CA can impersonate the website.
In essence, the extension ensures that websites protected by highly trusted CAs cannot be attacked by less trusted CAs.

## Explanation (extended)
Today most websites are secured through the web PKI (using HTTPS), which is based on trusted third parties called certificate authorities (CAs).
CAs issue statements (using cryptographic signatures), called certificates, to website owners, which are used to prove to the user that the connection is established with the legitimate website.
The security lies in the fact that a CA should **only** give such certificates to the legitimate website owner, because then other entities, e.g., hackers, don't have a certificate and cannot impersonate the website.
Each browser has a pre-installed list of acceptable CAs, containing hundreds of entries.
The user can modify this list by adding CAs, but this comes with the risk that the newly added CA can issue certificates to impersonate **any** website, and by removing CAs, but this comes with the risk that some websites may not be able to use their certificates anymore and the user is forced to fallback to use a non-secure connection.

The flexible public key infrastructure (F-PKI) browser extension allows users to specify the level of trust they place in each CA.
Before accepting a certificate presented by a website, the extension contacts the mapserver (a new entity introduced in F-PKI) and retrieves all certificates for this website.
If the certificate presented by the website has a higher (or the same) trust level than all other existing certificates for this domain, the extension shows a secure lock icon.
However, if there is an alternative certificate which is more highly trusted than the certificate presented by the website, the user is presented with a warning and can either ignore the warning and connect with the certificate issued by a less trusted CA or not visit the website.
This is called the legacy mode and can be used as of today.
The disadvantage is that it requires user interaction to decide if the presence of an alternative, more highly trusted, certificate is the sign of an attack or simply a particular certificate configuration by the website owner which appears like an attack.

To address this issue, the website owner can request a special policy statement (again using cryptographic signatures) from a CA, that specifies which certificates are valid for this website.
Henceforth, we refer to the policy statement as *policy* and the CA issuing policies as *PCA*.
The extension then retrieves all certificates and all policies from the mapserver, and if at least one policy from a trusted PCA exists, the extension switches to the policy mode.
In the policy mode, the extension selects the most highly trusted policies for the domain and checks if the certificate received from the website is valid according to these policies.
If it is valid, the extension shows a secure lock icon.
If it is not valid, the extension blocks the website with no option for the user to continue to the website, since the website owner explicitly disallowed the certificate which indicates an attack is happening.


# FAQ

## General
### What entities are relevant in FPKI?
The `certificate authorities (CAs)` that the user trusts (with varying degrees) are the most relevant entities for the users.
The `mapservers` which collect certificate and policy data are essential to get a complete global view of all existing relevant cryptographic statements for each domain.

### What is a Policy, and what is the goal?
A policy is created by a domain owner to restrict which certificates are valid for their domain.
The reason for using policies is to prevent false positives when detecting attacks.

Let's describe the problem of false positives using an example.
Assume there are three CAs X, Y, and Z.
A domain owner may use two certificates with different public keys from different CAs (X and Y) because the website is deployed on two CDN instances.
At the same time, an attacker obtains a bogus certificate from CA Z (either using a hijacking attack or because the attacker is colluding with CA Z).
Assume the user trusts CA X more than CA Y and Z.
If the user connects to the CDN instance using the certificate issued by CA Y, the user cannot distinguish this benign setting (using the certificate from CA Y, which is a legitimate for this CDN instance) from the setting where the attacker impersonates the domain (using the certificate from CA Z).
The user must thus make a decision based on the available information whether to connect to the website.
When using policies, this problem is mitigated because the domain owner can state that both CA X and Y are allowed to issue certificates for their domain.

### What is a (trust) preference, and what is the goal?
The trust preference describes which CA is assigned to which trust level.
The trust preferences for legacy and policy modes are separated since there might be CAs that only issue certificates or only issue policies.
The trust preference allows the user to create a personal trust settings by demoting less trusted and promoting more trusted CAs.

Note that a trust preference can be defined over one domain (e.g., bank.com) or for all domains (denoted with *).

### What can a rogue PCA do?
The impact of a rogue PCA depends on the respective user's trust in this PCA.
If this PCA is not highly trusted, no attacks are possible.
If a rogue PCA **is highly trusted by the user**, it could:
- issue policies that do not allow the legitimate certificate to be used anymore (DoS attack)
- issue policies that also allow an attacker's certificate to be used (impersonation attack)

Note that although these attacks are possible, they can be detected after they have occurred since cryptographic evidence of the attack is recorded.

### What attacks does F-PKI prevent?
F-PKI prevents attacks by less trusted CAs on domains protected by certificates issued by more highly trusted CAs.

### What attacks does F-PKI not prevent?
- F-PKI does not prevent attacks by a highly trusted CA (legacy mode) or PCA (policy mode), but makes the attacks detectable.
- F-PKI does not prevent attacks where at least a quorum of trusted mapservers hide conflicting certificates (i.e., colluding mapservers presenting a non-complete view of the global certificate/policy space). Note that the quorum, i.e., the number of necessary replies from trusted mapservers can be adjusted in the configuration.

### How does the browser receive the Policy?
The policy is fetched via the trusted mapserver(s) whenever the browser visits a domain.

### How does the browser receive the preference?
The preference is either set manually or imported into the extension via a json file.

### What does the map server do?
The mapserver returns all existing certificates and policies for a specific domain.

## Legacy Mode
### What is the legacy mode?
If no policy exists for a domain, the extension switches to the legacy mode.
In legacy mode, the user decides based on all existing certificates for this domain and the user's trust preference whether to accept or reject the certificate received during the TLS connection.
The advantage of legacy mode is that it can be used today, i.e., neither the CAs, CT log servers, nor web servers must be changed to adjusted.
The disadvantage is that the legacy validation is not 100% accurate and there can be false positives (i.e., spurious warnings), which must be handled by the user.

# Privacy and user data
## Data Access
The F-PKI extension requires access to the following types of data to function correctly:
1. Web Requests and Network Traffic:
* The extension monitors and intercepts web requests and responses. This includes URLs, HTTP headers, and network-related information such as requests IDs and timestamps.
* The extension does not inspect or access the contents of web pages.
2. Domain Information: 
* The extension extracts and uses all domain, sub-domain and third party domain names from URLs accessed by user to valide the proper connection is made.
3. Certificates:
* The extension retrieves and processes TLS/SSL certificates to verify the authenticity and security of nconnection.
4. Local Storage:
* The extension uses local storage to save configurations, logs, and cache certificates and policies.
## Data Sent to Mapserver
F-PKi sends the following data to external mapserver for policy validation and certificate verification processes.
1. Domain Names:
* The extension sends the main, subdomain and third-party domain names of all the websites accessed by the user to mapserver.
2. Request Identifiers (STC*)
* Each web request is assigned a unique request ID, which is sent to mapserver to track and validate the requests. As well as each web request to mapserver exposes the IP of the client.
3. Certificates:
* TLS/SSL certificates received from the websites are sent to mapserver.
4. Request timing and metrics:
* The extension may send performance metrics such as request initiation time, duration and resource loading times to mapserver.
## Potential Misuse by Adversaries
While the data sent to mapserver is essential for validating connections, it can potentially be misused by adversaries if not properly protected:
1. Tracking User Activity:
* If an adversary gains access to domain names and IP, they could potentially track or reconstruct the user's browsing activity.
2. Spoofing:
* If an adversary is able to spoof or impersonate a mapserver they could provide false validation results, compromising the additional security provided by this extension. It is important to note that the extension will never accept a TLS certificate that would not have been accepted by the browser, leading to strictly stronger security guarantees when using the extension. Even if all mapservers are spoofed by an adversary, in addition to losing the additional security guarantees provided by the extension, the adversary can only launch denial-of-service attacks, e.g., by intercepting and dropping mapserver responses.
## User Agreement
By installing and using the F-PKI extension you acknowledge and agree that certain data related to your web browsing activity will be processed by our external mapserver. This data processing is required for the extension to function properly. The data sent to the mapserver includes domain names, unique request identifiers, TLS/SSL certificates, IP and request performance metrics.
Be aware that while the extension takes measures to secure the data transmitted, including encryption and authentication protocols, there are inherent risks involved with any data transmission over the Internet. By using the extension you automatically consent to the collection, transmission, and processing of your data by the extension and map server as described above.