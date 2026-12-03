# WordPress

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `wordpress`
**Upstream base URL:** `public-api.wordpress.com` (WordPress.com), or the site's own host (self-hosted WordPress)

The `wordpress` app has two connection methods, chosen by where the site runs:

| Site | Method | Create | Calls |
| --- | --- | --- | --- |
| Hosted on **WordPress.com** (`*.wordpress.com`, or a custom domain on a WordPress.com plan) | `OAUTH2` (the default) | `maton connection create wordpress` | WordPress.com REST API: `/wordpress/rest/v1.1/...` and `/wordpress/wp/v2/sites/{site}/...` |
| **Self-hosted**: WordPress installed on the user's own server or a hosting provider (WP Engine, Kinsta, SiteGround, Bluehost, a VPS) | `BASIC` (username + Application Password) | `maton connection create wordpress --method BASIC` | The site's own REST API: `/wordpress/wp-json/...` |

`BASIC` always means a self-hosted site; in the Maton console the two methods show as **OAuth 2 (WordPress.com)** and **Basic (Self-Hosted)**. Check a connection's `method` (`maton connection list wordpress`) before calling: the two methods take different paths, and a WordPress.com path sent to a self-hosted connection, or the reverse, fails. The sections below up to [Self-Hosted WordPress](#self-hosted-wordpress) are the WordPress.com API.

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `public-api.wordpress.com/rest/v1.1/me/settings`
- Gateway: `api.maton.ai/wordpress/rest/v1.1/me/settings`
- Upstream (self-hosted): `blog.example.com/wp-json/wp/v2/posts`
- Gateway (self-hosted): `api.maton.ai/wordpress/wp-json/wp/v2/posts`

**Important:** WordPress.com uses REST API v1.1. Site-specific endpoints use `/sites/{site_id_or_domain}/{resource}`. Sites can be identified by:
- Numeric site ID (e.g., `252505333`)
- Domain name (e.g., `myblog.wordpress.com`)

### Sites API

#### Get Site Information

```bash
maton api '/wordpress/rest/v1.1/sites/{site_id_or_domain}'
```

**Note:** `{site_id_or_domain}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "ID": 252505333,
  "name": "My Blog",
  "description": "Just another WordPress.com site",
  "URL": "https://myblog.wordpress.com",
  "capabilities": {
    "edit_pages": true,
    "edit_posts": true,
    "edit_others_posts": true,
    "delete_posts": true
  }
}
```

The site identifier can be either:
- Numeric site ID (e.g., `252505333`)
- Domain name (e.g., `myblog.wordpress.com` or `en.blog.wordpress.com`)

#### Get Site Embeds

```bash
maton api '/wordpress/rest/v1.1/sites/{site}/embeds'
```

**Note:** `{site}` stands for a real value; fill it in before sending the request.

Returns available embed handlers for the site.

#### Get Available Shortcodes

```bash
maton api '/wordpress/rest/v1.1/sites/{site}/shortcodes'
```

**Note:** `{site}` stands for a real value; fill it in before sending the request.

Returns shortcodes available on the site.

### Posts API

#### List Posts

```bash
maton api '/wordpress/rest/v1.1/sites/{site}/posts'
```

**Note:** `{site}` stands for a real value; fill it in before sending the request.

**Query parameters:**
- `number` - Number of posts to return (default: 20, max: 100)
- `offset` - Offset for pagination
- `page` - Page number
- `page_handle` - Cursor for pagination (from response `meta.next_page`)
- `order` - Sort order: `DESC` or `ASC`
- `order_by` - Sort field: `date`, `modified`, `title`, `comment_count`, `ID`
- `status` - Post status: `publish`, `draft`, `pending`, `private`, `future`, `trash`, `any`
- `type` - Post type: `post`, `page`, `any`
- `search` - Search term
- `category` - Category slug
- `tag` - Tag slug
- `author` - Author ID
- `fields` - Comma-separated list of fields to return

**Response:**

```json
{
  "found": 150,
  "posts": [
    {
      "ID": 83587,
      "site_ID": 3584907,
      "author": {
        "ID": 257479511,
        "login": "username",
        "name": "John Doe"
      },
      "date": "2026-02-09T15:00:00+00:00",
      "modified": "2026-02-09T16:30:00+00:00",
      "title": "My Post Title",
      "excerpt": "<p>Post excerpt...</p>",
      "content": "<p>Full post content...</p>",
      "slug": "my-post-title",
      "status": "publish",
      "type": "post",
      "categories": {...},
      "tags": {...}
    }
  ],
  "meta": {
    "next_page": "value=2026-02-09T15%3A00%3A00%2B00%3A00&id=83587"
  }
}
```

#### Get Post

```bash
maton api '/wordpress/rest/v1.1/sites/{site}/posts/{post_id}'
```

**Note:** `{site}` and `{post_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{
  "ID": 83587,
  "site_ID": 3584907,
  "author": {...},
  "date": "2026-02-09T15:00:00+00:00",
  "title": "My Post Title",
  "content": "<p>Full post content...</p>",
  "slug": "my-post-title",
  "status": "publish",
  "type": "post",
  "categories": {
    "news": {
      "ID": 123,
      "name": "News",
      "slug": "news"
    }
  },
  "tags": {
    "featured": {
      "ID": 456,
      "name": "Featured",
      "slug": "featured"
    }
  }
}
```

#### Create Post

```bash
maton api -X POST '/wordpress/rest/v1.1/sites/{site}/posts/new' -H 'Content-Type: application/json' --input - <<'JSON'
{
  "title": "New Post Title",
  "content": "<p>Post content here...</p>",
  "status": "draft",
  "categories": "news, updates",
  "tags": "featured, important"
}
JSON
```

**Note:** `{site}` stands for a real value; fill it in before sending the request.

**Request body:**
- `title` - Post title (required)
- `content` - Post content (HTML)
- `excerpt` - Post excerpt
- `status` - `publish`, `draft`, `pending`, `private`, `future`
- `date` - Post date (ISO 8601)
- `categories` - Comma-separated category names or slugs
- `tags` - Comma-separated tag names or slugs
- `format` - Post format: `standard`, `aside`, `chat`, `gallery`, `link`, `image`, `quote`, `status`, `video`, `audio`
- `slug` - URL slug
- `featured_image` - Featured image attachment ID
- `sticky` - Whether post is sticky (boolean)
- `password` - Password to protect post

**Response:**
```json
{
  "ID": 123,
  "site_ID": 252505333,
  "title": "New Post Title",
  "status": "draft",
  "date": "2026-02-10T09:50:35+00:00"
}
```

#### Update Post

```bash
maton api -X POST '/wordpress/rest/v1.1/sites/{site}/posts/{post_id}' -H 'Content-Type: application/json' --input - <<'JSON'
{
  "title": "Updated Title",
  "content": "<p>Updated content...</p>"
}
JSON
```

**Note:** `{site}` and `{post_id}` stand for real values; fill each of them in before sending the request.

Uses the same parameters as Create Post.

#### Delete Post

```bash
maton api -X POST /wordpress/rest/v1.1/sites/{site}/posts/{post_id}/delete
```

**Note:** `{site}` and `{post_id}` stand for real values; fill each of them in before sending the request.

Moves post to trash. Returns the deleted post with `status: "trash"`.

#### Check Reblog Status

```bash
maton api '/wordpress/rest/v1.1/sites/{site}/posts/{post_id}/reblogs/mine'
```

**Note:** `{site}` and `{post_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{
  "can_reblog": true,
  "can_user_reblog": true,
  "is_reblogged": false
}
```

### Pages API

#### List Pages

```bash
maton api '/wordpress/rest/v1.1/sites/{site}/posts?type=page'
```

**Note:** `{site}` stands for a real value; fill it in before sending the request.

#### Create Page

```bash
maton api -X POST '/wordpress/rest/v1.1/sites/{site}/posts/new?type=page' -H 'Content-Type: application/json' --input - <<'JSON'
{
  "title": "About Us",
  "content": "<p>About page content...</p>",
  "status": "publish"
}
JSON
```

**Note:** `{site}` stands for a real value; fill it in before sending the request.

#### Get Page Dropdown List

```bash
maton api '/wordpress/rest/v1.1/sites/{site}/dropdown-pages/'
```

**Note:** `{site}` stands for a real value; fill it in before sending the request.

Returns a simplified list of pages for dropdowns/menus.

#### Get Page Templates

```bash
maton api '/wordpress/rest/v1.1/sites/{site}/page-templates'
```

**Note:** `{site}` stands for a real value; fill it in before sending the request.

Returns available page templates for the site's theme.

### Post Likes API

#### Get Post Likes

```bash
maton api '/wordpress/rest/v1.1/sites/{site}/posts/{post_id}/likes'
```

**Note:** `{site}` and `{post_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{
  "found": 99,
  "i_like": false,
  "can_like": true,
  "site_ID": 3584907,
  "post_ID": 83587,
  "likes": [...]
}
```

#### Like Post

```bash
maton api -X POST '/wordpress/rest/v1.1/sites/{site}/posts/{post_id}/likes/new'
```

**Note:** `{site}` and `{post_id}` stand for real values; fill each of them in before sending the request.

#### Unlike Post

```bash
maton api -X POST /wordpress/rest/v1.1/sites/{site}/posts/{post_id}/likes/mine/delete
```

**Note:** `{site}` and `{post_id}` stand for real values; fill each of them in before sending the request.

### Post Types API

#### List Post Types

```bash
maton api '/wordpress/rest/v1.1/sites/{site}/post-types'
```

**Note:** `{site}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "found": 3,
  "post_types": {
    "post": {
      "name": "post",
      "label": "Posts",
      "labels": {...}
    },
    "page": {
      "name": "page",
      "label": "Pages",
      "labels": {...}
    }
  }
}
```

### Post Counts API

#### Get Post Counts

```bash
maton api '/wordpress/rest/v1.1/sites/{site}/post-counts/{post_type}'
```

**Note:** `{site}` and `{post_type}` stand for real values; fill each of them in before sending the request.

**Example:** `/sites/{site}/post-counts/post` or `/sites/{site}/post-counts/page`

**Response:**
```json
{
  "counts": {
    "all": {"count": 150},
    "publish": {"count": 120},
    "draft": {"count": 25},
    "trash": {"count": 5}
  }
}
```

### Users API

#### List Site Users

```bash
maton api '/wordpress/rest/v1.1/sites/{site}/users'
```

**Note:** `{site}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "found": 3,
  "users": [
    {
      "ID": 277004271,
      "login": "username",
      "name": "John Doe",
      "email": "john@example.com",
      "roles": ["administrator"]
    }
  ]
}
```

### User Settings API

#### Get My Settings

```bash
maton api '/wordpress/rest/v1.1/me/settings'
```

**Response:**
```json
{
  "enable_translator": true,
  "surprise_me": false,
  "holidaysnow": false,
  "user_login": "username"
}
```

#### Update My Settings

```bash
maton api -X POST '/wordpress/rest/v1.1/me/settings/' \
  -H 'Content-Type: application/json' \
  --input - <<'EOF'
{
  "enable_translator": false
}
EOF
```

#### Get User's Liked Posts

```bash
maton api '/wordpress/rest/v1.1/me/likes'
```

**Response:**
```json
{
  "found": 10,
  "likes": [
    {
      "ID": 83587,
      "site_ID": 3584907,
      "title": "Liked Post Title"
    }
  ]
}
```

### Pagination

WordPress.com uses cursor-based pagination with `page_handle`:

```bash
maton api '/wordpress/rest/v1.1/sites/{site}/posts?number=20'
# Response includes "meta": {"next_page": "..."}

maton api '/wordpress/rest/v1.1/sites/{site}/posts?number=20&page_handle={next_page}'
```

**Note:** `{site}` and `{next_page}` stand for real values; fill each of them in before sending the request.

Alternatively, use `offset` for simple pagination.

### Self-Hosted WordPress

A `BASIC` connection calls a self-hosted site's own REST API (the WordPress core `wp/v2` routes and any routes its plugins add) as the WordPress user whose Application Password it holds. The site must run WordPress 5.6 or later, use HTTPS, and be reachable on the public internet (port 443): Maton refuses hosts that resolve to private, loopback or reserved addresses.

The connection holds:

- **Site domain**: the site's hostname only, such as `blog.example.com` (no `https://`, path or port).
- **Site path** (optional): for a site in a multisite subdirectory, such as `site2` for `example.com/site2`.
- **Username**: the username, or the account's email address, of the WordPress user the password belongs to.
- **Application Password**: created in the site's admin under **Users → Profile → Application Passwords** (enter a name, then **Add Application Password**; older WordPress versions label it **Add New Application Password**). It is shown once, as groups of four characters; the spaces don't matter. It is not the user's login password, and revoking it in the same place ends the connection's access.

The connection's metadata holds the `site_url` and the user's `user_id`, `username`, `name`, `email` and `roles`, read from `wp/v2/users/me`. What the connection may do follows that user's role: an Administrator can manage settings, users and plugins; an Editor publishes and edits anyone's posts; an Author only their own; a Contributor writes drafts.

Paths start with `wp-json/`, and everything after it is the REST route: `/wordpress/wp-json/wp/v2/posts`. The gateway sends the route as `?rest_route=`, so calls work whether or not the site has pretty permalinks. Only the REST API is reachable: `xmlrpc.php`, `wp-login.php`, `wp-admin/` and other paths return `400`.

#### Get the Current User

```bash
maton api '/wordpress/wp-json/wp/v2/users/me?context=edit&_fields=id,username,name,email,roles'
```

**Response:**
```json
{"id": 1, "username": "admin", "name": "Alex Kim", "email": "alex@example.com", "roles": ["administrator"]}
```

#### Discover the Site's Routes

```bash
maton api '/wordpress/wp-json/'
```

Returns the site's `name`, `url`, `namespaces` (such as `wp/v2`, and `wc/v3` when WooCommerce is installed) and every route with its methods and arguments.

#### List Posts

```bash
maton api '/wordpress/wp-json/wp/v2/posts?per_page=10&status=publish&search=launch&_fields=id,date,status,title,link'
```

**Response:**
```json
[
  {"id": 42, "date": "2026-11-28T09:15:00", "status": "publish", "link": "https://blog.example.com/product-launch/", "title": {"rendered": "Product launch"}}
]
```

**Query parameters:** `per_page` (up to 100), `page`, `search`, `status` (`publish`, `draft`, `pending`, `private`, `future`; anything but `publish` needs a user who can edit posts), `author`, `categories`, `tags`, `after`, `before`, `orderby`, `order`, `_fields` (only these fields), `context` (`view`, or `edit` for raw content).

#### Create a Post

```bash
maton api '/wordpress/wp-json/wp/v2/posts' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"title": "Product launch", "content": "<p>We're live.</p>", "status": "draft", "categories": [3], "tags": [7]}
JSON
```

**Response (201):**
```json
{"id": 43, "status": "draft", "link": "https://blog.example.com/?p=43", "title": {"raw": "Product launch", "rendered": "Product launch"}}
```

`status` `publish` publishes at once and `future` with a `date` schedules it; create drafts unless the user asked to publish. `categories` and `tags` take IDs.

#### Update, Trash or Delete a Post

```bash
maton api '/wordpress/wp-json/wp/v2/posts/43' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"title": "Product launch (updated)", "excerpt": "Now available."}
JSON
maton api '/wordpress/wp-json/wp/v2/posts/43' -X DELETE
maton api '/wordpress/wp-json/wp/v2/posts/43?force=true' -X DELETE
```

Updates take `POST`, `PUT` or `PATCH`. `DELETE` moves the post to the trash; `?force=true` deletes it permanently.

#### Pages, Categories, Tags, Comments

```bash
maton api '/wordpress/wp-json/wp/v2/pages?per_page=20&_fields=id,title,status,parent'
maton api '/wordpress/wp-json/wp/v2/categories?per_page=100&_fields=id,name,slug,count'
maton api '/wordpress/wp-json/wp/v2/tags' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "Launch"}
JSON
maton api '/wordpress/wp-json/wp/v2/comments?post=42&status=approve'
```

Pages, categories, tags and comments follow the same pattern as posts: list and create on the collection, read, update and `DELETE` on `.../{id}`. Categories and tags have no trash, so deleting them needs `?force=true`; a comment goes to the trash without it.

#### Upload Media

```bash
maton api '/wordpress/wp-json/wp/v2/media' -X POST -H 'Content-Type: image/png' -H 'Content-Disposition: attachment; filename=launch.png' --input launch.png
```

Send the file's bytes as the body, with its content type and a `Content-Disposition` filename. The response's `id` is what posts take as `featured_media`, and `source_url` is the file's public URL.

#### Users, Settings, Plugins

```bash
maton api '/wordpress/wp-json/wp/v2/users?per_page=20&_fields=id,name,slug'
maton api '/wordpress/wp-json/wp/v2/settings'
maton api '/wordpress/wp-json/wp/v2/plugins?_fields=plugin,name,status,version'
```

Settings (site title, tagline, timezone, front page) and plugins need an Administrator. Activating, deactivating or deleting a plugin (`POST` or `DELETE` on `wp/v2/plugins/{plugin}`) changes the live site.

#### Pagination

`page` and `per_page` (up to 100). The response headers `X-WP-Total` and `X-WP-TotalPages` hold the totals (`maton api -i` shows them); a `page` past the last returns `400` `rest_post_invalid_page_number`.

#### Self-Hosted Notes

- **Errors** are JSON with `code`, `message` and `data.status`: `401` `rest_not_logged_in` (or `incorrect_password`) when the Application Password is wrong or revoked, `rest_forbidden` or `rest_cannot_*` (`401`/`403`) when the user's role doesn't allow it, `404` `rest_no_route` (no such route, or the plugin providing it isn't active), `400` `rest_invalid_param`, and `501` `rest_trash_not_supported` for a delete that needs `?force=true`.
- **Application Passwords unavailable:** WordPress turns them off on sites without HTTPS, and some security plugins and hosts turn them off or strip the `Authorization` header, which shows up as `401` with a correct password. The site owner has to allow them.
- **Plugin routes** are under their own namespace, such as `wp-json/wc/v3/...` for WooCommerce, and run with the same user's rights. The read-only access policy leaves them out, because plugins are not reviewed and some change state or return secrets on GET; add a plugin's read routes to the policy individually when the user needs them. For a WooCommerce store, the `woocommerce` app with WooCommerce's own API keys is usually the better fit.
- Responses follow the site's settings: dates are in the site's timezone (`date`) and UTC (`date_gmt`), and content is rendered HTML unless `context=edit` returns `raw`.

### Notes

- WordPress.com API version is v1.1 (not v2)
- WordPress.com uses POST for updates (not PUT/PATCH), and POST to a `/delete` endpoint for deletes (not HTTP DELETE); self-hosted sites take PUT/PATCH and DELETE
- On WordPress.com, categories and tags are created automatically when referenced in posts
- Content is HTML-formatted
- Date/time values are in ISO 8601 format

### Resources

- [WordPress.com REST API Overview](https://developer.wordpress.com/docs/api/)
- [WordPress.com Getting Started Guide](https://developer.wordpress.com/docs/api/getting-started/)
- [WordPress.com API Reference](https://developer.wordpress.com/docs/api/rest-api-reference/)
- [WordPress REST API Handbook (self-hosted)](https://developer.wordpress.org/rest-api/)
- [Self-hosted WordPress connection guide](https://www.maton.ai/docs/connections/wordpress-self-hosted)
- [Maton CLI Manual](https://cli.maton.ai/manual)
