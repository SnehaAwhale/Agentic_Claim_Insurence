Project Title:
Agentic Claims Intelligence System — An AI-Powered Insurance Claims Processing and Fraud Detection Pipeline

Background:
Insurance companies process millions of claims every year. Each claim involves a customer describing what happened to them — a car accident, theft, or weather damage — and requesting financial compensation from their insurer. Today, this process relies heavily on human claims adjusters who manually read claim documents, search through policy booklets to check coverage, calculate payouts after deductibles, and decide whether a claim looks genuine or suspicious. This process is slow, inconsistent, expensive, and prone to human error.
Insurance fraud alone costs the US $308 billion annually, and a significant portion of claims require manual escalation due to suspected fraud — creating bottlenecks and delays for legitimate claimants.

The Problem:
There are three distinct challenges that existing systems fail to solve together:
1. Coverage determination is manual and error-prone.
A claims adjuster must read a claim narrative and then manually search through a policy document to determine whether the incident type is covered, whether any exclusions apply, and what the payout limit is. This takes hours per claim and varies by adjuster.
2. Payout calculation requires both claim and policy data.
The correct payout cannot be calculated from the claim document alone. It requires the customer's specific deductible and coverage limit from their declarations data, combined with the coverage rules from the policy booklet. Without both, the system either overpays or underpays.
3. Fraud detection requires signals across multiple data sources.
A fraud signal is rarely visible in one place. It emerges from combining the claim details, the customer's history, the agent's behaviour, and the vendor's track record. Current rule-based systems miss the patterns that span across these sources.

Your Solution:
An end-to-end agentic AI pipeline that automates the cognitive work of a claims adjuster across five steps:
Step 1 — Document ingestion:
The system reads an insurance claim PDF and extracts the full text using Python. The claim document contains the customer's incident description, their policy number, deductible, and coverage limit — sourced from a structured dataset of real insurance records.
Step 2 — Policy retrieval via RAG:
Using Retrieval-Augmented Generation (LangChain + ChromaDB), the system searches a library of real insurance policy documents (State Farm + NAIC model laws) to find the most relevant coverage clauses and exclusions for this specific type of claim. This answers the question — is this incident covered?
Step 3 — LLM extraction and summarisation:
A Large Language Model (GPT-4 / Claude API) reads both the claim text and the retrieved policy clauses together, extracts structured fields (claimant name, incident type, claim amount, dates), calculates the net payable amount after deductible, and generates a plain-English summary of the case.
Step 4 — Fraud scoring:
An XGBoost machine learning model trained on a real insurance dataset — joined across claim, agent, and vendor data — scores each claim for fraud risk from 0 to 100. SHAP values explain which specific signals drove the score (e.g. no police report, new agent, out-of-state vendor, late night incident). This answers the question — is this claim genuine?
Step 5 — Human-in-the-loop dashboard:
A Streamlit dashboard presents the complete decision package to a human reviewer — coverage match, payout calculation, fraud score, and AI recommendation. The reviewer makes the final decision (Approve / Escalate / Reject), and every action is logged in an audit trail for regulatory compliance.

Dataset:

Insurance data — real structured claims records with 38 columns including incident details, customer demographics, risk segmentation, and claim status (fraud label)
Vendor data — repair shop records joined via Vendor ID to detect vendor-level fraud patterns
Employee data — agent records joined via Agent ID to detect agent-facilitated fraud
Policy documents — State Farm Texas and Florida auto policy PDFs + NAIC Model Fraud Law and Privacy Act — loaded into ChromaDB as the RAG knowledge base