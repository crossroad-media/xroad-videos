=== XRV Video Gallery ===
Contributors: crossroadmedia
Tags: video gallery, youtube, vimeo, video player, privacy
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 2.17.2
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Free video gallery for YouTube, Vimeo and your own files. Nothing loads from the video host until your visitor presses play.

== Description ==

XRV is a free WordPress video gallery plugin by Crossroad Media. It shows your videos as a gallery, a carousel or both. Each video starts as an image stored on your own site with a play button on top. With the default settings, nothing is requested from YouTube, Vimeo or any other video host until someone presses play.

That means there is nothing for your cookie banner to block, so visitors don't get a black player or a warning over the video.

= What you get =

* Galleries, a featured carousel, or a library with both
* YouTube, Vimeo, Wistia, Loom, TikTok and self-hosted MP4 or WebM in one gallery
* Search, filters and sorting that work without reloading the page
* A page for each video, with chapters and video schema that can include your transcript
* Import from a YouTube channel or playlist, with or without an API key
* A block and a shortcode, `[xroad-videos]`

= Consent choices =

* **Facade only:** the click on play loads the video.
* **Global:** visitors in the EU, UK, EEA and Switzerland are asked first.
* **Follow the cookie banner:** uses the visitor's answer in CookieYes.
* **Strict:** every visitor is asked first.

XRV reduces what is shared before a click. It doesn't make a website legally compliant by itself, and this isn't legal advice.

= Questions and ideas =

We're constantly improving XRV, and we'd like your help. If something is missing, confusing or broken, tell us in the support forum here or email xrv@crossroad.us. If you'd rather work on the code, it's on [GitHub](https://github.com/crossroad-media/xroad-videos).

= Optional extras, all off until you turn them on =

* Clickable chapters, read from the video's description
* Watch-progress events for Google Tag Manager
* A call-to-action button when a video ends
* A video sitemap

== External services ==

XRV connects to the services below only for the videos you add. There are two kinds of connection:

1. **Your website's server** contacts a video host when you add, import or sync a video, to get its title, image and details. It sends the video, channel or playlist address, and your API key if you saved one. No visitor data is sent.
2. **Your visitor's browser** contacts the host when the visitor presses play. The host then receives the visitor's IP address, browser details and the address of the video, and may set cookies. If you turn on "Warm-up on hover", the browser also opens a connection when the visitor points at a video.

* YouTube and the YouTube Data API (Google): [terms](https://www.youtube.com/t/terms), [privacy](https://policies.google.com/privacy)
* Vimeo: [terms](https://vimeo.com/terms), [privacy](https://vimeo.com/privacy)
* Wistia: [terms](https://wistia.com/terms), [privacy](https://wistia.com/privacy)
* Loom (Atlassian): [terms](https://www.atlassian.com/legal/atlassian-customer-agreement), [privacy](https://www.atlassian.com/legal/privacy-policy)
* Dailymotion, only if you add one of its links (the video won't play without a Dailymotion Player ID, which XRV doesn't send): [terms](https://legal.dailymotion.com/en/terms-of-use/), [privacy](https://legal.dailymotion.com/en/privacy-policy/)
* TikTok: [terms](https://www.tiktok.com/legal/page/global/terms-of-service/en), [privacy](https://www.tiktok.com/legal/page/us/privacy-policy/en)

Self-hosted videos contact no outside service, unless the file itself is stored somewhere else.

== Installation ==

1. In WordPress, go to Plugins > Add New, search for XRV Video Gallery, then install and activate it.
2. Go to XRV Video > Add New Video and paste a video address, or use XRV Video > Import for a list, channel or playlist.
3. Add the XRV block to a page, or use the shortcode `[xroad-videos]`.
4. Go to XRV Video > Settings to choose how consent works.

== Frequently Asked Questions ==

= How can I check that nothing loads before a click? =

Open the page in Chrome, open Developer Tools, choose the Network tab and reload. Before you press play you should see no requests to youtube.com, ytimg.com, vimeo.com or google.com from the gallery. Your theme or other plugins may still contact Google for other reasons.

= Do I need a YouTube API key? =

No. Without one, you can paste video addresses or bring in the latest 15 videos from a channel or playlist. A free key adds the full channel, video lengths and automatic details.

= Does it work with my cookie banner? =

Yes. The default setting works with any banner, because there is nothing to block. The setting that reads the visitor's answer currently supports CookieYes.

= How do I ask a question or suggest a feature? =

Use the support forum on this page, or email xrv@crossroad.us. We read what people send, and it helps us decide what to build next.

= Does XRV send any data to Crossroad Media? =

No.

= Does it cost anything? =

No. Every feature is included. Crossroad Media offers setup and video SEO work separately.

== Screenshots ==

1. A gallery with search, filters and sorting.
2. A video's own page, with chapters under the player.
3. The consent settings, with each choice explained.
4. The XRV block and its settings in the editor.

== Changelog ==

= 2.17.2 =
* First release on WordPress.org.
