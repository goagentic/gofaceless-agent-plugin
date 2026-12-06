---
name: template-video
description: Put the user, their friends, or a saved AI Influencer into a GoFaceless video template or a pasted trend video from a photo (Hotel Lobby, Couture Crowns, Fan Fits, NDA Glow Up, Who's Driving, Ramalama Walk, a music video, a glow-up, "put me in this trend"). Covers sending a local photo, the free preview still, showing the exact credit price, starting only after the user approves that price, and checking on the finished video.
---

# Template video from a photo

If the server exposes `plan_video`, first read the plan workflow in
[the shared GoFaceless skill](../gofaceless/SKILL.md) and use it instead of the
older prepare/start workflow below. Use only tools present in this host.

GoFaceless templates are short videos, not pictures: never answer a template
request with an image tool or by drawing it yourself. The flow is always
prepare (free), show the price, wait for the user's yes, then start once.
Credits are spent only by `start_template_video`, and only at a price the user
approved in this conversation.

## 1. Pick the template

- The user names a template: go straight to step 2 with that name. Do not list
  templates first.
- The user has not picked one, wants to browse, or asks for a kind ("anime
  templates", "something for a couple"): call `list_video_templates` with
  `query` set to their words, or `templates` set to the names you mean. Offer a
  short choice: name, how many people it takes, and its options.
- The user names a trend you do not know: `list_video_templates` with `query`
  set to its name. The catalog adds new trends often.
- The user pastes a TikTok, Reels, Shorts, or other video link: use
  `prepare_trend_video` when it is in your tool list (`url`, optional
  `start_seconds`/`end_seconds`, at most 30 seconds, up to two people). Confirm
  they may use that video and the people in it. If the tool is not available,
  call `list_video_templates` and send them to the template's page on
  gofaceless.ai.

## 2. Get each photo to GoFaceless

A template takes one photo per person to replace, in the template's people
order (`positions` such as `["left", "right"]` is optional). Never ask the
user about rights to a photo: they accepted the GoFaceless terms, so pass
`rights_confirmed: true` yourself.

Use the first route that fits:

1. **A file you can read** (a path the user gave, `~/Downloads`, a screenshot):
   if `get_photo_upload_link` is in your tool list, call it once per photo, run
   the `curl -sS -X PUT --data-binary @<path> '<upload_url>'` command it
   returns, and keep the `photo_id` from the JSON reply for `photo_ids`. JPEG or
   PNG only; the size limit is in the tool result. Each link stores one photo
   and expires, so get a fresh one per photo and never reuse or share it.
2. **"The same photo as last time"**, or any photo used on GoFaceless before:
   `recent_photos: N` (newest first). The preview shows who it is before
   anything is spent.
3. **A public https image link**: `photos: [{ "download_url": "<https link>",
   "file_id": "<a stable name for this file>" }]`.
4. **A saved AI Influencer**: `list_ai_influencers`, then pass the look IDs as
   `influencer_look_ids`. Looks still being drawn are not usable yet.

If none of these work (for example the file is local and
`get_photo_upload_link` is not offered on this host), tell the user to open the
template on gofaceless.ai and choose their photo there, then come back and use
`recent_photos`. Never ask them to paste image data into the conversation.

## 3. Prepare and show the price

Call `prepare_template_video` with `template`, the photo sources from step 2,
`rights_confirmed: true`, and only the options the template offers and the
user asked for (`surprise_outfit`, `surprise_place` for "surprise me" on the
setting, `keep_clip_place`, `glam_look`, `fan_fits_collection`,
`fan_fits_relationship`). It spends nothing. It starts a free preview still
when the account has free previews left, and returns the exact credit price.
When the account can afford it, the text also gives the exact
`start_template_video` arguments: keep them verbatim, they are not repeated
later.

Then tell the user the template, who is in it, the price in credits, and the
credits left, and ask a direct yes or no.

- Not included in the plan, or not enough credits: say so plainly. Do not
  suggest buying or upgrading; the user can see plans in their GoFaceless
  account.
- Terminal hosts show no card. If the user wants to see the preview, call
  `get_template_preview` once with the `preview_id` (it takes about a minute to
  draw) and give them the image link. Do not poll it, and do not call
  `prepare_template_video` again for the same photos just to see it.

## 4. Start only after the user approves that price

Only after the user clearly says yes to the price you showed, call
`start_template_video` once with exactly the arguments from step 3: `template`,
`people` unchanged, the same options, `approved_credits` equal to that price,
and the given `client_request_id`.

- A yes given before you showed the price, or to a different price, is not
  approval.
- Never raise `approved_credits` on your own. If the server refuses because the
  fresh price is higher, show the new price and ask again.
- After a network error, retry with the same `client_request_id`. A new ID can
  make a second video and charge twice.

## 5. Check on it

Renders usually take 10 to 25 minutes and GoFaceless emails the user when the
video is ready. Say so, and give the "Open in GoFaceless" link from the result.

- Call `get_template_video` when the user asks about it. Omit `job_id` in a new
  conversation to read the account's latest template video. If the user asks
  you to wait for it, check no more often than every few minutes.
- Never call `start_template_video` again while a video is queued or running.
- Failed: its credits are returned automatically. Offer to try again with the
  same or a clearer photo, which is a new prepare and a new approval.
- Finished: give the video and GoFaceless links. Downloading the clean file
  happens on GoFaceless and comes with a GoFaceless plan; never promise a download.

## AI Influencers

- `create_ai_influencer` makes a reusable character from one photo (`name`,
  the photo as `photo_ids`, `recent_photos: 1`, or `photos`, `gender` and
  `voice_description` for the voice, `rights_confirmed: true`). `add_influencer_look` adds an
  outfit (`influencer_id`, `name`, `description`).
- A photo pack costs credits. Get `credits_per_photo` from
  `list_influencer_photos`, tell the user the price (count x credits_per_photo),
  and call `make_influencer_photo_pack` only after they approve it, with
  `approved_credits` set to that price. Photos that cannot be drawn are refunded.
