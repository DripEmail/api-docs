# Images

<aside class="notice">The Images API is in beta. It works only on accounts with the Images beta enabled.</aside>

The Images API manages your account's image library: the same images you see when you add an
image to an email in Drip. You can list and fetch images, add new ones by importing them from a
public URL or by uploading a file, rename them, and delete them.

Every image has a `url` served from Drip's image CDN. Once an image's `status` is `ready`, use
its `url` as the `src` of an `<img>` tag in your email HTML.

Images added through the API are not available straight away. Drip downloads or receives the
file, checks it, and stores it in the background, usually within a few seconds. Until then the
image's `status` is `processing` and its `url` is `null`. Poll
[Fetch an image](#fetch-an-image) until the `status` is `ready` or `failed`.

<table>
  <thead>
    <tr>
      <th>Status</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>processing</code></td>
      <td>Drip is still fetching, receiving or checking the image's file. <code>url</code>, <code>content_type</code> and <code>file_size</code> are <code>null</code>.</td>
    </tr>
    <tr>
      <td><code>ready</code></td>
      <td>The file is stored and <code>url</code> serves it.</td>
    </tr>
    <tr>
      <td><code>failed</code></td>
      <td>Nothing was stored. <code>failure_reason</code> says why. See <a href="#image-failure-reasons">Image failure reasons</a>. Delete the image and try again.</td>
    </tr>
  </tbody>
</table>

> Images are represented as follows:

```json
{
  "id": "8f14e45f-ceea-467a-9575-6b5a1f0c2d3e",
  "href": "https://api.getdrip.com/v2/9999999/images/8f14e45f-ceea-467a-9575-6b5a1f0c2d3e",
  "name": "Spring sale hero",
  "status": "ready",
  "failure_reason": null,
  "url": "https://YOUR_IMAGE_CDN_URL/embeddable_8f14e45f-ceea-467a-9575-6b5a1f0c2d3e.png",
  "content_type": "image/png",
  "file_size": 482113,
  "original_filename": "spring-hero.png",
  "created_at": "2026-12-01T15:04:05Z",
  "links": {
    "account": "9999999"
  }
}
```

> All responses containing image data also include the following top-level link data:

```json
{
  "links": {
    "images.account": "https://api.getdrip.com/v2/accounts/{images.account}"
  }
}
```

**Properties**

<table>
  <thead>
    <tr>
      <th>Property</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>id</code></td>
      <td>A read-only unique id (a UUID) for the image. The same id appears in the image's CDN filename.</td>
    </tr>
    <tr>
      <td><code>href</code></td>
      <td>The URL for retrieving the image via the REST API.</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>The image's display name in the image library. Defaults to <code>original_filename</code>, so it can be <code>null</code> while an image is <code>processing</code>.</td>
    </tr>
    <tr>
      <td><code>status</code></td>
      <td>One of <code>processing</code>, <code>ready</code> or <code>failed</code>. Read-only.</td>
    </tr>
    <tr>
      <td><code>failure_reason</code></td>
      <td>A human-readable message saying why the image failed, or <code>null</code> unless <code>status</code> is <code>failed</code>. It is display text: do not parse it, and expect its wording to change.</td>
    </tr>
    <tr>
      <td><code>url</code></td>
      <td>The image's CDN URL, for use in email HTML, or <code>null</code> until <code>status</code> is <code>ready</code>. PNG and JPEG images are served at most 1800 pixels wide; GIFs are served as stored. Treat the URL as opaque.</td>
    </tr>
    <tr>
      <td><code>content_type</code></td>
      <td>The stored file's type: <code>image/png</code>, <code>image/jpeg</code> or <code>image/gif</code>, decided from the file's content. <code>null</code> until <code>status</code> is <code>ready</code>.</td>
    </tr>
    <tr>
      <td><code>file_size</code></td>
      <td>The stored file's size in bytes, or <code>null</code> until <code>status</code> is <code>ready</code>.</td>
    </tr>
    <tr>
      <td><code>original_filename</code></td>
      <td>The file name the image was added with: the last part of the URL path for an import, or the file name given for an upload. Drip replaces characters other than letters, digits, underscores and hyphens with underscores and sets the extension from the file's content. <code>null</code> until <code>status</code> is <code>ready</code>.</td>
    </tr>
    <tr>
      <td><code>created_at</code></td>
      <td>A read-only timestamp for when the image was added.</td>
    </tr>
    <tr>
      <td><code>links</code></td>
      <td>An object containing the image's account id.</td>
    </tr>
  </tbody>
</table>

## Image limits

Drip only stores images that meet these limits. A URL import or upload that breaks one fails,
with a `failure_reason` saying which.

<table>
  <thead>
    <tr>
      <th>Limit</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>File types</td>
      <td>PNG, JPEG and GIF only, decided by the file's content rather than its name, extension or <code>Content-Type</code>. SVG, WebP and other files are refused.</td>
    </tr>
    <tr>
      <td>File size</td>
      <td>At most 10 MB (10,485,760 bytes).</td>
    </tr>
    <tr>
      <td>Image size</td>
      <td>At most 50 megapixels (width &times; height).</td>
    </tr>
    <tr>
      <td>URL imports</td>
      <td>The URL must use <code>https</code> and point to a host on the public internet. Drip follows at most 2 redirects, and the download must finish within 30 seconds.</td>
    </tr>
    <tr>
      <td>Images processing at once</td>
      <td>3 per account, URL imports and uploads together. Further imports and upload requests respond with a <code>429 Too Many Requests</code> and a <code>Retry-After</code> header.</td>
    </tr>
    <tr>
      <td>Uploads waiting for their file</td>
      <td>30 per account. An upload request that would go past this responds with a <code>429 Too Many Requests</code> and issues nothing.</td>
    </tr>
    <tr>
      <td>Uploads per request</td>
      <td>10.</td>
    </tr>
    <tr>
      <td>Upload links</td>
      <td>Expire 5 minutes after they are issued. An upload whose file has not arrived 10 minutes after it was issued fails.</td>
    </tr>
    <tr>
      <td>Processing time</td>
      <td>An image still <code>processing</code> 15 minutes after it was added (or, for an upload, after its file arrived) fails.</td>
    </tr>
  </tbody>
</table>

> When an account reaches one of the limits on images in progress, the request responds with a
> <code>429 Too Many Requests</code> and a <code>Retry-After</code> header giving the seconds to wait:

```json
{
  "errors": [{
    "code": "rate_limit_exceeded",
    "message": "This account already has 3 images being added; try again shortly"
  }]
}
```

These limits are in addition to the API-wide [rate limits](#rate-limiting).

## Image failure reasons

When an image's `status` is `failed`, its `failure_reason` explains why. Common reasons include:

<table>
  <thead>
    <tr>
      <th>Reason</th>
      <th>Meaning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>Url could not be fetched as an image</code></td>
      <td>The URL could not be downloaded: the host was unreachable or answered with an error, the download took longer than 30 seconds, or there were more than 2 redirects. If the host was briefly unavailable or answered with a server error or a <code>429</code>, Drip tried twice more, a minute apart, before failing the image.</td>
    </tr>
    <tr>
      <td><code>Url must point to a public internet host</code></td>
      <td>The URL, or a redirect it led to, points to a private or internal network address.</td>
    </tr>
    <tr>
      <td><code>Url points to a file larger than the 10 MB limit</code></td>
      <td>The file is over 10 MB.</td>
    </tr>
    <tr>
      <td><code>File is larger than the 10 MB limit</code></td>
      <td>The uploaded file is over 10 MB.</td>
    </tr>
    <tr>
      <td><code>Url is not a PNG, JPEG or GIF image</code><br><code>File is not a PNG, JPEG or GIF image</code></td>
      <td>The file is not an accepted image type, or could not be read as one.</td>
    </tr>
    <tr>
      <td><code>Url is an image larger than 50 megapixels</code><br><code>File is an image larger than 50 megapixels</code></td>
      <td>The image's width times its height is over 50 million pixels.</td>
    </tr>
    <tr>
      <td><code>No file was uploaded before the upload link expired; start a new upload</code></td>
      <td>No file arrived within 10 minutes of the upload being issued.</td>
    </tr>
    <tr>
      <td><code>Import timed out; delete this image and try again</code></td>
      <td>The image was still processing after 15 minutes.</td>
    </tr>
  </tbody>
</table>

A failed image stays in the library, so [delete it](#delete-an-image) before trying again.

## List all images

> To list all images in the image library:

```shell
curl "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images?query=hero" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY:
```

```ruby
require "net/http"
require "json"

uri = URI("https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images")
uri.query = URI.encode_www_form(query: "hero")

request = Net::HTTP::Get.new(uri)
request.basic_auth("YOUR_API_KEY", "")
request["User-Agent"] = "Your App Name (www.yourapp.com)"

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

puts JSON.parse(response.body)["images"]
```

```javascript
const response = await fetch(
  "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images?query=hero",
  {
    headers: {
      "User-Agent": "Your App Name (www.yourapp.com)",
      "Authorization": "Basic " + Buffer.from("YOUR_API_KEY:").toString("base64")
    }
  }
);

const { images } = await response.json();
```

> The response looks like this:

```json
{
  "links": { ... },
  "meta": {
    "page": 1,
    "count": 1,
    "total_pages": 1,
    "total_count": 1
  },
  "images": [{ ... }]
}
```

Lists the images in the account's image library, newest first. Deleted images are not listed.
An upload is not listed until its file has arrived, or until it fails because no file arrived;
use [Fetch an image](#fetch-an-image) with its id before then.

### HTTP Endpoint

`GET /v2/:account_id/images`

### Arguments

<table>
  <thead>
    <tr>
      <th>Key</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>query</code></td>
      <td>Optional. Only list images whose <code>name</code> or <code>original_filename</code> contains this text, ignoring case.</td>
    </tr>
    <tr>
      <td><code>page</code></td>
      <td>Optional. The page number. Defaults to <code>1</code>.</td>
    </tr>
    <tr>
      <td><code>per_page</code></td>
      <td>Optional. The number of images per page, from <code>1</code> to <code>1000</code>. Defaults to <code>100</code>.</td>
    </tr>
  </tbody>
</table>

## Fetch an image

> To fetch a specific image:

```shell
curl "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images/IMAGE_ID" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY:
```

```ruby
require "net/http"
require "json"

uri = URI("https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images/IMAGE_ID")

request = Net::HTTP::Get.new(uri)
request.basic_auth("YOUR_API_KEY", "")
request["User-Agent"] = "Your App Name (www.yourapp.com)"

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

image = JSON.parse(response.body)["images"].first
puts image["status"]
```

```javascript
const response = await fetch(
  "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images/IMAGE_ID",
  {
    headers: {
      "User-Agent": "Your App Name (www.yourapp.com)",
      "Authorization": "Basic " + Buffer.from("YOUR_API_KEY:").toString("base64")
    }
  }
);

const [image] = (await response.json()).images;
```

> The response looks like this:

```json
{
  "links": { ... },
  "images": [{ ... }]
}
```

> If the account has no image with that id, responds with a <code>404 Not Found</code>:

```json
{
  "errors": [{
    "code": "not_found_error",
    "message": "The resource you requested was not found"
  }]
}
```

Use this endpoint to poll an image you have just imported or uploaded. Call it every few seconds
until `status` is `ready` or `failed`, then stop. Updating or deleting an image that doesn't
exist, or has been deleted, also responds with a `404 Not Found`.

### HTTP Endpoint

`GET /v2/:account_id/images/:image_id`

### Arguments

None.

## Import an image from a URL

> To import an image from a public URL:

```shell
curl -X POST "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images" \
  -H "Content-Type: application/json" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY: \
  -d @- << EOF
  {
    "images": [{
      "url": "https://www.example.com/images/spring-hero.png",
      "name": "Spring sale hero"
    }]
  }
EOF
```

```ruby
require "net/http"
require "json"

uri = URI("https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images")

request = Net::HTTP::Post.new(uri)
request.basic_auth("YOUR_API_KEY", "")
request["User-Agent"] = "Your App Name (www.yourapp.com)"
request["Content-Type"] = "application/json"
request.body = {
  images: [{
    url: "https://www.example.com/images/spring-hero.png",
    name: "Spring sale hero"
  }]
}.to_json

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

image = JSON.parse(response.body)["images"].first
puts image["id"]
```

```javascript
const response = await fetch(
  "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images",
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "User-Agent": "Your App Name (www.yourapp.com)",
      "Authorization": "Basic " + Buffer.from("YOUR_API_KEY:").toString("base64")
    },
    body: JSON.stringify({
      images: [{
        url: "https://www.example.com/images/spring-hero.png",
        name: "Spring sale hero"
      }]
    })
  }
);

const [image] = (await response.json()).images;
```

> Responds with a <code>202 Accepted</code> and the new image, still processing:

```json
{
  "links": { ... },
  "images": [{
    "id": "8f14e45f-ceea-467a-9575-6b5a1f0c2d3e",
    "href": "https://api.getdrip.com/v2/9999999/images/8f14e45f-ceea-467a-9575-6b5a1f0c2d3e",
    "name": "Spring sale hero",
    "status": "processing",
    "failure_reason": null,
    "url": null,
    "content_type": null,
    "file_size": null,
    "original_filename": null,
    "created_at": "2026-12-01T15:04:05Z",
    "links": {
      "account": "9999999"
    }
  }]
}
```

> If the URL is not a valid <code>https</code> URL, responds with a <code>422 Unprocessable Entity</code> and creates nothing:

```json
{
  "errors": [{
    "code": "url_error",
    "attribute": "url",
    "message": "Url must be an https URL"
  }]
}
```

Drip downloads the file once, in the background, and serves its own copy from the image CDN, so
the source URL can expire afterwards. The response's `Location` header is the new image's API
URL. Poll [Fetch an image](#fetch-an-image) until its `status` is `ready` or `failed`.

The URL is checked for being a valid `https` URL before anything is created. Every other
[limit](#image-limits) is checked during the download, so a URL that breaks one still creates an
image, which then fails with a [failure reason](#image-failure-reasons).

### HTTP Endpoint

`POST /v2/:account_id/images`

### Arguments

<table>
  <thead>
    <tr>
      <th>Key</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>url</code></td>
      <td>Required. A public <code>https</code> URL of a PNG, JPEG or GIF image of at most 10 MB.</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>Optional. The image's display name in the image library, up to 255 characters. Defaults to the file name from the URL.</td>
    </tr>
  </tbody>
</table>

## Upload an image file

Uploading a file you have locally takes three steps. The file goes directly to cloud storage,
not through the Drip API:

1. [Request an upload](#request-an-upload). Drip reserves an image for each file and responds
   with an upload link and a set of signed form fields for each one.
2. [Send the file](#send-the-file) to the upload link as a `multipart/form-data` POST, with the
   signed fields.
3. Poll [Fetch an image](#fetch-an-image) with the upload's `image_id` until its `status` is
   `ready` or `failed`.

### Request an upload

> To request uploads for two local files:

```shell
curl -X POST "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images/uploads" \
  -H "Content-Type: application/json" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY: \
  -d @- << EOF
  {
    "filenames": ["spring-hero.png", "logo.gif"]
  }
EOF
```

```ruby
require "net/http"
require "json"

uri = URI("https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images/uploads")

request = Net::HTTP::Post.new(uri)
request.basic_auth("YOUR_API_KEY", "")
request["User-Agent"] = "Your App Name (www.yourapp.com)"
request["Content-Type"] = "application/json"
request.body = { filenames: ["spring-hero.png", "logo.gif"] }.to_json

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

uploads = JSON.parse(response.body)["uploads"]
```

```javascript
const response = await fetch(
  "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images/uploads",
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "User-Agent": "Your App Name (www.yourapp.com)",
      "Authorization": "Basic " + Buffer.from("YOUR_API_KEY:").toString("base64")
    },
    body: JSON.stringify({ filenames: ["spring-hero.png", "logo.gif"] })
  }
);

const { uploads } = await response.json();
```

> Responds with a <code>201 Created</code> and one upload per file:

```json
{
  "uploads": [
    {
      "filename": "spring-hero.png",
      "image_id": "8f14e45f-ceea-467a-9575-6b5a1f0c2d3e",
      "method": "POST",
      "url": "https://UPLOAD_URL",
      "headers": {},
      "multipart": {
        "file_field": "file",
        "fields": {
          "key": "...",
          "Content-Type": "application/octet-stream",
          "success_action_status": "201",
          "policy": "...",
          "x-amz-signature": "..."
        }
      },
      "expires_at": "2026-12-01T15:09:05Z",
      "max_bytes": 10485760,
      "allowed_types": ["image/png", "image/jpeg", "image/gif"]
    },
    {
      "filename": "logo.gif",
      "image_id": "c9f0f895-fb98-4b91-8f2a-3d1e7a6b5c40",
      ...
    }
  ]
}
```

> If the account already has 30 uploads waiting for their files, responds with a
> <code>429 Too Many Requests</code>, a <code>Retry-After</code> header, and issues nothing:

```json
{
  "errors": [{
    "code": "rate_limit_exceeded",
    "message": "This account already has 30 uploads waiting for their files; upload those files or try again in a few minutes"
  }]
}
```

> If uploads are briefly unavailable, responds with a <code>503 Service Unavailable</code> and issues nothing:

```json
{
  "errors": [{
    "code": "unavailable_error",
    "message": "Uploads are temporarily unavailable, try again later"
  }]
}
```

Ask for one upload per file, up to 10 in one request, by passing either `filenames` or `count`.
With `filenames`, each upload repeats its `filename`, so you can match uploads to files. Each
upload's `image_id` is the `id` of the image reserved for that file.

An upload request either issues every upload or none. Waiting uploads count towards the
account's limit of 30 until their file arrives or 10 minutes pass; sending the files makes room
sooner. When that limit is the reason for a `429`, `Retry-After` can be up to 10 minutes.

#### HTTP Endpoint

`POST /v2/:account_id/images/uploads`

#### Arguments

<table>
  <thead>
    <tr>
      <th>Key</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>filenames</code></td>
      <td>Optional. An array of the names of the files you will upload, such as <code>"spring-hero.png"</code>, from 1 to 10 of them. Each name can be up to 255 characters. Drip issues one upload per name, and each image keeps its name as its <code>original_filename</code>. The extension is ignored when checking the file.</td>
    </tr>
    <tr>
      <td><code>count</code></td>
      <td>Optional. The number of uploads to issue, from <code>1</code> to <code>10</code>, when you don't pass <code>filenames</code>. Defaults to <code>1</code>. If you pass both, <code>count</code> must equal the number of <code>filenames</code>.</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>Optional. A display name for the image, up to 255 characters. Only allowed when requesting a single upload. Defaults to the file name.</td>
    </tr>
  </tbody>
</table>

Unlike the other Images endpoints, these arguments are top-level keys of the request body, not
wrapped in an `images` array. A request with an invalid `filenames`, `count` or `name` responds
with a `422 Unprocessable Entity` and issues nothing.

**Upload properties**

<table>
  <thead>
    <tr>
      <th>Property</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>filename</code></td>
      <td>The file name you passed for this upload. Only present when you passed <code>filenames</code>.</td>
    </tr>
    <tr>
      <td><code>image_id</code></td>
      <td>The <code>id</code> of the image reserved for this file. Use it with <a href="#fetch-an-image">Fetch an image</a>.</td>
    </tr>
    <tr>
      <td><code>method</code></td>
      <td>Always <code>POST</code>.</td>
    </tr>
    <tr>
      <td><code>url</code></td>
      <td>Where to send the file. This is a cloud storage URL, not a Drip API URL.</td>
    </tr>
    <tr>
      <td><code>headers</code></td>
      <td>Extra HTTP headers to send with the file. Currently always empty.</td>
    </tr>
    <tr>
      <td><code>multipart.file_field</code></td>
      <td>The name of the form field that carries the file: <code>file</code>.</td>
    </tr>
    <tr>
      <td><code>multipart.fields</code></td>
      <td>Signed form fields to send with the file, exactly as given. The set of fields can change, so send every one rather than a fixed list.</td>
    </tr>
    <tr>
      <td><code>expires_at</code></td>
      <td>When the upload link and its signed fields stop working, 5 minutes after they were issued.</td>
    </tr>
    <tr>
      <td><code>max_bytes</code></td>
      <td>The largest file accepted, in bytes.</td>
    </tr>
    <tr>
      <td><code>allowed_types</code></td>
      <td>The accepted image types.</td>
    </tr>
  </tbody>
</table>

### Send the file

> To send a file to its upload link, with one form field per entry in <code>multipart.fields</code>:

```shell
curl -sS "UPLOAD_URL" \
  --form-string "key=FIELDS_KEY" \
  --form-string "Content-Type=application/octet-stream" \
  --form-string "success_action_status=201" \
  --form-string "policy=FIELDS_POLICY" \
  --form-string "x-amz-signature=FIELDS_SIGNATURE" \
  -F "file=@/path/to/spring-hero.png"
```

```ruby
require "net/http"

upload = uploads.first
uri = URI(upload["url"])

form = upload["multipart"]["fields"].to_a
form << [upload["multipart"]["file_field"], File.open("/path/to/spring-hero.png")]

request = Net::HTTP::Post.new(uri)
request.set_form(form, "multipart/form-data")

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

puts response.code # "201" once the file is stored
```

```javascript
import { readFile } from "node:fs/promises";

const upload = uploads[0];
const form = new FormData();

for (const [name, value] of Object.entries(upload.multipart.fields)) {
  form.append(name, value);
}
form.append(
  upload.multipart.file_field,
  new Blob([await readFile("/path/to/spring-hero.png")]),
  "spring-hero.png"
);

const response = await fetch(upload.url, { method: "POST", body: form });
// 201 Created once the file is stored
```

Send the file to the upload's `url` as a `multipart/form-data` POST:

* Include every entry of `multipart.fields` as a form field, with its value exactly as given.
* Put the file **last**, in the field named by `multipart.file_field`.
* Do not send an `Authorization` header or your API key. The signed fields are the only
  credential the upload link needs. They work only for this one file until `expires_at`, so keep
  them private.

The upload link responds with a `201 Created` (with an XML body) once the file is stored. It
responds with a `400 Bad Request` for an empty file or one over `max_bytes`, and a
`403 Forbidden` after `expires_at` or when a field is missing or changed. A failed POST can be
repeated until `expires_at`.

Then poll [Fetch an image](#fetch-an-image) with the upload's `image_id` every few seconds. The
image stays `processing` while Drip finds and checks the file, then becomes `ready` or `failed`.
Drip also looks for new files on its own within about a minute, but fetching the image picks up a
new file soonest. If no file arrives within 10 minutes of the upload being issued, the image fails;
request a new upload to try again.

## Update an image

> To rename an image:

```shell
curl -X PATCH "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images/IMAGE_ID" \
  -H "Content-Type: application/json" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY: \
  -d @- << EOF
  {
    "images": [{
      "name": "Spring sale hero (final)"
    }]
  }
EOF
```

```ruby
require "net/http"
require "json"

uri = URI("https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images/IMAGE_ID")

request = Net::HTTP::Patch.new(uri)
request.basic_auth("YOUR_API_KEY", "")
request["User-Agent"] = "Your App Name (www.yourapp.com)"
request["Content-Type"] = "application/json"
request.body = { images: [{ name: "Spring sale hero (final)" }] }.to_json

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

puts response.body
```

```javascript
const response = await fetch(
  "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images/IMAGE_ID",
  {
    method: "PATCH",
    headers: {
      "Content-Type": "application/json",
      "User-Agent": "Your App Name (www.yourapp.com)",
      "Authorization": "Basic " + Buffer.from("YOUR_API_KEY:").toString("base64")
    },
    body: JSON.stringify({ images: [{ name: "Spring sale hero (final)" }] })
  }
);

const [image] = (await response.json()).images;
```

> Responds with a <code>200 OK</code> and the updated image:

```json
{
  "links": { ... },
  "images": [{ ... }]
}
```

Only an image's display `name` can be changed. Its file and `url` never change; to replace an
image, add a new one. Other keys in the request are ignored.

### HTTP Endpoint

`PATCH /v2/:account_id/images/:image_id`

### Arguments

<table>
  <thead>
    <tr>
      <th>Key</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>name</code></td>
      <td>Optional. The new display name, up to 255 characters.</td>
    </tr>
  </tbody>
</table>

## Delete an image

> To delete an image:

```shell
curl -X DELETE "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images/IMAGE_ID" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY:
```

```ruby
require "net/http"

uri = URI("https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images/IMAGE_ID")

request = Net::HTTP::Delete.new(uri)
request.basic_auth("YOUR_API_KEY", "")
request["User-Agent"] = "Your App Name (www.yourapp.com)"

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

puts response.code
```

```javascript
const response = await fetch(
  "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/images/IMAGE_ID",
  {
    method: "DELETE",
    headers: {
      "User-Agent": "Your App Name (www.yourapp.com)",
      "Authorization": "Basic " + Buffer.from("YOUR_API_KEY:").toString("base64")
    }
  }
);

// 204 No Content on success
```

> Responds with a <code>204 No Content</code> if successful.

Removes the image from the image library, as deleting it in Drip does. The image's `url` keeps
working, so emails that already use it are not broken. A deleted image no longer appears in the
API: fetching, updating or deleting it again responds with a `404 Not Found`.

### HTTP Endpoint

`DELETE /v2/:account_id/images/:image_id`

### Arguments

None.
