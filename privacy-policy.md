# TypeMint Privacy Policy

Effective date: 2026-03-29

TypeMint is a dictation app that offers both local on-device transcription and optional Cloud ASR for Pro users.

## Processing Options

TypeMint offers two modes of transcription:

### Local Transcription (Default)

Free users and users who prefer on-device processing use local transcription:

- All microphone audio is processed on device using Apple Speech Recognition
- No audio data is uploaded
- Transcripts remain on your Mac

### Cloud ASR (Optional Pro Feature)

Pro subscribers and users in trial periods can optionally enable Cloud ASR for enhanced accuracy and automatic language detection:

- When enabled, audio streams are sent through a Cloudflare relay to a third-party ASR (Automatic Speech Recognition) provider
- Audio data is processed in real-time for transcription and is not stored or retained by the relay or ASR provider
- Audio transmission is for transcription only and is discarded immediately after processing
- The relay authenticates requests using receipt hash but does not cache or log audio content
- Users can disable Cloud ASR at any time and revert to local-only transcription

Cloud ASR is not the default or only transcription path. Local transcription remains available and is the default for free users.

## Data We Process

- Microphone audio for dictation and transcription (on-device by default, or via Cloud ASR if enabled)
- Transcripts and intermediate text while the app is running
- Basic app settings stored locally on the device
- Receipt hash for quota management (used only to manage Cloud ASR trial and subscription limits, not linked to personal identity)

## Quota Management

For users with Cloud ASR access:

- A receipt hash is used to track usage quotas
- Trial and subscription quotas are stored in Cloudflare KV for rate limiting
- This data is not linked to personal identity or other user information
- Receipt hashes are used solely to prevent quota abuse

## What We Do Not Do

- We do not sell personal data
- We do not use tracking, advertising SDKs, or analytics SDKs
- We do not store or retain audio data from Cloud ASR sessions
- We do not link receipt hashes to personal identity

## Local Processing Components

- Local speech transcription uses on-device Apple Speech Recognition
- Text processing and cleanup happen on device
- The app may use Apple system language model APIs for local refinement or translation features

## User Choice

Users have full control over data processing:

- Free users automatically use local-only transcription
- Pro users can choose between local transcription and Cloud ASR
- Cloud ASR can be disabled at any time in app settings

## Support

- Support requests and bug reports can be submitted at `https://github.com/ilderaj/typemint-support/issues`

## Updates

This policy will be updated if TypeMint adds new data collection or processing features.
