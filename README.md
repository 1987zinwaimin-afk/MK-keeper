# Document Keeper

Next.js 14 / React 18 / TypeScript application using Supabase Auth, Postgres and private Storage.

## Deployment
Vercel project `document-keeper` is linked to this repository. Project root directory: `src`. Production branch: `main`. Preview deployments are disabled.

## Environment
Set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` in Vercel. Never commit a service-role key.

## Database
Uses existing `public.documents`, `public.user_settings` and private Storage bucket `documents`. Keep RLS enabled. Files are stored beneath `<auth.uid()>/...`.

## OCR scope
English and Thai OCR for images. OCR suggestions require user review. PDFs are uploaded and opened but PDF OCR is not implemented. Automated expiry notifications require a separate scheduler and delivery service.
