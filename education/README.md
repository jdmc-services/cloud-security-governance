# Should all 600 students retake the final?

**The Executive Technology Brief · Education · 03 | James D. McClain, MBA**

At 11:43 a.m., a student receives a submission receipt. Two minutes later the exam platform goes offline. At 12:25 p.m., the site returns, but the gradebook shows no submission. The student asks, “Do I have to take the whole exam again?”

[Open the five-case worksheet](exam-review.csv) or [download the CSV](https://raw.githubusercontent.com/jdmc-services/cloud-security-governance/main/education/exam-review.csv) and decide what you would tell that student.

## The decision

In this fictional college exercise, the standard 90-minute exam runs from 10:30 a.m. to noon. Some students have approved individual deadlines. The outage lasts 40 minutes. The standard cohort loses its final 15 minutes.

| Evidence at recovery | Students | Initial response |
| --- | ---: | --- |
| Complete, readable exam matched to a receipt | 480 | Preserve the submission |
| Valid draft with time remaining | 90 | Arrange a secure way to finish |
| Incomplete or conflicting records | 30 | Pause penalties and assign a reviewer |

A 90-minute retake for everyone would consume 900 student-hours at standard duration. The 480 verified submissions alone account for 720 of those hours. This comparison excludes extended time, scheduling and staff review. A targeted response still requires staff time and exam security checks.

## Run the exercise in 15 minutes

1. **Minutes 1–5.** Ask IT to preserve logs, receipts, answer versions and timer settings. Pause automatic zeros and answer release. The academic lead owns grading decisions. IT verifies the evidence.
2. **Minutes 6–10.** Complete the five synthetic worksheet rows. Record a decision, owner, evidence needed, next update and a sentence for the student. Count unused time from 11:45 to the individual deadline for active drafts. Verify whether answers became public before resuming an attempt.
3. **Minutes 11–15.** Compare your choices with the key. Decide what to do if a student cannot attend a same-day session. Use the institution’s approved assessment and accessibility procedures. Keep real records in restricted systems.

<details>
<summary><strong>Facilitator answer key</strong></summary>

| Case | Recommended action and evidence |
| --- | --- |
| E01 | The instructor preserves the complete attempt. IT checks the receipt ID against the saved exam, repairs gradebook sync and verifies the entry. No retake. |
| E02 | The exam coordinator verifies the saved draft and timer. Offer 15 minutes in a secure session if questions remain protected. |
| E03 | The authorized coordinator verifies the individual 12:30 deadline privately. Restore the 45 minutes remaining at interruption under equivalent accessible conditions. |
| E04 | The academic lead holds the grade. IT traces the receipt to the submission log and backups. If recovery fails, offer an equivalent assessment under institutional policy. |
| E05 | The instructor avoids reopening exposed items. Arrange an equivalent assessment of unfinished work with the remaining 15 minutes and an approved alternative time. |

**Debrief:** E01 and E04 both have receipts. Only E01 has a verified answer file. A blank gradebook alone cannot distinguish the two.

</details>

## Message to students

> We’re reviewing the interruption to today’s final. We’ve paused automatic penalties. Please keep your receipt and wait for instructions before trying again. We’ll update you through the course announcement channel by 1 p.m. Use the private support channel if you need an alternative time or want us to review your record.

## Measure recovery

By 1 p.m., aim to give all 600 students a confirmed outcome or a named reviewer and next update. Track unresolved cases separately. Before closing, verify every grade or approved alternative, check for incorrect zeros and document appeals. Record how long it took to resolve the last case.
