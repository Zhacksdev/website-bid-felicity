# Felicity Vol. 4 art auction

Bidding site for the art auction at Felicity Vol. 4, the anniversary event of Telkom Art, on 26 November 2026. Visitors bid online while the committee opens artworks and runs the timer from an admin page.

## Features

**For bidders**

- See every artwork with its highest bid, refreshed every 4 seconds
- Bid with a name and an amount, at least Rp10,000 above the highest bid
- See the top 10 bids for each artwork, and one countdown shared by everyone

**For the committee, at `/admin`**

- Add artworks with a photo and starting price, open or close bidding, and remove entries
- Start, extend or stop the timer

## Design decisions

- **Two people cannot win with the same bid.** Bids go through a PostgreSQL function that locks the artwork row, checks the current price, then saves the bid and the new price together.
- **Polling instead of WebSockets.** The first version used Supabase Realtime, but some updates did not show up. I replaced it with polling the day before the event. This also keeps the database keys out of the browser.
- **The browser never talks to the database directly.** All reads and writes go through API routes, and the admin routes check a secret token.

## Built with

Next.js 14 (App Router), React 18, TypeScript, Supabase (PostgreSQL and file storage), Tailwind CSS, Vercel.

## Run it locally

1. Create a Supabase project and run [`supabase/schema.sql`](supabase/schema.sql) in the SQL Editor.
2. Copy `.env.example` to `.env.local` and fill it in:

   | Variable | Value |
   |---|---|
   | `NEXT_PUBLIC_SUPABASE_URL` | Project URL |
   | `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Anon key |
   | `SUPABASE_SERVICE_ROLE_KEY` | Service role key, used on the server only |
   | `ADMIN_PASSWORD` | Password for `/admin` |
   | `ADMIN_SECRET_TOKEN` | A long random string, for example from `openssl rand -hex 32` |

3. Start the site at `http://localhost:3000`:

   ```bash
   npm install
   npm run dev
   ```
