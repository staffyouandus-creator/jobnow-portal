# Security policy

## Public repository boundary

This repository is for project documentation and public-safe planning only. Do not commit:
- API keys, client secrets, access/refresh tokens;
- passwords, private endpoints or signed URLs;
- production configuration files;
- database dumps, quota state, user or job-alert email data;
- private logs containing personal data or provider credentials.

## Credential handling
Store secrets only in private server-side configuration or an approved secret manager. Rotate credentials if they were exposed in chat, screenshots, public repositories or logs. Never paste secrets into GitHub issues or pull requests.

## Reporting
For a security issue, do not open a public issue with exploit details or secrets. Contact the project owner privately and include only the minimum information required to reproduce safely.

## Third-party APIs
Use provider APIs only within approved scopes, quotas and contractual terms. Do not bypass authentication, rate limits, CAPTCHA or technical restrictions.
