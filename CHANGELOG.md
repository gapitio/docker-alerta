## v4.3.0
### Feat
- add endpoint to list alert attribute keys (`GET /alerts/attributes`)
- list known alert attributes in the alerts filter, keeping attributes already used in the filter being edited
- add reserved `alerta:system` user as owner of API keys used by the application itself
- create the housekeeping API key for the `alerta:system` user instead of the first admin user

### Fix
- bind attribute keys and escape wildcards in attribute filters so values match literally
- keep bind variables separate for array filters sharing a column, and support `field!=value` for array filters
- treat alerts without custom tags as empty instead of dropping them in exclude filters
- return an error when creating a user fails instead of silently ignoring it
- return HTTP 400 instead of 500 when updating a user to a reserved login

## v4.2.0
### Feat
- add SMSEagle notification channel type
- add calendar view (monthly/weekly) to the on-call page
- add UTC offset for on-call times so shifts follow the creator's timezone
- include phone numbers when fetching user emails
- allow free-text tags in notification and escalation rules
- add possibility to set a custom user for API keys
- add OIDC roles to saved users
- add page-size "all" for the alerts search view
- add return-keys for alerts to reduce the amount of data sent
- log database notices raised during schema setup

### Fix
- make user login and email case-insensitive
- return HTTP 422 when an LDAP user is missing a required attribute
- handle verify and CA bundle path in notification channels
- allow updating notification channels
- update names for users and groups in notification channel test
- add correct phone numbers for my-link-xml notification history
- add utf-8 encoding for link-mobility-xml
- do not hide delete button when alerta runs without authentication
- make color of icons on primary background white
- show long item names in profile info

## V4.1.3
### Fix
- keep note icon on same line as status chip in alert list

## V4.1.2
### Feat
- add sort by id for alerts to prevent alerts from changing order when all sorting fields are the same

## V4.1.1
### Feat
- add support for using API-keys for twilio notification channels

### Fix
- fix redirects for nginx

## v4.1.0
### Feat
- add close action for alerta_isa_18_2 alarm model
- add scopes for alert actions
- add more sorting for notificatino rule table
- add support for multiple values for attribute columns in alerts filter
- add subject field for emails
- add oidc ssl verify config
- change browser "dialogs" to custom dialogs
- add unit options when setting timeout for actions
- remove actions from table when showing a lot of alerts
- hide user-defined filter tab when filter is not user-defined
- rename user-defined tab to User Filter

### Fix
- add correct count of filtertabs
- do not allow negative timeout for alerts
- return not found when looking for unknown notification rule history
- lookup of users no longer throw error when the user email is None in notification rules/when sending notifications
- change all "old" api-keys that uses the notification_ scopes to use notification. scopes
- api-keys use login instead of email
- hide chips that are "behind" notes in alert details
- auto remove illegal sorting of tables
- add empty redirect page for login popups instead of throwing error for not finding the backend
- make toggles show fully in all pages
- make notification history links work again

## v4.0.1
### Fix
- fix refresh of pages with URL containing "/"
- set current tab to user-defined when changing filter through the alert detail page
- fix decoding of hash in the history page

## v4.0.0
### Feat
- remove unused fields for alerts:
    - type
    - group
    - repeat
    - trendIndication
- remove the correlate of events
- add editable filter tabs for alerts and history views/tables
- add support for adding custom OIDC scopes
- change the alert timeout field to only track the timeout for shelved/acked
- add popups with timeout and text for shelve and ack actions. Default setting for ack popup is false, can be changed by setting ack_timeout=true in frontend-config(alerta.conf).
- remove unused statuses
    - DSUPR
    - OOSRV
- change the check for OOSRV to shelved when checking which statuses to ignore in notification rules. This means that shelved alarms will always be ignored in notification rules.
- make detail page simpler by hiding unnecessary information and restructure to show the most important information at the top
- changen the clickable details to fill out the alert filter instead of creating a search
- hide alert and history search by default. This is a user setting
- make attributes sortable in the alert list/table
- change confirm to custom popup/dialog
- add a restriction for the height and width of the description/text field in the alerts table and the alert detail page
- open URLs starting with http:// or https:// in a new tab rather than adding as a filter in the alert detail page

### Fix
- make edit-date(date-fields in dialogs) clearable

## v3.2.2
### Feat
- add subpath/base url for frontend
- make edit-date fields clearable
- change on-calls to always check repeat-lists, time of day, and the date.

### Fix
- change the name from "End Time" to "Months" for the repeat months field in the on-call add dialog

## v3.2.1
### Fix
- change status from wildcard to exact match in alert and history filter

## v3.2.0
### Feat
- add config to hide pages in navigation drawer
- add export of alert config like notification rules, escalation rules, etc.
- add URL hash for filters
- add dialog for exporting history and alerts
- add watch switch for only showing watched alerts in alert table
- add partial search for fields in history and alerts filter
- make navigation drawer/sidebar collapseable
- add bulk post, delete and action for alerts

### Fix
- add correct sort by for all tables
- remove attributes and history from alert-export
- remove double fetch of notification rules when updating pagination
- remove notification sends without receivers
- add correct height for notification history table
- remove loading bar from notification rule table when fetching notification rules
- change clickable element from column to text in alert details
- add new favicon
- add correct padding and table height for all tables
- make environments filter work for history table
- add alert id for history table. Used for selecting the correct detail page
- fix history filter fields


## v3.1.4
### Feat
- add note icons next to status

### Fix
- select distinct notification groups

## v3.1.3
### Fix
- fix height of alert detail page. Action buttons do not disappear.
- fix table height for notification history
- fix the environment tab to show the current environment from the filter
- add a use on-call switch for notification rule
- update emails of notification rules, groups, and on-calls when changing a user's email

## v3.1.2
### Fix
- get user email from user_email column instead of the ID column of the notification send table. user_email is a reference to the users table and will always be correct.

## v3.1.1
### Fix
- add color theme for alert colors from "default" config. Change warning to yellow, add green color for ack and add blue color for informational

## v3.1.0
### Feat
- add text areas instead of text for messages to support multi-line messages
- add SendGrid support for multi-line messages. Automatically changes newlines (\n) with breaklines (\<br>) in backend
- change users IDs to users' emails in notification groups, notification rules, and oncalls.
- add backend view for users' emails.
- add scope hierarchy to scopes. Split scopes on ".", to make "read:notification" have access to all "read:notification.*"

### Fix
- add correct perms for buttons and pages in frontend
- remove unnecessary call to get users in the notification send page. Remove admin:users scope from the notification send page
- add a new object instead of a reference to another object when adding a new line in edit groups(triggers/tags)

## v3.0.0
### Feat
- new UI for the frontend
- update vuetify version
- update vue version
- add filter to more pages

## v2.3.0
### Feat
- add a button that opens a table dialog for showing which alerts can trigger a notification in the notification add dialog
- change tags to be always updated when sent in
- add customTags to implement "saving" tags
- show all affected notification rules when deleting a notification group
- add support for external heartbeat container/service

### Fix
- show all notification group IDs in the notification rule table and notification add/edit dialog
- remove the notification group ID from all notification rules when deleting a notification group

## v2.2.3

### Fix
- set status of alert with null status to closed at startup

## v2.2.2

### Feat
- the heartbeat script deletes heartbeat alerts that do not have a corresponding heartbeat

### Fix
- the heartbeat script enforces the "Heartbeats" environment.
    Heartbeats with an environment attribute appear in the alerts list with the environment: Heartbeats (attributes.environment)

## v2.2.1

### Fix
- add update of bearer(myLink token) when testing notification channels 

## v2.2.0

### Feat
- add filter search for each column in alert table

### Fix
- fix environment tabs for alert history table

## v2.1.0

### Feat
- add and/or logic for tags in notification rules
- add filter for sent status in notification history
- add and/or logic for tags in escalation rules
- add removal of notes when alert is closed
- add notification send for sending custom mail, sms
- add backend search for notification history
- add information dialogs and tooltips for notification and escalation
- add dialog for notification rules activate
- add confirm for closing dialogs when the data in the dialog is changed
- add information about which notification rules are activated/deactivated in buld deactivate/activate notification rules
- remove twilio and sendgrid libraries. Add simple requests for sending mail and sms
- add notification rule history to track changes of notification rules

### Fix
- fix length of users, phone numbers/mails in notification groups to always use all listed mails/phone numbers without requiring the same amount of phone numbers and mails
- add more checks for trigger text to select the correct trigger text when there are more advanced triggers
- select correct users/notification rules in test of notification channel
- remove option for repeat type in on-call
- fix authentication for export of reports
- change time to utc when creating on calls
- add header and footer for notification/escalation dialogs

## v2.0.3

### Fix

- remove + 'd' from mylink bearer

## v2.0.2

### Feat

- add phone numbers and emails to notification groups

### Fix

- set default status(closed) when alerts are received for the first time with default normal severity(normal) when using ALERTA_ISA_16_2 alarm model
- add error handling of searhces for alerts. Instead of throwing error when a search fail, it is logged as info.

## v2.0.1

### Fix

- update api token for myLink channels 10 minutes before the token timeout

## v2.0.0

### Feat

- add text field to each trigger by merging advanced_notification, status and severity into triggers with text field
- add export of the top n offenders, flapping and standing reports
- add bulk activation/deactivation of notification rules

## v1.6.2

### Fix

- remove housekeeping script from docker alerta to remove expired history when the housekeeping is not deleting expired alerts

## v1.6.1

### Feat

- enable edit of emails when using LDAP
- add info about which version is running

### Fix

- add "unack" to the open status check to enable the ACK action when the alert status is "unack"
- remove unused notification channel types link_mobility and jira

## v1.6.0

### Feat

- add notification delay

### Fix

- remove null variables from excluded_tags in notification rules
- show correct count of notification history and fix pagination of notification history

## v1.5.1

### Feat

- add bulk note for alerts
- add excluded tags for notification rules
- add search for history view

### Fix

- remove/hide forbidden actions
- fix handling of actions in alerta ISA 18 2 alarm model

## v1.5.0

### Feat

- add notification history


## v1.4.3

### Fix

- check status without ignoring active status of notification rules


## v1.4.2

### Feat

- add mylink notification channel for new link mobility api


## v1.4.1

### Feat

- add searchable fields for notification rules


## v1.4.0

### Feat

- add reactivation of inactive rules
- add notification groups to use instead of user groups
- add status change as trigger for notification rules

### Fix

- fix pagination for notification rules
