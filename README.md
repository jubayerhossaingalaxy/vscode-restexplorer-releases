<div align="center">

<img src="https://raw.githubusercontent.com/jubayerhossaingalaxy/vscode-restexplorer-releases/main/images/banner.png" alt="REST Explorer — Send, explore and understand REST APIs right inside VS Code" />

<br/>

![Version](https://img.shields.io/badge/version-0.1.16-F97316?style=for-the-badge)
![VS Code](https://img.shields.io/badge/VS%20Code-%5E1.150.0-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![Free](https://img.shields.io/badge/Price-Free-EC4899?style=for-the-badge)
![Downloads](https://img.shields.io/visual-studio-marketplace/d/jubayerhossaingalaxy.vscode-restexplorer?style=for-the-badge&color=22C55E)
![Rating](https://img.shields.io/visual-studio-marketplace/r/jubayerhossaingalaxy.vscode-restexplorer?style=for-the-badge&color=F59E0B)

### 🚀 The free Postman alternative inside VS Code

Send HTTP requests, test REST APIs and explore responses **without leaving your editor**.
Write a request in a plain-text `.http` file, click **Send Request**, and inspect status,
timing, headers and a syntax-highlighted body — with environments, variables, history,
GraphQL, OpenAPI import, code snippets and a built-in auto formatter.

**[⬇️ Install from the Marketplace](https://marketplace.visualstudio.com/items?itemName=jubayerhossaingalaxy.vscode-restexplorer)**
· [📦 Releases](https://github.com/jubayerhossaingalaxy/vscode-restexplorer-releases/releases)
· [📝 Changelog](https://marketplace.visualstudio.com/items/jubayerhossaingalaxy.vscode-restexplorer/changelog)
· [🐛 Report an issue](https://github.com/jubayerhossaingalaxy/vscode-restexplorer-releases/issues)

</div>

---

## 📑 Contents

- [Installation](#-installation)
- [Quick start — 30 seconds](#-quick-start--30-seconds)
- [Why REST Explorer?](#-why-rest-explorer)
- [Features](#-features)
- [Usage guide](#-usage-guide)
  - [Writing requests](#writing-requests)
  - [Headers, query parameters and bodies](#headers-query-parameters-and-bodies)
  - [Authentication](#authentication)
  - [Variables and environments](#variables-and-environments)
  - [Response explorer](#response-explorer)
  - [Request history](#request-history)
  - [Code snippets and cURL](#code-snippets-and-curl)
  - [Built-in formatter — auto format on save](#-built-in-formatter--auto-format-on-save)
  - [Activity Logs](#activity-logs)
  - [Import from Swagger / OpenAPI](#import-from-swagger--openapi)
- [Commands](#-commands)
- [Keyboard shortcuts](#-keyboard-shortcuts)
- [Settings](#-settings)
- [Screenshots](#-screenshots)
- [Troubleshooting](#-troubleshooting)
- [FAQ](#-faq)
- [Resources](#-resources)

---

## 📥 Installation

1. Open VS Code and press **Ctrl+Shift+X** (Extensions view).
2. Search for **REST Explorer** by *Jubayer Hossain*.
3. Click **Install** — done. No account, no sign-up, no extra tools.

Or install directly from the
[VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=jubayerhossaingalaxy.vscode-restexplorer).

---

## ⚡ Quick start — 30 seconds

1. Create a file named `api.http`.
2. Paste this request:

```http
GET https://jsonplaceholder.typicode.com/posts/1
Accept: application/json
```

3. Click **Send Request** above the request (or press **Ctrl+Alt+R**).
4. The response opens beside your file: status `200 OK`, response time, headers
   and a highlighted JSON body.

That's it. Your requests live in plain-text files you can commit to Git and share
with your team — just like code.

---

## 💡 Why REST Explorer?

| | 🟠 REST Explorer | Postman / Insomnia |
| --- | --- | --- |
| Where it runs | Inside VS Code | Separate app |
| Price | **Free** | Free tier + paid plans |
| Account required | **No** | Yes, for sync |
| Requests stored as | Plain `.http` files in your repo | Proprietary collections / cloud |
| Works offline | **Yes** | Limited |
| Git-friendly | **Yes — diff, review, version** | Export/import needed |
| Built-in formatter | **Yes — auto format on save** | No |
| Context switching | **None** | Constant |

**Perfect for:** API development and testing, debugging endpoints, exploring third-party
APIs, GraphQL queries, webhook testing, documenting APIs as runnable examples, and
replacing cURL one-liners with readable, reusable request files.

---

## ✨ Features

| Feature | What you get |
| --- | --- |
| ▶️ **Send Request CodeLens** | One click above any request in `.http` / `.rest` files |
| 🔍 **Response explorer** | Status, timing, size, headers, highlighted body, fold/unfold, raw view, HTML preview |
| 🌍 **Environments & variables** | Switch dev / staging / production; reuse values with `{{variable}}` |
| 🔗 **Response chaining** | Use a token from one response in the next request |
| 🕘 **Request history** | Re-run, inspect and clear past requests |
| 🔐 **Authentication** | Basic, Bearer, Digest, AWS Signature, Azure AD, client certificates, cookies |
| 🧬 **GraphQL** | Send queries and variables from `.http` files |
| 📥 **Swagger / OpenAPI import** | Generate ready-to-run requests from a spec URL or file |
| 💻 **Code snippets** | Generate client code (JavaScript, Python, cURL and more) from any request |
| 🧹 **Built-in formatter** | Auto format on save (**Ctrl+S**), Format Document, Format Selection |
| 📋 **Activity Logs** | See every request the extension sends, with timing and errors |
| 🎨 **Themes** | Response viewer follows your VS Code theme — dark, light and high contrast |

Supported methods:
![GET](https://img.shields.io/badge/GET-22C55E?style=flat-square)
![POST](https://img.shields.io/badge/POST-F59E0B?style=flat-square)
![PUT](https://img.shields.io/badge/PUT-3B82F6?style=flat-square)
![PATCH](https://img.shields.io/badge/PATCH-8B5CF6?style=flat-square)
![DELETE](https://img.shields.io/badge/DELETE-EF4444?style=flat-square)
![HEAD](https://img.shields.io/badge/HEAD-6B7280?style=flat-square)
![OPTIONS](https://img.shields.io/badge/OPTIONS-14B8A6?style=flat-square)

---

## 📖 Usage guide

### Writing requests

Separate multiple requests in one file with `###`. Name a request with `# @name`
to reference its response later.

```http
### Get one post
GET https://jsonplaceholder.typicode.com/posts/1

### Create a post
# @name createPost
POST https://jsonplaceholder.typicode.com/posts
Content-Type: application/json

{
  "title": "Hello REST Explorer",
  "body": "Sent from VS Code",
  "userId": 1
}
```

### Headers, query parameters and bodies

Headers go under the request line, one per line. Leave a blank line, then write the body.
JSON, XML, form data, multipart file upload and raw text are all supported.

```http
POST https://api.example.com/search?page=1&limit=20
Content-Type: application/json
Authorization: Bearer {{token}}

{
  "query": "vscode extension",
  "filters": { "language": "en" }
}
```

### Authentication

```http
### Bearer token
GET https://api.example.com/me
Authorization: Bearer {{token}}

### Basic auth
GET https://api.example.com/admin
Authorization: Basic username password
```

Digest, AWS Signature v4, Azure AD and client-certificate (PFX/PKCS#12) authentication
are configured in [Settings](#-settings). Cookies from responses are stored and sent
automatically; clear them anytime with **REST Explorer: Clear Cookies**.

### Variables and environments

Define variables in the file, or per environment in settings, then use `{{name}}` anywhere.

```http
@baseUrl = https://jsonplaceholder.typicode.com

GET {{baseUrl}}/users/1
```

Chain requests by reading a value from an earlier named response — for example, log in
once and reuse the token:

```http
# @name login
POST https://api.example.com/login
Content-Type: application/json

{ "username": "ada", "password": "secret" }

###
GET https://api.example.com/me
Authorization: Bearer {{login.response.body.$.token}}
```

Switch environments with **REST Explorer: Switch Environment** in the Command Palette
(**Ctrl+Shift+P**) or from the status bar.

### Response explorer

Every response opens in its own tab showing:

- **Status line** — e.g. `HTTP/1.1 200 OK`, response time and size
- **Headers** — full response headers
- **Body** — syntax-highlighted JSON / XML / HTML, with fold & unfold
- **Actions** — save full response, save body, copy body, raw view, HTML preview

### Request history

**REST Explorer: View Request History** lists past requests so you can re-run or inspect
them. **REST Explorer: Clear Request History** wipes the list.

### Code snippets and cURL

Turn any request into ready-to-paste client code: place the cursor in a request and run
**REST Explorer: Generate Code Snippet**, pick a language (JavaScript fetch/axios, Python
requests, cURL, and more), then copy it into your project.

### 🧹 Built-in formatter — auto format on save

REST Explorer includes its own formatter for `.http` / `.rest` files — no extra
extension needed. Messy requests are cleaned up for you.

**4 easy ways to format:**

| Way | How |
| --- | --- |
| 💾 **Save the file** | Press **Ctrl+S** — the file auto-formats on save |
| ⌨️ **Keyboard shortcut** | **Shift+Alt+F** formats the whole document |
| 🎨 **Command Palette** | **Ctrl+Shift+P** → type `REST Explorer: Format Document` |
| 🖱️ **Right-click** | Right-click in a `.http` file → **Format Document** / **Format Selection** |

To format only part of a file, select the lines first, then run
**REST Explorer: Format Selection**.

**Before** (messy):

```http
POST https://api.example.com/users
content-type:application/json


{"name":"Ada","role":"admin"}
```

**After** (press **Ctrl+S**):

```http
POST https://api.example.com/users
Content-Type: application/json

{
  "name": "Ada",
  "role": "admin"
}
```

**Formatter settings** — open Settings (**Ctrl+,**) and search `rest-explorer.format`:

| Setting | What it does | Default |
| --- | --- | --- |
| `rest-explorer.format.tabWidth` | Indentation width for JSON bodies | `2` |
| `rest-explorer.format.useTabs` | Indent with tabs instead of spaces | `false` |
| `rest-explorer.format.endOfLine` | Line ending: `auto`, `lf` or `crlf` | `auto` |

Want to check formatting without changing the file? Run
**REST Explorer: Check Document Formatting** from the Command Palette.

### Activity Logs

**REST Explorer: Show Activity Logs** opens a log of every request sent — method, URL,
status, duration and errors — so you can debug exactly what happened.

### Import from Swagger / OpenAPI

Run **REST Explorer: Import from Swagger/OpenAPI**, paste a spec URL (or pick a local
file), and REST Explorer generates a `.http` file with a ready-to-run request for every
endpoint.

---

## ⌨️ Commands

Open the Command Palette with **Ctrl+Shift+P** and type `REST Explorer`:

| Command | What it does |
| --- | --- |
| Send Request | Send the request at the cursor |
| Rerun Last Request | Send the previous request again |
| Cancel Request | Stop a running request |
| Switch Environment | Pick dev / staging / production variables |
| View Request History | Browse and re-run past requests |
| Clear Request History | Delete saved history |
| Save Full Response | Save status, headers and body to a file |
| Save Response Body | Save only the body |
| Copy Response Body | Copy the body to the clipboard |
| Generate Code Snippet | Create client code from a request |
| Copy Code Snippet | Copy generated code |
| **Format Document** | Format the whole `.http` file |
| **Format Selection** | Format only the selected lines |
| **Check Document Formatting** | Check formatting without changing the file |
| Show Activity Logs | Open the request activity log |
| Import from Swagger/OpenAPI | Generate requests from a spec |
| Clear Cookies | Delete stored cookies |
| Clear Azure AD Token Cache | Reset cached Azure AD tokens |
| Fold / Unfold Response | Collapse or expand the response body |
| HTML Preview | Preview an HTML response |
| Raw | View the raw response |

---

## 🎹 Keyboard shortcuts

| Shortcut | Action | When |
| --- | --- | --- |
| **Ctrl+Alt+R** | Send Request | Cursor in a `.http` / `.rest` file |
| **Ctrl+Alt+E** | Switch Environment | Anywhere |
| **Shift+Alt+F** | Format Document | `.http` / `.rest` file |
| **Ctrl+S** | Save + auto format | `.http` / `.rest` file |
| **Ctrl+Shift+P** | Command Palette (all commands) | Anywhere |

---

## ⚙️ Settings

Open Settings (**Ctrl+,**) and search `rest-explorer`. The most useful options:

| Setting | What it does |
| --- | --- |
| `rest-explorer.environmentVariables` | Variables per environment (dev, staging, production…) |
| `rest-explorer.defaultHeaders` | Headers added to every request |
| `rest-explorer.timeoutinmilliseconds` | Request timeout |
| `rest-explorer.followredirect` | Follow HTTP redirects |
| `rest-explorer.rememberCookiesForSubsequentRequests` | Keep cookies between requests |
| `rest-explorer.enableTelemetry` | Anonymous usage telemetry — **off by default** |
| `rest-explorer.format.tabWidth` | Formatter indentation width |
| `rest-explorer.format.useTabs` | Formatter: tabs instead of spaces |
| `rest-explorer.format.endOfLine` | Formatter line ending |

---

## 📸 Screenshots

### 🌙 Response viewer — dark theme

![REST Explorer response viewer in dark theme](https://raw.githubusercontent.com/jubayerhossaingalaxy/vscode-restexplorer-releases/main/images/response-viewer-dark.png)

### ☀️ Response viewer — light theme

![REST Explorer response viewer in light theme](https://raw.githubusercontent.com/jubayerhossaingalaxy/vscode-restexplorer-releases/main/images/response-viewer-light.png)

### 💻 Code snippet generation

![Generating client code from a request](https://raw.githubusercontent.com/jubayerhossaingalaxy/vscode-restexplorer-releases/main/images/code-snippet-dark.png)

---

## 🛠️ Troubleshooting

| Problem | Fix |
| --- | --- |
| **Send Request** link doesn't appear | Make sure the file ends with `.http` or `.rest` |
| Request times out | Check the URL and your connection; raise `rest-explorer.timeoutinmilliseconds` |
| `{{variable}}` not replaced | Define the variable in the file (`@name = value`) or in environment settings, and select the right environment |
| Ctrl+S doesn't format | Update to the latest version; check no other extension overrides the `.http` formatter |
| Old version still showing | Restart VS Code, or check for updates in the Extensions view |

Still stuck? [Open an issue](https://github.com/jubayerhossaingalaxy/vscode-restexplorer-releases/issues)
with your `.http` file (remove secrets first) and what you expected to happen.

---

## ❓ FAQ

**Is REST Explorer really free?**
Yes — free to install and use, with no account and no paid tier.

**Is it a Postman alternative?**
Yes. It covers sending requests, environments, variables, auth, history and code
generation — inside VS Code, with requests stored as plain-text files in your repo
instead of a separate app or cloud account.

**Which files does it work with?**
`.http` and `.rest` files. Requests are separated with `###`.

**Does it support GraphQL?**
Yes — write the query in a `.http` file with `Content-Type: application/json` and send it
like any other request.

**Can I import from Swagger / OpenAPI?**
Yes — **REST Explorer: Import from Swagger/OpenAPI** generates ready-to-run requests
from a spec URL or file.

**Does it format my `.http` files automatically?**
Yes. Press **Ctrl+S** and the built-in formatter cleans up headers and JSON bodies.
You can also run **Format Document** / **Format Selection** from the Command Palette
or right-click menu.

**Does it collect my data?**
Telemetry is **off by default**. Your requests and responses stay on your machine.

---

## 🔗 Resources

- ⬇️ [Install from the Marketplace](https://marketplace.visualstudio.com/items?itemName=jubayerhossaingalaxy.vscode-restexplorer)
- 📦 [Releases & downloads](https://github.com/jubayerhossaingalaxy/vscode-restexplorer-releases/releases)
- 📝 [Changelog](https://marketplace.visualstudio.com/items/jubayerhossaingalaxy.vscode-restexplorer/changelog)
- 🐛 [Report an issue](https://github.com/jubayerhossaingalaxy/vscode-restexplorer-releases/issues)
- 🏠 [Project home](https://github.com/jubayerhossaingalaxy/vscode-restexplorer-releases#readme)

<div align="center">

**REST Explorer** — send, explore and understand REST APIs, right inside VS Code. 🟠

</div>
