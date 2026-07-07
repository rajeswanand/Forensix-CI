# Forensix-CI: Embedding Forensic Readiness in Agile and DevOps Environments

🚀 **MSc Dissertation Project | Distinction | Newcastle University**[cite: 1, 4]

Forensix-CI is a lightweight framework designed to integrate digital forensic readiness natively into continuous integration and continuous deployment (CI/CD) pipelines[cite: 4]. Ephemeral cloud-native and containerized build systems often overwrite or delete build logs, container states, and critical deployment metadata, complicating post-incident investigations[cite: 4]. Forensix-CI solves this problem by executing proactive evidence collection, immutable cryptographic ledgering, and secure automated archiving directly within the Jenkins pipeline runtime[cite: 4].

Developed using **Design Science Research (DSR)** principles, this tool enforces strict chain-of-custody tracking while maintaining the high velocity expected of modern software delivery systems[cite: 4].

---

## 🛠️ System Architecture & Workflow

The framework operates via a modular, 10-stage declarative Jenkins pipeline[cite: 3]. Each stage functions as an isolated forensic checkpoint[cite: 4]:

*   **Initialize:** Generates the dedicated workspace directory structure (`forensic_evidence/`) and establishes strict build execution timestamps[cite: 3].
*   **Generate ECDSA Keys:** Utilizes OpenSSL to securely produce an elliptic curve key pair (`prime256v1`) for digital signing and validation[cite: 3].
*   **Hash Log and Chain:** Calculates the SHA-256 digest of the pipeline build log (`sample_log.log`) and chains it to an incremental cryptographic ledger (`log_hash_chain.txt`) to maintain historical forward-integrity[cite: 3, 4].
*   **Tamper Detection:** Performs automated runtime validation by comparing the active log file signature against the ledger's historic tail, generating a standalone `tamper_log.txt` if any discrepancy is detected[cite: 3].
*   **Sign Log:** Leverages the isolated private ECDSA key to generate an immutable cryptographic signature (`log.sig`) over the processed logs[cite: 3, 4].
*   **Verify Signature:** Employs a public-key cryptographic challenge block to enforce strict non-repudiation, utilizing a fail-fast strategy that halts execution upon failure[cite: 3, 4].
*   **Preserve Evidence:** Packages the verified log entries, hash chains, public keys, and signatures into a tarball before executing **AES-256-CBC encryption** backed by PBKDF2 salt stretching, managed securely via Jenkins credential references (`encrypt-pass`)[cite: 3, 4].
*   **Capture System Metrics:** Takes an infrastructure snapshot capturing point-in-time system load details, checking disk boundaries (`df -h`) and system resource statistics (`top`)[cite: 3].
*   **Generate Evidence Report:** Synthesizes pipeline triggers, build numbers, tamper discovery logs, cryptographic proofs, and metadata into a comprehensive audit report (`evidence_report.txt`)[cite: 3].
*   **Generate Dashboard:** Dynamically builds an asset dashboard wrapper (`dashboard.html`, `dashboard.js`, `dashboard.css`) enriched with interactive performance charts (Chart.js), dark mode configurations, and localized print-to-PDF layout generation primitives[cite: 3, 4].

---

## 🔒 Cryptographic Implementation Strategy

To secure the chain of custody without inducing significant latency into the software delivery cycle, the system incorporates the following structural controls[cite: 4]:

*   **Integrity Verification:** Multi-stage SHA-256 hashing detects internal manipulation, unauthorized line deletions, or log injection tactics[cite: 3, 4].
*   **Authentication & Non-Repudiation:** Asymmetric ECDSA signatures ensure that forensic trail components can be authenticated externally by third-party auditors using the corresponding public key[cite: 3, 4].
*   **Confidentiality:** Post-build packages undergo strong AES-256-CBC encryption, protecting sensitive environment variables, internal system paths, or credential markers from exposure[cite: 3, 4].

---

## 📊 Performance Benchmarks (Stress Testing Analysis)

Stress-testing the implementation across log volumes scales predictably, ensuring enterprise-grade viability[cite: 4]:

*   **Throughput Scalability:** Micro logs under 10MB consistently execute all cryptographic steps in **< 1.5 seconds** total duration[cite: 4].
*   **Enterprise Scaling:** Massive 1GB production trace logs complete processing within **12.97 seconds**, verifying high-volume operational efficiency[cite: 4].
*   **Resource Efficiency:** Memory allocation is constrained using low-level stream reading handlers, maintaining an ultra-lean memory envelope of **~1.5 MB RAM** across all sizes, including the 1GB log processing test[cite: 4].

---

## 🏛️ CyberSecurity Body of Knowledge (CyBOK) Mapping

This framework aligns directly with key knowledge areas (KAs) from the **Cyber Security Body of Knowledge (CyBOK)**[cite: 4]:

*   **Digital Forensics:** Validates proactive evidence retention frameworks, legal admissibility models, and tamper-evident trail enforcement[cite: 4].
*   **Security Operations:** Delivers operational metrics that significantly minimize both Mean Time to Detect (MTTD) and Mean Time to Respond (MTTR) during breach cycles[cite: 4].
*   **Secure Software Lifecycle:** Enhances modern software supply chain architectures by infusing structural traceability directly into build stages[cite: 4].
*   **Law & Regulation:** Adheres directly to stringent alignment mandates under **ISO/IEC 27035**, **EU NIS2**, and **GDPR** reporting policies[cite: 4].

---

## 📝 Academic Attribution
*   **Author:** Swanand Ashish Raje[cite: 4]
*   **Institution:** Newcastle University (MSc in Cybersecurity)[cite: 1, 4]
*   **Dissertation Title:** *Embedding Forensic Readiness in Agile and DevOps Environments: A Cybersecurity Perspective*[cite: 4]
*   **Research Supervisor:** Dr. Carlton Shepherd[cite: 4]
