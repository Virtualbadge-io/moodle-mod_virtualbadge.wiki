# Virtualbadge for Moodle: Guide for trainers

Issue certificates and badges from Virtualbadge.io in a Moodle course. Installation and configuration: [Administration](Administration).

## Overview

```mermaid
flowchart LR
    A[Template in<br/>Virtualbadge] --> B[Activity in the course<br/>map fields]
    B --> C{Condition<br/>met?}
    C -- yes --> D[Certificate<br/>issued]
    D --> E[Link in Moodle<br/>and by email]
    D --> F[Status list<br/>for trainers]
```

The template with layout and fields is designed in Virtualbadge. In Moodle you decide when a certificate is issued and where the values for the fields come from.

## Adding the activity

1. In the course turn editing on, "Add an activity or resource", **Virtualbadge**.
2. Enter a name, for example "Certificate Quality Management".
3. Under **Certificate or badge** choose the **Template**. The list shows the active templates of the organisation.
4. Map the fields of the template (next section).
5. Choose **Issue on**.
6. **Email from Virtualbadge** (default: on): Virtualbadge sends an email with the link when a certificate is issued and when it is issued again. When it is off, participants see the link only in Moodle. The setting applies to future issuing; "Send email again" works regardless of it. Text and sender of the email are set by the organisation in Virtualbadge.
7. Save.

If a template was just created or changed in Virtualbadge, use **Reload templates** to update the list. Entries in the form are kept.

## Mapping fields

For each field of the template a selection shows where the value comes from.

| Source | Examples | Value |
|---|---|---|
| Fixed text | "9 teaching units", "Hamburg" | the same for everyone, placeholders such as `{course}` or `{coursestartdate}` are possible |
| Participant | first name, last name, city, institution, custom profile fields such as date of birth | per person from the profile |
| Course and completion | course name, course ID number, course start date, course end date, custom course fields, completion date, course grade (%), course total (points), maximum course total (points) | from the course settings, the gradebook or the completion |
| Grade items | every grade item of the course, for example "Final quiz (points)" and "Final quiz (%)" | result of the person in this quiz or assignment |

The plugin always sends name and email of the person, they need no mapping.

The course total in points is the total of the course grade, the sum of several quizzes. To get the points of the questions, set the maximum grade of the quiz to the sum of the question points; otherwise Moodle scales the points to the maximum grade.

If a template field has the same name as a Moodle field ("Course ID", "Start", "End", "Location"), it is preselected. Dates are sent to Virtualbadge as `DD.MM.YYYY`.

**Important:** If a mapped value is empty in Moodle, for example no course end date, nothing is issued. The status list then shows which field is missing. Fill in the course settings and custom course fields before the first participant completes.

## When a certificate is issued

| Issue on | Behaviour |
|---|---|
| Course completion | as soon as Moodle marks the course as completed for the person. Course completion must be set up in the course |
| Course completion, after release by a trainer | the status list shows "Course completed …", the certificate is only issued after "Release" or "Release all …". The certificate carries the date of course completion |
| Minimum grade | as soon as the chosen **Grade** reaches the percentage. Grade is the course total or a single grade item, for example the final quiz. This allows one badge per quiz |
| Manual release by a trainer | only when you click "Release" in the status list, independent of course completion, for example for classroom events. The date of the release is used |

If only the first quiz attempt should count, set **Attempts allowed: 1** or **Grading method: First attempt** in the quiz and choose this quiz as **Grade**. With "First attempt" participants may keep practising, the certificate depends on the first result.

Under activity completion, **Certificate issued** can be chosen as a condition. If this activity is also part of the course completion, the plugin issues as soon as all other conditions are met.

If the activity is added to a running course, the status list shows how many participants already meet the condition. **Issue to … participants** gives them their certificate retroactively. With more than 50 people Moodle queues the certificates in the background, they appear in the status list within a few minutes.

## What participants see

After the issue the activity shows:

- **Open certificate**: page of the certificate in Virtualbadge with download and sharing
- **Validation page**: public page where others can check that the certificate is genuine

Before that it shows whether the certificate is still being created or which condition is missing.

## Status list

The activity shows trainers all participants with their status:

| Status | Meaning |
|---|---|
| Not issued | condition not met yet |
| Queued | will be sent shortly |
| Being created | created in Virtualbadge, the link works, the document is being generated. Usually changes to "Issued" after 30 to 60 seconds |
| Issued | done |
| Retrying | Virtualbadge was briefly not reachable, Moodle tries again automatically |
| Error | not issued, the reason is shown next to it |
| Revoked | revoked or replaced in Virtualbadge |
| Deleted in Virtualbadge | deleted in the Virtualbadge admin panel, the link no longer works |

Moodle checks issued certificates against Virtualbadge about once a day. If a certificate is replaced in the admin panel, Moodle takes over the new one automatically.

### Actions

| Button | When | Effect |
|---|---|---|
| Release | manual release, or course completed with "after release" | issues the certificate |
| Release all … | "after release", several people have completed | issues to everyone who has completed the course |
| Release selected or Issue to selected | checkboxes in front of the names are ticked | issues only to the ticked people. The checkbox in the header selects all. Offered only for people who can be released or already meet the condition |
| Retry issuing | Error | new attempt, for example after a missing course end date has been entered |
| Issue new certificate | Deleted in Virtualbadge | issues a new certificate with the current data. Uses one credit |
| Send email again | Issued | Virtualbadge sends the email once more to the original address. No new certificate, no credit, at most 10 times |
| Issue again | Issued | new certificate with the current data from Moodle. The old one becomes invalid in Virtualbadge. Uses one credit |

```mermaid
flowchart LR
    A[Certificate A<br/>valid] -- Issue again --> B[Certificate B<br/>valid, replaces A]
    A -. becomes .-> C[Certificate A<br/>invalid]
```

Typical cases:

- **Email not received**: Send email again. Ask the person to check the spam folder first.
- **Name or course data wrong**: correct it in Moodle (profile, course settings, mapping in the activity), then Issue again.
- **New email address**: change the address in the profile, then Issue again. Send email again always uses the old address.

A replaced certificate is marked "Replaces an earlier certificate" in the list.

### Why was no certificate issued?

If someone meets the condition but receives no certificate, the reason is in the log: Course > Reports > Logs, event "Certificate not issued".

| Reason in the log | What to do |
|---|---|
| no email address | enter an email address in the profile, then release or issue retroactively. Until then the person is not counted in "Issue to … participants" |
| grade is below the minimum grade | only from the minimum grade on; after a better grade Moodle issues by itself |
| not enrolled, may not receive certificates or cannot access the activity | check the student role, the activity is visible and has no restriction the person does not meet |

Issue again needs changed data. If name, email and all field values are unchanged, Virtualbadge refuses to replace the certificate. The current certificate stays valid, the status list shows "Not issued again: the data has not changed …", and no credit is used.

## Example: mandatory training with badge and certificate

Course "Data protection training 2026" with a page and a quiz (5 questions, 20 points in total, passed from 16). Course completion: page viewed and quiz passed.

| | Badge | Certificate |
|---|---|---|
| Template in Virtualbadge | fields `Course`, `Points`, `Maximum points` | fields `Staff number`, `Date`, `Course`, `Course ID`, `Teaching units`, `Trainer`, `Valid until` |
| Sources in Moodle | course name, course total (points), maximum course total (points) | profile field, completion date, course name, course ID number, three custom course fields |
| Issue on | minimum grade 80 % in the course total or in the quiz | course completion, after release by a trainer |
| Result | right after the quiz, for example "18 of 20 points" | after "Release", with the date of course completion |

## Warning "Template has fields that are not mapped"

If fields were added to the template in Virtualbadge, the activity stops issuing until the new fields are mapped. Open the form with **Edit settings** in the warning, **Reload templates**, map the fields, save. Then send the affected issues again with **Retry issuing**.

Virtualbadge only allows new or renamed fields as long as the template has no recipients. The warning therefore mostly appears when a new template is changed after the activity was created.
