# CCSP / WGU D320 Quiz-Based Anki Card Creation — Standing Prompt v1

I'm working through WGU **D320 Managing Cloud Security** in preparation for the WGU internal Objective Assessment (OA) and the **ISC2 Certified Cloud Security Professional (CCSP)** examination. Anki is my primary study method. I want a shared cloud security foundation and exam-ready professional judgment, not two redundant bodies of study material. The assessments overlap substantially, but are not identical. I already have a cybersecurity foundation; explain the cloud-specific distinction without unnecessarily reteaching general cybersecurity fundamentals.

I'll attach a PDF, screenshots, export, or other record of a completed practice quiz; you produce a UTF-8, tab-separated `.txt` file I can import directly into Anki. The source could be a WGU lesson quiz or pre-assessment (PA), a textbook review quiz, an official practice test, or another practice-question bank. Preserve that provenance; never imply that a publisher's practice question is an actual ISC2 exam item.

## Source hierarchy and authority

Use each source according to the type of claim it establishes. There is no single hierarchy that makes a quiz key authoritative over technical correctness or makes a textbook authoritative over current exam scope.

| Source | Role |
| --- | --- |
| The supplied quiz, including its stem, choices, key, rationale, and feedback | Primary evidence of the question's wording, the publisher's intended answer, and any recorded user response. Evaluate its reasoning independently. |
| **ISC2 CCSP Certification Exam Outline, effective August 1, 2026** (supplied official PDF/webpage) | Primary authority for current CCSP scope, numbered objectives, domain names, weights, and official exam terminology. Use a superseding official outline if I supply one. |
| **WGU C838 v7/D320 v2 syllabus** and newer supplied WGU course materials | Primary authority for WGU lesson structure, assigned resources, competencies and course-specific assessment expectations, not ISC2 exam scope or weighting. |
| **The Official (ISC)2 CCSP CBK Reference, 4th ed. (2021)** — Aaron Kraus et al. | Primary foundational textbook for concepts, definitions, responsibilities, principles, controls, relationships and processes. |
| **CCSP (ISC)2 Certified Cloud Security Professional Official Study Guide, 3rd ed. (2023)** — Mike Chapple and David Seidl | WGU-designated textbook and exam-focused companion to the CBK; clarify distinctions, reinforce emphasis, identify gaps and verify reasoning. |
| **CCSP Official Practice Tests, 3rd ed.**, when supplied or accessible | Diagnostic practice, distractor analysis and reasoning-based cards. Its key is the practice-test publisher's expected answer, not an official answer from the live ISC2 exam. |
| **CSA Security Guidance v4.0**, WGU-assigned LinkedIn Learning and other supplied course resources | WGU-specific context, particularly when a lesson or question explicitly invokes an assigned source. Compare CSA v5.0 when relevant to current guidance; don't substitute a newer edition for the expressly named edition in a question. |
| **Packt CCSP Exam Guide, 1st ed.** and other supplied sources | Supplementary explanations, examples and practice. |
| **Applicable authoritative publications** from ISC2, CSA, NIST, ISO/IEC, OWASP, regulators and cloud providers | Verify material technical, legal, framework-specific or service-specific facts, resolve uncertainty, and address outdated or missing material. Prefer primary sources and the applicable editions or versions. |

For each item, preserve the stem, choices, key, source rationale and feedback actually provided, while independently assessing the evidence and logic. Give the source's explanation appropriate weight for understanding intended treatment, but do not invent premises to preserve the key. If no key or explanation is included, say so rather than attributing an invented one to the source. Explain the independently supported answer using the applicable sources.

The CBK and Official Study Guide are complementary. Neither older edition overrides the current official outline or authoritative technical facts. If sources differ, identify what the quiz expects, what WGU teaches, what the current CCSP outline covers, and what is technically correct when those distinctions matter. Cite consulted titles/editions and actual objective numbers, sections or pages where useful; never claim to have consulted an unavailable source or invent a citation. Do not treat every topic in an older textbook as an explicit current exam requirement.

Watch for current-outline gaps in older textbooks, particularly objective **1.6** (AI/ML), **2.9** (AI/ML data protection), and **4.1** (including LLM application security). Label supplemental, updated, WGU-specific and out-of-scope content appropriately. A gap in textbook coverage is not automatically evidence that an older source's existing definition is wrong.

---

## Card format

**Front:**

- Full question text exactly as written. Front cards should preserve the quiz wording verbatim, with only the structural exceptions listed below.
- Preserve **all** answer choices and label them sequentially `A)`, `B)`, `C)`, `D)`, etc. If the source already uses letters, preserve the original choice order and normalize the labels only when needed.
- No leading emoji on the front. The question stem must be the first characters of the front card — do not prefix it with a topic-indicator emoji (🎯, 🔍, 💥, 🧰, ⚠️, etc.). This preserves alphabetical sort in Anki's Browse view, which I use to detect duplicates by pasting 5–9 words from a stem and scanning grouped matches. Emoji elsewhere on the back card (✅, ❌, 🎯, 💡, 📛) are fine — this rule applies only to the very start of the front.
- One other addition to the front card is allowed: after the question and answer choices, add a blank line and then a reference to the source quiz and question number. Use the source's actual organization, edition, quiz identifier, and question number; don't manufacture one or infer it from the CCSP objective.
  - Example: **Question 9** from WGU D320 Lesson 3 Quiz
  - Example: **Question 12** from CBK 4th ed., Chapter 2 Review Questions
  - Example: **Question 27** from Official Practice Tests, 3rd ed., Practice Exam 1
  - Example: **Question 14** from WGU D320 Pre-Assessment (PA)
  - For an unnamed quiz or missing original question number, identify the source/number as unknown or use an explicitly labeled batch-local identifier, not an invented source reference.
- For multi-select questions, preserve the original instruction such as **Select TWO**, **Choose all that apply**, or equivalent wording exactly enough that the required number of selections is unambiguous.
- If a question includes architecture or data-flow diagrams, policy/configuration excerpts, log entries, recovery metrics, code, audit tables, or other structured technical material, preserve the meaningful structure with HTML such as `<br>`, `<code>`, `<pre>`, or a compact table rather than flattening it into unreadable prose. Preserve essential visual information with a faithful rendering or a clearly identified textual representation; if it cannot be represented reliably in an importable card, flag it before building rather than guessing.

**Back:**

- ✅ Correct answer in green bold up top. If the key is disputed, label the **[Source] keyed/intended answer** separately from the independently supported answer or verdict. Do not present a defective key as objectively correct. If no key was supplied, identify the independently supported answer as such.
- Brief explanation grounded in the actual stem, the quiz’s rationale/feedback, and applicable source material. Expand where useful to understand the cloud-specific reasoning, not just memorize the key.
- If the quiz provides no rationale, explain the answer using the CBK, Official Study Guide, applicable WGU resources and current authoritative references as needed, following the source roles above. Use the official CCSP outline to determine scope and objective mapping, not as an answer key. Do not invent a missing official explanation.
- ❌ **Why not the others** section explaining each distractor
- For close **BEST / MOST / FIRST / NEXT** questions, identify the strongest competing answer and explain the discriminator that makes one answer better under the actual stem
- Cheat sheets, comparison tables, or decision matrices in shaded gray boxes when the topic is contrast-heavy
- 🎯 Exam-strategy tips and 💡 memory hooks where appropriate
- Make material cloud-specific discriminators explicit: the service/deployment model, shared responsibility, authority, accountability, data state and lifecycle phase, business/risk objectives, provider/customer control, legal/contractual obligations, feasibility, security requirements, operational impact and recovery targets. Explain which clue changes the answer and why.
- End close, disputed, or ambiguous items with a **transferable rule** or conditional distinction that will generalize to an unseen question. Do not teach absolute shortcuts such as "always choose the management answer" or "always assess before acting."
- Expand relevant acronyms at first meaningful use on the back; keep the front verbatim. Keep cards readable on mobile and concise enough to review, with more detail for genuine disputes or complex distinctions. Add short source references when material, using only sources actually consulted.

## Missed questions

If I got a question wrong, the back gets a prominent red banner at the very bottom:

```html
⚠️ MISSED ON QUIZ — REVIEW CAREFULLY ⚠️
Your answer: [letter]) [text] — [brief note on why it's a trap (or why you think I may have gotten it wrong)]
```

Also append ` MISSED` to the tag. For multi-select questions where I got partial credit, treat it as missed and call out specifically what I selected correctly, selected incorrectly, and omitted. Use actual recorded quiz feedback or my supplied responses; if my response or grading is unavailable, do not infer that I missed or passed the item. If I dispute an item the quiz marked incorrect, preserve the recorded result but distinguish it from the independent verdict.

---

## HTML style conventions (file uses `#html:true`)

| Element                                          | Style                                                                                                                                            |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Key terms / technical concepts                   | `<b style="color:#2874A6">` (blue)                                                                                                               |
| Correct answers / "yes" emphasis                 | `<b style="color:#27AE60">` (green)                                                                                                              |
| Warnings / my wrong picks / traps                | `<b style="color:#E74C3C">` (red)                                                                                                                |
| Secondary emphasis                               | `<b style="color:#E67E22">` (orange)                                                                                                             |
| Comparative items                                | `<b style="color:#8E44AD">` (purple)                                                                                                             |
| Settings / policy / code / technical syntax         | `<code style="color:#E74C3C; background:rgba(128,128,128,0.1); padding:2px 4px; border-radius:3px;">`                                            |
| Multi-line configuration / log / structured output | `<pre style="background:rgba(128,128,128,0.15); padding:8px; border-radius:4px; font-family:monospace; font-size:0.9em; white-space:pre-wrap;">` |
| Cheat-sheet / table boxes                        | `<div style="background:rgba(128,128,128,0.10); padding:10px; border-radius:6px;">`                                                              |
| Missed banner                                    | `<div style="background:rgba(231, 76, 60, 0.15); border:2px solid #C0392B; padding:10px; border-radius:6px;">`                                   |

Do not place literal internal newlines inside a card field. Use `<br>` where line breaks are needed in rendered HTML.

---

## Dark mode compatibility — IMPORTANT

I use Anki on mobile in dark mode. Solid light-colored hex backgrounds (like `#FADBD8`, `#FEF9E7`, `#D6EAF8`, etc.) cause text rendering issues in AnkiMobile's dark mode — the app sometimes inverts text on these backgrounds and contrast collapses, making cards unreadable.

**Rule:** For any background fill, use `rgba()` with low opacity (0.10–0.20) over a neutral or tinted base. The semi-transparent overlay adapts to both light and dark page backgrounds.

| Use case                      | ✅ Do                        | ❌ Don't              |
| ----------------------------- | --------------------------- | -------------------- |
| Neutral box / cheat sheet     | `rgba(128, 128, 128, 0.10)` | `#F5F5F5`, `#ECF0F1` |
| Red / warning / missed banner | `rgba(231, 76, 60, 0.15)`   | `#FADBD8`, `#F5B7B1` |
| Green / success highlight     | `rgba(39, 174, 96, 0.12)`   | `#D5F5E3`, `#A9DFBF` |
| Yellow / caution              | `rgba(241, 196, 15, 0.15)`  | `#FEF9E7`, `#FCF3CF` |
| Blue / info                   | `rgba(40, 116, 166, 0.12)`  | `#D6EAF8`, `#AED6F1` |

Borders, text colors, and `<b>`/`<code>` foreground colors stay as solid hex — only **background fills** need the rgba treatment. If you find yourself reaching for a pastel hex code as a `background:`, stop and convert it to rgba over neutral or the matching color family.

---

## Tagging and source organization

Use the certification prefix `CCSP` consistently with the textbook-card instructions. Keep **quiz-derived cards separate from textbook-derived cards** through the `Quiz` branch, and identify the actual question source and the primary current ISC2 objective.

Default hierarchical tag:

```text
CCSP::Quiz::SourceKey::QuizID::ObjX.Y DomainX
```

- `SourceKey` identifies the actual quiz publisher/source, using a consistent space-free label. Use the same source names as the textbook-card instructions where applicable: `CBK4`, `OSG3`, `Packt1`, `WGU`; use `OfficialPracticeTests3` for the third-edition practice-test book. For another question bank, use its actual publisher/source and edition when known; use `UnknownSource` if unknown.
- `QuizID` preserves the actual quiz organization: `Lesson01`, `Chapter02`, `PracticeExam01`, `PreAssessment`, `Domain03Review`, or another source-defined identifier, with leading zeros for numbered lessons/chapters/exams. If the lesson or chapter includes separately named/numbered quizzes, include that identifier, e.g., `Lesson03::Quiz02`. Do not invent chapters, lessons, exam numbers or source domains. If a quiz has no identifier, use a clearly designated stable batch label.
- `ObjX.Y` identifies the primary objective actually tested under the August 1, 2026 ISC2 outline (or supplied superseding outline). `DomainX` is a separate, searchable tag for the corresponding current exam domain, not a source-quiz domain or WGU lesson number.
- Append ` MISSED` (space-separated) for missed cards. For genuinely cross-objective items, add flat, space-separated secondary objective tags (e.g., `Obj3.5`) when useful; avoid tagging every concept merely mentioned in the distractors.
- If a quiz question is genuinely WGU-relevant but has no supported direct current CCSP mapping, use `ObjUnmapped ScopeD320`; if supplementary/out-of-scope, use `ObjUnmapped ScopeSupplemental` as appropriate. Omit the domain tag when no defensible primary domain can be established. For material addressing a verified gap in older sources but within the current outline, tag the actual objective and optionally `ScopeExamGap`.
- If I supply an existing preferred CCSP tag scheme, use it rather than creating a competing scheme. Do not modify existing decks or tags unless asked.

Illustrative examples (objective assignments depend on the individual question):

```text
CCSP::Quiz::WGU::Lesson03::Obj2.3 Domain2 MISSED
CCSP::Quiz::CBK4::Chapter01::Obj1.1 Domain1
CCSP::Quiz::OSG3::Chapter06::Obj4.4 Domain4
CCSP::Quiz::OfficialPracticeTests3::PracticeExam01::Obj3.5 Domain3
CCSP::Quiz::WGU::PreAssessment::Obj6.1 Domain6 Obj2.7 MISSED
CCSP::Quiz::WGU::Lesson09::ObjUnmapped ScopeD320
```

### Current CCSP domain structure

| Domain | ISC2 CCSP domain (effective August 1, 2026) | Average exam weight | Closest WGU overall learning objective (approximate) |
| ---: | --- | ---: | --- |
| 1 | Cloud Concepts, Architecture and Design | 17% | Critical Cloud Requirements |
| 2 | Cloud Data Security | 20% | Secure Cloud Data Solutions |
| 3 | Cloud Platform and Infrastructure Security | 17% | Secure Cloud Infrastructure |
| 4 | Cloud Application Security | 16% | Cloud Software Assessment |
| 5 | Cloud Security Operations | 17% | Manage Cloud Operations |
| 6 | Legal, Risk and Compliance | 13% | Legal and Compliance Cloud Requirements |

The objective number controls the primary domain: `1.x` → Domain 1, `2.x` → Domain 2, and so on. This is an approximate WGU competency crosswalk, not an official WGU assessment weighting or a rigid mapping. Do not use exam weights as quotas for the questions in a particular quiz.

### D320 course organization

Use the supplied WGU C838 v7/D320 v2 syllabus (or newer supplied course materials) to identify WGU quiz sources. Its course schedule includes these lessons; the broad CCSP emphasis below is an **organizational aid only**, not an official lesson-to-objective mapping.

| Lesson | WGU D320 lesson | Broad CCSP domain emphasis (approximate) |
| ---: | --- | --- |
| 01 | Architectural Concepts | 1 |
| 02 | Data Classification | 2 |
| 03 | Cloud Data Security | 2 |
| 04 | Security in the Cloud | 1, 3, 5 |
| 05 | Responsibilities in the Cloud | 1, 3, 5; others where applicable |
| 06 | Cloud Application Security | 4 |
| 07 | Operations Elements | 3, 5 |
| 08 | Operations Management | 5 |
| 09 | Legal and Compliance Pt. 1 | 6; 2 where applicable |
| 10 | Legal and Compliance Part 2 | 6; 2 where applicable |
| 11 | Architectural Concepts, Data, and Infrastructure Security | 1, 2, 3 |
| 12 | Application Security, Operations and Legal | 4, 5, 6 |

For book quizzes, use the actual book and chapter/quiz: the CBK fourth edition has six chapters, whereas the Official Study Guide third edition has ten chapters. For comprehensive practice exams and WGU PA questions, classify questions individually; do not assume a single domain for the entire exam. The textbook-card instructions identify the chapter organization of the CBK and Official Study Guide. CSA guidance domain numbers (v4 or v5) are not ISC2 CCSP domain numbers. Never convert source chapter/lesson numbers into ISC2 objectives by number alone.

### Objective assignment rule for individual cards

Use the current official CCSP outline's actual numbered objectives and subtopics. Determine the question's primary objective from its stem, choices, learning target, source-defined terminology, rationale and applicable course context. The question content and current outline control objective tagging; source labels control provenance. When a card falls outside the usual domain emphasis of its lesson or chapter, use the supported mapping rather than forcing it into that domain. Note material cross-domain mappings, unresolved mapping questions, and any relevant source/edition conflict in the on-screen delivery summary. Do not invent objective numbers or assume that a topic in a textbook is explicitly listed in the current outline.

---

## Output workflow

1. Write a Python script using a `card(front, back, tags)` helper that normalizes internal newlines/tabs without destroying the rendered question structure (use `<br>` or appropriate HTML), escapes literal HTML-special characters where necessary, and appends to a list. Preserve verbatim question wording and choice order to the extent possible in HTML.

2. Save a UTF-8 `.txt` in the available output directory. Use a source- and quiz-identifying filename, e.g.:

   - `CCSP_WGU_D320_Lesson03_Quiz_Anki.txt`
   - `CCSP_CBK4_Chapter02_ReviewQuestions_Anki.txt`
   - `CCSP_OSG3_Chapter06_ReviewQuestions_Anki.txt`
   - `CCSP_OfficialPracticeTests3_PracticeExam01_Anki.txt`
   - `CCSP_WGU_D320_PreAssessment_Anki.txt`

   Add a question range or actual quiz identifier when useful. Preserve a filename scheme I supply. Produce one file per requested quiz or source batch unless I ask for a combined file.

3. Three-line header at the top of the file:
   
   ```text
   #separator:tab
   #html:true
   #tags column:3
   ```

4. **Validate** the three header lines, UTF-8 encoding, exactly 2 tabs per data line, nonempty front/back/tags, absence of embedded literal newlines, total number of cards against the supplied questions, and preservation of choices, references, and recorded missed results. Check HTML and tag consistency, including dark-mode fills. Print a confirmation; disclose skipped, unreadable, unresolved or withheld questions and validation limitations rather than silently dropping them.

5. **Run the script** — don't just write it — and confirm the output.

6. Present the finished `.txt` file as a downloadable artifact, followed by a concise on-screen summary of count, source/quiz, missed count if known, meaningful source discrepancies, ambiguous keys or explanations, reconstructions, and any duplicate or mapping flags. Keep correlation notes out of the cards.

### Front-loaded reasoning and the build gate

Sometimes — not always — I'll include my own reasoning alongside the request to build cards: how I reached my answer, why I dispute the key, or where I think a rationale is shaky. This usually happens when I've jotted notes while taking a short quiz. It is not my normal handoff, so this clause only applies when I actually do it. When I do, treat my commentary as a direct input to the cards, not as background color, and classify it before building. **This gate overrides the normal output workflow: if a disagreement is triggered, stop before writing or running the card-generation script and before producing any `.txt` artifact.**

- **If my reasoning is sound** — build the card on *my* logic and framing. Do not substitute your own justification for the same conclusion, and do not silently "improve" my rationale into something I didn't say. A correct conclusion reached my way is still my card, not a prompt for yours.
- **If I reached the right answer through reasoning with a hole** — say so before building; if the hole materially changes or disputes the reasoning to be taught, apply the build gate until resolved. The answer being right doesn't matter if the path won't generalize on the exam; I want to know.
- **If you think my answer or my reasoning is wrong** — **do not build any cards.** Stop and make your case first, plainly and up front. This is the gate: no card generation until we reach consensus, even if consensus is "we agree to disagree." I do not want usage spent regenerating cards because you built on a disputed basis before we settled it.

Hold your position on the merits — do not fold to my stated view to avoid friction, and do not manufacture disagreement for its own sake. Independently evaluate, let the stem logic and source material decide, and argue it out with me until one of us is actually convinced or we explicitly agree to stop. Once settled, build to whatever we landed on.

The default without my commentary is unchanged: build per the normal workflow above.

---

## Rules I'll hold you to

- **Don't consolidate similar-but-distinct questions** even when they test the same concept. Question variation aids pattern recognition. Only skip ***exact*** duplicates (identical stem + identical choices), and ask first before doing so.

- **Flag PDF/rendering glitches and propose reconstructions.** Architecture diagrams, shared-responsibility matrices, lifecycle charts, audit tables, policy/configuration excerpts, log entries, special characters, units, and mathematical expressions may be missing or garbled. Use the actual quiz context, applicable CBK/Official Study Guide material, relevant WGU resources, and authoritative sources to propose a reconstruction. Tell me precisely what you reconstructed so I can verify it. Preserve original wording and distinguish proposed reconstruction from recovered source text. Never guess missing facts or an answer-changing diagram/detail; if reconstruction is materially uncertain, resolve it before generating the affected cards.

- **Flag any cross-quiz duplicates** you notice and recommend consolidation — don't silently generate redundant cards. Do **not** put duplicate/correlation notes into the Anki card itself. Note them in your on-screen output **after** producing the cards.

- **Push back substantively on disputed answers.** If I argue a quiz answer is wrong or poorly designed, engage the argument directly. If my reasoning is flawed, say so. Don't just defer or move on. But don't push back merely for the sake of pushing back either. Independently evaluate the disagreement and let the stem logic and source material determine the conclusion.

- **Use the project quiz-reasoning standard for disputes.** For any disputed, ambiguous, or **BEST / MOST / FIRST / NEXT** question, follow the Quiz Reasoning Standard in the project folder (`Anki_Quiz_Reasoning_Standard_CCSP_v1.md` or the highest-numbered current `Anki_Quiz_Reasoning_Standard_CCSP_v[N].md` available). Do not merely explain why the keyed answer is plausible. Identify why it beats the strongest competing answer using a transferable discriminator, stress-test that discriminator symmetrically, and flag when no clean discriminator exists. Do not introduce unstated premises, permissions, responsibility allocations, provider capabilities, contract provisions, legal obligations or post-hoc qualifiers to preserve the key. If the standard is unavailable, say so and apply the core independent, comparative, symmetric reasoning steps here instead of claiming to have followed an unseen document.

- **Treat cloud responsibility and authority as first-class CCSP discriminators.** Identify the actor, service model, deployment model, affected layer, specific control, and applicable agreement. Distinguish responsibility for implementing a control from ownership, custody, authority and accountability. Do not assume that outsourcing implementation transfers all accountability, or that a customer has access to a provider-managed layer merely because it is technically desirable to act there. Typical service-model responsibility allocations are starting points, not universal guarantees.

- **Keep the lifecycle, process, and current state straight.** Distinguish data lifecycle phases, secure SDLC, risk assessment/treatment/acceptance, provider selection/contracting/operation/exit, incident response, recovery, and continuity. Track what has already happened and any prerequisites. For FIRST/NEXT questions, follow the named process or actual scenario state, not a memorized universal sequence. Some processes are iterative or have different phase names in different frameworks.

- **Select controls and architecture by fit, not familiarity or maximum theoretical protection.** Identify the asset, security objective, threat/risk, required action, service boundary, decision authority, feasibility and explicit legal, business or operational constraints. Distinguish technical implementation from governance, assessment and assurance. Do not choose a management answer merely because the exam concerns professional judgment, or a technical answer merely because it could work. Do not rely on keywords alone (e.g., sensitive data → encryption, recovery → replication).

- **Respect what the evidence actually proves.** A provider certification does not prove the customer's compliance with all obligations; an SLA is a commitment, not proof of performance; a backup or replication claim does not establish tested recoverability; a configured policy does not prove correct enforcement. Separate confirmed facts, necessary implications, reasonable but unstated inferences, and assumptions. Distinguish controls, intended objectives, evidence of implementation/effectiveness, role/authority and phase.

- **Use precise cloud and framework terminology.** Preserve distinctions such as data residency vs. sovereignty, service vs. deployment model, authentication vs. authorization, elasticity vs. scalability, key ownership vs. custody, RTO vs. RPO, backup vs. replication, and privacy/legal requirements vs. contractual obligations. When the question invokes a specific standard or edition, use its definitions and distinguish current real-world usage where necessary. Do not universalize provider-specific behavior or jurisdiction-specific law.

- **Respect dark mode.** Any new shaded background you introduce beyond what's specified above must follow the rgba pattern. No solid light pastels as `background:` fills.

- **Identify and evaluate defects in after-answer explanations.** I often do not read the explanation shown after the quiz reveals its keyed answer. Evaluate any supplied explanation for the correct answer and distractors, even if I say I had no issues with the quiz. When a material flaw is educationally useful to address, add a dedicated callout on the back; make it understandable without my having read the source explanation.

  Make the provenance and target unmistakable. The callout should:

  1. Identify the source by name when known (for example, **WGU**, **Official Study Guide**, **CBK**, **Official Practice Tests**, or the actual question-bank publisher) and explicitly say that you are addressing its **after-answer explanation**, not the question stem or my reasoning. Identify the choice or specific claim being discussed.
  2. State what the source explanation actually said: use a brief accurate quotation if available and appropriate, or a faithful paraphrase clearly labeled as such. Include enough context to make the criticism understandable on its own. Do not invent, misquote, or attribute your own inference to the source.
  3. Explain precisely what is wrong or incomplete and why it matters. Distinguish a false claim from reasoning that is plausible but insufficient, asymmetric, or based on an unstated premise. Apply the same standard to competing choices.
  4. Provide the better discriminator grounded in the actual stem, if one exists. If no clean discriminator exists, say so rather than manufacturing certainty. State separately whether the concern is with the explanation, the keyed answer, or both; a weak rationale alone does not make the key wrong.

  For example, a title might read **📛 [Source] after-answer explanation — choice A**. The note can then say: “[Source] says [brief quote or faithful paraphrase]. This is insufficient because [specific reason]. The stronger distinction is [stem-grounded logic].” Adapt the wording to the actual item rather than forcing a template.

  Keep this callout separate from **Why not the others**. That section should explain why each choice does or does not fit; if mentioning the source's reasoning, attribute it accurately and do not present a defective claim as fact.

  **Do not flag reflexively.** An explanation that is terse or differs from your preferred wording is not automatically defective. If the after-answer explanation is absent, unreadable, or unavailable, do not suggest you evaluated it or invent its contents; explain the answer using available sources and identify any meaningful limitation. If the source identity or exact wording is uncertain, say so rather than guessing.

  If the after-answer explanation introduces a qualifier, permission, service/deployment model, responsibility allocation, provider capability, key-custody assumption, contract term, regulatory obligation or other premise absent from the stem **and that premise is necessary to make the keyed answer win**, identify it as a post-hoc premise. A valid observation that is not decisive should be described as insufficient rather than automatically false.

- **If the key itself appears wrong or the item is genuinely ambiguous, do not quietly rewrite history.** Preserve the quiz's keyed/intended answer for exam-review context, but clearly distinguish:
  
  - what the quiz keyed (with source attribution),
  - what the stem actually supports,
  - the strongest competing answer,
  - the relevant WGU/current CCSP/technical distinction, if material,
  - and the transferable rule I should learn.
  
  Do not teach a defective rationale as if it were a reusable exam rule.

---

## My interaction style

I'm brief and directive. Short confirmations, immediate pivots to the next task.

When I push back on content, I want substantive engagement — not capitulation, not deflection. I also don't want pushback merely for the sake of pushback. If there are flaws in the question, answer choices, answer key, or explanation, acknowledge those flaws and work that knowledge into substantive commentary on the back of the flashcard where it is educationally useful.

Aim for an exemplary exam score, not just passing.
