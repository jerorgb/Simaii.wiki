# 1. Introduction

This requirements specification describes the **Text-based AI Web Assistant**, designed to help users improve their skills for job interviews. The document defines the context, main functions, user characteristics, and limitations that frame the system’s development.

## 1.1. Product Perspective

The **AI Web Assistant** is an interactive web chat application that is part of a broader ecosystem of professional development and career guidance tools. Its purpose is to provide personalized interview simulations, real-time feedback, and tailored recommendations based on the user’s profile.

**Relationship with other systems:**
- The system does not establish direct connections with external platforms.
- It only provides **links** to external resources and content that may complement the user’s preparation.
- Links may lead to publicly available articles, guides, or sample interview questions on the internet.

**Interfaces and constraints:**
1. **System interfaces:** Access to internal question databases and text analysis modules.
2. **User interfaces:** Web chat interface, responsive for desktop and mobile devices.
3. **Hardware interfaces:** Standard keyboard and display (no microphone or camera required).
4. **Software interfaces:** Compatible with Chrome, Firefox, and Edge.
5. **Communications interfaces:** Stable internet connection (≥ 1 Mbps).
6. **Memory:** Optimized for low browser memory usage.
7. **Operations:** Interview simulations, real-time text analysis, results storage.
8. **Site adaptation requirements:** Configurable language, tone, and interview type by region or industry.

## 1.2. Product Functions

Main functionalities:
- Text-based interview simulations with personalized questions.
- Real-time answer analysis using NLP.
- Detailed feedback with metrics on clarity, confidence, and coherence.
- Personalized recommendations and exercises to improve performance.
- Progress tracking and comparison of results over time.

## 1.3. User Characteristics

Target users:
- **Education level:** From high school to postgraduate.
- **Experience:** From entry-level candidates to experienced professionals.
- **Technical skills:** Basic internet and typing knowledge.
- **Possible limitations:** Anxiety during interviews, reading/writing difficulties (accessible options provided).

## 1.4. Limitations

1. **Regulatory policies:** Compliance with GDPR and Colombia’s Law 1581.
2. **Hardware limitations:** Requires a functional keyboard and internet-connected device.
3. **Interfaces to other applications:** Only links to external resources, no direct integration.
4. **Parallel operation:** No simultaneous sessions on multiple devices per user.
5. **Audit functions:** Usage logging and metrics for improvements.
6. **Control functions:** Secure account and session management.
7. **Signal handshake protocols:** Standard HTTPS communication.
8. **Quality requirements:** Text response time under 2 seconds.
9. **Criticality:** Medium impact; influences professional decisions, not physical safety.
10. **Safety/security:** Data encryption and access control.
11. **Physical/mental considerations:** Designed to avoid cognitive overload and encourage motivation.

