# static

Static files for [turbine](https://github.com/turbineserver/turbine): a handler serving the files
under a directory. Each file is sent with its content type, an `ETag` and a `Last-Modified`, streamed
from the disk so a large file never sits in memory whole; conditional requests are answered `304` or
`412`, a byte range `206`, and every path that would lead out of the directory is refused.

```hocon
dependencies {
  static { git = "github.com/turbineserver/static", version = "0.0.6" }
}
```

## Using it

`files(root)` is a turbine `Handler` serving the directory `root`, routed by a pattern whose last
segment is a `*name` wildcard: the rest of the path that segment matches names the file.

```avin
import avin.net.http
import avin.net.http.Response
import dev.turbineserver.static.{files, FileServer}
import dev.turbineserver.turbine.{get, router}

val app = router
  get("/health", _ -> Response.text(200, "ok"))
  get("/assets/*file", files(FileServer("public", cacheControl = Some("public, max-age=3600"))))
  get("/*page", files("site"))

main()
  val table = app.compile().ok.get
  val server = http.serve("127.0.0.1", 8080, table.handle).ok.get
  server.join()
```

Here `/assets/app.css` is `public/app.css`, sent with `Cache-Control: public, max-age=3600`;
`/assets` is redirected to `/assets/`, which is answered with `public/index.html`. Every other path
is a file under `site`: `/` is `site/index.html` and `/about/` `site/about/index.html`. `/health` is
answered by its own route, since a literal pattern is more specific than a wildcard wherever it is
declared, and so would `get("/assets/manifest.json", …)` be beside the assets route.

As a builder, the same router is
`router().get("/health", …).get("/assets/*file", files(FileServer("public", …))).get("/*page", files("site"))`.

The server is a handler on a route rather than a router of its own to mount, so that the wildcard is
written where it is matched: the route table lists it with its full pattern (`GET /assets/*file`), it
competes by specificity with the routes beside it, and the table itself answers `HEAD` by the `GET`
route and another method on the path `405` with `Allow: GET, HEAD`. It can stand anywhere a route
can: in a `scope` with its middleware, under a mount, or below a parameter
(`get("/users/:id/files/*file", …)`), the segments before the wildcard naming no file. On a route
with no wildcard, the whole path names the file, so `get("/favicon.ico", files("public"))` serves
`public/favicon.ico`.

## The server

`files(root)` is `files(FileServer(root))`; `FileServer(...)` takes `root` and these options, each
with a default:

| Option | Default | Meaning |
|---|---|---|
| `index` | `Some("index.html")` | The file a directory is answered with; `None` for none. |
| `listing` | `false` | Whether a directory with no index is answered with an HTML listing of its entries. |
| `dotfiles` | `false` | Whether names beginning with `.` are served and listed. |
| `linksOutside` | `false` | Whether a link leading outside the root is followed. |
| `cacheControl` | `None` | A `Cache-Control` sent with each file and each `304`. A line break in it traps. |
| `types` | `MimeTypes.standard` | The content types of files, by extension. |
| `chunkBytes` | `65536` | How much of a file is read at a time as it is sent. Less than one traps. |

`MimeTypes.standard` knows the types of the web's pages, styles, scripts, data, images, fonts, audio,
video and archives, compared without regard to case, every `text/` type saying `charset=utf-8`; a name
it does not know is `application/octet-stream`. `types.with("avin", "text/x-avin; charset=utf-8")`
adds or replaces an extension's type and `withFallback(type)` replaces the fallback, each answering a
new table; an extension that is empty or holds a `.` or `/`, or a type holding a line break, traps.

## What it answers

- A file: `200` with its type, length, `Accept-Ranges: bytes`, a weak `ETag` made from its size and
  modification time, and `Last-Modified`. `HEAD` gets the same head and no body.
- Conditional requests in RFC 9110's order: `If-Match`, then `If-Unmodified-Since` where there is no
  `If-Match`, failing `412`; then `If-None-Match`, then `If-Modified-Since` where there is no
  `If-None-Match`, answered `304`.
- A `Range` of one byte range: `206` with `Content-Range`, unless an `If-Range` says the file changed
  (an `If-Range` holds by a strong entity tag that matches or by the file's exact date). A range
  starting past the end is `416` with `Content-Range: bytes */length`; a `Range` that is malformed, of
  another unit or of several ranges is ignored and the whole file sent.
- A directory named without its final `/`: `301` to the path with it, the query kept. With it: the
  index, else the listing where `listing`, else `404`.
- Another method than `GET` and `HEAD`, where the handler is routed for one: `405` with
  `Allow: GET, HEAD`.

## What it refuses

- A segment that is `.` or `..`, or holds a `/`, a `\` or a NUL, written plainly or escaped
  (`%2e%2e`, `%2F`, `%5C`, `%00`): `400`.
- A name beginning with `.`, unless `dotfiles`: `404`.
- A file or directory reached through a link leading outside the root, an index among them, unless
  `linksOutside`: `403`.
- A file or directory that may not be read: `403`. Anything missing, or neither a file nor a
  directory, or a missing root: `404`.

## Where it applies

The handler answers what its route matches. Middleware in the router or scope holding the route
covers its answers, its errors among them, and the table's own `405` for the path. A path no route
matches is the table's `404`, not the server's.

Every error the handler answers is a turbine `StatusError` rendered by `errorResponse`, so it is in
the `errorFormat` of the router holding the route (a mounted router's own, else the one it is mounted
in), and in `plainErrors` where the request has no router, as when the handler is called directly. The
bodies are the format's; a `405` always carries `Allow: GET, HEAD` and a `416` its `Content-Range`,
whatever the format answers.
