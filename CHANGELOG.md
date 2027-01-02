# Lokalex App Release Notes

## Version 3.0.90 (2027-01-02)

### Free For All Lineup Mode, Countdown Challenge & Store Menu Search Fixes
* **[New]** **Free For All Lineup Mode (No Lineup):** Added ⚡ Free For All inside Admin → Lineup Rules so any logged-in Available rider with 0 active orders can cater immediately without waiting for #1 in line, while suppressing #1 lineup alarms and replacing rank numbers with Free / ⚡ indicators in Rotations and the top status pill.
* **[New]** **Available-Rider Claim Countdown Challenge:** When a rider who is already Catering requests an additional inbox customer while other riders are still on the Available queue, ALL currently Available riders immediately receive a ringing Countdown Modal (duration customizable by Admin from 5s–180s, default 30s) with Cater Now and Pass buttons — if nobody accepts by 0s (or everyone passes), the customer is automatically and atomically assigned to the requesting rider.
* **[Fixed]** **Store Menu Search & Legacy Menu Photo Sending:** Made all in-app store and menu search bars (Chat Store Menus, Directory, Manage Store Menus, and Auto-Chat Normal) ignore straight/curly apostrophes, hyphens, and punctuation (e.g. searching "Linas goto" or "Lina’s goto" finds "Lina's Goto & Mami"), and fixed menu photo resolution so valid unpacked local menu files are no longer rejected with "No valid menu photos found".

## Version 3.0.89 (2027-01-01)

### Rewards Modal (ROTW & Incremental Attendance Discounts) & Instant Update Banner Detection
* **[New]** **Rewards Modal (ROTW & Incremental Attendance Discounts):** Added a dedicated 🎁 Rewards modal in both the Rider Menu (read-only live progress & ROTW trophy card) and Admin Settings (moving ROTW from Commission Settings with a shortcut card left behind). Includes adjustable incremental commission discounts per consecutive present day, adjustable max discount cap, configurable start day, scheduled Day-Off streak preservation, ROTW stacking toggle, an optional Absence Recovery toggle (e.g. 3 absents = 3 present days before discounts resume), and per-rider One-Time Starting Discounts that grow while present and permanently reset to General Rules (0%) on any missed working day.
* **[Fixed]** **Instant Update Display When Tapping the New Update Banner:** Opening the App Updates modal from the top update banner now immediately shows UPDATE READY, the one-tap Download & Install button, and the new version at the top of Package History without needing a manual refresh — backed by parallel Supabase + GitHub catalog merging, apkUrl in lightweight checks, and smart ETag bypass.

## Version 3.0.88 (2026-12-30)

### Keyboard/IME Overlap Fix for Scheduled Auto-Chat & Emergency Chat Dialogs
* **[Fixed]** **Scheduled Situation, Emergency Chat & Auto-Chat Keyboard Overlap:** Upgraded the Add/Edit Scheduled Situation editor and its parent Emergency Chat and Auto-Chat (Normal) dialogs to FullscreenEdgeToEdgeDialog with live IME padding, pinned header and Cancel/Save footer, and automatic scroll-to-textbox on focus so the Custom Message field is never hidden behind the on-screen keyboard.

## Version 3.0.87 (2026-12-30)

### Multi-Date Scheduled Auto-Chat & Emergency Chat, Instant Rider Registration & Customer/Rider Profile Save Fixes
* **[New]** **Multi-Date Scheduling Mode (Auto-Chat Normal & Emergency Chat):** Added reusable multi-date scheduling inside Admin → Auto-Chat (Normal) and Admin → 🚨 Emergency Chat so admins can configure multiple named situations with multi-date pickers, All Day or Manila Start–End time windows (including overnight wrap), custom per-situation messages ({customerFirstName}), Emergency Catering scope overrides, Normal Auto-Chat actions (Replace Welcome, Replace No-Rider, or Pause Auto-Chat), live ACTIVE NOW badges, and an active top Emergency banner.
* **[Fixed]** **Instant New Rider Registration:** Parallelized database saves with real HTTP status verification, synced password RPC and role across riders, roster, and settings.userTypes, inserted newly registered riders into local caches and live lists immediately with Realtime broadcast and uncached roster refresh, and added a "Saving..." state in Manage Riders so the dialog only closes on verified success.
* **[Fixed]** **Saving Customer Phone Number Preserves Saved Map Links:** Resolved the chat's linked or matched customer directory profile before saving phone numbers or editing/adding customers, reused the existing database key to avoid blank duplicates, and preserved existing saved map links, addresses, and extra locations on partial saves.
* **[Fixed]** **Admin Editing Rider Details Saves & Persists to Database:** Stamped updatedAt on riders updates, mirrored edited phone, address, GCash, and name fields into roster, patched local caches immediately with a forced uncached refresh, preserved contact fields during Realtime roster updates, and replaced the misleading local-only confirmation with a real error toast while keeping edit mode open on failure.

## Version 3.0.86 (2026-12-29)

### Emergency Chat Priority Override & Fast Reliable Store Menu Auto-Sending
* **[New]** **Emergency Chat (Highest-Priority Override):** Added Admin → 🚨 Emergency Chat settings (and a top priority status banner that supersedes Full Booking while active) with Master ON/OFF switch, 1-tap presets (Weather, Holiday, Maintenance, Temp Pause), customizable {customerFirstName} message, per-customer cooldown, and an optional "Also Reply to Catering Chats" toggle (default OFF). When enabled, both Full Booking (including lineup queue updates, !menu, !rider, YES/NO) and Auto-Chat (Normal) are completely paused so only Emergency Chat sends.
* **[Fixed]** **Store Menu Auto-Sending Stops Halfway on Large Menus:** Added reusable Meta attachment_id caching, fast chunked cold-cache dispatch, batched midIndex saves, upfront photo-list bubble population, and live metadata merging so 9–15 page store menus (such as Chowking, Mang Inasal, Towers Cafe, Coffee Cherry, and Jollibee Kiosk) finish reliably in seconds without hitting Cloudflare's 30-second cutoff or overwriting a rider's active Catering status or reply.

## Version 3.0.85 (2026-12-28)

### Reset-on-Done Cooldown Settings (Auto-Chat & Full Booking) & Post-Cancel Re-Prompt Fix
* **[New]** **Reset-on-Done Cooldown for Auto-Chat (Normal) & Full Booking:** Added independent Reset on Done Cooldown chip pickers (Instant, 5m, 10m default, 15m, 30m, 1h, 3h) inside Admin → Auto-Chat (Normal) and Admin → Full Booking Settings. Post-delivery thank-you replies stay quiet during this window (while explicit MENU / !menu lookups still work) and reset cleanly afterward for new orders.
* **[Fixed]** **No Full Booking Re-Prompt Right After Cancelling or Declining:** Updated cancel and decline flows to refresh the Full Booking cooldown with a post-cancel grace window and keep short polite goodbyes (like "Next time nalang" or "Thank you po") quietly in Done instead of reopening Inbox and re-asking the customer to line up.

## Version 3.0.84 (2026-12-27)

### Early End-Shift Penalty Enforcement Fix & Full Booking !menu / !rider Settings
* **[Fixed]** **Early End-Shift Penalty Respects Live Admin Settings & Daily Passes:** Connected End Shift evaluation, clock-out saving, and rider credit wallet deductions directly to Admin → Early Out settings (enabled flag, target hours, grace period, per-hour rate, cap, and daily Early Shift Passes) so disabled penalties never warn, log, or deduct from riders, and fixed the Commission header rate label.
* **[New]** **Menu Browsing During Full Booking (!menu):** Added an ON/OFF toggle and editable keywords inside Admin → Full Booking Settings so customers can type !menu (or menu) and browse saved A–Z store menus at any stage of Full Booking (initial prompt, waiting YES/NO, or while already lined up) without losing their queue spot.
* **[New]** **Busy-Rider Reply During Full Booking (!rider):** Added an ON/OFF toggle, editable keywords, and customizable Busy-Rider Reply Message inside Admin → Full Booking Settings that keeps Full Booking active and invites customers who type !rider to reply YES to join the lineup (or !menu while waiting).

## Version 3.0.83 (2026-12-27)

### Auto-Chat (Normal) "Stop on Human Reply" Toggle
* **[New]** **Stop on Human Reply Setting (Auto-Chat Normal):** Added a dedicated ON/OFF toggle inside Admin → Auto-Chat (Normal) → Talk to a Rider Handoff so Admins can choose whether manual rider or Page Admin replies pause Auto-Chat (ON, default) or keep menu browsing active (OFF).
* **[Improved]** **Zero-Spam Menu Browsing During Active Rider Chats:** When Stop on Human Reply is turned OFF, Auto-Chat stays quiet on regular messages while a rider is chatting and responds when the customer explicitly types MENU (allowing store number or store name picks), while explicit customer RIDER handoffs still pause automation cleanly.

## Version 3.0.82 (2026-12-27)

### Normal Operations Auto-Chat Reliability Fixes & Broadcast Auto-Chat Protection
* **[Fixed]** **Prevented False "Rider Replied" Stops on Normal Auto-Chat:** Stopped Facebook Business Suite Away/Closed auto-messages, Send to Many broadcasts, and fast Meta echoes of our own auto-replies from accidentally locking customer chats into "Handed off to Rider" mode.
* **[Fixed]** **Immediate Reset When Saving or Re-Enabling Auto-Chat Settings:** Updating or turning ON Admin → Auto-Chat (Normal) now clears stale pre-save stop locks immediately instead of keeping customers blocked for the remainder of the cooldown window.
* **[Fixed]** **Closed Busy-Fleet Dead Zone When Full Booking Is Paused or Off:** Normal Auto-Chat now still greets customers and offers the Menu / Rider choices whenever riders are logged in and Full Booking is OFF or outside its active Manila schedule.
* **[Improved]** **Broadcast Auto-Chat Tagging:** Send to Many broadcasts now explicitly pass an isBroadcast flag to the messaging worker so broadcasts never silence Normal Auto-Chat even when the dispatch signature is unchecked.

## Version 3.0.81 (2026-12-27)

### Normal Ops Auto-Chat & Menu Browser, Full Booking Cancel/Queue Fixes & Send-to-Many Keyboard Fix
* **[New]** **Normal Operations Auto-Chat & Numbered Store Menu Browser:** Added Admin → Auto-Chat (Normal) settings for normal operations when riders are available. Greets customers with numbered choices (1 for available menus or 2 to talk to a rider), sends Admin-allowed store menus sorted alphabetically (1 - ..., 2 - ...) with saved menu photos on number or store-name reply, stops automation automatically on rider handoff or human reply (resetting on Done), and sends a customizable No Rider Logged In message recommending menu browsing whenever 0 riders are logged in.
* **[New]** **Customer Self-Cancel While Lined Up (Full Booking):** Detects food-safe lineup cancellation messages while a customer is queued (ignoring phrases like "no drinks" or "no spicy"), automatically removes them from the lineup, optionally moves them to Done, sends an editable Customer Cancel Message (inside Admin → Full Booking Settings), and immediately notifies remaining lined-up customers of their updated queue position.
* **[Fixed]** **Instant Lineup Queue Updates & No Duplicate Re-Prompting:** Prevented already-lined-up customers from being re-asked or shown wrong queue numbers (#7 while still #5), and fixed instant #2 → #1 queue shift notifications by triggering lineup sync strictly after metadata updates across claim, cater, done, cancel, ban, applicant, and follow-up actions plus a debounced cross-device Realtime sync backup.
* **[Fixed]** **Send to Many Keyboard Overlap & Search Row Clipping:** Updated the Send to Many broadcast dialog to edge-to-edge IME resizing with a pinned header and Cancel/Send footer, automatic scroll-to-message when focused so the keyboard never blocks the text box or Send button, safe status-bar padding, and fixed "Clear" button clipping on narrow screens.

## Version 3.0.80 (2026-12-26)

### Full Booking Active Time Span, Live Customer Line Queue Updates & Alphabetical Manage Modal
* **[New]** **Full Booking Auto-Message Active Time Span:** Added an ON/OFF Manila-time (Asia/Manila) schedule inside Admin → Full Booking Settings with native Start/End time pickers, quick presets (8AM–9PM, 7AM–10PM, 9AM–8PM), overnight window support, and a live Active/Paused banner status so Full Booking auto-replies only send during the configured hours.
* **[New]** **Live Customer Line Queue Sync & Auto-Update Messages:** Automatically recalculates #1, #2, #3... queue positions across active Inbox lined-up chats and sends atomic-locked Messenger updates both when a customer joins the queue and when they move up (#3 → #2 → #1), with an ON/OFF toggle and editable template ({customerFirstName}, {lineupPosition}, {queueTotal}).
* **[Improved]** **Alphabetical Sorting in Manage Modal & Admin Settings:** Sorted the Rider Accounts List, TL Permissions, Rider Features, and Admin Settings menu items alphabetically (A–Z) for faster scanning and toggling.

## Version 3.0.79 (2026-12-25)

### Instant Chat Folder Sync, Dangling Chat Room Fix & Advance Orders Done/Cancel Confirmation
* **[Fixed]** **Chat Cards Move Folders Immediately Without Clicking:** Fixed merge tie-breaking and sticky Applicant/Catering folder rules, stopped stale screen cache from overriding fresh repo updates, and ensured live folder, status, and rider assignment changes are never skipped as read-receipt echoes.
* **[Fixed]** **No Dangling Chat Room When Nothing Is Selected:** Automatically clears the right-pane conversation whenever the open chat moves out of the active folder (such as Completed or Catered away), keeping the left chat list and open chat room strictly in sync.
* **[Improved]** **Advance Orders Done & Cancel Confirmation Guard:** Added a confirmation dialog before marking an advance order Delivered or Cancelled in both List and Calendar views — with a prominent warning when the order is scheduled for a future date/time — preventing accidental taps from hiding upcoming bookings.

## Version 3.0.78 (2026-12-25)

### Reworked Full Booking Mode: Wait for Yes/No Reply, Paragraph Keyword Auto-Lineup & Independent Toggles
* **[New]** **Stateful Full Booking Wait-for-Reply (Yes/No):** Full Booking now asks customers if they are willing to wait and enters a Waiting Yes/No state (with a live `⏳ Waiting Yes/No` Inbox badge) without spamming duplicate prompts while they reply.
* **[New]** **Paragraph-Safe Keyword Auto-Lineup:** Detects configurable YES/Lineup keywords anywhere inside a customer's paragraph (avoiding false matches like `no` in `ano`/`Norte` or `ok` in `Coke`), automatically adding willing customers to the Order Lineup (`#1 LINEUP`) and sending an optional confirmation reply with their queue position.
* **[New]** **Polite Decline Handling & Auto-Done:** Recognizes NO/decline phrases (including polite declines like *"Sige po, next time na lang"*), optionally sends a polite closing reply, and can automatically move declined chats to Done.
* **[New]** **5 Independent Full Booking Toggles & Live Paragraph Tester:** Added separate ON/OFF toggles inside **Admin → Full Booking Settings** for **Wait for Yes/No Reply**, **Auto-Lineup on YES**, **Send Next Reply on YES**, **Send Next Reply on NO**, and **Auto-Move to Done on NO**, plus a built-in **Live Paragraph Tester**.

## Version 3.0.77 (2026-12-25)

### Accurate #1 Lineup Alarm, Exact Grouped-Photo Replies, Working Send-to-Many Broadcast & False-Failed Message Fix
* **[Fixed]** **No False "Failed to Send" on Delivered Messages:** Prevented successfully delivered text and media messages from being marked as failed after temporary timeouts, added server-confirmation checks before any failed downgrade, and healed confirmed messages automatically when loading chat history.
* **[Fixed]** **Reliable #1 Lineup Alarm Without Random Triggers:** Unified `#1` lineup alerts through a single guarded controller with an 8-second anti-bounce grace window, prevented old cooldown/available timestamps from carrying over during live updates, refreshed receipts when riders become Available, and tightened push target checks (while still ringing immediately when you are the only Available `#1` rider).
* **[Fixed]** **Pinpoint Specific Photos When Customers Reply to a Group:** Multi-photo replies now show the exact photo thumbnail and label (e.g., `📷 Photo 2 of 4`) instead of always showing Photo #1, and tapping the reply preview opens the fullscreen viewer directly on that exact photo.
* **[New]** **Working Send to Many (Broadcast) with Categorized Groups:** Connected Send to Many to real Messenger & Web Hub message delivery with live progress and Sent/Failed summaries, loaded full customer lists from Supabase, and added 4 categorized recipient groups — **Inbox**, **Done**, **Applicant**, and **Choice Customer** (excluding banned and store chats).

## Version 3.0.76 (2026-12-23)

### Refined Camera Tap-to-Target Auto-Crop, Cleaner Portrait Camera & Accurate Release Changelog
* **[Improved]** **Tapped-Item Auto-Crop Precision:** Added connected surface region growing and adaptive span-clamped border scanning around the tapped point, lowered minimum size thresholds for tapped items (~2.5% area / ~7.5% side), and tightened 4-side real-edge scoring so off-center taps on menus, signs, or smaller screens lock tightly without stretching onto nearby walls or tables.
* **[Fixed]** **Cleaner Portrait Camera Bar:** Removed the duplicate bottom "Target Locked • Reset" bar in Portrait mode, keeping only the compact top reset pill so the camera preview has more space.
* **[Fixed]** **Accurate Release Notes & Changelog Timeline:** Fixed a legacy duplicate-version bug that caused the current version's changelog to show old v2.8.5 notes, and restored complete in-app release entries for v3.0.71 through v3.0.76.

## Version 3.0.75 (2026-12-23)

### Smooth Lag-Free Live Chat, TL Privileges Live Sync & Enforcement, Done-in-Inbox Fix, Tap-to-Target Auto-Crop, Easier Edge Crop Handles & Map Fixes
* **[Fixed]** **TL Privileges Live Sync, Persistence & Individual Enforcement:** Team Leader powers now sync live to both riders and roster rows via Realtime (and on Refresh), persist reliably across app restarts, surface save failures instead of silently succeeding, and enforce individual toggles even when global TL Admin Powers is OFF.
* **[Improved]** **Smooth Lag-Free Live Chat, Keyboard, Typing & Attachment Sending:** Eliminated unnecessary full-screen theme/IME recompositions, stabilized message touch handlers, added fast in-memory optimistic chat updates and background audio/video sends, replaced heavy photo-picker tiles with cached thumbnails, and downsampled outbound image copies off the main thread.
* **[Fixed]** **Done Chats Staying in Inbox Fix:** Updated Done and Cancel flows to reliably refresh `updated_at` metadata, stopped farewell auto-messages or slight clock skew from reopening completed threads into Inbox, and switched Refresh All to pull full chat updates.
* **[Improved]** **Camera Tap-to-Target Auto-Crop, Easier Edge Crop Handles & Map Fixes:** Tapping the camera preview now focuses the lens AND locks Auto-Crop onto the tapped menu/document with an on-screen target reticle; added safe inset padding, larger touch hit areas, and grab halos for edge crop handles; capped Esri Satellite zoom to prevent gray missing-data tiles; and fixed the Map Picker search bar layout.

## Version 3.0.74 (2026-12-23)

### Smart Screen Resolution & DPI Checker and Silent Smart Boundary Auto-Adaptor
* **[New]** **Smart Screen Resolution & DPI Checker:** Added live hardware/window resolution, exact DPI & bucket, aspect ratio, orientation, multi-window/split-screen, layout tier (Ultra-Compact through Tablet), and usable safe-area (dp excluding status bar, navigation bar, cutouts, and open keyboard) inspection across the app and inside **UI & Display Settings**.
* **[New]** **Silent Smart Boundary Checker & Auto-Adaptor:** Added measure-pass `smartBoundaryFit` and `smartModalBounds` guards across header/tab/dock chrome, root theme, and core modals (Menu, UI Settings, Map Picker, Advance Orders, Full Booking, Directory, Chat Profile/Link dialogs, and Fullscreen modals) that silently detect and adapt any element or modal exceeding usable screen bounds with damped anti-oscillation protection.
* **[New]** **Live Boundary Health & Safe-Area Debug Overlay:** Added a live Boundary Health & Auto-Adjustments card with a **Re-Scan** button plus an optional **Show Safe-Area Overlay** toggle inside **UI Settings** (available to all riders).

## Version 3.0.73 (2026-12-23)

### Clean Single-Rider Catch Transfer, Ghost Old-Message Fix, and Repeating Catch SOS Ringtone
* **[Fixed]** **Single-Rider Ownership After Catch Transfer:** Fixed caught customers remaining under both the original rider and the catching rider by forcing clean roster handoff for both riders (`isForcedCater = true`), letting SOS Catch bypass the `#1 Lineup Queue` check, and enforcing live single-owner filtering in Rotations and the active-catering cache.
* **[Fixed]** **Old Customer Messages Reappearing as New (`rt_*` Ghost Bubbles):** Stopped `LokalexForegroundService` from synthesizing fake `rt_*` chat bubbles out of stale `customer_chat_meta` summaries, purged any previously cached `rt_*` ghost bubbles on startup/cleanup, and prevented `reopenChatToInbox` and non-message metadata/read-receipt updates from bumping message timestamps.
* **[New]** **Repeating Catch SOS Ringtone & Silence Controls:** Added a looping screen-off–safe Catch SOS ringtone and urgent vibration (60s safety timeout, respects Silent/Vibrate mode) that automatically stops when caught, cancelled, or marked Done, with one-tap **`🔕 Silence`** controls on the notification and in-app SOS Catch banners.

## Version 3.0.72 (2026-12-22)

### Screen-Off Reliability & Smooth Chat Scroll, Passwordless Login & Multi-Location Profiles, Advance Orders Calendar, Pathfinder Map Search & Satellite Mode, Apple/Google Maps Conversion, and Server-Only Full Booking Mode
* **[Fixed]** **Off-Screen Reliability, Zero-Lag Messaging & Chat Scroll Anchor:** Improved background screen-off reliability, reduced lag when receiving messages, opened chat rooms directly at the latest message, and prevented automatic jumps to the bottom while scrolling through older chat history.
* **[Fixed]** **Passwordless Login, Done Chats & Catch Cleanup:** Blank password login checks the database first with an optional Set-Password popup (`Skip & Sign In`); Done chats stay in Done (including standalone `👍` replies); and cancelled Catch requests clear cleanly across aliases without lingering banners.
* **[New]** **Multiple Saved Customer Locations & Accurate Auto-GPS:** Displays all saved customer locations in Chat Info and Directory cards, and upgrades map/address pickers to acquire an accurate live GPS fix automatically on open.
* **[New]** **Advance Orders Calendar Mode & Compact SOS Catch Banner:** Added a Calendar tab to Advance Orders (`1 hr` / `30 min` slots, `6AM–10PM` / `24h` toggle, multiple bookings per slot, delivered filter) and compacted SOS Catch banners so long reasons never bloat the screen.
* **[New]** **Pathfinder Live Map, Place Search, Instant Link Jump & Satellite Mode:** Added an embedded live Rider+Customer map to Live GPS, added place search and instant Google/Apple Maps link jump to the map picker, and added a free **`🛰️ Sat` / `🗺️ Map`** (Esri World Imagery + Labels) toggle across app map modals and customer web maps.
* **[New]** **Apple Maps & Google Maps Link Conversion + Add as Customer Location:** Clicking any Apple Maps or Google Maps link in chat converts it to a Google Maps URL, opens Google Maps directly, copies the converted link, or saves it directly to the customer's linked profile (as a new location or replacing main).
* **[New]** **Full Booking Auto-Reply Mode (Server-Only + Admin Settings):** Added Admin **`🚫 Full Booking`** settings (Manual / Auto 0-Available modes, per-customer cooldown, `{customerFirstName}` template, live status pill) while keeping client-side sending disabled so multiple active riders never send duplicate replies.

## Version 3.0.71 (2026-12-19)

### Instant Chat Card Sync, Clickable Links & Phone Numbers in Messages, and Screen-Off Notification Reliability Fix
* **[Fixed]** **Chat Card vs. Chat Content Sync & Delay Fix:** Fixed chat cards lagging behind new messages or showing stale previews by syncing `_chatList` previews, timestamps, unread badges, and descending sort order immediately when real-time messages arrive or are edited, fixing device clock-skew shadowing newer server updates in `mergeCanonicalChatMeta`, and canonicalizing optimistic chat card keys.
* **[New]** **Directly Clickable Phone Numbers, Links & Emails in Chat:** Phone numbers, URLs, Google Maps pins, and email addresses inside chat bubbles (Live Chat, Quoted Previews, Store Order Chats, and Customer Order Chats) are now directly tappable with clean action sheets (Call, SMS, Copy, Open in Browser / Maps, Email) while preserving long-press message options and removing duplicate bottom pills.
* **[Fixed]** **Screen-Off Notification Reliability, Diagnostics & 10s Self-Test:** Fixed API 29–33 foreground service startup, extended wake-lock hold on screen-off heartbeats with 40-second delta catch-up and immediate reconnect on timeout, added bounded fallback delta sync in `LokalexKeepAliveReceiver`, and added a Live Notifications & Service Check plus a `Test Screen-Off Alert (10s)` button inside the Battery Optimization dialog.

## Version 3.0.70 (2026-12-19)

### QR Ph Top-Up, Battery & Screen-Off Keep-Awake, Reply Linking & Permanent Attachment Retention, Customer Message Edit Sync & Cleaner Update Banner
* **[New]** **QR Ph Rider Credit Top-Up (Separate Fees per Method):** Riders can now top up credits via **QR Ph** in addition to **GCash**, with separate admin-configurable fee percentages and enable toggles per payment method.
* **[New]** **Battery Optimization Guide & Screen-Off Keep-Awake Fix:** Added a one-tap **Battery Optimization** setup dialog (in the Menu and top banner) and upgraded the background service (`remoteMessaging`, `WifiLock`, 45-second Doze-proof heartbeat, and screen-off recovery) so chats and lineup alerts stay alive with the screen off.
* **[Fixed]** **Customer Reply Linking & Older Message Preview:** Fixed replies failing to link to older messages or multi-photo bundles, added quote photo thumbnails, and tapping an earlier quoted message now opens an in-app preview dialog with clickable photos and documents.
* **[New]** **Permanent Retention for Customer Attachments:** Incoming customer documents, photos, and voice messages are now permanently archived (skipping videos to protect storage), backed by persistent local document caching (`retained_docs`), expired Facebook link refresh, and automatic backfill.
* **[Fixed]** **Customer Message Edits & Cleaner Update Banner:** Fixed live customer edited messages syncing reliably in chat, and simplified the **Update Available** banner to display only the new version number.

## Version 3.0.69 (2026-12-18)

### Admin Privileges Toggle Switch (Full Rider Mode) & Photo Editor Whites/Blacks Intensity
* **[New]** **Personal Admin Privileges Toggle Switch (Full Rider Mode):** Logged-in Admin accounts can now toggle **`🛡️ Admin Privileges`** **ON** or **OFF** directly inside the **Lokalex Menu**. When turned **OFF**, the app switches into **Full Rider Mode** — hiding Admin Settings and Force/Ban/Delete controls, enforcing ordinary rider credit gates, daily break limits, lineup queue rules, and showing your own rider commission while leaving Inspector/TL accounts and other Admins unaffected (automatically resets ON at logout).
* **[New]** **Photo Editor Whites & Blacks Intensity Sliders:** Added dedicated **`Whites`** and **`Blacks`** tonal intensity sliders (`-100` to `+100`) inside the Photo Editor **Adjust** tool to selectively brighten/tame highlight whites (menu paper) and deepen/lift shadow blacks (printed text/ink) without shifting midtones, with live preview and full-HD export.

## Version 3.0.68 (2026-12-17)

### Camera Autofocus & Manual Focus, Spotlight Anti-Glare, Editor Auto Enhance Text Clarity, Unobstructed Tool Dock & 1x–6x Zoom
* **[New]** **Camera Autofocus (AF) & Manual Focus (MF) + Tap-to-Focus/Meter:** Added an **`AF / MF`** toggle pill to the in-app camera with continuous autofocus + animated Tap-to-Focus/Meter (`AF`) reticle, plus a Manual Focus distance slider (`Macro` / `0.5m` / `∞` presets) with non-linear close-up precision, `AE`-only tap metering while in `MF`, and fixed-focus sensor protection on ultrawide/front lenses.
* **[New]** **Camera & Photo Editor Spotlight Anti-Glare (Light Reflection Suppression):** Added a **`✨ Anti-Glare`** toggle in the Camera (with highlight-safe `-1 EV` protection and max-quality capture) and an **`Anti-Glare` (0–100)** slider in the Photo Editor to remove bright spotlight/ceiling washout while preserving natural lighting and saturated colors.
* **[New]** **Photo Editor Auto Enhance & Clarity for Crisp Fonts/Text:** Added a 1-tap **`✨ Auto`** button on the bottom zoom strip plus **`✨ Auto Enhance`** and **`Clarity` (0–100)** sliders inside **Adjust** to balance dim shadows and sharpen small menu prices and text without boosting background grain (live preview + full HD export).
* **[Improved]** **Unobstructed Photo Editor Tool Dock & 1×–6× Focal Pinch-Zoom:** Moved the floating tool rail into a dedicated docked bar below the canvas (or beside it in Landscape) so tools never cover the image, and added `1.0×–6.0×` pinch-zoom, panning, `Fit 1x`, and `Pan` lock for refined corner/drawing precision.

## Version 3.0.67 (2026-12-17)

### Photoshop-Style Perspective Straighten, Upgraded Camera Auto-Crop, Smoother Live Chat, Multi-Customer Catering & Double-Pill Fixes
* **[New]** **Photo Editor Perspective Straighten (Auto & Manual Edge Detection):** Added a Photoshop-style Perspective tool inside the HD Photo Editor (available across Chat Viewer, Camera Preview, Gallery Picker, and Store Menu DB editing) with automatic edge detection, 4 draggable corners + 4 edge midpoint handles, 3×3 projective alignment grid, live 2.5× corner magnifier loupe, convexity guard, and non-destructive Apply / Re-Adjust / Reset Original.
* **[Improved]** **Upgraded Camera Auto-Crop Edge & Rectangle Detection:** Rebuilt menu/document edge detection with multi-pass hysteresis edges, color-aware contrast, border-background sheet segmentation, outer-inward 4-line fitting, centroid-angle corner ordering for tilted sheets, wider close-up/small-card support (8%–97% frame area), and viewport-aligned live preview locking.
* **[Improved]** **Smoother Live Chat Performance:** Moved gallery/camera photo preparation, bitmap compression, and local SQLite cache writes off the screen thread, added instant sending bubbles for documents, eliminated duplicate post-send list rebuilds, isolated keyboard animations from message bubbles, replaced heavy subcomposed photo tiles with compact `AsyncImage` thumbnails, and cached cart draft lookups in memory.
* **[Fixed]** **Done Chat & Same-Day Repeat Order Sync Fixes:** Fixed Done chats staying marked as Catered when a rider is still catering another customer, prevented earlier same-day Done receipts from purging a customer's second active order, stopped auto-reopen from pulling actively catered chats back into Inbox, and fixed same-day Done timestamps to update the latest uncompleted receipt.
* **[Fixed]** **Double Floating Pill Fix:** Fixed rapid app-switching lifecycle races that could leave a frozen duplicate floating pill on screen alongside the live pill.

## Version 3.0.66 (2026-12-16)

### Store Account Rework & Direct Rider Chat, BIR-Compliant Delivery Summary, Customer Sign-Up & SMS OTP, Multi-Line Chat, Force Cater Auto-Msg & Catering Sync Fix
* **[New]** **Full Store Account & Merchant Ecosystem Rework:** Admins can now create dedicated Store accounts with a complete Store Portal (Orders, Simple & Complex Menu Builder, Promo Banners, Store/Platform Vouchers, Live Sales & Commission Summary, 3-Way Customer-Store-Rider Order Chat, Direct Store-to-Rider Chat, and Direct Customer Order creation). Riders can claim live Store Orders with one-tap Store Call/Copy and confirm item availability, and legacy empty store bucket rows are filtered out.
* **[New]** **BIR-Compliant Delivery & Payment Summary (Wizard & SmartCart):** Replaced Official Receipt wording across previews, images, text summaries, chat captions, and exported filenames (`lokalex_delivery_summary_*.png`) with `DELIVERY & PAYMENT SUMMARY`, added `Order Ref: #LKX-YYYYMMDD-XXXX`, separated `MERCHANT ITEM(S) (Pass-Through Reimbursement)` (with optional store tags and `Item Subtotal`) from `DELIVERY & SERVICE FEES` (`Delivery Fee` and `Handling Fee`), updated total callouts to `TOTAL PAYABLE TO RIDER (Cash on Delivery or Rider's GCash)`, updated GCash labels to `PAY DIRECTLY TO RIDER'S GCASH` / `Rider GCash Name:`, and added the bold non-tax disclaimer above the thank-you footer.
* **[Fixed]** **Customer Sign-Up Location Picker, Split Address Fields & Optional SMS OTP:** Fixed the Philippines Region → Province → City/Municipality → Barangay selector failing to load in release APKs, split House No., Street, and Landmark into three separate inputs, and added optional prepaid Philippine SMS OTP verification (Semaphore / PhilSMS, configurable in Admin Menu → SMS OTP Settings).
* **[Fixed]** **Multi-Line Chat Input for Store & Customer Chats:** Enabled smooth multi-line message typing across Store Direct Rider Chat, 3-Way Order Chat, and Customer Direct Rider Chat instead of limiting messages to a single horizontal line.
* **[New]** **Optional Force Cater Auto-Message:** Admins, Inspectors, and Team Leaders can now toggle an optional per-order Auto-Message (OFF by default, with customizable template in Admin Auto-Message Settings) when Force Catering a customer to notify them which rider was assigned.
* **[Fixed]** **Stale Multi-Customer Catering Sync & Move-to-Inbox Cleanup:** Fixed an issue where cancelling one customer from a multi-customer rider or moving a customer back to Inbox could leave that customer stuck under the old rider on other riders' phones.

## Version 3.0.65 (2026-12-15)

### Back-Swipe Close Confirmation, True #1 Lineup Ringing (Even in Pill Mode), Accurate Queue Rank & Instant Low-Data Update Alerts
* **Back Button & Back-Swipe Now Close the Open Screen With Confirmation:** Pressing Back or swiping Back inside the **Cart Wizard** (any step), **Photo Editor**, **Camera**, **Commission**, **Directory**, **Store Menus**, **Menu**, **Customer Store/Cart/Order views**, or settings screens now asks for confirmation before closing that window instead of accidentally minimizing the app or losing work.
* **Real Ringing Effect When You're #1 in Lineup (Works in Pill Mode Too):** Reaching **#1 in the Available lineup** now plays a real looping phone ring and vibration — even when minimized in **Pill Mode** or when your screen is off, and even if your Inbox chat chime is muted. While ringing in Pill Mode, the floating pill stays bright and pulses **`🔔 #1 NEXT!`** — tapping the pill (or **Acknowledge & Stop Alarm**) stops the ring immediately. Admins who line up as Available now receive `#1` ringing too.
* **No More False "#1" Flash When Going Available:** Fixed a bug where both riders and admins could briefly see **`#1`** (or the *"Ikaw na ang Sunod!"* popup) for a second right after tapping **Available** before moving to their true spot in line. The app now applies cooldown immediately, refreshes receipts before reporting your lineup position, and waits briefly for confirmation before ringing.
* **Instant, Ultra-Low-Data Update Notifications (Riders, Admins & Customers):** Online riders and admins are now alerted within seconds whenever a new app update is published (using ~0.2 KB), and customers/reopening users get a tiny ~250-byte check on open/resume (with a 5-minute cooldown and zero automatic APK downloads). New updates show a one-time notification, a dismissible **Update Available** banner, and a **`NEW`** badge in the Menu — while actually saving data by skipping full release history on routine syncs.

## Version 3.0.64 (2026-12-15)

### Cleaner Live Chat, Faster App, Working Old Photos & Menu Camera Mode
* **No More Mixed-Up Customer Messages:** Fixed a bug where switching chats quickly could briefly show messages from another customer inside the wrong chat thread.
* **Unread Chats Stay Unread for Other Riders:** Opening a customer's chat now marks it as read only on your phone instead of clearing the unread alert for every other rider. The "Seen by" stamp at the bottom of the chat still shows who has viewed it.
* **Less Lag After Long Use & Switching Apps:** Reduced heavy background refreshes, trimmed chat memory, smoothed out the floating pill, and made the App Tour voice load only when you actually start a tour so the app stays snappy even after hours of use.
* **Old Sent Photos Load Reliably Again:** Kept permanent photo links instead of letting expiring Facebook links overwrite them, and added automatic link refresh when opening older photos that previously failed to load.
* **Take Single or Multiple Menu Photos & Edit Saved Menus in Live Chat:** Inside **Live Chat → Menu → Add / Manage Store Menus**, riders can now snap a **Single Shot** or **Multi-Shot (Bulk)** photos straight from the camera instead of leaving the app. Riders can also tap **Edit** on any store menu photo (in Manage Store Menus or inside the chat photo viewer) to crop, draw, or blur and save the updated menu straight back to the database — ordinary non-menu chat photos are never saved to the store menu database.

## Version 3.0.63 (2026-12-14)

### Rider Status & Logins Permission Protection
* **Ordinary Riders Can No Longer Force-Change Other Riders' Status:** Locked down the **Logins** tab and central dispatch controls so ordinary riders cannot tap another rider's row to force them into **Available**, **Catering**, **Break**, **End Shift**, **+ Time In**, **Edit Time In**, **Void Login**, or **Day-Off** changes. Only Admins, Inspectors, and Team Leaders with Force Status permission can modify other riders.
* **Other Riders' Profiles Are Now View-Only:** When an ordinary rider opens another rider's profile card in **Logins** or **Rotations**, **Edit Profile** and **Set Day-Off** are hidden so riders can only change their own details.

## Version 3.0.62 (2026-12-14)

### Available Rider Lineup Fix When Credit-Based Catering Is On
* **Available Riders Missing in Rotations Lineup:** Fixed a bug where turning on Credit-Based Catering caused funded **Available** riders to disappear from the **Rotations** lineup (`Available [0]`) after restarting or updating the app while other riders' credit balances had not finished loading yet.
* **Live Credit Wallet Sync & Matching Lineup Count:** Automatically loads all riders' credit wallets when Credit-Based Catering is on (and when tapping **Refresh**), updates the Rotations lineup immediately whenever credit balances change, and keeps the top **Rotations** tab count synced with the **Available** list.

## Version 3.0.61 (2026-12-14)

### Natural Tour Voice-Over, Pick-Your-Own Topics & Instant Mid-Tour Close
* **More Natural-Sounding Voice-Over:** The Live App Tour now chooses your phone's highest-quality local natural English voice, speaks at a warmer conversational pace, and pauses naturally between sentences instead of reading in a flat robotic tone.
* **Choose Any Single Tour Topic Anytime:** Opening **Live App Tour** now shows a clean **Topic Picker** with every topic separated (13 Rider topics and 5 Customer topics) so you can view just the topic you want — or tap **Play Full Tour** to watch the entire walkthrough automatically.
* **Easy Close Mid-Tour From Any Screen:** Added an always-visible **Close** button in the tour bar and a floating top-right **Close Tour** pill so you can exit immediately at any step, stopping voice playback and closing all opened menus cleanly.

## Version 3.0.60 (2026-12-14)

### Voice-Over Auto-Guided Live App Tours With Live Menu Opening
* **Clear English Voice-Over & Automatic Tour Playback:** Both the Rider and Customer Live App Tours now speak clear English instructions aloud automatically using your phone's built-in offline voice (zero extra mobile data) and advance smoothly to the next step after each explanation — with **Auto / Paused**, **Mute**, **Replay Voice**, and **Topics** jump controls anytime.
* **Live Menus & Screens Open Automatically During the Tour:** As the tour narrates each guide, it automatically opens the real menus, dialogs, and screens being explained (**Menu Settings, Profile, GCash Setup, App Updates, Credit Wallet & Top-Up, Directories, Store Menus, Commission, Advance Orders, and Smart Cart** for riders; **Partner Store Menus, Cart Checkout, Manual List Payment, Orders Chat, and Profile** for customers) with highlighted rows and a floating narrated dock that never covers what is open.

## Version 3.0.59 (2026-12-13)

### Interactive Live App Tours for Customers & Riders
* **Customer Live App Tour:** Guides new customers step by step on how to browse and order from local stores, send a direct **Manual List** order to a rider, pick **Cash on Delivery** or **GCash**, and chat live with their rider inside **Orders** — plus a **Tour** button anytime to replay.
* **Rider Live App Tour (13 Interactive Guides):** Automatically launches on first rider login (and stays available anytime inside **Menu → Live App Tour (13 Guides)**) with screen spotlights, a **Topics** quick-jump menu, and **Try Now** buttons for Account & GCash setup, Chat Folders, Chat Card actions, Catering → Receipt → Done workflow, App Updates, Top-Up Credits, Directory & Store Menu photos, Queue/Break/End Shift, Commission & Gross, Scheduled/Advance Orders, and Smart Cart & Wizard.

## Version 3.0.58 (2026-12-13)

### Header Credit Balance & Top-Up Shortcut, Cleaner Menu & Rider Version Badges
* **Credit Balance & `+` Top-Up Shortcut in Top Bar:** Replaced the top-right header controls with `[+] [₱XX.XX | ↻]`. Tap your live credit balance anytime to open **My Credit Wallet**, tap the green **`+`** button to jump straight to **GCash Top-Up** (or Wallet when disabled), and tap **↻ Refresh** to update chats, roster, and your latest credits all together.
* **Data Counter & Light/Dark Theme Switcher Moved Inside Menu:** Moved the live mobile data usage counter (`📶 X.XX MB`) and the **☀️ / 🌙** Light & Dark theme toggle out of the top bar and placed them neatly inside the **Menu** right next to your name.
* **Low-Data Rider App Version Badges:** Admins and team leaders can now see each rider or staff member's installed app version right beside their name in **Manage Riders** and the **Logins** list (Green = up to date, Amber = outdated, Gray `v?` = older build) with zero extra background polling.

## Version 3.0.57 (2026-12-12)

### Cart Notes, Manual Item Reordering & Clean Customer Store List
* **Mark as Note in Rider Cart:** Riders can now mark any cart line (or multiple selected lines at once) as a **Note** — such as store headers or special instructions. Notes do not need a price, category, or status, never affect subtotals or fees, and appear cleanly on the customer receipt as plain text lines with no price.
* **Move Cart Items & Notes Up or Down:** Added easy Up (**▲**) and Down (**▼**) buttons on every item and note in the cart so riders can arrange the list in any order, and that exact order is saved and shown on the customer receipt.
* **Clean Customer Store List:** Fixed Customer **Stores** to load only active registered merchant store accounts and owner-listed items directly, removing rider-only directory menu photo galleries from customer view (while keeping Rider **Chat → Menu** unchanged).

## Version 3.0.56 (2026-12-12)

### Email & Mobile Number Login Strictly Routes to Customer Accounts
* **Customer Login by Email or Mobile Number:** Signing in using an email address or Philippine mobile number (`09XXXXXXXXX` or `+639XXXXXXXXX`) now always logs you directly into your **Customer** account instead of accidentally opening a Rider or Store account.
* **Clear Rider & Store Sign-In Separation:** Riders and Store owners continue signing in smoothly using their Rider ID, name, or Store username with zero mix-ups when sharing a mobile number with a customer account.

## Version 3.0.55 (2026-12-12)

### Step-by-Step Philippines Address Sign-Up, Cleaner Checkout & Owner-Listed Store Catalogs
* **Step-by-Step Philippines Location Picker on Customer Sign Up:** New customers now choose their address step by step — starting from **Region**, then **Province / Metro District**, **City / Municipality**, and **Barangay** — with instant search covering all 17 regions, 1,647 cities/municipalities, and 42,042 barangays in the Philippines offline.
* **Simpler Customer Checkout & Profile:** Removed the Barangay dropdown from Customer **Manual List**, **Cart Checkout**, and **Customer Profile** so customers only enter their Delivery Address and payment mode when ordering.
* **Registered Store Accounts & Owner-Listed Items Only:** Removed scanned store menu photo galleries and menu-page badges from the Customer app so the **Stores** tab shows only active registered store accounts with items listed by the store owner, organized by owner categories with clear size (`From ₱XX`) and add-on pricing. (Rider **Chat → Menu** stays unchanged.)

## Version 3.0.54 (2026-12-11)

### Customer App & Sign-Up, GCash Auto Credit Top-Up, Low-Credit Queue Protection & Full Store Menu Sync
* **Unified Login & Customer-Only Sign Up:** Customers, riders, and stores now sign in from one unified login screen, with a **Create Customer Account** sign-up page exclusively for customers (rider registration is no longer shown).
* **Built-In Native Customer App:** Customers signing into the app now get the full Lokalex ordering experience directly inside Android — browse partner stores by category (`Food`, `Apparels`, `Gadgets`, `Bills`, `Cash In/Out`), swipe featured store banners, add items with flavors/add-ons, submit multi-store **Manual Lists**, and chat live with their assigned rider under **Orders**.
* **GCash Auto Credit Top-Up & Low-Credit Auto-Pause:** Riders can now top up their credit wallet anytime via GCash inside **My Credit Wallet** with automatic crediting once paid (the 2.5% GCash fee is deducted from the loaded amount with a live preview beforehand). When credit-based catering is turned on, riders who drop below the minimum credit balance automatically pause to **Break** after finishing their active delivery so they never block the `#1` lineup, and Admins can save PayMongo keys and auto-configure the webhook in **Rider Credits** settings.
* **Complete Store Menus in Chat & Visible Add Menu Button:** Fixed the **Store Menus** popup header inside chat so the **+ Add / Edit Store Menus** button is always clearly visible, and synced all saved store menus from the menu gallery index so every store with a saved menu shows up in **Chat → Menu**.

## Version 3.0.53 (2026-12-10)

### Reliable #1 Lineup Alerts, Screen-Off Keep-Awake, Queue Fairness & Menu Sync
* **Reliable #1 in Line Alerts (Standby & Pill Mode):** `#1 in Line` notifications and chimes now fire reliably even when the app is minimized, in Pill Mode, or right when a cooldown timer finishes.
* **Keep Awake While On Duty (Screen-Off Alerts):** Added a **⚡ Keep Awake While On Duty** switch inside **Message Chimes & Ringtones** (turned ON by default) so live customer chats and `#1 in Line` alerts arrive immediately even with the screen off — and automatically sleeps to save battery when you go on **Break** or **End Shift**.
* **Fair Queue Lineup & Multibooking Protection:** Riders can no longer take customers out of turn ahead of the `#1` available rider or multibook a second customer while another rider is waiting in the Available queue.
* **No More Accidental Breaks While Catering:** The **Break** button is now locked while actively catering a customer, and taking a break now asks you to pick a duration and tap **Start Break** so a stray tap won't accidentally put you on break mid-order.
* **Up-to-Date Store Menus in Chat:** Opening the **Store Menu** shortcut inside chat now refreshes directly from the Store Directory (with a **Refresh** button and page count badge) so every saved store menu item appears right away.
* **Accurate Release Notes & Customer Web Hub Chat:** App Release Notes now always pull and show the latest changelog cleanly for every new update, and riders can chat live with customers placing orders from the Customer Web Hub.

## Version 3.0.52 (2026-12-09)

### Closing Message Receipt Guard & Catering Reliability Fixes
* **No Closing Message Without a Receipt:** Riders can still mark a customer **Done** without a receipt, but the automatic *"Thank you / please rate us"* closing message is now only sent when a valid receipt exists for that rider's current delivery (never sent for un-receipted orders, inquiries, or Admin overrides, and never triggered by another rider's receipt).
* **Safer Customer Catering & Duplicate-Claim Warning:** Tapping **Cater** now confirms the customer's exact name, keeps the screen locked on the claimed customer during background refreshes so it never switches to another customer, and warns if the customer was already marked Done within the last 10 minutes with no new message.
* **Protected Receipts When Voiding:** Voiding a customer under one rider now only removes receipts created by that rider for the current delivery, so another rider's completed receipt for the same customer is never deleted.
* **Automatic Receipt Save Retries & Cleaner Done Status:** Receipts now retry saving automatically up to 3 times if there is a brief connection drop (with a clear alert if saving still fails), and chats are saved to the **Done** folder before sending the closing message so finished deliveries stay cleanly in Done.

## Version 3.0.51 (2026-12-08)

### Automatic Penalty Deductions & Full Rider Credit History
* **Full Credit History with Exact Date & Time:** Riders can now track every credit top-up, order fee, penalty deduction, and refund inside the upgraded full-screen **My Credit Wallet**. Transactions are grouped by day (**Today**, **Yesterday**, and earlier dates) showing the exact Philippine date and time it happened, who made the change, and the updated balance after every single entry.
* **Easy Access, Totals & Filters for Riders:** Riders can open **My Credit Wallet** right from their **Commission** screen (or the Menu) even when their balance is healthy. Inside, they can see quick totals for **Top-Ups**, **Deductions**, and **Penalties**, filter their history by type, and tap **Refresh** anytime for the latest balance.
* **All Penalties Automatically Deduct From Credits:** Fixed penalties, multi-day split or daily penalties, percentage penalties, manual commission penalties, and early-out penalties now automatically deduct from each rider's credit balance as soon as they apply on a catered day (and refund automatically if removed or cleared). This works even while the catering block switch is still OFF, so balances stay up to date ahead of time — with built-in protection against double-charging.
* **Clear Deduction Status for Admins:** Each penalty card in **Rider Penalties** now shows a clear badge indicating whether it has already been deducted from the rider's credits or will deduct on their next delivery, and Admins also have a quick **Sync** button in **Rider Credits** to verify today's active penalties on demand.

## Version 3.0.50 (2026-12-08)

### Multi-Day Penalties & Prepaid Rider Credit Wallet
* **Penalties Split Across Catered Days:** Admins can now choose to split a total penalty across multiple days (for example, ₱500 split across 5 days = ₱100 per day) or set a fixed daily penalty (₱ or %) for a chosen number of days. Only days when the rider actually caters a customer are counted — days off and absences are skipped automatically, and catering multiple customers on the same day only counts as one day.
* **Remove Penalties Instead of Waive:** Admins can now permanently **Remove** penalties instead of waiving them. For a multi-day penalty already in progress, Admins can choose either **Remove Remaining Days Only** (stops upcoming days while keeping past days on record) or **Remove Entire Penalty** (removes it completely and refunds any credit deductions).
* **Prepaid Rider Credit Wallet & Safety Limit:** Added a new **Rider Credits** manager in the Admin Menu where Admins can top up, deduct, or set each rider's prepaid credit balance and turn on a two-level safety threshold: riders see a **Low Credit Warning** banner when their balance gets low, and catering is automatically paused if their balance drops below the minimum required amount until an Admin tops them up. (Starts turned OFF so active riders are not locked out before Admins load starting balances; Admins and exempted riders can always cater.)
* **Automatic Deductions & Live Rider Wallet:** When turned on, company fees from completed deliveries and active penalties automatically deduct from the rider's credit wallet (updating automatically if a receipt is edited and refunding if voided or removed). Riders can check their live balance and transaction history anytime under **Actions → My Credit Wallet**, and Admin top-ups unlock catering right away.

## Version 3.0.49 (2026-12-08)

### Screen-Off Push Notifications & Sound Reliability Fixes
* **Fixed FCM Push Registration & Rider Identity Sync (`FcmTokenManager`, `LokalexForegroundService`, `LoginScreen`, `MainScreen`):** Fixed the `riderId`/`riderName` vs `rider_id`/`rider_name` preference key mismatch that prevented phones from registering FCM push wakeups or loading rider identity on background restarts; immediately syncs FCM token and updates the background service on rider/store login and deactivates the token cleanly on logout.
* **Reliable Screen-Off Notification Sounds & Wake-Locked Chime Playback (`LokalexChimeSynthesizer`, `ChatAlertNotifier`, `AndroidManifest`):** Added a bounded `PARTIAL_WAKE_LOCK` (`Lokalex:ChimePlaybackWake`) during custom chime playback so Android does not sleep mid-sound, routed background/screen-off Default Notification Sound alerts (including Advance Order, Catch Customer SOS, and #1 in Line alerts) through Android's sound-enabled `lokalex_alerts_channel` without double-ringing, and updated the default FCM manifest notification channel to `lokalex_alerts_channel`.
* **Screen-Off & Lock-Screen Foreground Detection (`MainActivity`, `LokalexForegroundService`, `LokalexFirebaseMessagingService`, `LokalexKeepAliveReceiver`, `ChatAlertNotifier`):** Added `MainActivity.isAppVisiblyForeground(context)` checking `PowerManager.isInteractive` and `KeyguardManager.isKeyguardLocked` so incoming messages arriving while the screen is off or locked over an open app still trigger full lock-screen notifications and sound.

## Version 3.0.48 (2026-12-07)

### Quick Clock-In & Cater, GCash QR Auto-Crop, Rider Contact & Password Setup Fixes
* **Quick Clock-In / End Break & Cater (`QuickClockInAndCaterDialog`, `RosterAndShiftRepository`, `ChatFeedScreen`, `MainScreen`):** Logged-off (`Offline`/`End`) or `Break` riders tapping **Cater** on a customer (or `Catering` in the status dock) now get a 1-tap `Clock In & Cater` / `End Break & Cater` confirmation that sets their status to `Available` first (recording official Time-In / closing Break and checking attendance schedules and queue fairness for non-admins, while Admins bypass the queue) before catering.
* **Automatic GCash QR-Code-Only Auto-Crop (`QrCodeAutoCropper`, `RiderGCashDetailsDialog`, `CartReceiptScreen`):** Added ML Kit QR code detection (with monochrome matrix fallback) to automatically crop uploaded GCash screenshots tightly to only the clean square QR code with a pure-white quiet zone (stripping blue card frames, headers, and phone UI), warns if no QR code is detected, and auto-crops uncropped existing QR images on load and receipt rendering.
* **Rider Contact Number Fallback Fix (`RiderProfileDialog`, `GCashDialog`):** Removed the hardcoded `09128690972` default fallback so riders without a saved phone number show `"No contact number set"` (with the Call button hidden) and empty GCash inputs instead of displaying another rider's number, and kept both `phone` and `phoneNumber` synced on profile saves.
* **First-Time & Reset Password Setup Flow (`LoginScreen`, `LokalexRepository`, `AdminManageRidersDialog`, `MainScreen`):** Enabled Sign In on passwordless rider accounts (newly created or password removed by Admin) to open a `"Create Your Password"` dialog requiring **New Password + Confirm Password** (preventing silent single-entry typos), plus optional initial/direct password controls in Admin Manage Riders.

## Version 3.0.47 (2026-12-07)

### Accessible In-App Downgrade, Live Version Catalog & Guided 2-Step Downgrade
* **Always-Accessible Version Selector (`LokalexMenuDialog`):** Renamed `"Check App Update"` to **"App Updates & Versions"** and opened `AppUpdateDialog` after every check — whether a newer release is found, the app is already up to date, or offline — so riders can always access recent builds and downgrade controls.
* **Live `version.json` Release List (`ApkUpdateDownloader`, `AppUpdateDialog`):** Parsed `releases[]` from `version.json` on both `200` and cached `304` responses to show recent builds (including `v3.0.46`, `v3.0.45`, `v3.0.44`, `v3.0.43`) with exact verified `apkUrl` links instead of relying only on stale hardcoded changelog entries.
* **Guided 2-Step Android Downgrade (`ApkUpdateDownloader`, `AppUpdateDialog`):** Replaced direct overwrite downgrades (which Android blocks) with a clear 2-step flow: **Step 1: Save `Lokalex-v<version>.apk` to the phone's public `Downloads` folder** (`MediaStore.Downloads` on Android 10+, `DIRECTORY_DOWNLOADS` on Android 8–9) or open in Browser so the APK survives app uninstall → **Step 2: Launch Uninstall Current App**, ready to install the saved APK directly from `Downloads`.

## Version 3.0.46 (2026-12-07)

### Reworked Rider Penalty System & Customer Google Maps Link Fix
* **Auto-Applied Rider Penalties on Catering (`ReceiptAndCommissionRepository`, `RosterAndShiftRepository`, `ChatRepository`, `LokalexForegroundService`):** Queued penalties automatically activate when a rider logs in and starts catering a customer (multiple pending penalties activate together on that shift), and sync in real time across devices via Supabase `commission_penalties`. Penalties added while a rider is already logged in & catering today apply immediately to today's shift, with an optional **"Defer to next shift instead"** checkbox to queue them for the next catering shift.
* **Fixed Amount (`₱`) & Live Whole-Shift Percentage (`%`) Deductions (`CommissionScreen`, `CommissionAccordionCards`, `CommissionReportFormatter`):** Percentage penalties dynamically recalculate live against the rider's entire shift gross as deliveries complete rather than freezing at creation time, and inline **Sanctions & Penalties** breakdowns + badges now appear directly on each rider's Commission Accordion Card and text reports.
* **Full-Screen Per-Rider Penalties Manager (`AdminPenaltiesDialog`, `LokalexMenuDialog`, `MainScreen`):** Added a dedicated **⚖️ Rider Penalties** manager accessible from both the **Commission** screen and the **Admin Menu**, listing every rider's **Pending**, **Active Today**, and **Past / Waived** penalties with Add, Edit, and Waive/Remove actions.
* **Customer Google Maps Link Persistence & Legacy Fallback (`DirectoryAndRatesRepository`):** Fixed customer directory saves dropping `mapLink` on edits/updates, prevented blank saves from overwriting existing pins, preserved multi-location `locations[]` arrays, and added automatic fallback extraction across legacy directory fields and snake_case keys.

## Version 3.0.45 (2026-12-06)

### Instant Order Lineup Badges & Real-Time Sync Fix
* **Reactive & Instant Lineup Badges (`ChatFeedScreen`, `ChatRepository`):** Wrapped lineup rank calculation in `derivedStateOf` so `#1 / #2 / #3` badges recalculate and re-sort immediately on every chat change, applied instant optimistic UI updates with automatic rollback on network errors, and removed the redundant 500-chat full re-download after toggling lineup.
* **Fixed Real-Time Overwrite & Suppressed Echoes (`ChatRepository`, `LokalexForegroundService`):** Fixed `applyRealtimeChatMetaUpdate` and `mergeCanonicalChatMeta` (with `serverUpdatedAtMs` tie-breaking) so older local rows never overwrite incoming live lineup changes when the message timestamp is unchanged, and ensured lineup changes on already-read threads are never skipped as read-receipt-only echoes.

## Version 3.0.44 (2026-12-06)

### Automatic Customer Order Lineup Badges & Individual Multi-Booking Settings
* **Automatic Customer Order Lineup Badges (`ChatMeta`, `ChatRepository`, `ChatThreadListPane`, `ChatConversationPane`, `ChatFeedScreen`):** Any logged-in rider can 1-tap add or remove waiting `Inbox` customers in the Order Lineup from the expanded thread card (`📋 Lineup Customer`) or the conversation `⋮` menu (`• + Lineup Customer`). Queued customers automatically receive FIFO numbered badges (`#1 LINEUP`, `#2 LINEUP`, `#3 LINEUP`…) based on when they were lined up, float to the top of Inbox in order, and auto-clear whenever catered, marked Done, Cancelled, Banned, or moved to Applicant/Scheduled.
* **Individual Per-Rider Multi-Booking Settings (`BookingLimitsConfig`, `RosterAndShiftRepository`, `AdminBookingLimitsDialog`, `RotationsComponents`):** Reworked **Active Bookings Limit** (`Max Orders`) into a full-screen dialog with General settings (`Off`, `Fixed 1–20`, `Auto Income-Based`) plus per-rider overrides (`General`, `Fixed`, `Auto`, `No Limit`). Turning General Limit OFF gives General riders no limit while individual caps remain enforced, and Rotations cards display `★` / `∞ ★` on individually configured riders.

## Version 3.0.43 (2026-12-06)

### Prevented Doubled Receipts on Edited Active Orders
* **Same-Session Receipt Overwrite (`CartReceiptScreen`, `CartReceiptModelsAndRenderer`, `ReceiptAndCommissionRepository`):** Editing or re-sending an active receipt no longer creates a second row after 15 minutes (`RECEIPT_EDIT_REUSE_WINDOW_MS`) or 10 minutes (`saveReceiptToSupabaseDetailed`). As long as the customer's receipt is still uncompleted or matches the same active catering session (`startedAtMs`), saving updates the canonical receipt in place.
* **Session-Based Receipt & Commission Deduplication (`Receipt.deduplicateReceipts`):** Receipts sharing the same rider, customer, date, and `startedAtMs` catering session now collapse to a single canonical entry even when corrected >5 minutes later or with updated fee amounts, keeping the newest corrected record while preserving completion (`doneTime`, `duration`, `completedAtMs`).

## Version 3.0.42 (2026-12-05)

### Cleaner Delivery Rates Modal
* **Removed Base Rates Overview Card (`ChatFeedScreen`):** Removed the static Base Rates Overview section from `ChatDeliveryRatesDialog` so riders go directly to the municipality filters, search bar, and live Supabase barangay delivery rate list.

## Version 3.0.41 (2026-12-05)

### Faster Startup Chat Loading, Lag-Free Typing & Live Customer Portals
* **Instant Parallel Chat Fetch on App Open (`MainScreen`, `LokalexRepository`):** Starts fetching `customer_chat_meta` immediately in parallel on app launch instead of queuing behind disk config hydration, settings, queue settings, and roster downloads, and removes duplicate startup downloads via `skipInitialBootstrap` (with zero local inbox disk snapshot).
* **Smooth, Lag-Free Typing & Room Switching (`ChatRepository`, `ChatFeedScreen`, `ChatConversationPane`, `ChatThreadListPane`, `LokalexHeader`, `MainScreen`):** Stopped local rider typing status from mutating `_chatList` and isolated typing state inside `ChatRoomHeaderSubtitle`, isolated 5-second data-usage and 15-second advance-order alarm timers into leaf composables, moved SQLite room cache reads off the UI thread, replaced heavy room-open 500-thread `forceMessageUpdate` calls with lightweight single-room delta sync, debounced customer search (150ms), and capped composer height (`maxLines = 5`).
* **Rider Login Label Clarity (`LoginScreen`):** Updated the rider login signup button from `"Create a Customer Account"` to `"Apply as a Lokalex Rider"`.
* **Live Customer Hub & Store Menus Web Portals (`hub.lokalexdeliver.com`, `menu.lokalexdeliver.com`):** Launched live Cloudflare Workers backed by Supabase for customer signup/login/ordering/order tracking (`https://hub.lokalexdeliver.com`) and saved store menus (`https://menu.lokalexdeliver.com`).

## Version 3.0.40 (2026-12-05)

### Live Customer Map Sharing Portal (`map.lokalexdeliver.com`) & Live GPS Tracking
* **Hosted Customer Map Web Portal (`https://map.lokalexdeliver.com`):** Deployed the Cloudflare Worker `lokalex-customer-map` connected to `map.lokalexdeliver.com` and Supabase (`map_calculations` & `live_sessions`), providing mobile-first Leaflet/OpenStreetMap pages for **Customer Drop-Pin (`/pin/<id>`)** (1-tap GPS + draggable pin + landmark note + automatic Haversine distance/fare + Google Maps link preview + Messenger-to-Chrome banner) and **Live Rider GPS Tracking (`/track/<sessionId>`)** (live 4-second rider location updates, distance/ETA HUD, and optional mutual **"Share My Pin With Rider"**).
* **Fixed `map_calculations` Sync & Removed Fake Placeholders (`MapCalcDialog`):** Fixed the broken `refreshMapCalculations()` query (removed nonexistent `created_at` column), removed hardcoded `#104`/`#103` sample items, added 8-second live refresh while open, and added **Open Maps**, **Copy Pin**, and **Copy Link** controls on each real customer pin record.
* **Fixed Share Location & Live GPS Session Broadcasting (`ShareLocationDialog`, `LiveGpsSessionDialog`, `LokalexRepository`):** Replaced dead `lokalex.ph` URLs with real `https://map.lokalexdeliver.com/pin/<id>` & `/track/<sessionId>` links backed by Supabase, and wired `startLiveGpsSession()` / `stopLiveGpsSession()` so active Live GPS sessions broadcast live rider GPS every 8 seconds and surface customer-shared pins directly in the app.

## Version 3.0.39 (2026-12-04)

### Logical Multi-Camera 0.6x Physical Routing & System Ultrawide Fallback
* **True `0.6x` Physical Sub-Sensor Routing (`Camera2Interop.Extender.setPhysicalCameraId`):** Fixed `findUltrawideLensCandidate()` previously discarding sub-cameras from `CameraInfo.physicalCameraInfos`, `Camera2CameraInfo.getCameraCharacteristicsMap()`, and `CameraManager.getCameraIdList()` that weren't listed in top-level `availableCameraInfos`. Logical multi-camera phones that expose `0.6x` strictly as a sub-sensor now bind directly via `setPhysicalCameraId` both when tapping `0.6x` and when pinching out below `1.0x`.
* **Live `ZoomState` Observer + System `0.6x` Fallback:** Added asynchronous `zoomState` observation in case a device publishes `minZoomRatio < 0.95f` after session start, plus a `Sys 0.6x` pill (and a one-time pinch-out notice) on OEM HALs (e.g., Vivo/Oppo/Realme) that restrict third-party apps from accessing the physical `0.6x` hardware sensor.

## Version 3.0.38 (2026-12-04)

### Camera Viewport Clipping Fix (Portrait & Landscape) + Pinch-to-Zoom 0.6x Lens Switching
* **Fixed Elements Behind Camera Viewfinder (`LiveCameraCaptureDialog`):** Added strict View + Compose clipping (`Modifier.clipToBounds()` on both `CameraPreviewViewport` and `AndroidView`, plus `previewView.clipToOutline = true` / `ViewOutlineProvider.BOUNDS` / `clipChildren = true`), elevated Portrait Top/Bottom bars and Landscape Left/Right rails with `Modifier.zIndex(1f)` + opaque `Color.Black` surfaces, and widened the Landscape Left Controls Rail to `152.dp` so `Switch Camera`, `Flash`, `Land`, and `EV Slider` never sit behind an overflowing camera preview.
* **Pinch-to-Zoom with Automatic `0.6x` Ultrawide Switching:** Added `detectTransformGestures` pinch-to-zoom directly on the camera viewfinder (`1.0x` to `maxZoomRatio`) that automatically switches to the `0.6x` ultrawide lens whenever the user zooms away below `1.0x` (supporting both logical zoom and split physical rear sensors, and cleanly returning to `1.0x` when zooming back in).
* **Enhanced `0.6x` Lens Detection:** Updated `findPhysicalUltrawideCameraId()` to also evaluate sensor FoV (`SENSOR_INFO_PHYSICAL_SIZE / focalLength`), `CameraInfo.intrinsicZoomRatio`, and `CameraInfo.physicalCameraInfos`.

## Version 3.0.37 (2026-12-04)

### Rider Weekly Attendance Schedules, Adaptive Landscape Camera, 0.6x Lens & Screen Bounds Fix
* **Rider Weekly Attendance Schedule & Anti-Loophole Enforcement:** Added manual 7-day (`M T W Th F Sa Su`) per-rider attendance scheduling in **Menu → Attendance Schedule** (applies to Riders, Part-Timers, and Team Leaders; Admins & Inspectors are exempt) with live Realtime sync and admin **Allow Today / Revoke Today** overrides that automatically reset at midnight (`Asia/Manila`). Enforced schedule restrictions across **Available (Time In)**, **Manual Catering**, **Chat Catering**, and **Catch Customer** so restricted riders cannot work around blocks.
* **True Landscape & Portrait Camera Overhaul (`LiveCameraCaptureDialog`):** Switched camera orientation handling to hysteresis (`±20°` deadzones) + 400 ms settle debounce driving adaptive **Portrait** (`Column` Top Bar → Viewfinder → Bottom Bar) and **Landscape** (`Row` Left Controls Rail → Viewfinder → Right Shutter Rail) layouts with **Lock Orientation** support — eliminating portrait-stuck elements and off-screen shutter clipping.
* **Physical `0.6x` Ultrawide Camera Detection & Lens Toggle:** Added `Camera2CameraInfo` physical rear lens focal-length inspection (`findPhysicalUltrawideCameraId`) alongside logical `zoomState.minZoomRatio < 0.95f` so devices exposing ultrawide as a separate rear camera ID now show and switch `0.6x / 1x` cleanly while always defaulting to `1x`.
* **Fixed Screen Bounds Clipping on Android 15 Dialogs (`FullscreenEdgeToEdgeDialog`):** Added `LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS` / `SHORT_EDGES`, transparent system bars, and `WindowInsets.safeDrawing` padding plus structured `Column(weight(1f))` composition across `LokalexPhotoEditorDialog`, `LiveCameraCaptureDialog`, `EditImageDialog`, `FullscreenPhotoViewerDialog`, `FolderPhotoPickerDialog`, `VideoPlayerDialog`, `PdfViewerDialog`, and `AdminShiftScheduleDialog` so bottom `Apply`, `HD On`, `Send to Customer`, and shutter buttons never clip off-screen.

## Version 3.0.36 (2026-12-04)

### Ghost Chat & Receipt QR Fixes, Bundled Photo Overhaul, Camera Modal Upgrade & Media Editors
* **Fixed Ghost `"Customer..."` Inbox Chats & Manual Catering Safety:** Stopped `fetchRecentGlobalMessages()` from synthesizing fake Inbox `"Customer <id>"` threads for Done/outgoing-only farewell rows, blocked non-Messenger/manual IDs in `sendEndChatAutoMessageIfEnabled()` and `sendMessageDetailed()`, guarded `updateChatMetaFields()` with `allowCreate = false` so manual customers never create ghost `customer_chat_meta` rows, and cleaned up existing synthetic ghost rows in Supabase.
* **Fixed Invalid Receipt QR Codes:** Removed the fake decorative `generateInstaPayQrBitmap()` noise generator and hardcoded `"09120600138"` fallback; receipts now render a QR box strictly when the rider has uploaded a real GCash QR screenshot and show clean text-only GCash details otherwise.
* **Fixed Bundled Photo Sending (Android + Cloudflare Worker `dry-firefly-ee76`):** Deployed Worker fixes enabling multipart `filedata` relay fallback for images, 24-hour `MESSAGE_TAG` retry on attachments, and synchronous `midIndex` writes to prevent echo-split duplicate bubbles; unified multi-photo gallery selection onto the bundled `sendMultiPhotoMessageDetailed()` pipeline.
* **Camera Modal Overhaul (`LiveCameraCaptureDialog`):** Fixed half-cut-off shutter button on Android 15 edge-to-edge (`decorFitsSystemWindows = false` + safe bottom insets), prevented portrait/landscape glitching via Activity portrait lock + hysteresis/debounced `OrientationEventListener` + **Lock Orientation** toggle, added **`0.6x` / `1x`** ultrawide lens toggle, and bound `UseCaseGroup` with `previewView.viewPort` + `image.cropRect` so captures match the selected lens 1:1.
* **Video File Picker & Photo Editor Enhancements:** Added **Select Video File** alongside **Record Video** (with 25 MB validation and MIME/extension detection), added **Edit & Save** for Store Directory menu photos (`StoreMenuGridManagerDialog`), and added direct **Send to Customer** from Chat photo editing (`LokalexPhotoEditorDialog`).

## Version 3.0.35 (2026-12-04)

### Live Chat View Stuttering, Typing & Scrolling Performance Fix
* **Eliminated Always-Running 60–120 FPS Animations:** Gated `AnimatedRefreshIconButton`'s `rememberInfiniteTransition()` strictly behind `if (isSpinning)` (stopping 3 simultaneous refresh buttons in Live Chat from running infinite frame callbacks while idle) and switched both `AnimatedRefreshIconButton` and `TypingIndicatorBanner` to GPU `graphicsLayer` transforms with zero per-frame recompositions.
* **Instant Typing & Zero Full-Screen Keystroke Recompositions:** Isolated composer `inputTextState` into a dedicated `ChatComposerInputAndSend` leaf composable and switched the rider typing indicator to `snapshotFlow { inputTextState.value }.collectLatest` so typing no longer recomposes `ChatFeedScreen`, `ChatThreadListPane`, `ChatConversationPane`, or visible message bubbles.
* **Offloaded Send/React SQLite I/O & Optimized Message Scrolling:** Moved `ChatMessageLocalCache.saveMessage()` on Send and React off the Main thread onto `Dispatchers.IO`, scoped `roomMessagesFlow` collection strictly to the active room (ignoring background updates in other threads), replaced $O(M \times N)$ reply quote scans with an $O(1)$ lookup map, switched chat timestamps/dividers to zero-allocation `java.time.format.DateTimeFormatter`, gated bubble `DropdownMenu` behind `if (isContextMenuOpen)`, and memoized reaction pills, seen-by timestamps, quoted snippets, and video thumbnail models.

## Version 3.0.34 (2026-12-04)

### App Performance, Smooth Scrolling & Responsiveness Optimization
* **Eliminated Background Disk & Lock Storms:** Debounced `DataUsageTracker` `SharedPreferences` saves to every 30s off-lock on `Dispatchers.IO` (capped in-memory records at 2,000, skipped stack-trace walking in release builds unless Trace is active), moved startup cache hydration off the Main thread, dispatched Realtime WebSocket `onMessage` handling onto an ordered background dispatcher, throttled `ChatMessageLocalCache` expired-message purges to once per 10 minutes on reads, and skipped unchanged `roster_cache.json` / `logins_today_cache.json` disk rewrites while respecting healthy Realtime WebSocket connections during foreground polling.
* **Smoother Typing, Scrolling & Zero-Jank UI:** Replaced `MainScreen`'s unconditional 1-second full-app ticker with an event-driven cooldown wakeup, memoized `RotationsScreen` rider slices and adaptive countdown ticks, switched ROTW/Day-Off decorative borders to `drawWithCache`, memoized `ChatFeedScreen` / `ChatThreadListPane` thread resolution, category counts, and pre-compiled regexes, debounced Smart Cart draft saves (300ms on `Dispatchers.IO`, flushed on exit), memoized `CommissionScreen` period totals into a single pass, and moved gallery/profile/GCash QR photo decoding & compression off the Main thread.

## Version 3.0.33 (2026-12-03)

### Smart Cart Receipt Database Logging Fix (Save Image & Repeat Orders)
* **Log Receipts on Save Image:** Updated `CartReceiptScreen.onSaveImage` so saving a non-sample receipt PNG to `Pictures/Lokalex` also logs the receipt to Supabase (`ensureReceiptLogged(isSent = false)`) and notifies the rider whether it synced to the database or needs an online sync via **Done**.
* **Fixed Skipped & Overwritten Repeat/Edited Receipts:** Added `loggedSignature` and `loggedAtMs` to `CustomerCartDraft` with `buildReceiptLogSignature()`, `shouldSkipReceiptLog()`, and `resolveReceiptIdForSave()` in `CartReceiptModelsAndRenderer.kt`. Edited receipts within 15 minutes update the existing receipt row cleanly without duplicates, while repeat orders for the same customer > 15 minutes later allocate a brand-new `receiptId` instead of being silently skipped or overwriting the earlier order.

## Version 3.0.32 (2026-12-03)

### Per-Hub Isolated Rates Directory & Live Chat False-Failed Send Fix
* **Per-Hub Isolated Rates / Barangays Directory & Independent Hub Selection:** Added per-device local hub selection (`selectedLocalHub` in `SharedPreferences`) accessible to all users via **Main Hub** in both the Preferences menu (`LokalexMenuDialog`) and the **Directory → Rates** header (`DirectoryDialog`), while registering new hubs into shared `settings.startingHubs`. Routed `barangays` (Rates) reads, delta syncs, upserts (`POST /rest/v1/directory`), and deletes through `resolveBarangaysBucketId()` — keeping Camiling on the legacy `"barangays"` bucket and isolating every new hub under `"barangays_<slug>"` while keeping `customers` and `stores` shared.
* **Fixed Live Chat False "Sending Failed" Badges on Delivered Messages:** Switched `ChatRepository.dispatchToPageWorker()` text sends from the `8s` client to `workerSyncClient` (`30s` read timeout) to prevent false timeouts on slow Meta Graph API responses, updated `ChatMessage.mergeDuplicateMessages()` in `ChatMeta.kt` to automatically heal `failed` optimistic bubbles to `"sent"` whenever a confirmed Meta `is_echo` (`metaMid`) arrives even if `deliveryStatus` is null, added confirmed-echo recovery in `sendMessageDetailed()` before stamping `"failed"` in Supabase, and guarded `ChatFeedScreen.dispatchTextMessage()` so late HTTP errors never overwrite already-confirmed messages back to failed.

## Version 3.0.31 (2026-12-03)

### Chat Scroll Position Fix When Loading Past Messages
* **Preserved Scroll Position on Older-Message Pagination:** Removed the unconditional `LaunchedEffect(displayMessages.size)` scroll-to-bottom override in `ChatConversationPane.kt`, keyed near-bottom auto-scroll strictly on `displayMessages.lastOrNull()?.id` (ignoring `isLoadingOlder`), and cleared `isLoadingOlder` before `scrollToItem(newFirstIndex, prevScrollOffset)` in `ChatFeedScreen.kt` so scrolling up to load past messages stays anchored right where the user is reading instead of jumping back to the last message.

## Version 3.0.30 (2026-12-03)

### Catering Exit Confirmation Modal & Catch Notification Auto-Cancel
* **Catering Exit Confirmation Modal (`Available`, `Break`, `End Shift`):** Added `CateringExitConfirmDialog` and upgraded `EndShiftConfirmDialog` so whenever a rider currently catering taps **Available**, **Break**, or **End Shift**, a confirmation modal displays customers who already have a receipt (will be marked **Done** + sent the **auto-end message**) and prominently lists any customers without a receipt / unserved yet (will be marked **Cancelled** if the rider still proceeds), backed by `partitionActiveCateredCustomersForRider()` and `resolveActiveCateringForStatusExit()`.
* **Fixed Lingering Catch Customer Notifications & SOS Banner:** Switched `ChatAlertNotifier.postCatchCustomerAlert()` to a stable per-customer notification ID & tag (`catch_<id>`), added `cancelCatchCustomerAlert()` wired into `LokalexForegroundService` Realtime updates, `ChatRepository.refreshChatsDelta()`, `catchCustomerAtomically()`, and `cancelCatchRequest()`, and replaced sticky `||` merges in `ChatRepository`, `RosterAndShiftRepository`, and `ActiveCateringLocalCache` with authoritative winner state so caught/cancelled orders immediately clear both the Android notification and in-app Catch SOS banner.

## Version 3.0.29 (2026-12-02)

### Historical Commission Rate Preservation & Chat Reply Fix
* **Commission Settings No Longer Alter Old Records:** Added effective-timestamp settings history (`appendSettingsHistory()` / `resolveSettingsSnapshotForTimestamp()`) across Commission Settings, ROTW, and Part-Timer Fixed Rate saves, plus immutable per-receipt rate snapshots (`appliedRegularPercent`, `appliedOvertimePercent`, `appliedCommissionPercent`, `appliedRuleSource`) on `Receipt` and `saveReceiptToSupabaseDetailed()`. Wired per-receipt rate resolution (`resolveRateForReceipt()`) across `CommissionScreen`, `CommissionAccordionCards`, and `CommissionReportFormatter` so changing Commission Settings applies strictly to new orders saved after the change while preserving all prior records.
* **Unblocked Chat Replies Under FIFO + Automatic Max Booking:** Removed the `verifyCateringEligibilityLive()` booking-limit/queue block from `ChatFeedScreen.guardSendAction()` so riders are never blocked from replying to customers (while keeping banned customers, other riders' assigned customers, and Cater / Catch limits enforced), updated `isMyCateredChat()` to also recognize active customers on `effectiveCurrentRider.customerName`, and restricted `getRiderBookingCapacity()` roster counting to `matchedRoster.isCatering == true` so stale roster customer names never falsely flag Available riders as `1/1 FULL`.

## Version 3.0.28 (2026-12-02)

### Chat Search, Startup Directory Delta Sync & Max Orders Fixes
* **Missing Chat Cards & Cross-Folder / Remote Search Fix:** Updated `ChatRepository.updateChatMetaFields()` to always patch `updated_at` alongside `data` (and backfilled 7 drifted non-done `customer_chat_meta` rows including Scheduled orders), raised initial `refreshChats(limit = 150)`, and updated `ChatFeedScreen` (`computeFilteredChatFeed` + `ChatFeedRemoteSearchEffect`) so searching scans across all folders (Inbox, Catering, Scheduled, Done, Applicant, Banned) and triggers debounced remote Supabase search (`searchChatsRemote`).
* **Startup-Only Deletion-Aware Delta Directory Auto-Sync:** Added `DirectoryAndRatesRepository.syncDirectoryOnAppStartup()` (guarded by `AtomicBoolean` to fire strictly once per cold app startup) to delta-sync `customers`, `barangays` (rates), and `stores` metadata with category-slice replacement so additions, edits, and deletions propagate with zero bytes for unchanged categories and **zero** store menu image downloads.
* **Max Orders (`Active Bookings Limit`) Audit & Fixes:** Subscribed `LokalexForegroundService` to `settings` row `id=eq.bookingLimits` for instant Realtime updates across devices, fixed `getRiderBookingCapacity()` active count under-counting when other riders are in `_activeCateredList`, fixed `computeDynamicMaxActiveForRider()` so all-`₱0` shift starts use the fixed limit and tied riders share the same tier via competition ranking, enforced Max Orders for Team Leaders (`TL`) across `verifyCateringEligibilityLive()`, `catchCustomerAtomically()`, Status Dock, and Catch flows, added `settingsMap` & `activeCateredList` to `ChatFeedScreen` eligibility keys, and clamped `AdminBookingLimitsDialog` input to `1..20`.

## Version 3.0.27 (2026-12-01)

### Video Sending & Bundled Store Menu Improvements
* **Fixed Video Sending End-to-End:** Updated `cloudflare-worker.js` (`dry-firefly-ee76.lokaledeliver.workers.dev`) `/api/send-reply` to handle `video`, `audio`, and `file` attachments (both hosted HTTPS URLs with automatic multipart `filedata` relay fallback and inline base64 uploads), enforced Messenger's 25 MB limit in `MediaUploadRepository.sendMediaAttachmentDetailed()`, stopped storing multi-MB inline `data:` URIs inside Postgres `customer_chats`, and updated `ChatFeedScreen` video capture to SD quality (`EXTRA_VIDEO_QUALITY = 0`, `20 MB` cap, `60s` limit).
* **Bundled Store Menu Photos:** Switched `ChatRepository.enqueueStoreMenuBackgroundSend()` from per-page sending to `sendMultiPhotoMessageDetailed()` so menu pictures appear as a single grouped album bubble in-app and dispatch in one `imageUrls` Worker batch request with multi-MID echo deduplication.

## Version 3.0.26 (2026-12-01)

### Live Receipt Sync & Overtime Shift Filtering Fixes
* **Live Receipt & Commission Synchronization Across Devices:** Subscribed `LokalexForegroundService` to `receipts` Realtime `postgres_changes` (`applyRealtimeReceiptRecord()`), added `refreshReceipts()` on `RotationsScreen` (entry, `ON_RESUME`, and manual Refresh), `MainScreen` (`ON_RESUME` and 15s Rotations safety-net poll), `CateredCustomersScreen` (including today's date), and `forceUncached = true` in `CommissionScreen` so live rider gross pills, Lowest Gross lineup rank, Catered counts, and Commission totals stay in sync immediately.
* **Strict Manila-Day `dutySessions` & `breakIntervals` Filtering:** Added `filterShiftIntervalsForManilaDate()` in `RiderLoginDaySummary.computeNetDutyMinutesUpTo()`, `parseLoginDaySummary()`, `recordRiderTimeIn()`, `recordRiderClockOut()`, and `recordBreakIntervalTransition()` so stale prior-day intervals (e.g., from mixed APK versions) never carry over and falsely flag new-day orders as Overtime.
* **Live `2026-12-01` Audit & Repair:** Audited all `7` active `2026-12-01` rider logins (`0` other riders affected), replaced Mark Sanqui's (`5752315`) stale `2026-11-29` `dutySessions` with his `11:57 AM` `2026-12-01` session, and set `isOvertime = false` on `rcpt_1796114320794_6141`.

## Version 3.0.25 (2026-12-01)

### Rider Account Type & Role Persistence Fixes
* **Fixed `TL -> Rider` Reverts Across Restarts & Roster Polls:** Stopped `refreshRoster()` from overwriting `userType = "rider"` back to stale `cachedRiderProfiles` (`tl`) via timestamp-aware `resolveEffectiveUserType()`, cleared stale `tlPermissions` for non-privileged roles, and taught `applyRealtimeRosterUpdate()` to apply incoming `userType`, `riderName`, and cleared TL powers in real time.
* **Atomic Cross-Table Role Sync (`riders`, `roster`, `settings.userTypes`):** Unified `updateRiderRole()` and `updateRiderAccount()` onto `persistRiderRoleOrAccountUpdate()`, updating `userType`, `isTL`, `tlAdminPower`, `tlPermissions`, timestamps (`updatedAt` / `lastUpdated`), `settings?id=eq.userTypes`, local disk/memory caches (`updateLocalRiderAccountType()`), and forced `refreshRoster(forceFullConfig = true, bypassWsCache = true)`, plus surfaced real save-error toasts in `AdminManageRidersDialog`.
* **Live Supabase Cleanup:** Updated **Mark Sanqui (`5752315`)** and **Hero Dinong (`1652288`)** to `userType = "rider"`, `isTL = false`, `tlAdminPower = false`, `tlPermissions = {}` across `riders`, `roster`, and `settings?id=eq.userTypes`.

## Version 3.0.24 (2026-11-30)

### ROTW Live Sync & Manual Override Fixes
* **Live ROTW Settings & Realtime Sync:** Added Supabase Realtime subscription (`settings` / `id=eq.commission`) in `LokalexForegroundService`, lightweight `refreshCoreSettings()` delta sync on `RotationsScreen` (entry, `ON_RESUME`, and manual Refresh), `CommissionScreen`, and `MainScreen` resume, immediate disk cache persistence in `saveSupabaseSetting()`, and `todayDate`-keyed day-of-week resolution so Rider of the Week badges never stay stuck on prior winners across devices or restarts.
* **Manual Override Lifecycle & Dialog Protection:** Normalized `RotwConfig` (`normalized()`) to clear stale `manualWinnerRiderId`/`manualWinnerRiderName` whenever Manual Override is off, added `clearManualOverride` to `evaluateAndSaveRotwWinner()`, updated `AdminCommissionSettingsDialog` to fetch live settings on open without resetting draft edits, auto-clear and recompute the automatic winner on uncheck, and save manual winner selections immediately.
* **Live `settings?id=eq.commission` Cleanup:** Cleared stale `isManualOverride` and normalized legacy `"r_allan"` eligibility ID to `"127845"` so Mark Sanqui (`5752315`) stands cleanly as the automatic `2026-W49` winner.

## Version 3.0.23 (2026-11-30)

### Commission UI & Date Picker Fixes
* **Fixed Commission Rules Card Spacing:** Replaced the cramped single-line `Row` in `COMMISSION RULES & PENALTIES` with a wrapping `FlowRow` of compact rule chips so recurring/promo/override indicators no longer squeeze vertically into ~400dp of blank space, and trimmed the clipped header badge.
* **Native Calendar Date Pickers:** Replaced typed `MM/DD/YYYY` text dialogs across Commission **Select Date**, **Manual Commission Record**, and **Date Penalty** dialogs with one-tap Android calendar `DatePickerDialog` selectors (`Today` shortcut included).

## Version 3.0.22 (2026-11-30)

### Commission & Shift Duty Fixes
* **Strict 8-Hour Net Duty Overtime Rule (`startTime`):** Replaced the hardcoded `5:00 PM` cutoff in Commission calculation, Accordion cards, and Reports with strict `shiftDutyThreshold * 60` (`480` min) cumulative net duty (`Available + Catering`, excluding `Break` and `End`/offline intervals) verified at each order's `startTime` (`startedAtMs`), while respecting explicit Admin edits (`isManualOvertimeOverride`).
* **Split-Shift & Break Interval Preservation:** Fixed `recordRiderTimeIn()`, `recordRiderClockOut()`, and `updateLoginFields()` so same-day re-logins and clock-outs preserve `firstLoginTime`, `firstLoginTimestamp`, and accumulated `workedMinutes`, track exact `dutySessions` & `breakIntervals`, archive daily records to `shiftHistory`, and keep `evaluateEarlyShift()` accurate on split shifts.
* **Live `2026-11-29` Audit Repair:** Restored Bernard Sabado's wiped morning shift (`472m` net, `0%` penalty) and true morning login timestamps for all `2026-11-29` riders, and updated all `52` `2026-11-29` orders to match strict 8-hour `startTime` overtime eligibility.

## Version 3.0.21 (2026-11-29)

### ROTW & Performance Alignment Fixes
* **ROTW Sunday Rollover Alignment:** Updated `computePreviousWeekMonToSatWindow()` and `computeCurrentWeekKey()` so once Saturday closes (starting Sunday), Rider of the Week evaluates the just-completed Monday–Saturday window and matches Monday's effective week cycle and Performance Tracker rankings.
* **ROTW Recalculate Respects Live Settings:** Updated `AdminCommissionSettingsDialog` and `evaluateAndSaveRotwWinner()` so **Recalculate** evaluates using the current UI eligibility (`All Couriers` / `By Role` / `Individual`) and `Manual Override Winner` state instead of re-saving stale database settings, auto-clears stale manual overrides on automatic week rollovers, and auto-evaluates on rollover when Admins open Commission Settings.
* **Paginated Performance Queries:** Paginated `receipts`, `catered_history`, and `logins` queries in `fetchPerformancePeriodDataset()` and `fetchLoginDaysForRange()` so periods with over 500 records never truncate.

## Version 3.0.20 (2026-11-28)

### New Features & Fixes
* **Part Timer Account Type (`Manage (Riders)`):** Added the `Part Timer` role (`part_timer`) with normal rider queue, login, chat, and receipt access while excluding Part Timers from Performance Tracker monitoring and Rider of the Week evaluation.
* **Part-Timer Fixed Commission Settings (Admin):** Added **Part-Timer** under Admin Settings to configure a fixed commission base (%) applied uniformly to regular and overtime orders, excluding Part Timers from Promo Dates, Recurring Day, Individual Overrides, ROTW discounts, and Overtime Relief.
* **Admin Day-Off Change & Unset Fix:** Fixed clearing or changing a rider's day-off (`setRiderDayOff`) so stale and duplicate name-keyed `rider_dayoffs` rows are removed and Realtime updates honor `dayOff: null` clears; added an admin rider selector & `Clear Day-Off` action in `Day Off` view and clickable day-off badges on logged-in rider rows.

## Version 3.0.19 (2026-11-26)

### Break System & Custom Presets Fixes
* **Daily Break Reset Reliability:** Fixed clock-in (`End -> Available`) overwriting `recordRiderTimeIn`'s `0` break reset back to prior-day `totalBreakMinutes`, added `breakDate` validation in `parseSingleRosterRow` / `refreshRoster()` / `updateRiderStatusWithResult` so carried-over break minutes (such as stale `2026-11-24` totals) reset cleanly on new days, and allowed `applyRealtimeRosterUpdate` to apply `totalBreakMinutes = 0` resets.
* **Custom Break Presets Sync & Saving:** Fixed settings delta sync skipping `breakPeriods` rows missing `updatedAt` (`data->>updatedAt.is.null`), eliminated duplicate preset ID collisions for equal durations (e.g., 20m Morning/Afternoon breaks), auto-committed typed inputs when tapping `Save Break Settings` in `AdminBreakSettingsDialog`, and added error feedback if Supabase saves fail.
* **Live Supabase Repair:** Cleared Mark Sanqui's stale `2026-11-24` `totalBreakMinutes` (`67m`) carryover and recalculated today's `workedMinutes` (`585 -> 652`), and added `updatedAt` + dual `minutes`/`duration` keys to live `breakPeriods` so all riders sync `Morning Break (20m)`, `Afternoon Break (20m)`, and `Lunch Break (60m)` automatically.

## Version 3.0.18 (2026-11-26)

### Store Menu Fixes
* **Canonical Store Key Consolidation:** Fixed `resolveCanonicalStoreKey` and store menu saves so `dir_stores_` / `smg__` / `store_` prefixes are stripped properly instead of creating duplicate `dirstores*` store entries every time menus are removed or re-added.
* **No More Phantom Menus (`View Menu (N)` with Blank/Unsent Images):** Fixed `mergeDirectoryRecords` and `saveDirectoryRecordAndReturn` so empty duplicate records and store edits no longer overwrite valid HTTPS menu URLs while `storeMenuMeta` still shows a menu count.
* **Rejected Leaked `file://` Device Paths & Fixed Send Errors:** Filtered out stale device-local `file://` URIs (like old local cache paths saved to Supabase), stopped `sendPhotoMessageWithOutcome` from silently sending missing local files, surfaced toast alerts when a menu send fails, and auto-forced a directory refresh whenever phantom menu counts are detected.
* **Image Viewer & Grid Resilience:** Verified cached disk files by image header before reading, added visible error cards and a **Retry** button in `FullscreenPhotoViewerDialog` and the menu grid, and made `Manage Store Menus` rows directly clickable.
* **Supabase Store Cleanup:** Consolidated existing duplicate `dirstores*` and underscore store entries onto their canonical keys with valid HTTPS Storage URLs.

## Version 3.0.17 (2026-11-26)

### Fixes
* **Create Name for Sample Customer:** Fixed the Cart & Receipt Wizard bug where tapping **Name Customer** on a Sample Receipt saved the draft under a manual customer key that was immediately dropped by the active customer target list (causing the screen to snap back to blank `Sample Receipt Mode`). Manually named sample customers now appear immediately in the Cart customer tabs and dropdown, keep all items/fees intact, and save receipts cleanly.

## Version 3.0.16 (2026-11-26)

### Break System Fixes
* **Fixed Break Status Not Persisting (Admin & Riders):** Added the missing `status = "Break"` field when updating Supabase `roster` on break start so Admin, Inspector, TL, and Rider accounts actually stay on Break across live sync polls instead of snapping back to `Available`.
* **Break Transition & Catering Guards:** Added clear safety checks requiring riders/admins to clock in to `Available` first (cannot jump straight from `End` to `Break`) and finish active catering deliveries before taking a break.
* **Daily Break Allowance Rollover Reset:** Cleared stale prior-day `totalBreakMinutes` and break timestamps on daily rollover and first clock-in of a new day while still preserving same-day accumulated break minutes.
* **Custom Break Periods Compatibility:** Updated `breakPeriods` parsing and saving to support both `"duration"` and `"minutes"` fields so configured break presets (such as `Morning Break` and `Afternoon Break`) appear properly alongside `Unlimited Break` for Admins/Inspectors.

## Version 3.0.15 (2026-11-26)

### Fixes & Improvements
* **Manage (Riders) Card & Action Overlap Fix:** Fixed rider account cards in `Rider Accounts & Permissions` so long names and credit/exempt badges never push the **Password**, **Edit**, or **Delete** buttons off the right edge or wrap counts onto two lines.
* **Responsive Role, Powers & Access Pills:** Switched rider card role dropdowns and `Powers` / `Access` buttons to a responsive wrapping row so Team Leader buttons never collide or squash vertically at any screen resolution or UI Settings scale.
* **Full-Width Admin Settings Modals:** Enabled responsive full-width sizing across Admin Settings dialogs (`Manage (Riders)` sub-dialogs, `Time-In Schedule`, `Early Out`, `Day Off`, `Day-Off Rules`, `Bookings Limit`, `Credits`, `Ban List`, `Send to Many`, `FB APIs`, `Find Riders`, `Auto End`, `Auto-Msg`, `Main Hub`, `Store Hub`, `Breaks`, `Chimes`, `Commission`, `Performance`, and `Lokalex Menu`) so `UI Settings` scales every admin panel cleanly without clipping.

## Version 3.0.14 (2026-11-26)

### New Features & Patches
* **Directory Store Menu Camera (Single & Multi-Shot):** Added **Camera — Single Shot** and **Camera — Multi-Shot (Bulk)** alongside Gallery when adding menu photos in Directory → View Menu (`+ Add Photos`), built directly on the existing CameraX module.
* **Menu Edge Detection & Full-Camera Fallback:** Live CameraX viewfinder highlights detected menu edges and crops/dewarps strictly to the menu, with automatic fallback (or manual toggle) to capture the full camera frame whenever edges are unclear.
* **Background Menu Upload & Foreground Progress Banner:** Menu photo compression and uploads run cleanly in the background so you can close Directory and keep using Chats or Rotations while tracking live progress (`X / Y`) in a non-blocking foreground banner.
* **UI Settings (Resolution & DPI Auto-Fit + Slider):** Replaced `View / Font size` with `UI Settings`; checks device resolution and DPI at startup to auto-calibrate layout scale, fixes 1:1 proportional text scaling so text no longer overflows buttons, hardens responsive chrome layouts, and adds a continuous **Smallest → Biggest** slider tailored to your phone's safe limits.

### Sync & Reliability Fixes
* **Worker Sync Timeouts & Cancellation Errors:** Increased `/api/sync-messages` read timeout to `30s`, ran chat metadata writes off UI composition scopes with a transient `SocketTimeoutException` retry, stopped duplicate `SupabaseException` + `ChatMetaUpdate` error logging, and eliminated spurious `"The coroutine scope left the composition"` errors on tab/room switches.
* **Backend Batch Upsert & Sync Speed Patch:** Updated `cloudflare-worker.js` to deduplicate batch upserts (fixing Postgres `21000` duplicate conflict key errors on `midIndex`) and parallelize/batch `/api/sync-messages` syncs.

## Version 3.0.13 (2026-11-25)

### Fixes & New Features
* **End-Shift Preserved on Inbox Done:** Fixed the bug where marking an Inbox message as Done while on `End` shift switched your status back to `Available` or logged you in again.
* **Banned Folder in Live Chat:** Added a dedicated `Banned` folder tab where banned customers stay locked until their ban is lifted or removed.
* **Ban Customer Menu & Confirmation Modal:** Replaced `• Close Thread` in Chat Menu Options with `• Ban Customer` (and `• Lift Ban (Unban)` for banned chats), including duration options (`Days`, `Weeks`, `Months`, `Permanent`), an optional ban reason field, and a confirmation dialog before banning.
* **Admin & TL Ban Permission:** Only Admins—and Team Leaders explicitly granted the `Ban / Unban Customers` permission—can ban or unban customers.

## Version 3.0.12 (2026-11-25)

### Fixes & Improvements
* **Stopped Done ↔ Inbox Switching:** Fixed the bug where a chat with a new customer reply kept jumping back and forth between `Done` and `Inbox`.
* **Steady Chat Card Previews:** Fixed chat previews changing back to older messages during live updates and tab refreshes.
* **Single Entry Per Customer:** Merged duplicate chat records for the same customer before sorting into folder tabs and consolidated legacy duplicate rows in the database.
* **Auto-Reopen Missed Customer Replies:** New customer messages caught by background sync or realtime updates on a previously `Done` chat now reopen straight to `Inbox` automatically.

## Version 3.0.11 (2026-11-25)

### Fixes
* **Inbox Done No Longer Changes Status:** Moving a chat in the Inbox folder to Done no longer sets the user to `Available` or triggers a lineup cooldown.
* **Available Lineup Position Preserved:** Users who are already in the `Available` lineup are no longer re-queued to the back of the line or given a new cooldown if an `Available` update is triggered again.

## Version 3.0.10 (2026-11-25)

### 1. Commission & Fee Calculation Fix
* **Handling, Market & Multi-stop Fees Included:** Receipts, rider commissions, and daily gross totals now properly include Handling Fee, Market Fee, Multi-stop Fee, and Discounts.
* **Editing Unlocked Carts:** If you unlock a cart and update fees, re-saving now updates the saved receipt and commission accurately.

### 2. Catering & Chat Folder Fix
* **Stopped Catering Status Switching Back and Forth:** Fixed the bug where a rider who tapped Cater on their own still appeared as Available, the customer chat moved to Done, and the status kept switching between Catering and Available.
* **Cleaner Queue Check & Auto-Restore:** Self-catering no longer blocks itself in the queue check, and if an update fails to save, the chat automatically goes back to Inbox so nothing gets stuck.
* **Better Customer Name & Folder Sync:** Customer names stay visible during fast lineup updates, and opening chats stays in the correct folder tab.

## Version 3.0.5 (2026-11-23)

### 1. Authoritative Commission & Receipts Sync (Zero Local Fallbacks)
* **Removed Stale Disk Caches (`LokalexRepository.kt` & `ReceiptAndCommissionRepository.kt`):**
  * Eliminated startup hydration and disk persistence of `catered_today.json` and `receipts_today.json`.
  * Removed in-memory pre-seeding during `refreshReceipts(effectiveDate)`, ensuring that query results are 100% authoritative from Supabase.
  * When an admin voids, cancels, or deletes an order or commission, the item disappears immediately across all devices on the very next sync, eliminating ghost commissions and cache revivals.

### 2. Fast Adaptive Lineup Polling (3s on Rotations / 10s on Other Tabs)
* **Screen-Aware Sequential ETag Poller (`MainScreen.kt`):**
  * Implemented an active foreground polling loop in `MainScreen`:
    * Polls every **3 seconds** when viewing the Rotations / Queue screen.
    * Polls every **10 seconds** when viewing other tabs (Chats, Cart, Logins, Commission).
  * Uses conditional HTTP `304 Not Modified` (ETag caching), consuming **0 payload body bytes** when the lineup hasn't changed.
  * Automatically pauses the moment the screen turns off or the app is minimized, guaranteeing **zero battery drain** while couriers have phones in their pockets.

### 3. Sub-Second Realtime Peer Status Broadcast (<50ms)
* **Direct Realtime Broadcast Channel (`LokalexForegroundService.kt` & `RosterAndShiftRepository.kt`):**
  * When a courier taps *Available*, *Break*, *Cater*, or *End Shift*, the app immediately emits a `roster_change` broadcast frame over the active WebSocket.
  * Peer devices receive the broadcast and flip the courier's status in $< 50\text{ms}$ without waiting for Postgres WAL database replication lag.

### 4. Cellular Tower Reconnection & Network Recovery (`LokalexForegroundService.kt`)
* **Instant Handshake on Tower Transition:**
  * Enhanced `ConnectivityManager.NetworkCallback.onAvailable()` to probe the WebSocket and trigger an instant 0-delay lineup sync whenever cellular signal is restored or transitions between towers.

## Version 3.0.4 (2026-11-23)

### 1. Startup NPE Crash Resolution (ChatConversationPane & ChatFeedScreen)
* **Root Cause & Telemetry:**
  * Diagnosed remote Supabase error log (`err_1795401627439_304`) triggering `NullPointerException: Attempt to invoke virtual method 'String ChatMessage.getSender()' on a null object reference` inside `ChatConversationPane.kt` and `ChatFeedScreen.kt` during startup for account `4547425` and other restored chat sessions.
* **Defensive Chat Model & Deduplication (`ChatMeta.kt`):**
  * Added `safeSender: String` property to `ChatMessage` defaulting safely to empty string if `sender` is null or blank.
  * Hardened `ChatMessage.deduplicateMessages` to accept `List<ChatMessage?>` and filter out both null entries and blank IDs before sort/dedupe passes.
* **Hardened Chat Conversation & Feed Viewports (`ChatConversationPane.kt` & `ChatFeedScreen.kt`):**
  * Filtered `messages.filterNotNull().filter { it.id.isNotBlank() }` on `displayMessages`.
  * Guarded `replyTargetMessage` with safe local reference and `currentReplyTarget.sender.orEmpty().ifBlank { ... }`.
  * Guarded `quotedIndex` candidate and quoted sender labels with null checks.
  * Replaced all raw `.sender` calls in message bubbles and feed previews with `.sender.orEmpty()`.
* **Hardened Local SQLite Message Cache (`ChatMessageLocalCache.kt`):**
  * Guarded cursor row extraction to enforce `parsed.id.isNotBlank()` and `parsed.sender.orEmpty()`.
  * Filtered out null or corrupt entries before returning query results.

### 2. Multi-Version Release Update & Downgrade Manager
* **Interactive Release History Selector (`AppUpdateDialog.kt`):**
  * Added direct version list display in `AppUpdateDialog.kt` rendering all published releases (`app-release-v3.0.0.apk` through `app-release-v3.0.4.apk`).
  * Shows dynamic action buttons for each version:
    * `✅ Current` for the currently installed build.
    * `⬆️ Update` for newer releases.
    * `⬇️ Downgrade` for previous versions.
  * Added confirmation warning dialog for downgrades explaining Android package signature constraints and data backup requirements before triggering direct APK download.
* **Version-Named APK Distribution:**
  * Automated versioned APK deployment (`app-release-v3.0.4.apk`) alongside standard `app-release.apk` in the update repository to support seamless downgrading and version pinning.

## Version 3.0.3 (2026-11-23)

### 1. Startup & Login Crash Hotfix
* **Layout Constraint Fix (`ChatThreadListPane.kt`):**
  * Added `Modifier.height(IntrinsicSize.Min)` to the thread card item `Row`.
  * Prevents Jetpack Compose `IllegalStateException: Vertically scrollable component was measured with an infinity maximum height constraints` caused by unconstrained `fillMaxHeight()` inside a `LazyColumn`.
* **Safe Touch Interaction Dispatch (`MainActivity.kt` & `LokalexForegroundService.kt`):**
  * Offloaded `LokalexForegroundService.notifyUserInteraction()` and ETag roster sync from the Android main UI thread to `Dispatchers.IO` via `lifecycleScope.launch`.
  * Removed direct `startForegroundService` invocation from touch events when `activeInstance == null`, preventing `ForegroundServiceStartNotAllowedException` on Android 12 through 15.
* **Deterministic Lineup Queue Comparator (`RosterAndShiftRepository.kt`):**
  * Hardened `sortAvailableRiders` comparator with deterministic tie-breaking (`thenComparing { a, b -> a.id.compareTo(b.id) }`).
  * Wrapped sorting execution in a safe try-catch returning operational riders fallback, preventing TimSort general contract violations.
* **Global Error & Crash Reporting (`LokalexApp.kt`):**
  * Initialized `AppErrorTracker` globally in `LokalexApp.onCreate()` and connected uncaught exception handler directly to remote error reporting in Supabase.

## Version 3.0.2 (2026-11-23)

### 1. Inbox Long-Press Multi-Select & Batch Actions
* **Multi-Select Card Selection (`ChatThreadListPane.kt`):**
  * Added long-press gesture trigger on customer chat cards (`.combinedClickable(onClick, onLongClick)`) that activates multi-select mode without accidental clicks.
  * Displays a sticky top action bar showing the selected order count (e.g., `3 sel`), `Select All`, `Deselect`, `✓ Mark Done`, and `🚫 Void / Cancel`.
  * Renders clear visual checkbox indicator icons on selected and unselected cards while in multi-select mode.
* **Batch Customer Completion & Cancellation (`ChatFeedScreen.kt`):**
  * Hooked up batch actions with safety confirmation dialogs (`LokalexConfirmSafetyDialog`) preventing accidental mass modifications.
  * Batch Mark Done calls `executeMarkCustomerDone` for all selected threads with receipt validation bypass and full audit logging.
  * Batch Cancel calls `cancelChatCatering` for all selected threads, releasing assigned riders back to the active queue.

### 2. Zero-Data Fast Reconnection
* **Instant Interaction Reconnection (`MainActivity.kt`):**
  * Added throttled `onUserInteraction()` trigger that immediately checks for connection health and triggers lightweight HTTP 304 ETag verification when the user taps or touches the screen.
  * Consumes 0 network payload bytes when data has not changed, while restoring active connectivity within milliseconds of screen wake.
* **Zombie Socket Auto-Healing (`LokalexForegroundService.kt`):**
  * Lowered probe heartbeat timeout from 10s down to 2.5s on screen wake and user interaction.
  * Immediately resets dead/stale WebSocket connections idle for $> 35$ seconds and bypasses the 5-second reconnect cooldown for interactive wakeups.

### 3. Parallelized Roster & Shift Queries
* **Concurrent Async Requests (`RosterAndShiftRepository.kt`):**
  * Parallelized `roster` and `logins` HTTP queries using Kotlin Coroutines `coroutineScope` and `async(Dispatchers.IO)`.
  * Cuts shift and lineup fetch latency by 50% on routine updates and startup.

### 4. Hardened Roster Lineup Fallbacks
* **Date-Scoped Available Timestamps (`Rider.kt`, `RosterAndShiftRepository.kt`, `RotationsScreen.kt`):**
  * Scoped `effectiveAvailableTimestamp` and `resolveRiderAvailableSinceMs` strictly to today's midnight epoch (`todayMidnightMs`).
  * Suppresses stale timestamps from prior days, preventing inactive riders from improperly ranking #1 in FIFO/Lowest Gross queue calculations.
  * Added `loginTimestamp` to the effective availability fallback chain when on-duty.
  * Enhanced `clearDailyCachesForRollover` and unlogged rider cleanup to clear `availableTimestamp`, `queueTime`, and `cooldownUntil`.

## Version 3.0.1 (2026-11-23)

### 1. Admin Void / Cancel Login Feature
* **Dedicated Void Login Action (`RiderLoginsScreen.kt` & `StatusActionDialogs.kt`):**
  * Added `🚫 Void / Cancel Login` option to both `RiderStatusSelectDialog` and `EditTimeInDialog` with a dedicated `VoidLoginConfirmDialog` warning modal.
  * Ensures that accidental or mistaken rider logins (e.g., rider was never actually on duty) can be safely and completely cancelled by administrators without leaving orphan shift counts.
* **Complete Database & Cache Eviction (`RosterAndShiftRepository.kt` & `LokalexRepository.kt`):**
  * Sends an authoritative HTTP `DELETE` to Supabase `/rest/v1/logins` matching `rider_id`, `rider_name`, and Manila calendar date `login_date`.
  * Evicts the rider from in-memory `cachedLoginsToday`, immediately updating the login shift counters (e.g. from 1/8 back to 0/8).
  * Automatically clears active catered customer orders for the voided rider via `clearActiveCateredForRider`.
  * Authoritatively resets the rider's row in Supabase `/rest/v1/roster` to `status: "End"`, `timeIn: null`, `timeOut: null`, `loginDate: null`, `loginTimestamp: null`, `isOffline: true`, and `isLoggedIn: false`, cleanly removing them from active lineup rotations.

### 2. Device Identity Scoping & Ghost Status Protection
* **Elimination of Fallback Mutation (`MainScreen.kt`):**
  * Removed dangerous fallback `?: eligibleRiders.firstOrNull()` in `effectiveRider` calculation and status dock `targetRider`.
  * Guarantees that when an administrator, merchant, or non-courier user opens the app or interacts with status buttons, their device will never mistakenly proxy or toggle the shift state of the first courier in the roster (Allan Aquino).

## Version 3.0.0 (2026-11-23)

### 1. Rider of the Week (ROTW) & Flexible Commission Discount
* **Previous Week (Mon–Sat) Automated Evaluation (`ReceiptAndCommissionRepository.kt`):**
  * Automatically evaluates the top performing rider over the previous calendar week from Monday to Saturday using the 4-metric Performance Module (35% Income, 35% Orders, 15% Time, 15% Attendance).
  * Employs deterministic ISO week keying (`computeCurrentWeekKey`), ensuring evaluations run seamlessly without duplicate database queries. Results are cached inside the Supabase `commission` setting with zero extra bandwidth drain.
* **Flexible Commission Discount Deduction (`ReceiptAndCommissionRepository.kt`):**
  * Automatically deducts the configured discount percentage (e.g., -2%) from the winner's regular commission on admin-selected days (default Monday–Friday, or custom day toggles).
  * Flows down dynamically to all commission tabs, earnings totals, clipboard summaries, and text exports with source rule tag `"Rider of the Week (🏆 -X%)"`. On non-affected days, commission reverts cleanly to regular rates.
* **Comprehensive Admin ROTW Settings (`AdminSettingsDialogs.kt`):**
  * Added dedicated **Rider of the Week (ROTW)** section in `AdminCommissionSettingsDialog` with master on/off switch, discount percentage input, quick day presets (`Mon–Fri`, `All 7 Days`), 7-day individual toggle pills, winner card with score breakdown, recalculate trigger, and manual winner override dropdown.
  * Added granular eligibility controls: `All Active Riders`, `By Role` (Couriers only, Team Leaders, Admins), or `Custom Riders` with a searchable multi-select modal dialog (`showRotwEligibleRiderModal`).
* **Gold Award Card UI & Shimmering Sparkles (`DayOffHighlightModifiers.kt` & `RotationsScreen.kt`):**
  * Designed custom `Modifier.riderOfTheWeekGoldBorder` rendering a radiant metallic gold gradient border (`#FFE259` to `#FFA751`), outer warm halo glow, and sparkling 4-point gold stars.
  * Crowned winner card with metallic golden backgrounds, `#🏆` queue tag, `🏆` icon beside their name, and `🏆 RIDER OF THE WEEK • -X% COMMISSION` badge across Available, Catering, and On Break rotation cards.

### 2. Performance Tracker Monitored Riders Filter
* **Sticky Filter Bar (`AdminSettingsDialogs.kt`):**
  * Added a dedicated **👥 Monitored Riders** filter bar directly inside `AdminPerformanceTrackerDialog` allowing admins to monitor `All`, `🛵 Couriers Only`, `⭐ Team Leaders`, or `⚙️ Individual Selection` (searchable multi-select modal).
  * Dynamically recalculates rankings, percentiles, average ratings, and totals strictly across the selected group.

### 3. Team Leader (TL) Commission Inclusion & Role Tagging
* **Courier Classification for Commission (`CommissionScreen.kt`):**
  * Corrected commission classification so Team Leaders (such as Hero Dinong and Mark) are recognized as active couriers who earn regular commission and pay company fees, not 0% commission-exempt admins.
  * Removed `tlHasAdminPowers` inclusion in `adminNames` and enforced `matchingRider.isTL -> false` in `isRiderAdmin`.
  * Restored Team Leaders to the Select Rider modal (`ADMIN VIEW: SELECT RIDER`), the dropdown trigger card, the `uniqueRiderNames` list, the `RIDER SUMMARY` accordion cards, and the All Riders text report.
* **Team Leader Role Tagging (`CommissionScreen.kt` & `AdminSettingsDialogs.kt`):**
  * Replaced misleading `0% Admin Gross` with their true calculated commission rate (e.g. `15% • Regular Commission`) and added a prominent **`⭐ Team Leader`** (or `⭐ TL`) badge next to their name across the Commission Accordion card, the Select Rider modal, the Individual Overrides list, and the ROTW candidate dialogs.
  * Fixed top bar role label: Evaluates `isTL` first so Team Leaders viewing the screen see `TL` instead of `ADMIN`.

### 4. Full-Duplex Facebook Messenger Real-Time Parity
* **Automatic Page Echo Ingestion (`cloudflare-worker.js` v3.3.0 & Meta Graph API):**
  * Subscribed the Facebook App to `message_echoes` so all outbound messages typed by page admins or riders from Meta Business Suite / Facebook Messenger apps are instantly delivered via webhook to the Cloudflare Worker and Supabase in real-time.
  * Reconciled message deduplication so outbound messages sent from the Lokalex native app are recognized and not duplicated upon receiving the Meta webhook echo.
  * Fixed the Cloudflare Worker `/api/sync-messages` endpoint to query native Facebook Page conversations (`user_id=${cleanPsid}`) instead of Instagram endpoints, preventing OAuth 2534013 errors.
* **Smart On-Room-Open Delta Catch-Up (`ChatFeedScreen.kt`):**
  * Whenever a rider opens any customer conversation, a silent background delta check is triggered with a 30-second per-thread cooldown, guaranteeing the latest tail messages are fetched immediately without repetitive network requests.
* **Silent Gap / Desync Auto-Healing (`ChatFeedScreen.kt`):**
  * Detects when the thread list preview (`ChatMeta.lastMessage`) has a newer message than the displayed conversation bubbles, automatically pulling the missing messages from Facebook Graph API via the Cloudflare Worker in the background with zero manual button presses required.

### 5. Accurate Date & Time Display
* **Past Messages Calendar Date Stamping (`ChatConversationPane.kt`):**
  * Messages sent on past days (yesterday or older) now clearly display their exact calendar date alongside the time (e.g. `Nov 21 • 4:40 PM` or `Nov 21, 2025 • 4:40 PM`), eliminating all guesswork when reviewing previous orders.
  * Messages sent on the current day (today) remain completely clean and uncluttered, showing time only (`4:48 PM`).
* **Centered Day Divider Badges (`ChatConversationPane.kt`):**
  * Added subtle, centered calendar day pills (`Today`, `Yesterday`, `Sat, Nov 21`) between messages across calendar day transitions, matching Facebook Messenger and WhatsApp standards.
* **Thread List Last-Active Timestamps (`ChatThreadListPane.kt`):**
  * Added compact relative timestamps (`4:48 PM`, `Yesterday`, or `Nov 21`) directly to customer cards in the inbox/catering list so riders can see at a glance when each customer last chatted.

## Version 2.9.9 (2026-11-22)

### 1. Seamless Rider Alias Resolution & Zero-Duplicate Commission Reports
* **Authoritative Roster Identity Resolution (`CommissionScreen.kt`):**
  * Updated `ridersToDisplay` to resolve each receipt's rider identity against active roster members using `LokalexRepository.matchesRiderIdentity()`.
  * Merged all historical and alias receipts (e.g., `"Allan"` & `"Allan Aquino"`, `"Mark"` & `"Mark Sanqui"`, `"Marlon"` & `"Marlon Sawan"`) under their single authoritative roster card.
  * Completely eliminated duplicate dummy accordion cards on the Commission screen, summing gross earnings, delivery fees, and net payouts accurately under the rider's official registered name.
* **Filter Scope Synchronization (`CommissionScreen.kt`):**
  * Updated `filteredReceipts` so selecting a rider in the inspector/admin filter dropdown (e.g., selecting `"Allan Aquino"`) accurately includes all deliveries performed under alias/short names (`"Allan"`), ensuring 100% accounting accuracy.

### 2. Manual Commission Record Hardening & Tombstone Eviction
* **Automatic Tombstone Eviction (`ReceiptAndCommissionRepository.kt`, `LokalexRepository.kt`):**
  * Added `removeReceiptTombstone()` to evict suppression keys whenever an admin manually saves or restores a commission record (`saveManualCommissionRecord`).
  * Prevents the "ghost tombstone" bug where deleting an order previously caused newly created manual records for the same customer to be silently suppressed from local memory and UI.
  * Protected `manual_` receipts in `isReceiptTombstonedOrVoided()` so explicit manual records are only ever tombstoned if their exact primary key is deleted, rather than falling victim to fuzzy customer-name tombstones.
* **Primary Key & Completed Epoch Binding (`CommissionScreen.kt`, `ReceiptAndCommissionRepository.kt`):**
  * Updated the `+ Manual Record` dialog to attach the rider's primary `riderId` (`"127845"`) and canonical display name (`"Allan Aquino"`).
  * Automatically sets `completedAt`, `cateredAt`, and `startedAt` timestamps upon creation so the Roster lineup and Gross dock immediately recognize the manual record as finished without requiring app restarts.

### 3. Catering Lineup & Live Chat Parity
* **Multi-Directional Identity Matching (`RotationsScreen.kt`, `RosterAndShiftRepository.kt`, `CateredCustomersScreen.kt`):**
  * Integrated `LokalexRepository.matchesRiderIdentity()` across all catering group filters in `RotationsScreen.kt`: compares active chats, receipts, and cached entries against roster riders using fuzzy first-name and ID matching.
  * Solved the issue where catered customers remained stuck in the rotation list under riders who had been renamed on the roster (e.g., Mark $\rightarrow$ Mark Sanqui), ensuring orders clear immediately once marked done.
  * Updated `releaseCustomerFromRosterCatering()` in `RosterAndShiftRepository.kt` to identify the correct catering rider when orders are completed, releasing customer names from live roster strings in real-time.

## Version 2.9.8 (2026-11-22)

### 1. Rotation Lineup & Live Chat Catering Parity
* **Receipt-Based Active Catering Pruning (`RosterAndShiftRepository.kt`, `RotationsScreen.kt`):**
  * Synchronized `syncActiveCateringCacheFromState` with Supabase `catered` receipts (`_receiptList`): automatically prunes finished customer orders across all devices immediately as soon as a delivery receipt is completed (`completedAtMs > 0L` or `doneTime != "—"`).
  * Resolved the local cache blind spot where completed orders lingered on other riders' phones because `data->>folder != done` queries intentionally exclude archived Done chats from bandwidth sync.
  * Added `receipts` memoization to `cateringGroups` in `RotationsScreen.kt`, actively filtering out finished deliveries so only genuinely active catering orders are displayed under each rider's card.
* **Ghost Customer Card Purging (`RosterAndShiftRepository.kt`, `RotationsScreen.kt`):**
  * When a cached customer entry has no open chat (`matchChat == null`) and is not currently listed in the rider's live `roster.customerName` string, it is recognized as an un-cleared ghost entry and excluded from rotation cards and cache.
  * Preserved rapid claims with `isRecentlyClaimed()` so newly assigned orders are protected from premature pruning.

### 2. Real-Time Facebook PSID Fallback Name Auto-Upgrade
* **Numeric PSID Matching & Prefix Resolution (`ActiveCateringLocalCache.kt`, `RotationsScreen.kt`, `RosterAndShiftRepository.kt`):**
  * Updated `isRawCustomerIdFallbackName`, `LEADING_ID_PREFIX_REGEX`, and `isSameCanonicalCustomer` to recognize numeric Messenger PSIDs and truncated labels (e.g. `Customer 279860386...` matching `fb_27986038644422174`).
  * As soon as Meta Graph API resolves the customer's Facebook profile, the cache and the Rotations screen automatically upgrade the display name from the raw PSID to the verified human profile name (e.g. `Rossanne S. Rirao`), ensuring 100% naming parity between Live Chat and Rotations.

### 3. Active Catering Folder Protection
* **Explicit Active Folder Guard (`ChatMeta.kt`):**
  * Added `folder.equals("catering", ignoreCase = true)` to `hasExplicitActiveFolder`.
  * Guarantees that active catering chat threads are protected from false `isDone = true` evaluation when older completed order statuses linger in database metadata, preventing active customers from vanishing from the Live Chat Catering tab into the Done tab.

### 4. Supabase Cloudflare Worker Cardinality Error Resolution
* **Postgres 21000 ON CONFLICT Deduplication (`worker.js` / Supabase REST):**
  * Resolved PostgreSQL cardinality violation errors in batch upserts to `customer_chat_meta` by deduplicating entries by composite identity keys and flattening nested `data` payloads.

## Version 2.9.7 (2026-11-22)

### 1. Rider Account ID Alignment, Profile Hydration & Chat Ownership Hardening
* **Database & Roster Profile Synchronization (`RosterAndShiftRepository.kt`, `LoginScreen.kt`, `LokalexRepository.kt`):**
  * Synchronized remote database records across Supabase `riders`, `roster`, and `logins` tables for all active riders (including Marlon Sawan `65826646`, Mark Sanqui `5752315`, and Allan Aquino `127845`).
  * Automated deduplication in `refreshRoster()` to drop rogue ghost clones (such as `r_allan`) and asynchronously delete orphan duplicate rows from remote Supabase `roster` and `logins` tables.
  * Added synchronous zero-byte disk hydration for `_riderProfile` (`telegramId`, `name`, `avatarUrl`, `role`) on cold start from `lokalex_prefs`, eliminating unhydrated blank `telegramId` states across app boots.
  * Updated `LoginScreen.kt` to persist both `telegramId` and `riderId` to `lokalex_prefs`.
  * Synchronized official registered profile names and telegram IDs from `cachedRiderProfiles` (`riders` table) into all `Rider` copies during `refreshRoster()`, preventing discrepancies between remote roster entries and official user profiles.
* **Effective Rider Resolution & Fallbacks (`MainScreen.kt`, `ChatFeedScreen.kt`, `RotationsScreen.kt`):**
  * Hardened `effectiveRiderId`, `currentRider`, and `effectiveCurrentRider` resolution across `MainScreen`, `ChatFeedScreen`, and `RotationsScreen` with `lokalex_prefs` fallbacks.
  * Integrated `matchesRiderIdentity()` with bidirectional prefix matching and first-name equality (while preventing false collisions between distinct riders with common first names), preventing active catering riders from resolving as null or falsely defaulting to `#End` status and red dock highlights.
* **Chat Room Catering Ownership Guard (`ChatMeta.kt`):**
  * Hardened `ChatMeta.isCateredByRider()` to check explicit assigned and current rider IDs first, falling back to exact normalized name equality only when caller ID is blank or unassigned.
  * Guaranteed that catering delivery riders retain full message composer access for their own assigned customer orders without false chat lock barriers.

### 2. Floating Window Badge Counters & Real-Time Lineup Queue Alerts
* **Dual Unread Badge Counters (`FloatingOverlayManager.kt`):**
  * Updated docked floating window pill label to display `Inbox: <count> / Catered: <count>`, distinguishing new incoming unserved customer inquiries from replies by the rider's own catered customers.
* **First-in-Line Queue Alerts in Background & Floating Mode (`LokalexForegroundService.kt`):**
  * Added real-time background first-in-line alert detection (`checkFirstInLineTransition`): actively chimes, vibrates, acquires a wake lock, and posts a system notification whenever an on-duty rider advances to #1 in the queue lineup while the app is in floating window or background mode.

### 3. Unlogged & Offline Rider Exclusion from Active Rotation Queue
* **Strict Lineup Eligibility (`Rider.kt`, `RosterAndShiftRepository.kt`, `RotationsScreen.kt`, `MainScreen.kt`):**
  * Enforced `isActivelyAvailable` requiring `isAvailable && hasLoggedInToday && !isOffline && !isEnd` across `RotationsScreen` (`rawAvailable`), `MainScreen` (`availableQueue`, `availableFleetCount`), `FloatingOverlayManager`, and `LokalexForegroundService`.
  * Fixed `refreshRoster()` prior-day fallback vulnerability when `loginsFetchSucceeded == true` and `login == null` (authoritative proof the rider has not logged in today), strictly setting `status = if (dayOff) "Day Off" else "End"`, `customerName = ""`, `timeIn = null`, `timeOut = null`, `isOffline = true`, `hasLoggedInToday = false`.
  * Completely eliminated historical clock string fallback that synthesized today's date from prior-day time strings, preventing unlogged riders from appearing in the active rotation queue or receiving false lineup alerts.

## Version 2.9.6 (2026-11-22)

### 1. Map Picker Google Maps Output & Direct Navigation
* **Google Maps Output Format (`ChatRoomComponents.kt`, `CartReceiptScreen.kt`, `ChatFeedScreen.kt`):**
  * Updated `OsmMapPickerDialog` so confirming a picked pin outputs canonical Google Maps URLs (`https://maps.google.com/?q=lat,lng`) instead of OpenStreetMap links.
  * Updated Cart delivery address generation and live location pin sharing in chat to use Google Maps links, allowing customers and riders to tap the link and navigate immediately in Google Maps.
* **Direct Navigation Compatibility (`ChatRoomComponents.kt`):**
  * Updated `buildGoogleMapsUrlFromAny` to automatically parse and convert OpenStreetMap URLs into Google Maps search coordinates before launching `com.google.android.apps.maps`.

### 2. Automatic In-App & Background Database Migration (OSM to Google Maps)
* **Directory Migration (`DirectoryAndRatesRepository.kt`):**
  * Auto-detects legacy OpenStreetMap links during full directory sync and delta sync across `lat_lon_link`, `extra_locations`, `subtitle`, and `detail`.
  * Seamlessly converts them to Google Maps URLs and patches the updated records back to Supabase `directory` table (`id=customers`, `id=stores`, `id=barangays`) in the background.
  * Auto-sanitizes customer directory entries upon creation and profile updates.
* **Chat Metadata Migration (`ChatRepository.kt`):**
  * Automatically detects OpenStreetMap links in `customer_chat_meta` (`google_maps_url`), converts them to Google Maps URLs, and persists the update to Supabase.

### 3. Android 14 Floating Window Lifecycle & Admin Access
* **Gesture Navigation Optimization (`MainActivity.kt`):**
  * Added `onStop()` lifecycle hook (`!isChangingConfigurations && canShowFloatingOverlay()`) ensuring full Gesture Navigation swipe-to-home and app switching reliably invokes the floating window on Android 14.
* **Enabled Admin Access & Indicator (`MainActivity.kt`, `FloatingOverlayManager.kt`):**
  * Extended `canShowFloatingOverlay()` so Admin accounts can access the floating overlay without needing to clock into the daily rider delivery lineup.
  * Added purple pill stroke and `"Admin"` status display for authenticated administrators.

## Version 2.9.5 (2026-11-22)

### 1. Solo & Multiple Orders Catering Completion & Lineup Transition Hardening
* **Solo Order Completion (`ChatFeedScreen.kt`, `RotationsScreen.kt`, `RosterAndShiftRepository.kt`):**
  * Verified and reinforced the transition to `Available` when a rider catering a solo order marks it as Done across all three interaction surfaces: 1) inside Chat Conversation view (`executeMarkCustomerDone`), 2) inside Rotation lineup card (`executeDone`), and 3) inside thread card (`onQuickMarkDone`).
  * Clearing the solo order automatically purges active catering cache, sets `customerName = ""`, updates status to `Available`, and positions the rider into the available queue.
* **Multiple Orders Completion (`RosterAndShiftRepository.kt`, `ChatFeedScreen.kt`, `RotationsScreen.kt`):**
  * When a multi-catering rider completes 1 of many orders, the app releases only that customer to Done, retains the remaining unfinished orders, updates `customerName` to the comma-separated remaining list, and maintains the rider in `Catering` status.
  * When only 1 order remains and is marked Done, the customer is released to Done and the rider is immediately transitioned to `Available` in the lineup queue.
* **Centralized `releaseCustomerFromRosterCatering` (`RosterAndShiftRepository.kt`, `LokalexRepository.kt`):**
  * Extracted and unified the canonical order release and lineup transition logic into `RosterAndShiftRepository`, eliminating screen-level logic duplication and ensuring cross-device consistency.

### 2. Catering Rider Attribution in Farewell End Messages & Folder Gating
* **Preserved Catering Rider Identity (`ChatRepository.kt`):**
  * Authoritatively resolved the catering rider identity (`effectiveCateredByRiderName`, `activeEntry.riderName`, roster catering rider, or receipt rider) over the executing admin user in `markCustomerDone` and `sendEndChatAutoMessageIfEnabled`.
  * When a Team Leader or Admin marks a customer Done on behalf of a rider, the automated farewell message sent to the customer is signed by the rider who actually catered and delivered the order (e.g., `"- Allan"`), and NEVER signed by the TL or Admin (e.g., `"- Amiel"` / `"- Sarah"`).
* **Strict Folder Gating & Applicant Protection (`ChatRepository.kt`):**
  * Gated farewell message dispatch strictly to actively catered deliveries.
  * Job applicant threads (`folder == "applicant"` or `isApplicant == true`) strictly bypass and never receive customer delivery farewell messages under any circumstances.
  * Un-catered inbox inquiries and un-catered scheduled orders skip farewell messages; actively catered scheduled orders receive the farewell message signed by their catering rider.
* **Exhaustive Simulation Suite (`LokalexFunctionSimulationTest.kt`):**
  * Added 3 deep unit simulation tests verifying solo completions, multi-cater order-by-order completions, lineup queue entries, catering rider message attribution, and folder gating (all 75 tests passing).

## Version 2.9.4 (2026-11-22)

### 1. Commission Report Layout & Bottom Settlement Totals
* **Bottom Settlement Totals Alignment (`CommissionScreen.kt`, `CommissionReportFormatter`):**
  * Repositioned the final settlement totals (`Final Total Gross Income`, `Net Income`, and `To Pay`) to the very bottom of both Rider and All Riders commission reports.
  * Ensures all itemized customer delivery orders, overtime orders, sanction deductions, and rider breakdown lists appear first, so scrolling to the end of the report presents the final bottom-line settlement immediately above the report footer.
  * Extracted report building logic into `CommissionReportFormatter` with comprehensive JVM unit tests (`testCommissionReportTotalsPlacementAtBottom`).

## Version 2.9.3 (2026-11-22)

### 1. Instant Directory Performance Optimization (Stores, Customers, Rates)
* **O(1) Location & Town Lookups (`PhLocationGazetteer.kt`):**
  * Added precomputed `cachedTownSet` and `cachedTownToRegionMap` in `PhLocationGazetteer`, eliminating a nested 486-town linear scan on the Main thread.
  * Replaced dynamically compiled regular expressions with precompiled `Regex` singletons.
  * Accelerated `getDynamicMunicipalities()` from **2,500ms down to 3ms** (833x speedup), completely eliminating UI stutter and frame drops when opening Directory.
* **Memoized Rates Route & Origin/Destination Resolution (`DirectoryAndRatesRepository.kt`):**
  * Added in-memory concurrent route cache (`routeResolutionCache`) preventing 4 redundant `resolveRateOriginAndDestination` calls per record across dropdowns, filters, and cards.
  * Precompiled 10 regex parsing patterns into companion object singletons.
* **Customer List Memoization & Search Optimization (`DirectoryDialog.kt`):**
  * Decoupled customer field sanitization from `searchQuery`, pre-sanitizing and memoizing customer lists against `liveDirRecords` so typing in search does not re-sanitize 280+ records on every keystroke.
  * Streamlined `savedRateDestinations` into a single fast pass.
* **Fixed Supabase Directory Request URL (`DirectoryAndRatesRepository.kt`):**
  * Fixed missing `.url(url)` call in `fetchDirectoryRecordsFromSupabase` request builder.

## Version 2.9.2 (2026-11-22)

### 1. Automatic Floating Sidebar Window Mode
* **System Overlay Sidebar Bubble (`FloatingOverlayManager.kt`, `MainActivity.kt`):**
  * Added floating sidebar overlay window with `SYSTEM_ALERT_WINDOW` permission support.
  * Automatically pops a floating overlay bubble on the edge of the screen whenever the app is minimized, user presses home, or switches to another app (navigation maps, phone calls, merchant apps).
  * Instant tap on the overlay brings Lokalex back to the foreground; drag to reposition or swipe to the dismiss dock to close.
  * Added double-back guard (`minimizeWithDoubleBackGuard`) preventing accidental app closures.

### 2. Store Directory Menus Reconnected
* **Store Menus Data Integration (`MediaUploadRepository.kt`, `DirectoryAndRatesRepository.kt`):**
  * Reconnected store directory menus to dedicated `store_menus` table.
  * Added persistent local disk caching in `store_menu_cache/` returning instant `file://$path` URIs.
  * Reconnected directory record metadata to show live menu page count badges (`View Menu (N)`) on store cards.

### 3. Reconnection, App Resume & Roster/Commission Sync Hardening
* **Roster & Commission Desynchronization Fixes (`LokalexForegroundService.kt`):**
  * Added `REASON_RESUME` to `isFullWakeSync` and forced `refreshRoster(bypassWsCache = true)` so the queue lineup and rider statuses refresh immediately upon app resume.
  * Triggered `refreshReceipts()` on resume, network recovery, and WebSocket reconnect so gross earnings and commissions update automatically.
  * Eliminated half-open TCP zombie sockets on cellular signal drops by proactively tearing down stale Phoenix channels and re-subscribing on `networkCallback.onAvailable()`.

### 4. Ghost Catering Chat Cleanup & Delivery Rates Filter Scoping
* **Ghost Catering Purge (`ChatFeedScreen.kt`):**
  * Enforced that if a chat's assigned rider is not in Catering status in the live roster, the chat is immediately removed from the Catering folder into Done.
* **Delivery Rates Filter Scoping (`DirectoryDialog.kt`, `ChatFeedScreen.kt`):**
  * Filtered destination dropdown and chatroom delivery rate quick-chips strictly to municipalities with saved rate records under the selected Starting Hub.

## Version 2.9.0 (2026-11-21)

### 1. Fixed Catering Chat Disappearance on App Close/Minimize & Sync
* **Protected Active Catering Ownership (`RosterAndShiftRepository.kt`, `ChatFeedScreen.kt`):**
  * Eliminated destructive remote `scheduleOrphanedCateringCleanup` calls on today's active chats that previously sent PATCH requests to Supabase marking actively catered threads as `Done` and erasing `cateredByRiderId` / `cateredByRiderName` when the app was minimized or closed.
  * Hardened `syncActiveCateringCacheFromState` to retain all active catered entries from today's active shift in `_activeCateredList` and `ActiveCateringLocalCache`, preventing them from being wiped on background sync or app resume.
  * Relaxed `findActiveCateredOwner` from overly strict comma-separated string matching in `roster.customerName`, trusting valid active catering assignments as long as the assigned rider is on duty and not offline/ended.
  * Ensured `resolveWithActiveCatered` and `filteredChats` in `ChatFeedScreen.kt` preserve actively catered chats in the Catering folder across all app lifecycle events.

### 2. Restored Proper Folder Categorization & Filter Isolation
* **Prevented False `isDone` Hijacking (`ChatMeta.kt`, `ChatRepository.kt`):**
  * Updated `ChatMeta.isDone` and `ChatRepository.parseSupabaseChats` so that `status = "completed"` no longer hijacks explicit non-done folders (`Stores`, `Applicant`, `Inbox`, `Catering`, `Scheduled`).
  * Fixed bug where merchant partner chats (`Stores`) or applicants (`Applicant`) or active inbox chats with legacy completed order statuses were being misclassified into the `Done` folder.
  * Now each chat maps 100% reliably to its intended category: `Inbox`, `Catering`, `Stores`, `Scheduled` / `Followup`, `Applicant`, and `Done`.

### 3. Hardened Directory Rates Destination Filter
* **Rates Destination Dropdown Scoping (`DirectoryDialog.kt`):**
  * Ensured the "Destination" filter dropdown in Directory -> Rates displays only cities/municipalities that have saved rate records under the selected Starting Hub, eliminating the dump of all 500+ gazetteer towns.

## Version 2.8.9 (2026-11-21)

### 1. Offline Philippine PSGC Location Gazetteer & Barangay Name Guards
* **Complete Offline Philippine PSGC Gazetteer (`PhLocationGazetteer.kt`, `ph_psgc_locations.json`):**
  * Bundled a 132 KB compact offline JSON asset (`app/src/main/assets/ph_psgc_locations.json`) covering all 18 official Philippine regions (NCR, CAR, Region I through XIII, MIMAROPA, BARMM, NIR) and 486+ cities/municipalities with authentic official PSGC barangay lists across operational provinces (including 100% of Tarlac, Pangasinan, Nueva Ecija, Pampanga, Zambales, Bataan, Bulacan, La Union, Ilocos Norte, Ilocos Sur, and Metro Manila), consuming 0 network bytes.
  * Added `PhLocationGazetteer.isBarangayName()` guard in `DirectoryAndRatesRepository.getDynamicMunicipalities()` preventing barangay names (such as "Anoling 1st" and "Anoling 2nd") from appearing in the Destination Municipality / City dropdown and quick-chips.
* **Cascading Isolation & Region Strictness (`DirectoryAndRatesRepository.kt`):**
  * Strictly filtered both PSGC gazetteer and custom records by `selectedRegion` (never leaking `serviceMunicipalities` or other-region records into MIMAROPA or international selections).
  * Enforced that records with blank region must have `findRegionForMunicipality(candidate) == cleanRegion`, completely blocking unresolvable records (`resolvedReg == null`) from leaking into a region's municipality list.
  * In `getDynamicBarangays()`, strictly filtered by `selectedRegion` and `selectedMunicipality`, removing cross-town fallback that leaked unrelated barangays.
* **Starting Hub & Main Hub Hardening (`DirectoryAndRatesRepository.kt`):**
  * Hardened `getMainHub()` resolution hierarchy: `settingsMap["mainHub"]` -> `settingsMap["startingHubs"]` -> most frequent `originHub` in existing `barangays` rate records -> `defaultMunicipality` -> `"Camiling"` fallback (never returning placeholder `"Hub"`).
  * Hardened `getDynamicStartingHubs()` to collect strictly `getMainHub()`, `startingHubs` setting entries, and distinct `originHub` values from `barangays` rate records with `"Camiling"` fallback, completely eliminating the 546-town leakage.
  * Pinned Region III and Region I at the top of the region selector for immediate operational access.
* **Immediate Stale Barangay Reset on Municipality Change (`DirectoryDialog.kt`):**
  * Unconditionally resets `destinationBarangay = ""` whenever `destinationMunicipality` changes in `DirectoryRecordFormView` via dropdown selection or municipality chip taps, preventing previously selected barangays from carrying over to another town.

## Version 2.8.6 (2026-11-21)

### 1. Security Dialog Await, Password RPC Error Propagation & Single-Tap Logout
* **Single-Tap Reactive Logout (`MainScreen.kt`):**
  * Replaced stale non-reactive `savedName` string state with reactive `var savedName by remember { mutableStateOf(...) }` and computed `isLoggedIn`.
  * In `LokalexMenuDialog`'s `onLogout`, immediately resets `savedName = ""`, calls `prefs.edit().remove("riderName").remove("userName").apply()`, clears active states, and dismisses dialogs so a single tap cleanly returns the app to the login screen.
* **Security PIN / Password RPC Propagation (`LokalexRepository.kt`, `LokalexSubMenuDialogs.kt`):**
  * In `saveRiderProfileFields()`, wired `set_account_password_rpc` with canonical ID resolution (`targetId = riderId ?: matchedRosterId ?: riderName`).
  * Propagated non-404 RPC failures as `false` rather than silently succeeding.
  * In `SecurityDialog`, awaited the save result before closing or showing toast: showing success toast and dismissing only when `ok == true`, and displaying an error message while keeping the dialog open on failure.

## Version 2.8.5 (2026-11-20)

### 1. Server-Side Auth RPC, Worker-Only Messenger Replies & Role-Based Security
* **Server-Side Authentication RPC (`LokalexRepository.kt`):**
  * Wires `authenticate_user_rpc` for rider and merchant accounts with HTTP 404 fallback, eliminating plaintext password memory retention and hardens legacy login to prevent overwriting blank rider passwords without admin credentials.
* **Worker-Only Messenger Replies & Role-Based Security (`ChatRepository.kt`, `RosterAndShiftRepository.kt`):**
  * Routes all Messenger quoted replies through Cloudflare Worker (`/api/send-reply`) with server-side signing, removes hardcoded Facebook Page access token, enforces strict role-based admin checks without name/ID hardcoding, and purges credentials from cached rider profiles and roster memory.

## Version 2.8.4 (2026-11-20)

### 1. Cross-Device Lineup Parity, Monotonic Earliest Catering Timer & Remote Claim Sync
* **Cross-Device Active Catering Alignment (`RosterAndShiftRepository.kt`, `ChatRepository.kt`):**
  * Synchronizes all active today's catering chats across devices in `refreshRoster()`, eliminates single-phone claim gates, and prevents remote catering claim race conditions in `reconcileChatsWithRoster()` and `applyRealtimeChatMetaUpdate()`.
* **Monotonic Earliest Catering Timers (`RotationsScreen.kt`, `RosterAndShiftRepository.kt`):**
  * Prioritizes earliest valid `cachedStart` without `lastUpdated` forward jumps in `RotationsScreen.kt`, keeping catering timers strictly monotonic.
  * Enforces `bypassWsCache` on manual refresh and app wakeups for guaranteed fresh Supabase state.

## Version 2.8.3 (2026-11-20)

### 1. Phase 1 Atomic PostgreSQL RPCs & Realtime Coalescing
* **Atomic PostgreSQL RPCs (`LokalexRepository.kt`, `RosterAndShiftRepository.kt`):**
  * Wired atomic PostgreSQL RPCs with HTTP 404 fallback (`claim_customer_atomic`, `complete_or_void_customer_atomic`, `patch_roster_atomic`).
  * Enforced numeric epoch `lastUpdated` timestamps with formatted clock-string fallback, preserved active duty status for older APKs lacking logins rows, and automated active order completion on End Shift from Logins tab.
  * Widened duplicate coalescing to 120s with `(edited)` and `You:` normalization.

## Version 2.8.2 (2026-11-20)

### 1. Cross-Device Roster Lineup & Catering Timer Sync
* **Never Block `Available -> Catering` or `End` Realtime Transitions (`RosterAndShiftRepository.kt`):**
  * Tightened the monotonic staleness guard in `applyRealtimeRosterUpdate()` so non-`DELETE` updates are skipped only when `existing.lastUpdated > 0L && parsed.lastUpdated > 0L && existing.lastUpdated > parsed.lastUpdated && !parsed.isEnd && !parsed.isCatering`, preventing riders transitioning to `Catering` on another device from staying stuck in `Available`.
  * Cleaned break/customer/offline fields on every transition and persisted immediately via `saveRosterSnapshotToDisk()` and `syncActiveCateringCacheFromState()`.
* **Consistent Catering Elapsed Timers Across Phones (`RotationsScreen.kt`, `RosterAndShiftRepository.kt`):**
  * Updated `syncActiveCateringCacheFromState()` to initialize `ActiveCateredEntry.startedAt` from `rider.lastUpdated` (instead of `System.currentTimeMillis()`) when no prior local cache entry exists.
  * Updated `RotationsScreen.kt` `caterStartMs` to prefer matching `activeCatered` entries and reconcile with `rider.lastUpdated` whenever `activeCatered` is empty or `rider.lastUpdated` is newer than a stale cached `startedAt`.

### 2. Zero-Network Placeholder `"Customer <ID>"` Ghost Card Removal
* **Local Thread List & Parser Guards (`ChatFeedScreen.kt`, `ChatRepository.kt`):**
  * Filtered empty placeholder PSID rows (`isRawCustomerIdFallbackName` + blank/fallback `customerName` + blank or `"No messages yet"` `lastMessage`) across `Catering`, `Inbox`, and `Scheduled` (`followup`) in `ChatFeedScreen.filteredChats`.
  * Guarded `ChatRepository.parseSupabaseChats()` (and `applyRealtimeChatMetaUpdate()`) against synthesizing blank-name empty stubs in `inbox`/`followup`/`scheduled` when there is no catering owner and `!isApplicant`.

### 3. Zero-Drain & Push Notification Cleanups
* **Eliminated Redundant `refreshRoster()` Calls (`RotationsScreen.kt`, `MainScreen.kt`):**
  * Removed 12 duplicate `repository.refreshRoster()` calls right after `repository.updateRiderStatus(...)`, preserving manual Refresh buttons and one-shot `ON_RESUME` / day-rollover checks.
* **Microsecond Watchdog Fallback & FCM Catering Metadata (`LokalexForegroundService.kt`, `supabase/functions/send-fcm-push/index.ts`):**
  * Preferred `ChatMessageLocalCache.getInstanceOrNull()?.getMaxChatTimestamp()` when `maxMetaIso` is blank before falling back to `Instant.ofEpochMilli(lastDeltaCursorMs).toString()` in `syncDeltaNow()`.
  * Included `catered_by_rider_id`, `catered_by_rider_name`, and `status` in `send-fcm-push/index.ts` `customer_chat_meta` FCM data payloads for accurate background notification ownership filtering.

## Version 2.8.1 (2026-11-20)

### 1. Minimized Realtime Delivery, Doze Push Alerts & Faster Open-Room Chat Updates
* **`INSERT` & `UPDATE` on `customer_chats` Without Metadata Noise (`LokalexForegroundService.kt`, `ChatRepository.kt`):**
  * Subscribed `customer_chats` to `"*"` so in-place updates on per-room `${roomId}_messages` container rows arrive immediately when minimized or open.
  * Dropped `_metadata`, `_threadSeenBy`, and `_midIndex` echoes at the top of `handleRealtimeMessage()` before any state updates or queries, and skipped re-emitting/alerting on `UPDATE` frames matching already-cached rows with identical content and timestamp.
* **Doze Push Resilience & Reliable Sound/Vibration (`LokalexForegroundService.kt`, `ChatAlertNotifier.kt`, `LokalexFirebaseMessagingService.kt`):**
  * Added immediate Doze-safe Phoenix heartbeat probing (`sendImmediateWsHeartbeat` / `requestImmediatePhoenixHeartbeat` with 10s ACK timeout), persisted `lastDeltaCursorMs` and `alertedMessageIds`, switched watchdog/FCM fallback to tiny `refreshChatsDelta(..., limit = 15)`, and restored `IMPORTANCE_HIGH` background sound & vibration.
* **Fast Open-Room `customer_chat_meta` Catch-Up, Page `"You: ..."` Echoes & Stale-Socket Guard (`ChatFeedScreen.kt`, `LokalexForegroundService.kt`):**
  * Applied `applyRealtimeChatMetaUpdate(record)` before notifying UI and ensured new non-blank outbound `"You: ..."` echoes are never suppressed by read-receipt filtering.
  * Added 350ms debounced open-room catch-up on newer `customer_chat_meta` pulses (running 1 open-room `fetchMessagesDelta` only if no `customer_chats` frame arrived, and coalescing deterministic `"Page Admin"` `"You: ..."` bubbles via `ChatMessage.deduplicateMessages`).
  * Kept routine REST polling suppressed while Realtime WebSocket is connected (20s open-room delta fallback when disconnected), with a 25s in-memory stale-socket guard that triggers 1 open-room delta + Phoenix heartbeat only when >25s pass without a frame while `liveSelectedChat` is newer.

### 2. Hardened Chat Reply-To, Zero-Drain In-Place Reactions & Edits
* **Reply-To Persistence & Accurate Tap-to-Scroll (`ChatRepository.kt`, `ChatConversationPane.kt`, `ChatFeedScreen.kt`, `ChatMessageLocalCache.kt`):**
  * Fixed `sanitizeReplyMid()` so room-prefixed `mid__` and `mid.$` strings preserve canonical `mid.$`; preserved `replyToMid`/`replyToText`/`replyToSender` on optimistic promotion, media reply snippets, and failed-message retries.
  * Updated `quotedIndex` lookup to match via `canonicalMidForDedupe`/`canonicalMidForMatch` and adjusted `onQuoteClick` scroll target for the optional `LazyColumn` top header item.
* **Zero-Drain In-Place Edits & Reactions on Non-Latest Messages (`ChatRepository.kt`, `ChatMessageLocalCache.kt`, `ChatMeta.kt`, `ChatFeedScreen.kt`):**
  * Updated `parseChatMessageFromJson()` so `message_edit` and `message_reaction` events (including `unreact` and emoji switches) update matching cached messages via `ChatMessageLocalCache.updateCachedMessageByMid()` and emit directly onto `_realtimeMessageEvents` (`customer_chats_edit` / `customer_chats_reaction`) with **0 extra REST queries**.
  * Added `ChatMessage.reconcileEditFields()` wired into both `insertOrReplaceMessageInTx()` and `mergeLogicalMessages()` so non-edited rows never clobber `existing.isEdited` or `existing.originalText`.

### 3. Login-Epoch Auto End Shift & Cross-Device Roster/Lineup Sync
* **Explicit Manila Login Date & Epoch Evaluation (`Rider.kt`, `RosterAndShiftRepository.kt`, `LokalexForegroundService.kt`):**
  * Persisted explicit `loginDate` and `loginTimestamp` per rider with `resolveLoginEpochMs()` and `isRiderActivityBeforeCutoff()`, protecting post-cutoff early logins and unlogged zero-timestamp rows while accurately ending forgotten pre-cutoff riders, and guarded `REASON_RIDER_UPDATE` against unintended roster sweeps.
* **Monotonic & Clean Cross-Device Roster/Login Sync (`RosterAndShiftRepository.kt`, `RotationsScreen.kt`):**
  * Added monotonic `lastUpdated` staleness guard in `applyRealtimeRosterUpdate()`, explicit clearing of `customerName`, break timers, and `isOffline` on `"Available"`/`"Break"`/`"End"` transitions, immediate `clearActiveCateredForRider()` when leaving Catering, disk persistence, and active-catering cache reconciliation.
  * Updated `applyRealtimeLoginUpdate()` to sync today's logins directly onto `_rosterList` (`hasLoggedInToday = true`, `timeIn`, `isOffline = clockOut != null`) and added a lightweight one-shot on-enter / `ON_RESUME` `ensureDailyRolloverIfNeeded` + `refreshRoster(forceFullConfig = false)` check in `RotationsScreen`.

## Version 2.8.0 (2026-11-20)

### 1. Daily Asia/Manila Rollover, Date-Stamped Caches & Today-Only Tab Badges
* **Centralized Zero-Network Rollover (`LokalexRepository.kt`):**
  * Added `ensureDailyRolloverIfNeeded(ctx)` comparing `todayManilaDate()` against persisted `last_active_manila_date` and exposing reactive `currentManilaDateFlow: StateFlow<String>`.
  * On date change, clears daily disk & in-memory caches (`catered_today`, `receipts_today`, `logins_today`, `roster_snapshot` / `roster_cache.json`, `cachedLoginsToday`, `cachedShiftHistoryLogins`, `maxReceiptCreatedAtByDate`, stale prior-day `_activeCateredList` & `_receiptList`) and resets prior-day rider shift fields (`hasLoggedInToday = false`, `timeIn = null`, `timeOut = null`, `status = "End"`, `isOffline = true`).
* **Date-Stamped Disk Caches (`LokalexRepository.kt`, `RosterAndShiftRepository.kt`):**
  * Stamped `"cachedDate": todayManilaDate()` inside `catered_today`, `receipts_today`, `roster_cache.json` / `roster_snapshot`, and `logins_today_cache.json`; startup hydration rejects and deletes any cache whose `cachedDate != todayManilaDate()`.
  * `refreshReceipts()` now writes empty date-stamped caches (`{"cachedDate": today, "rows": []}`) and marks `isCateredTodayHydrated = true; lastCateredFetchDate = today` even when Supabase returns `[]`, overwriting yesterday's disk file.
* **Accurate Tab Badges & Reactive Today Date (`MainScreen.kt`, `CateredCustomersScreen.kt`):**
  * Scoped `LokalexTabBar` `cateredCount` strictly to today's non-voided, non-penalty receipts (`rc.date.trim() == todayDate && !isReceiptTombstonedOrVoided(rc) && rc.grossAmount > 0.0 && rc.penaltyAmount <= 0.0`).
  * Replaced frozen `remember { repository.todayManilaDate() }` with reactive `currentManilaDateFlow` + `ON_RESUME` rollover checks in both `MainScreen.kt` and `CateredCustomersScreen.kt`.

### 2. Daily Logins & Rotations Reset
* **Authoritative Empty `/rest/v1/logins` Handling (`RosterAndShiftRepository.kt`):**
  * `refreshRoster()` invokes `ensureDailyRolloverIfNeeded()` first and bypasses the WebSocket early-return once on day rollover.
  * Treated any HTTP `2xx` from `/rest/v1/logins` as authoritative (`loginsFetchSucceeded = true`) even when `[]` (0 riders clocked in today), resetting unlogged prior-day riders to `hasLoggedInToday = false`, `timeIn = null`, `timeOut = null`, `isOffline = true`, and `status = "End"`.
* **Strict `hasLoggedInToday` Counts (`RiderLoginsScreen.kt`, `MainScreen.kt`):**
  * Removed stale `|| !it.timeIn.isNullOrBlank()` fallbacks so Logins and Rotations badges reset cleanly to `0 / N` and `0/0/0` each morning.

### 3. Missed-Cutoff Auto End Shift Recovery & Doze-Safe AlarmManager
* **Missed-Cutoff Date-Window Evaluation (`RosterAndShiftRepository.kt`):**
  * Supported `time`, `endTime`, `cutoffTime`, and `autoEndTime` in both 12-hour and 24-hour formats.
  * Replaced the 59-minute window with `lastDueCutoffMs` / `cutoffShiftDate` evaluation in `Asia/Manila` so missed overnight/Doze cutoffs run immediately when `lastTriggeredDate < cutoffShiftDate`, ending all still-active riders (including forgotten `Catering` riders) whose last activity was before `lastDueCutoffMs` while protecting post-cutoff early logins.
  * Kept the 60s local timer at **0 network bytes** when `cachedObj == null` or `lastTriggeredDate >= cutoffShiftDate`.
* **Doze-Safe Alarm Scheduling (`LokalexKeepAliveReceiver.kt`, `LokalexForegroundService.kt`, `AndroidManifest.xml`):**
  * Added `ACTION_AUTO_END_SHIFT` (`AlarmManager.RTC_WAKEUP`, `setExactAndAllowWhileIdle` / `setAndAllowWhileIdle`) scheduled on startup and whenever `autoEndShift` settings load or change.

## Version 2.7.9 (2026-11-20)

### 1. Fixed Infinite "Loading messages..." Spinner on Empty Conversations
* **Per-Room Initial Load Tracking (`ChatMessageLocalCache.kt`, `ChatRepository.kt`, `LokalexRepository.kt`):**
  * Added explicit `loadedRoomIds: StateFlow<Set<String>>` and `isInitialRoomLoadInFlight: StateFlow<Boolean>` tracking across local SQLite and remote REST loads.
  * Implemented `fetchRoomMessages(roomId, forceNetwork, limit)` with in-flight request deduplication (`ConcurrentHashMap<String, Deferred<List<ChatMessage>>>`), guaranteeing `markRoomLoaded(roomId)` and `isInitialRoomLoadInFlight = false` inside a `finally` block even when the server returns `[]`.
* **Clean Empty-State Placeholder & Zero-Flicker Guard (`ChatConversationPane.kt`):**
  * Restricted the loading spinner strictly to `(isInitialRoomLoadInFlight || isLoadingMessages) && messages.isEmpty() && !isRoomLoaded`.
  * Empty loaded rooms now render a clean `"💬 No messages in this conversation yet"` placeholder instead of spinning indefinitely, and background delta syncs merge silently without flashing a loading overlay over already-loaded messages.

### 2. Eliminated +1.21 MB Recomposition Room-Fetch Loop & Meta-Pulse Loops
* **Canonical Room Hydration & Preview Loop Removal (`ChatFeedScreen.kt`):**
  * Keyed initial room hydration strictly on `canonicalCustomerId, currentRoomUnlocked`, removing the destructive `fetchMessagesForRoom(forceNetwork = true)` call from the preview-update effect that previously triggered rapid infinite downloads.
  * Ignored null-message pulses from `customer_chats_meta` / `customer_chat_meta` in `realtimeMessageEvents.collect` while Realtime WebSocket is connected so `markChatAsSeen` writes never trigger `syncActiveThreadDeltaNow()`.
  * Short-circuited `syncActiveThreadDeltaNow()` early when `messages.isEmpty()` and the room is already loaded during an active WebSocket session.

### 3. Microsecond Watermark Preservation, Zero-Polling Meta & 5s WebSocket Cooldown
* **Exact PostgreSQL Microsecond Watermarks (`ChatRepository.kt`):**
  * Preserved raw 6-digit PostgreSQL ISO timestamps in `updateMaxMetaUpdatedAt(iso)` (`cur.isBlank() || cleanMs > curMs || (cleanMs == curMs && clean > cur)`) instead of truncating to milliseconds.
  * Formatted `timestamp=gt.` boundary queries in `fetchSupabaseMessages` with `Instant.ofEpochMilli(afterTimestamp + 1L)` to prevent re-fetching the same boundary row due to sub-millisecond microseconds.
* **WebSocket-First Operations Sync & Read-Receipt Echo Suppression (`LokalexRepository.kt`, `LokalexForegroundService.kt`):**
  * Wrapped `refreshChatsDelta` / `refreshChats` inside `if (!isWsActive)` in `startLiveOperationsSync`, stopping routine `customer_chat_meta` REST polling while Supabase Realtime WebSocket is connected.
  * Enforced a `5_000L` ms reconnect cooldown (`lastWsConnectAttemptAtMs`) in `connectRealtimeWebSocket()` and skipped emitting `onNativeRealtimeEvent` for read-receipt-only `riderLastSeen` echoes.

## Version 2.7.8 (2026-11-19)

### 1. Elimination of 48x/min Phoenix Realtime Channel Subscription Loop
* **Topic-Level Channel Deduplication (`LokalexForegroundService.kt`):**
  * Added `subscribedTopics = ConcurrentHashMap<String, Boolean>()` to track joined PostgreSQL change channels.
  * In `subscribeToTable`, calls now atomically check `subscribedTopics.putIfAbsent(topic, true)` and exit immediately if already joined, completely stopping the runaway 48 joins/min (`33.5 KB/min`) subscription burst.
  * Guarded `connectRealtimeWebSocket` to prevent duplicate concurrent connections (`isWsConnected.get() && activeWebSocket != null`).
  * `subscribedTopics` cleanly resets strictly on socket closure, connection failure, or service destruction.

### 2. Elimination of Frozen Watermark & 39x/min Room REST Polling
* **Monotonic Watermark Advancement (`ChatRepository.kt`):**
  * Eliminated the aggressive `-15_000L` timestamp rewind in `fetchMessagesDelta` (`sbCutoff = if (effectiveAfterTs > 0L) effectiveAfterTs else 0L`), ensuring queries advance monotonically without repeatedly re-fetching boundary messages.
* **REST Suppression During Active Realtime WebSocket (`ChatFeedScreen.kt`):**
  * Suppressed the 4-second active room REST delta sync and preview-change full queries while `repository.isRealtimeConnected == true`, relying on instantaneous WebSocket push and local cache.
  * Fallback REST delta polling interval increased to 45 seconds when disconnected, eliminating 39 queries/min (`133.2 KB/min`).

### 3. In-Memory Realtime Updates & Monotonic Watermark for Customer Chat Meta
* **Direct WebSocket In-Memory Sync (`ChatRepository.kt` & `LokalexForegroundService.kt`):**
  * Eliminated redundant REST `refreshChatsDelta` calls dispatched on every incoming WebSocket event in `LokalexForegroundService.kt`.
  * Implemented `applyRealtimeChatMetaUpdate(recordObj)` to update `_chatList` and cursor directly in-memory, respecting the 15-second `recentlyCompletedGuard`.
* **Timestamp Normalization & Boundary Alignment:**
  * Replaced ASCII string comparison in `updateMaxMetaUpdatedAt` with numeric epoch millisecond comparison (`parseChatTimestampMillis`), resolving collation mismatches between PostgreSQL `+00:00` and Kotlin `Z` formats.
  * Eliminated the `-3000ms` rewind and suppressed routine REST metadata delta polling while Realtime WebSocket is connected.

### 4. Bypass 36.0 KB Background Catered Customers Blob Fetch
* **Smart Hydration & Watermark Receipts Sync (`LokalexRepository.kt`):**
  * Introduced `isCateredTodayHydrated` and `lastCateredFetchDate` tracking.
  * Routine background sync ticks (`refreshReceipts()`, every 24s/50s) bypass Step 1 (`/rest/v1/catered?id=eq.<today>` 36 KB JSON blob) once hydrated from disk, syncing solely via lightweight delta watermark queries on `receipts` (< 2 KB).
  * Preserves full blob retrieval for cold starts (when cache is unhydrated), day rollover, or explicit user pull-to-refresh (`forceUncached = true`).

### 5. Accurate Caller Stack-Trace Unwrapping in Profiler
* **Filter Minified Interceptor Frames (`DataUsageTracker.kt`):**
  * Enhanced `captureCallerTag()` to unwrap minified OkHttp interceptor frames (`*.intercept`, `*l.intercept*`, `okhttp3.*`, `okio.*`, `CountingResponseBody`), resolving true calling repository methods and line numbers in profiler reports.

## Version 2.7.7 (2026-11-19)

### 1. In-App 60-Second Network & Realtime Diagnostic Profiler
* **Live 60-Second Trace Session (`DataUsageTracker.kt` & `DataUsageMonitorDialog.kt`):**
  * Built a reactive in-app network profiler accessible directly from `DataUsageMonitorDialog`.
  * Added StateFlow metrics (`isTraceActive`, `traceCountdown`, `traceElapsedSeconds`, `traceTotalBytes`, `traceTotalHits`, `traceStatsList`) profiling all HTTP requests and Phoenix Channels WebSocket frames over a 60-second window.
  * Added **`▶ Run 60s Trace`** / **`⏹ Stop Trace (${countdown}s)`** button with live pulsing countdown status indicator.
  * Added **`📋 Copy Report`** button copying a structured Markdown diagnostic summary to clipboard with Android Toast feedback.
* **Top Callers & Queries Breakdown:**
  * Categorizes each profiled hit with HTTP/WebSocket method badges (`GET`, `POST`, `PATCH`, `DELETE`, `WS_RECV`, `WS_SEND`).
  * Shows hit count pills (`3x`), total data transferred, and average payload size per hit (`• avg 1.4 KB`).
  * Monospace code chips display exact query parameters (`?select=id,text&limit=50`, `table=customer_chat_meta`, etc.).

### 2. Stack-Trace Call-Site Attribution & Query Parameter Logging
* **Automatic Stack-Trace Caller Identification (`captureCallerTag` in `DataUsageTracker.kt`):**
  * Traverses `Thread.currentThread().stackTrace` past OkHttp internals and internal interceptors (`createUpsertDedupeInterceptor`, `createConditionalCacheInterceptor`, `CountingResponseBody`) to isolate the exact business logic caller function and line number in `com.lokalex.rider.*` (e.g., `ChatRepository.syncDeltaMessages:412`, `LokalexRepository.fetchRecentReceipts:1520`).
  * Captures full query strings (`request.url.query`) and HTTP methods across all network requests.
* **WebSocket Frame Attribution (`LokalexForegroundService.kt`):**
  * Explicitly passes caller tags (`onMessage:320`, `subscribeToTable:381`, `startWsHeartbeat:405`), methods (`WS_RECV`, `WS_SEND`), and query parameters (`table=$table`, `topic=phoenix`) to `recordTraffic`.

### 3. Root Cause Resolution for Duplicate Realtime Byte Counting
* **Elimination of Phantom Overhead Spikes (`DataUsageTracker.kt`):**
  * Discovered that `sampleLiveTrafficStats()` was sampling kernel socket deltas and synthesizing duplicate `"Realtime ($activeInfo)"` records under `"system"` while `LokalexForegroundService.onMessage` was measuring and logging the same WebSocket frames under `"chats"` or `"rotations"`.
  * Implemented a rolling credit/debit balance against Android kernel `TrafficStats` so in-flight application frames absorb socket deltas without timing gaps.
  * Residual OS-level network overhead is now strictly labeled as `"Network & TLS Overhead"` (never `"Realtime (...)`).
  * Automated cleanup in `loadRecords()` and `saveRecords()` permanently purges legacy duplicate `"Realtime ("` entries from local disk storage.
* **Accurate Disk Cache Hit Detection:**
  * Fixed cache hit validation (`(response.cacheResponse != null && response.networkResponse == null) || response.header("X-Lokalex-Cache") == "HIT-DISK"`) so in-memory/mock responses in tests and profiling are tracked accurately without false zero-byte skips.

## Version 2.7.6 (2026-11-19)

### 1. Elimination of Roster & Logins Bandwidth Drain
* **Realtime WebSocket In-Memory Updates (`RosterAndShiftRepository.kt` & `LokalexForegroundService.kt`):**
  * Handled `INSERT`, `UPDATE`, and `DELETE` events for `roster` and `logins` directly in-memory via `applyRealtimeRosterUpdate` and `applyRealtimeLoginUpdate` without triggering expensive full-table REST re-fetches.
  * Persists updated states to disk snapshots (`filesDir/roster_cache.json` and `filesDir/logins_today_cache.json`) instantly.
* **Strict Suppression of Background Polling (`LokalexRepository.kt` & `RosterAndShiftRepository.kt`):**
  * Suppressed periodic roster polling ticks while the Phoenix Channels WebSocket is healthy (`if (!isWsActive) refreshRoster(...)`), cutting data usage to zero bytes during active WebSocket connections.
  * Added PostgREST watermark delta sync for `roster` (`or=(data->>lastUpdated.gt.$max,data->>updatedAt.gt.$max)&select=id,data&limit=50`) returning 0 payload bytes when unchanged.
* **Strict Manila Date Filtering for Logins (`RosterAndShiftRepository.kt`):**
  * Filtered Supabase `logins` queries strictly to today's date in `Asia/Manila` (`select=id,data&or=(id.like.${todayDate}*,data->>date.eq.${todayDate})&limit=50`).
  * Completely eliminated the un-filtered 50-row historical fallback query that previously downloaded 54.8 KB of past login records whenever today's logins returned empty.
* **Targeted Shift Mutations & Zero-Byte Optimistic Updates (`RosterAndShiftRepository.kt`):**
  * Narrowed `updateRosterFields` queries to targeted id and name parameters (`limit=5`) and removed the 100-row `getAllReq` fallback query.
  * Implemented `applyLocalRosterUpdate` applying shift status changes in-memory with zero network overhead.
  * Sanitized `Rider.photoUrl` to permanently strip `data:image` and `data:` base64 URIs.

### 2. 100% Dynamic Starting Hubs & Main Hub Resolution
* **Dynamic Hub & Branch Derivation (`DirectoryDialog.kt`, `CartReceiptScreen.kt`, `LokalexRepository.kt`):**
  * Removed all hardcoded town and branch names. Starting hubs are built dynamically from loaded Supabase `rates` and `settings` records.
  * Dynamically resolves the active Main Hub from Supabase `settings["mainHub"]`, displaying `(Main Hub)` for the primary hub and `<Hub> Branch` for all other branches.
  * Added direct Admin quick-access gear pill opening `AdminMainHubDialog` to configure the main hub in Supabase with `Prefer: return=minimal`.

### 3. Clickable + Type-to-Suggest Cascading Location Dropdowns
* **Material 3 ExposedDropdownMenuBox (`DirectoryDialog.kt`):**
  * Converted Starting Hub, Destination Region, Destination Municipality / City, and Destination Barangay / District into searchable dropdowns in Add/Edit Rate Entry modals.
  * Equipped with trailing dropdown chevrons (`▼`) for 1-tap browsing and clear (`✕`) buttons.
  * Instant type-to-suggest filtering backed 100% by live Supabase records with zero external PSA PSGC API calls and zero hardcoded town lists.

## Version 2.7.5 (2026-11-19)

### 1. Atomic Done Persistence & Elimination of Done -> Inbox Snapback
* **Completion Order & In-Memory Done Persistence (`ChatRepository.kt` & `RosterAndShiftRepository.kt`):**
  * Eliminated the race condition where marking a customer Done moved the thread to `Done` briefly and then snapped back to `Inbox` when the End-Chat auto-message fired.
  * In `markCustomerDone`, immediately activates a 15-second `recentlyCompletedGuard[canonicalCustId]` and optimistically commits `folder = "done"`, `status = "completed"`, `cateredBy = ""`, and completion timestamps across all matching alias entries in `_chatList`—guaranteeing 0 UI flicker.
  * Resets customer cart drafts and purges active catering entries from `ActiveCateringLocalCache` before dispatching the farewell message.

### 2. Final Supabase Persistence Ordered After Farewell Dispatch
* **Strict Post-Dispatch PATCH Ordering (`ChatRepository.kt`):**
  * `sendEndChatAutoMessageIfEnabled(...)` dispatches outbound farewell messages **before** sending the final `PATCH /rest/v1/customer_chat_meta`.
  * Even if the worker or outbound message temporarily touches `last_message` or metadata, the subsequent `PATCH` (`Prefer: return=minimal`) authoritatively writes `folder = "done"`, `status = "completed"`, `catered_by = null`, `is_done = true` as the final persisted Supabase state.

### 3. Outgoing Message & Stale Delta Protection for Done Threads
* **Zero Outbound Reopen Policy (`ChatRepository.kt`):**
  * Stale inbound deltas and outgoing Page/rider messages (including the farewell auto-reply) are strictly prohibited from reopening Done threads to Inbox across all sync handlers (`parseSupabaseChats`, `maybeAutoReleaseDoneThread`, `fetchMessagesSb`, `fetchRecentGlobalMessages`, `forceMessageUpdate`, and `buildMetaUpdatesWithAutoRelease`).
  * While within the 15-second `recentlyCompletedGuard` window, in-flight delta rows that still report older pre-completion folders (`catering` or `inbox`) are ignored and forced to `done`.
  * Threads can now only be reopened to `Inbox` by genuine inbound customer messages (`!isFromPage && !isOutgoing && !isRider`) with timestamps strictly newer than the thread's completion timestamp.

## Version 2.7.4 (2026-11-19)

### 1. Zero-Drain Delta Watermark Sync for Customer Chats & Chats Meta
* **Delta-Only Watermark Sync for `/rest/v1/customer_chats` (`ChatRepository.kt` & `ChatMessageLocalCache.kt`):**
  * Eliminated the **906.0 KB/min** chat wire drain by persisting `max_chat_timestamp` in local SQLite/SharedPreferences watermarks and querying strictly new messages (`timestamp=gt.<maxChatTimestamp>&order=timestamp.asc&limit=100`).
  * Yields empty response payloads (`[]` = 2 bytes) when no new customer messages exist, cutting chat polling data usage down to **< 5 KB**.
  * Added reverse pagination via `fetchOlderMessagesForRoom` (`timestamp=lt.<oldestCachedTs>&order=timestamp.desc`) loaded strictly on-demand when a rider scrolls up in a conversation.
* **Active-Folder Filtering & Delta Sync on `/rest/v1/customer_chat_meta` (`ChatRepository.kt` & `ChatFeedScreen.kt`):**
  * Slashed metadata wire traffic from **238.7 KB/min down to < 3 KB** by tracking `max_meta_updated_at` and routing routine polls to `refreshChatsDelta`.
  * Appended `&data->>folder=neq.done` on cold start and full refreshes so thousands of archived Done threads are never downloaded during startup.
  * Added lazy-loaded `fetchDoneChats(limit = 100)` triggered on-demand only when the rider taps the **Done** tab in `ChatThreadListPane.kt` / `ChatFeedScreen.kt`.

### 2. Today-Only + Delta Watermark Sync for Receipts with Offline Cache
* **Calendar Day Scoping & Delta Querying (`LokalexRepository.kt`):**
  * Restricted routine receipt polling strictly to today's date in `Asia/Manila` (`data->>date=eq.<today>`) combined with delta watermark filtering (`created_at=gt.<maxCreatedAt>&order=created_at.asc`), cutting receipt wire usage from **191.7 KB/min to < 2 KB**.
  * Bounded historical date range queries in `fetchPerformancePeriodDataset` (`data->>date=gte.<start>&data->>date=lte.<end>`), bypassing historical fetches entirely when the requested period is strictly today.
* **Instant Offline Disk Cache Hydration (`LokalexRepository.kt`):**
  * Persists today's receipts to `config_cache/receipts_today.json` on sync and hydrates them instantly on cold boot, rendering today's gross and receipts with **0 network bytes**.

### 3. Realtime WebSocket Health Coordination & Polling Back-Off
* **Intelligent Polling Back-Off (`LokalexForegroundService.kt`, `LokalexRepository.kt`, `ChatFeedScreen.kt`):**
  * Exposed `isWebSocketHealthy` companion state indicating active Phoenix Channels streaming on `customer_chats`, `customer_chat_meta`, and `roster`.
  * Backed off foreground REST polling loops (`liveSyncJob` and `ChatFeedScreen.kt`) from aggressive 8s ticks to 20s–30s safety net intervals during active WebSocket connections, eliminating duplicate event traffic and battery drain.

### 4. 100% Dynamic Directory Records from Live Supabase Records
* **Dynamic Municipality, Store & Category Derivation (`DirectoryDialog.kt`, `CartReceiptScreen.kt`, `LokalexRepository.kt`):**
  * Eliminated all hardcoded town and store lists across the app.
  * Dynamically extracts and merges active municipalities and categories from live `customer_directory`, `store_directory`, `rates`, and `settings["serviceMunicipalities"]` records with full custom text input support.

### 5. Strict Catering-Gated Farewell Message Guard
* **Active Catering Verification (`ChatRepository.kt` & `RosterAndShiftRepository.kt`):**
  * Gated `sendEndChatAutoMessageIfEnabled` in `markCustomerDone` strictly on active prior catering state (`inActiveCateredList`, `folder == catering`, or `status == catering`).
  * Ensures moving non-catering threads (e.g. from `Inbox`, `Scheduled`, `Store`, or `Applicant`) to `Done` never fires automated farewell messages.

## Version 2.7.3 (2026-11-19)

### 1. 100% Manual App Update Checking with Zero Background/Startup Data Usage
* **Elimination of All Automatic/Background Update Polls (`MainScreen.kt`, `ApkUpdateDownloader.kt`):**
  * Completely removed automatic silent update checking, startup delays, and continuous 30-minute background polling loops in `MainScreen.kt`.
  * Startup now only checks local disk (`restoreCachedUpdateIfValid`) to verify if a previously downloaded update already exists on disk—consuming **0 bytes** of mobile network traffic.
* **Conditional HTTP ETag (`If-None-Match`) Update Caching (`ApkUpdateDownloader.kt`):**
  * Configured persistent `If-None-Match` conditional requests on Supabase `app_releases`, `settings?id=eq.app_releases`, and GitHub OTA `version.json`.
  * Returns HTTP `304 Not Modified` (`0 payload bytes`) whenever releases are unchanged, preventing repeated full downloads on manual taps.
  * Explicitly disabled silent background APK auto-downloads; APK files are downloaded exclusively when the rider taps **`Download & Install`**.
* **Interactive Main Menu Update Action & Real-Time Feedback (`LokalexMenuDialog.kt` & `LokalexSubMenuDialogs.kt`):**
  * Tapping "Check App Update" displays an immediate spinner with `"Checking for updates..."` feedback.
  * Shows instant toast notifications: `"✅ App is up to date (v2.7.3)"` or automatically routes to `AppUpdateDialog` with the changelog and download action when a new release is detected.
* **Network Interceptor Telemetry Labeling (`DataUsageTracker.kt`):**
  * Explicitly labels update traffic as `"App Update Check"` and `"App Update Download"` under the `"updates"` category, ensuring accurate network accounting with zero misattribution to `"System & Auth Configuration"`.

### 2. Canonical Today's Gross Sync Across Rotations & Status Dock
* **Unified Canonical Gross Calculation (`LokalexRepository.kt`, `CommissionScreen.kt`):**
  * Extracted the single source of truth for rider gross calculation (`calculateTodayRiderGrossMap`) in `LokalexRepository.kt`.
  * Guarantees strict date filtering to today in `Asia/Manila` (`yyyy-MM-dd`), excludes voided/deleted/penalty receipts, deduplicates receipts within 5 minutes, and resolves rider identities across ID, normalized name, and first name.
* **Exact Parity Between Rotations Tab, Bottom Status Dock & Commission Screen (`RotationsScreen.kt`, `MainScreen.kt`, `LokalexStatusDock.kt`):**
  * Eliminated inflated gross figures on rider pills in the Rotations tab and bottom dock (`Gross: ₱...`), ensuring 100% parity with `CommissionScreen.kt`.

## Version 2.7.2 (2026-11-19)

### 1. Messenger Like (`👍`) Zero-Bandwidth Native Emoji Bubble & Compact Sticker Display
* **Zero-Bandwidth Like Sticker Rendering (`ChatMeta.kt`, `ChatRepository.kt`, `ChatMessageLocalCache.kt`, `ChatRoomComponents.kt`):**
  * Automatically detects Facebook Messenger quick Like/thumbs-up stickers (`sticker_id` `369239263222822`, `369239343222814`, `369239383222810` or CDN image URLs) and renders them directly as native text emojis (`👍` at `28.sp`).
  * Completely bypasses Coil image fetching, HTTP wire transfers, SQLite thumbnail storage, and the `⬇ SHD` download button badge—saving mobile bandwidth every time a customer or rider taps the quick Like button.
* **Compact Messenger Sticker Display (`ChatRoomComponents.kt` & `ChatConversationPane.kt`):**
  * Renders non-Like Facebook stickers in a clean, compact `64.dp` tile with `ContentScale.Fit` and transparent background, eliminating full-width photo wrappers and disabling the SHD badge.
  * Formats quoted and composer reply snippets as `"👍"` for Like stickers and `"🏷️ Sticker"` for other stickers.

### 2. Centralized End-Chat Auto-Message Dispatch Across All Completion Paths
* **Shared Farewell Pipeline (`ChatRepository.kt`, `RosterAndShiftRepository.kt`, `RotationsScreen.kt`, `StatusActionDialogs.kt`):**
  * Centralized `sendEndChatAutoMessageIfEnabled` directly inside the atomic customer-completion flow (`markCustomerDone`).
  * Seamlessly dispatches closing auto-messages regardless of whether completion is triggered from the chat header, `RotationsScreen`, or the `Available` status dock.
  * Enforced session-scoped repeat-customer idempotency keys (`${canonicalCustId}_${sessionStartedAt}`) with 15-second in-flight locks to prevent message dropouts or duplicate spam on returning customers.

### 3. Comprehensive Network Telemetry & Instrumented Data Tracking
* **Instrumented Coil & Real-time Overhead Tracking (`DataUsageTracker.kt`, `DataUsageMonitorDialog.kt`):**
  * Wrapped all Coil image loaders, avatar preloading, and Supabase Realtime WebSocket traffic into the primary `DataUsageTracker` network interceptor.
  * Provided real-time endpoint breakdowns and eliminated uninstrumented "Realtime / Media Overhead" discrepancies in `DataUsageMonitorDialog`.

## Version 2.7.1 (2026-11-19)

### 1. Two-Row Non-Overlapping Chat Room Header Layout & Restored Customer Info Pill
* **Permanently Restored Customer Info Pill (`ChatConversationPane.kt` & `ChatFeedScreen.kt`):**
  * Customer name and color-coded **`info`** pill are now permanently rendered on the top row of the chat header across all chat folders (`Catering`, `Inbox`, `Scheduled`, `Done`, `Applicant`, `Stores`), never hidden by a folder check or squeezed off-screen by action buttons.
  * Preserved live Google Maps registration color coding: **Green (`#22C55E`)** when a valid Google Maps link is registered in `ChatMeta` or in-memory customer directory records, and **Blue (`#3B82F6`)** when unregistered, with instant click-to-preview without extra network calls.
* **Two-Row Non-Overlapping Header Architecture (`ChatConversationPane.kt`):**
  * **Top Row:** Customer Avatar + Name (with flexible fill and ellipsis) + `info` pill button on the left, paired with `↻ Refresh` and `☰ Menu` action buttons on the right.
  * **Second Row (Compact Action Strip):** Customer subtitle / real-time typing indicators on the left, paired with non-wrapping `🔒 Lock` / `🔓 Unlock` and `🤝 Request Catch` / `🚨 Catch Pending (Cancel)` / `🚨 Catch Customer` action pills on the right during active catering sessions.
* **140.8 KB Startup Download Elimination & 0-Byte Disk Hydration (`LokalexRepository.kt`, `RosterAndShiftRepository.kt`, `DataUsageMonitorDialog.kt`):**
  * Excluded massive 113.5 KB `appErrorLogs` (restricted to `id=eq.facebookApis`) and 33.5 KB `shiftHistory` (filtered via `id=neq.shiftHistory`) blobs from routine startup sync.
  * Implemented zero-byte local disk hydration on startup and PostgREST JSON delta sync (`data->>updatedAt=gt.<maxSettingsUpdatedAt>`).
  * Added exact normalized sub-endpoint breakdown inside `DataUsageMonitorDialog` and throttled directory updates with 15-minute intervals.

## Version 2.7.0 (2026-11-19)

### 1. Drastic Mobile Data Reduction & OkHttp Conditional Caching
* **OkHttp HTTP Disk Cache & `If-None-Match` / ETag Conditional Revalidation (`LokalexRepository.kt`, `DataUsageTracker.kt`):**
  * Integrated a 10 MB persistent OkHttp disk cache (`cacheDir/supabase_http_cache`) and a conditional cache interceptor for Supabase PostgREST endpoints (`settings`, `admin_settings`, `riders`, `store_directory`, `directory`, `rates`, `app_releases`, `logins`, `rider_dayoffs`, `store_accounts`, `shared_quick_replies`).
  * When Supabase data is unchanged, requests return `304 Not Modified` with 0 body bytes over the wire. `DataUsageTracker` now accurately tracks wire bytes (0 bytes for disk hits, ~300 bytes headers for 304s), cutting idle mobile data usage by over 95%.
* **5-Minute Config TTLs & Deduplicated Operations Sync Loop (`LokalexRepository.kt`, `RosterAndShiftRepository.kt`, `MainScreen.kt`, `LokalexForegroundService.kt`):**
  * Enforced a 5-minute background cache TTL on all static configuration tables (`settings`, `admin_settings`, `directory`, `store_accounts`, `shared_quick_replies`, `advanced_orders`, `riders`, `rider_dayoffs`, and `shiftHistory`).
  * In `refreshRoster()`, routine live ticks now only query `roster` and today's `logins` (with reduced limit 50). Full config is only fetched every 5 minutes or on explicit refresh.
  * Replaced duplicate foreground polling in `MainScreen` with a single unified `startLiveOperationsSync` loop in `LokalexRepository` featuring adaptive foreground (8–10s) and background (25–30s) throttling and incremental delta chat sync (`updated_at=gt.<cursor>`).
* **Column Projections & Limit Reductions (`LokalexRepository.kt`, `ApkUpdateDownloader.kt`, `ChatRepository.kt`):**
  * Replaced `select=*` on `app_releases` with explicit columns `id,version_code,version_name,apk_url,changelog,created_at&limit=5`.
  * Lowered routine query bounds on `customer_chat_meta` (from 500 to 80) and `receipts` (from 200 to 80).

### 2. Catch Customer (Order Handoff / SOS Reassignment) Workflow
* **Atomic Order Reassignment & Fleet Notification (`RosterAndShiftRepository.kt`, `ChatRepository.kt`, `ActiveCateringLocalCache.kt`, `ChatAlertNotifier.kt`):**
  * Riders can tap **Catch Customer** on active orders to request SOS reassignment with pre-set reasons (`Flat tire`, `Emergency`, `Breakdown`, etc.).
  * Other available riders receive an immediate high-priority audio alert, notification banner, and an **SOS Catch Handoff** action card in their chat feed and rotations view.
  * Enforced atomic claim guards on Supabase (`catch_requested = false, catered_by_rider_id = <claimer>`) and local cache to prevent race conditions when multiple riders tap Catch simultaneously.
  * Preserved customer cart wizard draft data during reassignment so items and calculated fees are seamlessly transferred to the new catering rider.

### 3. Dynamic 33% Income Tiers & Full Booking Limits Enforcement
* **Automated Lineup Gross Income Tiers (`AdminSettingsDialogs.kt`, `RosterAndShiftRepository.kt`, `RotationsScreen.kt`):**
  * Implemented automated 33% gross fee ranking when `autoEnabled` is active: lowest-earning 33% of riders can cater up to 4 concurrent bookings, middle 33% up to 2, and top 33% max 1 booking.
  * Fixed `bookingLimits` configuration key serialization and immediate client-side limits re-calculation.
  * Added visual `FULL BOOK` status indicators on rider rotation cards and instant dialog enforcement.

### 4. Full Admin Privileges for Inspector Role
* **Role Unification (`isAdminOrInspector` across all screens & dialogs):**
  * Granted complete Admin visibility, configuration dialogs, lineup management, and 100% gross commission viewing to users with the `Inspector` role.

## Version 2.6.7 (2026-11-19)

### 1. Weighted Rider Performance Tracker (`15% / 15% / 35% / 35%`) & Single `OVERALL TOP 1` Champion Card
* **Weighted Overall Scoring Engine (`AdminSettingsDialogs.kt`, `LokalexRepository.kt`, `RosterAndShiftRepository.kt`):**
  * Computed each rider's **Weighted Overall Performance Score (`0.0% – 100.0%`)** using an objective 4-pillar formula: **`15%` Attendance Days + `15%` Time Catered + `35%` Gross Income + `35%` Number of Catered**.
  * Replaced the 4 separate spotlight cards with **one prominent `OVERALL TOP 1` champion card** showing the #1 rider, overall weighted `%` badge (e.g. `94.5%`), and 4 clean breakdown metric tiles (`Gross Income`, `Catered`, `Time Catered`, `Attendance`).
  * Ranked the **Rider Leaderboard** by **Overall Score** by default, with each rider row displaying their overall weighted `%` badge alongside their breakdown metrics.
* **Accurate Multi-Day Period Analytics (`LokalexRepository.kt`, `RosterAndShiftRepository.kt`):**
  * **Attendance Days:** Aggregated unique calendar dates (`yyyy-MM-dd` in `Asia/Manila`) across Supabase `logins`, `settings?id=eq.shiftHistory`, and live roster, properly tracking multi-day attendance across Weekly and Monthly periods without collapsing into `1 days`.
  * **Time Catered (`Xh Ym`):** Accurately calculated total active catering duration by summing `(completedAt - startedAt)` across all non-voided completed orders (with a sensible 10-minute floor for completed deliveries missing legacy start timestamps), plus live elapsed duration for currently active deliveries.
  * **Catered Count & Gross Income:** Deduplicated non-voided completed orders matching by `riderId` OR normalized `riderName` across `catered`, `catered_history`, `receipts`, and live in-memory receipts.
* **Responsive Layout & Non-Wrapping Financial Displays (`AdminSettingsDialogs.kt`):**
  * Implemented a horizontally scrollable **`SORT BY:`** chip bar (`Overall`, `Income`, `Catered`, `Time`, `Attendance`) with single-line labels so sorting controls never squish vertically.
  * Applied flexible weight to the rider column and locked `maxLines = 1, softWrap = false` on `₱...` amounts and `"Total Income"` labels so currency figures never wrap mid-number.

## Version 2.6.6 (2026-11-18)

### 1. Canonical Store Menu Count Parity, Local Disk Cache (`filesDir/store_menus`), Instant Deletion & Fast Direct-URL Sending
* **Fixed `View Menu (N)` vs Grid Photo Count Mismatch (`LokalexRepository.kt`, `DirectoryDialog.kt`, `LokalexSubMenuDialogs.kt`):**
  * Added `menuUrls: List<String>` to `DirectoryRecord` and introduced the single shared canonical helper `getResolvedStoreMenuUrls(store)` strictly scoped to each exact store record (never merging sibling branches like `"Chowking"` vs `"Chowking Camiling"` or trusting stale `storeMenuMeta.pageCount`), guaranteeing 100% count parity between the Store Directory card badge and the Store Menu Grid Manager.
* **Persistent Local Disk Cache for Local-First Viewing & Sending (`MediaUploadRepository.kt`, `LokalexSubMenuDialogs.kt`, `ChatRepository.kt`):**
  * Added persistent local disk caching under `filesDir/store_menus/<sanitizedStoreKey>/` mapped via `SharedPreferences("store_menu_local_cache")`. Store menu photos are automatically pre-cached on fetch, View Menu, and `+ Add Photos` uploads so menu grids open instantaneously from disk with zero bandwidth.
  * When sending a store's menu, hosted `https://` URLs are now dispatched directly to `/api/send-reply` (using the local cached `File` for instant chat bubble preview, eliminating redundant download + re-upload round-trips) with `250ms` Messenger order pacing and live `1/N picture sent` progress updates.
* **Instant `< 50ms` Optimistic Menu Photo Deletion (`LokalexSubMenuDialogs.kt`, `MediaUploadRepository.kt`, `LokalexRepository.kt`):**
  * Single-photo delete and batch **`Delete Selected (N)`** immediately remove photos from the grid, local disk cache, and Directory badge count in `< 50ms` with no blocking spinner, then persist via a single Supabase `PATCH` and concurrent parallel (`async` / `awaitAll`) Supabase Storage deletions in the background.

### 2. Real-Time Auto-Updating Front-Page Data Monitoring Pill
* **Live Reactive `DataUsageTracker.liveBytesFlow` (`DataUsageTracker.kt`, `MainScreen.kt`, `DataUsageMonitorDialog.kt`):**
  * Added `liveBytesFlow: StateFlow<Long>` updating immediately on every recorded request plus a lightweight 2-second foreground `TrafficStats` UID sampler (`getUidRxBytes + getUidTxBytes`, falling back cleanly to OkHttp totals if `TrafficStats.UNSUPPORTED`) so the top header `KB` / `MB` pill updates continuously in real time without tapping.

### 3. Automatic Background APK Download + "Install Now / Later" Prompt + Update Page Installer
* **Silent Background APK Lifecycle (`ApkUpdateDownloader.kt`, `ChatAlertNotifier.kt`, `MainActivity.kt`, `MainScreen.kt`, `LokalexSubMenuDialogs.kt`):**
  * Added singleton `ApkUpdateState` (`Idle`, `Downloading`, `ReadyToInstall`, `Error`) persisted in `SharedPreferences` across restarts, checking Supabase `app_releases` (plus GitHub OTA manifest) and downloading newer APKs silently on `Dispatchers.IO` into `ExternalFilesDir(DIRECTORY_DOWNLOADS)/lokalex_v<version>.apk`.
  * Fires a high-priority **"Update Ready: Lokalex v&lt;version&gt;"** local notification and non-nagging **`Install Now`** / **`Later`** dialog when ready, plus live download progress and a prominent **`Install Update (v<version>)`** button at the top of both the Updates and Change Log dialogs for instant installation anytime without re-downloading.

### 4. Strict `Catering` Tab Reconciliation & Flicker-Free Thread List
* **Eliminated Ghost/Stale Threads & Substring Hijacking (`RosterAndShiftRepository.kt`, `ChatRepository.kt`, `LokalexRepository.kt`, `ChatFeedScreen.kt`, `ChatThreadListPane.kt`):**
  * Replaced substring `.contains()` matching in `findActiveCateredOwner` with strict canonical customer matching, added 10-second claim grace tracking, mapped orphaned `folder = "catering"` rows to `done` with 5-minute debounced async Supabase metadata cleanup, cleared all 6 `catered_by*` keys across alias rows on `Done`/`Void`/`End Shift`/`Reopen`, suppressed placeholder `"Customer fb_..."` ghost cards, preserved `selectedChat` across background polls, and keyed `LazyColumn` items by `canonicalCustomerKey`.

## Version 2.6.5 (2026-11-18)

### 1. Full-Featured Messenger-Style HD Photo Editor (`LokalexPhotoEditorDialog.kt`)
* **Locked `HD On` Full-Resolution Pipeline (`LokalexPhotoEditorDialog.kt`, `ChatFeedScreen.kt`, `ChatRoomComponents.kt`):**
  * Built a full-screen Compose photo editor (excluding any AI auto-enhance tool) featuring a permanently active **`HD On`** pill that exports full-resolution composited bitmaps at `95%` JPEG quality directly to chat or Gallery.
  * **6-Tool Vertical Rail:**
    * **`Aa` Text Layers:** Inline keyboard editor, tap-to-re-edit, 4 fonts (`Classic`, `Bold`, `Mono`, `Serif`), `Left`/`Center`/`Right` alignment, `No BG` / `Solid Pill` / `Soft Pill` backgrounds, color swatches, 1-finger drag + 2-finger pinch/rotate, and drag-to-Trash deletion.
    * **Delivery Callout Badges & Stickers:** Movable, pinch-zoomable, rotatable badges (`📍 Pin`, `✅ Paid`, `📦 Package`, `🏍️ Rider`, `⚠️ Note`, `💵 COD`, `🏪 Store`, `📞 Call`) and emojis.
    * **Draw & Markup Toolkit:** Smooth Paint Brush, directional **`⇄ Arrow`** brush with automatic arrowheads, Emoji Brush, stroke Eraser, size slider, and step-by-step Undo.
    * **Crop & Rotate:** Interactive 4-corner draggable crop box with rule-of-thirds grid, aspect presets (`Original`, `Square`, `2:3`, `3:4`, `9:16`), and **`Rotate 90°`**.
    * **Image Adjustments:** Live `ColorMatrix` preview and full-resolution export for **Brightness**, **Contrast**, **Saturation**, and **Temperature** (`-100` to `+100`).
    * **Save HD (`↓`):** Saves composited HD bitmap directly to `Pictures/Lokalex` via `MediaStore`.
  * Wired directly into the Photo Viewer **`Edit Image`** button, Camera capture preview, and Gallery pre-send attachment preview.

### 2. Store Directory `View Menu` Grid Manager & Background Menu Dispatch
* **Store Directory `View Menu` & Multi-Select Grid (`DirectoryDialog.kt`, `LokalexSubMenuDialogs.kt`):**
  * Added a **`View Menu`** button in a responsive `FlowRow` on each store card opening `StoreMenuGridManagerDialog` (2-column `LazyVerticalGrid`, **`+ Add Photos`** multi-image upload, per-tile single delete, and `Select` / long-press multi-select batch **`Delete Selected (N)`** persisted to Supabase).
* **Instant Dismissal & Live `X/Y picture sent` Progress Banner (`ChatRepository.kt`, `LokalexRepository.kt`, `ChatFeedScreen.kt`, `DirectoryDialog.kt`, `ChatConversationPane.kt`):**
  * Tapping **`Send Menu`** now closes the dialog immediately and dispatches all menu images sequentially on a background `SupervisorJob` scope, showing a live `"Sending <StoreName> menu: X/Y picture(s) sent..."` banner with progress bar above the chat composer and auto-hiding 2.5 seconds after completion.

### 3. Dual-Badge `Rotations` Top Tab, Green/Blue Maps `info` Pill & Cart Draft Reset Fix
* **Dual-Badge `Rotations` Tab & Full-Height Catering List (`LokalexTabBar.kt`, `MainScreen.kt`, `ChatFeedScreen.kt`):**
  * Removed the rider availability strip from inside the `Catering` chat folder and rendered both the rider's personal queue badge (`#1`, `#2`, `#Catering`, `#Break`) and the color-coded **`available / catering / break`** count pill (`#22C55E` green / `#F59E0B` gold-orange / `#3B82F6` blue) cleanly inside the top **`Rotations`** tab.
* **Green / Blue Google Maps Registration Status on Header `info` Pill (`ChatMeta.kt`, `ChatRepository.kt`, `LokalexRepository.kt`, `ChatFeedScreen.kt`, `ChatConversationPane.kt`):**
  * Dynamically colored the chat header **`info`** pill **Green (`#22C55E`)** when the customer has a registered Google Maps link in `ChatMeta` or the Customer Directory, and **Blue (`#3B82F6`)** when none is registered.
* **Fixed Stale Cart Items Persisting Across Repeat Orders (`CartReceiptModelsAndRenderer.kt`, `CartReceiptScreen.kt`, `LokalexRepository.kt`, `ChatRepository.kt`, `RosterAndShiftRepository.kt`, `RotationsScreen.kt`):**
  * Cleared all canonical cart draft aliases (`rawId`, `fb_`, `id_`, `tid_`, `name_`) and notified `CartWizardDraftPrefs.draftsRevision` on **Done**, **Void**, **End Shift**, and new **Cater** while leaving completed historical receipts intact.

## Version 2.6.4 (2026-11-18)

### 1. Photo Viewer `Download SHD` Action Bar & All-Image Inline `SHD` Pill Badges
* **Photo Viewer Top & Bottom `Download SHD` Controls (`ChatRoomComponents.kt`):**
  * Added a prominent emerald **`Download SHD`** button (with `Icons.Default.Download` and live saving spinner) directly beside the blue **`Edit Image`** button in the Photo Viewer top action bar (`statusBarsPadding()` + responsive non-wrapping layout), plus `navigationBarsPadding()` on the bottom bar so Android gesture navigation bars never clip controls.
  * Enabled one-tap lossless SHD saving to `Pictures/Lokalex` (`"Saved in SHD to Pictures/Lokalex"`) for **all** images opened in the Photo Viewer—both customer-received photos and rider-sent receipts/images.
* **High-Contrast Inline `SHD` Pill Badges (`ChatRoomComponents.kt`, `ChatConversationPane.kt`):**
  * Upgraded inline chat image thumbnails (`ChatPhotoGrid` / `ChatSinglePhotoTile`) to show a visible, high-contrast bottom-end **`SHD` + Download icon** pill badge on both received and sent images so riders can save photos directly from the chat thread without opening the Photo Viewer.

### 2. Complete Chronological In-App Change Log & Supabase `app_releases` Merge
* **Structured Development History (`LokalexSubMenuDialogs.kt`, `app/build.gradle`):**
  * Enabled `BuildConfig` generation and populated `LOKALEX_CHANGELOG_HISTORY` covering every major release milestone from `v2.4.0` through `v2.6.4` (OpenStreetMap `osmdroid`, Supabase + Cloudflare Worker migration, atomic first-booker-wins catering, 0ms message deduplication, SHD image downloader, Store Menu manager, live per-second roster clocks, role-gated Unlimited Break & End-Shift auto-Done, silent keep-alive + battery exemption, inline base64 fallback, and Postgres `21000` batch upsert deduplication).
* **Remote `app_releases` Merge & Admin Publisher (`LokalexRepository.kt`, `LokalexSubMenuDialogs.kt`, `MainScreen.kt`):**
  * Added `fetchRemoteAppReleases()`, `parseChangelogBullets(...)`, `mergeChangelogEntries(...)`, and `publishAppReleaseNote(...)` so remote notes (newline bullets, markdown lists, or JSON arrays) merge cleanly by `versionName` without ever letting an empty remote changelog blank out local release notes.
  * Upgraded `ReleaseNotesDialog` into a polished version timeline with `INSTALLED` / `LATEST` badges, categorized `New` / `Fixed` / `Improved` tags, and an inline Admin **`Publish`** editor.

## Version 2.6.3 (2026-11-18)

### 1. Lossless SHD Image Downloading for Received Chat Photos
* **Original Full-Resolution `MediaStore` Downloader (`MediaUploadRepository.kt`, `LokalexRepository.kt`):**
  * Added `downloadImageShdToGallery` streaming original bytes directly over OkHttp on `Dispatchers.IO` with zero bitmap downscaling or JPEG re-compression, preserving 100% original resolution and sharpness (unwrapping Supabase `/render/image/public/` transforms while keeping signed `fbcdn.net` tokens intact).
  * Saves directly into `Pictures/Lokalex` via `MediaStore.Images.Media.EXTERNAL_CONTENT_URI` (`IS_PENDING` handling on Android 10+) so Gallery and Google Photos index saved payment receipts and ID photos immediately.
* **Download SHD UI Controls (`ChatRoomComponents.kt`, `ChatConversationPane.kt`, `ChatFeedScreen.kt`):**
  * Added a subtle circular **Download / SHD** corner badge button on received customer image bubbles and a prominent **`Download SHD`** button inside the full-screen photo lightbox/viewer with loading spinner and `"Saved in SHD to Pictures/Lokalex"` confirmation toast.

### 2. Automatic `< 2 MB` Inline Image Fallback & Postgres `21000` Upsert Deduplication
* **Zero-Block Image Relay on Storage Bucket Failures (`MediaUploadRepository.kt`):**
  * When all probed Supabase Storage bucket candidates (`chat-media`, `receipts`, `uploads`, `media`) fail with `NoSuchBucket` or HTTP `400`/`404` on an image or receipt (`mime.startsWith("image/")`), images under `2 MB` now automatically return a `data:$mime;base64,...` URI (compressing larger images cleanly) so `/api/send-reply` delivers directly to Meta Graph API without aborting with `Storage HTTP 400`.
* **Pre-Flight PostgREST Batch Upsert Deduplication (`LokalexRepository.kt`, `ChatRepository.kt`, `RosterAndShiftRepository.kt`):**
  * Added `LokalexRepository.deduplicateUpsertBatch(items, conflictKey = "id")`, `buildUpsertRequestBody(...)`, and a global OkHttp pre-flight deduplication interceptor (`createUpsertDedupeInterceptor`) that collapses duplicate single or composite conflict keys via `LinkedHashMap` with non-null nested field merging, eliminating PostgreSQL `21000` (`ON CONFLICT DO UPDATE command cannot affect row a second time`) errors.

### 3. Rider-Scoped Catering Alerts & Badges, Read-State Fix, Live Roster Bar & Instant Room Refresh
* **Scoped Catering Sound & Unread Badges (`ChatAlertNotifier.kt`, `LokalexForegroundService.kt`, `LokalexFirebaseMessagingService.kt`, `MainScreen.kt`, `ChatThreadListPane.kt`, `ChatFeedScreen.kt`):**
  * Suppressed incoming message chimes, vibration, and push alerts for threads catered by another rider while preserving alerts for unassigned `Inbox` threads and the current rider's own catered orders.
  * Scoped the top `Chats` orange catering badge, `Catering` tab badge, ongoing notification counter, and thread-card unread dots strictly to the current rider's own unread catered threads.
* **Fixed Read Chats Remaining Marked as Unread (`ChatRepository.kt`, `LokalexRepository.kt`, `ChatFeedScreen.kt`):**
  * Added `activeOpenRoomId`, `localLastReadAtByRoom`, and `applyLocalReadGuard` across `refreshChats` / `refreshChatsDelta`, persisted `unread_count = 0` and `lastReadAt` to both `customer_chat_meta` and `${custId}_metadata`, and cleared unread indicators immediately on frame 1 when opening or viewing a thread.
* **Live `Available` & `Catering` Counts Bar & Instant Open-Room Refresh (`ChatFeedScreen.kt`, `ChatMessageLocalCache.kt`, `ChatConversationPane.kt`):**
  * Added a tappable live `🟢 Available: X` / `🛵 Catering: Y` status bar inside the `Catering` tab linking straight to `Rotations`.
  * Added `ChatMessageLocalCache.roomMessagesFlow` + `fetchMessagesForRoom(forceNetwork = true)` triggered immediately whenever `liveSelectedChat?.lastUpdated` or `lastMessage` changes, with smooth near-bottom auto-scroll.

## Version 2.6.2 (2026-11-18)

### 1. Canonical Customer ID Deduplication & Alias Cleanup on Done/Void
* **Single Canonical Entry per Catered Customer (`ActiveCateringLocalCache.kt`, `RosterAndShiftRepository.kt`, `RotationsScreen.kt`):**
  * Added shared `canonicalCustomerKey`, `extractCustomerIdentityKeys`, `isSameCanonicalCustomer`, `preferHumanDisplayName`, and `preferCanonicalThreadId` normalizers stripping leading `fb_`, `id_`, `cust_`, `room_`, `messenger_`, and `Customer ` prefixes so duplicates like `"Daniella's"`, `"Customer fb_daniellas"`, and `"Customer id_daniellas"` always collapse into one card showing the real human/store name.
  * Prevented creating duplicate `id_`-prefixed rows when an `fb_` or canonical customer record already exists.
* **Complete Alias Purge on Done & Void (`ChatRepository.kt`, `RosterAndShiftRepository.kt`, `RotationsScreen.kt`, `ChatFeedScreen.kt`):**
  * Tapping **Done** or **Void** now cleans up all matching alias rows (`<rawId>`, `fb_<rawId>`, `id_<rawId>`, `cust_<rawId>`, `room_<rawId>`, and normalized customer name) across `customer_chat_meta`, `customer_chats` `_metadata`, and `ActiveCateringLocalCache` so ghost entries never linger.

### 2. Battery Optimization Exemption & Background Push Hardening
* **Disable Battery Optimization Prompt (`AndroidManifest.xml`, `BackgroundPermissionHelper.kt`, `MainActivity.kt`, `MainScreen.kt`):**
  * Added `isBatteryOptimizationIgnored` and `requestIgnoreBatteryOptimizations` (direct package exemption intent with safe fallback to battery optimization settings), surfaced **"Disable Battery Optimization (Unrestricted Background)"** at the top of the startup checklist & banner, and added a non-intrusive delayed launch prompt.
  * Hardened `LokalexFirebaseMessagingService` to immediately post high-priority alerts on `lokalex_chat_alerts_v2` and wake `LokalexForegroundService` via `ContextCompat.startForegroundService`.

### 3. Shift, Break, Booking & Queue Workflow Upgrades
* **Role-Restricted Unlimited Break (`Rider.kt`, `StatusActionDialogs.kt`, `RosterAndShiftRepository.kt`, `MainScreen.kt`, `RotationsScreen.kt`):**
  * Restricted **Unlimited Break** strictly to **Admin** and **Inspector** roles—completely hidden from standard Riders and Team Leaders (`TL`) in the Break dialog and guarded at the repository layer (`resolveEffectiveBreakDuration`).
* **Auto-Mark Active Catered Customers as Done on End Shift (`StatusActionDialogs.kt`, `RosterAndShiftRepository.kt`, `ChatRepository.kt`, `MainScreen.kt`, `RotationsScreen.kt`):**
  * Added an active-customer notice inside `EndShiftConfirmDialog` and automatically executes the full Mark as Done flow for every active customer assigned to the rider before marking their shift `End`.
* **Atomic First-Rider-Wins Booking & Single Outbound Greeting (`ChatRepository.kt`, `ChatFeedScreen.kt`, `MainScreen.kt`):**
  * Added `claimCustomerAtomically` conditional `PATCH` on `customer_chat_meta` (`Prefer: return=representation`) so only the winning rider transitions to `Catering` and sends the automatic greeting; losing riders skip the greeting, sync the winning rider's metadata, and see `"⚠️ Already booked by <Winner>"`.
* **Fixed Catering Status Stuck After Done & Live Per-Second Roster Clocks (`LokalexStatusDock.kt`, `RotationsScreen.kt`, `MainScreen.kt`):**
  * Derived the bottom status dock highlight from `currentStatus` + live `activeCateredCountForRider` so `Catering` never stays stuck after completing the last order, and upgraded Roster catering/break/cooldown timers to live per-second `MM:SS` / `HH:MM:SS` clocks.

### 4. Catered Tab Timelines, Store Menu Editor, 0ms Message Dedupe & Responsive Layouts
* **Distinct Start / Receipt / Done Timestamps + Sort & Filter (`Receipt.kt`, `LokalexRepository.kt`, `CateredCustomersScreen.kt`):**
  * Kept `Start`, `Receipt`, and `Done` timestamps strictly distinct (never collapsing together), updated `Done` via `markReceiptDoneTimestamp`, and added **`Rider`** sort and **`My Catered Only`** filter chips.
* **Create & Edit Store Menu List Images (`MediaUploadRepository.kt`, `LokalexSubMenuDialogs.kt`, `LokalexMenuDialog.kt`, `ChatFeedScreen.kt`, `MainScreen.kt`):**
  * Added `ManageStoreMenusDialog` (Create, Edit, multi-photo upload/replace/remove to `chat-media/store-menus/`, Delete) accessible from Admin/TL **📋 Store Menus** and **"✏️ Edit Menus"** inside the chat Store Menu dialog.
* **Instant 0ms Chat Message Deduplication & Faster Foreground Sync (`ChatMeta.kt`, `ChatMessageLocalCache.kt`, `ChatRepository.kt`, `ChatConversationPane.kt`, `CommissionScreen.kt`):**
  * Added atomic in-place optimistic ID promotion (`promoteOptimisticMessage`) and synchronous O(n) pre-emit & render-time coalescing (`ChatMessage.deduplicateMessages`) so duplicate bubbles never flash, plus faster active foreground sync (`4s` active room, `8s` threads/roster, `10s` gross/commissions).
* **Responsive `horizontalScroll` & `FlowRow` Layouts (`LokalexStatusDock.kt`, `ChatConversationPane.kt`, `ChatThreadListPane.kt`, `CateredCustomersScreen.kt`, `RotationsScreen.kt`, `ChatRoomComponents.kt`, `AdminSettingsDialogs.kt`, `StatusActionDialogs.kt`):**
  * Made bottom status dock, quick-action chips, category tabs, and `Sort By:` bars horizontally scrollable with single-line non-wrapping labels and upgraded multi-button card/dialog bars to adaptive `FlowRow` containers.

## Version 2.6.1 (2026-11-18)

### 1. Stopped Keep-Alive Foreground Service from Ringing When Unmuted
* **Strictly Silent Keep-Alive Channel (`LokalexApp.kt`, `LokalexForegroundService.kt`):**
  * Replaced the legacy foreground channel with dedicated `lokalex_keep_alive_silent` (`IMPORTANCE_LOW`, `setSound(null, null)`, `enableVibration(false)`, `enableLights(false)`, `setShowBadge(false)`), deleting legacy `lokalex_keepalive_channel` so OEM ROMs never retain audible keep-alive defaults.
  * Configured the persistent foreground notification builder with `.setSilent(true)`, `.setOnlyAlertOnce(true)`, `.setSound(null)`, `.setVibrate(null)`, and `.setDefaults(0)` so keep-alive heartbeats, wake-locks, and unread-count refreshes never play a chime.
* **High-Priority Incoming Message/Order Channel & Clean Unmute (`ChatAlertNotifier.kt`, `AdminSettingsDialogs.kt`, `AndroidManifest.xml`):**
  * Routed genuine incoming customer message and order alerts onto dedicated `lokalex_chat_alerts_v2` (`IMPORTANCE_HIGH`), deduplicated by both `messageId` and persisted `lastAlertedTimestamp` (`lokalex_alert_dedupe_prefs`).
  * Added `ChatAlertNotifier.onMuteStateChanged` so toggling **Unmute** updates mute state cleanly and seeds current unread watermarks without replaying old alerts or ringing the keep-alive service.

### 2. Reliable Background Notifications When Closed, Minimized, or Screen Is Off
* **Swipe-Close Resurrection & 3–4 Minute Doze-Safe Watchdog (`LokalexForegroundService.kt`, `LokalexKeepAliveReceiver.kt`, `LokalexBootReceiver.kt`):**
  * Preserved `START_STICKY`, acquired timed `PARTIAL_WAKE_LOCK` during sync cycles and incoming realtime events, and scheduled immediate resurrection (`1.5s`) + repeating 3–4 minute `AlarmManager.setExactAndAllowWhileIdle` / `setAndAllowWhileIdle` watchdog alarms across `onTaskRemoved()`, `onDestroy()`, boot, and every watchdog tick.
  * Ensured `LokalexKeepAliveReceiver` always re-arms the watchdog chain, restarts `LokalexForegroundService` via `ContextCompat.startForegroundService`, and still posts `ChatAlertNotifier.postChatAlert(...)` from a bounded sync if Android 12+ defers background FGS launch.
* **High-Priority Data-Only FCM Background Wakeup (`LokalexFirebaseMessagingService.kt`, `supabase/functions/send-fcm-push/index.ts`):**
  * Configured `send-fcm-push` to send pure `data`-only payloads with `android: { priority: "high", direct_boot_ok: true, ttl: "120s" }` plus `message_id`, `status`, `completed_at`, and `last_customer_message_at`, ensuring `LokalexFirebaseMessagingService.onMessageReceived` immediately posts alerts, re-arms the watchdog, and restarts `LokalexForegroundService` even when the app process was closed.

## Version 2.6.0 (2026-11-18)

### 1. Rider-Scoped Cart / Receipt Wizard Icon Visibility & Ownership Guard
* **Strict Rider Ownership Check (`ChatMeta.kt`, `ChatFeedScreen.kt`):**
  * Added `ChatMeta.isCateredByRider(riderId, riderName)` matching `cateredByRiderId` strictly against `currentRider.id` when present (eliminating false-positive substring name collisions like `"Mark"` vs `"Mark Anthony"`), falling back to exact normalized `cateredByRiderName` / `cateredBy` only when `cateredByRiderId` is blank.
  * Updated `isMyCateredChat` in `ChatFeedScreen.kt` so explicit ownership on `ChatMeta` is never overridden by stale `activeCateredList` cache entries.
* **Scoped Cart Icon Visibility (`ChatThreadListPane.kt`):**
  * The green Cart / Receipt Wizard icon (`Icons.Rounded.ShoppingCart`) now renders **strictly** on customers catered by the current rider (`isCateredByCurrentRider == true`).
  * For customers catered by another rider, the Cart icon is completely hidden and only the assigned rider badge (`"Catered by <Rider>"`) is displayed.
* **Guarded Cart Click Handler (`ChatFeedScreen.kt`):**
  * Added `openCartForChatGuarded(chat)` across both chat card Cart shortcuts and the receipt-required dialog CTA so a rider cannot open or overwrite another rider's active customer cart/receipt even if triggered programmatically.

## Version 2.5.9 (2026-11-18)

### 1. Fixed `Storage HTTP 400: Bucket not found (NoSuchBucket)` Across All Attachments
* **Unified Supabase Storage Bucket Resolver & Fallback Probing (`MediaUploadRepository.kt`):**
  * Standardized primary Storage bucket `chat-media` with automatic fallback probing across `chat-media` → `receipts` → `uploads` → `media` whenever Supabase returns HTTP 404, `"Bucket not found"`, or `NoSuchBucket`, caching the working bucket for subsequent uploads.
  * Routed **all** attachment types—gallery images, camera photos, generated receipts, store menus, videos (`video/mp4`), voice/audio notes (`audio/mp4`), and documents (`application/pdf`, etc.)—through this exact resolver with proper per-type `Content-Type` headers and `POST`/`PUT` fallback.
* **Direct Cloudflare Worker Base64 Relay Fallback for Images & Receipts (`MediaUploadRepository.kt`):**
  * If all Supabase Storage buckets fail (e.g., `NoSuchBucket`, policy, or network block) when sending a photo, camera capture, or receipt, automatically compresses the image to JPEG (max 1080px, quality 80) and relays `data:image/jpeg;base64,...` directly to `POST /api/send-reply` (using the Worker's multipart binary upload to Meta Graph API) so customers receive photos and receipts immediately without getting blocked.

### 2. Unified Tap-to-Retry & Bubble Status Transitions
* **Cached Local Outbound Media Retry (`MediaUploadRepository.kt`, `LokalexRepository.kt`, `ChatConversationPane.kt`, `ChatFeedScreen.kt`):**
  * Preserves local `file://` files inside `context.cacheDir/outbound_media/` on failed photo, receipt, video, voice, and document bubbles so tapping **Tap to retry** re-runs upload and Worker dispatch cleanly.
  * Added `retryFailedAttachmentMessage` and hardened `reconcileAndCoalesceMessages` + `FailedMessageRetryBadge` visibility so every retried bubble transitions reliably from `"failed"` → `"sending"` → `"sent"`.

## Version 2.5.8 (2026-11-18)

### 1. Fixed Active & Unfinished Chat Threads Jumping Back to the Done Folder
* **Full Completion-Field Cleanup Across Supabase & Local State (`ChatMeta.kt`, `ChatRepository.kt`, `ChatFeedScreen.kt`, `RosterAndShiftRepository.kt`):**
  * Whenever a thread is reopened by a customer message, moved via **Undone**, assigned to **Catering**, or moved to **Inbox / Scheduled (Follow-Up) / Applicant / Stores**, all completion fields (`completedAt`, `completedBy`, `completedByRiderId`, `completedByRiderName`, `lastMarkedDoneAt`, `is_done`, `isDone`) are explicitly cleared (`null` / `false`) with `status = "active"` across both `customer_chat_meta` **and** `customer_chats` (`${custId}_metadata` rows), as well as local `ChatMeta` state and `lokalex_done_guard_prefs`.
* **Explicit Non-Done Folder Precedence During Sync & Polling (`ChatRepository.kt`, `RosterAndShiftRepository.kt`, `ChatFeedScreen.kt`, `ChatThreadListPane.kt`):**
  * Threads with an explicit active folder (`inbox`, `catering`, `followup`/`scheduled`, `applicant`, `stores`) and `status != "completed"` are never auto-coerced into `"done"` by leftover `completedAt`, legacy `category = "Done"`, or expired local done-guard timestamps (local done-guard is now strictly bounded to a 15-second post-Done grace window).
  * Fixed `ChatFeedScreen.kt` state sync (`chatMetaMap` and `selectedChat`) so reopened non-done threads from Supabase immediately replace stale local `Done` state instead of staying trapped in Done.
  * Prevented un-owned `"catering"` threads from being coerced into `"done"` in `reconcileChatsWithRoster` (returning them cleanly to `"inbox"` / `"active"`).
  * Fixed duplicate PSID alias merging (`<psid>` vs `fb_<psid>`) so a newer active row (e.g., after Undone or a rider/customer reply) beats an older stale `done` row.
* **Reliable Customer Auto-Reopen & Active Outbound Preservation (`ChatRepository.kt`, `ChatFeedScreen.kt`):**
  * New customer replies (`timestamp > completedAt`, or arriving while `folder == "done"`) automatically reopen threads to `folder = "inbox"`, `status = "active"`, `completedAt = null` across local state and Supabase.
  * Outbound rider text/media replies in `"inbox"` or `"catering"` preserve the active folder and `status = "active"`, never flipping an active thread to `"done"`.

## Version 2.5.7 (2026-11-18)

### 1. Outbound Message, Photo, Camera & Receipt Sending Fixes
* **Worker `/api/send-reply` & Canonical Room Normalization (`ChatRepository.kt`, `ChatFeedScreen.kt`):**
  * Normalized outbound PSIDs cleanly: strips `fb_` / `messenger_` prefixes for Cloudflare Worker `recipientId` while always persisting Supabase `customer_chats` rows under canonical `room_id = "fb_<psid>"`.
  * Attaches active `apiId` from `facebookApis` / `facebook_channels` alongside explicit `Content-Type: application/json` headers, omits blank `text` fields on media payloads, and sanitizes `replyToMid` to only send valid Meta `mid.$...` / `m_...` IDs (never sending `"null"` or local/temp IDs).
  * Moved `dispatchTextMessage` onto `mediaDispatchScope` (`SupervisorJob`) so closing dialogs or switching tabs never cancels in-flight sends, and replaced the overly broad send lock with identical-message 1200ms debounce so Insta-Reply & back-to-back messages always send.
* **Synchronous `cacheDir/outbound_media/` Media Caching (`MediaUploadRepository.kt`, `ChatFeedScreen.kt`, `CartReceiptScreen.kt`, `ChatRoomComponents.kt`):**
  * Synchronously copies selected gallery `content://` URIs, camera/editor bitmaps, and rendered receipt JPEGs into `context.cacheDir/outbound_media/` **before** closing modals or launching background uploads—eliminating expired URI `SecurityException` and `FileNotFoundException`.
  * Upgraded Supabase Storage uploads with explicit `Content-Type`, automatic `POST` + `PUT` retry, and strict public HTTPS URL enforcement for Messenger threads.
  * Added `CoroutineExceptionHandler` and full `try / catch` error surfacing across every background upload queue: failures now log exact details via `AppErrorTracker`, mark the bubble `"failed"` with 1-tap retry in `ChatMessageLocalCache` and UI, and show a visible error Toast so failures are never silent.

### 2. Fixed Duplicate Image Thumbnails in Single-Image Bubbles
* **Base-Path & Facebook CDN URL Deduplication (`ChatMeta.kt`, `ChatRepository.kt`, `ChatConversationPane.kt`, `ChatRoomComponents.kt`):** Deduplicates `images` by exact URL, normalized base path (`substringBefore("?").substringBefore("#")`), and Facebook CDN `asset_id` / filename keys so `image_data.url` vs `payload.url` or CDN edge-host copies never render duplicate thumbnails.
* **Clean Optimistic-to-Server Image Replacement (`ChatMessageLocalCache.kt`, `ChatRepository.kt`, `ChatFeedScreen.kt`, `MediaUploadRepository.kt`):** Replaced naive list concatenation with `ChatMessage.resolveMergedImageUrls`, cleanly replacing optimistic `data:` / `file://` / `temp_...` Supabase previews with confirmed `mid_...` server images without producing 2–3 thumbnails for a single sent photo.

### 3. Preserved Rider Sender Name on Outbound Messages (Stopped Reverting to `[Page]` / `Page Admin`)
* **Immediate `mid` & Rider Attribution Linking (`ChatRepository.kt`, `MediaUploadRepository.kt`):** Immediately patches outbound Supabase rows and local SQLite cache entries with `mid` / `metaMid`, `sender = riderName`, `senderType = "rider"`, `isFromPage = false`, and `isPageEcho = false`, backed by an in-memory ±20s attribution registry.
* **Protected Rider Attribution Across Sync & Merge (`ChatMeta.kt`, `ChatMessageLocalCache.kt`, `ChatRepository.kt`, `ChatFeedScreen.kt`, `ChatConversationPane.kt`):** Known rider names now always win over `"Page Admin"`, `"Facebook Page"`, `"Lokalex Delivery"`, and `is_echo` webhook rows regardless of arrival order, while genuine direct Facebook Page replies keep the `[Page]` badge.

### 4. Insta-Replies Cleanup
* **Removed Hardcoded Built-In Templates (`LokalexRepository.kt`, `ChatFeedScreen.kt`):** Removed hardcoded `Cater Greeting`, `Closing Message`, and default `On the way` / `Nandito na` / `Papunta na` templates so **Insta-Replies** displays only your saved custom Supabase replies—each with **Edit (✏️)** and **Delete (trash)** buttons.

## Version 2.5.5 (2026-11-17)

### 1. Android "Install Unknown Apps" (`REQUEST_INSTALL_PACKAGES`) Pre-Install Gate & Auto-Resume
* **Pre-Install Permission Guard (`ApkUpdateDownloader.kt`):** Before firing package installation intents on Android 8.0+ (API 26+), verifies `packageManager.canRequestPackageInstalls()`. If missing, preserves the downloaded `.apk` path in `pendingApkFile` and smoothly redirects to `Settings.ACTION_MANAGE_UNKNOWN_APP_SOURCES` (`package:${context.packageName}`).
* **Auto-Resume Without Re-Download (`MainActivity.kt`):** Registered an `ActivityResultLauncher` (`StartActivityForResult`) to intercept when the user returns from system Settings. Combined with `onResume()` verification, automatically resumes and launches the Android package installer prompt for the downloaded APK as soon as permission is granted.
* **Startup & In-Dialog Permission Checklist (`BackgroundPermissionHelper.kt`):** Added `canInstallUnknownApps` and `openInstallUnknownAppsSettings` helpers, surfacing a 1-tap **Enable** setup banner on `MainScreen.kt` and an in-dialog alert badge inside `AppUpdateDialog` so riders can proactively enable APK update permissions.

### 2. Native OpenStreetMap (osmdroid) Interactive Map Picker
* **Full Google Maps SDK Replacement:** Replaced Google Maps SDK and WebView Leaflet HTML implementations with native `org.osmdroid.views.MapView` embedded via Compose `AndroidView`, eliminating proprietary Play Services map dependencies and API keys.
* **Interactive Map Controls & Visual Pin (`OsmMapPickerDialog`):** Features interactive zoom controls (+ / −), live GPS re-center (🎯) with loading indicator, floating center pin (`📍`) with pinpoint target, and real-time pinned coordinate readouts.
* **Universal Multi-Provider Coordinate Parser (`LokalexLocationHelper.kt`):** Robustly parses coordinates from OSM links (`mlat`/`mlon`), Google Maps queries (`q=`, `@`, `loc:`), Apple Maps, `geo:` URIs, and raw `lat,lng` strings. Formats standard OpenStreetMap marker URLs using `Locale.US`.
* **Screen Integrations:** Embedded across Customer/Store Directory (`DirectoryDialog.kt`), Cart & Receipt Wizard address field (`CartReceiptScreen.kt`), and Chat composer `location pin` chip (`ChatConversationPane.kt` & `ChatFeedScreen.kt`).

### 3. Inset-Safe Height-Bounded Modals & Pinned Action Bars
* **Touch-Safe Button Visibility:** Constrained dialog surfaces across `DirectoryDialog.kt`, `CreateCustomerDirectoryDialog`, `AddAddressModal`, and `AddCustomerModal` using `Modifier.fillMaxWidth(0.95f).heightIn(max = screenHeightDp * 0.88f).navigationBarsPadding().imePadding()`.
* **Three-Part Column Architecture:** Separated layouts into a pinned top header, scrollable middle content (`LazyColumn` or `verticalScroll`), and a pinned bottom action bar (`heightIn(min = 48.dp)`), completely eliminating button clipping and unclickable elements on gesture navigation devices.

### 4. Authoritative Commission Sync & Server-Verified Deletion
* **Authoritative Server Scope Replacement:** Replaces cached records with the authoritative server list returned for the queried date, pruning deleted rows rather than naively appending duplicates.
* **Persistent Deleted-ID Tombstones:** Implemented `deletedReceiptTombstones` in `SharedPreferences` filtering voided and soft-deleted records from rider gross totals, net take-home, and customer breakdowns.
* **Multi-Tier Delete Mutations:** Executes hard Supabase `DELETE` with soft-delete fallback (`status: "VOIDED", is_deleted: true`), clearing linked entries in `catered`, `catered_history`, and `commission_penalties`.

### 5. IME Soft Keyboard Resize & Non-Blocking Media Dispatch
* **`adjustResize` & Auto-Scroll:** Applied `imePadding()` to the chat composer while avoiding double navigation bar padding when keyboard is up. Automatically scrolls to the latest message upon keyboard display or text field focus.
* **Lifecycle-Independent Media Queue:** Created a background `mediaDispatchScope` decoupled from Compose dialog lifecycles, immediately creating optimistic bubbles and dismissing modals while image upload and receipt generation process in the background.

### 6. Bi-Directional Message Reactions & Direct Facebook Page Sync
* **Nested & Flat Reaction Parser:** Correctly parses Cloudflare Worker reactions (`{"❤️": {"<senderId>": true}}`) alongside flat emoji maps, cleanly updating sender reaction counts.
* **Reaction Cache Invalidation:** Overwrites reactions, status, and edit flags on existing cached messages in `ChatMessageLocalCache.kt`.

## Version 2.4.9 (2026-11-17)

### 1. Instant Chat Card Category & Folder Reactivity
* **Immediate Frame-1 Card Relocation:** Resolved the issue where a chat card remained in its active category list after status changes (`Done`, `Cater`, `Undone`, `Followup` / `Scheduled`, `Applicant`, `Cancel`) until manually switching category tabs. Replaced the un-keyed `remember` in `ChatFeedScreen.kt` with a Compose `mutableStateMapOf<String, ChatMeta>()` (`chatMetaMap`) and keyed `derivedStateOf { chatMetaMap.values.map ... }`. Because reads on `chatMetaMap.values` automatically register snapshot observers, any folder or category transition removes the card from the active category list on frame 1 without needing tab switches.
* **Synchronous Main-Thread Optimistic State Machine:** Created `updateChatMetaOptimistic(targetId, transform)` in `ChatFeedScreen.kt`, executing immutable `.copy(...)` transformations directly on the main thread across all user actions (`executeMarkCustomerDone`, `onQuickCater`, `onQuickMarkUnread`, `onMenuCaterClick`, `onMenuUnreadClick`, `onMenuUndoneClick`, `onMenuApplicantClick`, `onMenuFollowUpClick`, and cancel order confirmation) before triggering asynchronous network operations.
* **Stable Thread Identity Pipeline (`psid`):** Added `val psid: String get() = customerId.ifBlank { id.removePrefix("fb_") }` in `ChatMeta.kt` and wired `items(displayChats, key = { it.psid.ifBlank { it.stableUniqueKey } })` in `ChatThreadListPane.kt` for guaranteed stable Compose item identity and smooth exit animations.
* **Reactive Category Header Counters:** Passed `chatMetaMap.values.toList()` to `ChatCategoriesHeaderBar` so category tab unread counters reflect optimistic moves immediately.

### 2. Facebook Page Message Synchronization & Non-Text Attachment Fix
* **Global Tail Overlap Sync (`fetchRecentGlobalMessages`):** Replaced strict `id=gt.$lastMaxId` increments with a 15-second overlap window (`timestamp=gt.(cursor - 15s)`) and added global tail polling of the latest 80 messages across all threads on 6-second ticks, merging idempotently into SQLite via `saveMessagesGrouped` across rooms.
* **Non-Text & Attachment-Only Message Preservation:** Prevented blank-text message drops in `parseChatMessageFromJson` by inspecting attachments for stickers (`🏷️ [Sticker]`), locations (`📍 [Location]`), links (`🔗 [Title]`), voice/video/file attachments, or generic fallback (`[Attachment]`).
* **Auto-Surfacing New & Returning Customers:** Synthesizes missing `ChatMeta` records into `Inbox` / `Unread` when new messages arrive from unindexed PSIDs; automatically reopens threads from `"Done"`, `"Cancelled"`, or `"Closed"` into `Inbox` / `Unread` whenever a customer message arrives after the completion boundary. Upgraded `customer_chat_meta` query limits to `limit=500`.
* **Force Message Update via Cloudflare Worker Relay:** Wired `POST https://dry-firefly-ee76.lokaledeliver.workers.dev/api/sync-messages` (`limitMessages = 20`, `limitConversations = 25` / `recipientId = cleanPsid`) coupled with full Supabase tail bypass (`limit = 100` for active thread, `limit = 200` global), infinite spinning icon feedback, and toast notification (`"✅ Synced latest messages from Facebook Page"`). Accessible via header 1-tap refresh button and the 3-dots chat menu (`• Force Message Update`).

## Version 2.4.8 (2026-11-17)

### 1. Ungated Done Flow
* **Unrestricted Order Completion:** Removed the receipt verification gate from customer `Done` buttons across both the **Rotations** tab (`RotationsScreen.kt`) and the **Chat menu** (`• Done` in `ChatFeedScreen.kt` & `ChatConversationPane.kt`). Riders and staff can now mark active customers `Done` immediately without being blocked by missing receipts.

### 2. Strict Receipt Lock on Void & Cancel with Admin/TL Override
* **Lock Against Accidental Order Annulment:** Strictly blocks regular riders from executing **Void** (`RotationsScreen.kt`) or **• Cancel** (`ChatFeedScreen.kt` / `ChatConversationPane.kt`) once a receipt has already been created for that customer/thread (`psid`, numeric ID, or customer name/alias). Regular riders receive a warning toast: `"🔒 Cannot void or cancel — a receipt has already been generated for [Customer Name]."`.
* **Authorized Admin & TL Annulment:** Administrators (`hasEffectiveAdminAccess`) and Team Leaders with force-status permissions (`canForceRiderStatus`) can override the lock. Upon confirmation, `repository.voidReceiptsForCustomer` automatically removes the linked receipt records from Supabase `receipts`, `catered`, and `catered_history`, purges active Cart Wizard drafts, and voids the catering assignment.

### 3. Instant Chat Done Optimistic Transition & 15-Second Grace Window
* **Frame-1 Folder Relocation:** Marking a thread `Done` immediately updates in-memory `ChatMeta` (`category = "Done"`, `folder = "done"`, `status = "completed"`, `cateredBy = null`, `isDone = true`) on frame 1, clearing it from `Inbox` and `Catering` and moving it to the `Done` folder without waiting for network round-trips.
* **15-Second Anti-Poll-Overwrite Protection:** Recorded thread IDs in `lastMarkedDoneAtByThread` guard against background delta polling and roster synchronization overwriting the thread back to `Catering` during the propagation grace window.
* **Auto-Message & Auto-Available Transition:** Sends the closing automated end-chat message, evicts the customer from `ActiveCateringLocalCache`, and checks remaining active bookings: if 0 active orders remain for the rider, automatically reverts their roster status to `Available` (`isForcedCater = true`).

### 4. Direct OkHttp Streaming APK Downloader
* **Fast Direct Connection:** Replaced slow system `DownloadManager` queuing with direct OkHttp streaming on `Dispatchers.IO` (`connectTimeout = 10_000`, `readTimeout = 30_000`, redirect follow enabled).
* **Live Progress & Throttled UI Updates:** Immediately transitions state to `isDownloading = true` and `progress = 0f` on tap, streaming 32KB chunks directly into `context.getExternalFilesDir(Environment.DIRECTORY_DOWNLOADS)/Lokalex-Update.apk` and emitting smooth byte progress (`150ms` throttle) to Compose UI.
* **Automatic Package Installation:** Automatically verifies APK archive integrity and invokes the Android package installer via `FileProvider` upon hitting 100%.

## Version 2.4.7 (2026-11-17)

### 1. Resilient Receipt Verification & Multi-Key Matching
* **Candidate Alias & Normalized Matching (`isCustomerNameMatch`):** Upgraded `hasReceiptForCustomer` in `LokalexRepository.kt` to match receipts by cleaned numeric PSID, candidate alias tokens (`|`, `/`), or normalized customer names (stripping legacy `customers_` prefixes).
* **Removed Fragile `minSessionTs` Threshold:** Eliminated the timestamp cutoff that previously rejected valid receipts generated earlier in the session or prior to server timestamp touch updates.
* **Active Cart Session Verification:** Integrated `CartWizardDraftPrefs` active session checks for the current day where `wizardStage >= 3`, `receiptLocked == true`, `receiptGeneratedAtMs > 0L`, `loggedToSupabase == true`, or a valid `receiptId` is saved.

### 2. Reactive Concurrency & Inline Progress in Rotations
* **Reactive Button Progress (`inFlightDoneMap`):** Replaced non-reactive concurrency sets with `remember { mutableStateMapOf<String, Boolean>() }` and rendered an inline `CircularProgressIndicator` on the customer row's `Done` button while the completion request is in flight.
* **Fuzzy Target Chat Resolution & Dynamic Refresh:** Resolved `targetChat` using candidate customer name matching and numeric ID equality, with a dynamic receipt refresh fallback from Supabase before displaying `"⚠️ Please generate a receipt for [Customer Name] before marking Done."`
* **Automated End Chat & Roster Transition to Available:** Automatically dispatches the closing auto-message to the customer thread, updates `customer_chat_meta` (`category = "Done"`), evicts the customer from `ActiveCateringLocalCache`, and seamlessly updates the rider's roster status back to `Available` (`isForcedCater = true`) when 0 active orders remain.

### 3. Unified "• Done" Menu Action in Chat & Roster Sync
* **Admin/TL Override & Cache Eviction:** Allowed `isTrueAdmin` and `hasEffectiveAdminAccess` overrides in `canMarkDoneWithoutReceipt`, added `ActiveCateringLocalCache` eviction to `executeMarkCustomerDone`, and upgraded `releaseCustomerFromRosterCatering` to use `isCustomerNameMatch` and auto-transition to `Available`.
* **Completed Order Filtering:** Upgraded `getUnreceiptedActiveCustomersForRider` in `RosterAndShiftRepository.kt` to ignore already-completed (`isDone` / `isCancelled`) orders.

### 4. UI Cleanups
* **Directory Dialog:** Corrected `+ + Add Location` button label to `+ Add Location`.

## Version 2.4.6 (2026-11-17)

### 1. Multi-Tier Chat Deduplication & In-Place Optimistic Reconciliation
* **Canonical Key Hierarchy (`stableUniqueKey`):** Introduced a multi-tier canonical key pipeline on chat messages prioritizing:
  1. Client Optimistic ID (`client_msg_id` / `effectiveClientId`): Attached to every outbound optimistic message and preserved across server confirmation echoes so the Compose key never mutates mid-flight.
  2. Messenger `mid` / Server ID: Primary key for customer inbound and cross-device rider messages.
  3. Deterministic Content Fallback: `${sender}_${timestamp}_${text.hashCode()}`.
* **In-Place Optimistic Bubble Replacement:** When confirmed server rows return via Supabase or Realtime, they match against the optimistic bubble by `client_msg_id` (with a tight 15-second fallback window for role/content) and replace the entry in-place rather than appending a second bubble.
* **Idempotent Retry Guard:** Message retries consistently reuse the original `client_msg_id` (`retryExistingId`), guaranteeing network retries never generate duplicate chat entries.
* **SQLite Cache Reconciliation:** Automatically deletes replaced temporary optimistic bubbles from `ChatMessageLocalCache` when confirmed server rows or Messenger `mid` entries arrive, and returns deduplicated messages on frame 1.

### 2. Zero-Wait Frame 1 Load & Incremental Delta Cursors
* **Instant Local-First Emission:** Immediately emits cached messages from `ChatMessageLocalCache` on frame 1 with zero spinner wait when opening a thread, followed by a background fetch of the latest 60 messages (`order=timestamp.desc&limit=60`) to backfill recent messages.
* **Slim Column Projections & Cursor Tracking:** Replaced unbounded message queries with explicit column selections (`select=id,room_id,sender_id,message,timestamp,data` on `customer_chats` and `select=id,data,updated_at` on `customer_chat_meta`).
* **Delta Sync by Timestamp & ID:** Tracks `threadLastTimestampCursors` and `threadLastMessageIdCursors`, querying only new messages with `timestamp=gt.$cursor` (and `id=gt.$afterId`) without re-downloading older history.

### 3. Adaptive Foreground Polling & Stable Compose Rendering
* **Fast 2-Second Active Thread Polling:** Adaptive polling queries deltas every 2 seconds for the open active conversation (with instant wakeup on Supabase Realtime events and FCM push notifications).
* **Lightweight 6-Second Background Metadata Polling:** Added an independent 6-second delta sync on `customer_chat_meta` for lightweight folder and unread badge updates without wasting mobile bandwidth.
* **Jank-Free LazyColumn Rendering:** Applied deterministic `key = { it.stableUniqueKey }` lambdas and `derivedStateOf` sorting on `filteredChats`, `displayChats`, and `displayMessages`, preventing list recompositions, layout flicker, and scroll jumping.

## Version 2.4.5 (2026-11-17)

### 1. Directory Customer PSID Sanitization & Real Name Restoration
* **Automatic PSID & Name Inversion Detection:** Fixed customer directory cards displaying raw numeric Facebook Messenger PSIDs (e.g. `26058989460442650`, `26155948474078057`, `26610832338612974`) under `# SECTION` by detecting when the stored `title` is numeric while the customer's actual human name is stored in `subtitle` (e.g., `Bavelyn Abacan Mariano`, `Len Valdez`, `Jennifer Galicia`). The parser now automatically swaps the real customer name into the primary title and preserves address/landmarks in the subtitle.
* **Legacy Prefix Stripping:** Strips legacy webhook prefixes such as `customers_` and `customer_` along with pipe delimiters (e.g., `"customers_asia tangonan | asia presentacion"` -> `"Asia Tangonan"`).
* **Purge Phantom Records & Map Link Normalization:** Drops raw numeric entries with no human customer name from the customer directory and automatically parses raw Google Maps URLs located in `subtitle` or `detail` into clickable `📍 Open in Google Maps` links with default `"Camiling, Tarlac"` location text.

### 2. Add/Edit Record Form Layout & Navigation Bar Inset Fix
* **Pinned Action Bar Window Insets:** Configured `WindowCompat.setDecorFitsSystemWindows(dialogWindow, false)` and partitioned `navigationBarsPadding().imePadding()` exclusively on the pinned bottom action bar `Surface` inside `DirectoryRecordFormView`. This completely fixes the issue where the `[Cancel]` and `[✓ Save Record]` buttons were pushed 95% off the bottom edge of the screen on gesture navigation devices.
* **Contextual FAB Visibility:** Automatically hides the floating `+` FAB while actively inside the Add/Edit Store or Customer form.

### 3. Store Card "Send Menu" Button Horizontal Flex Fix
* **Fixed Button Orientation:** Enforced `defaultMinSize(minWidth = 76.dp)` and `maxLines = 1` with `softWrap = false` on the orange `Send Menu` button on Store cards, completely eliminating the vertical letter-by-letter collapse (as observed on `Aling Inday`).

### 4. Commission Record Idempotency Locks & 5-Minute Deduplication
* **In-Flight Concurrency Locks:** Implemented `inFlightReceiptLocks` in `saveReceiptToSupabaseDetailed` and concurrency sets in `RotationsScreen.kt` to prevent duplicate submissions from rapid double-tapping on "Done" or "Send Receipt".
* **10-Minute Pre-Insert Duplicate Check:** Before inserting a delivery receipt to Supabase, queries existing records for the same rider, customer, date, and fee amount; skips redundant inserts if an identical record was saved within 10 minutes.
* **Client-Side Deduplication (`deduplicateReceipts`):** Merges duplicate receipts within a 5-minute window matching rider, customer, date, and gross fee in `CommissionScreen.kt`, while strictly preserving legitimate penalty adjustments.
* **Draft `receiptId` Persistence:** Retains and updates the canonical `receiptId` in `CartWizardDraftPrefs` across draft loads and saves to prevent duplicate receipt rows when re-editing or resending an active customer order.

## Version 2.4.4 (2026-11-17)

### 1. Admin & Permitted Team Leader (TL) Force-Status Controls
* **2x2 Force-Status Actions Grid in Rotations:** Inside the rotation rider detail modal (`RiderQueueDetailsDialog`), Admin and permitted Team Leaders now have a 2x2 grid of action buttons:
  * **`🟢 Available`**: Shows confirmation prompt, resets the rider's available queue timestamp, clears active orders, and updates status to `Available`.
  * **`🛵 Cater`**: Directly opens `CaterCustomerDialog` with customer input and recent active inbox chat picker, setting status to `Catering`.
  * **`☕ Break`**: Directly opens `RiderBreakDialog` to choose break durations (15m, 30m, 45m, 60m, Unlimited), setting status to `Break`.
  * **`🛑 End Shift`**: Shows a high-contrast confirmation alert, clocks the rider out, and terminates duty (`status = "End"`).
* **Team Leader Permission Toggle & Gate:** Added `canForceStatus` to `TL_PERMISSIONS_LIST` with a dedicated toggle in Admin TL Settings (`Allow TL to Force Rider Status (Available / Cater / Break / End)`) backed by `canForceRiderStatus(currentUser)`. Unauthorized riders and TLs without permission retain a clean read-only inspection modal.
* **Immediate Lineup Refresh & Receipt Gate Bypass:** Manual Admin/TL status overrides pass `isForcedCater = true` and `forcedBy` to bypass self-serve receipt guards, trigger immediate lineup refreshes via `refreshRoster()`, and provide instant feedback toasts.

### 2. Rotation Receipt Validation Gates & Shift Reversion
* **Receipt Gate on Customer "Done":** When tapping "Done" on a customer in the Catering section of Rotations, the app checks if an official receipt has been generated. If none exists, completion is blocked with a warning: `⚠️ Please generate a receipt for [Customer] before marking Done.`
* **Auto-Revert to Available:** Once all active deliveries for a rider are marked Done, the rider's roster status automatically reverts to `Available` with a refreshed queue timestamp.
* **Receipt Gate on Status Dock "Available":** When a rider taps `Available` on the status dock while holding unreceipted active orders, the transition is prevented until receipts are created or orders completed.

### 3. Full Directory Sync Pagination & UI Layout Fixes
* **Paginated Full Directory Sync:** Removed the PostgREST 1,000-row limit in `LokalexRepository.kt` by paginating in chunks with Range headers until all records are synced, ensuring stores (e.g., Mayummy) and customers (e.g., Kurt Gabres) are never cut off.
* **Customer Data Cleanup:** Automatically filters out raw numeric-only Messenger PSID entries from top-level customer cards and strips legacy `customers_` prefixes from customer names.
* **Store Card "Send Menu" Button Layout:** Corrected row flex/weight wrapping so the orange "Send Menu" button remains horizontally oriented across all screen densities.
* **Leaflet Map Picker & Address Modal:** Fixed map picker coordinates extraction, full address display, and GPS auto-fill in `AddAddressModal` and `DirectoryDialog`.

### 4. Real-Time In-App APK Download Progress Bar
* **Chunked Streaming Downloader:** Implemented `ApkUpdateDownloader.kt` streaming updates via OkHttp in 32KB chunks with 100ms UI throttled state emissions.
* **Smooth Visual Progress UI:** Displays an animated `LinearProgressIndicator` in the Update Dialog and top status banner, showing real-time percentage (`48%`) and downloaded size (`14.2 MB / 28.5 MB`) with indeterminate fallback if Content-Length is missing.

## Version 2.4.3 (2026-11-17)

### 1. Customer Seen & Rider Read Indicators
* **Customer Seen Badge (`✓✓ Seen`):** Outbound messages now display a vivid sky-cyan `✓✓ Seen` indicator once read by the customer (via Messenger read watermarks, customer read timestamps, or subsequent customer inbound replies).
* **Rider Avatar & Initial Badges:** Outbound and customer messages render compact amber circular initial badges alongside a `"Seen by [Rider Name(s)] • [Time]"` summary underneath the specific message each rider in the shift has last read, synced across riders via Supabase Realtime (`_threadSeenBy`).

### 2. Edited Message History Sub-Label
* **Preserved Initial Text & Sub-Label:** Extended message webhook and Supabase message decoders to track `original_message`, `originalMessage`, `original_text`, `originalText`, and `edit_history`.
* **Tap-To-Expand Original Text:** Underneath any edited bubble, renders a subtle, muted sub-label showing `✏️ Edited • Original: "[original message text]"` with tap-to-expand support for long edits.

### 3. Compact & Scannable Insta-Reply Cards
* **Redesigned Quick-Reply Layout:** Restructured template cards into a streamlined two-line format featuring the bold template title on line 1 and a single-line ellipsized preview (`maxLines = 1, overflow = TextOverflow.Ellipsis`) on line 2 with tight vertical padding.
* **Component Extraction (`CompactQuickReplyItemCard`):** Modularized reusable compact item cards in `ChatRoomComponents.kt` and `LokalexSubMenuDialogs.kt` (`QuickRepliesDialog`), allowing more templates to fit on-screen while preserving full tap-to-insert and 1-tap send capabilities.

## Version 2.4.2 (2026-11-17)

### 1. Full Jetpack Compose Native Release & Safe In-Place Upgrade (Build 242)
* **Unified Package Upgrade Compatibility:** Bumped native release metadata to `v2.4.2` (`versionCode 242`) with matching signing certificate (`com.lokalex.rider`), allowing seamless in-place APK installation over both Android WebView (`v1.2.x` / `v2.1.x`) and earlier Native builds without `INSTALL_FAILED_VERSION_DOWNGRADE` or signature mismatch.
* **Live Package Version & Direct APK Downloader:** Updated `LokalexMenuDialog`, `ReleaseNotesDialog`, and `AppUpdateDialog` to display the live `PackageManager` version/build code, perform safe manual `version.json` checks without false downgrade prompts, and download/install verified `.apk` packages directly via `MainActivity.installDownloadedApk` and `FileProvider`.

### 2. Scheduled Folder, Advance Order Sections & Multi-Stage Alarms
* **Scheduled Category & `+ Schedule` Action:** Renamed the `Follow Up` category tab and menu action to `Scheduled` / `• + Schedule` (preserving backward compatibility with legacy `"followup"` / `"follow_up"` / `"Scheduled"` metadata tags). Tapping `• + Schedule` tags the thread and launches the Advance Orders modal pre-filled with the active customer's name.
* **Sorted Collapsible Sections & Rider Controls:** Reorganized Advance Orders into Pending (scheduled ascending), Delivered (delivered descending), and Cancelled groups with inline Claim, Assign Rider, Mark Done, Mark Cancel, and Edit Order (DatePicker, TimePicker, Notes) actions.
* **Multi-Stage Alarms & Interactive Top Banner:** Added background/foreground alarm evaluations (`30 mins before`, `15 mins before`, `5 mins before`, `On Scheduled Time`) with milestone deduplication, 5-minute Snooze, dual-tone audio alerts, system notifications, and a tap-to-scroll pulsing highlight inside `AdvanceOrdersDialog`.

### 3. Commission Rule Resolution Priority & Strict Admin Editing
* **Strict Rate Priority Order:** Removed hardcoded `15%` regular fallback so commission resolution strictly evaluates **Specific Promo Date Rule -> Recurring Day Rule -> Individual Rider Override (Rider ID / normalized Name) -> Configured Default Rate**, applied consistently across rider cards, company due totals, net take-home, and generated text reports (including Admin 0% exemption).
* **Commission Settings & Role Locks:** Added interactive Promo DatePicker, numeric inputs, and full-field saving inside `AdminCommissionSettingsDialog`, and restricted manual commission records, date penalties, receipt edits, and rule saves strictly to `isTrueAdmin`.

### 4. Cart & Receipt Wizard Validation, Locking & Receipt Improvements
* **Strict 3-Condition Item Validation & Market/Handling Exclusivity:** Enforced item completeness checks (`On Hand`, `Market/Store`, `Price > 0 or Paid`) before receipt generation, restricted discounts to fees only, and applied Market Fee vs. Handling Fee exclusivity when carts are 100% Market or 100% Store.
* **Auto-Lock & Dimming Overlays:** Automatically locks the cart upon receipt generation, send, or Done, displays a dimmed overlay with change calculator and unlock confirmation on Steps 1 & 2, downscales/compresses direct receipt JPEG images for fast sending, and renders a larger top header logo.

### 5. Day-Off Stars & Moon Highlights, Modularity & Chat Reliability
* **Scheduled Day-Off Today Highlight:** Riders logged in or active on their scheduled day off (`Asia/Manila`) display a glowing stars-and-moon border (`Modifier.dayOffStarsAndMoonBorder`) and `🌙 DAY OFF` pill across Login and Rotation cards.
* **Inbox/Done Folder Guards, Chimes & Modular Repositories:** Hardened Inbox/Done folder transitions and realtime message deduplication, improved `RingtoneManager` chime playback, added `HorizontalPager` image viewer with edit/document download support, and modularized repositories (`ChatRepository`, `MediaUploadRepository`, `RosterAndShiftRepository`) and chat UI panes.

## Version 1.2.18 (2026-11-10)

### 1. Fix Customer "Done" Reverting to Inbox (China StClair Resurrection Bug)
* **Eliminated False-Resurrection Loop:** Fixed race condition where marking any customer thread (e.g. *China StClair*) as Done triggered false auto-resurrection back into the Inbox because the customer's prior message was treated as an unread incoming event (`completedAt <= 0 || lastMsgTime >= completedAt`).
* **Strict Buffer & Timestamp Check:** Enforced strict guard requiring positive completion timestamp (`completedAt > 0`), timestamp strictly greater than completion (`lastMsgTime > completedAt + 3000`), and active unread flag (`unreadForRider === true`) before any completed thread can be resurrected.
* **Persistent Done Status Retention:** Hardened `chatFeedListener.js`, `chatFeedRender.js`, and Facebook Page sync in `fbResolvers.js` to unconditionally preserve Done status across background feed refreshes and Meta Business Suite polling passes.
* **Dual-Key Lifecycle Sync:** Enhanced `executeThreadDone` in `threadLifecycle.js` to synchronously sanitize both raw key and `fb_` prefixed key in Supabase database metadata with `folder: 'done'`, `status: 'completed'`, and `unreadForRider: false`.

### 2. Universal Safety Confirmation Modal
* **Intuitive Checkbox Confirmation:** Replaced typing "confirm" across critical operations with a streamlined, tamper-proof checkbox toggle ("Yes, I understand and confirm this action") and dynamic OK/Cancel buttons.
* **Full Backward Compatibility:** Maintained complete API compatibility with existing modal wrappers and caller hooks across the application.

### 3. Cloudflare Webhook & Native Kotlin Alignment
* **Worker In-Memory LRU Cache Eviction:** Added bounded LRU cache capping at 500 entries in `webhook-server/cloudflare-worker.js` to prevent isolate memory leaks during high traffic.
* **Native Android UI Parity:** Updated Kotlin native screen models (`ChatFeedScreen.kt`) to enforce locked catering states and synchronize web build assets.

### 4. Flutter Native App Release Build (v1.2.18+138)
* **Embedded Webview Bundle Update:** Synchronized full production distribution assets (`dist/*`) into Flutter InAppWebView local assets (`assets/web/`).
* **Release APK Packaged:** Compiled and signed release APK with Android Gradle plugin and tree-shaken resources (`Lokalex-Flutter-release.apk` / 45.4 MB).

## Version 1.2.17 (2026-11-10)

### 1. Live Chat Feed Sanitization & Inbound Auto-Resurrection
* **Instant Inbox Resurrection on Customer Chats:** Inbound customer messages (`!rawLastMsg.startsWith('You:')`) now immediately resurrect dormant/closed threads straight back to `inbox` with `status: 'active'` and `unreadForRider: true`. This guarantees incoming inquiries are never silently hidden in Done or missed while actively messaging.
* **Facebook Webhook Server Auto-Reply Preservation:** Cloudflare Worker (`cloudflare-worker.js`) now deeply merges incoming thread metadata, ensuring automated business hours/transfer notices preserve `folder: 'inbox'` and notify riders without getting buried.

### 2. Strict Live-Roster Catering Enforcement & Phantom Lock Elimination
* **Active Roster Verification:** Integrated real-time rider catering verification against `catered/` roster records. A thread is strictly marked as catered only if the catering rider currently holds an active catering session.
* **Auto-Purge Stale Catering Metadata:** Threads erroneously carrying stale catering flags (`cateredRiderId`, `cateredRiderName`, `cateredTimestamp`) when no rider is actively catering them are automatically sanitized and restored to the unassigned Inbox queue.
* **Category Auto-Relock on Navigation:** When navigating away from the Catering tab or switching between message categories, uncommitted/unlocked chat threads are immediately re-locked and input containers wiped clean to prevent previous message bleed across conversations.

### 3. Stability & Navigation Bug Fixes
* **Reference & Syntax Error Fixes:** Resolved `ReferenceError: hasActiveCaterFields is not defined` and `ReferenceError: reconcileCustomerThreadsWithRoster is not defined` within live chat feed processing.
* **Modern UI Category Navigation:** Fixed `TypeError: window.selectModernChatCategory is not a function` by attaching direct event listeners to tab filter pills and ensuring global function binding on modern UI controller initialization.
* **Chat Message DOM Hygiene:** Explicitly clears message containers when closing customer chat modals or switching categories, preventing ghost messages from showing under different customer headers.

## Version 1.2.16 (2026-11-10)

### 1. Fix Cloudflare Webhook Overwriting Completed Chats (Done -> Catering Bug)
* **Outbound Echo Deduplication:** Implemented fast-path deduplication on Facebook Messenger webhook echoes (`item.message.is_echo`). Outbound messages sent from Lokalex riders or auto-completion triggers are indexed via `midIndex` and skipped immediately on echo, preventing race conditions.
* **Cache Stale Guard & Authoritative Lookups:** Fixed `MEM_CUSTOMER_CACHE` in Cloudflare Worker so outbound sends immediately invalidate cached customer state. Removed false cache bypass suppressions to ensure echoes and new events always query authoritative database records.
* **Immutable State Protection on Webhook Echoes:** Enforced strict immutable state rules on webhook echoes: outbound messages from the page can never mutate a completed order back to `catering`, nor clear `completedAt` / `completedBy` metadata.
* **Worker Consolidation:** Consolidated multiple legacy worker scripts into a single, clean, pure Supabase worker (`webhook-server/cloudflare-worker.js`).

### 2. Fix Quick Response Drawer White Line Bug
* **Non-Destructive Cleanup on Room Locks:** Removed `quick-replies-drawer` from the banner cleanup loop in `modernUiController.js`. Locked chat rooms now properly hide the drawer without wiping its inner HTML (`quick-replies-chips-container`).
* **Self-Healing Drawer Structure:** Added `ensureQuickRepliesDrawerStructure()` in `threadQuickReplies.js` to automatically restore the drawer header, counter badge, and chips container if missing or cleared.
* **Unified Dark Theme Styling:** Themed the quick replies drawer and cards to the modern dark palette (`#182229` / `#121a1f`) with amber highlights, preventing white container bleed.

### 3. Fix Top Tab Bar Label & Badge Overlap
* **Vertical Stacking on Mobile:** Updated Rotations, Logins, and Catered tabs to use `flex-col sm:flex-row`, placing tab titles on the top line and status badges on the bottom line on mobile screens.
* **Strict Overflow Bounds:** Added `min-w-0 overflow-hidden truncate max-w-full text-[9.5px] sm:text-[10px]` to all tabs and badges so long statuses (`Catering`, `Break`) fit comfortably within the 4-column grid without overlapping adjacent tabs.

### 4. Remove ePayment Fee from Wizard Receipts
* **Unified One Price Law Compliance:** Removed the ₱15 transfer fee from delivery wizard calculations (`epayFee = 0`).
* **Updated Receipt Labels:** Receipts and breakdown modals now display `COD Total (Cash/GCash to Pay)` with zero extra fee.

### 5. Stale Lineup Fix on Screen Sleep / App Resume
* **Socket Bounce on Resume:** Automatically refreshes dead sockets via `db.goOffline()` and `db.goOnline()` when the phone wakes or resumes from background.
* **Authoritative REST Verification:** Lineup verification queries a fresh HTTPS REST endpoint with `cache: 'no-store'` before allowing a rider to cater, preventing stale queue bypasses.

### 6. Header Top Bar De-Crowding
* **Streamlined Mobile Top Bar:** Removed redundant Clock and Battery pills on mobile devices (accessible via hamburger popover) to give the top bar breathing room.

## Version 1.2.10 (2026-11-10)

### 1. Scheduled Order Alert Banner in New UI
* **Real-Time Visual Urgency Banner:** Added `#modern-adv-order-banner` to the New UI (Modern Workspace) top section, directly beneath the app header, visible across all modern tabs without blocking the chat feed or bottom dock.
* **Escalating Visual States & Alarm Synchronization:**
  * **30-Minute Notice:** Blue banner with clock icon notifying of upcoming scheduled delivery.
  * **15-Minute Reminder:** Amber banner with bell icon warning of impending scheduled delivery.
  * **5-Minute Warning / Overdue:** High-visibility pulsing red banner with warning icon for imminent or overdue orders.
* **Direct Order Inspection:** Tapping the banner or the **"View Order"** action button silences the dual-tone audio alarm and immediately displays the Advance Orders Modal (`openAdvancedOrdersModal()`) to view or cater scheduled orders.
* **Smart Alert Snooze & Escalate (`X` button):** Riders can dismiss or snooze the banner/alarm for the current threshold. Future escalated urgency thresholds (e.g. progressing from 15m to 5m) automatically re-trigger the alarm and unhide the banner.
* **UI Mode Synchronization:** Switching between Classic UI and New UI dynamically evaluates and re-renders active scheduled delivery alert banners.

## Version 1.2.9 (2026-11-10)

### 1. Fix Catered Customer Chat Not Moving to Catering Folder
* **Instant In-Memory Roster Status Update:** Synchronously sets the catering rider's status to `Catering` and assigns the customer name in local memory (`globalState.rosterMembers`) before waiting for the network WebSocket echo. This eliminates the race condition where `getFastCaterer` or `renderRiderCustomerChatFeed` rendered prior to network receipt.
* **Resilient Key & PSID Thread Matching:** Enhanced `applyChatCaterUpdate` to normalize all target ID variants (`rawPsid`, `fb_${rawPsid}`, `messenger_${rawPsid}`, `id_${rawPsid}`) across Firebase RTDB (`customerChats` and `customerChatMeta`) and performs an exhaustive in-memory sweep across `cachedCustomerThreadsMap` by both normalized keys and customer name.
* **Eliminated Premature Fallback Wiping:** Removed destructive cleanup routines in `chatFeedRender` and `chatFeedListener` that erroneously demoted active catering threads back to `inbox` when background roster echoes were pending or when incoming delta updates were received.
* **Modern UI Customer Header Candidate Resolution:** Fixed `getThreadCustomerCandidates` in `chatFeedState` to properly inspect `modern-chat-room-title` in addition to legacy chat header elements, ensuring customer name resolution succeeds seamlessly in Modern UI.
* **Dual Category & Filter Synchronization:** Synchronizes both `modernChatCategory` and `activeRiderChatFilter` to `'catering'` upon catering, guaranteeing the customer card appears immediately in the Catering tab with the green rider outline and "YOU" badge.

## Version 1.2.8 (2026-11-10)

### 1. New UI (Modern Workspace) Set as Main UI
* **Default Application Workspace:** Promoted the New UI (modern split-screen workspace with live chats feed, color-coded badges, rotations lineup, and docked room) to be the primary, default UI for all riders and team members.
* **Seamless Auto-Migration:** Automatically transitions existing devices and fresh installs to the New UI without losing any sessions, settings, or credentials.
* **Instant Cold-Start Paint:** Added zero-latency pre-routing (`instant-session-modern`) and background styling to launch directly into the New UI with zero flicker or flash of the legacy interface.
* **Dual UI Toggle Preserved:** Riders who still wish to view the Classic layout can toggle it via the top header **"Classic"** pill or the Settings menu in the drill-down hamburger navigation.
* **Hardware Back Button Navigation:** Integrated Android hardware back button listeners to cleanly dismiss open Modern menus, drill-down popovers, and quick day-off modals.

## Version 1.2.7 (2026-11-10)

### 1. Fix Customer Chat Card Moving to Done When Catered
* **Reset Completion Metadata on Cater:** Fully resets all historical completion fields (`completedAt: null`, `completedByRiderId: null`, `status: 'active'`, `folder: 'catering'`) in Firebase RTDB and local memory cache when a rider caters an order.
* **Prevented False Stale Cleanups:** Fixed early returns in `getActiveRosterCaterer` and guarded `chatFeedRender` so returning customers who previously completed orders are never erroneously swept into the Done folder.
* **Folder Filter Alignment:** Strictly aligned all folder classification rules across Modern UI, Classic UI, and background resolvers to keep actively catered customers exclusively in the Catering tab.

## Version 1.2.6 (2026-11-10)

### 1. Automatic Catering Tab Switch & Instant Chat Room Loading
* **Auto-Focus Active Catering Room:** When a rider clicks **"Cater"** on any customer (from the chat header, the chat card action strip, or the catering prompt modal), the app now automatically switches to the **Catering** tab/category and immediately loads that customer's chat room.
* **Unified Experience Across Modes:** Works consistently in both Modern UI (`window.selectModernCustomerChat`) and Classic UI (`window.openRiderCustomerChatModal`).

### 2. Automatic Inbox Switch on Order Completion ("Done")
* **Immediate Queue Visibility:** When a rider marks an order as **"Done"**, the app automatically transitions to the **Inbox** tab/category so the rider can immediately view pending uncatered orders.
* **Streamlined Workflow:** Applied consistently across chat thread completion (`confirmAndExecuteDone`, `executeThreadDone`), swipe actions (`handleThreadSwipeDone`), and roster delivery completions (`completeSingleCateringCustomer`).

### 3. Catering Chat Card Selection & Lock Screen Fixes
* **Resolved Single-Card Stuck Bug:** Fixed an issue where clicking on any card other than the first one in the Catering tab was ignored or forcibly snapped back to the first card.
* **Normalized Chat Thread ID Matching:** Stripped Facebook and Messenger ID prefixes (`fb_`, `messenger_`) so `activeRiderChatCustId` accurately aligns with thread IDs during feed updates and re-renders.
* **Non-Destructive Listener Cleanup:** Cleaned up active room listeners without nullifying `activeRiderChatCustId`, ensuring locked chat cards stay selected and responsive to rider interaction.

### 4. Dynamic Theme Synchronization & Chat Box Contrast
* **Fixed Stuck Light Mode in Modern UI:** Resolved the issue where switching from Classic UI in light mode to Modern UI left the docked chat box stuck with Classic light mode styling.
* **HTML Root Theme Sync:** `applyModernTheme()` now dynamically synchronizes `<html class="dark">` and `<html class="light">`, root background colors, and color-scheme properties, ensuring Tailwind dark mode styles take effect immediately upon switching.
* **Seamless UI Mode Toggling:** Restores the user's saved Classic UI theme preference when toggling back to Classic UI.

## Version 1.2.5 (2026-11-08)

### 1. Google Maps Link Detection & Direct Native App Navigation
* **Fixed "Treated as Image" Bug:** Resolved the issue where customer-shared Google Maps links (`maps.app.goo.gl`, `maps.google.com`, `goo.gl/maps`, `maps.apple.com`, `waze.com`) or Facebook location attachments were mistakenly classified as photos and rendered into broken `<img>` tags.
* **Strict Map Link Filtering:** Chat renderers now strictly filter out map links from image lists, preventing HTML webpages from being fed into image elements.
* **📍 Dedicated Google Maps Location Card:** Map links now render as an interactive, styled Google Maps Location Card featuring:
  * A prominent location pin icon and customer's destination address/link.
  * An **"Open in Google Maps"** action button.
* **Direct Native Maps App Launch:** Tapping **"Open in Google Maps"** invokes native Android/Capacitor App URL handling (`App.openUrl`), launching the native Google Maps app directly on the rider's device for instant turn-by-turn navigation.

### 2. Miniature Visual Picture Thumbnails (~30 KB Preview)
* **Real Visual Previews Instead of Text Cards:** Replaced generic placeholder text cards (`[icon] Attached Photo [LOAD]`) with actual visual miniature picture previews (~30 KB compressed preview via Facebook's native CDN thumbnail or lazy-loaded miniature).
* **Instant Visual Recognition:** Riders can instantly recognize the customer's food photo, store item, or receipt directly in the message stream without having to blind-tap a placeholder button.
* **On-Demand Full HD Modal Viewer:** Tapping any miniature picture preview immediately opens the interactive, full-screen pinch-to-zoom HD image viewer (`openImageViewerModal`), loading full-resolution media only when explicitly inspected.
* **Album Photo Grid:** Multi-image attachments render in a clean visual grid where each photo is an interactive thumbnail that opens full-screen HD on tap.

### 3. Accurate Data Gathering & Monitoring Transparency
* **Elapsed Tracking Time Display:** The Data Usage Monitor now explicitly displays the exact elapsed monitoring duration (e.g. `⏱️ Monitored: 18 mins` or `2h 15m`) and the exact session start timestamp (e.g. `Tracking started: Nov 8, 7:05 PM`).
* **Real-Time Data Transfer Rate:** Displays active bandwidth consumption rate (e.g. `Rate: 1.2 MB/min` or `42.5 KB/min`) computed over the active measurement window.
* **Top Network Endpoints Profiler:** Added a dedicated **"Top Network Endpoints"** breakdown in the monitor, itemizing exact bandwidth consumed by each endpoint (e.g. `App Web Assets (Vite/PWA)`, `Supabase customer_chats`, `Facebook Messenger Graph API`, `Rider Roster RTDB`).
* **Accurate Code Bundle Attribution:** Reclassified Vite script bundles and PWA asset fetches from generic "System" into `App Updates & Code Bundles` for 100% transparency.

### 4. False Update Loop & Native Version Parity Fix
* **Resolved Persistent Update Loop:** Fixed the bug where the app repeatedly prompted riders with `May Mahalagang Base App Update (APK)! Bagong Bersyon: v1.2.5, Kasalukuyang APK: v1.2.0` even when the rider was already running the v1.2.5 update.
* **Decoupled Web OTA from Base APK Version Requirements:** Corrected `manifest.nativeVersion` in `version.json` to reflect the true minimum required native APK (`1.2.0`), so web OTA bundles never falsely trigger a full APK reinstall loop.
* **Synchronized Built-In Version Constants:** Updated `CURRENT_BUILT_IN_VERSION` to `1.2.5`, aligned Android Gradle `versionName` to `1.2.5` (`versionCode 125`), and enhanced `getCurrentAppVersion()` to prioritize active and stored OTA versions over stale native fallback values.

## Version 1.2.4 (2026-11-08)

### 1. On-Demand Image Thumbnail Mode (Tap-to-Download)
* **Zero-Egress Media Placeholders:** Attached photos and receipts in chat threads initially render in a sleek, lightweight thumbnail card (`📷 Attached Photo • Tap to download & view`).
* **Tap-to-Download Execution:** The full-resolution image is **strictly never downloaded** across cellular data until the rider explicitly taps the media card.
* **Instant Session Memory Caching:** Tapped images are cached in session memory and rendered inline permanently for that session, opening the full-screen interactive image viewer (`openImageViewerModal`) on tap for smooth pinch-to-zoom inspection.
* **Auto-Cache for Sent Photos:** Photos freshly taken or dispatched by the active rider within 2 minutes display immediately without requiring a tap.
* **Estimated Mobile Data Savings:** Eliminates up to 80–90% of chat thread media downloads, saving several gigabytes per day across all active riders.

### 2. Locked Catering Chat Room (Other Riders' Customers)
* **Zero-Bandwidth Protection in Catering Folder:** In the **Catering** folder, if a customer is being actively catered by another rider, tapping their chat card no longer queries or downloads messages from Supabase or Firebase.
* **Locked Chat Room Screen:** Instead of downloading the message history, the chat room displays an informative lock screen:
  * Shows customer name and avatar.
  * Displays: `Chat Room Locked: This customer is currently being catered by [Rider Name]. Messages and photos are not downloaded while locked to save mobile data.`
  * Prominent button: **🔓 Unlock & Load Chat**.
* **One-Click Explicit Unlock:** Clicking **🔓 Unlock & Load Chat** securely unlocks the conversation for that session and queries messages on demand.
* **Left List Lock Badge:** Unassigned catering cards clearly display an amber `LOCKED` badge alongside other indicators, so riders instantly know which chats belong to them (`YOU`) and which are locked (`LOCKED`).

### 3. Light Mode Contrast & Dynamic List Legibility Fixes
* **Dynamic Login List Polish:** Restyled dynamic rows generated by `renderModernLoginsTab()` with crisp white background cards (`bg-white dark:bg-black/40`), bold slate-900 rider names, dark slate timestamps, and solid dark emerald "On Duty" indicators.
* **Dynamic Catered Customer List Polish:** Restyled dynamic cards generated by `renderModernCateredTab()` with clean white backgrounds, high-contrast bold slate-900 customer titles, dark emerald delivery badges, and high-contrast timeline markers.
* **Active Tab Descendant Selector Enforcement:** Added CSS rules (`nav button.border-b-emerald-400 *`) and JS theme checks so that active tabs (`Rider Login List`, `Live Chats Feed`, etc.) always render with bold dark emerald text (`#047857`) in Light Mode without washed-out cyan tinting.

## Version 1.2.3 (2026-11-08)

### 1. High-Contrast Light Mode Legibility Overhauls (New UI)
* **Catered Customer List Contrast Fix:** Replaced washed-out yellow/amber text with crisp, bold slate-900 typography (`#0F172A`) for all customer names. Restyled rider delivery chips with soft mint backgrounds and solid dark emerald typography (`#047857`). Enhanced start, receipt, and done timestamps alongside duration badges (`⏱️`) for 100% legibility in bright daylight.
* **Rider Login List Restyling:** Eliminated murky dark translucent rows inside light mode. Replaced them with crisp white/slate card surfaces (`#F8FAFC`) featuring bold slate-900 rider names, dark slate Time-In timestamps (`#1E293B`), deep emerald "On Duty" indicators, and high-contrast red "Not Logged In" headers.
* **Navigation Tabs Legibility:** Fixed washed-out active tab text on `Rider Login List`, `Live Chats Feed`, `Lokalex Rider Rotations`, and `Catered Customer List`. Active tabs now display bold forest green text (`#065F46`), an emerald bottom indicator (`#059669`), and a soft mint background.
* **Bottom Status Footer Bar Polish:** Upgraded `Available`, `Catering`, `Break`, `End`, and `Gross: P0` buttons with high-contrast text, legible borders, and solid active states.

### 2. Live Mobile Data Usage Monitor & Network Profiler
* **Live Network Traffic Interceptor (`src/utils/dataUsageTracker.js`):** Built an automated data tracking engine that measures cellular and WiFi data consumption across all app network calls (REST queries, Supabase Realtime CDC, WebSockets, Facebook Graph API, and media downloads).
* **Live Header Data Pill (`#modern-header-data-pill`):** Integrated a real-time data consumption indicator in the top header toolbar next to the battery badge (e.g. `📊 14.2 MB`), allowing riders to monitor app data usage at all times.
* **Feature Data Breakdown:** Categorizes data consumption across 7 core app modules:
  * `💬 Customer Chats & Media`
  * `📖 Restaurant Menus & Photos`
  * `🚴 Rider Rotations & Status Sync`
  * `🧾 Receipts & Catering Logs`
  * `📍 Directory & Maps`
  * `🔄 App Updates (OTA Packages)`
  * `⚙️ System & Auth Configuration`
* **Multi-Window Time Filtering:** Riders can filter and analyze their data usage across:
  * **10 Minutes** (`10m`)
  * **30 Minutes** (`30m`)
  * **1 Hour** (`1h`)
  * **5 Hours** (`5h`)
  * **1 Day** (`1d`)
  * **1 Week** (`1w`)
  * **1 Month** (`1mo`)
* **Top Consumer Highlight & Progress Bars:** Highlights the single biggest data-consuming feature with visual colored percentage bars and exact KB/MB metrics.
* **Convenient Access:** Accessible by tapping the header data pill or from the Modern Hamburger Menu (`Settings -> Data Usage Monitor`).

## Version 1.2.2 (2026-11-08)

### 1. Fix: Customers in Inbox Marked as Being Catered
* **Strict Active Catering Validation:** Fixed `getActiveRosterCaterer` in `chatFeedState.js`. Previously, a loose fallback matched any thread if the rider named in older metadata had `status === 'Catering'`, even if that rider was currently catering a completely different customer. The fallback is now strictly restricted to threads explicitly inside the `catering` folder with verified customer name or ID matching.
* **Auto-Clear Stale Rider Assignment on Move to Inbox:** Updated `processCustomerChatMetaData` so that when a thread has `folder === 'inbox'`, all catering metadata (`cateredByRiderName`, `cateredByRiderId`, `cateredBy`, `forcedBy`, and `isForcedCater`) is immediately sanitized to `null` and `false`.
* **Database & Memory Reopen Thread Sanitization:** Updated `reopenThreadToInbox` in `chatFeedRender.js` to explicitly wipe out catering assignments from both Supabase Realtime/REST (`customerChats` / `customerChatMeta`) and in-memory caches when a thread is reopened to Inbox.
* **Modern UI & Classic UI Badge Suppression:** Ensured that cards in the Inbox category never render catering badges, green cater highlights, or amber catering pills, ensuring Inbox stays 100% clean.

### 2. Modern Workspace UI: Light / Dark Mode System
* **Light / Dark Mode Header Button:** Added a responsive theme toggle button (`#modern-theme-toggle-btn`) in the Modern UI header toolbar with dynamic Sun/Moon iconography.
* **High-Contrast Light Theme Palette:** Designed and implemented a complete Light Mode theme (`.modern-theme-light`) for all Modern UI views:
  * **Header & Profile Bar:** Clean crisp white surfaces with slate-900 typography, subtle borders, and styled battery/clock indicators.
  * **4-Tab Navigation & Badges:** High-contrast tab buttons with soft emerald active indicator tabs and legible badge counts.
  * **Message Categories Filter Bar:** Polished category pills (`Inbox`, `Catering`, `Store`, `Follow Up`, `Done`, `Applicant`) with high contrast in both active and inactive states.
  * **Customer List Feed:** Elevated card styling, crisp customer names, legible message previews, and clear status badges.
  * **Live Chat Room & Composer:** Clear white incoming bubbles, soft gray card backgrounds, legible timestamps, and styled text composer input.
  * **Lokalex Rider Rotations:** Restyled 3-column rotation boards (`Available`, `Catering`, `Break`), TL badges, and gross revenue chips with high contrast text.
  * **Rider Login List:** Clean white shift status cards for `Clocked-In Today` and `Clocked-Out` with prominent Time-In displays.
  * **Catered Customer List:** Crisp customer delivery cards with fees and timestamps.
  * **Bottom Status Footer:** Styled footer dock (`Available`, `Catering`, `Break`, `End`, and Gross Total pill) optimized for daylight visibility.
* **Persistent Setting:** Theme selection is automatically saved in `localStorage` (`lokalex_modern_theme`) and maintained across app launches and reloads.

### 3. Roster Table Bandwidth Optimization (94% Payload Cut)
* **Removed Heavy Base64 Avatars:** Stripped 15–40 KB embedded Base64 photo strings from the `roster` and `riders` database tables and converted them to lightweight UI avatar references.
* **Reduced Status Sync Payload:** Shrank the entire `roster` table size from ~165 KB down to ~10 KB per status sync, saving ~155 KB per sync for every active rider and slashing cellular bandwidth consumption.

### 4. Store Menu Binary Caching & Supabase Storage Integration
* **Client IndexedDB Image Caching:** Implemented automatic IndexedDB binary caching (`menuImagesCache`) for menu photos so they are downloaded only once and served offline/locally on repeat views or dispatches.
* **Cloud Storage Upload Support:** Connected `uploadImage` in `src/utils/imageUpload.js` to direct Supabase Cloud Storage (`store-menus`, `avatars`, `chat-media`), eliminating inline Base64 storage in database tables.

### 5. Supabase Logs & Diagnostics Summary
* **Statement Timeout Root Cause:** Investigated `supabase_logs.csv` and `supabase_logs_(5).json`. Statement timeouts (57014) and 500 errors were traced to Node diagnostic scripts running full-table queries against multi-megabyte `store_menus` tables. Real-world rider mobile traffic showed 100% healthy 200/201/204 response rates with zero timeouts.

## Version 1.2.1 (2026-11-08)

### 1. Shift Time-In Reset Bug Fix (Preserving Shift Start Across Breaks & Re-logins)
* **Preserved Initial Time-In Across Breaks:** Eliminated the faulty `availableTimestamp` heuristic in `renderModernLoginList`, `openModernRiderProfile`, and `openRiderInfoModal`. Previously, if a rider had been on shift for over 30 minutes, took a break, and returned to Available, their Time-In was erroneously overwritten with the timestamp of when they finished their break. Time-In is now strictly anchored to their genuine shift start (`firstLoginTime` / `loginTime`).
* **Preserved Time-In on End-Shift Resume:** Fixed `updateRosterStatusData` so that when a rider ends shift for a couple of minutes and clocks in again on the same day, their `loginTime` and `firstLoginTime` are preserved from their morning shift start rather than being replaced with the resume timestamp. Session elapsed minutes are tracked via `sessionLoginTimestamp` without resetting their official shift Time-In.

### 2. Direct Catering Transition & Login List Auto-Healing Loophole Fix
* **Eliminated the Catering Shift-Start Loophole:** Fixed `updateRosterStatus` and `updateRosterStatusData` where `recordLogin` was previously only triggered if `status === 'Available'`. If a rider was on End Shift and directly tapped "Catering" (or was assigned catering by an Admin/TL, or catered a customer from chat), `recordLogin` remained false, leaving the rider unrecorded in the `logins` table and missing from the Login List.
* **Auto-Healing for Active Caterers:** Both `Available` and `Catering` statuses now automatically trigger `recordLogin = true` if the rider is starting shift or has no active login record today. Added an active auto-healing check in `renderModernLoginsTab` so that any rider actively catering or available is immediately guaranteed a login record in the database and visible in the Login List.

## Version 1.2.0 (2026-11-08)

### 1. Massive Mobile Data & Supabase Egress Reduction (~95% Bandwidth Cut)
* **Fixed Runaway Chat Sync Loop (`syncIncomingMessageFromMeta`):** Fixed a timestamp comparison bug (`lastMsgTime > newestLoadedTime - 3000`) and `"You: "` prefix mismatch that previously caused every rider's phone to re-query the active customer's chat history on every single global metadata update. Added strict signature deduplication so active chats only fetch when genuinely newer messages exist.
* **Eliminated 50-Row Over-Fetching (`supabaseDb.js`):** Removed the `Math.max(query.limit * 3, 50)` multiplier in `handleCustomerChatsOnce` and switched to indexed `room_id` lookups, cutting per-thread message queries from 50 rows (~4–5 MB) down to 10–12 rows.
* **Eliminated Duplicate `.on('child_added')` Initial Reads:** Prevented `deltaQuery.on('child_added')` and `liveQuery.on('child_added')` from executing a second redundant HTTP `SELECT` query immediately after `once('value')`.
* **Room-Scoped Realtime CDC & In-Memory Document Caching:** Scoped `customer_chats` Realtime Postgres CDC channels to the active `room_id` (`room_id=eq.<custId>`) so riders no longer download other riders' menu photo bursts over WebSockets. Added in-memory `docCache`, `globalCustomerMetaCache`, and `globalCustomerChatsMsgCache` so single-document updates and status changes (`sent`/`seen`) execute with zero pre-update `SELECT` egress.
* **Automatic Base64-to-CDN URL Replacement & Lightweight DB Previews:** Outbound receipts and menu gallery photos now deliver full high-resolution images to Facebook Messenger while storing lightweight previews in `customer_chats` and automatically replacing base64 strings with 100-byte Facebook CDN URLs once delivered.
* **Cached Page Access Token & Throttled Presence/Reconnects:** Cached `adminSettings/facebookApis` in memory (`getFbPageAccessToken`), throttled `markChatThreadSeen` and `resyncActiveSubscriptions`, and eliminated redundant unread metadata writes when opening already-read threads.

## Version 1.1.9 (2026-11-08)

### 1. Fix False Message Send Failures (Facebook Messenger Delivery)
* **Eliminated Premature Timeout:** Resolved the issue where messages successfully sent to customers on Facebook Messenger were erroneously marked as `Sending failed • Retry` in the app. Fixed the client timeout logic so it strictly applies only to active sending states (`status === 'sending'`) and never overrides delivered or sent messages.
* **Extended Cellular Timeout Window:** Increased the webhook bridge timeout from 15s to 35s to prevent client abortions while Meta Graph API processes high-resolution media or handles high cellular latency.
* **Automatic Echo & Graph API Healing:** When Facebook delivers an echo webhook or thread sync confirms delivery, the app automatically reconciles and heals any pending or falsely failed bubble back to `Sent`, clears the error badge, links the authentic Facebook message ID (`mid`), and synchronizes the real status to the database.

### 2. UI Polish & Button Animations
* **Smooth Refresh Animations:** Added active `fa-spin` spinning animations and responsive click transitions to the **Refresh Chats** button in the Modern UI message categories bar and the **Refresh Rotations** button in the rotations toolbar.
* **Universal Rotation Refresh:** Ensured all users (Admins, Team Leaders, and regular Riders) have an accessible, animated refresh button in the Modern Rotations tab to instantly sync the latest lineup.
* **Interactive Resend / Retry Feedback:** Modernized the failed message **Retry** button with an animated spinner (`fa-arrows-rotate fa-spin`), active press animation, and immediate visual status updates upon retrying.

## Version 1.1.8 (2026-11-07)

### 1. Restaurant Menu Directory On-Demand Download & Dispatch Fix
* **Eliminated Menu Send Failures:** Resolved the bug where riders were unable to send menu pictures to customers (`⚠️ No saved menu photos found`) or view menus (`[View]`) when menu photos had not yet been cached locally.
* **On-Demand Auto-Download:** Tapping `[Send All]` or `[View]` now automatically detects lightweight metadata stubs, triggers an instant background fetch with visual progress indicator (`⏳ Downloading [Store] menu photos...`), caches the real images in IndexedDB and RAM, and seamlessly dispatches the high-resolution menu photos to the customer.
* **Multi-Key Fallback:** Added comprehensive multi-candidate key resolution (`stores_<name>`, normalized slugs, composite keys) across IndexedDB and cloud database so no store menu is ever missed.

### 2. Customer ID Resolution & Instant Chat History Loading
* **Fixed False "No messages yet" from Rider Rotations:** Clicking a customer's name in the Lokalex Rider Rotation tab or Modern Workspace now automatically resolves the customer's true ID (e.g. Meta Messenger PSID `fb_...`) from `cachedCustomerThreadsMap`. This ensures full chat history (e.g., all 29+ messages) loads immediately instead of querying the customer's name as an invalid room ID.
* **Feed Card Layout Polish:** Refined the "YOU" rider customer badge in the Catering feed card header so it remains clean and never squashes customer names on narrow mobile screens.

### 3. Database Health & Egress Optimization
* **PostgreSQL Alias Column Guide (`last_updated`):** Provided the direct SQL alias for `customer_chat_meta.last_updated` to completely eliminate older APK 400 Bad Requests and drop Postgres errors from 752 to 0.

## Version 1.1.7 (2026-11-07)

### 1. TL Supervisory Powers in Rider Rotation
* **Restored Force Status Dropdowns for Team Leaders:** Resolved an issue where Team Leaders (TL) were missing supervisory dropdowns (Available, Catering, Break, End Shift) in the Lokalex Rider Rotation tab.
* **Enriched Rider Roster Cache:** Synced `ridersAccountMap` directly with roster data to ensure TL permissions persist across all live updates.

## Version 1.1.6 (2026-11-07)

### 1. Menu & Receipt Photo Delivery (Preceding Text Elimination)
* **Pure Image Dispatch:** Fixed an issue where sending a restaurant menu photo or digital receipt to Facebook Messenger dispatched a text message payload alongside or before the image, causing Meta Graph API upload errors or blocked photo delivery.
* **Separated Caption Guard:** Outbound menu photos and receipts to Messenger now strictly dispatch as clean, pure image payloads (`text: ""`, `skipSeparateCaption: true`), ensuring 100% reliable image delivery to Facebook customers without Meta parameter rejections.

### 2. Chat Conversation History Loading & Empty State Fix
* **Eliminated False "No messages yet" State:** Fixed a bug where conversations with existing chat history (e.g. captured messages and metadata) prematurely displayed "No messages yet." when opened.
* **Network Timeout & Recovery:** Removed the aggressive 3-second timeout that falsely overwrote the message container with an empty message state during slower mobile network queries. If database queries take longer or encounter cache misses, loading states remain intact, and automatic Meta Graph API sync is triggered to recover chat history directly from Facebook.
* **Enhanced Supabase Room Query Matching:** Updated database message reads to robustly match both `room_id` and customer ID prefixes (`id.like.<custId>_*`), preventing missed historical messages across all thread formats.
* **Feed Card Customer Badge Polish:** Optimized the "Your Customer" badge layout on mobile screens in the Live Chats feed so customer names and message snippets remain clear, prominent, and readable without horizontal compression.

### 3. Team Leader (TL) Powers in Lokalex Rider Rotation
* **Restored Force Status Actions for Team Leaders:** Resolved an issue where Team Leaders (e.g. Mark) could not see or access the "⚡ Force Action" controls (Available, Catering, Break, End Shift) in the Lokalex Rider Rotation view.
* **Unified Permission Targeting:** Updated `canForceCaterTarget` and `isTL` to recognize Team Leaders across all login configurations and grant status change dropdowns when `canForceStatus` is enabled by Admin. Team Leaders can now seamlessly manage regular roster lines directly within the rotation view.

## Version 1.1.5 (2026-11-07)

### 1. High-Resolution Digital Receipt & QR Scanner Fix
* **Eliminated Receipt Blur & Garbled Text:** Fixed the bug where clicking "Send Receipt Directly" or "Send to Customer" dispatched a low-resolution, blurry receipt. Vertical receipts are now protected from aggressive downsampling, preserving 1200px–1380px native canvas resolution with high-fidelity 0.94 JPEG encoding.
* **100% Detectable GCash QR Code:** Integrated bundled vector QR code generation with standard 4-module quiet zones and high-contrast boundaries. QR codes on dispatched receipts are now razor-sharp, instantly scanning across GCash and bank scanner apps without fail.
* **Direct High-Res Messenger Dispatch:** Outbound receipt image data URLs sent to Facebook Messenger via Meta Graph API and Cloudflare Worker retain full readability and uncompressed clarity without double-lossy compression.

### 2. Live Chat Interface Cleanup
* **Removed Floating Cart Button:** Removed the redundant floating `🛒 Cart` button inside the active chat view that previously hovered over messages. Riders continue to have seamless access to Smart Cart via the persistent `🛒 Go to Cart` header bar banner.

### 3. Catering Folder Pinning & Vibrant Green Customer Highlight
* **Catered Customer Card Pinned to Top:** In the `Catering` folder of Live Chats Feed, the customer thread actively assigned to and catered by the logged-in rider is automatically moved to the very top of the list.
* **Distinctive Green Highlight Border:** Added a vibrant, unmistakable green highlight border (`border-2 border-emerald-400/500`) with an emerald glow and "Your Customer" indicator around the rider's active catering customer card, enabling instant recognition at a single glance.

## Version 1.1.4 (2026-11-07)

### 1. Facebook Messenger Delivery Integrity & False "Seen" Elimination
* **Strict Message ID (`mid`) Verification:** Eliminated the bug where a message that failed to reach Facebook was falsely marked as "Seen" or "Delivered". Outbound messages to Messenger now strictly require a confirmed Meta message ID (`mid`) before they can ever transition to "Sent", "Delivered", or "Seen".
* **Initial Sending Clock State:** Messages to Messenger now begin in a genuine `sending` state (`🕒 Sending...`) instead of optimistically assuming instant delivery.
* **Auto-Timeout & One-Tap Retry:** If Facebook Meta Graph API or the Cloudflare Worker bridge does not respond or times out within 12 seconds, the message bubble automatically displays a high-visibility `⚠️ Sending failed • Retry` button so riders and admins can immediately re-send without losing text.
* **Webhook Read-Receipt Guard:** Fixed the Cloudflare webhook server and local webhook workers to never mark unconfirmed or failed messages as "Seen" when processing customer read receipts (`watermark`).

## Version 1.1.3 (2026-11-07)

### 1. Database Stability & Zero PostgreSQL Errors (752/hr Fix)
* **Native Foreground Service Query Fix (`customer_chat_meta`):** Resolved PostgreSQL Error 42703 (`column customer_chat_meta.last_updated does not exist`) in `LokalexForegroundService.java`. Incremental background polling queries now strictly sort and filter by the correct PostgreSQL `updated_at` column, returning HTTP 200 OK across all rider background cycles.
* **Store Menus Statement Timeout Fix:** Resolved HTTP 500 / PostgreSQL 57014 (`statement timeout`) during store menu reads. Standard `store_menus` queries now automatically filter out heavy gallery blobs (`smg__%`), keeping query execution time below 30ms and completely eliminating timeouts.
* **Full Database Query Verification:** Verified all 293 runtime database paths across the application against live Supabase tables, achieving a 100% pass rate (293 OK, 0 FAILING).

### 2. UI Polish & Header Navigation
* **Cleaned Hamburger Popover Profile Header:** Removed the redundant "Classic UI" button inside the floating hamburger popover now that the switch is prominently featured in the top header bar next to the battery indicator.
* **Admin Settings Menu High-Contrast Icon:** Confirmed crisp `<i class="fa-solid fa-user-shield"></i>` icon rendering for Admin Settings (A–Z).

## Version 1.1.2 (2026-11-06)

### 1. Database Egress Optimization & 95% Bandwidth Reduction
* **Eliminated Runaway 45s HTTP Watchdog Polling:** Removed continuous background polling intervals for customer chat meta and roster lineup that previously fired over 20,000 HTTP queries per day. The app now relies 100% on native Supabase Realtime WebSocket streaming (broadcast + CDC).
* **Screen Unlock & Lifecycle Resync Throttling:** Switching apps, locking/unlocking the phone, or returning from Google Maps no longer blasts PostgREST with full table queries if the WebSocket connection is active and healthy. Resync is safely throttled to a minimum 60-second cooldown.
* **On-Demand Store Menu Galleries:** Eliminated the startup batch download of all 33 full store menu galleries. The app now boots in milliseconds using a compact metadata index (`smg__meta_index`), and loads individual store pages on demand only when a specific store is opened.
* **Catered History & Receipts Delta Stream Windowing:** Reduced the initial boot fetch window from 120 historical records down to 40 recent shift records, slashing initial startup payload by ~67%.
* **Presence Heartbeat Optimization:** Tuned chat viewing presence keepalive from 15s to 25s, reducing continuous database row rewrites and PostgreSQL WAL growth by 40% without sacrificing real-time viewer detection.
* **Weak Signal / 3G Protection:** By freeing cellular bandwidth from continuous megabyte REST queries, riders on weak 3G mobile data (such as Allan at 12:00nn) maintain responsive status updates, instant Time-Ins, and reliable chat receipt delivery.

## Version 1.1.1 (2026-11-06)

### 1. Modern Workspace Header Layout Polish
* **Removed PiP Floating Button:** Removed the `[PiP]` button from the modern header bar to free up header space and prevent accidental touches.
* **Relocated Classic UI Button:** Moved the Classic mode switch to the far right (where PiP used to be, following Battery) and converted it into a sleek, clean amber button clearly labeled **Classic**.
* **Eliminated Header Truncation:** Moving the switch button to the right gives rider and admin greeting names ample horizontal breathing room on mobile devices.

### 2. Admin Settings Menu Icon Fix
* **Crisp FontAwesome Shield Icon:** Fixed the blank icon circle in the Facebook-style Hamburger Menu for **Admin Settings (A–Z)** by replacing the unsupported platform emoji with an official, high-contrast `<i class="fa-solid fa-user-shield"></i>` icon.

## Version 1.1.0 (2026-11-06)

### 1. Resilient Optimistic Status Handshake & Background Outbox Auto-Sync
* **Zero-Delay Time-In & Status Handshake:** Tapping **Time In**, **Available**, **Break**, or **End** updates local state, IndexedDB device cache, and the UI immediately (0ms latency) with the exact timestamp.
* **Weak Signal & Flaky Cellular Resilience:** Eliminates the bug where poor 2G/3G connections or packet drops caused the app to fail or reject rider login (e.g., Allan at 12:00nn). The app no longer throws blocking errors or reverts rider status; pending mutations are safely captured in a persistent offline outbox (`lokalex_status_mutation_outbox`).
* **Automated Fast-Retry Sync Worker:** Outbox mutations automatically retry and sync to the cloud database every 4 seconds as soon as the cellular connection is restored.
* **Top Header Live Handshake Status Pill:** Added a live status indicator next to the header clock (`🟡 Syncing...`, `🟢 Synced`, `🔵 Saved (Syncing)`) for transparent feedback on weak connections.

### 2. Universal 95% Photo & Receipt Downsampling (Data Saver Mode)
* **Automatic Client-Side Canvas Compression:** Integrated `compressImageToDataUrl` in `imageUpload.js` to downsample all camera photos and delivery receipts to max 720px width at 0.45 JPEG quality (~35 KB–50 KB).
* **High-Speed Uploads on Cellular Data:** Prevents 3 MB–8 MB raw smartphone camera images from congesting database rows and wasting mobile data plans, speeding up chat receipt delivery to under 1 second.
* **HD Mode Toggle:** Riders and admins who need higher resolution for fine print can still switch on HD mode (1080px / 0.70 quality).

### 3. Cache-First Service Worker Media Caching
* **Offline Audio & Static Asset Storage:** Added a dedicated `CacheFirst` route in `sw.js` for images, icons, and audio chimes, storing them locally for up to 30 days. Repeat visits and notifications consume zero cellular data.

### 4. Fluid Touch Momentum Scrolling on Modern UI Tabs
* **Full Mobile Scrolling Parity:** Unlocked seamless vertical momentum scrolling (`touch-action: pan-y; -webkit-overflow-scrolling: touch; overscroll-behavior-y: contain;`) across all four tabs: Live Chats Feed, Lokalex Rider Rotations, Rider Login List, and Catered Customer List.
* **Eliminated Squished Layout on Rider Login List:** The "Logged IN" container expands naturally on mobile devices so riders can scroll directly down to Not Logged In and the Rider Profile Inspector without getting trapped by nested scrollbars.

### 5. Chat Delta Sync & Double-Write Elimination
* **Atomic Batch Chat Loading:** Opening a customer conversation loads cached messages atomically rather than rendering bubble-by-bubble. Realtime `.on('child_added')` is anchored strictly to future timestamps.
* **50% Metadata Write Reduction:** Removed redundant dual-writing to `customer_chats` for chat metadata, routing writes exclusively to `customer_chat_meta`.

## Version Adobo (2026-11-06)

### 1. Available Queue Cooldown Countdown Timer
* **Rotations Queue Cooldown Badges:** In Modern UI Tab 2 (`Lokalex Rider Rotations`), riders who set their status to Available now display a real-time countdown badge (`⏳ mm:ss`) throughout their queue cooldown period (e.g. 10 minutes).
* **Live 1-Second Ticker:** Updates cooldown remaining times live without re-rendering the DOM or resetting scroll position; automatically resorts the queue when cooldown expires.
* **Status Dock Integration:** If the active logged-in rider is Available and in cooldown, the bottom status dock button (`#modern-btn-status-avail`) shows the live cooldown timer badge.

### 2. Complete Catering Customer Card & Admin Controls (Old UI Parity)
* **Customer Time & Quick Chat Link:** Catering cards display `👤 CustomerName ( • hh:mm AM [xm] )`; tapping the customer title directly navigates to their chat thread.
* **Forced Cater Badges:** Accurately renders `⚡ Force Catered (Self)` or `⚡ Force Catered (AdminName)`.
* **Action Buttons:** Added `[✓ Done]`, `[🔗 Link]`, `[🗺️ Map]`, `[🔀 Swap]`, `[⊘ Void]`, `[✏️ Edit]` (admin/TL), and `[📥 Get]` (rider claim) matching the old UI design and role permissions.
* **Admin Header Actions:** Rider card headers in Catering and Break include the `⚡ Action` dropdown for status overrides and voiding active orders.

### 3. Fixed Modern Rider Login List Empty Display
* **Scope Initialization Fix:** Resolved an uncaught `ReferenceError` caused by an undefined `roster` reference inside `renderModernLoginsTab()` that interrupted list population.
* **Timestamp & Resume Guard:** Hardened session resumption logic against string and `NaN` timestamps to prevent calculation errors.
* **Defensive Rendering:** Wrapped both Logged In and Not Logged In item mappers in try/catch blocks with clean empty states.

### 4. Fixed "Send All" & "Send Rate" Confirmation Modals in New UI
* **Modern UI Chat Detection:** Updated `isChatCurrentlyActive()` in `directoryGalleries.js` and `directoryRouting.js` to recognize embedded customer chats in the New UI instead of only checking classic modal visibility.
* **Customer Name Resolution:** Dynamic `getEffectiveChatCustomerName()` resolves the active recipient name from `#modern-chat-room-title` or `#rider-chat-cust-name`.
* **Confirmation Modal Trigger:** Tapping "Send All" in Restaurant Menu Directory or "Send Rate" in Rates Directory now reliably displays the confirmation popup modal.
* **Toast Visibility Elevation:** Elevated notification container z-index to `10000050` so toasts are never hidden beneath modals.

## Version Bulalo (2026-11-06)

### 1. Fix Receipt Customer Defaulting to "Sample" & 0 Commission
* **Active Customer Auto-Binding:** Resolved the bug where creating a receipt for an actively catered customer defaulted to "Sample", preventing the receipt from being credited to the rider and resulting in 0 commission when marked done.
* **Wizard Customer Auto-Sync:** In `setupWizardClientDetails()`, the checkout wizard now strictly verifies active catering sessions and automatically binds to the actively catered customer instead of retaining `"Sample"`.
* **Smart Cart Slot & Customer Selector Priority:** In `getEffectiveCartClient()` and `renderCartCustomerSelector()`, active catering assignments are prioritized over sample receipts and displayed at the top of the dropdown selector.
* **Catering Initiation Auto-Sync:** Starting a catering order in `confirmCateringStatus()` and modern chat room actions (`goToCustomerCartFromChat`, `caterCurrentChatCustomer`) immediately synchronizes smart cart slots 1:1 and sets the active cart customer name.
* **Receipt Finalization Guard:** In `generateFinalReceipt()` and `completeReceiptDone()`, actively catered customer names are automatically preserved even if the name input is temporarily cleared.

### 2. New Inspector Account Type with Full Admin Powers
* **Inspector Role Integration:** Added the `Inspector` account type in Manage Profile, Create Rider Modal, Quick Change Role dropdown, and Admin Roster settings.
* **Unrestricted Admin Powers:** Inspector accounts have full admin capabilities, unrestricted feature access, and directory credit exemptions (`Exempt (∞)`).
* **Roster Rotation & Login List Exclusion:** Inspectors are completely hidden from the rider login list, active lineup, and rotation queues as they are inspectors/admins and not delivery riders.

## Version Sisig (2026-11-06)

### 1. Eliminated Duty Time Served Loophole on Sign-Out & Resume
* **Stopped Clock on Sign-Out:** When a rider signs out, logs out of their device, or sets their status to End, duty time tracking now strictly stops counting immediately.
* **Multi-Session Shift Continuity:** When a rider returns later in the day to continue their shift (e.g. Ron logging in at 4:04 AM for a few seconds, logging out, and resuming at 7:09 AM), the app now starts a fresh session timer for the resumed period (`07:09 AM`) and accumulates only the actual minutes worked across past sessions.
* **Instant Session Resume Heuristic:** Automatically detects and displays the actual active resumption time in both the Modern Rider Login list and the Rider Profile Inspector, eliminating the inflated hours bug.
* **Universal Logout Auto-Clockout:** Added automatic clock-out triggers to `logout()` and `executeUniversalLogout()` so logging out of the device properly sets shift status to End and persists exact duty minutes to the database.

## Version Lechon (2026-11-06)

### 1. Preserved Edited Chat Messages & Revert Protection
* **Guarded Edited Messages on Reply:** Fixed the issue where customer messages indicated as edited (`📝 edited` badge) had their edits removed and reverted to pre-edit text whenever a rider or customer sent a message.
* **Meta Graph API Revert Guard:** Meta Graph API `GET /messages` serves static pre-edit historical bodies; guarded `syncCurrentThreadFromMetaGraph`, `syncIncomingMessageFromMeta`, `child_added`, `child_changed`, and `sendRiderToCustomerChat` to strictly preserve edited message text, `originalText`, `isEdited: true`, and edit timestamps.
* **Webhook Server Dual-Write Integrity:** Updated `cloudflare-worker-supabase.js` and `cloudflare-worker.js` to persist `originalText` in message_edit payloads to guarantee the `Original:` strikethrough diff block displays accurately across devices.

### 2. Modern Workspace: Category Auto-Select & Clean Empty State
* **Folder Switching Auto-Open:** Selecting any folder (Inbox, Catering, Store, Follow Up, Done, Applicant) automatically opens the first customer thread card in that folder.
* **Zero-Thread Clear:** If a folder has no open conversations (e.g., "No threads in catering"), the right-side chat room is instantly cleared to a clean placeholder rather than lingering on the previous thread.
* **Instant Category Card Migration:** Moving a thread (Catering, Follow Up, Done, Inbox) immediately removes it from the current folder without requiring manual folder switching.

### 3. Rider Login List & Profile Inspector Enhancements
* **Inline Inspector Navigation:** Clicking a rider in the Modern login list populates the bottom Rider Profile Inspector and smoothly scrolls directly to it without opening the full modal.
* **One-Tap Phone Call:** Made the mobile contact number in the Rider Profile Inspector clickable (`tel:`) with a quick-dial `[📞 Call]` button.
* **Scheduled Day-Off Indicators:** Displays each rider's assigned day-off (e.g., `Every Sun`, `Every Wed`) next to their name. Unassigned riders show a `[+ Set Day-Off]` button.
* **Role-Based Day-Off Access:** Riders can only view/edit the day-off button beside their own name, while Admins retain full visibility and scheduling controls for all riders.
* **Animated Vacation Status:** If a rider's scheduled day-off falls on the current day, an animated vacation badge (`🏖️ Day Off`) pulses with a bouncing beach umbrella icon.

### 4. Direct Feed Sources Lock/Unlock Control
* **Header Lock Button:** Added `[🔒 Locked]` / `[🔓 Unlocked]` toggle button directly beside `[🎛 Sources]` in the Modern UI header to easily manage filter lock protection without error toasts.

## Version Kare-Kare (2026-11-06)

### 1. Modern Workspace UI & Seamless Dual UI Switcher
* **Dual UI Toggle:** Added an instant `✨ New UI` switch button at the upper right corner of the classic header, alongside persistent `Classic UI` switches in the modern header and Facebook-style drill-down menu.
* **Modern Workspace:** Introduced a high-performance 4-panel workspace featuring:
  - **Live Chats Feed:** Split-pane interface with customer thread cards on the left (with swipe actions) and an embedded real-time chat room on the right.
  - **Message Categories:** Quick filtering across Inbox, Catering, Store, Follow Up, Done, and Applicant. Category pill counters and colored unread indicators now automatically hide when counts are 0, only highlighting when actual unread messages arrive.
  - **Movable Floating Cart:** A draggable `🛒 Cart` bubble strictly bounded within the active chat room so riders can quickly open and edit cart items during conversations.
  - **Facebook-Style Drill-Down Menu:** Nested interactive menus for Rider Settings, Quick Actions (Smart Cart, Advance Order, Commission), Directories (Stores, Riders, Customers, Rates), and Pathfinder.
  - **Rider Status Dock:** Persistent bottom bar showing live rotation status (Available, Catering, Break, End) and today's accumulated gross earnings.

### 2. Live Feed Sources Lock & Misclick Protection
* **In-Header Lock/Unlock Control:** Added a dedicated `[🔒 Locked]` / `[🔓 Unlocked]` toggle button right beside the `[🔀 Sources]` filter in the Modern UI Message Categories bar.
* **Direct Filter Unlocking:** Riders and admins can now tap the lock button to toggle protection on or off instantly directly in the New UI, enabling full customization of active Facebook Page and Web chat sources without error toasts.

### 3. Facebook Graph API & PSID Error Elimination
* **Eradicated HTTP 400 Bad Requests:** Resolved the `fbResolvers.js:61 GET .../conversations?user_id=fb_... 400 (Bad Request)` console spam.
* **Supabase Phantom Record Purge:** Identified and permanently purged 87 legacy orphaned records prefixed with `fb_fb_` from both `customer_chat_meta` and `customer_chats` tables, ensuring only canonical customer IDs remain.
* **Multi-Layer PSID Sanitization & Validation:** Hardened customer ID parsing with `/^(?:fb_|messenger_)+/i` and strict numeric validation (`/^\d+$/`) across Facebook resolver lookups, thread synchronization, and outbound reaction/reply bridges. Non-numeric or test keys are intercepted before making outbound network requests.

### 4. Feed Retrieval & Live Chat Stability Fixes
* **Resolved `ReferenceError: isApplicant is not defined`:** Re-instated applicant folder detection checks during chat metadata feed processing.
* **Recovered Long-Tail Customer Records:** Expanded `limitToLast` query bounds in `chatFeedListener.js` and `supabaseDb.js` from 60 to 350 records to ensure active customer conversations (such as *Lecxe Bas Lagunero*) are never cut off by sorting limits. Added deep Supabase fallback on manual search queries.
* **Hidden Floating Team Comms Bubble:** Cleaned up the screen overlay by hiding the legacy team chat blue bubble.

## Version Sinigang (2026-11-06)

### 1. 100% Supabase Migration & Real-Time Engine Optimization
* **Zero Firebase Dependency:** Migrated all remaining legacy collections (`directory/storeMenuGalleries` → `public.store_menus` and `shiftHistory` → `public.settings`) to Supabase and removed all Firebase SDK/RTDB dependencies.
* **Multiplexed Real-Time CDC & Broadcast Delivery:** Consolidated Supabase Realtime subscriptions and added explicit `httpSend()` fallback when WebSocket channels are still handshaking, eliminating `Realtime send() is automatically falling back to REST API` console warnings.
* **Snapdragon 450 & Low-Bandwidth Optimization:** Unified `customerChatMeta` and `customerChats/{id}/metadata` writes and eliminated synchronous textarea reflows (`scrollHeight`) and redundant DOM re-renders for lag-free typing and scrolling on entry-level Android devices.

### 2. Instant Receipt Sending & Catering Workflow Fixes
* **Instant Modal Close on `Send Receipt Directly`:** Clicking **Send Receipt Directly** now records the rider's commission fees in state and closes the wizard modal immediately (`0ms`), while PNG receipt rendering, image upload, Supabase persistence, and Facebook Messenger delivery run seamlessly in the background.
* **Fixed Customer Cancellation Without Receipt:** Resolved a `ReferenceError` (`isSameDate` → `isSameDateStr`) in `checkCustomerReceiptExists` when cancelling a catered customer thread without a generated receipt.
* **Completed Chat Folder Protection:** Prevented background Facebook Page folder sync (`syncFacebookPageFolderStatus`) and empty Meta webhook system events from resurrecting completed (`done`) customer threads back into the **Inbox**.

### 3. Rider Break Time Integrity & Resume Support
* **Exact Break Time Tracking & Resume:** Added second-level break tracking (`totalBreakSeconds`) alongside `totalBreakMinutes` and cross-checked both `roster` and `logins` records for the current day.
* **Closed Break Reset Loopholes:** Prevented daily break usage from resetting to `0` when riders switch to **End** and back to **Available** or log out and back in on the same day, while still allowing riders to resume any remaining break minutes later in their shift.

### 4. Persistent Login Vault & Refreshed Login UI
* **Session Preservation Across Updates:** Added a multi-layer session vault (`persistSessionVault` / `restoreSessionVault`) so OTA bundle swaps, Service Worker refreshes, and APK updates never log riders out.
* **Updated Login Screen:** Refreshed the rider login screen with the Lokalex logo and clearer, user-friendly instructions.

## Version Adobo (2026-11-05)

### 1. Permanent Rider Commission & Gross Income Precision
* **PostgreSQL Server-Side Date Filtering:** Fixed the critical bug where rider gross totals kept reverting to lower numbers (e.g. Allan reverting to ₱130, Mark to ₱235, Hero to ₱355). In `supabaseDb.js`, queries using `.orderByChild('date').equalTo(todayStr)` now push `.or('data->>date.eq.${todayStr},data->>completedDate.eq.${todayStr}')` directly to Supabase PostgREST.
* **Eliminated PostgREST 1,000-Row Truncation:** Unfiltered full-table reads previously truncated at 1,000 rows (returning mostly months-old history and missing 75%+ of today's deliveries). Server-side filtering now fetches all of today's orders with 100% precision while reducing payload transfer size by over 95%.
* **Full Earnings Retention:** Guarantees each rider's full earnings reflect accurately on the rotation lineup cards, rider modals, and commission settlement ledgers without ever reverting.

### 2. Screen-Off Background Chat Monitoring with Zero Data Waste
* **Reliable Deep-Sleep Wake & Alert:** Hardened `LokalexForegroundService.java` with a 45-second sliding overlap window and instant $O(1)$ in-memory signature deduplication. Incoming customer messages are never missed due to client-server clock skew while the phone is locked or screen is off.
* **Ultra-Low Cellular Data Usage:** Maintained foreground-aware monitoring (0 HTTP polling when the app is open) and incremental timestamp filtering (`updated_at=gt`) when screen is off, returning empty 2-byte responses on idle (<0.01 MB per day).
* **Automatic Screen Wake & Loud Chimes:** Wakes device display for 4 seconds and rings high-priority native notification chimes immediately upon new customer message delivery.

### 3. Native Haptic Intervention & API Error Cleanups
* **Chromium Intervention Prevention:** Guarded all `navigator.vibrate` calls with `navigator.userActivation.hasBeenActive` checks across chat sound and modal action modules, eliminating browser console intervention warnings.
* **Facebook Graph API Optimization:** Replaced invalid direct PSID picture requests returning HTTP 400 with direct participant extraction and negative caching.

### 4. New Food-Named OTA Release Convention
* **Inaugural Named Release:** Switched OTA release naming from numeric version strings to unique, non-repeating Filipino dishes, kicking off with **`Adobo`**.

## Version 1.0.99 (2026-11-05)

### 1. Cellular Data Consumption Optimization (99%+ Reduction)
* **Foreground-Aware Monitoring:** The Android background service (`LokalexForegroundService.java`) now monitors whether the app is actively in the foreground. When the app is open, live WebSocket connections in the WebView handle incoming chat alerts in real time with 0 HTTP polling, saving hundreds of megabytes of mobile data.
* **Smart Incremental Timestamp Filtering:** Background polling queries to Supabase now include `last_updated=gt.<lastTimestamp>` and Firebase uses `startAt=<lastTimestamp + 1>`. When no new messages have arrived (99% of cycles), the server returns an empty 2-byte response (`[]` or `{}`), eliminating repetitive downloads of 35 full chat metadata objects every cycle.
* **Interval Optimization:** Lengthened the background check cycle from 5 seconds to 15 seconds when the phone screen is off, reducing query frequency by 66% while maintaining rapid message chime responsiveness.
* **Selective Column Queries:** Removed heavy `select=*` on `customer_chat_meta` REST polling, eliminating full JSON `data` column downloads across the entire chat table.
* **Dual-Database Query Redundancy Eliminated:** The background service checks the primary database first and skips querying the secondary database if the check succeeds, cutting background network queries in half.
* **Limited Realtime Chat Feed Subscription:** Bounded `customerChatMeta` queries in `chatFeedListener.js` to the 60 most recently updated active conversations (`limitToLast(60)`), permanently preventing multi-megabyte full-table history downloads on app launch and reconnects.
* **Preserved Cached Threads:** In-memory threads are cleanly preserved and merged during delta updates, guaranteeing smooth scrolling and zero UI flicker while keeping data usage minimal.

### 2. Fixed Rubberbanding on Bad Signal (Catering → Done Auto-Move)
* **Catering Thread Stability on Poor Connectivity:** Fixed the bug where a customer being catered would incorrectly move from the **Catering** folder to the **Done** folder automatically when the rider's signal was weak. This was caused by a transient roster status flip — the rider's live status would briefly show `Available` on bad signal, triggering the Done-folder logic.
* **Persisted Catering Metadata as Source of Truth:** The `cateredByRiderId`, `cateredByRiderName`, and `cateredBy` fields stored in Firebase are now used as a reliable "still being catered" anchor. These fields are only cleared by an explicit completion action, so a momentary network-caused status flip can no longer reclassify an active catering thread.
* **Catering Tab Stability:** The Catering tab no longer ejects threads when the rider's live status briefly shows `Available` or `Break` due to connectivity issues. Only terminal statuses (`EndShift` / `DayOff`) cause a thread to leave the Catering tab.
* **Eliminated False Done Classification:** Removed the logic in `index.js` that moved a `folder: 'catering'` thread to Done solely because the assigned rider's live roster status showed `Available` — this was the primary visible rubberbanding symptom.
* **Rider Status Revert Fix:** Addressed the companion bug where the rider's status would revert to `Available` on the rotation board after catering was initiated — the chat folder classification no longer drives incorrect re-classification when roster state is momentarily stale.

## Version 1.0.98 (2026-11-05)

### 1. Fixed Rider Commission & Gross Sharing Collision (Mark vs Mark T.)
* **Rider Account Disambiguation (`getAllKnownRiders` & `findKnownRiderId`):** Created a fleet-wide rider account resolver that unifies both active roster members and master logins. Ensures canonical identity lookup resolves both `Mark` (ID: `5752315`) and `Mark Tejada` / `Mark T.` (ID: `31570036`) regardless of whether either rider is actively on shift, on break, or offline.
* **Strict Cross-Account ID Resolution in `isRiderMatch`:** Updated `isRiderMatch` to automatically resolve missing IDs against known accounts before evaluating name tokens. Non-matching non-admin IDs immediately return `false`, strictly preventing riders sharing a first name from inheriting or sharing deliveries.
* **Guarded Daily Gross Map Lookup:** Updated `getRiderTodayGross` and `buildDailyGrossIndex` so that fallback name scans verify account ownership against the rider's ID. Prevented `Mark T.` from claiming `Mark`'s ₱235 delivery gross (and vice versa) on the rotation board lineup badges.
* **Commission Filter & Ledger Isolation:** Enhanced `checkRiderFilterMatch` and `getCleanRiderList` in `commissionUI.js` to compare canonical rider IDs, ensuring `Mark` and `Mark Tejada` remain two completely separate selectable riders in the Admin Commission dropdown and ledger settlement reports.

## Version 1.0.97 (2026-11-05)

### 1. Fixed Uncaught ReferenceError on cancelAdvancedOrder
* **Resolved Critical Module Execution Error:** Defined and exported `cancelAdvancedOrder` and `autoCompleteAdvancedOrdersFromCatered` in `advancedOrdersActions.js`, resolving the uncaught `ReferenceError` that halted module execution and blocked UI rendering.
* **Complete Action Export Surface:** Ensured all advance order lifecycle actions (`submitNewAdvancedOrder`, `takeAdvancedOrder`, `editAdvancedOrder`, `markAdvancedOrderDone`, `cancelAdvancedOrder`, `changeAdvOrderStatus`, `autoCompleteAdvancedOrdersForRider`, `autoCompleteAdvancedOrdersFromCatered`) are cleanly bound to `window` for reliable HTML `onclick` invocation.

### 2. Resolved Supabase 500 Statement Timeout on storeMenuGalleries
* **Firebase RTDB Delegation for Photo Menus:** Delegated queries, subscriptions, and mutations on `directory/storeMenuGalleries` directly to Firebase RTDB (`primaryDb`). Querying the massive multi-megabyte JSON row in Supabase's `directory` table previously exceeded PostgreSQL's 8-second statement timeout (HTTP 500). Delegating to Firebase RTDB loads restaurant menu galleries instantly (<300ms) with zero timeouts.

### 3. Production Tailwind Warning Filtering
* **Filtered cdn.tailwindcss.com Notice:** Suppressed the development console notice emitted by `cdn.tailwindcss.com` in production Webview mode, maintaining clean console diagnostic logs.

## Version 1.0.96 (2026-11-05)

### 1. Fixed Rider Commission Collision (Mark vs Mark T. / Mark Tejada)
* **Isolated Rider Commission & Gross Badges:** Fixed `isRiderMatch` so distinct non-admin rider IDs immediately return `false` without falling through to name matching, preventing riders with the same first name (e.g., "Mark" and "Mark T." / "Mark Tejada") from inheriting each other's commission or orders.
* **Disallowed Ambiguous Single-Word Name Fallback:** Prevented single-token names (e.g. "Mark") from matching multi-word full names (e.g. "Mark Tejada") when multiple riders in the fleet share that first name.
* **Exact-Name Precedence in Daily Gross & Settlement:** Prioritized exact case-insensitive name matching before fuzzy matching in `buildDailyGrossIndex`, `getRiderTodayGross`, and `commissionUI.js`, ensuring gross total badges and customer breakdowns are cleanly isolated per rider.

### 2. Advance Orders Scheduling & Booking Record Creation
* **Fixed Supabase `limitToLast` Query Ordering:** Updated `supabaseDb.js` so `limitToLast` queries automatically order by `created_at DESC` (for `advanced_orders` and `receipts`) and `completed_at DESC` (for `catered_history`). Previously, unordered `LIMIT 40` queries in Postgres truncated at older rows from previous months and hid newly created advance bookings.
* **Global Window Action Bindings:** Explicitly exposed `window.submitNewAdvancedOrder`, `window.editAdvancedOrder`, `window.takeAdvancedOrder`, `window.markAdvancedOrderDone`, and `window.cancelAdvancedOrder` on `window` for reliable HTML onclick event execution.
* **Optimistic Local State Sync & Dual-Write:** Scheduled orders are now immediately prepended to `globalState.globalAdvancedOrders` in memory (0ms) and rendered in the list upon submission, with dual-write to active and backup databases and full error handling.

### 3. Commission Overtime Calculation & Break Allowance Honoring
* **Break Allowance Exclusion:** Fixed overtime duty calculation so that break allowances (default 60-minute standard lunch/meal break as configured in settings) are properly subtracted from gross shift elapsed time before evaluating the 8-hour duty threshold.
* **Eliminated False Overtime Flags on Regular Shift Orders:** Orders completed between 4:00 PM and 5:00 PM (such as 4:08 PM, 4:37 PM, 4:40 PM) for riders starting at 8:00 AM are now correctly categorized as **Regular Commission**, rather than being mistakenly flagged as Overtime.
* **Shift History & Logins Real-Time Sync:** Loaded and subscribed to Firebase `shiftHistory` and all rider `logins` records, ensuring historical dates (e.g., 2026-11-04) accurately access historical shift logins and actual recorded break minutes rather than defaulting to 0 break minutes.
* **Corrupted Break Safeguard:** Capped runaway or unclosed break times at a maximum daily ceiling (120 minutes) so orphaned break states cannot wipe out valid evening overtime orders.
* **Clock Time String Matching:** Eliminated timezone and epoch discrepancies by comparing wall-clock local time strings directly, preventing orders occurring before or within shift hours (including dummy `00:00` base rate calls) from wrapping into overtime.

### 4. Directory Galleries & Supabase Schema Stability
* **Fixed Directory Galleries Syntax:** Cleaned up character encodings, identifier scoping, and exception handling in `deleteMenuGalleryPage` (`directoryGalleries.js`), resolving IDE syntax/declaration warnings.
* **Resolved Supabase 404 on 'public.chat' & 'public.shift_history':** Eliminated legacy dead listener on `chat` in `appListeners.js`, mapped team image shares to `teamChat/general`, registered `chat` table mapping alias in `supabaseDb.js`, and routed `shiftHistory` queries to Firebase RTDB where historical shift records reside.
* **Dev Mode Service Worker Registration:** Bypassed service worker registration when running in Vite development mode (`localhost:5173`) to eliminate unsupported MIME type `text/html` console warnings.

## Version 1.0.95 (2026-11-04)

### 1. Base Rate Display in Settlement Reports
* **Custom & Default Rate Precedence:** Fixed settlement report text generation so that configured base commission percentages (e.g. 20%) are displayed accurately instead of falling back to legacy settings.

### 2. Chat Room Message Ordering & Timestamps
* **Chronological Message Sequence:** Fixed chat message display ordering so latest messages appear at the bottom with accurate delivery timestamps.

### 3. Facebook Webhook Message Edits Handling
* **Meta Webhook Edits:** Added support for `message_edits` webhook payloads from Facebook Messenger.

### 1. Catering State Retention & Chat Room Action Controls
* **Eliminated Background Catering Assignment Purge:** Removed destructive background routines in `chatFeedListener.js` and `chatModalUi.js` that previously wiped `cateredByRiderId`, `cateredByRiderName`, and `folder: 'catering'` back to `inbox` in the database whenever customer name fuzzy matching experienced momentary delays or variations.
* **Persistent Chat Room Actions:** Ensured that once a rider caters a customer, the **Cater** button is strictly hidden, and the active **Cancel** and **Go to Cart** buttons remain permanently visible while viewing the chat room.
* **Enhanced FB Name & Candidate Resolution:** `getThreadCustomerCandidates` now automatically includes resolved Facebook names and modal header customer names, preventing catering lookup failures on Messenger conversations.
* **Metadata Merge Safeguard:** Merges incoming database metadata updates with established in-memory thread cache so incoming message events never overwrite active catering fields with incomplete payloads.

## Version 1.0.92 (2026-11-04)

### 1. Catering Audio Chimes & Notification Filtering
* **Strict Assignment Filter:** Customer messages in the Catering folder now strictly chime **only for the rider actively catering that customer**.
* **Eliminated False-Alarm Chimes:** Fixed fallback classification where catering threads were inadvertently assigned to the Inbox folder if the active caterer lookup was delayed or unmatched, which previously triggered audible inbox chimes for all idle riders and administrators.
* **Overridden Stale Caterer IDs:** Always updates catering thread rider IDs directly with the active live roster caterer to ensure incoming message alerts never sound on devices of previous riders.

### 2. Direct Receipt Sending from Wizard
* **Direct Send Action Button:** Added a dedicated **"Send Receipt Directly"** action button in the checkout wizard view, enabling riders to validate fees, generate the high-resolution receipt, and deliver it to the customer with a single tap.
* **Auto-Generating Image Canvas:** Automatically awaits image canvas generation if the user initiates a send before the preview finishes rendering, eliminating "Image receipt is still generating" delays.
* **Universal Recipient Resolver:** Supports in-memory cached customer threads, Supabase metadata mapping, and Facebook Page resolvers so customer names match seamlessly without empty recipient lists or database errors.
* **Fast Cloud Storage Relay:** Optimizes delivery by uploading the receipt image to Firebase Storage and transmitting direct HTTPS URLs and Meta CDN attachments to Facebook Messenger.

## Version 1.0.91 (2026-11-04)

### 1. Zero-Polling Architecture & Data Usage Optimization
* **Eliminated Background Polling Intervals:** Removed aggressive 4-second and 5-second polling loops on `customerChatMeta`, `roster`, and open thread message queues.
* **100% Event-Driven Realtime WebSockets:** Restored pure push-based data delivery matching v1.0.88 behavior. Supabase Realtime CDC (`postgres_changes`) pushes updates down to devices only when database records change, consuming zero database compute and zero egress bandwidth while idle.
* **Database Quota & Battery Protection:** Drastically reduced daily REST request counts by over 95%, safeguarding your Supabase database quotas and extending rider device battery life.

## Version 1.0.90 (2026-11-04)

### 1. Roster Lineup Multi-Device Synchronization & Realtime Channel Isolation
* **Resolved Subscriptions Callback Collision:** Fixed `cannot add 'postgres_changes' callbacks after subscribe()` in the database layer by allocating dedicated unique channel identifiers per active listener.
* **Isolated Feature Listener Execution:** Wrapped every individual feature listener in isolated safe execution blocks in `appListeners.js`, guaranteeing that an error in any auxiliary setting will never halt core listeners (`roster`, `riders`, `logins`, `customerChatMeta`).
* **Active Lineup Background Polling:** Integrated a resilient 5-second delta synchronizer for `roster`, ensuring all riders' lineup statuses (Available, Catering, Break, End) stay strictly synchronized across every rider and admin device without dropouts.

### 2. Facebook Live Chat Listener & Real-Time Page Echoes
* **Real-Time CDC Routing:** Corrected metadata subscription paths to directly listen to `customer_chat_meta` CDC change events with customer-specific filters (`id=eq.${custId}`).
* **Seamless Message Polling:** Activated continuous 4-second background verification so newly incoming Facebook chats and Page echoes (from Meta Business Suite) load automatically with audio chimes and notifications without needing to click manual "Refresh".
* **Dual Prefix Matching:** Supported both `fb_` prefixed IDs and standard room IDs simultaneously when querying room messages.

### 3. Catering Chat Room Visual Glow & Action Controls
* **Catering Glow Restored:** Automatically highlights open chat modals with an **emerald pulsing glow** (`catering-glow-my` + green ring) when you are catering the customer, and a **gold pulsing glow** (`catering-glow-gold` + amber ring) when catered by another rider.
* **Restored Cancel & Go to Cart Buttons:** Fixed caterer resolution in `cartState.js` and `chatModalUi.js` using fuzzy rider matching (`isRiderMatch`), guaranteeing the **Cancel** button, **Go to Cart** button, and **Done** action controls remain visible and functional for active deliveries.

### 4. SmartCart Shortcut in Chat
* **Dedicated Quick Cart Access:** Placed a permanent **Cart** shortcut button directly in the chat footer toolbar beside *Quick*, *Menu*, and *Rates*, allowing immediate one-tap navigation into the customer's SmartCart tab.

### 5. Instant Catering Auto-Message Delivery
* **Reliable Greeting Dispatch:** Removed premature lineup status checks that previously aborted greeting dispatch with `Rider is not in Catering status`. Confirming a catering session now reliably sends the introductory auto-message instantly to the customer.

### 6. Ultra-Fast Restaurant Menu "Send All"
* **Non-Blocking Concurrent Dispatch:** Optimized batch sends in `chatSending.js` so message saves and UI rendering complete in < 1 second while Facebook Graph API transmissions pipeline asynchronously in the background.

### 7. Cross-Platform Runtime Hardening
* **Resilient onDisconnect Handlers:** Added safe property getters and resolvers for both `onDisconnect` and lowercase `ondisconnect`, permanently preventing `e.ondisconnect is not a function` errors.
* **Dev Server Cleanliness:** Silenced localhost service worker MIME registration warnings on Vite development servers.

## Version 1.0.89 (2026-11-04)

### 1. Real-Time Chat Message Reactions & In-Place Edits
* **Live In-Place Message Edit Updates:** When a customer edits a message on Facebook Messenger, the active chat modal instantly updates the message text in place without requiring you to close and reopen the chat.
* **Original Message History:** Displays an `edited` badge along with the previous text crossed out under an `Original:` tag.
* **Messenger Emoji Reactions:** Customer reactions (❤️, 👍, 😆, 😮, 😢, 😡) sync directly onto the chat bubbles in real time. Toggling or removing a reaction updates the count and badge live.
* **Facebook Page Echoes Synchronization:** Replies sent directly from the Facebook Page / Meta Business Suite now automatically appear in the Lokalex app in real time without duplicates.

### 2. Screen-Off Real-Time Chat Listener & Background Wake
* **Eliminated `requestAnimationFrame` Delay on Incoming Chats:** Removed render-frame scheduling from `customerChatMeta` listener in `chatFeedListener.js`. When the phone screen is locked or turned off, incoming message metadata, sound chimes, and native notifications now process immediately and synchronously instead of freezing until screen unlock.
* **Dual-Engine Native Background Monitoring:** Added native Supabase REST endpoint polling to Android `LokalexForegroundService.java` alongside Firebase RTDB. The background service checks for new incoming chats every 5 seconds under a native partial wake lock, sounds the chime, posts status notifications, and wakes the screen even when the app is in deep sleep.
* **Supabase Realtime Keep-Alive & Auto-Reconnect:** Enhanced `goOnline()` in `supabaseDb.js` to actively verify and reconnect dropped Supabase WebSocket connections upon background heartbeat pulses and lifecycle transitions.

### 3. Header Gap Elimination (No Gap UI)
* **Status Bar Alignment:** Removed redundant top safe-area padding on `body` and `#app-header`, eliminating the unwanted top black bar/gap across Android and PWA devices.
* **Pixel-Perfect Viewport Fit:** Aligns the app header seamlessly beneath the native Android status bar (`WindowCompat.setDecorFitsSystemWindows`), ensuring full vertical screen utilization.

### 4. Smart Cart Permanent Button & Viewport Fix
* **Fixed Bottom Generate Receipt Button:** Converted the "Generate Receipt" footer in the Smart Cart to a fixed bottom container (`fixed bottom-0 left-0 right-0 z-40`) with safe-area padding, ensuring the button is permanently anchored and always 100% visible regardless of display cutouts or scrolling.
* **Scroll Padding & Track Adjustment:** Added generous bottom scroll padding (`pb-28`) to the cart items list so all item action buttons remain fully scrollable and never obscured by the receipt footer.
* **Button Scroll Lock:** Fixed an issue where clicking item buttons (store, market, paid, onhand, NA) caused the smart cart item list to scroll to the top.

### 5. Dedicated Supabase Webhook Integration & Stability
* **Dedicated Cloudflare Worker:** Configured dedicated Supabase webhook architecture handling incoming messages, multi-photo attachments, videos, voice clips, read receipts, delivery confirmations, and postback button clicks.
* **Inbox State Restoration:** Rescued archived active conversations and restored incoming chat routing directly to the active rider inbox feed.
* **Overtime Commission Incentive Crash Fix:** Fixed `ReferenceError: overtimeReward is not defined` crash when toggling overtime incentive settings.

### 6. Message Notification Chimes Restoration
* **Unassigned & Inbox Message Chimes:** Removed the restrictive `!isRiderRole` check in `chatFeedListener.js` that was inadvertently silencing acoustic chimes on incoming customer messages for logged-in riders and administrators.
* **Administrator Catering Monitoring:** Enabled incoming catering audio alerts for administrators and authorized dispatchers alongside the active catering rider.
* **Instant Audio & Native Ringtone:** Incoming messages now reliably trigger both the Web Audio chime synthesizer and Android native notification alert according to the user's chime preferences.

### 7. Header Visibility & Immersive Status Bar
* **Fully Visible App Header:** The system notification bar is now automatically hidden during app usage via `StatusBar.hide()`, giving `#app-header` full, unobstructed visibility without any notch or clock icon overlap.
* **Transient Swipe-Down Reveal:** Swiping down from the very top edge of the screen reveals the native notification/status bar for a brief moment before it automatically glides away.

### 8. Smart Cart Swipe-to-Delete & Slider Scroller Restoration
* **Swipe-to-Delete Restored:** Fixed global window binding for `handleCardTouchStart`, `handleCardTouchMove`, and `handleCardTouchEnd`. Cards now smoothly slide left or right with visual red-border feedback and trigger the deletion modal at a 65px drag threshold.
* **Smart Cart Slider Scroller Restored:** Rebuilt the vertical scroller rail and circular knob with fixed viewport positioning (`fixed right-1 top-36 bottom-24`) and dual-target scroll engine (supporting both internal element scrolling and window page scrolling). Effortlessly drag the knob to rapidly glide through cart items.

### 9. OTA Update Download Reliability & Cache-Buster
* **Resolved "Downloading Update Fails":** Fixed SHA-256 checksum mismatch caused by Fastly CDN 300s edge caching on GitHub raw URLs by appending dynamic cache-busting timestamps (`?v=...`) to release zip URLs.
* **Resilient Download Fallback:** Added automatic fallback handling in `otaUpdater.js` to ensure live bundle updates download and apply without interruption.

### 10. Rider Performance Tracker (Admin Only) & Infinite Loading Fix
* **Resolved Stuck on Loading:** Fixed an uncaught TypeError in the database query layer (`startAt is not a function`) that previously caused the performance modal to stay stuck on the loading spinner. Added `startAt` and `endAt` range query support to `createSupabaseRef` along with a 6-second query timeout.
* **Resilient Data Aggregation:** Aggregates delivery receipts, completed roster records, shift history, and daily attendance with safe fallbacks so metrics display immediately even over slow or intermittent connections.
* **Dedicated Admin Analytics Hub:** Built an exclusive analytics modal (`rosterPerformanceTracker.js`) for administrators to identify and reward top-performing riders across 4 essential performance criteria:
  - 💰 **Most Income:** Cumulative delivery fees and commission generated.
  - 📦 **Most Customers Catered:** Total completed delivery orders.
  - ⏱️ **Most Time Worked:** Total duty hours worked excluding break periods.
  - 📅 **Most Days Attended:** Total distinct calendar days attended on duty.
* **Weekly & Monthly Reports:** Full period navigation with one-click toggling between Weekly (Monday-to-Sunday) and Monthly reports, plus previous/next period historical browsing.
* **Champion Spotlight Cards:** Highlights 1st-place performers in each category with spotlight cards and trophies.
* **Sortable Interactive Leaderboard:** Instantly sort all active riders by any criterion (Income, Orders, Time Worked, Attendance).
* **One-Click Group Summary Copy:** Copies an emoji-formatted, ready-to-share text report directly to clipboard for Telegram/Messenger rider group chats.
* **Continuous Shift Archiving:** Automatic persistence to `shiftHistory` on every clock-in, break, and clock-out event.

### 11. Performance Board Accuracy & Admin Exclusion
* **Excluded Admin Accounts from Leaderboard & Spotlights:** Administrator accounts (e.g. Amiel Yalung, Rex, Azriel, Ruth Ann, IDs in `ADMIN_IDS`, or users with `userType: 'admin'`) are now strictly filtered out of the Rider Performance Tracker. Spotlights and rankings are exclusively reserved for bona fide active delivery riders.
* **Resolved Ghost Duty Hours (Rex 18h Bug):** Fixed stale shift handling where riders who have not been working for months could inherit arbitrary duty time from unclosed or multi-day shift records. Standardized date parsing using `normalizeToDateStr`, restricted `Date.now()` duration calculations strictly to today's active shifts, capped realistic single-shift limits, and required actual customer deliveries or verified attendance for spotlight qualification.

## Version 1.0.88 (2026-11-02)

### 1. Broken Image Resolution in Chat & Interactive Recovery
* **Facebook CDN Referer Fix (`no-referrer`):** Added `referrerpolicy="no-referrer"` to single photo attachments, image grids, and the fullscreen image viewer. Resolves HTTP 403 Forbidden blocks from Meta / Facebook CDNs (`lookaside.fbsbx.com`, `scontent.xx.fbcdn.net`).
* **Accurate Meta Message ID Resolution:** Enhanced `resolveFacebookMessageAttachment` to look up Meta `mid` / `metaMid` when given a Firebase push key, ensuring Graph API queries succeed with valid message IDs.
* **Expired Cache Bypass:** Added a cache purge mechanism when handling image loading errors, clearing stale expired URLs from memory and local storage so fresh signed URLs are retrieved.
* **Real-Time Graph Attachment Refresh:** Updated `syncCurrentThreadFromMetaGraph` so when fresh media attachments are fetched from Meta Graph API, existing message bubbles, in-memory caches, and Firebase records are immediately refreshed.
* **Interactive Image Fallback Card ("Tap to reload"):** If a photo fails to load due to temporary network or token expiration, the broken browser icon is replaced with a clean card (`Photo expired or loading failed • Tap to reload`) that re-fetches the image on tap.

### 2. Stale Catering Status & Lock Bug Fix
* **Live Roster Authority:** The live rotation roster is now the strict source of truth for catering status (`getActiveRosterCaterer` and `status === 'Catering'`). If a rider is off duty or no longer in Catering status, customers are never falsely locked or marked as catered by them.
* **Auto-Purge Stale Metadata:** Opening or syncing a customer thread automatically purges stale `cateredBy`, `cateredByRiderName`, and `cateredByRiderId` from Firebase, resetting the folder to `inbox` (or `done`) so active riders can cater immediately.
* **End Shift & Auto End Shift Release:** Integrated automatic catering chat cleanup into `clockOutRider()` and overnight `sweepStaleShiftsFromPriorDays()`, ensuring off-duty riders never hold locks on customer chats.
* **Hidden False Admin Banner:** Removed false `⚡ Admin Mode — Replying as Admin (Catered by ...)` warnings on unassigned or previously catered threads.

### 3. Overtime (OT) Remittance Discount Shift-Boundary Fix
* **Order-by-Order Shift Boundary Evaluation:** Overtime remittance discounts now strictly apply only to orders delivered past the rider's set scheduled duty cutoff ($\text{Login Time} + \text{Set Duty Hours} + \text{Break Time}$). Orders completed within regular duty hours strictly pay standard commission.
* **Breakdown Card & Report Accuracy:** Individual customer cards display the `⚡ Overtime` badge and discounted rate only for qualified orders past duty, while daily settlement reports and rider summaries clearly delineate regular orders from overtime-discounted orders.

## Version 1.0.87 (2026-11-01)

### 1. Catering Queue Jump Prevention & Dedicated Notice Modal
* **Pre-Check Queue Spot on Catering Attempt:** Clicking the "Cater" button in the active customer chat thread (`#rider-chat-cater-btn`) or swiping to cater from the chat feed now strictly validates whether the rider is #1 in the queue lineup before initiating any assignment.
* **Dedicated Not-First Notice Modal (`#not-first-in-queue-modal`):** If a rider attempts to cater an incoming order while someone is ahead in queue or while already catering with available riders waiting, a prominent, high-z-index warning modal is displayed directly over the chat dialog.
* **Lineup Transparency Card:** The modal clearly presents:
  * **1st in Line Rider:** Name of the designated rider currently at the top of the queue.
  * **1st Rider Today's Gross:** Income comparison showing why the leading rider has queue priority.
  * **Your Queue Spot & Gross:** Clear status indication (e.g., `#2 in Queue (₱340.00)` or `Currently Catering (Busy)`).
  * **Clear Guidance:** Informs the rider that the customer order is designated for the rider at the top of the queue and to wait for their turn.

### 2. Auto-Message Leak Prevention
* **Zero Premature Messages:** Completely eliminated the bug where the "Being Catered" auto-message was dispatched to the customer even when the rider's cater request failed or was rejected due to queue position.
* **Strict Assignment Gate:** `triggerAutoMessageOnCater` is now guarded at the system level and only triggered upon verified, successful Firebase database commitment where `cateredByRiderId` and `status: Catering` are confirmed.
* **Fail-Safe Abort:** The message generator automatically aborts if the current user is not confirmed in active `Catering` status on the roster.

## Version 1.0.86 (2026-11-01)

### 1. Overtime Commission Incentive & Commission Relief Settings
* **Admin Overtime Incentive Settings:** Added comprehensive overtime reward configuration in Admin Commission Fee Settings (`#admin-commission-settings-modal`), allowing administrators to award riders working past their scheduled shift.
* **Flexible Commission Relief:** Supports both percentage discount deduction (e.g., -5% company commission rate, allowing riders to keep higher payout) or fixed deduction per order (e.g., -₱10 less company commission per delivery).
* **Shift Duty Threshold:** Configurable duty threshold hours (default: 8 hours or individual rider shift schedule), accurately factoring in net worked minutes while strictly excluding break times.
* **Real-Time Rate & Settlement Integration:** Automatically calculates and applies overtime commission relief across live orders, daily totals, settlement reports, and order-by-order breakdown cards with dynamic `⚡ Overtime` and `⚡ OT Incentive` badges.

### 2. Manual Map Picker for Customer Directory & Profile Addresses
* **Customer Directory Add Address Map Picker:** Added dedicated "Pick on Map" button (`window.openCustomerMapPicker('add-customer-address')`) directly inside the Add Address submodal (`#add-customer-address-modal`), allowing riders and dispatchers to drop and drag a custom map pin or tap anywhere on OpenStreetMap alongside the automatic GPS detector.
* **Customer Profile & Details Saved Locations Map Picker:** Added interactive "Pick on Map" button inside the customer details saved locations form (`#cust-modal-add-loc-box`) and customer profile edit modal (`#edit-customer-profile-modal`).
* **Overlay Layer & Input Integration:** Displays high-z-index Leaflet map canvas directly over open customer modals with center reticle and manual draggable pin, automatically populating GPS coordinates and reverse-geocoded addresses without disrupting dialog state or navigation stacks.

### 3. Shift Time Calculation & Break Period Allowance System
* **Break Time Excluded from Shift Total:** Rider shift duty now strictly excludes all accumulated break time ($\text{Net Worked} = \text{Gross Elapsed} - \text{Total Break}$), preventing idle time from inflating shift records.
* **Daily Break Allowance (60m Default):** Admin-configurable break duration with leftover rollover across breaks on the same calendar day, auto-exiting to Available when time expires and refreshing daily.
* **Unlimited Break for Admins:** Direct option for unlimited break duration when taken by admins or force-administered to riders.

## Version 1.0.85 (2026-11-01)

### 1. Interactive Picture-in-Picture (PiP) Floating Badge
* **Dynamic Status Rings:** The floating mini-badge now automatically updates its ring color in real time based on active rider operations:
  * **Blue Ring:** Idle standby mode when the rider has no unread messages in the inbox and is not currently catering.
  * **Yellow Ring:** Actively catering mode indicating the rider is on an active order delivery.
* **Dual Unread Notification Badges:**
  * **Green Badge:** Displays the number of unread incoming chats in the general inbox.
  * **Orange Badge:** Prominently displays the number of unread incoming messages from the customer the rider is actively catering.
  * **Auto-Balancing Layout:** Automatically anchors to the top-right corner when a single category is active, or splits into top-right (Catering) and bottom-right (Inbox) when both have unread messages to ensure zero visual overlap.
* **Touch & Tap Interactivity:** Tapping the badge triggers native tactile haptic feedback and intelligently routes to the relevant customer chat thread (catered customer first, then unread inbox chats, or restores fullscreen mode).
* **Mini PiP Chat & Fullscreen Restorer:** Integrated an expand-to-fullscreen button (`#rider-chat-expand-btn`) in the chat header and added native `exitFloatingWindowMode()` bridge so riders can toggle between the floating badge and full app seamlessly.

## Version 1.0.84 (2026-11-01)

### 1. Fixed Generate Receipt Button & Smart Cart Viewport Layout
* **Always-Visible Fixed Generate Receipt Button:** Converted the "Generate Receipt" button to a viewport-fixed bottom container (`fixed bottom-0 z-40`) to ensure it remains permanently present and 100% visible across all device screen heights, avoiding clipping issues from nested container paddings.
* **Sticky Top Navigation & Pinned Action Bar:** Kept the cart slot tabs, client assigner, subtotal display, and item actions pinned at the top (`sticky top-0 z-20`).
* **Internal Touch Momentum Scrolling:** Constrained `#cart-items-list` with `max-h-[calc(100vh-270px)]` and `overflow-y-auto` so items scroll smoothly between the fixed toolbars without displacing the bottom Generate Receipt button.
* **Smart Rail & Knob Auto-Display:** Tuned the vertical slider rail and circular draggable knob (`#cart-slider-track`) to reliably display whenever the cart has 5 or more items or when the list overflows the viewport.

### 2. Universal Scrollbar Modernization
* **Elimination of Ugly Desktop Scrollbars:** Enforced CSS `.no-scrollbar` rules across horizontal tabs, action button strips, category switchers, and quick reply chips on all platforms.
* **Native Arrow Button Removal:** Disabled default platform scrollbar stepper buttons globally (`::-webkit-scrollbar-button`) for a clean, modern aesthetic.
* **Sleek 3px Translucent Scrollbars:** Integrated minimal 3px semi-transparent thumb indicators for vertical chat message feeds and modal dialogues.

### 3. Screen-Off Notification Stability & Atomic Penalty Execution
* **Continuous Foreground WakeLock:** Maintained indefinite `PARTIAL_WAKE_LOCK` for `LokalexForegroundService`, preventing CPU suspension and missed chat/order notifications on Android 16 when the phone screen is turned off.
* **Exact Alarm Compatibility:** Added safe alarm fallback (`setAndAllowWhileIdle`) for Android 14+ devices without exact alarm grants.
* **Child-Level Penalty Database Transactions:** Streamlined commission penalties into atomic `.child(penaltyKey).set(record)` operations to prevent Firebase invalid key errors with dotted rider names.

## Version 1.0.83 (2026-11-01)

### 1. Eliminated Native Desktop Scrollbars & Added Sleek Mobile Scrollbars
* **Universal Horizontal Scrollbar Elimination:** Added CSS utility rules for `.no-scrollbar` and `[class*="no-scrollbar"]` across all platforms (Chromium, WebView, Desktop). Eliminated ugly native grey horizontal scrollbars and arrows `< [========] >` under chat action bars, category tabs, source filter chips, and switcher bars.
* **Global Arrow Button Removal:** Stripped native scrollbar arrow buttons (`::-webkit-scrollbar-button { display: none !important; }`) across the entire app.
* **Sleek Translucent Mobile Scrollbars:** Vertical message lists and modal dialogs now feature sleek, unobtrusive 3-4px rounded translucent thumb tracks that never obscure content.

### 2. Smart Menu & Cart Sticky Layout and Side Scroller
* **Sticky Header & Sticky Create Receipt:** Constrained `#view-cart` to viewport height so the top toolbar (cart slots, assign client, subtotal, and action buttons) remains permanently pinned at the top, and the "Create Receipt" button remains permanently pinned at the bottom.
* **Internal Items Scrolling:** Only `#cart-items-list` scrolls between the fixed headers and footers, preventing the browser window from pushing action buttons off-screen.
* **Permanent Side Scroller Rail & Knob:** The vertical slider track with the circular grabbing knob (`#cart-slider-track`) now reliably appears whenever the cart contains 5 or more items or when the list overflows, allowing effortless one-touch rapid scrolling.

### 3. Screen-Off Background Notification Reliability (Android 16 / TECNO CM8)
* **Indefinite Foreground WakeLock:** Updated `LokalexForegroundService` to hold `PowerManager.PARTIAL_WAKE_LOCK` continuously while the service is alive, preventing the CPU from entering suspend-to-RAM when the phone screen is turned off or idle.
* **Android 14+ Exact Alarm Fallback:** Added `canScheduleExactAlarms()` verification before scheduling alarms, falling back safely to `setAndAllowWhileIdle()` to guarantee background watchdog pings run without security exceptions or system drops.

### 4. Robust Commission Penalty Application
* **Guaranteed Atomic Child Writes:** Replaced composite update dictionaries with direct sanitized `.child(penaltyKey).set(record)` writes under `commissionPenalties`, completely eliminating Firebase RTDB `update failed: values argument contains an invalid key` errors for riders with dots (e.g. `Ron DC.`) or special punctuation.
* **Strict Primitives Sanitization:** Ensured all penalty record properties are non-undefined and safely formatted before database dispatch.

### 5. Chat Media Bubble & Preview Enhancements
* **Clean Media Text Suppression:** Prevented redundant placeholder captions (`📷 Photo`, `🎥 Video`, `🎤 Voice message`) from rendering as text bubbles below images and media cards.
* **Auto-Reopen on Incoming Message:** Completed threads in `folder: 'done'` automatically reopen into `inbox` / `catering` whenever a customer sends a new message.

## Version 1.0.82 (2026-11-01)

### 1. Restored Chat Pictures, Multi-Photos, and Attachments
* **Fixed Single & Multi-Image Rendering:** Resolved a critical logic conflict in `riderChatRender.js` where image URLs were improperly passed into video/audio detectors, causing the message image list to evaluate as empty. Sent and received pictures, multi-image grids, and gallery items now render instantly without delay.
* **Non-Blocking Combined Media:** Customers sending multiple photos or photo + video combinations simultaneously now display both media cards seamlessly without one suppressing the other.
* **Eliminated Raw Placeholder Text:** Fixed redundant text lines (`📷 Photo`, `🎥 Video`, `🎤 Voice message`) from displaying inside chat bubbles when media cards are loaded. Captions and genuine text messages are preserved cleanly.
* **Robust Image Error Recovery:** Enhanced `handleChatImageLoadError` to cleanly unpack refreshed media objects and prevent broken image `src` replacements.

### 2. Resolved Meta Graph API 400 Bad Request on Attachments
* **Clean Attachment Query Specification:** Replaced non-existent Graph API attachment field request (`video_data`) with standard `attachments` collection query across client resolvers and Cloudflare Worker webhooks.
* **Restored Voice Clips & Audio Playback:** Voice messages and audio clips from Facebook Messenger now fetch and resolve successfully without throwing HTTP 400 errors, with instant audio waveform player controls.

### 3. Real-Time Chat Feed Card Synchronization
* **Automatic Metadata Timestamp Catch-Up:** Opening any chat thread automatically checks if the latest message timestamp is newer than `customerChatMeta`, immediately repairing stale preview cards and keeping the inbox list strictly synchronized with the latest customer message.

## Version 1.0.81 (2026-11-01)

### 1. Fixed Commission Penalty Application & Name Sanitization
* **Illegal Firebase Character Sanitization:** Fixed the penalty submission failure (`update failed: values must be valid Firebase paths`) caused when targeting riders whose names include periods (e.g. `Ron DC.`), slashes, or special punctuation.
* **Child-Level Atomic Updates:** Multi-rider and multi-day penalty mutations now use direct sanitized child keys under `commissionPenalties` (`db.ref('commissionPenalties').update()`), ensuring 100% reliable Firebase database writes across all names and punctuation marks.
* **Fuzzy & Sanitized Key Lookup:** Enhanced penalty rate evaluation in `commissionRates.js` to look up both raw and sanitized keys, with automatic fallback to fuzzy name matching (`isRiderMatch`).

## Version 1.0.80 (2026-11-01)

### 1. Commission Penalty System Overhaul & Multi-Rider / Multi-Day Sanctions
* **Pre-Submission Confirmation Review:** Adding a penalty now features an explicit 2-step confirmation review modal displaying target rider(s), applicable dates, penalty surcharge percentage, reason, and total records calculation before applying.
* **Multi-Rider Sanctioning:** Penalty modal now supports Single Rider, Multiple Riders (with searchable list, Select All / Clear All, and live counter badge), or All Active Riders in one operation.
* **Date Range (Multiple Days):** Sanction riders for single dates or date ranges (From/To) with an automatic days counter and individual daily ledger records.
* **Active Date Penalties Banner:** Prominent live banner in the Commission view displaying all active penalties for the selected period, complete with rider name, date, surcharge percentage, reason, and a 1-click Remove button with delete confirmation.
* **Rider Card Header Badges:** Collapsed rider cards now feature a prominent red `⚖️ +X% Penalty` badge next to the rider's name for instant visibility.
* **Zero-Delivery Visibility:** Riders with active penalties remain visible on the Commission ledger even before logging deliveries for that day.
* **Quick Presets:** Instant preset chips for penalty rates (+3%, +5%, +10%, +15%, +20%) and common violation reasons (Late shift, Unexcused absence, Incomplete uniform, Extended break, Customer complaint).

### 2. Multi-Media Messenger Chat Resolution & Latest Previews
* **Enhanced Meta Graph API Subfield Extraction:** Fixed missing attachments when customers send multiple photos or photo + video combinations simultaneously from Facebook Messenger. Meta Graph API fetches now request full nested attachment subfields (`image_data, video_data, payload, subattachments, mime_type`) across Cloudflare Workers and client resolvers.
* **Accurate Chat Card Previews:** Resolved race conditions and stale timestamp comparisons in `chatFeedListener.js`. Newly incoming customer messages and media previews now immediately take absolute precedence over older cached messages.
* **Live Metadata Preview Sync:** Incoming message streams write latest message previews and media badges directly into `customerChatMeta` in real time.

### 3. Dedicated Add Customer Modal & Live GPS Location Capture
* **Streamlined Add Customer Modal:** Replaced nested directory prompts with a dedicated Customer Registration modal featuring Customer Name, Contact Number, and dynamic Add Address triggers.
* **Automatic GPS Calibration:** Both the Chat Customer Info location manager and the Directory Add Address modal now auto-capture the rider's live GPS coordinates and generate a precise Google Maps pin link automatically.
* **Multi-Location Management:** Manage and navigate to multiple registered addresses per customer directly from chat and directory cards.

### 4. Store Directory Bulk Menu Photo Upload & Smart Cart Scrollbar
* **Bulk Store Menu Uploads:** Store owners and riders can now select and upload multiple menu photos in a single batch with preview thumbnail grid and faster image compression.
* **Smart Cart Permanent Scrollbar:** Enhanced order scrolling for large orders with a visible, responsive scrollbar and touch slider for effortless navigation.

## Version 1.0.78 (2026-10-31)

### 1. Directory Customer Profile Auto-Connect
* **Instant Auto-Link:** When checking customer details in a chat thread, the app automatically checks the Customer Directory by name and contact phone. If a saved directory profile is detected, it automatically connects and links the customer profile immediately with zero extra taps required.
* **Synchronized Profile Data:** Auto-connecting immediately syncs the customer's verified name, phone number, address, and all saved locations into the active chat session and roster.

### 2. Multiple Saved Locations Support (Chat Info & Directory)
* **Multiple Addresses & GPS Pins:** Customers can now register and store multiple locations (e.g., Home, Work, Office, Farm) in both the Customer Directory and Chat Customer Info.
* **Chat Customer Info Locations Manager:** View all saved locations with one-tap Google Maps navigation, switch the active/default delivery location, or add new locations on the fly with 1-tap GPS calibration.
* **Customer Directory Multiple Locations:** Directory form now supports adding multiple addresses and map pin links. Customer directory cards render all registered locations with direct location pins for each.

### 3. Smart Cart Slider Scroller (Futuristic Circular Knob)
* **Invisible Slider Track & Glowing Knob:** Added a sleek, circular slider knob with an invisible track on the right edge of the smart cart for effortless, lightning-fast touch scrolling through large order lists.
* **Interactive Drag & Auto-Fade:** Supports 1:1 touch dragging and mouse drag scrolling with smooth haptics and automatic fade-out when idle.

### 4. Multi-Photo Gallery & In-Bubble Voice Player
* **Multi-Image Batch Display:** Fixed the bug where only 1 photo showed when customers sent multiple photos in Facebook Messenger. All photos are now parsed and displayed in an interactive gallery grid with fullscreen zoom.
* **Customer Voice Note Player:** Customer audio recordings from Messenger are now rendered directly in chat bubbles with a custom audio player featuring play/pause controls, interactive seekable progress track, and live elapsed timer.

## Version 1.0.77 (2026-10-27)

### 1. In-App Over-The-Air (OTA) APK Self-Updater
* **Direct Phone Upgrades Without PC/ADB:** Implemented a native APK self-updater allowing riders to upgrade and fresh-install base Android APKs directly on their phone over the air.
* **Seamless 1-Tap System Installer:** When a new base APK version is released, the app downloads the APK in the background with a live progress indicator (`showApkInstallProgress`) and launches Android's native `PackageInstaller` via `FileProvider`.
* **Zero Data Loss:** Updating the base APK preserves 100% of the rider's session, login tokens, SQLite database, and preferences.
* **Smart Permission Handling:** Checks `REQUEST_INSTALL_PACKAGES` permission and opens system settings if needed to ensure effortless one-tap updates.
* **Dual-Track Updater Engine:** Minor web patches continue to live-swap instantly via OTA zips without interruption, while core Android native updates (services, permissions, native bridges) prompt for APK installation.

### 2. Picture-in-Picture (PiP) Floating Window Mode & Auto-PiP
* **Smooth Native PiP:** Android's native Picture-in-Picture mode keeps Lokalex active in a compact, floating window while riding or using navigation apps (Google Maps, Waze).
* **Auto-PiP on Background:** Automatically transitions to Picture-in-Picture whenever the rider presses Home or switches apps via `onUserLeaveHint()`.
* **Instant Uninterrupted Chat & Audio:** PiP keeps the app running on screen in multi-window mode so Firebase listeners, chat badges, and chime notifications ring with zero delay.

## Version 1.0.76 (2026-10-27)

### 1. Restored Native Picture-in-Picture (PiP) Floating Window Mode
* **Live Chat Feeds & Uninterrupted Execution:** Switched back to Android's native Picture-in-Picture (PiP) window. Unlike overlay badges which put the app into background sleep mode, PiP keeps the WebView active on screen—ensuring incoming chat messages, badges, and audio chimes trigger instantaneously without delay.
* **Thread-Safe Native Bridge:** Fixed the issue where entering floating mode could fail by ensuring `enterPictureInPictureMode()` executes on the main UI thread.
* **Audio & Listener Continuity:** Automatically keeps DOM timers and audio engines unpaused while in PiP mode so riders never miss customer or catering messages.
* **Adaptive Mini-Window UI:** Restored PiP responsive styling for headers, chat panels, and stashed badge expanding.

## Version 1.0.75 (2026-10-27)

### 1. Drag-to-Close Dismiss Target for Floating Window
* **Messenger-Style Bottom Close Area:** Dragging the floating window badge now displays an intuitive, circular dismiss target (`✕` "Drag here to close") at the bottom center of the screen.
* **Interactive Hover Feedback & Haptics:** Dragging the badge into the bottom close zone triggers haptic vibration feedback, turns the close target glowing red (`#E11D48` "Release to close"), scales up the target, and subtly pulls the floating badge into the dismiss circle.
* **Instant Float Dismissal:** Releasing the badge over the close area cleanly animates and dismisses the floating window badge from the screen.
* **Safe Tap-to-Open & Edge Snapping:** Tapping the badge still brings Lokalex immediately to the foreground; dragging and releasing elsewhere on the screen continues to magnetically snap flush against the nearest screen edge.
* **Dual-Orientation Support:** The bottom dismiss area accurately centers itself in both portrait and landscape screen orientations.

## Version 1.0.74 (2026-10-27)

### 1. Landscape Full-Width Snapping & Physical Display Boundaries
* **Fixed Landscape Mid-Screen Stopping:** Resolved the bug where the floating window badge could only travel to the middle of the screen in landscape mode. Replaced stale `ApplicationContext` display metrics with physical hardware bounds via `WindowMetrics` (API 30+) and `Display.getRealMetrics()`.
* **Full-Width Edge Snapping:** In landscape mode, dragging now spans the entire physical width (e.g. 2400px), cleanly docking flush against the far right or far left screen edge.

### 2. Catered Chime Sound Isolation (Strictly My Cater Only)
* **Removed Admin Chime Bleed:** Eliminated the admin bypass in `chatFeedListener.js` that caused orders catered by other riders to chime on the current rider's device.
* **Strict Chime Ownership:** Incoming messages for catered customers now strictly ring the audio chime if and only if the current logged-in rider is the active caterer (`isMyCustomerThread === true`).
* **Visual Color Badge Retention:** Float window badges still accurately display category colors (Green for Inbox, Orange for Catering, Red for Follow-up, Purple for Applicant, White for Stores) without sounding disruptive audio alarms for non-catered messages while on duty.

## Version 1.0.73 (2026-10-27)

### 1. Dual-Orientation Screen Edge Docking (Portrait & Landscape)
* **Permanent Side Sticking:** Floating window badge is now permanently anchored/docked to the left or right edge of the screen (`dpToPx(6)` margin), never floating adrift or getting stranded in the middle of the display.
* **Instant Portrait & Landscape Adaptation:** Equipped with dual orientation watchers (`ComponentCallbacks2` and `OrientationEventListener`). When the device rotates between portrait and landscape modes, the badge automatically calculates the new screen width and height and smoothly animates to the docked edge without being cut off or pushed off-screen.
* **Relative Vertical Position Memory:** Stores relative vertical height ratio so the badge retains its proportional elevation whether navigating in landscape on a handlebar mount or holding the phone in portrait.
* **Debug Mode Deactivated:** Removed all web contents debugging and testing flags across native WebView and Java activity components.

## Version 1.0.72 (2026-10-27)

### 1. Color-Coded Category Badges in Float Window Mode
* **Color-Coded Folder Badges:** Added live dynamic color coding to the floating edge badge when receiving incoming customer messages in Float Window mode:
  - 🟢 **Green** for **Inbox** (`#10B981`)
  - 🟠 **Orange** for **Catering** (`#F97316`)
  - 🔴 **Red** for **Follow-up** (`#EF4444`)
  - 🟣 **Purple** for **Applicant** (`#A855F7`)
  - ⚪ **White** for **Stores** (`#FFFFFF` with high-contrast text)
* **Floating Head Glow & Bounce Alert:** The outer ring and status dot dynamically illuminate with the active category color, while a smooth bounce animation triggers on arrival to immediately catch the rider's attention over Maps or other apps.
* **Auto-Show on Message Arrival:** If the app is in the background when a message arrives, the floating badge is displayed automatically with the new unread pill.

### 2. Chat Acoustic Chimes Restoration & Dual Native Engine
* **Fixed Missing Chimes on Chat Updates:** Resolved the bug where incoming inbox, follow-up, and applicant messages were silenced for active riders due to a restrictive role gate in `chatFeedListener.js`.
* **Dual Native Android + Web Audio Engine:** In addition to Web Audio API synthesis, chimes now trigger Android native `RingtoneManager` sound via `playNativeChatChime()` through the native bridge. Chimes now ring loudly and reliably in the foreground, background, and Float Window mode.
* **Continuous AudioContext Availability:** Removed aggressive post-chime `suspend()` calls that previously froze the web audio engine on Android mobile WebViews.

## Version 1.0.71 (2026-10-27)

### 1. Replaced Android PiP with Native Floating Edge Badge (Float Window Mode)
* **Dedicated Float Window Mode:** Completely abandoned and removed fragile Android Picture-in-Picture (PiP) window manager implementation, which caused app vanishing/collapsing on Transsion (Infinix/Tecno) and Android 12+ devices due to `mWaitForEnteringPinnedMode` null pointer crashes in `ActivityTaskManager`.
* **Instant Float Header Button:** Tapping the header float button (`<i class="fa-solid fa-arrow-up-right-from-square"></i>`) immediately enters Float Window mode: smoothly minimizes the app and docks an interactive, circular Lokalex badge on the edge of the screen.
* **Automatic Background Float Mode:** When the rider switches to external apps (such as Google Maps, Waze, or Messenger) or minimizes the app, the floating badge automatically docks to the side of the screen.
* **Magnetic Edge-Snapping & Draggable:** The floating badge is smoothly draggable anywhere on the screen and features magnetic snapping to the nearest edge with a spring-decelerate animation.
* **Instant Re-foreground:** Tapping the edge badge immediately restores Lokalex Rider to the active foreground.
* **Active Status & Unread Badge:** Includes an active emerald ring pulse and an unread notification counter pill that displays real-time pending customer messages.

## Version 1.0.70 (2026-10-27)

### 1. PiP (Picture-in-Picture) Tree-Shaking & Bundle Inclusion Fix
* **Global Handler Export:** Fixed critical build tree-shaking bug where `window.enterFloatingWindowMode` was omitted from production bundles by Vite, causing the header PiP button to silently do nothing when tapped.
* **Persistent DOM Surface in PiP:** Completely eliminated `#pip-stashed-badge` and all `display: none !important` hide rules on `<body>` elements when in floating mode. The app content (live chat feed and modal views) now continuously paints to the Android SurfaceControl buffer, preventing the OS window manager from considering the window empty and dismissing it.
* **Informative Permission & Native APK Guidance:** If invoked on a client device running an older base APK without native multi-window permissions, the app now shows an actionable toast rather than silently doing nothing.


## Version 1.0.69 (2026-10-27)

### 1. PiP (Picture-in-Picture) Web Layout & Transition Fix
* **Removed Collapsing PiP Media Query:** Removed `@media (max-width: 170px)` CSS rule that inadvertently hid the entire app DOM (`body > *:not(#pip-stashed-badge) { display: none !important; }`) whenever the window resized down to portrait PiP dimensions (~120–140px width). This keeps the rider's chat and dashboard visible inside the floating mini-window instead of collapsing into a blank screen.
* **Transition Re-entry Lock:** Added a programmatic state lock in `enterFloatingWindowMode()` and `onFloatingWindowModeChanged()` to prevent double-invocation of the native window transition, eliminating Android `ActivityClientController onTransact aborts`.
* **Safe Badge Unstash Interaction:** Updated `#pip-stashed-badge` to harmlessly clear the stashed view state upon tapping rather than re-invoking native PiP entry while already in floating mode.
* **Decoupled Haptics During Window Transition:** Moved haptic triggers prior to window transition execution, eliminating audio/vibrator IPC collisions with OEM window managers.

### 2. Live Chat Feed Lock & Unlock Protection
* **Guaranteed Unlock Access:** Confirmed `[🔒 Locked]` / `[🔓 Unlocked]` toggle button stays elevated at `z-50` with direct pointer event passthrough, ensuring riders can reliably lock or unlock feed filters at any time.


## Version 1.0.68 (2026-10-27)

### 1. PiP (Picture-in-Picture) Floating Window Stability Fix
* **Elimination of Instant Window Closure:** Resolved the bug where entering PiP mode caused the app to instantly close or dismiss on Android 12+ (specifically on Infinix, Tecno, and OEM systems).
* **Safe Transition Architecture:** Removed conflicting gesture flags (`autoEnterEnabled` & `seamlessResize`) from programmatic triggers, preventing window manager transaction aborts.
* **Transition Guarding & Source Rect Hint:** Added an `isEnteringPip` state lock to eliminate race conditions from `onUserLeaveHint()`, along with hardware bounds hints (`sourceRectHint`) for smooth window scaling.
* **Manifest Modernization:** Configured `android:resizeableActivity="true"` and `android:enableOnBackInvokedCallback="false"` to prevent system back-gesture interceptions.

### 2. Live Chat Feed Lock Button Responsiveness
* **Isolated Stacking Context (`z-50`):** Fixed the lock button being unclickable when in the locked state. The toggle button is now elevated to its own independent stacking context (`z-50`) with persistent inline style enforcement, ensuring it remains immediately clickable even when feed misclick protection is active.
* **Target Origin Verification:** Added event target checks in `onChannelBarLockedClick` to guarantee lock toggle interactions are never intercepted by the background click-guard overlay.

## Version 1.0.67 (2026-10-27)

### 1. Live Chat Feed Channel Bar Lock (Misclick Protection)
* **Default Locked Protection:** The source filter bar (`#rider-chat-channel-bar`) and Full Booking mode trigger on the Live Chat Feed are now locked by default to prevent accidental misclicks by riders while scrolling through incoming customer conversations.
* **1-Tap Lock / Unlock Toggle:** Added a prominent `[🔒 Locked]` / `[🔓 Unlocked]` toggle button with instant visual and haptic feedback.
* **Intelligent Click-Guard:** When locked, chips and buttons are dimmed to 60% opacity with an active overlay that intercepts errant taps and notifies the rider (`"🔒 Feed filters are locked to prevent misclicks. Tap 🔓 on the right to edit."`).

### 2. Password Removal Direct Login Fix
* **Password-Free Rider Authentication:** Resolved the bug where riders whose passwords were removed by an administrator in the Roster could not log into the app because the login modal still demanded a password.
* **Auto-Routing to Setup Modal:** Cleared-password riders now bypass password entry automatically and are guided straight to the rider password setup modal.

### 3. PiP (Picture-in-Picture) UI Thread Safety & Floating Button Clean-Up
* **Main UI Looper Thread Dispatch:** Fixed native Android `IllegalStateException` on PiP mode entry by ensuring `enterPictureInPictureMode` is always invoked on the main UI looper Handler, preventing WebView worker thread crashes.
* **Streamlined PiP Buttons:** Removed cluttered and redundant PiP buttons from inside the customer chat modal and the live chat feed, retaining only the clean, dedicated top header button.

### 4. "Share Location" Map Picker Navigation Isolation
* **Checkout Wizard Misdirection Fix:** Resolved the bug where clicking "Share Location" in the chat modal inadvertently triggered history state pop navigation into the customer checkout wizard.
* **In-Place Modal Overlay:** Map location picking from chat is now fully isolated as an in-place modal overlay with zero history stack interference.

### 5. Chat Modal Toolbar Cleanup
* **Duplicate Menu & Rates Buttons Removed:** Cleaned up excessive Menu and Rates buttons from the customer chat header bar and cater action row, preserving only the dedicated action buttons located next to the `[⚡ Quick]` toolbar button.

## Version 1.0.66 (2026-10-27)

### 1. Fix Duplicate Page Echo Messages in Chat
* **Rider vs Page Echo Deduplication:** Resolved the bug where sending a message (or rates guideline) via the app caused duplicate messages to display in the chat (one from the rider like "Hero Dinong" and a duplicate echo from the Facebook Page like "Camiling Delivery by Lolalex").
* **Human Rider Priority Resolution:** Updated message filtering to always prioritize and preserve the authentic human rider name and photo, dropping the generic page echo.
* **Smart Content & Mid Match in Meta Sync:** Updated `syncCurrentThreadFromMetaGraph` to cross-reference existing rider messages before inserting. If an existing message matches the content and timestamp window, the Meta message ID is linked without creating a second bubble or duplicate database record.
* **Real-Time Stream & Render Deduplication:** Added deduplication in `renderRiderMessages`, `appendOrUpdateSingleRiderMessage`, and `child_added` event listeners, preventing duplicate bubbles from rendering and automatically purging any previously stored duplicate `m_...` keys from Firebase RTDB.

### 2. Facebook Page User vs. App Rider Identity Differentiation
* **Page Staff & Admin Distinction:** Direct messages sent from Facebook Page Inbox or Meta Business Suite are now cleanly labeled as **Page Admin** with a dedicated blue Admin shield badge (`🛡️ Admin`), eliminating the generic long Page name.
* **App Sender Identity Preservation:** Messages sent through the Lokalex App or Admin Dashboard preserve the authentic rider or dispatcher's name, avatar, and role (`rider` vs `admin`), providing full accountability across all conversations.

### 3. High-Speed Menu Picture Transmission & Document Clarity
* **Meta CDN Reusable Attachment IDs:** Integrated automatic capture and reuse of Meta's `attachment_id` for store menu pages. Once a menu page is sent, subsequent sends to any customer deliver near-instantaneously (~150ms) straight from Facebook's CDN cache without re-downloading from Firebase.
* **Unified 1-Call Delivery:** Streamlined menu photo transmission to skip redundant secondary text caption requests, cutting network requests in half and preventing duplicate customer notification sounds.
* **Pipelined Batch Dispatch:** Replaced artificial 800ms delays with a 60ms pipelined dispatch queue and pre-fetched customer metadata, reducing a 5-page menu transmission time from ~25 seconds down to ~3–4 seconds.
* **2048px High-Density Document Clarity:** Standardized menu scanner and native camera uploads to 2048px with subpixel text contrast enhancement (`contrast(1.08) brightness(1.02)`), keeping menu prices, descriptions, and fine print crystal clear while slashing file sizes by over 80%.

## Version 1.0.65 (2026-10-27)

### 1. High-Performance Facebook Page Chat Fetching & Real-Time Sync
* **Parallel Meta Graph API Fast-Sync:** Added direct parallel synchronization with Meta's edge servers (`https://graph.facebook.com/v19.0/me/conversations?user_id=...`) when opening customer chats. Eliminates webhook wait times and instantly retrieves messages directly from the Facebook Page within 150–250ms.
* **1-Tap Instant Facebook Sync Button:** Integrated an instant refresh button (`#rider-chat-sync-fb-btn`) with spin animation directly on the customer chat header for on-demand synchronization with the Facebook Page.
* **Multi-Path Single Atomic Database Writes:** Upgraded the webhook pipeline (`cloudflare-worker.js` & `server.js`) to use single atomic multi-path `PATCH /.json` calls, writing message payloads, thread previews, timestamps, and index maps simultaneously in a single <60ms request.
* **Zero-Latency In-Memory Caching:** Introduced persistent RAM caching for Page Access Tokens and customer identities within webhook worker isolates, completely eliminating redundant database read queries on subsequent messages.

## Version 1.0.64 (2026-10-27)

### 1. Audio Ducking Bug Fixed (Other Apps Volume Preservation)
* **Elimination of Silent Audio Loop:** Completely removed the background silent audio element (`silentAudioEl`) and the continuous 25-second Web Audio oscillator loop that forced Android's `AudioManager` to lower ("duck") other apps' media volume (Spotify, YouTube, podcast players) whenever Lokalex was opened.
* **Auto-Suspension of Audio Context:** Added automatic `AudioContext` suspension (`suspendAudioContextIfIdle()`) after synthesized chimes or delivery reminder alarms finish playing, ensuring Android audio focus is immediately returned to background music players at 100% full volume.
* **Pure Worker & Native Background Keep-Alive:** Background connectivity and WebSocket keep-alives are now maintained exclusively through dedicated Web Worker heartbeat timers and the native Android `LokalexForegroundService`, guaranteeing zero audio sub-system interference.

### 2. PiP Side-Docking Stashed Badge Icon
* **Native Android PiP Stashing Support:** Implemented Android 12+ (API 31+) PiP stashing callbacks via `Activity.onPictureInPictureUiStateChanged(PictureInPictureUiState pipState)` and `pipState.isStashed()`.
* **Edge-Docked Badge View:** When the floating window is dragged or flung to the side bezel of the screen, the complex dashboard and chat elements are cleanly hidden, displaying an elegant circular glowing Lokalex badge icon (`Logo.png`) with an active green live pulse.
* **Responsive Viewport Fallback:** Added `@media (max-width: 170px)` rules ensuring that narrow window dockings on any Android OEM skin seamlessly show the clean badge view.
* **1-Tap Re-Expansion:** Tapping the side badge icon instantly re-expands the app into interactive floating or full-screen view.

### 3. Smart Cart Scrolling Physics & List Performance Optimization
* **Gesture Axis Disambiguation:** Redesigned `cartGestures.js` touch evaluation with Cartesian threshold detection (`diffY` vs `diffX`). When the user moves vertically, swipe-to-delete horizontal translation is immediately released, allowing the native browser compositor to execute vertical scrolls with zero hitching.
* **Compositor Momentum Scrolling:** Applied `touch-action: pan-y; -webkit-overflow-scrolling: touch; overscroll-behavior-y: contain; will-change: scroll-position;` to `#cart-items-list` for smooth 60–120 FPS inertial scrolling.
* **Off-Screen Layout Optimization:** Integrated modern `content-visibility: auto; contain-intrinsic-size: 0 115px;` on all cart item cards, skipping off-screen DOM layout and paint work when managing large orders with dozens of items.

## Version 1.0.63 (2026-10-27)

### 1. Directory Credit Depletion & Disabled Enforcement Fix
* **Strict Honor of Disabled System:** Fixed the bug where rider credits continued to deplete when clicking "View Location" on customer entries even after the credit system was toggled OFF in Admin Directory Credit settings.
* **Instant Free Access When Disabled:** When the credit system is turned OFF (`enabled: false`), viewing customer GPS locations bypasses the credit confirmation modal entirely and opens the map link directly with zero credit deductions and no minimum balance requirement.
* **Real-time Status Feedback:** The Directory Credits pill on the home dashboard dynamically reflects the system status, showing "OFF" when disabled by an administrator and giving riders clear visibility that directory lookups are free.

### 2. Auto-Message Name Display Formats (First, Last, or Whole Name)
* **Configurable Name Display Preferences:** Added dedicated selector dropdowns in the Admin Auto-Message modal to configure how names are presented in automated messages for both Customer and Rider (`First Name Only`, `Last Name Only`, or `Whole Name`).
* **Dynamic Name Formatting Tags:** Added granular template placeholder tags:
  * `{customerFirstName}`, `{customerLastName}`, `{customerFullName}`
  * `{riderFirstName}`, `{riderLastName}`, `{riderFullName}`
  * Standard `{customerName}` and `{riderName}` dynamically format based on the admin's chosen format setting.
* **1-Tap Insert Tag Buttons:** Added quick-insert chip buttons for first name, last name, and full name tags in both the "Being Catered" and "Mark Done" message template editors.

## Version 1.0.62 (2026-10-27)

### 1. Store Menu Camera: 1x Framing & Blur-Free HD Capture
* **Zero-Lag WYSIWYG Video Capture:** Eliminated the blurry snapshot bug caused by `ImageCapture.takePhoto()` autofocus reset/hunting cycles on Android multi-camera hardware. Replaced with direct frame capture from the live, focused HTML5 video stream onto an off-screen HD canvas with high-quality bicubic smoothing (`imageSmoothingQuality = 'high'`).
* **Sensor Discrepancy & 0.6x Distortion Fix:** Fixed the issue where photos were captured significantly wider (0.6x sensor effect) than the 1x viewfinder preview. Accurate `object-cover` viewport calculations ensure the captured frame exactly matches the on-screen framing down to the pixel.
* **Preserved Viewfinder Zoom:** Accurately retains digital and hardware zoom levels (1x, 1.5x, 2x, 3x) in the captured photo.
* **Shutter Flash & Tap-to-Focus UI:** Added an instant white shutter flash animation (`#menu-camera-shutter-flash`) upon capture, plus an interactive amber focus ring (`#menu-camera-focus-ring`) when tapping anywhere on the viewfinder to re-lock continuous auto-focus.
* **Orientation & Document Clarity:** Ensured landscape and portrait rotations with orientation lock enabled maintain crisp, legible document text and menu prices.

### 2. Floating Window Mode (Picture-in-Picture)
* **Native Android PiP Multitasking:** Added native Picture-in-Picture mode support to keep Lokalex visible as a floating window while using navigation, messaging, or other apps.
* **1-Tap Quick Access Buttons:** Integrated floating window mode buttons directly on the top app header (`#header-floating-window-btn`), Home Dashboard (`#dashboard-float-window-btn`), and Customer Chat modal header.
* **Adaptive PiP UI Layout:** Responsive compact styling (`html.in-floating-mode`) automatically condenses dashboard cards and chat views for optimal readability in small window dimensions.

### 3. Background Persistence & Screen-Off Execution
* **Hardware Wakeup Watchdog (`BackgroundWatchdogReceiver`):** Configured `AlarmManager.setExactAndAllowWhileIdle(RTC_WAKEUP, ...)` to ensure Android CPU hardware wakes up periodically even in deep Doze mode when the screen is off or out of focus.
* **Foreground Service Modernization:** Migrated foreground service type to `remoteMessaging|location` in `AndroidManifest.xml` to prevent the 6-hour background timeout on modern Android versions.
* **Swipe-Away Persistence & Screen Keep-Alive:** Persists across swipe-away dismissals via `onTaskRemoved` and prevents premature screen timeouts during active app navigation.

### 4. Directory Scrolling & Touch Physics Fix
* **Unrestricted Directory Scrolling:** Fixed the issue where touch gestures could not scroll in any of the directory lists (Customers, Stores, and Rates & Barangays). Removed global `overscroll-behavior-y: contain` and restrictive `touch-action` rules that trapped gesture chaining in the Chromium compositor.
* **Guaranteed Scroll Handshake:** Added explicit `touch-action: pan-y; -webkit-overflow-scrolling: touch;` on `#record-list` and ensured view transitions (`switchView` and `openDirectory`) automatically clear any lingering body scroll locks (`overflow-hidden` / `touch-none`).

### 5. Customizable Automated Message Dispatch (Admin-Managed)
* **Admin-Only Configuration & Cloud Sync:** Automated message controls (toggling on/off and customizing message templates for both Catering and Done milestones) are strictly restricted to administrators. Configuration synchronizes globally across all riders in real time via Firebase Realtime Database (`settings/autoMessage`).
* **Scenario 1 - Being Catered:** Dispatches an introductory greeting message when a customer order is actively being catered.
* **Scenario 2 - Marked as Done (Receipt Protected & Active Catering Only):** Fixed the issue where Done auto-messages fired when moving non-catered Inbox threads to Done or when replying to follow-up messages on finished threads. Done auto-messages now strictly require:
  1. The customer must be actively catered on the roster and completing delivery.
  2. A verified receipt must exist for the order.
  3. Single-use receipt consumption guarantees that a receipt will never trigger a duplicate Done message if the thread is replied to or re-archived.
* **Dynamic Smart Placeholders:** Supports dynamic template parameters: `{customerName}`, `{riderName}`, `{receiptTotal}`, `{receiptNumber}`, and `{time}`.
* **Admin Interface Access:** Accessible to authorized administrators via the Live Chats header (`Auto-Msg` button), the Dashboard Admin Toolbar, and Profile Settings. Hidden from regular riders.

## Version 1.0.61 (2026-10-26)

### 1. App Startup & USB Debugging Smoothness Optimization
* **Startup Lag Elimination:** Completely eliminated the 30-second to 1-minute initial boot lag on lower-spec mobile devices (Qualcomm Snapdragon 460 / 4GB RAM) by addressing CPU thread blocking and uncoordinated network queries during launch.
* **Firebase Offline Outbox Self-Healing:** Fixed an infinite replay loop caused by unauthorized mutations (e.g., stale `chatPresence` writes) returning `PERMISSION_DENIED`. Added automatic discarding of non-retryable permission errors and startup purging of expired offline queue entries older than 15 minutes.
* **Coalesced Real-time Event Streams:** Replaced the 240-event synchronous storm in `cateredSyncManager` with a 120ms debounce coalescer (`scheduleBatchedSyncEvents`), collapsing consecutive `cateredUpdated`, `receiptsUpdated`, and `rosterUpdated` dispatches and IndexedDB writes into a single batch.
* **O(1) Customer Thread Duplicate Suppression:** Optimized `processCustomerChatMetaData` in `chatFeedListener.js` by pre-indexing Facebook Messenger customer names into an $O(1)$ `Set`, eliminating over 20,000 quadratic ($O(N^2)$) regex and token comparisons during each customer metadata update.
* **Deferred Heavy Background Sync:** Shifted `directory.silentSyncDirectory()`, `runBackgroundPersistenceSync()`, and `sweepStaleShiftsFromPriorDays()` to execute 20–25 seconds after launch, freeing up 100% of the main JavaScript UI thread during the critical initial user interaction window.
* **60fps UI & Gesture Responsiveness:** Reduced 99th percentile frame times from over 4,500ms down to 61ms, maintaining smooth 60fps scrolling and eliminating frame deadline misses and high input latency.

## Version 1.0.60 (2026-10-25)

### 1. Store Menu Camera: Hardware Gravity Sensor Auto-Orientation
* **Physical Gravity Detection (`devicemotion`):** Added hardware gravity sensor monitoring (`accelerationIncludingGravity`) to automatically switch the camera between Portrait and Landscape orientation even when the phone's system Orientation Lock (portrait lock) is enabled.
* **Orientation Lock Bypass:** Removed the premature screen orientation return that previously prevented accelerometer and gyroscope readings from being evaluated when the phone was locked in portrait.
* **Jitter & Flat Surface Protection:** Added a hysteresis threshold (`|acc.x| > |acc.y| + 1.8`) to prevent rapid flipping when held at slight angles, and resting-flat detection (`|acc.z| > 8.2`) to maintain the current orientation when the phone is placed on a table.
* **Direction-Aware Photo Rotation:** Integrated `lastDetectedAccX` and `tiltGamma` into `ensurePhotoOrientation` so wide landscape photos are rotated correctly before saving regardless of system lock status.

### 2. Store Menu Camera: Clean Viewfinder (Overlay Removed)
* **Framing Box & Corner Brackets Removed:** Removed the yellow document corner brackets, border lines, and center badge overlay from the camera viewfinder (`#menu-camera-viewfinder`) for a clean, unobstructed edge-to-edge view.
* **Header Status Feedback:** Relocated orientation feedback cleanly into the top bar (`#menu-camera-orient-btn` and `#menu-camera-sub`), providing non-intrusive status cues without covering the camera view.

### 3. In-App Change Log & Release Notes
* **Change Log Display Below Version:** Added a dedicated "Change Log" button and expandable details view right below the app version tracker in the Home Dashboard, Profile Settings, and Version Selector modal.
* **Dynamic Markdown Parser:** Renders the complete contents of `CHANGELOG.md` into formatted release notes cards with offline support and automatic GitHub synchronization.

## Version 1.0.59 (2026-10-25)

### 1. Store Menu Camera & Lightbox Stacking Context Fix
* **Camera Modal Stacking Elevation:** Fixed the issue where the camera modal (`#store-menu-camera-modal`) rendered underneath the store menu gallery modal (`#store-menu-gallery-modal`). Increased the camera modal's z-index to `1000060 !important` and ensured it is dynamically re-appended to `document.body` so it reliably sits at the very top of the DOM stacking context above the gallery (`1000010`).
* **Gallery Lightbox Elevation:** Elevated the menu full-screen photo lightbox (`#gallery-lightbox`) z-index to `1000050 !important`, ensuring high-resolution image previews open cleanly on top of the store menu.
* **Recipient Picker Elevation:** Raised the customer recipient selection picker (`#menu-recipient-picker-modal`) to z-index `1000020`, guaranteeing full visibility when sharing menus directly from the gallery.

## Version 1.0.58 (2026-10-25)

### 1. Commission Page: Admin Rider Isolation & Report Fix
* **Admin Rider Filter Isolation Fix:** Fixed the issue where isolating a single rider from the admin dropdown (`#admin-rider-select`) displayed a blank ledger with 0 records. Implemented `checkRiderFilterMatch` to accurately reconcile rider display names with numeric Telegram IDs and roster records across the commission calculation engine.
* **Daily Report Text Isolation:** Corrected rider isolation in the exportable Daily Summary Report text (`generateDailyReportText`), ensuring isolated rider breakdowns compute gross totals, rider shares, and company fees properly.
* **Settlement Status Protection:** Prevented marking or reverting settlements when "All Riders" is selected, requiring an isolated rider selection before committing payment statuses.

### 2. Map Calculation & Catering Roster Map Links: Public Web Hosting & Chrome Breakout
* **Public Domain URL Resolution (Localhost Loopback Fix):** Fixed the bug where generated map calculation (`?mapcalc=...`), customer delivery tracking (`?track=...`), and mutual live GPS (`?livegps=...`) links defaulted to `http://localhost` when generated inside the Android app (Capacitor) or development environments. All customer-facing links are now canonically anchored to the public GitHub Pages domain (`https://mielglitx.github.io/Lokalex-Complete-Tool-Kit/`).
* **Force External Google Chrome Browser Breakout:**
  * Implemented `isInAppBrowser()` detection for Facebook Messenger, Instagram, and webview environments.
  * Added automated Android Chrome Intent launching (`intent://...#Intent;scheme=https;package=com.android.chrome;...`) to break out of in-app webviews directly into standalone Google Chrome.
  * Added user-facing fallback banners (`#mapcalc-iab-chrome-banner`, `#track-iab-chrome-banner`, `#livegps-iab-chrome-banner`) equipped with a 1-tap **"Switch to Chrome Browser"** button and clear guidance on using the Messenger 3-dots (⋯) menu.
* **Instant Native Location Permission Prompt:** Customer portals for Map Calculation, Live Tracking, and Mutual GPS now automatically trigger location requests immediately upon opening, presenting the browser's native location permission dialog without requiring manual button taps.

## Version 1.0.57 (2026-10-25)

### 1. Delivery Fare Rates Quick-Send in Customer Chat
* **Chat Header, Action Bar & Quick-Toolbar Access:** Added dedicated "Rates" pill button (`#rider-chat-rates-pill`) in the chat header, an action bar "Rates" button (`#rider-chat-send-rate-btn`), and an input toolbar rate icon button (`#rider-chat-rates-input-btn`) directly next to the message field for instant access inside any customer chat.
* **In-Chat Delivery Fare Rates Picker Modal (`#chat-fare-rate-picker-modal`):** Allows riders to view and filter standardized delivery rates by Origin Municipality and Destination Municipality/Barangay, with instant text search and organized card layouts showing Origin, Destination, Base Fare, and Additional Rates.
* **Dual Dispatch Modes (Insert to Input vs. Direct Quick-Send):**
  * **"Insert" Button:** Formats the standard delivery rate details into a clean chat message template and inserts it directly into the chat input field for optional rider customization before sending.
  * **"Send Rate" Button:** Prepares the standardized delivery rate and triggers an in-app confirmation modal for immediate 1-tap dispatch into the active chat thread.
* **Pre-Send Confirmation Modal (`#fare-rate-send-confirm-modal`):** Displays a verified breakdown (Origin → Destination, Delivery Fee, and Customer Recipient Name) before any delivery fare rate is dispatched to avoid accidental sends.

### 2. Fee Rates Directory Auto-Fill & Suggestive Inputs
* **Automatic Destination Pre-Fill:** When viewing a destination in the Fee Rates Directory and clicking "Add New Rates", the destination municipality and destination region are automatically pre-filled to match the currently viewed destination, saving riders repetitive manual selection.
* **Suggestive Typewritten Textboxes (`<input list="...">`):** Converted the Destination Region and Destination Municipality from static dropdown selects into modern, suggestive typewritten inputs with dynamic `<datalist>` auto-suggestions.
* **Dynamic Cascading Suggestions:** Typing or choosing a Region dynamically filters and populates the Municipality datalist (`#form-rate-municipality-list`) via the Philippine Standard Geographic Code (PSGC) dataset, matching the behavior of the Barangay suggestive input.
* **Full Backward Compatibility:** Maintained fallback compatibility with existing directory records and custom municipality/region naming across the application.

### 3. Rider Profile Pictures & Avatar Stability Overhaul
* **Elimination of Temporary 72-Hour Litterbox Uploads:** Removed temporary 72-hour `litterbox.catbox.moe` photo uploads. All new rider profile photo uploads are now stored permanently using compressed high-resolution base64 data URLs when Firebase Storage is bypassed, ensuring avatars never expire.
* **Automatic Dead/Expired Link Sanitization:** Added automatic detection and sanitization that purges expired Litterbox URLs (`litterbox.catbox.moe`) from local storage and memory on app startup, rider login, and roster sync.
* **Universal Fallback UI (`onerror` Handlers):** Added inline `onerror` fallback handlers and defensive fallback logic across all avatar elements in the application:
  * Main Header User Avatar (`#header-user-avatar`)
  * Rider Profile Settings Preview (`#prof-modal-avatar-preview`)
  * Avatar Picker Modal Preview (`#avatar-picker-preview`)
  * Admin Controls Rider Info Modal (`#rider-info-avatar`)
  * Customer Chat Feed Message Avatars
  * Team Comms Message Avatars
* **Startup & Real-Time Profile Photo Hydration:** Ensured the rider's active avatar is hydrated immediately on app launch from local storage and continuously synced in real time with Firebase RTDB (`roster/` and `riders/` nodes).

## Version 1.0.56 (2026-10-25)

### 1. Restaurant Menu Directory & Quick Send in Customer Chat
* **In-Chat Quick Menu Directory Picker:** Added dedicated header shortcut pill (`#rider-chat-menu-pill`) and action bar button (`#rider-chat-send-menu-btn`) inside active customer chats to browse and dispatch physical store menus directly with 1 tap.
* **Store Deduplication & Unified Card Listing:** Fixed duplicate store cards (e.g. Chowking x2, Chooks To Go x2). Directory records and Firebase metadata entries are now unified into a single card per store with accurate page counts.
* **Special Character & Apostrophe Crash Fix (Cindy's):** Eliminated the syntax crash caused by decoded HTML entity apostrophes in inline onclick handlers. Switched to HTML5 data attributes (`data-store-name`, `data-composite-key`, `data-meta-key`) and robust event delegation.
* **Multi-Candidate Key Resolution ("No Saved Photos" False Alarm):** Fixed first-click failure on Chowking by automatically resolving multiple candidate key variants (`stores` + clean name, stripped municipality prefixes, metadata keys) across IndexedDB and Firebase RTDB.

### 2. Pre-Send & Post-Send In-App Confirmation Modals
* **Custom Pre-Send Confirmation Modal (`#menu-send-confirm-modal`):** Replaced native browser `confirm()` with a styled in-app modal showing Store badge, Customer badge, and exact page count (e.g., *"Send all 4 menu pages of Chowking to Amiel Juralbal Yalung?"*).
* **Custom Post-Send Confirmation Modal (`#menu-sent-confirmation-modal`):** Triggers immediately upon dispatch with recipient confirmation, a 1-tap **"View in Chat"** button that focuses and scrolls to the sent pages, and a **"Done"** dismiss button.
* **Consistent Across All Flows:** Fully integrated into Chat Quick Send, Store Directory Menu Gallery (Send All / Send Selected), and the Customer Recipient Picker.

### 3. "Seen by" Badges Placement (Accurate Last-Seen Anchor)
* **Customer Seen Badge Anchor:** Customer seen badge (`Seen by [Customer Name]` + avatar) now strictly attaches **underneath the last message sent by the rider that the customer has actually seen** (`isExplicitSeen || msgTs <= customerLastSeenTs || msgTs <= latestCustomerReplyTs`), never floating at the bottom when newer unread messages exist.
* **Rider Seen Badge Anchor:** Rider seen badge (`Seen by [Rider Name]` + badge) now strictly attaches **underneath the exact message that was on screen when the rider viewed the thread** (`msgTs <= seenAt`), never forced to the bottom if newer incoming customer messages have arrived.
* **Independent Multi-Participant Positioning:** Customer and Rider seen indicators are positioned independently at their respective last-seen milestones.

### 4. Facebook Messenger Image Dispatch & Cloudflare Worker Optimization
* **Base64 Payload Compression:** Added client-side canvas compression for large base64 menu photos before forwarding to Facebook Messenger via Cloudflare Worker. Guarantees payloads remain under 45KB, preventing HTTP 413 (Payload Too Large) and 502 Bad Gateway errors.
* **Instant Optimistic Chat UI Update:** Dispatched menu pages immediately reflect in the active chat bubble view without waiting for round-trip webhook echo.

### 5. App-Wide English Language Standardization
* **Complete English Localization:** Standardized notifications, toasts, modals, confirmation dialogues, action sheets, and status prompts across the entire app to clean, professional English.

## Version 1.0.55 (2026-10-25)

### 1. Store Menu Camera & Photo Quality Overhaul
* **Auto-Orientation Detection:** Camera detects device orientation (portrait vs. landscape) in real time via gyroscope and screen orientation APIs, automatically orienting captured photos before preview and upload.
* **Pinch-to-Zoom & Hardware Zoom Slider:** Added interactive zoom gestures and a hardware zoom slider using native MediaStream track capabilities.
* **Sharpness & Speed Optimization:** Eliminated photo blurriness by capturing at the camera sensor's maximum supported native resolution before compression, and accelerated image processing to eliminate capture lag.

### 2. Live Chat Real-Time Presence, Typing & Seen Indicators
* **In-Thread Presence Banner:** Displays a real-time status banner at the top of the chat thread showing who is currently viewing/opening the chat.
* **Typing Indicator Bubble:** Shows real-time typing indicators both inside the message stream ("typing...") and on chat feed cards.
* **"Seen" Tracking:** Tracks and displays who has opened and viewed messages in the chat thread.

### 3. Alarm Chimes Filtering (Catered Order Sound Isolation)
* **Stopped Non-Catered Chimes:** Riders now only receive acoustic notification alarm chimes for customers they are actively catering (`isMyCustomerThread === true`).
* **Removed Admin Chime Bleed:** Removed an override that previously caused team leaders/admins to hear chimes for every customer catered by other riders.
* **Live Roster Caterer Resolution:** Added `getActiveRosterCaterer` before chime evaluation so orders catered in the active roster never falsely fall into the general inbox chime.
* **Inbox Chime Silencing:** Silenced unassigned inbox/applicant/done chimes on active rider sessions.

### 4. Rider Profile GCash Persistence
* **Instant Profile Credential Sync:** Fixed the bug where saving GCash details in profile settings didn't reflect when opening the rider's profile modal.
* **Multi-Node Sync:** Unified syncing across Firebase RTDB (`riders/`, `roster/`, and `gcash/`) and local storage.
* **Profile Display:** Added GCash Name and Number fields directly to the Rider Profile view.

### 5. Customer Directory Linking & Folder Preservation
* **Catering Folder Preservation:** Fixed the issue where linking a catered customer to an existing directory account with a slightly different name (e.g. *Zyra Mae Manalon* vs. *Zyra Mae Manalon Villegas*) kicked the thread into the inbox.

### 6. Stability & Startup Fixes
* **White Screen Fix:** Resolved the runtime `ReferenceError: startChatTypingListener is not defined` in `riderChat.js` by properly importing presence/typing listeners.
* **Syntax Cleanups:** Fixed parser diagnostics in `profileSave.js`.

