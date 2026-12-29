# LGS-96 Privacy Policy

_Last updated: 2026-12-29 (version 1.0.3)_

LGS-96 is an unofficial browser extension that shows salary indications found in
LinkedIn job postings directly on the job cards of the search results. It is **not
affiliated with, endorsed by, or connected to LinkedIn in any way**.

## What the extension reads

- Job cards on LinkedIn job list pages (job ID, card text fields such as
  company/location/native salary text).
- The public job-posting description of jobs you browse, fetched from LinkedIn's
  public guest endpoint, parsed **transiently in memory** to extract salary text.
  Raw descriptions are **never stored** and are **never sent anywhere**.

## What the extension stores locally

- Job ID -> parsed salary result (or "salary not detected") in your browser's local
  extension storage, kept for **3 days** (local cache, can be disabled and cleared
  from the popup at any time).
- Your preferences (language, local-cache enabled/disabled).
- Nothing is synced; nothing leaves your browser except what is described below.

## What the extension sends over the network

1. **LinkedIn**: for each job card without native salary text and without a cached
   result, the extension requests the public job-posting page from LinkedIn
   (roughly one request every 1 to 2.5 seconds at most, configurable in the popup,
   with backoff when rate limited and a per-session request budget).
   These requests happen on your browser and may be associated with your LinkedIn
   session by LinkedIn.
2. **Feedback reports (only when you explicitly submit one)**: when you hover a
   salary badge and choose to report an incorrect result, the extension sends to
   [splitforms](https://splitforms.com) (`https://splitforms.com/api/submit`) a report
   for the extension author containing **only**:
   - the job posting ID and its canonical URL,
   - what you selected/typed as the expected salary information (max 50 characters),
   - what the extension had detected (kind, value, source),
   - the extension version and selected language,
   - a fixed subject line and the public key of the author's form, identical for all users.

   Reports contain **no** name, email, profile data, or job description text.
   splitforms stores the submission together with network metadata (your IP address,
   browser user agent and referring address, if any) on servers that may be outside the
   EU, subject to [splitforms' privacy policy](https://splitforms.com/privacy), and
   emails it to the author, who uses it to improve salary detection accuracy.
   Submissions stay stored on splitforms until the author deletes them.
   On Firefox 140 or newer (142 on Android), this transmission is declared through
   Firefox's built-in data collection consent ("browsing activity") and is shown to
   you at install time.

## What the extension does NOT do

- It does not collect browsing history, credentials, cookies, or profile data.
- It does not transmit job descriptions or page content to any server.
- It does not include analytics or tracking of any kind.
- **Cloud cache is not available in this version**: no data is sent to any
  extension-operated server. The feature may return in a future version and would be
  introduced with its own disclosure.

## Contact

- Author: Alberto Castronovo
- Source and issues: <https://github.com/albertocastronovo/lgs-96>
- Feedback about a specific salary result: use the flag icon that appears when
  hovering a salary badge.
