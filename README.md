# Wilverse Ultimate V3

Wilverse is a single-page HTML app containing browser tools, games, AI chat, and an HTML studio.

The **Dashboard Statistik** tool tracks tool openings, daily activity, popular tools, and recent activity in the current browser's `localStorage`. Statistics are local to the device and can be cleared from the dashboard.

The **Editor Video** tool edits a selected local video in the browser: trim its start/end, apply a filter, add a text overlay, mute audio, and export a WebM/MP4 recording when supported by the browser. Exports are limited to 1920 pixels on the longest side. No video is uploaded. Export uses browser recording APIs and can be memory-intensive, especially for large clips.

The **Acak Video TikTok** tool plays a random public TikTok link from a user-managed playlist using TikTok's official embed. Add multiple full video links to get different random results; TikTok does not provide a public general-purpose random feed for this embed. It does not download or re-host TikTok videos, and links should only include content the user is allowed to view.
