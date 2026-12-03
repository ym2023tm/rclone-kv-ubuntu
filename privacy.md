---
title: Privacy Policy
permalink: /privacy.html
---

# Privacy Policy

Effective: December 3, 2026

This policy describes the personal rclone-kv-ubuntu integration with Google Drive, not the rclone project or Google itself.

## Data access and use

With the Google account holder's consent, rclone requests Google Drive access to list and read files and metadata, download, upload, create, update and delete files and folders as directed by the operator. Access is used solely to provide these file-management, mounting and synchronization functions. Each account is authorized separately.

## Storage and security

OAuth tokens and configuration are stored on the computers or Linux containers where the integration is configured, and rclone may keep local file caches or logs containing file names, metadata or other operational information. These are managed by the operator. The integration does not operate a centralized service for storing or analyzing Google Drive data. This public website does not collect Google account credentials or Drive contents.

## Sharing and retention

Google user data is not sold, used for advertising or transferred for unrelated purposes. Files may be transferred between locations explicitly selected by the operator, including other authorized storage destinations. The integration's use of Google API data is limited to the requested file-management functions and is intended to comply with the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including its Limited Use requirements.

Local configuration, tokens, caches and logs are retained only as needed for operation and maintenance and may be removed by the operator. Removing a local cache must be done only after outstanding writes have been safely synchronized.

## Revoking access and deleting data

Account holders can revoke the integration's access at [Google Account permissions](https://myaccount.google.com/permissions). The operator can also remove the corresponding local rclone configuration, cached data and logs. Revoking OAuth access does not automatically delete files already stored in Google Drive or other explicitly selected destinations.

For privacy questions or requests, use the support contact shown on the Google OAuth consent screen.

[Home](./) · [Terms of Service](terms.html)
