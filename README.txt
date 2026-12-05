# Premium Finance Tracker

Mobile-first PWA built with HTML/CSS/JavaScript and Supabase.

## Deploy to Netlify
1. Extract this ZIP.
2. In Netlify, choose **Add new site** → **Deploy manually**.
3. Upload the extracted folder (or drag the folder contents into the deploy area).
4. Open the deployed site and register an account.

## Supabase connection
The project URL and Supabase publishable key are configured in `index.html`. The publishable key is intended for browser use; never put a secret/service_role key in frontend code.

## Important
- All amounts are PHP (₱).
- The app records transactions; it does not transfer real money between banks or e-wallets.
- Supabase Row Level Security must remain enabled.
- Registration may require email confirmation depending on Supabase Auth settings.
- The automatic savings percentage is a planning rule only; it does not move funds automatically.
- For best real-time sync, confirm the seven tables are included in the `supabase_realtime` publication.

## Database assumptions
This frontend expects the tables/views and RPC created in the setup steps:
`profiles`, `wallets`, `transactions`, `transfers`, `savings_goals`, `savings_history`, `auto_savings_rules`, `wallet_balances`, `dashboard_summary`, and `manage_savings_goal`.
