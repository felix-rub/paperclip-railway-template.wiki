# Paperclip Railway Template

Deploy [Paperclip](https://github.com/paperclipai/paperclip) on Railway without needing deployment-time shell access.

This wrapper provides a web-based setup flow at `/setup`, creates the required Paperclip configuration on the persistent volume, and launches Paperclip after validation.

## Quick links

- [[Deploy to Railway]]
- [[Configuration]]
- [[AI Provider Setup]]
- [[Troubleshooting]]
- [[Updates and Maintenance]]

## Requirements

- Railway project
- Railway PostgreSQL service
- Persistent volume mounted at `/paperclip`
- A public Railway domain
- Node.js 24.11.0 or later (handled by the Docker image)

## First launch

1. Deploy the service.
2. Open its public URL.
3. Complete the `/setup` page.
4. Create the first Paperclip account.
5. Disable registrations after creating your account.