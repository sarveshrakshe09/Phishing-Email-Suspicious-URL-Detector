# Phishing-Email-Suspicious-URL-Detector
# 🛡️ Phishing Email & Suspicious URL Detector (SOC Triage ML Pipeline)

An end-to-end cybersecurity machine learning project built in Python (`pandas`, `scikit-learn`, `matplotlib`). This pipeline extracts explainable lexical and URL-based Indicators of Compromise (IoCs) from email text, trains a Random Forest classifier to detect credential-harvesting and social engineering attacks, and provides an interactive CLI scanner for real-time SOC alert triage.

---

## 🎯 Project Objectives

* **Cybersecurity Feature Engineering:** Extract deterministic threat indicators from raw email subjects, bodies, and embedded links—including raw IP-based URLs, `@` redirect obfuscation, typosquatted domain digits, insecure HTTP links, high-risk TLDs, and urgency trigger keywords.
* **Explainable Machine Learning Classification:** Train and evaluate a `RandomForestClassifier` that outputs both a phishing probability risk score and human-readable threat flags for SOC incident documentation.
* **Interactive SOC Triage Scanner:** Provide a live user-input scanner allowing analysts to paste suspicious emails and receive immediate quarantine/escalation verdicts.

---

## 🛠️ Tech Stack

* **Environment:** Google Colab / Jupyter Notebook
* **Language:** Python 3
* **Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `re`, `urllib.parse`

---

## 🔍 Extracted Threat Features (IoCs)

| Feature Name | Detection Logic | Security Rationale |
| :--- | :--- | :--- |
| `url_length` | Character length of extracted URL | Phishing links frequently use long query strings and redirect paths to mask the true destination. |
| `is_http` | `1` if scheme is `http://`, else `0` | Legitimate corporate login portals enforce HTTPS encryption. |
| `has_ip_address` | Regex match for IPv4 host (`http://185.220.x.x`) | Attackers host credential-harvesting pages on raw IP addresses to bypass domain registration checks. |
| `has_at_symbol` | Presence of `@` in URL | Browsers ignore everything preceding `@` in a URL, redirecting victims to a malicious host. |
| `suspicious_tld` | Matches `.xyz`, `.tk`, `.info`, `.top`, `.net` | Low-cost top-level domains commonly abused in bulk phishing campaigns. |
| `has_digit_in_domain` | Numeric characters inside non-IP domains | Detects typosquatting patterns such as `micros0ft`, `paypa1`, or `amaz0n`. |
| `urgency_count` | Frequency of social-engineering keywords | Quantifies psychological pressure tactics (`urgent`, `suspended`, `verify`, `overdue`, `expires`). |
| `hyphen_count` | Number of `-` characters in domain | Phishing domains often string multiple keywords together (e.g., `okta-sso-verify-login.xyz`). |

---

## 📂 Repository Structure

```text
├── phishing_url_detector.ipynb   # Main Google Colab notebook (Data Gen + Feature Extraction + ML + Scanner)
└── README.md                     # Project documentation
```

---

## 🚀 How to Run

1. Open [Google Colab](https://colab.research.google.com/) and upload `phishing_url_detector.ipynb` (or paste the code cells into a new notebook).
2. Run Cells 1–3 (`Runtime` → `Run all`) to generate the labeled dataset, extract security features, train the Random Forest model, and plot the feature importance chart.
3. In Cell 4, enter any **Email Subject** and **Email Body** into the interactive Colab input prompt to test real-time phishing detection (type `exit` to stop the scanner).

---

## 💡 Key Technical Takeaways

* **Explainability Over Black-Box Predictions:** Pairing a Random Forest classifier with explicit rule-based feature flags ensures SOC analysts know *why* an email was flagged when documenting tickets or blocking URLs at the firewall.
* **Prioritizing Recall in Security Triage:** In phishing detection, minimizing False Negatives (missed attacks reaching user inboxes) is prioritized over False Positives (legitimate emails routed to quarantine for review).
