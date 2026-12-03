# Privacy Policy — Merakia Publisher

**Effective Date:** December 3, 2026  
**Application Name:** Merakia Publisher (Google Cloud Project `#1082992677454`)  
**Operator / Contact:** `merakiatr@gmail.com`  
**Homepage:** https://github.com/merakiatr/merakia-legal  

---

## 1. YouTube API Services Notice

**Merakia Publisher uses YouTube API Services** to upload educational YouTube Shorts exclusively to the channel owner's official `@merakiatr` YouTube channel.

By using this application, the authorized operator acknowledges and agrees to:
- **Google Privacy Policy:** https://www.google.com/policies/privacy
- **YouTube Terms of Service:** https://www.youtube.com/t/terms

## 2. Information Accessed and Used

Merakia Publisher is a single-owner internal automation workflow (`merakiatr@gmail.com`). It is not open to third-party public sign-ups.

- **Authorized Data Accessed:** An OAuth 2.0 `refresh_token` restricted solely to the `https://www.googleapis.com/auth/youtube.upload` scope for the `@merakiatr` channel.
- **No Personal End-User Collection:** Merakia Publisher does not collect, process, sell, rent, or share personal data from third-party visitors, viewers, or public users.
- **Metadata Disclosed per Upload:** Title, description, tags, category (`Education`), `selfDeclaredMadeForKids: false`, and `containsSyntheticMedia: true`.

## 3. Data Storage, Retention & Deletion Policy

- **Zero Persistent Database:** Merakia Publisher maintains no external database of Google user data or YouTube API responses.
- **Ephemeral Runner Processing:** During a daily scheduled run, video files are downloaded into an ephemeral runner `TemporaryDirectory()`, uploaded to YouTube via `videos.insert`, and permanently deleted immediately when the job finishes.
- **Data Deletion Requests:** Because no third-party data is stored, no external user records exist. To delete any locally held credentials or uploaded queue items immediately, the owner removes the GitHub Repository Secrets (`YT_CLIENT_ID`, `YT_CLIENT_SECRET`, `YT_REFRESH_TOKEN`) and deletes the corresponding files from Google Drive.

## 4. Revoking Google & YouTube API Access

The channel owner may revoke Merakia Publisher's access to Google and YouTube API Services at any time via **Google Security Settings**:

- **Revoke Access URL:** https://myaccount.google.com/permissions

Revoking access immediately invalidates the stored OAuth 2.0 refresh token and prevents all further API calls.

## 5. Contact

For privacy inquiries, data deletion requests, or compliance questions, contact: **merakiatr@gmail.com**.
