# ADR 0002: Intercept VTT Captions via Response Header Detection

## Context
TikTok provides VTT subtitles for videos, but they serve them with non-standard content-type headers.

## Decision
Capture VTT by intercepting network responses to `tiktokcdn` and detecting candidates via content-type and content-length heuristics.

## Why
[NEEDS HUMAN INPUT - why this approach vs TikTok's official caption API or other methods]

## Implementation Details
- TikTok serves VTT with `content-type: video/mp4` (mislabeled)
- Filter by content-length < 2000 bytes (real MP4s are much larger)
- Check for "WEBVTT" prefix in response body

## Consequences
- Captures subtitles even when not explicitly available via UI
- Relies on internal TikTok implementation details (may break)
- Requires network interception (performance overhead)