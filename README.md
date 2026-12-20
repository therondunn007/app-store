# Shiloh Valley Farm's App Store

Native Kotlin Android app store (`com.therondunn007.appstore`, v4.2 / versionCode 33).
Lists all 14 apps: 10 web games (Install/Open opens the live link, browser offers
Install/Add to Home screen) and 4 APK apps (Drone & Cub Simulator, Motion Watch,
SDR Radio, Trip Tracker — download from GitHub latest release, system installer,
installed/update detection).
Permissions: INTERNET + REQUEST_INSTALL_PACKAGES, plus POST_NOTIFICATIONS + RECEIVE_BOOT_COMPLETED + ACCESS_NETWORK_STATE + WAKE_LOCK + c2dm RECEIVE for admin buyer-message alerts (native FCM). Android always requires
the user's Install tap; first APK install asks once to allow installs from this store.

v4.2: promo security rotation (Dec 20). The old plaintext master promo
was found in this README (which publishes to GitHub), so master + all
5 spares were rotated to high-entropy codes (SVF-XXXX-XXXX-XXXX-XXXX,
80-bit). Only SHA-256 hashes ship: catalog promoCodeHashes (catalog
v34) + built-in list in MainActivity.kt, replaced together. Plaintext
master is held by Theron/Muse only, never in repo/catalog/APK/README;
spare plaintext was generated, hashed, and discarded (hashes only
retained, so spares are unusable until/unless re-issued). Publishing
catalog v34 kills old codes on every store that fetches it; v4.2 APK
kills them in the built-in/offline list too. Publish catalog FIRST,
then v4.2 release asset app-store.apk, update.json last
(update-v4.2.json), verify raw 33. No rules/endpoint change.
v4.0: Instant alerts R-class fix (Dec 20).
Theron's v3.9 diagnostics screenshot named it exactly:
NoClassDefFoundError com/google/android/gms/common/R$string
on FCM token fetch. Root cause: build.sh passed the
aapt2-generated R.java files to kotlinc, which reads Java
sources for symbol resolution only and emits NO .class for
them - so no library (or app) R class ever reached the dex,
and any library code touching its R died. Fix: build.sh
javac-compiles every generated R.java into classes before
jarring/dexing, and --extra-packages now also includes
androidx.coordinatorlayout (found by auditing every library
jar's constant pools for /R refs: coordinatorlayout, core,
gms.base, gms.common; firebase/firebase.messaging R kept).
v4.1: admin download counter (Dec 20). GitHub all-version
download_count baseline + privacy-safe in-store events
(appStoreStats rules FIRST). Catalog v33. Publish rules,
catalog + README, release v4.1 asset app-store.apk,
update.json last (update-v4.1.json), verify raw 32.
v4.0: catalog v32, release v4.0, update-v4.0.json, verify
raw 31. No rules/endpoint change. Phone proof: status line
Instant alerts ON, close store, test message = instant buzz
straight to inbox, no second buzz.

v3.9: Instant alerts diagnostics + inbox refresh (Dec 20).
Theron: test buzz arrived ~1 min late (poll fallback, not
instant FCM); deleting a message left Buyer inbox badge
showing 1 until app reopened. Root causes: v3.5-v3.8
swallowed every registration/endpoint/permission failure;
cached-token early return + stale instantPaired pref meant
an endpoint-pruned token looked paired forever; dedupe
marked seen before buzz shown; delete never decremented
badge and empty-inbox OK never rebuilt main screen.
Fix: diag prefs per stage (register/serverCheck/push/poll/
endpoint) shown in Instant alerts dialog; main-screen
admin status line ON/BLOCKED/not registered; registration
retries 3x, always re-PUTs token, exact failure stage;
onResume polls, verifies server token (checkInstantPaired)
and re-registers if missing, requests POST_NOTIFICATIONS,
rebuilds main; dedupe only after buzz shown; per-message
notification ids; buyer send captures endpoint JSON and
retries once on sent:0. Delete verifies 200, decrements
unread, toasts, showMain+showInbox; mark-read/confirm
exits and empty-inbox OK rebuild main. Catalog v29.
Publish catalog + README, release v3.9 asset app-store.apk,
update.json last (update-v3.9.json), verify raw 30.
No rules/endpoint change. Phone proof: status line ✅ ON,
close store, test message = instant buzz; delete/mark/
confirm = badge updates without reopening.

v3.9: Buyer alert fix + visible status (Dec 20). Theron sent
a test buyer message and got no push/alert. Diagnosis: every
stage failed silently - registerFcm swallowed all errors with
no retry and early-returned on a cached token (so a token the
endpoint pruned server-side left the app believing "paired"
forever), the buyer-send endpoint result was ignored, dedupe
marked messages seen BEFORE the notification was shown (a
blocked/suppressed buzz poisoned inboxNotified so the poll
fallback never buzzed either), all buzzes shared notification
id 7001 (a second buzz could just update the first in the
shade with no new alert), and onResume never polled or
re-registered. Fix: registration retries 3x, always re-PUTs
the token, records the exact failing stage; endpoint result
captured with one retry on sent:0; seen marked only after the
buzz is shown; per-message notification ids; permission /
channel check before showing, permission re-asked on resume;
poll + heal-registration on every resume. Visible diagnostics:
admin main screen shows "Instant buyer alerts ON/BLOCKED/not
registered" status line, Instant alerts dialog shows admin /
notifications / token / server-registered checks plus last
registration, server check, push, inbox check and endpoint
result with times. Endpoint returns tokenPresent. Catalog v29.
Publish endpoint (nfl-pool) + catalog + README, release v3.9
asset app-store.apk, update.json last (update-v3.9.json),
verify raw versionCode 30. No rules change. Theron's phone is
the proof: status line ON, close store, test message = one
instant buzz; if not, the dialog names the failing stage.

v3.8: Update loop fixed (Dec 20). Theron: v3.7 opens but
banner/dialog kept saying v3.7 downloaded/install after
updating. Root cause: manifest versionCode was 28 but
StoreLogic.SELF_VERSION_CODE was still 27, so update.json
28 always looked newer. Fix: compare update.json against
the installed package versionCode from Android (constant
29 is fallback only); clear downloadedCode + cached
app-store.apk when downloaded <= installed on open,
resume, banner and prompt; guard banner/dialog/download
against <= installed; filter any catalog self-entry
(pkg com.therondunn007.appstore) from the list. Catalog
v28. Publish catalog + README, release v3.8 asset
app-store.apk, update.json last (update-v3.8.json),
verify raw versionCode 29. No rules/endpoint change.

v3.7: Opens again — crash fix (Dec 20, urgent). Theron: v3.6
"it's not opening again" (first FCM build he opened; v3.5
added native push, v3.6 only changed the admin-uid read).
Diagnosis: FirebaseInitProvider ran the hand-merged Firebase
init at process start, before any UI, and every startup /
registerFcm / poll guard caught Exception only — an FCM
init/linkage Error (NoClassDefFoundError / NoSuchMethodError
class; e.g. play-services-basement references
androidx.core.os.BuildCompat.isAtLeastU, absent from the
pinned androidx.core 1.2.0) escapes those guards and an
uncaught Error on a background thread kills the process.
Dex audit: all referenced types and fields present, method
linkage clean except that BuildCompat skew; resources
(google_app_id/api_key/sender/project) present; registrars
all present. Fix, defensive first: (1) FirebaseInitProvider
no longer declared — zero Firebase code at process start;
ComponentDiscoveryService stays declared only for its
registrar meta-data. (2) Firebase initialized manually,
guarded by Throwable, in Inbox.registerFcm (admin only,
delayed 4s after open, background thread) and
BuyerPushService.onCreate (cold-start push). (3) Every
startup stage, inbox poll job, notifyPush, unregisterFcm
and push callbacks catch Throwable. (4) Missed
androidx.core appComponentFactory manifest entry added.
Store opens even if native push is broken; deduped poll/job
buzz remains the fallback. No rules change. Publish:
catalog.json + README, release v3.7 asset app-store.apk,
update.json last (update-v3.7.json), verify raw. Theron's
phone is the proof: install over v3.6 (no delete), store
opens, Instant alerts check, closed-store test message =
one instant buzz straight to inbox (or poll buzz if FCM
init is the broken piece — report which).
v3.6: Admin code locked down (security fix, Dec 20). The stored
appStoreAdmin/current object contains claimCode (the plaintext admin
code) and legacy notifyUid, but its rules node had ".read":
"auth != null" - any anonymous-auth buyer phone could GET
/appStoreAdmin/current, read the admin code, claim admin, read buyer
messages, and confirm fake payments. Fix: current has NO parent
.read; only uid/name are readable (auth != null), claimCode is
explicitly unreadable, notifyUid has no .read, named-child validates
+ $other:false added (claim PUT {uid,name,claimCode}, notifyUid
child write, and turn-off-admin all still valid). The app's two
GET /appStoreAdmin/current reads (Inbox.pollInner admin-moved check,
showAdminGate first-claim vs transfer) now GET
/appStoreAdmin/current/uid and parse the bare JSON string;
fail-safe preserved (poll still fetches messages if the GET fails;
gate never attempts a first-claim secret overwrite when state is
unknown). Claim PUT payload unchanged. PUBLISH ORDER: (1) rules
first - closes the hole instantly; installed v3.5 keeps inbox/push
(its poll GET current 401s and falls through to fetchMessages;
FCM token/push untouched), only claim/move-admin fails until the
update; (2) catalog.json + README; (3) release v3.6 asset
app-store.apk; (4) update.json last (update-v3.6.json contents),
verify raw. The stored claimCode stays in the database but is
unreadable after the rules publish; no scrub needed (the write rule
still compares it), but rotating the admin code after publishing is
worth considering since it was readable before.
v3.5: Native instant buyer buzz (Theron, Dec 20). The store is
registered in the games' Firebase project as an Android app
(appId 1:402065821930:android:7e608a4f41f5ce47824793, sender
402065821930). No Gradle/google-services plugin in this manual
build: google-services.json values live in
res/values/google_services.xml (app/google-services.json kept
alongside; existing web apiKey reused — it already works from
the app for Auth/DB; if the console-downloaded file ever shows
a different current_key, swap it in google_services.xml), the
firebase-messaging 24.1.0 AAR + full transitive set are pinned
in fcm-libs/ and merged by build.sh (resources, library R.java,
dex, coroutines META-INF/services), and the AAR manifest
entries are hand-merged in AndroidManifest.xml.
firebase_messaging_auto_init_enabled=false, so buyer phones
never generate a token; only the claimed admin phone enables
auto-init and registers its token at appStoreAdmin/fcmToken
(admin-only read/write — deliberately NOT under current, which
any anonymous buyer can read). RULES FIRST: merge the
appStoreAdmin/fcmToken node from database.rules.add.json
(serialized, verify every game's nodes after) before/with
publishing, or registration 401s and retries on next open.
Buyer send calls api/appstore-notify (nfl-pool, has
FIREBASE_SERVICE_ACCOUNT): it verifies the message, claims it
via notifiedAt transaction (replays send once), and sends ONE
high-priority data-only FCM push to the admin token; tap opens
the Buyer inbox directly. No pairing page (link-buyer-alerts
kept on the server for old versions; the app no longer opens
it), no duplicate: BuyerPushService and the poll/job dedupe
through the same inboxNotified set, poll stays as fallback if
push/token fails. Dead tokens are pruned server-side; admin
re-registers on open/claim/onNewToken; turn-off-admin removes
the server token only if it is still this phone's. Instant
alerts button shows ✅ when this phone's token is registered.
APK grows to ~2.6MB with the Firebase/Play-services libraries.
Pinned fcm-libs: firebase-messaging 24.1.0, firebase-common
(+ktx) 21.0.0, firebase-components 18.0.0, firebase-datatransport
18.2.0, firebase-encoders 17.0.0 / -json 18.0.0 / -proto 16.0.0,
firebase-iid-interop 17.1.0, firebase-installations 17.2.0,
firebase-installations-interop 17.1.0, firebase-measurement-connector
19.0.0, firebase-annotations 16.2.0, play-services-base 18.0.1,
play-services-basement 18.1.0, play-services-cloud-messaging
17.2.0, play-services-stats 17.0.2, play-services-tasks 18.0.1,
transport-api 3.1.0, transport-backend-cct/runtime 3.1.8,
androidx.core 1.2.0 + its 1.0.0-era transitive set,
kotlinx-coroutines 1.6.4 (android/core-jvm/play-services).
v3.4: One buyer buzz only (Theron, Dec 20). The instant
endpoint push duplicated the store poll notification, so the
buyer form no longer calls /api/appstore-notify and that
endpoint is disabled (pairing page/notifyUid kept). The admin
phone's own poll is the sole buzz: every minute while open,
~15-minute persisted background job closed, tap opens the
inbox directly. Inbox title/badge now count unread ("new")
only, not total messages — a read message no longer leaves
"(1)" behind; mark-read/confirm clear the local badge at
once and the inbox re-counts from the server.
v3.3: Mark read persists. HttpURLConnection rejects PATCH, so
status updates silently failed and messages reappeared as new;
PATCH now rides POST + X-HTTP-Method-Override (Firebase honours
it), and Mark read verifies the status stuck, toasting on failure.
v3.2: Buyer push tap goes straight to the inbox —
`shilohstore://inbox` deep link; the buyer-alerts page (?inbox=1)
auto-opens it, with an Open Buyer inbox button fallback.
v3.1: One-time code per buyer. Admin taps "Confirm payment — send one-time
code" in the Buyer inbox: a random SVF-XXXX-XXXX-XXXX code is generated for
that purchase, stored in Firebase only as a SHA-256 hash (appStoreCodes/<hash>),
bound to that one app and the buyer phone that sent the message, and burned on
first use (a mismatch never burns it). Delivery is automatic: the buyer phone
keeps a stable anonymous identity + an RSA keypair in the Android KeyStore, the
message carries the public key, and the code is delivered encrypted
(appStoreDeliveries/<messageId>, readable only by that buyer/admin) so it pops
up in the buyer's store — tap Unlock. Admin also sees the plaintext once with
Copy code / Copy message for contact as a fallback (e.g. pre-v3.1 messages with
no public key). Sending a new code kills the old unused one. Master promo codes
(master + spares, promoCodeHashes; plaintext NEVER in this README/repo — rotated v4.2 after a plaintext leak here) still work on every app, reusable — Shiloh
Valley Farm only, never hand to buyers. RULES FIRST: merge appStoreCodes +
appStoreDeliveries + appStoreMessages changes (buyerPubKey named child, status
'confirmed') from database.rules.add.json before/with publishing v3.1, or
confirm/redeem will 401. Buyer must redeem on the same phone that messaged;
reinstall/new phone = admin sends a new code.
v3.0: Turn off admin here now asks "Are you sure?" — Yes turns admin off on this phone, No keeps it on.
v2.9: buyer message send fixed — rules named-child validates ($other:false wildcard denied every field, 401); app retries with fresh anon sign-in, shows error code. Republish appStoreMessages rules node FIRST; existing installs then send fine.
v2.8: buyer message form — labels wrap above short hints (Cash App name / Email or phone / Optional note), nothing cut off on folded screen.
v2.7: instant-alerts pairing remembered — checks notifyUid, shows ✅ ON, new code only on explicit re-pair (no more pairing loop).
v2.6:
- **Admin hidden from non-admins:** no Admin or Buyer inbox button is shown
  unless this phone is the claimed admin. Secret entry: long-press the
  store header to open the admin gate / buyer inbox.

v2.5:
- User-visible name is Shiloh Valley Farm everywhere (Message Shiloh Valley Farm, admin gate, promo prompts); no personal name in buyer-facing text.

v2.0:
- **Unfolded header fixed, folded untouched:** Theron Dec 20, 2026 -
  closed/folded screen looks great, keep it as is; v1.9 header still
  clipped unfolded, worse. Folded keeps the exact v1.9 paint-measured
  fit. Unfolded (>=600dp) ONLY is now fixed 34sp, one line,
  wrap_content natural height, no dynamic fit / minimum height, so
  full letters show. Share header same rule. Fold/unfold re-applies.
v1.9:
- **Header letters no longer clipped:** v1.8 filled the width but cut off
  the tops and bottoms of the header letters unfolded (Theron's Dec 20,
  2026 screenshot). Font padding back on, line spacing with headroom,
  vertical padding proportional to the fitted size, minimum height that
  always fits the full line, explicit re-layout after every re-fit.
  Still fills the top width on one line, folded and unfolded; share too.
v1.8:
- **Header fills the top, for real:** v1.7's native auto-size filled the
  mock preview but left the header small on Theron's actual phone, folded
  AND unfolded (his Dec 20, 2026 screenshots). Header/share text is now
  sized by exact paint measurement against the view's laid-out width and
  re-fits on every width change (fold/unfold/rotation).
v1.7:
- **Header fills the top:** header text auto-sizes to span the full
  width on one line, folded (~20sp) and unfolded (~42sp), 6dp side
  padding, no 24sp cap (Theron Dec 20, 2026). Share header too.
v1.6:
- **One-line header:** "Shiloh Valley Farm's App Store" auto-sizes to fit
  on one line at the top, folded and unfolded (full 24sp unfolded,
  shrinks only as needed on the cover screen; Theron Dec 20, 2026).
  Share-screen header does the same.
v1.5:
- **Renamed:** Theron's App Store → Shiloh Valley Farm's App Store
  (launcher label, header, share screen/text, QR card; Theron Dec 20, 2026).
  Same package/signing key — updates in place; home-screen label follows.
v1.4:
- **Categories:** apps grouped under Card games / Games / Simulator / Tools
  headings like originally, descriptor on every card (Theron Dec 19, 2026:
  descriptors must show). Theron confirmed v1.4 on his phone Dec 19 night
  ("It works awesome") — it surfaced an SDR update he didn't know about.
v1.3:
- **Real icons:** every app shows its actual icon next to its name (embedded
  192px drawables from each app's own icon, folded + unfolded, detail dialog
  too). Catalog entries may carry `iconUrl` (https) — fetched async + cached,
  emoji tile only as fallback — so new apps bring their icon with them.
v1.2:
- **Store auto-update:** checks update.json on open, on return if stale (>5 min),
  and every 15 minutes while open. A newer store version downloads by itself;
  the gold banner shows progress then "downloaded — tap to install", and a
  dialog prompts Install now / Later (Later keeps the banner). A download from
  an earlier session is reused. Android still requires the Install tap.
- **Remote catalog:** `catalog.json` in this repo is fetched on open and every
  periodic check, merged over the built-in list (same name replaces, new name
  appears with no store update, `"hidden":true` removes), cached for offline.
  Adding an app = one catalog.json entry. Https links / plain .apk names only.
- **Most current at all times:** web apps always open the live link; APK apps
  always download `releases/latest`. Catalog carries latest known
  versionName/versionCode; each app's update.json overrides when newer.
  Update badge/button compares installed vs that newest known version.
- **Responsive:** folded 1 column, unfolded (>=600dp) 2-column grid, re-grids
  on fold/unfold; button below the text; names wrap at spaces, never mid-word.
v1.1: Share / QR button — full-screen QR (latest-release APK URL) + share/copy link.

Build: `./build.sh` (manual aapt2+kotlinc+d8+apksigner, same as Trip Tracker).
Keystore: `app-store.keystore` (alias appstore) — keep forever, never regenerate,
never publish. Cert SHA-256 starts 033b8e9e.

Publish (parent, browser): 1) upload `catalog.json` + README to repo root
(therondunn007/app-store); 2) release vX.Y with asset exactly `app-store.apk`
(staged your_files/app-store/vX.Y/); 3) THEN replace update.json with
update-vX.Y.json contents, verify raw versionCode. Release first,
update.json last. Never upload keystore or build/.
Standing rules (Theron, Dec 19, 2026): every new app gets a catalog.json
entry (category, descriptor, iconUrl) so it adds itself automatically, and
the store always carries the most current version of every app.
Play Store (#3) later: $25 dev account, AAB, listing, data-safety;
REQUEST_INSTALL_PACKAGES restricted on Play — Play edition links out instead.

## v2.1 — Buy flow (Cash App + promo codes)
- Per-app price lives in catalog.json: `"priceUsd": 4.99` charges for that
  app; absent or 0 = free. Prices (Dec 20, 2026): card games, Battleship 3D and Drone & Cub
  Simulator $4.99; Motion Watch, SDR Radio, Trip Tracker $2.99;
  Horserace's Boards free. Change any price in the catalog and it
  takes effect with no store update.
- Locked app: **Buy $X** → dialog with **Pay $X on Cash App**
  (opens cash.app/$ShilohValleyFarm/X.XX, amount pre-filled),
  a self-unlock button (removed in v2.2 — see below), and
  **Enter promo code** to download free.
- Promo codes are checked by SHA-256 hash (`promoCodeHashes` in
  catalog.json); plaintext codes never ship. Unlock is remembered
  per app on the phone. A code unlocks the app it's entered on and
  can be reused; rotate by replacing the hashes in the catalog.

## v2.2 — Manual payment confirmation

- The honor-system self-unlock is gone. Buy flow: pay on Cash App to
  $ShilohValleyFarm, message Theron proof of payment / the name on the
  payment plus the app bought, he confirms manually and sends a promo
  code, enter it in the store to unlock that app.
- "Copy message to Theron" button copies a ready-to-paste message.
- Promo codes and pricing unchanged from v2.1.

## v2.3 — Built-in buyer contact + admin inbox notifications

- Buyers need no contact info: Buy -> **Message Theron** form
  (app + price pre-filled; Cash App name, how to reach them,
  optional note) writes to Firebase `appStoreMessages`
  (anonymous auth, create-only; buyers cannot read messages).
- Theron taps **Admin**, invents a 6+ char admin code, claims the
  inbox on his phone (`appStoreAdmin/current` + secret; same code
  on a new phone moves admin there, old phone drops out). Only the
  claimed device can read/mark/delete messages (rules in
  `database.rules.add.json` — merge additively, serialized, verify
  every game's nodes after; Theron should claim immediately after
  the rules publish, before announcing, since first claim sets it).
- Instant closed-app push: buyer send also calls the Vercel endpoint
  `api/appstore-notify.js` (in nfl-pool-deploy, which already has
  FIREBASE_SERVICE_ACCOUNT) — it verifies the message in Firebase,
  sends ONE urgent FCM push to the paired admin phone only
  (`appStoreAdmin/current/notifyUid` -> pushTokens), stamps
  notifiedAt against replays. Pairing: inbox -> Instant alerts
  shows a 10-minute code; Theron enters it at
  https://nfl-pool-wine.vercel.app/link-buyer-alerts.html on the
  same phone/browser that gets Boards push. Native in-app FCM
  would need the Android app registered in Firebase console
  (google-services.json) — not done; this rides the proven Boards
  FCM registration instead. Polling fallback stays: on open/resume,
  every minute while open, persisted ~15-min background check,
  high-priority notification into the in-store inbox
  (copy contact / mark read / delete).

## v2.4 — Crash-on-open fix

- v2.3 closed immediately on Theron's phone (Dec 20, 2026). Every
  startup stage is now isolated (catalog cache, main screen with
  fallback screen, update check, inbox poll/job scheduling) and
  all admin inbox entry points (isAdmin, schedule/cancel, poll,
  notify, job finish, permission request) are exception-guarded,
  so an inbox/notification fault can never close the store.
  Inbox poll first run delayed to 10s. Features unchanged.
