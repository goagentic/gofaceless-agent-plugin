---
name: video-library
description: Browse, check, and share what is already in the user's GoFaceless account: their videos ("show my latest videos", "is my video ready?"), one video's status and links, a public share link, credits and plan, AI Influencers and their photos, and the template catalog. Read-only apart from creating a share link; nothing here spends credits.
---

# GoFaceless library and sharing

If `list_videos` and `get_video` are advertised, use them for the library and
status instead of `list_video_sessions`, `get_video_session`, or
`get_template_video`. Read the plan workflow in
[the shared GoFaceless skill](../gofaceless/SKILL.md) for those tools. Use only
the tools present in this host, and retain their returned IDs and links.

These tools read the user's GoFaceless account. None of them spends credits.
`share_video` is the only one that changes anything: it creates a public link.

## Find videos

- "My videos", "my latest videos", "my first videos": `list_video_sessions`
  (`limit` as asked, `order: "oldest"` for the first ones, `status` to filter,
  `cursor` for the next page). Summarize title, status, and date. In chat apps
  its grid plays every video, so never follow it with one `show_video` per
  video.
- One video the user names or "my last video": `show_video` (omit `session_id`
  for the latest). Use it when the user wants to watch one video.
- Status only ("is it done yet?"): `get_video_session` with `detail:
  "summary"`. For a template video, `get_template_video` (omit `job_id` for
  the latest). Call these once per question; to wait for a video still being
  made, follow the video-session or template-video skill.

Terminal hosts show no card, so give the user the links from the result:
`links.native_editor` (the video in GoFaceless), and `links.video` once it is
finished. Media links expire (`links.media_expires_at`); read the video again
for a fresh one rather than reusing an old link. Downloading the clean file
happens on GoFaceless and comes with a GoFaceless plan; never promise a download.

## Share a finished video

When the user asks for a link to send, call `share_video` with the video's
`session_id`. It creates a public page anyone with the link can watch, or
returns the existing one; the owner can turn it off in GoFaceless. Tell the user
it is public before or as you give it, and only share videos that are finished.
Never post anywhere on the user's behalf.

## Account

`show_account` gives the plan, credits left, monthly usage, renewal date, and
free previews left today. State these facts plainly; do not suggest buying or
upgrading.

## AI Influencers and templates

- `list_ai_influencers`: the user's saved characters and their ready looks.
- `list_influencer_photos` (`influencer_id`): photos already made for one
  influencer, plus the price per new photo.
- `list_video_templates` (`query` or `templates`): the template catalog with
  people counts and options. To make one, follow the template-video skill.
