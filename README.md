# MAHA 2D

Original MAHA user interface preserved. Separate admin page at `/admin` with password-protected date/round result edit and delete. The app continues to display simulated random results unless an administrator sets a round. No Monaco branding or UI copied.

## Deploy

1. Configure Cloudflare KV and Durable Object bindings in `wrangler.jsonc` for your account.
2. Set the admin secret using `npx wrangler secret put ADMIN_PASSWORD` (never place it in source control).
3. Run `npm install` and `npm run deploy`.
4. Open `/` for users and `/admin` for administration.

This is an initial integration, not a full Monaco feature parity implementation. For production, add authenticated sessions, rate limiting, audit logs, backup/restore, and concurrency protection for admin writes. KV is eventually consistent. Do not treat demo numbers as real market data. Not yet deployed or tested against a live Cloudflare environment.

## Stage 2 additions
- Admin selected-date JSON backup download and restore, with strict date/round/result validation.
- Automatic 7-day safety snapshot before a restore, stored under `safety:` KV keys.
- Recent admin save/delete/restore audit entries (last 100) in KV.
- This is not a complete Monaco feature port. KV audit writes are not transactional and should be moved to Durable Objects or D1 for high-concurrency production use.
- The original MAHA user interface is unchanged; the app still shows demo/simulated numbers, not verified live market data.
