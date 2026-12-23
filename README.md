# MagickQuiz

Single-page quiz app using Supabase Realtime to share a room between the host, big screen, and players.

## Supabase setup

`index.html` is configured for the MagickQuiz Supabase project. The app expects:

- `quiz_rooms`: a unique `room_code`, JSON `state`, and `updated_at`.
- `quiz_players`: UUID `id`, `room_code`, `name`, `photo_url`, and `score`.
- `quiz_answers`: UUID `id`, `room_code`, `player_id`, `question_id`, and `answer`.
- `quiz_fair_play`: `room_code`, `player_id`, `event_type`, and `duration_ms`.

Enable Realtime for all four tables and configure Row Level Security policies for the operations each client performs. The app's demo host login is not real authentication; anonymous write policies allow visitors to alter quiz data. Use server-side host authentication and appropriately restricted policies before relying on this for an untrusted public audience.

The big-screen lobby QR code links to the current page with `?room=ROOM_CODE`; opening that URL loads the player interface for that room.
