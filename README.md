
# WhatsApp Child Safety

### Pre-emptive Responsible AI for Digital Childhoods

**Concept & Prototype by Aditi Moudgalya**

This document serves as both a README and a concise Product Requirements Document (PRD)

---

## Project Context

WhatsApp Child Safety was **conceptualised, designed and built by Aditi Moudgalya** as an independent project exploring Responsible AI for children growing up in an exceedingly digital era.

The project explores child safety in digital communication through academic literature review, analysis of WhatsApp's existing parental safeguards, identification of message-level safety gaps, Responsible AI design, functional MVP development through vibe coding, scenario-based testing and prioritisation of future enhancements.

---

## 1. Product Overview

WhatsApp Child Safety is an independent Pre-emptive Responsible AI product concept and functional MVP designed to explore safer digital communication for children.

The MVP demonstrates preventive safety interventions across incoming and outgoing messages, supported by parental involvement and human oversight, through three interactive perspectives — the child, the counterparty and the parent.

## 2. Problem Statement

Digital communication exposes children to risks such as cyberbullying, abusive language, body shaming, discrimination, harassment and emotional distress. Children can be both recipients and initiators of harmful communication.

Existing parental controls regulate access to communication, while blocking and reporting provide reactive safeguards.

**This presents an opportunity to complement existing safeguards with pre-emptive, bidirectional safety interventions at the message level while preserving child safety, privacy and autonomy.**

## 3. Academic Literature Review

The following international and Indian research studies provide the academic foundation for exploring preventive digital safety interventions for children.

### 3.1 International Research

#### Study 1 — Social Media Use and Adolescent Mental Health: Findings From the UK Millennium Cohort Study

| Parameter | Details |
|---|---|
| Authors | Yvonne Kelly, Afshin Zilanawala, Cara Booker and Amanda Sacker |
| Journal | EClinicalMedicine — The Lancet Group |
| Year | 2018 |
| Sample Size | 10,904 adolescents |
| Age Group | 14 years |
| Geography | United Kingdom |
| Methodology | Population-based observational study |

**Key Findings:** The study identifies associations between social media use, online harassment, poor sleep, low self-esteem, negative body image and depressive symptoms.

**Relevance to the MVP:** Establishes the psychological significance of online harassment, body shaming and appearance-based bullying.

[Original Research Paper](https://doi.org/10.1016/j.eclinm.2018.12.005)

#### Study 2 — Self-Harm, Suicidal Behaviours, and Cyberbullying in Children and Young People: Systematic Review

| Parameter | Details |
|---|---|
| Authors | Ann John et al. |
| Journal | Journal of Medical Internet Research |
| Year | 2018 |
| Sample Size | 156,384 children and young people |
| Independent Studies | 26 |
| Age Group | Under 25 years |
| Methodology | Systematic review and meta-analysis |

**Key Findings:** Compared with non-victims, victims of cyberbullying demonstrated higher odds of adverse outcomes:

| Outcome | Odds Ratio |
|---|---:|
| Suicide attempts | 2.57 |
| Self-harm | 2.35 |
| Suicidal thoughts | 2.15 |
| Suicidal behaviours | 2.10 |

**Relevance to the MVP:** Establishes the seriousness of cyberbullying and motivates the exploration of preventive safeguards, severity-based classification and parental alerts.

[Original Research Paper](https://doi.org/10.2196/jmir.9044)

### 3.2 Indian Research

#### Study 3 — The Effects of Cyberbullying Victimization on Depression and Suicidal Ideation Among Adolescents and Young Adults: A Three Year Cohort Study from India

| Parameter | Details |
|---|---|
| Authors | Chanda Maurya, T. Muhammad, Preeti Dhillon and Priya Maurya |
| Journal | BMC Psychiatry — Springer Nature |
| Year | 2022 |
| Sample Size | 16,292 participants |
| Baseline Age Group | 10–19 years |
| Follow-up Age Group | 13–23 years |
| Geography | Uttar Pradesh and Bihar, India |
| Methodology | Three-year longitudinal cohort study |

**Key Findings:** Cyberbullying victimisation was associated with depressive symptoms and suicidal ideation among Indian adolescents and young adults.

**Relevance to the MVP:** Provides large-scale Indian evidence supporting the need to address harmful digital communication through preventive and multi-level interventions.

[Original Research Paper](https://doi.org/10.1186/s12888-022-04238-x)

#### Study 4 — Social Media Use and Digital Stress Among School Adolescents in North India

| Parameter | Details |
|---|---|
| Authors | Nupur Vats, Madhu Gupta, Tanvi Kiran and Sandeep Grover |
| Institution | Postgraduate Institute of Medical Education and Research (PGIMER), Chandigarh |
| Year | 2026 |
| Sample Size | 1,306 participants |
| Age Group | 10–16 years |
| Schools Covered | 20 |
| Methodology | Cross-sectional study |

**Key Findings:** Reported findings indicate that 52% of participants experienced some degree of digital stress, with younger participants aged 10–13 demonstrating greater vulnerability than those aged 14–16.

**Relevance to the MVP:** Provides age-relevant Indian research supporting the exploration of digital safety interventions during early adolescence.

[Research Preprint](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5932347) | [Reported Research Findings — The Indian Express](https://indianexpress.com/article/cities/chandigarh/pgimer-study-digital-stress-children-social-media-10952988/)

### 3.3 Research Summary

| Study | Journal / Institution | Year | Sample Size | Research Focus |
|---|---|---:|---:|---|
| International | EClinicalMedicine — The Lancet Group | 2018 | 10,904 | Social media and adolescent mental health |
| International | Journal of Medical Internet Research | 2018 | 156,384 | Cyberbullying, self-harm and suicidal behaviour |
| India | BMC Psychiatry | 2022 | 16,292 | Cyberbullying, depression and suicidal ideation |
| India | PGIMER, Chandigarh | 2026 | 1,306 | Social media usage and digital stress |

**Research Note:** These studies establish associations between harmful digital experiences and adverse psychological outcomes. They do not establish that the absence of parental controls directly causes psychological disorders or validate the effectiveness of the proposed MVP. The PGIMER study's peer-review status remains unverified.

## 4. Existing Product Study — WhatsApp Help Centre

WhatsApp's official Help Centre documentation was reviewed to understand its existing parent-managed accounts, parental controls, privacy safeguards and activity alerts.

### Primary References

| Official Documentation | Area of Study |
|---|---|
| [Parental Controls on WhatsApp](https://faq.whatsapp.com/995969869955972/) | Existing parental safety framework |
| [Parent-Managed Accounts](https://faq.whatsapp.com/894871699629864/) | Supervised account framework |
| [About Parent-Managed Accounts](https://faq.whatsapp.com/899820539143195/) | Account eligibility and available safeguards |
| [About Parental Controls for Parent-Managed Accounts](https://faq.whatsapp.com/1201762518588626/) | Contact management, group permissions and parental controls |
| [How to Set Up a Parent-Managed Account](https://faq.whatsapp.com/875902238256170/) | Parent-managed account onboarding |
| [Managing Privacy Settings](https://faq.whatsapp.com/859614350128048/) | Privacy settings and parental management |
| [Reviewing and Receiving Activity Alerts](https://faq.whatsapp.com/1474025731068683/) | Parental notifications and account activity |
| [Messaging and Groups](https://faq.whatsapp.com/1374700371009788/) | Messaging permissions and group participation |
| [Data and Privacy Protection](https://faq.whatsapp.com/1633728464658743/) | Privacy and end-to-end encryption |

## 5. Gap Analysis & Product Differentiation

### 5.1 Gap Analysis

| Dimension | Existing WhatsApp Safeguards | Identified Gap | Proposed Safety Layer |
|---|---|---|---|
| Contact Management | Parental control over contacts | Familiar contacts can also engage in harmful behaviour | Communication-level safety moderation |
| Group Management | Parental approval for groups and communities | Approved groups may contain harmful interactions | Proposed moderation within supervised communication environments |
| Outgoing Messages | Contact-based messaging restrictions | Children may initiate bullying or abusive communication | Pre-transmission moderation |
| Incoming Messages | Contact approval and message requests | Harmful messages may originate from approved contacts | Interception before exposure to harmful content |
| Reporting | Block and report functionality | Intervention may occur after exposure | Pre-emptive safety intervention |
| Parental Alerts | Account and activity-based notifications | No equivalent harmful-content alert workflow described in the reviewed documentation | Severity-based safety incident alerts |
| Human Oversight | Parental control over account settings | No equivalent AI moderation review workflow described | Parental review, acknowledgement and false-positive feedback |
| Multilingual Safety | Multilingual communication | No equivalent message-level multilingual moderation described | Simulated English, Hindi, Romanised Hindi and Hinglish moderation |
| Emotional Wellbeing | Account-level safety safeguards | Distress signals within conversations may remain unnoticed | Supportive prompts and parental alerts |

### 5.2 Product Differentiation

**Building upon WhatsApp's existing account-level parental controls, the proposed MVP introduces pre-emptive, bidirectional message-level safety interventions, complemented by parental alerts and human oversight.**

## Live MVP

[**Launch WhatsApp Child Safety — Interactive MVP**](https://whatsappchildsafety.figma.site)

**Recommended Viewing Experience:** The MVP is optimised for both desktop and mobile devices. Desktop viewing is recommended for the parallel three-screen interactive demonstration.

## 6. MVP Features

1. **Bidirectional Message Moderation** — Prevents potentially harmful incoming and outgoing messages from reaching their intended recipients.
2. **Real-Time Parental Alerts** — Notifies parents of flagged communication attempts.
3. **Harm Classification & Severity Assessment** — Categorises potentially harmful communication by nature and severity.
4. **Emotional Distress Awareness** — Flags potential signs of emotional distress, provides supportive prompts and alerts parents.
5. **Respectful Communication Guidance** — Encourages children to reconsider and rephrase harmful messages.
6. **Human-in-the-Loop Oversight** — Enables parental review, acknowledgement and false-positive feedback.
7. **Parental Safety Dashboard** — Provides incident history, severity indicators, review status and filtering.
8. **Multilingual Moderation** — Simulates detection across English, Hindi, Romanised Hindi and Hinglish.
9. **Interactive MVP Demonstration** — Offers 27 predefined test cases across two child personas, with synchronised child, counterparty and parent screens.

All moderation capabilities are simulated within the MVP, as detailed under Technical Implementation.

## 7. Responsible AI Principles

The Responsible AI principles implemented in the MVP are:

1. **Safety by Design** — Prioritises prevention of harmful communication through pre-emptive moderation.
2. **Privacy by Design** — Limits parental visibility to flagged safety incidents rather than unrestricted access to conversations.
3. **Human Oversight** — Enables parents to review and challenge automated moderation decisions.
4. **Transparency** — Communicates the reason for safety interventions to children and parents.
5. **Fairness & Inclusivity** — Recognises linguistic and cultural diversity in moderation.
6. **Proportionality** — Differentiates interventions based on the nature and severity of potential harm.
7. **Child Autonomy** — Balances protective safeguards with children's privacy, independence and freedom of expression.

These principles represent the MVP's design objectives rather than validated Responsible AI compliance.

## 8. Technical Implementation

| Technology / Tool | Application |
|---|---|
| Figma Make | AI-assisted prototyping, UI/UX development and functional MVP creation |
| React | Interactive UI and component development |
| TypeScript | Application logic and type safety |
| CSS | Responsive layouts, styling and dynamic screen arrangement |
| Rule-Based Moderation | Simulated AI-driven message classification and safety interventions |
| Browser-Based State Management | Message interactions, incident tracking and parental review workflows |

**Development Approach:** The functional MVP was developed through vibe coding using Figma Make, complemented by iterative refinement, manual code modifications and functional testing.

**Technical Clarification:** The MVP demonstrates one-to-one text communication using simulated, rule-based moderation rather than trained AI models or live AI inference.

## 9. Limitations, Trade-offs & Out of Scope

### 9.1 Limitations

1. **Simulated AI Moderation** — Rule-based classification rather than trained AI models.
2. **Contextual Understanding** — Limited ability to interpret sarcasm, humour, coded language and conversational context.
3. **Classification Accuracy** — Potential for false positives and false negatives.
4. **Language Coverage** — Limited to simulated moderation across English, Hindi, Romanised Hindi and Hinglish.
5. **Real-World Validation** — Demonstrated through predefined test cases; effectiveness in real-world communication remains unvalidated.

### 9.2 Trade-offs

| Trade-off | Consideration |
|---|---|
| Child Safety vs. Privacy | Parental visibility into flagged communication versus children's right to privacy. |
| Protection vs. Autonomy | Preventive safeguards versus children's freedom of expression and independent decision-making. |
| Moderation Sensitivity vs. Accuracy | Stricter filtering may increase false positives, while lenient filtering may overlook harmful communication. |
| Parental Awareness vs. Alert Fatigue | Timely parental notifications versus excessive alerts and reduced responsiveness. |
| Parental Oversight vs. Child Trust | Parental involvement versus children's willingness to communicate openly and seek help. |

### 9.3 Out of Scope

The following capabilities are outside the scope of the current MVP:

1. Group-level message moderation.
2. Actual AI model integration and inference.
3. Integration with WhatsApp.
4. End-to-end encryption implementation.
5. Safeguarding mechanisms against potentially unsafe guardians.

## 10. Disclaimer

This is an independent academic project and is not affiliated with, endorsed by or commissioned by WhatsApp or Meta.

## 11. Future Scope

Future enhancements are prioritised as **P0** — essential prerequisites for responsible real-world deployment, **P1** — extended safety coverage and platform capabilities, and **P2** — advanced capabilities and experience optimisation.

| Priority | Technological | Child Psychology & Safeguarding | Responsible AI & Validation | Product Expansion | Platform Integration |
|---|---|---|---|---|---|
| **P0** | LLM Integration & Context-Aware Moderation<br><br>Privacy-Preserving Architecture<br><br>AI Evaluation & Optimisation | Safeguarding Against Unsafe Guardians | Real-World Validation | — | — |
| **P1** | — | Age-Adaptive Safeguards | — | Group & Community Moderation<br><br>Multilingual & Cultural Intelligence<br><br>Multimodal Moderation | Guardian Account Linking & WhatsApp Integration |
| **P2** | — | Behavioural Pattern Recognition | — | Intelligent Parental Alerts | — |

---
