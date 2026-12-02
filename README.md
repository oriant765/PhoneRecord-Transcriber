# PhoneRecord Transcriber

Mobile-friendly page for starting and reviewing one test call transcription through the Supabase Edge Function.

## Deployment

The repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`.

1. In GitHub, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. The workflow deploys the page after each push to `main`.

## Supabase secrets

The AssemblyAI API key must remain in Supabase as `ASSEMBLYAI_API_KEY`.

The page also requires a separate private access code stored in Supabase as `PHONERECORD_TRANSCRIBE_TOKEN`. Never commit either value to this repository.

The page currently starts only the test recording configured in `index.html`. It does not launch a batch of recordings.
