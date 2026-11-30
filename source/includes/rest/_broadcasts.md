# Single-Email Campaigns <br/>(aka Broadcasts)

Single-Email Campaigns (Broadcasts) are one-time emails sent to a segment of your subscribers.
The API allows you to list, fetch, create, update, and delete Single-Email Campaigns, send test
emails, set and read a campaign's audience, and schedule or unschedule it.

A Single-Email Campaign's `status` cannot be set directly. It changes as the campaign moves
through its lifecycle: [scheduling](#schedule-a-single-email-campaign) moves a draft to
`scheduled`, and [unscheduling](#unschedule-a-single-email-campaign) moves it back. Possible
statuses are:

<table>
  <thead>
    <tr>
      <th>Status</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>draft</code></td>
      <td>Not yet scheduled. Drafts are the only Single-Email Campaigns that can be edited via the API.</td>
    </tr>
    <tr>
      <td><code>scheduled</code></td>
      <td>Scheduled for a future send. Read-only.</td>
    </tr>
    <tr>
      <td><code>sending</code></td>
      <td>Currently being sent. Read-only and cannot be deleted.</td>
    </tr>
    <tr>
      <td><code>sent</code></td>
      <td>Completed. Read-only.</td>
    </tr>
    <tr>
      <td><code>canceled</code></td>
      <td>Canceled before sending. Read-only.</td>
    </tr>
    <tr>
      <td><code>deleted</code></td>
      <td>Deleted. Hidden from default listings.</td>
    </tr>
  </tbody>
</table>

`send_at` and `localize_sending_time` are read-only on this resource. Set them with
[Schedule a Single-Email Campaign](#schedule-a-single-email-campaign), and set who receives it
with [Set the audience](#set-the-audience).

> Single-Email Campaigns are represented as follows:

```json
{
  "id": "123456",
  "status": "sent",
  "name": "4 Marketing Automation Trends for 2015",
  "from_name": "John Doe",
  "from_email": "john@acme.com",
  "from_email_address_id": "1234567",
  "reply_to": "support@acme.com",
  "reply_to_email_address_id": "1234569",
  "postal_address": "123 Anywhere St\nFresno, CA 99999",
  "localize_sending_time": true,
  "send_at": "2015-07-01T10:00:00Z",
  "bcc": null,
  "created_at": "2015-06-21T10:31:58Z",
  "href": "https://api.getdrip.com/v2/9999999/broadcast/123456",
  "preview_url": "https://www.getdrip.com/broadcasts/123456/2d83a64861f23b1c35a3b8d6ee3b54f7",
  "subject": "4 Marketing Automation Trends for 2015",
  "html_body": "HTML body",
  "text_body": "Text body",
  "links": {
    "account": "9999999"
  }
}
```

> All responses containing Single-Email Campaign data also include the following top-level link data:

```json
{
  "links": {
    "broadcasts.account": "https://api.getdrip.com/v2/accounts/{broadcasts.account}",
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
      <td>A read-only Drip generated unique id used to identify each Single-Email Campaign record.</td>
    </tr>
    <tr>
      <td><code>status</code></td>
      <td>Returns whether the Single-Email Campaign is draft, canceled, scheduled, sent or sending.</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>The private name given to the Single-Email Campaign.</td>
    </tr>
    <tr>
      <td><code>from_name</code></td>
      <td>A "from name" that appears in your sent emails and can be changed on a per email basis. This setting overrides the account's default from name.</td>
    </tr>
    <tr>
      <td><code>from_email</code></td>
      <td>The address the Single-Email Campaign is sent from: its own From address, or the account's default From address if it has none. Read-only; set it with <code>from_email_address_id</code>.</td>
    </tr>
    <tr>
      <td><code>from_email_address_id</code></td>
      <td>The id of the address in <code>from_email</code>, matching an <code>id</code> in the account's <a href="#sending-addresses">sending addresses</a>. Returns <code>null</code> if neither the campaign nor the account has a From address, or if the address has been deleted; <code>from_email</code> still shows it. See <a href="#sender">Sender</a>.</td>
    </tr>
    <tr>
      <td><code>reply_to</code></td>
      <td>The Reply-To address, or <code>null</code> when replies go to the From address. Read-only; set it with <code>reply_to_email_address_id</code>.</td>
    </tr>
    <tr>
      <td><code>reply_to_email_address_id</code></td>
      <td>The id of the address in <code>reply_to</code>, matching an <code>id</code> in the account's <a href="#sending-addresses">sending addresses</a>, or <code>null</code>. It is also <code>null</code> if the Reply-To address has been deleted; <code>reply_to</code> still shows it. See <a href="#sender">Sender</a>.</td>
    </tr>
    <tr>
      <td><code>postal_address</code></td>
      <td>As required by the <a href="http://1.usa.gov/YgrzFP" target="_blank">CAN-SPAM Act</a>, this is a postal address used for all sent emails and can be changed on a per email basis.</td>
    </tr>
    <tr>
      <td><code>localize_sending_time</code></td>
      <td>The scheduled send_at time if set to be sent in the subscriber's time zone.</td>
    </tr>
    <tr>
      <td><code>send_at</code></td>
      <td>The timestamp representing when the Single-Email Campaign will be delivered.</td>
    </tr>
    <tr>
      <td><code>bcc</code></td>
      <td>A list of emails designated to receive a blind copy of the Single-Email Campaign. Read-only.</td>
    </tr>
    <tr>
      <td><code>created_at</code></td>
      <td>A read-only Drip generated timestamp for when the Single-Email Campaign was first created.</td>
    </tr>
    <tr>
      <td><code>href</code></td>
      <td>The url designated for retrieving the account record via the REST API.</td>
    </tr>
    <tr>
      <td><code>preview_url</code></td>
      <td>A read-only public URL for previewing the email content. Does not require authentication. Returns <code>null</code> for deleted Single-Email Campaigns.</td>
    </tr>
    <tr>
      <td><code>subject</code></td>
      <td>The Single-Email Campaign's subject.</td>
    </tr>
    <tr>
      <td><code>html_body</code></td>
      <td>The HTML content used in the email's body.</td>
    </tr>
    <tr>
      <td><code>text_body</code></td>
      <td>The plain text content used in the email's body.</td>
    </tr>
    <tr>
      <td><code>derived</code></td>
      <td>Read-only text generated when the campaign is read. <code>derived.audience</code> describes who it goes to in plain English, such as <code>People who are in the "VIP customers" segment</code>, or <code>All people</code>. It is display text: do not parse it, and expect its wording to change.</td>
    </tr>
    <tr>
      <td><code>links</code></td>
      <td>An object containing the account's REST API URL.</td>
    </tr>
  </tbody>
</table>

## Email Content

> The content object structure:

```json
{
  "content": {
    "html": {
      "type": "document",
      "value": "<html><body><h1>Hello!</h1></body></html>"
    },
    "text": {
      "type": "document",
      "value": "Hello!\n\nWelcome to our newsletter."
    }
  }
}
```

Email content is provided via a `content` object containing content type keys. Each key maps
to an object with a `type` (the content variant) and a `value` (the content itself).

<table>
  <thead>
    <tr>
      <th>Key</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>html</code></td>
      <td>Required when creating. The HTML email content. Currently the only supported <code>type</code> is <code>document</code>: a full HTML document with a complete <code>&lt;html&gt;</code> structure. Supports Liquid templating.</td>
    </tr>
    <tr>
      <td><code>text</code></td>
      <td>Optional. The plain text version of the email. Currently the only supported <code>type</code> is <code>document</code>: a full plain text document. Supports Liquid templating. If omitted, the plain text version is generated automatically from the HTML.</td>
    </tr>
  </tbody>
</table>

HTML content is validated and sanitized for security: JavaScript is not allowed, and dangerous
CSS patterns are blocked.

The HTML must also include two Liquid tags, as the CAN-SPAM Act requires:

* an unsubscribe link: `{{ unsubscribe_url }}` or `{{ unsubscribe_link }}`
* a postal address: `{{ postal_address }}`, `{{ inline_postal_address }}` or `{{ html_postal_address }}`

Both usually go in the footer. The check is on the HTML itself, so setting the `postal_address`
field does not satisfy it on its own. Without them, creating or updating the campaign responds
with a `422 Unprocessable Entity`:

```json
{
  "errors": [{
    "code": "can_spam_compliance",
    "attribute": "content.html",
    "message": "Content HTML must include {{ postal_address }} or {{ inline_postal_address }} or {{ html_postal_address }}"
  }]
}
```

## Sender

> To change who a draft Single-Email Campaign is from and where replies go:

```shell
curl -X PATCH "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID" \
  -H "Content-Type: application/json" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY: \
  -d @- << EOF
  {
    "broadcasts": [{
      "from_name": "Acme Support",
      "from_email_address_id": "1234568",
      "reply_to_email_address_id": "1234569"
    }]
  }
EOF
```

```ruby
require "net/http"
require "json"

uri = URI("https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID")

request = Net::HTTP::Patch.new(uri)
request.basic_auth("YOUR_API_KEY", "")
request["User-Agent"] = "Your App Name (www.yourapp.com)"
request["Content-Type"] = "application/json"
request.body = {
  broadcasts: [{
    from_name: "Acme Support",
    from_email_address_id: "1234568",
    reply_to_email_address_id: "1234569"
  }]
}.to_json

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

puts response.body
```

```javascript
const response = await fetch(
  "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID",
  {
    method: "PATCH",
    headers: {
      "Content-Type": "application/json",
      "User-Agent": "Your App Name (www.yourapp.com)",
      "Authorization": "Basic " + Buffer.from("YOUR_API_KEY:").toString("base64")
    },
    body: JSON.stringify({
      broadcasts: [{
        from_name: "Acme Support",
        from_email_address_id: "1234568",
        reply_to_email_address_id: "1234569"
      }]
    })
  }
);

const body = await response.json();
```

> If an address id cannot be used, responds with a <code>422 Unprocessable Entity</code> and changes nothing:

```json
{
  "errors": [{
    "code": "validation_error",
    "attribute": "from_email_address_id",
    "message": "sales@acme.com is not verified: use the id of an address in the account's sending_addresses that has verified: true."
  }]
}
```

A Single-Email Campaign's From name, From address and Reply-To address can be set when you
[create](#create-a-single-email-campaign) it, and changed while it is a `draft` with
[Update a Single-Email Campaign](#update-a-single-email-campaign).

* `from_name` is free text, up to 255 characters. It cannot be blank, and supports Liquid
  templating.
* The From and Reply-To addresses are chosen by id, never typed in. Use an `id` from the
  account's [sending addresses](#sending-addresses), returned by
  [Fetch an account](#fetch-an-account).
* `from_email_address_id` must be an address with `verified: true`.
* `reply_to_email_address_id` must be an address with `verified: true` and
  `auto_generated: false`.
* On update, send `null` or `""` to clear either one. A cleared From address sends from the
  account's default From address, and a cleared Reply-To sends replies to the From address.

Any other id, such as an unverified or deleted address, or one that belongs to another account,
responds with a `422 Unprocessable Entity` and changes nothing.

`from_email`, `reply_to` and `bcc` are read-only: they are returned in responses. Set the sender
with the address ids above.

A sender set here appears in the Drip app, the same as one chosen there.

## List all Single-Email Campaigns

> To list Single-Email Campaigns in an account:

```shell
curl "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts" \
  -H "Content-Type: application/json" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY:
```

```ruby
require 'drip'

client = Drip::Client.new do |c|
  c.api_key = "YOUR API KEY"
  c.account_id = "YOUR_ACCOUNT_ID"
end

response = client.broadcasts

if response.success?
  puts response.body["broadcasts"]
end
```

```javascript
// npm install drip-nodejs --save

const client = require('drip-nodejs')({ token: YOUR_API_KEY, accountId: YOUR_ACCOUNT_ID });
const options = { status: "sent" };

client.listBroadcasts(options)
  .then((response) => {
    // Handle `response.body`
  })
  .catch((error) => {
    // Handle errors
  });
```

> The response looks like this:

```json
# The broadcasts property is an array of broadcast objects.
{
  "links": { ... },
  "meta": {
    "page": 1,
    "sort": "created_at",
    "direction": "asc",
    "count": 5,
    "total_pages": 1,
    "total_count": 5,
    "status": "all"
  },
  "broadcasts": [ ... ]
}
```

### HTTP Endpoint

`GET /v2/:account_id/broadcasts`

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
      <td><code>page</code></td>
      <td>Optional. The page number (1-indexed). Defaults to <code>1</code>.</td>
    </tr>
    <tr>
      <td><code>per_page</code></td>
      <td>Optional. The number of results per page, up to a maximum of <code>100</code>. Defaults to <code>100</code>.</td>
    </tr>
    <tr>
      <td><code>status</code></td>
      <td>Optional. Filter by one of the following statuses: <code>draft</code>, <code>scheduled</code>, <code>sending</code>, <code>sent</code>, <code>canceled</code>, <code>deleted</code>, or <code>all</code>. By default, deleted Single-Email Campaigns are excluded; use <code>status=deleted</code> or <code>status=all</code> to include them.</td>
    </tr>
    <tr>
      <td><code>sort</code></td>
      <td>Optional. Sort results by one of these fields: <code>created_at</code>, <code>updated_at</code>, <code>send_at</code>, or <code>name</code>. Defaults to <code>created_at</code>.</td>
    </tr>
    <tr>
      <td><code>direction</code></td>
      <td>Optional. Filter sort direction with: <code>asc</code> or <code>desc</code>. Defaults to <code>asc</code>.</td>
    </tr>
  </tbody>
</table>

## Create a Single-Email Campaign

> To create a Single-Email Campaign:

```shell
curl -X POST "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts" \
  -H "Content-Type: application/json" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY: \
  -d @- << EOF
  {
    "broadcasts": [{
      "name": "December Newsletter",
      "subject": "Your December Newsletter is here!",
      "preheader": "See what's new this month...",
      "content": {
        "html": {
          "type": "document",
          "value": "<html><body><h1>Hello!</h1></body></html>"
        },
        "text": {
          "type": "document",
          "value": "Hello! Welcome to our newsletter."
        }
      },
      "postal_address": "123 Main St, Minneapolis, MN 55401"
    }]
  }
EOF
```

```ruby
require "net/http"
require "json"

uri = URI("https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts")

request = Net::HTTP::Post.new(uri)
request.basic_auth("YOUR_API_KEY", "")
request["User-Agent"] = "Your App Name (www.yourapp.com)"
request["Content-Type"] = "application/json"
request.body = {
  broadcasts: [{
    name: "December Newsletter",
    subject: "Your December Newsletter is here!",
    preheader: "See what's new this month...",
    content: {
      html: {
        type: "document",
        value: "<html><body><h1>Hello!</h1></body></html>"
      },
      text: {
        type: "document",
        value: "Hello! Welcome to our newsletter."
      }
    },
    postal_address: "123 Main St, Minneapolis, MN 55401"
  }]
}.to_json

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

puts response.body
```

```javascript
const response = await fetch(
  "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts",
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "User-Agent": "Your App Name (www.yourapp.com)",
      "Authorization": "Basic " + Buffer.from("YOUR_API_KEY:").toString("base64")
    },
    body: JSON.stringify({
      broadcasts: [{
        name: "December Newsletter",
        subject: "Your December Newsletter is here!",
        preheader: "See what's new this month...",
        content: {
          html: {
            type: "document",
            value: "<html><body><h1>Hello!</h1></body></html>"
          },
          text: {
            type: "document",
            value: "Hello! Welcome to our newsletter."
          }
        },
        postal_address: "123 Main St, Minneapolis, MN 55401"
      }]
    })
  }
);

const body = await response.json();
```

> Responds with a <code>201 Created</code> and the new Single-Email Campaign if successful.
> The <code>Location</code> header contains the URL of the created record:

```json
{
  "links": { ... },
  "broadcasts": [{ ... }]
}
```

> If the request is invalid, responds with a <code>422 Unprocessable Entity</code>:

```json
{
  "errors": [{
    "code": "validation_error",
    "attribute": "subject",
    "message": "Subject is required"
  }]
}
```

Single-Email Campaigns created via the API start in the `draft` status, with no audience chosen.
[Set the audience](#set-the-audience) before you
[schedule](#schedule-a-single-email-campaign) it; to send to everyone eligible, set the filter
`[[]]`.

### HTTP Endpoint

`POST /v2/:account_id/broadcasts`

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
      <td>Required. The private name given to the Single-Email Campaign (255 characters maximum).</td>
    </tr>
    <tr>
      <td><code>subject</code></td>
      <td>Required. The email subject line. Supports Liquid templating.</td>
    </tr>
    <tr>
      <td><code>content</code></td>
      <td>Required. An <a href="#email-content">Email Content</a> object. At minimum, include an <code>html</code> key. Optionally include a <code>text</code> key for the plain text version; if omitted, the plain text version is generated from the HTML.</td>
    </tr>
    <tr>
      <td><code>preheader</code></td>
      <td>Optional. Preview text shown in email clients before the email is opened. Supports Liquid templating.</td>
    </tr>
    <tr>
      <td><code>postal_address</code></td>
      <td>Optional. A physical mailing address for CAN-SPAM compliance. Defaults to the account's postal address.</td>
    </tr>
    <tr>
      <td><code>from_name</code></td>
      <td>Optional. The name the email is sent from (255 characters maximum). Supports Liquid templating. Defaults to the account's default From name.</td>
    </tr>
    <tr>
      <td><code>from_email_address_id</code></td>
      <td>Optional. The id of a verified address in the account's <a href="#sending-addresses">sending addresses</a> to send from. Defaults to the account's default From address. See <a href="#sender">Sender</a>.</td>
    </tr>
    <tr>
      <td><code>reply_to_email_address_id</code></td>
      <td>Optional. The id of a verified, non-auto-generated address in the account's <a href="#sending-addresses">sending addresses</a> to receive replies. If omitted, replies go to the From address. See <a href="#sender">Sender</a>.</td>
    </tr>
  </tbody>
</table>

## Fetch a Single-Email Campaign

> To fetch a specific Single-Email Campaign:

```shell
curl "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID" \
  -H "Content-Type: application/json" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY:
```

```ruby
require 'drip'

client = Drip::Client.new do |c|
  c.api_key = "YOUR API KEY"
  c.account_id = "YOUR_ACCOUNT_ID"
end

broadcast_id = "BROADCAST_ID"
response = client.broadcast(broadcast_id)

if response.success?
  puts response.body
end
```

```javascript
// npm install drip-nodejs --save

const client = require('drip-nodejs')({ token: YOUR_API_KEY, accountId: YOUR_ACCOUNT_ID });
const broadcastId = "BROADCAST_ID";

client.fetchBroadcast(broadcastId)
  .then((response) => {
    // Handle `response.body`
  })
  .catch((error) => {
    // Handle errors
  });
```

> The response looks like this:

```json
# The broadcasts property is an array of one broadcast object.
{
  "links": { ... },
  "broadcasts": [{ ... }]
}
```

### HTTP Endpoint

`GET /v2/:account_id/broadcasts/:broadcast_id`

### Arguments

None.

## Update a Single-Email Campaign

> To update a Single-Email Campaign:

```shell
curl -X PATCH "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID" \
  -H "Content-Type: application/json" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY: \
  -d @- << EOF
  {
    "broadcasts": [{
      "subject": "Updated: December Newsletter!",
      "preheader": "New content inside...",
      "content": {
        "html": {
          "type": "document",
          "value": "<html><body><h1>Updated content!</h1></body></html>"
        }
      }
    }]
  }
EOF
```

```ruby
require "net/http"
require "json"

uri = URI("https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID")

request = Net::HTTP::Patch.new(uri)
request.basic_auth("YOUR_API_KEY", "")
request["User-Agent"] = "Your App Name (www.yourapp.com)"
request["Content-Type"] = "application/json"
request.body = {
  broadcasts: [{
    subject: "Updated: December Newsletter!",
    preheader: "New content inside...",
    content: {
      html: {
        type: "document",
        value: "<html><body><h1>Updated content!</h1></body></html>"
      }
    }
  }]
}.to_json

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

puts response.body
```

```javascript
const response = await fetch(
  "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID",
  {
    method: "PATCH",
    headers: {
      "Content-Type": "application/json",
      "User-Agent": "Your App Name (www.yourapp.com)",
      "Authorization": "Basic " + Buffer.from("YOUR_API_KEY:").toString("base64")
    },
    body: JSON.stringify({
      broadcasts: [{
        subject: "Updated: December Newsletter!",
        preheader: "New content inside...",
        content: {
          html: {
            type: "document",
            value: "<html><body><h1>Updated content!</h1></body></html>"
          }
        }
      }]
    })
  }
);

const body = await response.json();
```

> Responds with a <code>200 OK</code> and the updated Single-Email Campaign if successful:

```json
{
  "links": { ... },
  "broadcasts": [{ ... }]
}
```

> If the Single-Email Campaign is not a draft, responds with a <code>409 Conflict</code>:

```json
{
  "errors": [{
    "code": "conflict_error",
    "message": "Cannot update a broadcast with status 'sent'"
  }]
}
```

Only Single-Email Campaigns in the `draft` status can be updated via the API; all other
statuses are read-only. Updates are partial: only the fields you include are changed. To change
the From name, From address or Reply-To address, see [Sender](#sender).

Status, scheduling, and the audience are not updated here. Each has its own endpoint:
[Set the audience](#set-the-audience), [Schedule](#schedule-a-single-email-campaign), and
[Unschedule](#unschedule-a-single-email-campaign).

### HTTP Endpoint

`PATCH /v2/:account_id/broadcasts/:broadcast_id`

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
      <td>Optional. The private name given to the Single-Email Campaign.</td>
    </tr>
    <tr>
      <td><code>subject</code></td>
      <td>Optional. The email subject line. Supports Liquid templating.</td>
    </tr>
    <tr>
      <td><code>content</code></td>
      <td>Optional. An <a href="#email-content">Email Content</a> object with <code>html</code> and/or <code>text</code> keys.</td>
    </tr>
    <tr>
      <td><code>preheader</code></td>
      <td>Optional. Preview text shown in email clients before the email is opened. Supports Liquid templating.</td>
    </tr>
    <tr>
      <td><code>postal_address</code></td>
      <td>Optional. A physical mailing address for CAN-SPAM compliance.</td>
    </tr>
    <tr>
      <td><code>from_name</code></td>
      <td>Optional. The name the email is sent from (255 characters maximum). Supports Liquid templating.</td>
    </tr>
    <tr>
      <td><code>from_email_address_id</code></td>
      <td>Optional. The id of a verified address in the account's <a href="#sending-addresses">sending addresses</a> to send from. Send <code>null</code> or <code>""</code> to use the account's default From address. See <a href="#sender">Sender</a>.</td>
    </tr>
    <tr>
      <td><code>reply_to_email_address_id</code></td>
      <td>Optional. The id of a verified, non-auto-generated address in the account's <a href="#sending-addresses">sending addresses</a> to receive replies. Send <code>null</code> or <code>""</code> to have replies go to the From address. See <a href="#sender">Sender</a>.</td>
    </tr>
  </tbody>
</table>

## Delete a Single-Email Campaign

> To delete a Single-Email Campaign:

```shell
curl -X DELETE "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID" \
  -H "Content-Type: application/json" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY:
```

```ruby
require "net/http"

uri = URI("https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID")

request = Net::HTTP::Delete.new(uri)
request.basic_auth("YOUR_API_KEY", "")
request["User-Agent"] = "Your App Name (www.yourapp.com)"

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

puts response.body
```

```javascript
const response = await fetch(
  "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID",
  {
    method: "DELETE",
    headers: {
      "User-Agent": "Your App Name (www.yourapp.com)",
      "Authorization": "Basic " + Buffer.from("YOUR_API_KEY:").toString("base64")
    }
  }
);

const body = await response.json();
```

> Responds with a <code>200 OK</code> and the Single-Email Campaign in the <code>deleted</code> status:

```json
{
  "links": { ... },
  "broadcasts": [{ ... }]
}
```

> If the Single-Email Campaign is currently sending, responds with a <code>409 Conflict</code>:

```json
{
  "errors": [{
    "code": "conflict_error",
    "message": "Cannot delete a broadcast that is currently sending"
  }]
}
```

Deleting is a soft delete: the Single-Email Campaign transitions to the `deleted` status and
is hidden from default listings, but historical data is preserved. Single-Email Campaigns in
the `sending` status cannot be deleted.

### HTTP Endpoint

`DELETE /v2/:account_id/broadcasts/:broadcast_id`

### Arguments

None.

## Send a test email

> To send a test email for a Single-Email Campaign:

```shell
curl -X POST "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID/send_test" \
  -H "Content-Type: application/json" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY: \
  -d @- << EOF
  {
    "to_emails": ["team@yourverifieddomain.com"],
    "preview_as": "subscriber@example.com"
  }
EOF
```

```ruby
require "net/http"
require "json"

uri = URI("https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID/send_test")

request = Net::HTTP::Post.new(uri)
request.basic_auth("YOUR_API_KEY", "")
request["User-Agent"] = "Your App Name (www.yourapp.com)"
request["Content-Type"] = "application/json"
request.body = {
  to_emails: ["team@yourverifieddomain.com"],
  preview_as: "subscriber@example.com"
}.to_json

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

puts response.code
```

```javascript
const response = await fetch(
  "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID/send_test",
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "User-Agent": "Your App Name (www.yourapp.com)",
      "Authorization": "Basic " + Buffer.from("YOUR_API_KEY:").toString("base64")
    },
    body: JSON.stringify({
      to_emails: ["team@yourverifieddomain.com"],
      preview_as: "subscriber@example.com"
    })
  }
);

// 204 No Content on success
```

> Responds with a <code>204 No Content</code> if successful.

> If a recipient is not allowed, responds with a <code>422 Unprocessable Entity</code>:

```json
{
  "errors": [{
    "code": "validation_error",
    "attribute": "to_emails",
    "message": "test@unknown-domain.com is not a verified domain or active account member"
  }]
}
```

> If a rate limit is exceeded, responds with a <code>429 Too Many Requests</code> and a
> <code>Retry-After</code> header indicating when the limit resets:

```json
{
  "errors": [{
    "code": "rate_limit_error",
    "message": "Hourly test email limit exceeded. Maximum 20 requests per hour."
  }]
}
```

Sends a test email so you can preview how the Single-Email Campaign will appear to
recipients. Test emails are marked with a "[TEST]" prefix in the from name, and any
links that would trigger automations are stripped for safety. If sending is blocked
on the account (for example, during a trial), tests are only delivered to the
authenticated user.

### Recipient validation

Each recipient email address must satisfy **one** of the following requirements:

1. **Verified domain**: the email's domain is a verified sending domain in the account
   (e.g., if `example.com` is verified, `anyone@example.com` is allowed).
2. **Active account member**: the email belongs to an active member of the account.

Recipients that do not meet either requirement are rejected with a `422` validation error.

### Rate limits

Rate limits are applied per user.

<table>
  <thead>
    <tr>
      <th>Limit</th>
      <th>Window</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>5 recipients</td>
      <td>Per request</td>
    </tr>
    <tr>
      <td>20 requests</td>
      <td>Per hour</td>
    </tr>
    <tr>
      <td>40 requests</td>
      <td>Per day</td>
    </tr>
  </tbody>
</table>

### HTTP Endpoint

`POST /v2/:account_id/broadcasts/:broadcast_id/send_test`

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
      <td><code>to_emails</code></td>
      <td>Required. An array of 1 to 5 email addresses to send the test to. See recipient validation above.</td>
    </tr>
    <tr>
      <td><code>preview_as</code></td>
      <td>Optional. The email address of an existing subscriber to use for Liquid template rendering. The test email is personalized as if sent to this subscriber, using their custom fields and tags. If omitted, Liquid variables use placeholder values.</td>
    </tr>
  </tbody>
</table>

## Set the audience

> To send a Single-Email Campaign to a saved segment:

```shell
curl -X PUT "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID/audience" \
  -H "Content-Type: application/vnd.api+json" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY: \
  -d '{
        "filter": [
          [{ "type": "segments", "properties": { "operator": "in", "segment_id": "4815162" } }]
        ]
      }'
```

```ruby
require "net/http"
require "json"

uri = URI("https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID/audience")

request = Net::HTTP::Put.new(uri)
request.basic_auth("YOUR_API_KEY", "")
request["User-Agent"] = "Your App Name (www.yourapp.com)"
request["Content-Type"] = "application/vnd.api+json"
request.body = {
  filter: [
    [{ type: "segments", properties: { operator: "in", segment_id: "4815162" } }]
  ]
}.to_json

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

puts response.body
```

```javascript
const response = await fetch(
  "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID/audience",
  {
    method: "PUT",
    headers: {
      "Content-Type": "application/vnd.api+json",
      "User-Agent": "Your App Name (www.yourapp.com)",
      "Authorization": "Basic " + Buffer.from("YOUR_API_KEY:").toString("base64")
    },
    body: JSON.stringify({
      filter: [
        [{ type: "segments", properties: { operator: "in", segment_id: "4815162" } }]
      ]
    })
  }
);

const body = await response.json();
```

> Responds with a <code>200 OK</code> and the Single-Email Campaign:

```json
{
  "links": { ... },
  "broadcasts": [{ ... }]
}
```

> If a condition names a segment the account cannot use, responds with a <code>404 Not Found</code>:

```json
{
  "errors": [{
    "code": "not_found_error",
    "attribute": "/filter/0/0/properties/segment_id",
    "message": "No active segment with id '4815162' was found on this account"
  }]
}
```

> If the filter is malformed, responds with a <code>422 Unprocessable Entity</code>, naming every problem at once:

```json
{
  "errors": [{
    "code": "unknown_operator",
    "attribute": "/filter/0/0/properties/operator",
    "message": "Unknown operator 'within' for condition type 'segments'. Valid operators: in, not_in"
  }]
}
```

> To combine condition types, for example people tagged "VIP" on the gold plan who have not
> opened any of their last 5 emails:

```json
{
  "filter": [
    [
      { "type": "tags", "properties": { "operator": "include", "value": "VIP" } },
      { "type": "custom_fields", "properties": { "operator": "equals", "identifier": "plan", "value": "gold" } },
      { "type": "emails_inactive", "properties": { "unopened_email_count": "5" } }
    ]
  ]
}
```

> If the campaign already has an audience and `confirm=true` was not sent, responds with a <code>409 Conflict</code>:

```json
{
  "errors": [{
    "code": "confirmation_required",
    "attribute": "confirm",
    "message": "This broadcast has a filter audience (People who are in the \"VIP customers\" segment) that will be replaced and cannot be recovered. Retry with confirm=true to proceed."
  }]
}
```

Replaces who the Single-Email Campaign goes to. Only a `draft` campaign's audience can be
changed; anything else responds with a `409 Conflict`.

A `filter` is a list of AND-sets, combined with OR. Everything inside one inner list has to be
true of a person, and a person matching any inner list is included. So
`[[A, B], [C]]` means "(A and B) or C".

`[[]]` means everyone eligible to receive it, and is how you clear an audience. An empty
filter, `[]`, is rejected. Both levels are required even for one condition, so a single rule
is `[[{...}]]`; `[{...}]` is rejected rather than wrapped for you. An empty inner list is
allowed only as the whole filter `[[]]`. A filter takes at most 10 AND-sets of at most 10
conditions each.

These condition types are available, each described under
[Audience conditions](#audience-conditions): `segments`, `tags`, `campaigns`,
`broadcast_emails`, `custom_fields`, `date_subscribed`, `lead_score`, `emails_inactive` and
`days_inactive`. A condition is written exactly as the Drip app's segment builder stores it. Any
other type is rejected with a `422` naming it. More types will follow.

Values are refused rather than reinterpreted. A rule Drip would read as "everyone" when sending,
or would read differently than it is written, such as a blank tag, an empty list or a
malformed date, is rejected with a `422` naming the key and the shape that would be accepted.

Replacing an audience requires `confirm=true` whenever the current audience is anything other
than everyone, because what is being replaced cannot be recovered through the API. Read the
audience first if you need to keep it.

Every problem with a filter is reported in a single response. Each error's `attribute` is a
JSON Pointer to the condition that caused it, such as `/filter/0/1/properties/value` for the
second condition of the first AND-set, so you can fix a request once rather than once per round
trip. The exception is a condition whose type or operator is unknown: nothing else about it can
be checked, so that is the only error reported for it.

A malformed filter is a `422`; a filter naming a segment, campaign or broadcast the account
cannot use is a `404`. The two never share a response.

| Code | Status | Means |
|------|--------|-------|
| `missing_property` | 422 | `filter`, a condition's `properties`, or a required key is missing or blank. |
| `invalid_value` | 422 | A value has the wrong shape, a condition sits directly in the outer list, or the filter is past its size limits. |
| `empty_condition_set` | 422 | `[]`, or an empty AND-set inside a larger filter. |
| `nesting_too_deep` | 422 | A list where a condition was expected: a filter is exactly two levels deep. |
| `unknown_condition_type` | 422 | A `type` this API does not take. |
| `unknown_operator` | 422 | An operator its type does not have. The message lists the valid ones. |
| `unknown_property` | 422 | A key its condition does not take. |
| `not_found_error` | 404 | A segment, campaign or broadcast that does not exist on this account, or cannot be used. |

An audience set here appears in the Drip app as the campaign's recipients, the same as one
chosen there.

### HTTP Endpoint

`PUT /v2/:account_id/broadcasts/:broadcast_id/audience`

### Arguments

| Argument | Description |
|----------|-------------|
| filter | Required. A list of AND-sets of conditions. Send `[[]]` for everyone. |
| confirm | Optional. Set to `true` to acknowledge that the current audience will be replaced. Required whenever the current audience is anything other than everyone. |

## Fetch the audience

> To read a Single-Email Campaign's audience:

```shell
curl "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID/audience" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY:
```

```ruby
require "net/http"

uri = URI("https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID/audience")

request = Net::HTTP::Get.new(uri)
request.basic_auth("YOUR_API_KEY", "")
request["User-Agent"] = "Your App Name (www.yourapp.com)"

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

puts response.body
```

```javascript
const response = await fetch(
  "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID/audience",
  {
    headers: {
      "User-Agent": "Your App Name (www.yourapp.com)",
      "Authorization": "Basic " + Buffer.from("YOUR_API_KEY:").toString("base64")
    }
  }
);

const body = await response.json();
```

> Responds with a <code>200 OK</code>:

```json
{
  "audience": {
    "filter": [
      [{ "type": "segments", "properties": { "operator": "in", "segment_id": "4815162" } }]
    ]
  }
}
```

> When the audience uses rules this API cannot yet express:

```json
{
  "audience": {
    "message": "This filter includes unsupported criteria and cannot be returned as a filter.",
    "summary": "People who have a lifetime value greater than 100",
    "unsupported_types": ["lifetime_value"]
  }
}
```

`filter` comes back in the same shape it is set in, so reading an audience and writing it
straight back changes nothing.

A draft whose audience has never been set also reads as `[[]]`, and its `derived.audience` says
`All people`, but it is not ready to send:
[scheduling](#schedule-a-single-email-campaign) it responds with a `409 Conflict` until you
[set the audience](#set-the-audience), even to `[[]]`.

`filter` is present only when writing it again would be accepted. An audience built in the
Drip app with a rule that has no form here yet, such as lifetime value or order activity,
comes back described instead: `summary` is plain-English display text, and
`unsupported_types` names the condition types in the way. The same happens to an audience past
the size limits, or holding a value this API would refuse; `unsupported_types` is then left out
when every type in it is available.

A present `filter` is not a promise that the segments, campaigns and broadcasts it names still
exist. That is not checked on read, so an audience naming one deleted since it was set reads
back intact and responds with a `404 Not Found` when written again.

### HTTP Endpoint

`GET /v2/:account_id/broadcasts/:broadcast_id/audience`

### Arguments

None.

## Audience conditions

> A condition is a `type` and a `properties` object:

```json
{ "type": "tags", "properties": { "operator": "include", "value": "VIP" } }
```

Each condition in a [filter](#set-the-audience) is one rule about a person: a `type`, and a
`properties` object holding the operator and the values that operator needs. Nothing else
belongs at the top level of a condition, and a key its type does not take is rejected with a
`422` naming it.

Write ids and numbers as strings, such as `"4815162"` and `"30"`. This is how the Drip app
stores the condition, so a filter read from [Fetch the audience](#fetch-the-audience) can be
written back unchanged.

### Segment conditions

> People in the "VIP customers" segment who are not in the "Unengaged" segment:

```json
[[
  { "type": "segments", "properties": { "operator": "in", "segment_id": "4815162" } },
  { "type": "segments", "properties": { "operator": "not_in", "segment_id": "2342108" } }
]]
```

Whether the person is in a saved segment.

| Operator | Means |
|----------|-------|
| `in` | in the segment |
| `not_in` | not in the segment |

`segment_id` is the `id` from [List all segments](#list-all-segments), and must be an active,
permanent segment on this account; anything else responds with a `404`. It takes one id, never a
list: `["4815162"]` is rejected. For several segments, use one condition each. Two in the same
AND-set mean "in both"; two in separate AND-sets mean "in either".

### Tag conditions

> People tagged with either "VIP" or "Wholesale":

```json
[[
  { "type": "tags", "properties": { "operator": "include_any", "value": ["VIP", "Wholesale"] } }
]]
```

Whether the person has a tag, by name, as
[List all tags used in an account](#list-all-tags-used-in-an-account) returns it. Matching ignores case and repeated spaces, so `"VIP"`
and `" vip "` are the same tag. A tag does not need to exist on the account yet: one no person
has matches no one, or, negated, everyone.

| Operator | `value` | Means |
|----------|---------|-------|
| `include` | one tag | has the tag |
| `not_include` | one tag | does not have the tag |
| `contains` | text | has a tag whose name contains the text |
| `include_any` | a list of tags | has at least one of them |
| `include_all` | a list of tags | has every one of them |
| `not_include_any` | a list of tags | has none of them |
| `not_include_all` | a list of tags | is missing at least one of them |
| `no_tags` | omitted, or `""` | has no tags at all |

A blank tag, an empty list, or a blank entry in a list is rejected, because each can quietly
change who the campaign reaches. Sending a list to `include`, `not_include` or `contains` is rejected
too.

### Email Series Campaign conditions

> People currently subscribed to an Email Series Campaign:

```json
[[
  { "type": "campaigns", "properties": { "operator": "subscribed_to", "campaign_id": "123456789", "campaign_ids": [] } }
]]
```

> People subscribed to at least one of two:

```json
[[
  { "type": "campaigns", "properties": { "operator": "subscribed_to_any", "campaign_id": "", "campaign_ids": ["123456789", "987654321"] } }
]]
```

Whether the person is, was, or never was in an
[Email Series Campaign](#list-all-email-series-campaigns), by its `id`. The type is
`campaigns`.

| Operator | Means |
|----------|-------|
| `subscribed_to` | currently subscribed |
| `not_subscribed_to` | not currently subscribed |
| `has_completed` | finished it |
| `has_not_completed` | has not finished it |
| `never_subscribed_to` | never subscribed |
| `removed_from` | removed from it |
| `unsubscribed_from` | unsubscribed from it |
| `subscribed_to_any` | subscribed to at least one of `campaign_ids` |

Both `campaign_id` and `campaign_ids` are required, as the Drip app writes them. Every operator
but `subscribed_to_any` takes one id in `campaign_id`, with `campaign_ids: []`.
`subscribed_to_any` takes a non-empty list in `campaign_ids`, with `campaign_id: ""`. A campaign
that has been deleted, or belongs to another account, responds with a `404`.

### Single-Email Campaign activity

> People who opened a Single-Email Campaign:

```json
[[
  { "type": "broadcast_emails", "properties": { "operator": "opened", "broadcast_id": "123456789" } }
]]
```

What the person did with one [Single-Email Campaign](#list-all-single-email-campaigns), by its
`id`. The type is `broadcast_emails`.

| Operator | Means |
|----------|-------|
| `received` / `not_received` | received it, or not |
| `opened` / `not_opened` | opened it, or not |
| `clicked` / `not_clicked` | clicked a link in it, or not |
| `failed_to_send` | it could not be sent to them |

A campaign that has been deleted, or belongs to another account, responds with a `404`.

### Custom field conditions

> People whose `plan` field is "gold" or "platinum":

```json
[[
  { "type": "custom_fields", "properties": { "operator": "equals_any", "identifier": "plan", "value": ["gold", "platinum"] } }
]]
```

> People with any value for `birthday`:

```json
[[
  { "type": "custom_fields", "properties": { "operator": "is_set", "identifier": "birthday", "value": "" } }
]]
```

A custom field's value. `identifier` is the field's identifier, as
[List all custom field identifiers](#list-all-custom-field-identifiers-used-in-an-account)
returns it: letters, numbers and underscores, at most 255 characters. The field does not need
to exist yet.

| Operator | `value` |
|----------|---------|
| `equals`, `not_equals`, `contains`, `not_contain` | a non-blank string |
| `equals_any` | a non-empty list of non-blank strings |
| `greater_than`, `greater_than_or_equal_to`, `less_than`, `less_than_or_equal_to` | a number as a string, such as `"10"` or `"-2.5"`. Thousands commas are ignored, so `"1,000"` is 1000. |
| `is_set`, `not_set` | omitted, or `""`. These ask whether the person has any value for the field. |

`value` may use Liquid, which renders when the campaign sends, with only `now` in scope, such
as `{{ now | date: "%Y-%m-%d" }}`. Person and account variables render blank, and a value that
renders blank is rejected.

### Date subscribed

> People who subscribed in the last 30 days:

```json
[[
  { "type": "date_subscribed", "properties": { "operator": "in_the_last", "interval": "30", "units": "days" } }
]]
```

> People who subscribed before March 1, 2026, Chicago time:

```json
[[
  { "type": "date_subscribed", "properties": { "operator": "is_before", "date": "2026-03-01", "time_zone": "America/Chicago" } }
]]
```

When the person subscribed.

| Operator | Properties |
|----------|------------|
| `is_before`, `is_after` | `date`, as `YYYY-MM-DD`, and `time_zone`, an IANA name such as `"America/Chicago"`, or `""` for UTC. Both are required. |
| `in_the_last`, `not_in_the_last` | `interval`, a whole number from 1 as a string, and `units`: `minutes`, `hours` or `days`. |

### Lead score

> People with a lead score above 50:

```json
[[
  { "type": "lead_score", "properties": { "operator": "greater_than", "value": "50" } }
]]
```

| Operator | `value` |
|----------|---------|
| `greater_than`, `less_than` | a whole number from 0, as a string |
| `is_potential_lead`, `not_potential_lead` | `"0"`, as the Drip app writes it. These ask whether the person is a prospect. |

### Email inactivity

> People who have not opened or clicked any of their last 5 emails:

```json
[[
  { "type": "emails_inactive", "properties": { "unopened_email_count": "5" } }
]]
```

> People sent an email in the last 30 days who opened or clicked none of them:

```json
[[
  { "type": "days_inactive", "properties": { "days_inactive": "30" } }
]]
```

Two types, neither with an operator:

| Type | Property | Means |
|------|----------|-------|
| `emails_inactive` | `unopened_email_count`, 1 to 20, as a string | has not opened or clicked any of their last that many emails |
| `days_inactive` | `days_inactive`, 1 or more, as a string | received an email in the last that many days, and opened or clicked none |

## Schedule a Single-Email Campaign

> To send a Single-Email Campaign at 9:00 in each person's own time zone:

```shell
curl -X POST "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID/schedule" \
  -H "Content-Type: application/vnd.api+json" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY: \
  -d '{
        "send_at": "2026-11-01T09:00:00Z",
        "localize_sending_time": true
      }'
```

```ruby
require "net/http"
require "json"

uri = URI("https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID/schedule")

request = Net::HTTP::Post.new(uri)
request.basic_auth("YOUR_API_KEY", "")
request["User-Agent"] = "Your App Name (www.yourapp.com)"
request["Content-Type"] = "application/vnd.api+json"
request.body = {
  send_at: "2026-11-01T09:00:00Z",
  localize_sending_time: true
}.to_json

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

puts response.body
```

```javascript
const response = await fetch(
  "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID/schedule",
  {
    method: "POST",
    headers: {
      "Content-Type": "application/vnd.api+json",
      "User-Agent": "Your App Name (www.yourapp.com)",
      "Authorization": "Basic " + Buffer.from("YOUR_API_KEY:").toString("base64")
    },
    body: JSON.stringify({
      send_at: "2026-11-01T09:00:00Z",
      localize_sending_time: true
    })
  }
);

const body = await response.json();
```

> Responds with a <code>200 OK</code> and the Single-Email Campaign in the <code>scheduled</code> status:

```json
{
  "links": { ... },
  "broadcasts": [{ ... }]
}
```

> If the request is malformed, responds with a <code>422 Unprocessable Entity</code>, naming every problem at once:

```json
{
  "errors": [{
    "code": "validation_error",
    "attribute": "localize_sending_time",
    "message": "localize_sending_time is required with send_at: false sends at the instant given, true sends at that wall clock in each person's own zone."
  }]
}
```

> If the campaign cannot be scheduled in its current state, responds with a <code>409 Conflict</code>:

```json
{
  "errors": [{
    "code": "conflict_error",
    "message": "This broadcast is already scheduled. Unschedule it first to change when it sends."
  }]
}
```

Sets a draft Single-Email Campaign to send. There are three ways to say when, and
`localize_sending_time` is required alongside `send_at` rather than defaulting, because the two
readings of the same timestamp differ by hours for most people:

<table>
  <thead>
    <tr>
      <th>Request</th>
      <th>Sends</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>send_at</code>, <code>localize_sending_time: false</code></td>
      <td>At the instant given, honoring its offset.</td>
    </tr>
    <tr>
      <td><code>send_at</code>, <code>localize_sending_time: true</code></td>
      <td>At that time of day in each person's own time zone.</td>
    </tr>
    <tr>
      <td><code>send_at</code> with an offset, <code>localize_sending_time: true</code></td>
      <td>The same: the offset is dropped and only the time of day is used.</td>
    </tr>
  </tbody>
</table>

So `2026-11-01T09:00:00-05:00` with `localize_sending_time: true` reaches everyone at 9:00 their
own time, not at 14:00 UTC. People with no time zone on record receive a localized send at that
time of day in UTC.

To send now, pass `send_immediately: true` instead of `send_at`. Send exactly one of the two,
and do not combine `send_immediately` with `localize_sending_time`.

A `send_at` must be at least five minutes away, or at least 14 hours and five minutes away when
localized, so that every time zone can still be reached. Localized sending cannot be used with a split test
whose pool is less than 100%.

Only a `draft` can be scheduled. To change when a scheduled campaign sends, unschedule it first,
then schedule it again. A campaign that is already scheduled, sending, or sent, or whose account
cannot send right now, responds with a `409 Conflict` that says which.

The audience has to be chosen first, the same as the Drip app's recipients step. A draft whose
audience was never set responds with a `409 Conflict` asking for one; to send to everyone
eligible, [set the audience](#set-the-audience) to `[[]]`. A draft built in the Drip app with
its recipients chosen schedules as it is. Read `derived.audience` first to confirm who it goes
to.

With `auto_resend`, a second copy goes to people who did not open the first, `resend_delay`
whole days later.

### HTTP Endpoint

`POST /v2/:account_id/broadcasts/:broadcast_id/schedule`

### Arguments

| Argument | Description |
|----------|-------------|
| send_at | An ISO 8601 timestamp, such as `2026-11-01T09:00:00Z`. Required unless `send_immediately` is `true`. |
| localize_sending_time | Required with `send_at`. `false` sends at the instant given; `true` sends at that time of day in each person's own time zone. |
| send_immediately | Optional. Set to `true` to send now instead of at `send_at`. Defaults to `false`. |
| auto_resend | Optional. Set to `true` to send a second copy to people who did not open the first. Defaults to `false`. |
| resend_subject | Optional. The subject for the resend. Defaults to the campaign's own subject. |
| resend_delay | Required when `auto_resend` is `true`. Whole days to wait before the resend, at least `1`. |

## Unschedule a Single-Email Campaign

> To return a scheduled Single-Email Campaign to draft:

```shell
curl -X POST "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID/unschedule" \
  -H "Content-Type: application/json" \
  -H 'User-Agent: Your App Name (www.yourapp.com)' \
  -u YOUR_API_KEY:
```

```ruby
require "net/http"

uri = URI("https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID/unschedule")

request = Net::HTTP::Post.new(uri)
request.basic_auth("YOUR_API_KEY", "")
request["User-Agent"] = "Your App Name (www.yourapp.com)"

response = Net::HTTP.start(uri.hostname, uri.port, use_ssl: true) do |http|
  http.request(request)
end

puts response.body
```

```javascript
const response = await fetch(
  "https://api.getdrip.com/v2/YOUR_ACCOUNT_ID/broadcasts/BROADCAST_ID/unschedule",
  {
    method: "POST",
    headers: {
      "User-Agent": "Your App Name (www.yourapp.com)",
      "Authorization": "Basic " + Buffer.from("YOUR_API_KEY:").toString("base64")
    }
  }
);

const body = await response.json();
```

> Responds with a <code>200 OK</code> and the Single-Email Campaign in the <code>draft</code> status:

```json
{
  "links": { ... },
  "broadcasts": [{ ... }]
}
```

> If the Single-Email Campaign has already sent, responds with a <code>409 Conflict</code>:

```json
{
  "errors": [{
    "code": "conflict_error",
    "message": "Cannot unschedule a broadcast with status 'sent'"
  }]
}
```

Takes a scheduled Single-Email Campaign back to `draft` so it will not send. The scheduled
send time is not preserved, so scheduling it again means setting the time again.

Calling this on a campaign that is already a draft succeeds and changes nothing, so a retried
call is safe. A campaign that is sending or has sent cannot be unscheduled.

### HTTP Endpoint

`POST /v2/:account_id/broadcasts/:broadcast_id/unschedule`

### Arguments

None.
