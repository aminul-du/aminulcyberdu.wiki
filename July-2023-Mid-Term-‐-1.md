### **July 2023 Mid Term - 1**

**Question 3**

**a) How does a Next-generation firewall deep inspect TLS/SSL encrypted packets?**
A Next-generation firewall (NGFW) deep inspects encrypted packets by acting as a **Man-in-the-Middle (MITM) proxy**. It decrypts the traffic using its own certificate, inspects the plain text for threats, and then re-encrypts and forwards the traffic. This process allows the NGFW to enforce security policies and detect malware within encrypted streams.

**b) You have to design a Network Access Control. Please describe the key factors to consider. Also, suggest the Access Control Policy.**

  * **Key Factors:**
      * **Authentication:** Verify user/device identity (e.g., 802.1x).
      * **Authorization:** Grant permissions based on identity.
      * **Endpoint Compliance:** Check device health (e.g., antivirus status, patches).
      * **Guest Access:** Provide limited, segregated access for visitors.
  * **Access Control Policy:**
    1.  All devices must authenticate to access the network.
    2.  Corporate devices must meet security posture standards.
    3.  Non-compliant devices and guest devices will be placed in a restricted network segment (VLAN).

**c) You have to place the applications into the DMZ network and internal protected network. The selection of each application into a particular network requires well-justified reasoning. Also, provide a diagram with the required devices.**

  * **DMZ Network (Public-facing):**
      * Online retail stores, Supplier portals, Online payment systems, Online auction, Online Market Research Survey, Crowdfunding.
      * **Reasoning:** These applications must be accessible from the internet. Placing them in a DMZ isolates them from the internal network, so if they are compromised, the core business data is still protected.
  * **Internal Protected Network (Secure):**
      * Online Inventory, E-commerce Backend system.
      * **Reasoning:** These contain critical, sensitive business data and should not be publicly accessible. They are the heart of the business and must be behind the main firewall.
  * **Diagram:**
    ```
    (Internet)
        |
    (Router/Firewall 1)
        |
    +---(DMZ Network)---+
    |                   |
    (Public Apps)       (Firewall 2)
                            |
                        (Internal Protected Network)
                            |
                        (Internal Apps & Data)
    ```

**Question 4**

**a) "Confidential data can never be public." Agree or disagree, justify with examples.**
I **disagree**. Confidential data can become public due to security incidents like data breaches, accidental disclosure by employees, or malicious insider actions. The goal of security is to prevent this, but it is not an absolute guarantee.

**b) How can multi-factor authentication (MFA) enhance access security, and what are some common factors used in MFA?**
MFA enhances security by requiring two or more distinct factors for authentication. This means even if one factor (e.g., a password) is compromised, an attacker cannot gain access without the second factor.

  * **Common Factors:**
    1.  **Something you know:** Password, PIN.
    2.  **Something you have:** Mobile phone, physical token, smart card.
    3.  **Something you are:** Fingerprint, face ID.

**c) As an Information Security official, how many classification layers will you suggest to your organization? Explain with justification.**
I would suggest **3 to 4 classification layers**. This provides enough granularity to distinguish between different levels of data sensitivity without being so complex that employees find it difficult to use correctly. For example: Public, Internal Use, Confidential, and Restricted.

**d) How does COBIT 5 support organizations in aligning IT goals with business objectives and improving overall business performance?**
COBIT 5 aligns IT with business by translating stakeholder needs into actionable IT goals. It provides a structured framework for managing IT processes, ensuring that IT investments and operations directly support the organization's strategic objectives and enhance overall business performance.

**e) What are the primary types of backups, and how do they differ from each other?**

  * **Full Backup:** A complete copy of all data. It's slow and requires a lot of storage but is the fastest to restore.
  * **Incremental Backup:** Copies only data changed since the last backup (of any type). It's fast and space-efficient but has a complex and slow restoration process.
  * **Differential Backup:** Copies only data changed since the last full backup. It's a balance between the other two, with a faster restoration than incremental backups.

### **January 2024 Semester Final Examination (Batch 2)**

**Question 1**

**a) Can you provide examples of common challenges organizations may encounter when implementing the NIST Framework, and how can they address them?**

  * **Challenges:** Lack of budget and skilled staff; framework can seem too complex.
  * **Solutions:** Start with a phased approach focusing on high-priority risks; translate the framework into business terms to gain leadership buy-in; train existing staff.

**b) Explain the role of access control in information protection. Compare Role-Based Access Control (RBAC), Mandatory Access Control (MAC), and Discretionary Access Control (DAC).**

  * **Role:** Access control ensures only authorized users can access resources, protecting confidentiality, integrity, and availability.
  * **Comparison:**
      * **RBAC:** Permissions based on job function (role). Flexible and widely used.
      * **MAC:** Access based on security labels (clearance). Very rigid, used in military/government.
      * **DAC:** Resource owner grants permissions. Decentralized, flexible but less secure.

**c) Which is more important, data consistency or integrity? Justify your answer.**
**Integrity** is more important. Consistency is a state where data is the same across multiple systems. Integrity is the assurance that data is accurate and has not been tampered with. A system can be consistently corrupted, but it cannot be called secure. Integrity is the foundational security principle that consistency serves.

**d) What is the principle of least privilege? How does implementing least privilege enhance security?**
The principle of least privilege dictates that a user or process should have only the minimum access rights necessary to perform its job. It enhances security by limiting an attacker's lateral movement and potential damage if an account is compromised.

**Question 2**

**a) Describe the significance of each CIA triad component for information security.**

  * **Confidentiality:** Protects sensitive data from unauthorized disclosure. Significance: Prevents data leaks, protecting privacy and competitive advantage.
  * **Integrity:** Ensures data is accurate, complete, and trustworthy. Significance: Prevents fraud and ensures reliability of information.
  * **Availability:** Ensures systems and data are accessible to authorized users when needed. Significance: Ensures business continuity and service delivery.

**b) Talk about the ethical, legal, and regulatory issues surrounding the security of information infrastructure. Examine how the General Data Protection Regulation (GDPR) affects firms operating internationally.**

  * **Issues:** Ethical duty to protect user data; legal responsibility under laws like the CFAA; regulatory compliance (e.g., HIPAA).
  * **GDPR:** Affects any firm globally that processes data of EU citizens. Requires strict data protection measures, mandatory breach notifications within 72 hours, and grants data subjects new rights. Fines for non-compliance are severe.

**c) Discuss different encryption techniques and their applications in protecting data at rest, in transit, and in use across diverse digital environments.**

  * **Symmetric Encryption (e.g., AES):** Uses one key for encryption/decryption. Application: Data at rest (disk encryption) and bulk data in transit.
  * **Asymmetric Encryption (e.g., RSA):** Uses a public/private key pair. Application: Securing key exchange for data in transit and for digital signatures.
  * **Data in Use:** Most difficult. Protected by technologies like homomorphic encryption or hardware-based trusted execution environments.

**d) Discuss the significance of RTO and RPO in disaster recovery planning. How do RTO and RPO help organizations determine their tolerance for downtime and data loss, and what factors should be considered when establishing RTO and RPO values?**

  * **RTO (Recovery Time Objective):** Maximum tolerable downtime.
  * **RPO (Recovery Point Objective):** Maximum tolerable data loss.
  * **Significance:** They define an organization's tolerance for disruption. A low RTO/RPO indicates low tolerance, requiring significant investment in high-availability solutions. Factors include business impact, cost, and legal requirements.

**Question 3**

**a) Calculate the Annual Loss Expectancy (ALE) for DuckDuck Shoes Ltd. before and after the implementation of enhanced cybersecurity measures.**

  * **Formula:** $ALE = SLE \\times ARO$
  * **Before:** $300,000 \\times 0.25 = **$75,000**
  * **After:** $300,000 \\times 0.07 = **$21,000**

**b) Define SWOT Analysis and Cause and Effect Analysis (fishbone diagram) in the context of IT Risk Management. How can these tools be applied to identify and mitigate potential security threats?**

  * **SWOT:** Evaluates Strengths, Weaknesses, Opportunities, and Threats to identify internal vulnerabilities and external risks.
  * **Fishbone Diagram:** A visual tool to find the root causes of a security incident by brainstorming causes under categories like People, Process, and Technology. Both are used to prioritize and address risks.

**c) Define the concept of "zero-trust security" in the realm of cybersecurity strategies.**
Zero-trust security is a model based on the principle of "never trust, always verify." It assumes no user, device, or network is trusted by default, regardless of its location. All access requests must be authenticated and authorized.

**d) Define Quantitative Risk Assessment and explain how it differs from Qualitative Risk Assessment.**

  * **Quantitative:** Uses numerical values (e.g., dollars) to calculate risk, providing a data-driven, measurable outcome.
  * **Qualitative:** Uses descriptive terms (e.g., high, medium, low) based on expert judgment, useful for prioritizing risks without complex calculations.

**Question 4**

**a) What are the different types of data backup strategies, and how can they be implemented to ensure data integrity and availability in the event of a system failure or cyberattack?**
*(Duplicate of Q4(e) from the July 2023 exam)*

  * **Strategies:** Full, Incremental, Differential.
  * **Implementation:** Use the **3-2-1 rule** (3 copies, 2 media, 1 offsite), encrypt backups, and regularly test recovery processes.

**b) Explain disaster recovery planning (DRP) and business continuity planning (BCP). What distinguishes them?**

  * **DRP:** Focuses on restoring IT systems after a disaster.
  * **BCP:** A broader plan to keep the entire business running during and after a disaster.
  * **Distinction:** DRP is a subset of BCP. DRP is technical; BCP is business-focused.

**c) Examine how a RACI matrix is used in the development and application of DRP and BCP. In what ways does it define roles and responsibilities in times of disaster?**
A RACI matrix (Responsible, Accountable, Consulted, Informed) clarifies who does what during a disaster. It prevents confusion and delays by assigning specific roles for each task in the recovery and continuity plans.

**d) Discuss the role of risk matrices in Qualitative Risk Assessment and how can a risk matrix aid an IT company in visualizing and prioritizing risks based on their impact and likelihood?**
A risk matrix plots risks on a grid based on their likelihood and impact. It helps an IT company visualize the risk landscape, prioritize high-risk items (e.g., "High Impact, High Likelihood" risks), and focus resources on the most critical threats.

**Question 5**

**a) Explain how the COBIT framework can be used to improve risk management practices within an organization. Provide specific examples of how COBIT principles can be applied to identify and manage risks.**
*(Duplicate of Q2(a) from the July 2024 exam)*
COBIT provides a structured approach and control objectives to align IT risk management with business goals. Example: Using the "Manage Security" domain to identify and implement controls for a data breach risk.

**b) Explain the importance of data classification and sensitivity. How can an organization classify its data to ensure appropriate protection?**
Data classification is crucial for applying appropriate security controls. It allows organizations to prioritize protection for the most sensitive data. Organizations can classify data by defining a policy with clear levels (e.g., Confidential, Internal), assigning data owners, and using technology to enforce the policy.

**c) What type of cybersecurity threat does Maya pose? Furthermore, what proactive measures can organizations implement to identify and mitigate such threats, safeguarding their cybersecurity defenses?**
Maya poses an **insider threat**. Proactive measures include:

  * User Behavior Analytics (UBA) to detect anomalies.
  * Data Loss Prevention (DLP) to prevent data exfiltration.
  * Enforcing the principle of least privilege.
  * Separation of duties.

**d) Write down the differences between information security and cybersecurity.**

  * **Cybersecurity:** Protects digital assets (computers, networks) from cyber threats.
  * **Information Security:** A broader discipline protecting all information assets (digital, physical, verbal) from all threats.

**Question 6**

**a) Describe how the Bell-LaPadula security model works in terms of its three fundamental rules.**
*(Duplicate of Q1(a) from the July 2024 exam)*
Bell-LaPadula is a confidentiality model based on:

1.  **Simple Security Property:** No read up.
2.  \***-property:** No write down.
3.  **Discretionary Security Property:** Access based on an access matrix.

**b) Consider a user with a Top-Secret security clearance who attempts to read a file marked as Secret. Provide a brief analysis of this situation based on the Bell-LaPadula model, including the potential implications and actions that should be taken.**
*(Duplicate of Q1(b) from the July 2024 exam)*
The system **allows** this action. The user has a higher clearance than the file's classification, so it's a "read down" operation which is permitted to maintain confidentiality.

**c) Consider a user with a Secret security clearance who attempts to write to a file marked as Top-Secret. Analyze this situation based on the Bell-LaPadula model, outlining the potential implications and recommended actions.**
*(Duplicate of Q6(c) from the July 2024 exam)*
The system **denies** this action. The user has a lower clearance than the file. Writing "up" is prohibited to maintain the integrity of the higher-classified information and prevent unauthorized data flow.

**d) Which principle among the CIA triad is the Bell-LaPadula model associated with the most?**
**Confidentiality.**

**Question 7**

**a) What are the potential sources of information that threat actors might use to gather intelligence about the financial institution?**
Threat actors use **Open-Source Intelligence (OSINT)** from public sources like websites, social media (e.g., LinkedIn), and domain name records. They also use social engineering to gather information directly from employees.

**b) How can the financial institution detect and respond to unauthorized installations of malware or backdoors?**

  * **Detection:** Use EDR (Endpoint Detection and Response) and IDS (Intrusion Detection Systems) to monitor for suspicious activity and network traffic.
  * **Response:** Immediately **isolate** the affected device, perform a forensic analysis, and rebuild the system from a clean image.

**c) What are some common delivery methods used by threat actors to deliver malicious payloads?**
Common methods include **phishing emails** with malicious attachments or links, compromised websites (drive-by downloads), and using removable media like infected USB drives.

**d) Based on the Cyber Kill Chain model, what proactive measures can the financial institution take to enhance its overall security posture?**
The institution can take proactive measures at each stage:

  * **Recon:** Limit public information.
  * **Weaponization:** Use email filtering and security gateways.
  * **Delivery:** Implement firewalls and web filters.
  * **Exploitation:** Patch and update systems regularly.
  * **Installation:** Deploy EDR and application whitelisting.
  * **C\&C:** Monitor network traffic for suspicious outbound connections.
  * **Actions:** Use Data Loss Prevention (DLP) and network segmentation.