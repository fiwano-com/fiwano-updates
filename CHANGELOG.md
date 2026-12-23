# Changelog

New capabilities and meaningful improvements to Fiwano, newest first. Follow new entries in your feed reader via the [Atom feed](https://fiwano.com/changelog.atom). The same record is published on [GitHub](https://github.com/fiwano-com/fiwano-updates).

> **How we ship.** Fiwano has no version numbers. The API contract is `v1`, and it has been stable since the public launch in March 2026. Every change is additive: new endpoints, new optional fields and parameters, new webhook event types. Existing fields keep their names, types and meaning, and new webhook events are never enabled on your channels without your action. Your integration only needs to ignore fields and event types it does not know. If a breaking change ever becomes unavoidable, it ships as a new API version alongside `v1`, announced here and by email in advance, and `v1` keeps working.

## 23 December 2026

### New: WhatsApp user IDs

WhatsApp is rolling out usernames. When a user turns one on and has not been in touch with your number recently, WhatsApp does not share their phone number — only a WhatsApp user ID such as `US.12345678901234567890`. Messages from such users arrive with this ID in `data.from`, and their echoes and delivery statuses carry it in `data.recipient`. To reply, pass the ID as `recipient` to any send endpoint, just like a phone number. Every webhook event also gets `data.user_id`: the WhatsApp user ID on WhatsApp, the IGSID or PSID on Instagram and Messenger. Nothing changes for users whose phone number WhatsApp shares.

What to do: keep replying to `data.from`, and store `data.user_id` next to the phone number of each WhatsApp contact. While phone numbers are still visible, this links each number to its user ID, so when the same person later writes without a phone number, you find their conversation by `user_id`. If your code checks that `data.from` is a phone number, also accept a user ID: it starts with a two-letter country code and a period. Authentication templates still need the phone number. [Docs: Receiving Messages](https://fiwano.com/documentation/webhooks#user-identifiers)

## 17 December 2026

### New: Read receipts and typing indicator

`POST /api/v1/messages/mark-read` marks a conversation read up to an incoming message and, with `typing: true`, briefly shows "typing…". While an AI agent or an operator prepares the answer, the user sees that the message was read and a reply is on its way. The request is the same on WhatsApp, Instagram and Messenger: pass `data.from` and `data.message_id` of the `message.received` webhook unchanged. On WhatsApp the message and every earlier one get blue ticks; on Instagram and Messenger the conversation is marked "Seen". It is not a message: nothing is retried and no status webhooks follow. Available on Pro. [Docs: Sending Messages](https://fiwano.com/documentation/sending-messages#read-and-typing)

## 8 December 2026

### Improved: Clearer connection errors

When a channel connection does not complete, the portal and the API now report the reason more clearly, including errors returned by Meta, and say what to do next. Connecting WhatsApp in the portal has also become simpler and clearer. [Docs: Channels](https://fiwano.com/documentation/channels#connecting-via-api)

## 5 December 2026

### Improved: WhatsApp number registration

When a new WhatsApp number is connected, Fiwano registers it on the WhatsApp Business Platform as the last step of the connection. If Meta does not accept the registration — for example, because the number already has a two-step verification PIN — the number can now be registered again without reconnecting: with **Register number** on the channel page in the portal, or with `POST /api/v1/channels/{channel_id}/register`, passing the number's PIN when Meta asks for it. [Docs: Channels](https://fiwano.com/documentation/channels#registering-a-whatsapp-number)

## 26 November 2026

### New: Prepaid subscriptions

For products that connect many channels, Fiwano now offers prepaid subscriptions. A prepaid subscription has a balance of credits instead of a monthly period and no slots: any number of WhatsApp, Instagram and Facebook channels can sit on it. Each day costs a fixed daily fee plus each connected channel, the same for every channel type, so the price per channel drops as you connect more. Credits are bought in the portal ($1 = 100 credits), do not expire and are used only for channels on Fiwano. The cost calculator in the portal compares prepaid and monthly licenses for your channels. Prepaid subscriptions are opened on request: open a ticket on the portal's Support page or write to contact@fiwano.com and briefly describe your product. If you already pay for monthly licenses and want to switch, ask the same way: the unused part of your current subscriptions moves to the new balance as credits. In the API, a prepaid subscription has `source: "prepaid"` and a `prepaid` object with the balance and the daily cost; every subscription now lists its channels in `channels`, and `assigned_channels` stays for compatibility. [Docs: Subscriptions & Billing](https://fiwano.com/documentation/subscriptions#prepaid-subscriptions)

### Improved: Channels move to a new license on their own

When a license ends and its channels have nowhere to move, they stay connected for 3 days. Now, as soon as a license with room appears in that time — a new subscription, an extension or credits on a prepaid subscription — the channels move to it within a minute, without reconnecting, and you get an email that they work again. Until then the Billing page offers to move a channel by hand. License emails now say for each channel where it moves or when it stops working. [Docs: Subscriptions & Billing](https://fiwano.com/documentation/subscriptions)

### Improved: Resume a canceled subscription

A subscription canceled in Paddle keeps working until the end of the paid period. Until then, **Resume subscription** on the Billing page undoes the cancellation in one click, with no charge and the same billing date. After checkout, the Billing page now waits for the new license to appear instead of asking you to reload.

## 17 November 2026

### Improved: Clearer delivery problem reports

The delivery problem email and the channel's Delivery problems page now explain each failure in plain words: what happened, what to do, and the original answer of Meta or of your webhook endpoint as a detail. Webhook failures name the cause, such as a host that no longer resolves, a redirect, a rejected signature or a server error, and Meta rejections are explained by Meta's error code, whatever language Meta answers in. The email links straight to the channel's page. [Docs: Errors](https://fiwano.com/documentation/errors#send-error-codes)

### Improved: License status in the portal, subscription filter in the API

The portal now shows a license only when it needs attention: next to each channel and on the channel page you see when its license has expired, when a renewal payment is overdue and until when the channels keep working, or when a license that does not renew ends within a month. On the channel page, the license picker lists only the licenses the channel can actually move to, and a channel whose license has expired says what to do and when it will be disconnected. `GET /api/v1/subscriptions` takes an optional `status` filter, for example `?status=active`; without it the response is unchanged. [Docs: Subscriptions & Billing](https://fiwano.com/documentation/subscriptions#checking-available-slots)

## 28 October 2026

### Improved: Inbound files

Inbound files of any type up to 10 MB are now delivered on every channel. Some types, such as JSON or a file without an extension, used to arrive with `download_url: null`. Documents on Facebook Messenger now carry `media.filename`, the name as Meta delivers it. A file over 10 MB on Instagram and Messenger now reports its real `file_size` and `mime_type`, as on WhatsApp. `GET /api/v1/media/{media_id}` names a file per RFC 6266: an ASCII `filename` fallback, then the exact `filename*`. [Docs: Receiving Messages](https://fiwano.com/documentation/webhooks#downloading-inbound-media)

### Improved: Shared Instagram stories

A story a user sends to your Instagram account with the story's share button now arrives as `type: "share"` with `share_type: "story"`, the story media in `share.url` and `share.expires_at`, the same way as a story mention. Until now it arrived as `type: "unsupported"` with `unsupported_type: "ig_story"`. The shares section now also says what `share.url` points to for each kind of share, and which Messenger shares arrive as a link in `text`. [Docs: Receiving Messages](https://fiwano.com/documentation/webhooks#shares)

## 26 October 2026

### New: Buttons, cards, quick replies and lists

`POST /api/v1/messages/send-interactive` sends messages the user answers with a tap, with one request shape on WhatsApp, Instagram and Messenger: reply and link buttons, cards with an image, title and buttons that scroll as a carousel, quick-reply chips on Instagram and Messenger, and lists on WhatsApp. Each channel gets its native message; a shape a channel does not have is refused with a clear `400` instead of being replaced by something else. Available on Pro, inside the 24-hour window. [Docs: Sending Messages](https://fiwano.com/documentation/sending-messages#interactive-messages)

### Improved: Button taps carry the button id

A tap on a button, quick reply, list row, template button, menu item or ice breaker still arrives as `message.received` of `type: "text"` with the label as `text`, and now also carries `button_id` — the `id` you set, or the payload configured for the button elsewhere. Quick-reply buttons of WhatsApp templates take that `id` when sending, in `variables.buttons`. [Docs: Receiving Messages](https://fiwano.com/documentation/webhooks#button-taps)

### Improved: Conversation control on Instagram and Messenger

When Meta's conversation routing gives conversations to another app, Meta's inbox or Meta AI, replies through Fiwano are rejected for them. The channel page in the portal now shows this as a notice — whether the account sends new conversations to another app, or only some conversations are temporarily handled elsewhere — instead of frequent emails about each such incoming message. A reply that Meta rejects is still reported as before. [Docs: Channels](https://fiwano.com/documentation/channels#prerequisites)

## 20 October 2026

### Improved: WhatsApp templates

Templates with an image, video or document header can now be sent through the API: pass the file in `header_media_url`. Authentication templates with a copy-code button can be created through the API and the portal, and are sent with the code given once. Template details now include Meta's `rejected_reason` and `quality_score`, status updates from Meta are improved, and a few edge cases of template handling are refined. The `sync` parameter of the template list is no longer needed and has no effect. [Docs: WhatsApp Templates](https://fiwano.com/documentation/templates)

## 12 October 2026

### Improved: Share caption is always the user's own text

On Instagram and Messenger shares (`type: "share"`), `caption` now means the same as on media: the text the user wrote together with the share, if any. Until now it could also carry the shared post's own caption, so the author's words and the user's words were indistinguishable, and a user's text sent with a captioned post did not arrive. The shared post's caption is no longer included; `share.url` links to the post. [Docs: Receiving Messages](https://fiwano.com/documentation/webhooks#shares)

## 6 October 2026

### Improved: Channel health in the API, failed-delivery details in the portal

Every channel in `GET /api/v1/channels` now carries `health`: `status` is `ok`, or `action_required` when Meta no longer lets Fiwano work with the account or number — access or a permission revoked, a WhatsApp number removed or not on the Business Platform, an account blocked by Meta. `reason` is Meta's error with its code, `since` is when it was detected. In the portal, each channel has a **Delivery problems** page for the last 7 days: messages waiting for a retry or failed, with Meta's code and text, and webhook deliveries to your endpoint that are retrying, failed or recovered, with your endpoint's error. [Docs: Channels](https://fiwano.com/documentation/channels#channel-health)

### Improved: Failed-message webhook on every channel

`message.failed` is now available on Instagram and Facebook Messenger. On every channel it also reports messages that were answered `queued` and could not be delivered after all — the retries ran out, Meta rejected the message on a retry or never confirmed it, or the channel was disconnected while the message waited. The payload is the one WhatsApp already uses: `error` is a short text reason, always present; `errors` is an array with Meta's full error details — code, title, message — included when Meta caused the failure. Add `message.failed` to `webhook_events` to receive it. [Docs: Receiving Messages](https://fiwano.com/documentation/webhooks#event-types)

## 1 October 2026

### Improved: Bearer authentication

The API now also accepts your key as `Authorization: Bearer <key>`, for tools and connectors that only support bearer tokens. `X-API-Key` stays the primary header and wins when both are sent. [Docs: Authentication](https://fiwano.com/documentation#authentication)

### Improved: OpenAPI spec importable by URL

The OpenAPI spec (`/api/v1/openapi.json` and `.yaml`) can now be imported by URL from browser-based tools, such as the API import in AI app builders. [Docs: AI app builders](https://fiwano.com/documentation/ai-app-builders#connecting-through-a-builders-connector)

## 29 September 2026

### New: Support tickets

Support requests are now tracked in your Fiwano account. Write to us via **Contact** in the portal or email support@fiwano.com from your account address: each request becomes a ticket in the portal, with its current status and the full conversation history.

### Improved: Connecting a channel

Small improvements to the connect flow for WhatsApp, Instagram and Messenger: clearer status next to the connect button, and trying again after closing Meta's window now works reliably. [Docs: Channels](https://fiwano.com/documentation/channels)

### Improved: Request limit per API key

All public API operations except sending messages are now limited to 20 requests per second per API key. It is a guardrail against runaway loops, not a quota: normal integrations stay far below it. Exceeding it returns `429` with `Retry-After`, like the per-channel send limit. [Docs: Capabilities](https://fiwano.com/documentation/capabilities#rate-limits)

## 23 September 2026

### New: Referral context for ads and links (beta)

When a conversation starts from a Click-to-WhatsApp, Click-to-Instagram or Click-to-Messenger ad, or from an m.me / ig.me link with a `ref` parameter, Meta attaches attribution to the first inbound event. Fiwano now passes it on as `data.referral` on that `message.received`: `source` (`ad`, `link`, `product`), `text` (the ad copy the user saw), `image_url` (the creative, or a video's thumbnail), your `ref`, and `raw` — Meta's attribution object exactly as received, with the ad id, `ctwa_clid` for the Conversions API and the WhatsApp welcome message. On Instagram and Messenger the new opt-in event `conversation.referral` tells you when a returning user clicks an ad or a link into an existing conversation without writing; the click reopens the 24-hour window. The feature ships as a beta, which we expect to run until November 2026: the four normalised keys and the `conversation.referral` event may be adjusted, `raw` stays as it is. If you plan to rely on the normalised keys or on `conversation.referral`, tell us at contact@fiwano.com: should anything change, we will inform you before it does. [Docs: Receiving Messages](https://fiwano.com/documentation/webhooks#referral)

## 14 September 2026

### New: Shares, button taps and replies in webhooks

Three things users do in a chat that used to arrive as `unsupported` now have a real shape. A post, reel or story mention shared on Instagram or Messenger is `type: "share"` with `share_type`, the link in `share.url` and the post caption in `caption`. A tap on any option you offered — a WhatsApp template quick-reply button, an interactive button or list row, an Instagram or Messenger quick reply or postback (Get Started, ice breakers, menu) — is an ordinary `type: "text"` whose text is the label the user saw, so one text handler covers typed answers and taps. And a reply to a specific message carries `reply_to.message_id`: the same id you already hold for the quoted message (your Fiwano UUID or the provider id you received), on every channel, for `message.received` and `message.echo`; an Instagram story reply carries `reply_to.story`. Messenger link previews no longer hide the message text, and WhatsApp `unsupported_type` now names the real content (`edit`, `poll_creation`, …). [Docs: Receiving Messages](https://fiwano.com/documentation/webhooks#button-taps)

### Improved: Stickers

Stickers now arrive the same way on all three channels: as an ordinary `image` event, so an integration that already handles images receives them without extra code. On WhatsApp and Facebook Messenger the event is additionally marked with `media.sticker: true`, and Messenger stickers also carry Meta's persistent `media.sticker_id`; on Instagram a sticker is indistinguishable from a regular image. Stickers can be sent as well: `media_type: "sticker"` takes a WebP file for WhatsApp or a Meta catalog `sticker_id` for Messenger. The WhatsApp-only `type: "sticker"` value is no longer used; if your code tested for it, check `media.sticker` instead. [Docs: Sending Messages](https://fiwano.com/documentation/sending-messages#stickers)

### New: Channel health and reconnect for active channels

When Meta stops accepting Fiwano's access to a connected account (the app was removed in Meta Business settings, a required permission was revoked, or the Page or WhatsApp account became unavailable), the channel is now marked **Needs reconnect** in the portal and the account owner is emailed. Nothing is torn down: the channel stays connected, incoming and outgoing traffic is not blocked, and the mark clears by itself if access comes back on Meta's side. Reconnecting is the same connect flow for the same account and now works for an active channel too, keeping its `channel_id`, webhook settings and history. [Docs: Channels](https://fiwano.com/documentation/channels#reconnecting-an-inactive-channel)

### Improved: Clear answers when a channel cannot be connected

`POST /api/v1/channels/setup-url` now says exactly what is in the way. `402` means one thing only: the account has no active subscription. When subscriptions exist but every slot for that channel type is taken, the answer is `409` with `detail.code` `no_free_slot` and `detail.occupied_by` listing the channels holding the slots, so you know what to reconnect or release. The hosted setup flow also reports its outcome back to your redirect URI: `slot_occupied` when the user connected a different Meta account than the one holding your slot, `access_denied` when they cancelled, `setup_failed` for anything else. [Docs: Errors](https://fiwano.com/documentation/errors#http-errors)

## 11 September 2026

### New: Public changelog

This page. New capabilities and meaningful improvements, newest first, with an [Atom feed](https://fiwano.com/changelog.atom) and a copy on [GitHub](https://github.com/fiwano-com/fiwano-updates).

## September 2026

### New: Public status page

[status.fiwano.com](https://status.fiwano.com): live component status, uptime history and an incident record kept in public git, so past events cannot be quietly rewritten.

### New: Instagram and Messenger conversation routing

Conversations that another app controls through Meta's handover protocol are handled explicitly: messages arriving while your channel is on standby are still delivered as `message.received`, and a send into such a conversation is rejected with an actionable hint instead of a generic Meta error. [Docs: Errors](https://fiwano.com/documentation/errors#error-10)

### New: Message echo events

`message.echo` delivers a copy of messages your business sends outside Fiwano (WhatsApp Business app, Instagram inbox, Facebook Page inbox, Meta Business Suite, another integration), with optional delivered and read statuses for those echoes. Opt-in per channel. [Docs: Event Types](https://fiwano.com/documentation/webhooks#event-types)

## August 2026

### Improved: Ownership conflicts

A WhatsApp number, Instagram account or Page that is already connected in another Fiwano account is reported clearly at connect time, with a contact path, instead of failing silently.

### Improved: Outbound pacing

Sends are paced per channel to stay within Meta's limits. When a channel or the platform is momentarily at capacity, the API answers with an explicit retry hint (`429` or `503` with `Retry-After`) instead of a rejected Meta call. [Docs: Sending Messages](https://fiwano.com/documentation/sending-messages)

### Improved: Infrastructure refactored for 99.99% availability

Our high-availability setup was rebuilt with a 99.99% uptime target: faster, fully automatic recovery from component failures, with incoming messages preserved throughout.

### Improved: Delivery failure notifications

Failure notifications to channel owners are consolidated into one digest email per channel, with the exact error and what to do about it, instead of one email per event.

## July 2026

### Improved: WhatsApp recipient validation

Obviously invalid recipients are rejected before any Meta call, with a specific reason in the response. [Docs: Sending Messages](https://fiwano.com/documentation/sending-messages)

### Improved: Sender profiles

The sender profile endpoint returns richer Messenger profiles (name and picture, when Meta provides them), with fallback sources when the primary lookup is unavailable. [Docs: Sender Profile](https://fiwano.com/documentation/webhooks#sender-profile)

### Improved: Template sends tracked like any message

WhatsApp template sends get the same Fiwano message ID and delivery status events as free-form messages. [Docs: Templates](https://fiwano.com/documentation/templates)

### New: Subscriptions endpoint

`GET /subscriptions` lists your plans and free channel slots, so an integration can check capacity before connecting a channel. [Docs: Subscriptions](https://fiwano.com/documentation/subscriptions)

### Improved: Connecting Instagram and Messenger with several accounts

Connecting is more convenient and reliable when one Facebook user manages several Instagram accounts or Pages: choose the right one in Meta's dialog in a single login, and Fiwano resolves Meta's asset selection reliably even when accounts change over time. [Docs: Channels](https://fiwano.com/documentation/channels)

## June 2026

### New: Integration playbook on GitHub

The [Fiwano cookbook](https://github.com/fiwano-com/fiwano-cookbook): a step-by-step integration playbook with the API reference alongside it, written for AI coding agents and people alike.

### New: Multi-page documentation

Documentation rebuilt as task-oriented pages with a Quickstart, an OpenAPI spec and an interactive API reference; also available as one Markdown file for AI agents. [Docs](https://fiwano.com/documentation)

### Improved: Connect and reconnect flow

Instagram and Messenger connections moved to Meta's Facebook Login for Business: fewer steps, asset selection inside Meta's own dialog. Any channel can be reconnected in place: same channel ID, same webhook settings, same license. [Docs: Channels](https://fiwano.com/documentation/channels)

## May 2026

### Improved: Media sending

Media sends are validated before the Meta call (URL, type) and return specific errors instead of a generic Meta failure. [Docs: Sending Messages](https://fiwano.com/documentation/sending-messages)

### New: Brazil and India

Localized pages for [Brazil](https://fiwano.com/br) (pt-BR, including the documentation) and [India](https://fiwano.com/in), with reference pricing in BRL and INR.

### New: Verified n8n node

`n8n-nodes-fiwano` is a verified n8n community node: WhatsApp, Instagram and Messenger in n8n workflows without code. [Docs: n8n](https://fiwano.com/documentation/n8n)

### New: WhatsApp Embedded Signup

Connect a WhatsApp number through Meta's official Embedded Signup flow in minutes: Cloud API, or Coexistence to keep using the WhatsApp Business app alongside the API. [Docs: Channels](https://fiwano.com/documentation/channels)

## April 2026

### Improved: Inbound path rebuilt

The inbound webhook path was rebuilt for higher throughput and lower relay latency from Meta to your endpoint.

### Improved: Automatic retries

Failed webhook deliveries and outbound sends are retried with backoff; the delivery status is reported once the outcome is known. [Docs: Retry Policy](https://fiwano.com/documentation/webhooks#retry-policy)

### New: Per-channel webhook events

Choose which events each channel delivers (`message.received`, `message.delivered`, `message.read` and more). Nothing is delivered until you enable it. [Docs: Event Types](https://fiwano.com/documentation/webhooks#event-types)

## March 2026 (Public launch)

### New: Public launch

Fiwano goes public: fiwano.com, self-service sign-up, licenses and billing. The `v1` API contract is frozen from this point.

### New: Facebook Messenger

Third channel behind the same API: connect a Facebook Page, then receive and send Messenger messages with the same request and webhook formats.

## February 2026 (Alpha)

### New: Delivery status events

Sent, delivered and read statuses arrive as webhook events.

### New: WhatsApp message templates

Create, submit for approval and send WhatsApp templates from the portal and the API.

## January 2026 (Alpha)

### New: Alpha with integrator friends

A few integrators we know start building on the API. First production traffic outside our own platform.

### New: Meta Tech Provider

Fiwano becomes a Meta Tech Provider: businesses connect WhatsApp and Instagram through Fiwano's verified app, without their own Meta app or app review.

## November 2025 (Private use)

### New: Fiwano begins as an internal API

Built for our own client platform: WhatsApp and Instagram conversations behind one interface.
