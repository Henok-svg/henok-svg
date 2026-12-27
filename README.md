# Henok Sisay

**Backend & Supply Chain Systems Engineer · Operations Research · ML Engineer** · Addis Ababa, Ethiopia

**Research interests:** freight and network optimization under uncertainty · stochastic supply
chain models · interpretable decision support for logistics

## Current work

**Industry: AdilasTech (ULS.ai)**, May 2026 – present
- Carrier integrations across 12 North American LTL, truckload and cross-border parcel carriers
  and two multi-carrier shipping engines: rating, booking, tracking and voids.
- Shipment- and parcel-level constraint validation: dangerous goods based on 49 CFR, IATA DGR
  and Canada TDG (ground vs. air), COD, multi-party billing, accessorial and handling-unit rules.
- Concurrent rate shopping with per-carrier deadlines, and carrier behaviour checked against the
  published specifications through sandbox probes.
- Security: field-level encryption of sensitive configuration, credential masking, and
  role-based restrictions on sensitive shipping actions.

<sub>Employer code and integration details are confidential; this describes the work only at an
abstract level.</sub>

**Research: [Multi-Carrier Freight Optimizer](https://github.com/Henok-svg/multi-carrier-freight-optimizer)**
- Formulated daily multi-carrier consolidation as a fixed-charge MILP with hazmat eligibility, delivery deadlines and capacity; pre-filtering of infeasible options and tight linking constraints; reports best bound and gap.
- Validated with an independent plan checker, exhaustive search on small instances and 135 automated tests with CI.
- Benchmarked against a capacity-aware greedy baseline over 120 synthetic runs: never worse, with savings of 0% to about 7% depending on fixed-fee level and capacity tightness (0.2% to 1.8% at base fees). Computed capacity shadow prices by fix-and-resolve LP.

---

## Selected projects

| Project | What it shows | Stack |
|---|---|---|
| [**Multi-Carrier Freight Optimizer**](https://github.com/Henok-svg/multi-carrier-freight-optimizer) | MILP formulation, greedy baseline, independent solution checker, benchmark and shadow prices | Python · OR-Tools · pytest |
| [**Explainable Movie Recommendations**](https://github.com/Henok-svg/explainable-recommender-shap) | SVD vs. a transparent genre model vs. popularity on MovieLens 100K; random and chronological evaluation; SHAP explanations and their limits | Python · Surprise · SHAP |
| [**ERP Webhook Receiver**](https://github.com/Henok-svg/ERP_Webhook_Receiver) | Reference webhook service: HMAC-SHA256 with constant-time comparison, idempotent event store, AES-GCM at rest | .NET 8 · C# · xUnit |
| [**Duel: Real-Time 1v1 Trivia**](https://github.com/Henok-svg/Real-Time-1v1-Trivia) | Server-authoritative game state, reconnection grace window, documented trade-offs | TypeScript · React · Socket.IO |
| [**DataTalksClub Machine Learning Zoomcamp**](https://github.com/Henok-svg/zoomcamp_notes) | Hands-on ML Engineering, Learning in public: DataTalksClub Machine Learning Zoomcamp (in progress) | Python · Docker · Pandas · PyTorch |

---

## Education

**B.Sc. Computer Science, Addis Ababa University** (2021 – 2025), Graduated with Distinction
Probability Theory (A) · Statistics (A) · Applied Numerical Analysis (A) · Linear Algebra

**Training:** ConnectShip CPTE (candidate, 2026) · DataTalksClub ML Zoomcamp (in progress)

---

## Tools

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)
![OR-Tools](https://img.shields.io/badge/-OR--Tools-4285F4?style=flat&logo=google&logoColor=white)
![.NET](https://img.shields.io/badge/-.NET-512BD4?style=flat&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/-C%23-239120?style=flat&logo=csharp&logoColor=white)
![SQL Server](https://img.shields.io/badge/-SQL%20Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat&logo=docker&logoColor=white)
![ConnectShip](https://img.shields.io/badge/-ConnectShip-005EA2?style=flat&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat&logo=git&logoColor=white)
![REST APIs](https://img.shields.io/badge/-REST%20APIs-005571?style=flat&logo=fastapi&logoColor=white)

---

## Contact

[![Email](https://img.shields.io/badge/-Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:admassuhenok123@gmail.com)
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/henok-sisay-3647ab295/)
[![Portfolio](https://img.shields.io/badge/-Portfolio-000000?style=flat&logo=netlify&logoColor=white)](https://henoksportfolio1.netlify.app/)



