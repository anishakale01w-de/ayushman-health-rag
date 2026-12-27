# ayushman-health-rag
Privacy-first AWS &amp; Databricks RAG pipeline matching school health checkups with Ayushman Bharat policies and verified hospital reliability.

Privacy-First School Health & Ayushman Bharat RAG Pipeline

An end-to-end data engineering and Retrieval-Augmented Generation (RAG) pipeline built on AWS S3 and Databricks (PySpark + Delta Lake). This system reconciles school health screening records with official Ayushman Bharat (PM-JAY) / RBSK policies and real-world hospital claim reliability logs—generating accurate, hallucination-free care guidance for parents while strictly protecting child PII.

1. Business Problem

During routine school health checkups, doctors identify conditions (e.g., refractive vision errors, dental cavities, anemia, congenital heart murmurs) requiring specialist follow-up. Although many treatments are eligible for free coverage under Ayushman Bharat (PM-JAY) and Rashtriya Bal Swasthya Karyakram (RBSK), parents frequently fail to act due to three data gaps:
1. Clinical Jargon: Screening reports use medical terminology that parents struggle to interpret.
2. Unstructured Policy Rules: Scheme eligibility criteria and package details are buried inside complex government PDFs.
3. The Ground-Truth Gap: Investigative reporting shows that some officially "empanelled" hospitals turn away cardholders at the gate, cite pending government dues, or demand illegal out-of-pocket cash payments.

Engineering Goal

Build a cost-efficient, zero-leakage data pipeline that:
• Strips and isolates student/parent PII before data ever reaches an LLM.
• Reconciles official scheme coverage with real-world hospital approval/rejection history.
• Delivers clear, actionable, grounded guidance to parents.

2. Architecture Decision Records (ADRs)


ADR-001: Data Sources & Ingestion Cadence

The pipeline integrates three datasets with distinct update frequencies, business urgency, and cost profiles:

Dataset	Format	Production Cadence	Dev / ₹0 Tier Cadence	Architectural Rationale
1. School Health Checkups
	Structured CSV	Daily Batch (5:00 PM) / Event-Driven	Daily Batch (5:00 PM)	Screenings wrap up at the end of the school day (~100 students/day). Continuous streaming wastes ~95% of compute cost with zero business advantage.
2. Govt Scheme Rules & Hospital Master
	Unstructured PDFs & CSV	Quarterly Batch (On-Demand)	Quarterly / On-Demand Batch	Policies and empanelment lists are slow-changing reference dimensions. Quarterly ingestion paired with SCD Type 2 versioning ensures expired rules are deactivated.
3. Hospital Ground-Truth Logs
	Structured Event Logs	Hourly Micro-Batch	Daily Batch (4:30 PM, pre-checkup run)	Hospital card acceptance can change suddenly. Hourly micro-batches catch rejections same-day in production without 24/7 streaming overhead; running at 4:30 PM in dev ensures fresh trust scores before 5:00 PM checkup runs at ₹0 cost.


ADR-002: Data Modeling & Child PII Strategy (In Progress)

• Next milestone: Defining Bronze/Silver/Gold schemas, join keys, and tokenization/hashing boundaries.

3. Repository Structure

Show Code
Download diagram SVG

4. Tech Stack (Free-Tier Optimized)

• Cloud Storage: AWS S3 (raw/, bronze/, silver/, gold/ Medallion layout)
• Data Processing: Databricks (PySpark, Delta Lake)
• AI / RAG Layer: Grounded LLM generation with strict PII isolation
