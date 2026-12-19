# Ysprez | NationStates Companion for Issues, Economy and Cards

**Your NationStates Vice President** · Version 3.17

Answer NationStates issues, explore your economy and rankings, and track live bids on your trading cards with Ysprez, an unofficial companion by Aeraven.

Ysprez runs in a browser, on Windows and on Android. Explore interactive charts for demographics and government spending, compare currencies, and save cards to a wishlist. The Windows and Android apps also open the official NationStates trading desk inside the app.

Made with love by Aeraven. Tap the heart at the bottom of the navigation menu for credits and the offline Stately license. Ysprez is an unofficial companion to NationStates by Max Barry. Economic reports and formulas come from NSEconomy by Tbone Steak.

The shared banner displays the saved base or latest game population. To project changes locally, open Settings → Population, enable the simulation and enter annual births and deaths per 1,000 people. The result adds projected births and subtracts projected deaths using elapsed time and a fixed base over a 365.25-day year. Changing the base or saving rates restarts the clock. With simulation enabled, Nutshell applies the game's cause percentages to projected annual deaths. The game’s Death Rate census score is an index and is never used as a demographic rate.

Trends snaps vertically between full-screen cards. Only the flag is requested for reel artwork. The classic symbol stays visible when a flag is unavailable. The menu in the upper left returns to the rest of Ysprez.

Double-click **Start Ysprez Desktop.cmd** to run the Windows app with the in-app NationStates card desk. It uses the x64 Edge WebView2 runtime and keeps a separate profile from your browser. To rebuild the Windows host, run desktop/build.ps1 with the extracted Microsoft.Web.WebView2 package in ../.atlas-tools.

On Windows, double-click Start Ysprez.cmd and keep its window open. It serves Ysprez at http://127.0.0.1:41837/ and imports public NSEconomy reports. Ysprez.html also opens by itself. In file mode, use Import a Report Manually in Nutshell. The example report is included. The Android APK uses the same signing key as 1.1. It requires Android 8 or newer and an updated WebView.

## Browsing Ysprez

Swipe or drag horizontally, click the navigation arrows or dots, or use the keyboard arrow keys in a carousel. Issues follows Overview. Its policy banner supports swiping and optional rotation every 6.5 seconds. Overview groups the nation profile, key facts and economic figures. Settings → Nation profile lets you save a display name and motto per nation. These changes are local to Ysprez and leave game credentials and report lookups unchanged. Tap the circular flag on any page to select a local image and save a centred square crop for the current nation. The original file stays on your device. Nutshell combines all nine charts. The pin button brings cards to the front and remembers their order per nation. The grey card shows tax evasion and barter against the combined grey and black total. The black card shows the mix of ten crime categories. These groupings are interpretive, as NSEconomy does not report separate totals. Monetary measures without a common total are shown as figures alongside the pies. Ranking colours use world and regional percentiles independently, with violet for top placements and red for lower placements. Select a coloured square or pie slice to inspect a category. Hide amounts applies throughout Nutshell. Mortality counts default to rates per 10,000 deaths. With simulation enabled, estimated annual deaths use your selected rate. Employment counts apply the report’s unemployment rate to its estimated workforce. Spending amounts use departmental shares of estimated expenditure. Policy images use each NationStates policy’s PIC banner without local scenery.

Issues uses the same temporary session as Cards. The sample debate is fictional. Selecting a live issue shows its options one at a time. Swiping has no effect on the game. Review the selected response and nation, then confirm in Ysprez to submit or dismiss the issue via the official API. Issue text is not saved to disk by Ysprez.

## Your data

Select Galaxy in Settings for a dark starfield theme. Settings includes sign-in, population, theme and a display-only currency symbol for all nations and cards. Enter the nation name as your username. Successful sign-in switches to that nation. Each nation keeps its own population. GDP and aggregate market values scale proportionally. Official census rankings stay unchanged. Preferences, the current nation, report values and price observations are stored locally, separately per browser origin or Android app. Refresh after changes in the game. Official public data comes from the [NationStates API](https://www.nationstates.net/pages/api.html).

NSEconomy only served its public report over HTTP in testing. The Windows launcher and Android app send only a nation identifier to the fixed report endpoint. Treat those figures as unverified. Imported HTML is parsed as text and never rendered. If a report fails, use manual import. The government department percentages come from NationStates. The total budget figures use NSEconomy data when available, with formula estimates otherwise. Report totals and department percentages can be from different dates. Any unallocated amount is noted under Black market details.

Exchange values use the [NSEconomy published equations](http://www.broomdces.com/nseconomy/calculations.php) with balanced trade, an interpolated tax adjustment and one simulated NS dollar per USD. Nation values are simulations. Their graph tracks changes to the home nation on refresh using the current target quote. Historical target rates are not reconstructed.

World Currency converts the home currency to the first selection. Enable Compare Two World Currencies to convert the first selection to the second. Use the arrows to swap them. Current reference rates come from [ExchangeRate-API](https://www.exchangerate-api.com/) with [Frankfurter](https://frankfurter.dev/) as a fallback. The app calculates cross rates locally using a cached USD table. Frankfurter supplies 30 days of history for supported world pairs, cached for six hours. The two sources may differ in timing and methodology.

## Trends and Cards

Trends shows global auctions first, then recent paid sales ranked by frequency and recency. Scroll one card at a time. The visible card checks bids when it comes into view and once a minute while open. Refresh updates the global list. Hearts save to a local wishlist for the current nation.

The Owned badge uses the signed-in nation's deck, or the selected nation when signed out. Live Bids displays editions with bids from other nations. The Trends menu counts each card ID and season once, regardless of copies or bid count. The number stays hidden at zero. The public API requires a separate market check for each edition, so the count grows as results arrive. Checking pauses while the app is hidden. Refresh to reload the deck and check again before selling.

In the Windows desktop app and Android app, Open Packs and Bid or Sell open an official NationStates page inside Ysprez. Sign in separately there and verify the nation before confirming. Disconnecting from the Ysprez API does not sign you out of this page. The standalone browser edition explains the limitation when you select those actions.

Choose Card Artwork in Cards to load the flag and banner supplied for each visible card. Ysprez renders these in its own frame. Older cards can lack one or both assets. Classic Symbols is the default. Deck listings show ID, season, rarity and market value. Names become available on inspection. Duplicate copies are grouped. The sale graph uses priced trades among the most recent 100 transfers. The separate market-value history records observed price changes on inspection. Some historical flags are missing.

Public browsing requires no account. Connect only to your own nation to check packs, gift or junk a card. The password goes directly to the NationStates HTTPS API. The PIN stays in memory until disconnect, switching accounts, or closing the app. Check the selected card, nation and any applicable game fees before confirming. Opening packs and posting bids or asks use the official game page and its own signed-in nation. Refresh the deck on return. Private commands and issue retrieval were tested with simulated responses only.

Ranking labels and units adapted from Stately by Lloyd Torres, arrays.xml, with an updated accessibility entry. See Stately-LICENSE.txt. Colour themes based on Stately's green, Bleu, Rouge and Violet palettes.

## Development

Run `node build.mjs` from this directory to rebuild the standalone file. The example data is in snapshot.json. With Playwright and Edge available, run `node about-test.cjs` for an offline browser smoke test. The source archive includes the standalone HTML. Build the native Windows host before using the desktop launcher.

Run package.ps1 in PowerShell to rebuild the APK. The build expects a portable JDK 17, Android platform 34 and Android build tools 34 under ../.atlas-tools in jdk17*, android-34 and android-14 respectively. Keep local.p12 private for personal update signing. The debug key is unsuitable for public distribution. Use a dedicated release key and update the target SDK before store publication.

## Artwork storage

The Windows launcher and Android app save successfully retrieved public card images in IndexedDB. The standalone HTML uses normal browser caching for image files. All versions save public card metadata and can show the last saved deck when a network request fails. Refresh online before trading. Caches are specific to each app or browser profile and may be cleared by storage pressure, private browsing or clearing site data. Private credentials are never included in the artwork cache.
