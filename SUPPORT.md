# Getting support

Thanks for using **XRV Video Gallery**. We're constantly improving it, and a lot of that starts with what people tell us. So ask, suggest and complain. Here is the fastest way to get help, depending on what you need.

## Documentation first

Most questions are answered in the [README](README.md): the full shortcode and block attribute tables, the [Privacy and consent](README.md#privacy-and-consent) section. Version history is in the [Changelog](CHANGELOG.md). The [IMPORT.md](IMPORT.md) guide covers the bulk importer and JSON format.

## Where to go

| You want to... | Go here |
|---|---|
| Ask a question, share an idea or tell us how XRV is working for you | Email [xrv@crossroad.us](mailto:xrv@crossroad.us) |
| Report a reproducible bug | [Open an issue](https://github.com/crossroad-media/xroad-videos/issues/new/choose) |
| Request a feature | [Open an issue](https://github.com/crossroad-media/xroad-videos/issues/new/choose) |
| Report a security vulnerability | [SECURITY.md](SECURITY.md) (never a public issue) |
| Private or commercial inquiry | [Crossroad Media contact form](https://crossroad.us/contact/?utm_source=github&utm_medium=repo&utm_campaign=xroad-videos) |

## Filing a good bug report

The bug report form asks for your WordPress version, PHP version, plugin version, the provider involved, your consent mode, and your consent manager. The single most useful thing you can include is whether any third-party request or connection happened **before** you clicked play (check DevTools, Network tab, on a hard reload; then hover and Tab onto a poster and look for `link[rel=preconnect]` or `link[rel=dns-prefetch]` to a video host in the DOM, since a connection hint never appears in the Network tab), since that is the guarantee the plugin is built to keep.

This is software maintained by [Crossroad Media](https://crossroad.us). Best-effort support is provided through the channels above; there is no paid support tier or SLA at this time.
