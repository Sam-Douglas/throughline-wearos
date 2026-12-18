# Wear OS standard: throughline source

This page comes from the graph in `idd/standard/`. The command
`tl -C idd/standard docs docs/standard.md`, run from the repo root, writes everything between the
`tl:` markers, and CI fails when this page and the graph disagree. Write prose
only outside the markers.

The standard restates Google's Wear OS and Google Play rules for watch apps and
their tiles. It does not cover watch faces or complications, and it holds
nothing about any one app. It holds
<!-- tl:count item.type = 'checklist_item' -->
23
<!-- tl:end -->
checklist items,
<!-- tl:count item.type = 'guideline' -->
22
<!-- tl:end -->
guidelines and
<!-- tl:count item.type = 'non_goal' -->
15
<!-- tl:end -->
checklist IDs that do not apply.

## Use the standard

Add the standard as a source in your graph's `throughline.toml`. Pin a tag,
because a tag never moves:

```toml
[[sources]]
namespace = "wearos"
url = "https://github.com/Sam-Douglas/throughline-wearos"
ref = "v1"
subdir = "idd/standard"
```

Link your requirements to the standard's items, and stamp each link:

```sh
tl link REQ-0007 wearos:CHK-0002 --type satisfies --stamp
```

When you move your pin to a newer tag, `tl check` flags each requirement whose
linked rule changed.

Each tag is an edition, numbered v1, v2 and on, and a higher number is a newer
edition. Each release on GitHub lists the items that changed. The tag
`v2026.12.18` holds the same standard as `v1`.

## Purpose

<!-- tl:catalog item.type = 'intent' -->
**INT-0001 — Wear OS rules that app graphs cite once** — `intent`, status `ratified`

> Wear OS app graphs need Google's Wear OS and Play rules as items they can link to. The standard restates each rule once, with its source, its version and its force, so no app restates them.

**origin**: ai

*Ratified by:* Sam Douglas
<!-- tl:end -->

## Wear OS quality checklist

Google Play reviews Wear OS apps against these items. Each item's `source_ref`
holds its checklist ID.

<!-- tl:catalog item.type = 'checklist_item' -->
**CHK-0001 — Text and controls follow the user's font size** — `checklist_item`, status `ratified`

> The app follows the font size the user sets in system settings. At a larger size, no text or control overlaps another or runs past the screen edge.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-V1 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0002 — Touch targets are at least 48x48dp** — `checklist_item`, status `ratified`

> Each touch target in the app is at least 48x48dp.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-V2 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0003 — Swipe closes almost every screen** — `checklist_item`, status `ratified`

> The user can swipe to close almost every screen. An ongoing fitness screen or a panning screen, such as a map, is exempt but shows a clear close control.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-V3 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0004 — Long-running work shows as an ongoing activity** — `checklist_item`, status `ratified`

> When the app performs a long-running operation for the user, it uses an OngoingActivity or a Live Update notification.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-V4 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0005 — The app keeps its state when it leaves the foreground** — `checklist_item`, status `ratified`

> The app keeps user and app state when it leaves the foreground, so back navigation and other state changes lose no data. When the user returns within minutes, the app restores its previous state as closely as it can.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-V5 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0006 — The launcher shows the right icon and name** — `checklist_item`, status `ratified`

> The app launcher shows the app's icon and name correctly, consistent with the device.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-V6 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0007 — A view that scrolls as a whole shows a scroll bar** — `checklist_item`, status `ratified`

> A view that scrolls as a whole shows its scroll bar when the user interacts with it.

*Rationale:* WO-V8 links to Google's best-practices page, which limits the scroll bar to a view that scrolls as a whole.

*Derives from:* INT-0001, SRC-0001, SRC-0009

**source_ref**: WO-V8 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0008 — A tile asks a signed-out user to sign in** — `checklist_item`, status `ratified`

> If the app has a tile, the tile prompts a user with no active sign-in to sign in when the user opens it.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-V9 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0009 — A tile has a preview** — `checklist_item`, status `ratified`

> If the app has a tile, the app gives it a preview of its content for the tile manager on watch and phone.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-V10 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0010 — Apps and tiles use a black background** — `checklist_item`, status `ratified`

> Every app screen and every tile uses a black background.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-V13 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0011 — Text is at least 12sp, or 10sp if not essential** — `checklist_item`, status `ratified`

> Essential text is at least 12sp, and non-essential text is at least 10sp.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-V14 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0012 — The splash screen shows the launcher icon on black** — `checklist_item`, status `ratified`

> At startup the app shows a 48x48dp app icon on a black background. This splash icon matches the launcher icon.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-V15 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0013 — Content fits every watch shape** — `checklist_item`, status `ratified`

> App content fits within the physical display, and no text or control overlaps another or runs past the screen edge. The content is at least the size of a 192dp circle.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-V16 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0014 — The app meets Play's target API level** — `checklist_item`, status `ratified`

> The app meets Google Play's target API level requirements.

*Derives from:* INT-0001, SRC-0001, SRC-0006

**source_ref**: WO-P1 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0015 — The app runs its tasks without crashing** — `checklist_item`, status `ratified`

> The app installs, launches and completes its necessary tasks without crashing.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-P2 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0016 — A non-standalone app works with its companion** — `checklist_item`, status `ratified`

> For a non-standalone app, the companion app connects with the Wear app and lets the user use the Wear app as expected.

*Derives from:* INT-0001, SRC-0001, SRC-0004

**source_ref**: WO-P5 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0017 — No username or password entry on the watch** — `checklist_item`, status `ratified`

> The app never asks the user to type a username or password on the watch.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-P6 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0018 — The app follows Play policies** — `checklist_item`, status `ratified`

> The app follows the requirements of the Play Developer Policy Center.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-G1 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0019 — The Play listing describes the Wear app** — `checklist_item`, status `ratified`

> The Play listing names the app's main features and does not mention Android Wear. It mentions any tile or complication the app includes. The listing is in every language the app offers.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-G2 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0020 — App icons follow Play's icon specifications** — `checklist_item`, status `ratified`

> The app icons follow the Google Play icon design specifications.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-G3 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0021 — Play screenshots show only the current Wear app** — `checklist_item`, status `ratified`

> The Play listing has at least one 1:1 screenshot of the current app on Wear OS. Screenshots show only the app interface, with no transparency, masking, device frame or added text or graphics.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-G5 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0022 — Wear and companion apps share package name and signing key** — `checklist_item`, status `ratified`

> If the Wear app has a companion app, both apps use the same package name and the same signing key.

*Derives from:* INT-0001, SRC-0001, SRC-0005

**source_ref**: WO-G7 · **origin**: ai

*Ratified by:* Sam Douglas

**CHK-0023 — Paid features come with review credentials** — `checklist_item`, status `ratified`

> An app with paid features gives login credentials in the Play Console, so that the review can test the full app.

*Derives from:* INT-0001, SRC-0001

**source_ref**: WO-G8 · **origin**: ai

*Ratified by:* Sam Douglas
<!-- tl:end -->

## Guidelines that Play enforces

<!-- tl:catalog item.type = 'guideline' AND item.attrs.binding = 'enforced' -->
**GDL-0001 — New apps and updates target API 35 or higher** — `guideline`, status `ratified`

> A new Wear OS app or app update targets Android 15, API level 35, or higher. Play applies this from 31 August 2026.

*Derives from:* INT-0001, SRC-0006
*Refines:* CHK-0014

**binding**: enforced · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0003 — The manifest declares the watch hardware feature** — `guideline`, status `ratified`

> The app manifest declares the android.hardware.type.watch feature.

*Derives from:* INT-0001, SRC-0004

**binding**: enforced · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0022 — Apps support 64-bit devices** — `guideline`, status `ratified`

> A Wear OS app supports 64-bit devices. Google requires this from 15 September 2026.

*Derives from:* INT-0001, SRC-0001

**binding**: enforced · **origin**: ai

*Ratified by:* Sam Douglas
<!-- tl:end -->

## Guidelines that Google recommends

An app may depart from a recommendation. Record the reason in your graph.

<!-- tl:catalog item.type = 'guideline' AND item.attrs.binding = 'recommended' -->
**GDL-0002 — The manifest declares standalone or not** — `guideline`, status `ratified`

> The app manifest sets com.google.android.wearable.standalone to true for a standalone app, or false for a non-standalone app.

*Derives from:* INT-0001, SRC-0004
*Relates:* NG-0014

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0004 — A standalone app works without a phone** — `guideline`, status `ratified`

> A standalone app offers another route, such as a shortlink or QR code, for any step that would need a phone.

*Derives from:* INT-0001, SRC-0004

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0005 — A non-standalone app finds a missing companion app** — `guideline`, status `ratified`

> A non-standalone app detects when its companion app is missing and prompts the user to install it.

*Derives from:* INT-0001, SRC-0004

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0006 — The Data Layer carries only watch-phone exchange** — `guideline`, status `ratified`

> The app uses the Data Layer API only for exchange between watch and phone. It syncs and fetches other data through its own cloud endpoints.

*Derives from:* INT-0001, SRC-0005

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0007 — The app checks for the Data Layer before use** — `guideline`, status `ratified`

> Before it uses the Data Layer API, the app checks that Google Play services makes the API available.

*Derives from:* INT-0001, SRC-0005

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0008 — Tiles use a layout template** — `guideline`, status `ratified`

> Each tile builds on a tile layout template, and keeps the template's label, progress indicator and bottom chip in their template style and position.

*Derives from:* INT-0001, SRC-0003

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0009 — The app follows Material 3 Expressive for Wear OS** — `guideline`, status `ratified`

> The app follows Material 3 Expressive, the Wear OS design system.

*Derives from:* INT-0001, SRC-0002

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0010 — Kotlin code follows the Android Kotlin style guide** — `guideline`, status `ratified`

> The app's Kotlin code follows the Android Kotlin style guide for source files, formatting, naming and KDoc.

*Derives from:* INT-0001, SRC-0007

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0011 — The app has a UI layer and a data layer** — `guideline`, status `ratified`

> The app separates at least a UI layer and a data layer, and adds a domain layer only where it needs one.

*Derives from:* INT-0001, SRC-0008

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0012 — Each kind of data has one source of truth** — `guideline`, status `ratified`

> Each kind of data has a single source of truth that owns all changes to it and exposes it as immutable data.

*Derives from:* INT-0001, SRC-0008

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0013 — Data flows one way** — `guideline`, status `ratified`

> State flows down from the data layer to the UI, and events flow up from the UI to the data layer.

*Derives from:* INT-0001, SRC-0008

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0014 — No scroll bar unless the whole view scrolls** — `guideline`, status `ratified`

> A screen shows a scroll bar only if its entire view scrolls. A picker screen shows none, because only its columns scroll.

*Derives from:* INT-0001, SRC-0009, SRC-0010
*Refines:* CHK-0007

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0015 — Screens show a clock, except brief ones** — `guideline`, status `ratified`

> An app screen shows a clock with the current time at the top. A screen the user sees only briefly, such as a confirmation or a picker that sets one value, shows no clock.

*Rationale:* Google's reason is that the user sees such a screen only briefly, so a picker on a main screen keeps its clock.

*Derives from:* INT-0001, SRC-0009
*Relates:* NG-0013

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0016 — A screen scrolls in one direction** — `guideline`, status `ratified`

> An app screen uses a vertical layout and does not combine vertical and horizontal scrolling. A panning screen, such as a map, is exempt.

*Rationale:* CHK-0003 allows panning screens, so this rule does not forbid them.

*Derives from:* INT-0001, SRC-0009
*Relates:* CHK-0003

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0017 — Actions are inline, with an icon and a label** — `guideline`, status `ratified`

> The app shows every action inline, including the entry points to settings and preferences. An action has both an icon and a label when possible.

*Rationale:* Google's own picker example confirms with an icon alone, so a label is not absolute.

*Derives from:* INT-0001, SRC-0009

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0018 — Labels orient the user in long mixed content** — `guideline`, status `ratified`

> A long view with mixed content uses section breaks and labels to orient the user. A dialog with a single content type has no label.

*Derives from:* INT-0001, SRC-0009

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0019 — The primary action is near the top of a long page** — `guideline`, status `ratified`

> On a long page, an unambiguous primary action is near the top, not at the bottom.

*Derives from:* INT-0001, SRC-0009

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0020 — Non-scrolling screens fill the display** — `guideline`, status `ratified`

> On a non-scrolling screen, content fills the width and height inside the margins at every screen size. No component keeps a fixed width that leaves space unused.

*Derives from:* INT-0001, SRC-0009
*Refines:* CHK-0013

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas

**GDL-0021 — Outer margins are percentages** — `guideline`, status `ratified`

> The app sets outer margins as percentages of the screen size. The display then does not clip content at the top or bottom.

*Derives from:* INT-0001, SRC-0009
*Refines:* CHK-0013

**binding**: recommended · **origin**: ai

*Ratified by:* Sam Douglas
<!-- tl:end -->

## Checklist IDs that do not apply

<!-- tl:table item.type = 'non_goal' -->
| UID | Type | Status | Title |
|---|---|---|---|
| NG-0001 | non_goal | ratified | WO-V12 does not apply: watch faces |
| NG-0002 | non_goal | ratified | WO-P3 does not apply: watch faces |
| NG-0003 | non_goal | ratified | WO-P7 does not apply: watch faces |
| NG-0004 | non_goal | ratified | WO-P8 does not apply: watch faces |
| NG-0005 | non_goal | ratified | WO-P10 does not apply: watch faces |
| NG-0006 | non_goal | ratified | WO-G4 does not apply: watch faces |
| NG-0007 | non_goal | ratified | WO-G6 does not apply: watch faces |
| NG-0008 | non_goal | ratified | WO-G9 does not apply: watch faces |
| NG-0009 | non_goal | ratified | WO-G10 does not apply: watch faces |
| NG-0010 | non_goal | ratified | WO-G11 does not apply: watch faces |
| NG-0011 | non_goal | ratified | WO-G12 does not apply: watch faces |
| NG-0012 | non_goal | ratified | WO-V7 does not apply: retired |
| NG-0013 | non_goal | ratified | WO-V11 does not apply: retired |
| NG-0014 | non_goal | ratified | WO-P4 does not apply: retired |
| NG-0015 | non_goal | ratified | WO-P9 does not apply: retired |
<!-- tl:end -->

## Sources

Each source records the page, the page's own date and the day of the read.

<!-- tl:catalog item.type = 'source' -->
**SRC-0001 — Wear OS app quality guidelines** — `source`, status `ratified`

> Lists the requirements a Wear OS app must meet to publish on Google Play, each with a WO-V, WO-P or WO-G ID. Its latest version history entry is 15 June 2026.

**url**: https://developer.android.com/develop/adaptive-apps/quality-guidelines/wear-app-quality · **page_date**: 2026-08-06 · **read**: 2026-12-18 · **origin**: ai

*Ratified by:* Sam Douglas

**SRC-0002 — Wear OS UI design overview** — `source`, status `ratified`

> Names Material 3 Expressive as the design system for Wear OS, and links the guides for apps, tiles and layouts.

**url**: https://developer.android.com/design/ui/wear · **read**: 2026-12-18 · **origin**: ai

*Ratified by:* Sam Douglas

**SRC-0003 — Wear OS tile layouts guide** — `source`, status `ratified`

> Gives the tile templates and the layout guidance for each kind of tile, with slot counts for smaller and larger screens.

**url**: https://developer.android.com/design/ui/wear/guides/surfaces/tiles-layouts · **page_date**: 2025-05-20 · **read**: 2026-12-18 · **origin**: ai

*Ratified by:* Sam Douglas

**SRC-0004 — Standalone and non-standalone Wear OS apps** — `source`, status `ratified`

> Defines standalone and non-standalone watch apps by a manifest flag, which Play uses to decide visibility on watches with no paired phone.

**url**: https://developer.android.com/training/wearables/overlays/independent-vs-dependent · **page_date**: 2026-12-09 · **read**: 2026-12-18 · **origin**: ai

*Ratified by:* Sam Douglas

**SRC-0005 — Wear OS Data Layer API overview** — `source`, status `ratified`

> Gives the Data Layer clients for exchange between watch and phone, and says when to use an app's own cloud endpoints instead.

**url**: https://developer.android.com/training/wearables/data/overview · **page_date**: 2026-12-14 · **read**: 2026-12-18 · **origin**: ai

*Ratified by:* Sam Douglas

**SRC-0006 — Play target API level requirements** — `source`, status `ratified`

> Sets the API level that new Wear OS apps and updates must target to publish on Google Play, with the date each level takes effect.

**url**: https://support.google.com/googleplay/android-developer/answer/11926878 · **read**: 2026-12-18 · **origin**: ai

*Ratified by:* Sam Douglas

**SRC-0007 — Android Kotlin style guide** — `source`, status `ratified`

> Sets Android's Kotlin rules for source files, formatting, naming and KDoc.

**url**: https://developer.android.com/kotlin/style-guide · **page_date**: 2026-11-25 · **read**: 2026-12-18 · **origin**: ai

*Ratified by:* Sam Douglas

**SRC-0008 — Guide to app architecture** — `source`, status `ratified`

> Recommends the layers of an Android app and the principles that join them, and calls these recommendations not mandatory.

**url**: https://developer.android.com/topic/architecture · **page_date**: 2026-10-05 · **read**: 2026-12-18 · **origin**: ai

*Ratified by:* Sam Douglas

**SRC-0009 — Best practices for designing Wear OS apps** — `source`, status `ratified`

> Gives do and don't examples for app screens: layout, time, actions, labels, scroll bar, screen sizes and margins. WO-V8 links to its scroll bar section.

**url**: https://developer.android.com/design/ui/wear/guides/surfaces/apps/best-practices · **page_date**: 2025-05-20 · **read**: 2026-12-18 · **origin**: ai

*Ratified by:* Sam Douglas

**SRC-0010 — Wear OS non-scrolling app layouts** — `source`, status `ratified`

> Lists the screens that do not scroll as a whole, which include steppers, time pickers and date pickers. It says a picker has scrollable sections.

**url**: https://developer.android.com/design/ui/wear/guides/surfaces/apps/layouts/non-scrolling · **page_date**: 2025-08-25 · **read**: 2026-12-18 · **origin**: ai

*Ratified by:* Sam Douglas
<!-- tl:end -->
