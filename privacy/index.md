---
title: PT Log Privacy Policy
---

<!-- Generated from the PT Log policy source; do not edit by hand. -->

# Privacy Policy

PT Log · Effective 4 December 2026

Developer: Markus Lautala (independent developer) · Contact: [ptlog.support@gmail.com](mailto:ptlog.support@gmail.com)

### In short

- PT Log keeps your training records on your iPhone, and Apple's iPhone backups include them (see "iPhone backups"
  below). There is no account to create, and the developer does not receive your training data.
- The app has no advertising, no analytics and no tracking.
- Connecting Polar is optional. The app works fully without it.

### What the app stores on your iPhone

- The plans you import, the sessions and sets you log, your notes, your exercise list and your settings.
- If you connect Polar: the Polar data you sync, which is training sessions, sleep, Nightly Recharge and Cardio Load.
  A downloaded training session can include its GPS route,
  its samples (such as heart rate over time) and its pause times. The app uses the GPS route in the iPhone's memory
  while it processes the download, and does not save Polar GPS routes to its database. Before it saves Polar's
  training-session responses, it removes the route and the other fields in them that are identified as location data,
  such as latitude, longitude or GPS position. It keeps the results of the samples and pause times on your iPhone, for
  laps and stored session facts. They leave your iPhone through the Polar connection itself, in a backup or export you
  choose to make, or in an iPhone backup (below).
- If you restore a backup made with the PT training log app, the route and terrain
  information in that backup is kept on your iPhone with your other records. It is included in the backups you make
  later. The coach training-log export can include route summaries, such as ascent, descent and distance, but not a
  route's coordinates. **Export complete data** includes your stored records, including the coordinates of any saved
  routes restored from that backup.
- The Polar data PT Log keeps
  includes your sleep score, Nightly Recharge status and recovery indicator, Cardio Load status, ratio, strain and
  tolerance, and, for training sessions, heart rate, heart-rate zones, laps and session facts. Polar's daily sleep and
  recovery responses can contain more detail; PT Log does not save it.
- The credential that keeps Polar connected. It is held in the iPhone's Keychain, on this device only, and is never
  included in a backup or an export.

### Polar (optional)

- **Signing in.** You sign in to Polar in Apple's secure web sign-in window. The app never sees your Polar password.
- **What the app can read.** The app asks for read-only access to your training sessions, sleep, Nightly Recharge and
  training load. It cannot change anything in your Polar account. PT Log reads these from Polar's AccessLink service using
  four read-only permissions: training sessions, sleep, Nightly Recharge and training load.
- **Where the data goes.** Your data travels directly between your iPhone and Polar, and is stored on your iPhone (and
  in Apple's iPhone backups, see "iPhone backups" below). Polar's own privacy policy applies to your Polar account.
- **Credit.** Training, sleep and recovery data imported through the Polar connection are provided by Polar.
- **The token service.**
  - To finish signing in, and to keep the connection active, the app uses a small token service run by the developer
    and hosted by Vercel.
  - The service receives either the one-time code that Polar issues after you sign in, or the renewal code your iPhone
    holds. It obtains access from Polar and passes it straight back to your iPhone.
  - The service itself saves nothing it handles, and it never receives your training data. Its host's technical logs
    are described below.
- **What the host handles.** The connection service handles only the sign-in and renewal codes needed to establish and
  keep your Polar connection, the access it obtains for your iPhone, and the technical information that comes with an
  internet request. Your training and health data never pass through it. The developer's service does not save the codes
  or access it handles; the host's technical logs are described below. Vercel hosts the service under its published Terms
  of Service and Privacy Notice, which include a commitment to reasonable security safeguards for its services. Those are
  Vercel's own terms: they also allow Vercel to use technical service data, including logs, for its own purposes.

**Hosting and technical logs**

PT Log uses a token service hosted by Vercel to establish and maintain your optional Polar connection.

The hosting service records technical request information, including timestamps, request paths, response status and browser or application information. On the current hosting plan, runtime logs are available to the developer for approximately one hour. PT Log does not configure external log forwarding.

If the Polar sign-in returns to a web page instead of opening the app directly, the hosting logs may also contain the one-time authorisation code and associated sign-in parameters.

Network requests necessarily involve processing IP addresses. These addresses were not visible in the developer's inspected runtime-log view.

The developer uses these logs only to operate, troubleshoot and secure the connection service, and not for advertising or tracking.

### Exports, sharing and backups

- **Exports happen only when you choose.** You can export a training log, for example to share with an AI coach, or
  save a backup file. It goes where you send or save it, and that recipient's or location's terms then apply. An export
  can include your Polar data. A training log export includes your logged training and, where present, Polar sleep,
  recovery, training-load and session values. A complete data export or backup also includes the stored Polar records.
- **Copy and paste.** The app puts text on the clipboard only when you tap a Copy button, for example in Coach setup or
  Export log. It reads the clipboard only when you tap Apple's Paste button while importing a plan.
- **Backups.** A backup holds your records, including synced Polar data. It does not hold the Polar credential, or
  settings that belong to this iPhone only. The app makes no scheduled or background backups. Before it restores a
  backup, it first saves a safety copy of your current data to the backup location you chose.
- **iPhone backups.** If you back up your iPhone with
  iCloud Backup or to a computer, Apple's backup includes PT Log's data, including synced Polar health data. Those
  backups are controlled by you and Apple, not by the developer. Deleting the app does not by itself delete earlier
  iPhone backups.

### What the app does not do

- It has no advertising, no analytics, no tracking and no third-party software that collects data.
- It does not use your iPhone's location services.
- The app connects to the internet only to sign in to Polar, to keep that
  connection active through the token service, and to download your Polar data. It makes no other network connections.
- It has no account, and the developer cannot see your records.
- For App Store users who choose in iOS Settings to share analytics with app developers, Apple may provide crash reports
  and diagnostic information about PT Log to the developer. TestFlight testers automatically share crash reports with the
  developer, even if that sharing setting is off. This reporting is provided by Apple; PT Log does not include its own
  analytics or crash-reporting SDK. Apple's privacy policy applies.

### Keeping and deleting your data

- **Your records stay on your iPhone.** Your training records are stored locally on your iPhone. You
  can delete supported records within the app. Some retained data, including route data restored from a backup, cannot be
  deleted individually in this version. Deleting the app removes its locally stored records. Backup and export files you
  have saved elsewhere are not removed automatically, and earlier iPhone backups keep their copy (see "iPhone backups").
- **The Polar credential after deleting the app.** It can stay in the iPhone's Keychain until you reinstall the app (it
  is then removed) or erase the iPhone. Deleting the app does not ask Polar to end the app's access.
- **Disconnecting.** Disconnecting Polar in PT Log removes the connection from this iPhone: it stops synchronisation on
  this device and removes its saved sign-in. Your imported Polar data remains on your iPhone; it cannot be deleted individually in
  this version, and deleting the app removes it. Disconnecting makes no request to Polar or to the token service.
- **Ending access at Polar.** To ask Polar to end **PT Log**'s access, open Polar Flow → Settings →
  Connected Services and select **Disconnect** next to **PT Log** (<https://flow.polar.com/settings/authorizations>).
  Access that was already issued may continue for a time. To stop this iPhone from syncing, also Disconnect in PT Log.
  Data already downloaded stays on your iPhone until you delete the app. Deleting the app, or disconnecting in PT Log, does
  not ask Polar to end the app's access.

### Your choices and requests

- You can use the app without Polar, or connect Polar, or ask Polar to end the app's access, at any time.
- The developer holds no account or training data about you. The information the developer may hold is limited to
  technical request logs from the token service, as described above, and any support messages you send us. You can
  contact us about that information.
- Polar data imported into PT Log is stored on your iPhone and may also be present in backups or exports you choose to
  create, and in iPhone backups. Deleting the app removes its local records, but backups and exports saved elsewhere,
  and earlier iPhone backups, must be deleted separately. To ask Polar to end the app's access, disconnect it in Polar Flow as described above.
- Questions or requests: email [ptlog.support@gmail.com](mailto:ptlog.support@gmail.com). A message you send is used only to answer your request. It is
  deleted once the request is resolved, and at the latest after 12 months.

### Changes and notices

- Changes to this policy are shown by a new effective date here, and in the app's release notes.
- If a security incident affects the Polar connection, a notice is posted on the Support page and in the next release
  notes.

