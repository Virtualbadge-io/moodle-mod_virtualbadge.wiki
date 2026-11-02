# Virtualbadge for Moodle: Administration

Installation, configuration and operation of the plugin `mod_virtualbadge`. For trainers: [Guide for trainers](Guide-for-trainers).

## How it works

The plugin is an activity in a course. It links a course to a template in Virtualbadge.io. As soon as participants meet the condition, Moodle issues the certificate through the Virtualbadge API and shows the link in the activity. Virtualbadge.io issues certificates and badges as Open Badges and W3C Verifiable Credentials, and for the EU Digital Identity Wallet (EUDI Wallet) as SD-JWT VC and mdoc. Participants can add them to the EUDI Wallet or save them to the wallet app on their smartphone.

```mermaid
flowchart LR
    subgraph Moodle
        A[Course completion<br/>Grade<br/>Release] --> B[Virtualbadge activity]
        B --> C[(Queue<br/>Moodle tasks)]
        C --> D[Plugin<br/>API client]
    end
    D -- "HTTPS, API key of the organisation" --> E[Virtualbadge.io<br/>API v2]
    E -- "ID, certificate link, status" --> D
    E -- "Email with link" --> F[Participants]
    B -- "Link to the certificate" --> F
```

- Moodle always opens the connection. Virtualbadge never calls Moodle, no inbound firewall rules are needed.
- Requests are sent in the background by Moodle tasks (cron). Course completion does not wait for Virtualbadge.
- Every issue carries a Moodle reference. If a connection breaks, the next attempt finds the certificate already created and does not issue it twice.

### Issuing a certificate

```mermaid
sequenceDiagram
    participant P as Participant
    participant M as Moodle
    participant V as Virtualbadge API
    P->>M: completes the course
    M->>M: issue queued
    Note over M: Moodle task (cron)
    M->>V: GET certificate/ (template and fields, cached for 10 min)
    M->>V: POST recipient/ (name, email, field values, reference)
    V-->>M: recipient ID and certificate link
    M-->>P: link in the activity
    V-->>P: email with link (if enabled)
    loop until the document is generated
        M->>V: GET recipient/{id}/
    end
    M->>M: status "Issued", activity complete
```

Further calls on request of trainers:

| Action | Call | Effect in Virtualbadge |
|---|---|---|
| Send email again | `POST recipient/{id}/send-email/` | same email once more, at most 10 times per certificate, no credit |
| Issue again | `POST recipient/{id}/replace/` | new certificate with current data, the old one becomes invalid, 1 credit |

## Requirements

| Item | Requirement |
|---|---|
| Moodle | 4.5 to 5.3 |
| Cron | runs at least every minute (`admin/cli/cron.php`) |
| Network | outbound HTTPS to `api.virtualbadge.io`, port 443 |
| Virtualbadge | organisation with API access, at least one active template, enough credits |
| API key | Virtualbadge admin panel, Account Settings, Integration |

Every issue and every reissue uses one credit in Virtualbadge. Read requests and sending the email again are free.

## Installation

### Through the Moodle interface

1. Site administration > Plugins > Install plugins.
2. Upload `mod_virtualbadge_<version>.zip`, "Install plugin from the ZIP file".
3. Confirm the validation, then "Upgrade Moodle database now".

If installing from the interface is disabled (`$CFG->disableupdateautodeploy`), use the file system.

### Through the file system

```
cd /var/www/moodle
unzip mod_virtualbadge_<version>.zip -d public/mod/
sudo -u www-data php admin/cli/upgrade.php --non-interactive
```

Up to Moodle 5.0 the plugin goes to `mod/virtualbadge` instead of `public/mod/virtualbadge`. The ZIP contains the folder `virtualbadge`.

### Updating

Same as the installation. Moodle detects the new version and updates the database. Settings and issued certificates are kept.

## Configuration

Site administration > Plugins > Activity modules > Virtualbadge.

### One organisation (usual case)

| Setting | Value |
|---|---|
| API key | key of the Virtualbadge organisation |
| API address | keep `https://api.virtualbadge.io` |
| Calls per hour | default 200, enter the limit agreed with Virtualbadge |
| Date format | format of dates in template fields: DD.MM.YYYY (default), YYYY-MM-DD, MM/DD/YYYY or the format of the site language |

Then add a Virtualbadge activity to a course. If the templates of the organisation appear in the list, the connection works.

### Several organisations

For sites that issue on behalf of several Virtualbadge organisations, for example their own academy and partners.

```mermaid
flowchart LR
    K1[Category<br/>Further education] --> O1[main<br/>API key 1]
    K2[Category<br/>Partner academy] --> O2[partner<br/>API key 2]
    K3[other categories] --> O1
    O1 --> V[Virtualbadge.io]
    O2 --> V
```

1. **Organisations**: one line per organisation, `key|name`, for example `partner|Partner academy`. Save.
2. For each organisation the fields **API key: name** and **Calls per hour: name** appear. Enter the key and save.
3. **Course categories**: one line per mapping, `category = key`. The category is given by its ID number or its id. Subcategories inherit the mapping.

Courses without a mapping use the main organisation `main`. The organisation of the course category is binding: trainers see no selection in the activity form and cannot issue through another organisation and cause costs there. Choosing another organisation needs the capability `mod/virtualbadge:chooseorg`; no role has it by default, the administration grants it explicitly, for example as an extra role in the course category.

### Capabilities

| Capability | Default | Purpose |
|---|---|---|
| `mod/virtualbadge:addinstance` | teacher, manager | add the activity |
| `mod/virtualbadge:view` | all course roles | see the activity |
| `mod/virtualbadge:receive` | student | receive a certificate |
| `mod/virtualbadge:chooseorg` | none | choose another organisation than the one of the course category in the activity form |
| `mod/virtualbadge:viewstatus` | teacher, non-editing teacher, manager | see the status list of all participants |
| `mod/virtualbadge:manage` | teacher, manager | release, send again, issue again, issue retroactively |

Only users with `receive` get a certificate. Trainers who complete a course for testing do not trigger an issue.

### Fields for templates

The activity fills the fields of a template with Moodle data. If Moodle has no such data yet, add a field:

- Data per person (for example date of birth): Site administration > Users > User profile fields.
- Data per course (for example location, duration, teaching units): Site administration > Courses > Course custom fields.

A field with the same name as the template field is mapped automatically in the activity.

Profile fields with the visibility "Not visible" are not offered by the activity, not even as placeholder in fixed text. All other profile fields can be chosen by trainers. The value then appears on the certificate, which trainers can also see through the validation page.

## Operation

### Background tasks

| Task | Purpose |
|---|---|
| `\mod_virtualbadge\task\issue_certificate` | issue or replace a certificate |
| `\mod_virtualbadge\task\check_status` | check the status until the document is generated (after 30 seconds, 1, 2, 5, 15 and 30 minutes, then hourly) |
| `\mod_virtualbadge\task\verify_issues` | hourly, scheduled: check issued certificates |

The first two are listed under Site administration > Server > Tasks > Ad hoc tasks, the check under Scheduled tasks.

### Check against Virtualbadge

Certificates can also be revoked, replaced or deleted in the Virtualbadge admin panel. The check looks at every issued certificate about once a day:

| In Virtualbadge | In Moodle |
|---|---|
| valid | unchanged |
| revoked | status "Revoked", participants no longer see a link |
| replaced in the admin panel | Moodle takes over the new certificate and its link |
| deleted | status "Deleted in Virtualbadge", trainers can issue a new certificate |

Each run uses at most a tenth of the calls per hour of an organisation (20 checks per hour or 480 per day at 200). Issuing always comes first. With more issued certificates a full round takes longer, a higher limit makes it shorter.

### Errors and retries

| Cause | Behaviour |
|---|---|
| Virtualbadge not reachable, server error | status "Retrying", up to 10 automatic attempts |
| Limit reached | status "Retrying", sent as soon as the limit allows it, does not count as an attempt |
| Field value empty in Moodle, for example no course end date | status "Error", nothing sent to Virtualbadge |
| Template has new fields without mapping | status "Error", warning in the activity |
| Template deactivated in Virtualbadge | status "Error" |
| API key wrong or without rights | status "Error" with a hint to the API key |

The error message is shown in the status list of the activity. After fixing it, use "Retry issuing" there.

Site administration > Reports > System status shows the check **Virtualbadge certificates** for all courses:

| Status | Meaning |
|---|---|
| OK | no errors, number of certificates issued in the last 24 hours |
| Warning | certificates are being retried, or failed earlier and are still not issued |
| Error | certificates failed in the last 24 hours |
| N/A | no API key configured |

"More info" shows the number of certificates per status on the whole site and lists the affected activities with the number of failed and retried certificates and the latest error, with a link to the status list. Monitoring tools that read the Moodle system status pick up the check as well.

### Limits

- Calls per hour and API key: default 200, configurable per organisation under **Calls per hour**. Enter the limit agreed with Virtualbadge, 0 turns the limit in the plugin off. When the limit is reached, the plugin waits and sends as soon as the limit frees a call.
- One certificate takes 2 to 3 calls (issue, one or two status checks). With 200 calls that is about 70 to 100 certificates per hour, minus at most 20 calls for the check.
- Templates are cached for 10 minutes. New fields of a template are visible at once with "Reload templates" in the activity form.

### Logs

Events in the Moodle log: Certificate issued, Issuing a certificate failed (with the error message), Certificate replaced (with old and new ID), Certificate email requested again, Certificate not issued (with the reason: no email address, grade below the minimum, no access to the activity).

### Backup, course reset, privacy

- Course backup: activity with field mapping. With user data also the issued certificates (ID and links).
- Restore checks the data of the backup: an organisation the restoring user may not choose, or that does not exist on the site, is replaced by the organisation of the course category. Restored certificates stay in the organisation they were issued in. Mappings to sources that do not exist are removed and have to be set again in the activity. Links are only taken over as https.
- Course reset: option "Delete issue records". Only Moodle records are deleted, the certificates in Virtualbadge stay valid. Certificates issued after the reset are new ones, independent of the earlier ones.
- Sent to Virtualbadge: name, email, completion date, values of the mapped fields and a Moodle reference. The plugin declares this through the Moodle privacy API.
- Deleting data in Moodle does not revoke certificates in Virtualbadge. Revoke them in the Virtualbadge admin panel.

### Security of the API key

The API key is stored encrypted in the Moodle database. After saving, Moodle no longer shows it, only "(Set and encrypted)"; to change it, enter the new key. The encryption key is stored in `moodledata` (`secret/key/sodium.key`); take it along when moving the site, otherwise enter the API key again. The API key has the rights of the organisation in Virtualbadge. If it may have been misused, generate a new key in the Virtualbadge admin panel and replace it in Moodle. Cron processes that are already running keep using the old key until they end, usually a few minutes.

The log of configuration changes only contains the encrypted value. When exporting admin presets, still do not choose "Include settings with passwords".

The status list shows email addresses only if the site shows them to trainers (setting "Show user identity", `showuseridentity`).

## Uninstalling

Site administration > Plugins > Plugins overview > Virtualbadge > Uninstall. Moodle deletes the activities and the issue records. Certificates in Virtualbadge stay valid.
