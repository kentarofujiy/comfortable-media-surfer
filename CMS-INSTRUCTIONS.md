# ComfortableMediaSurfer CMS Instructions

This document provides essential information for Claude Code agents working on fixes and features in this Rails CMS. It covers the core concepts, architecture, and practical patterns for working with content.

## Quick Reference

**ComfortableMediaSurfer** is a powerful Rails 7+ CMS that powers multiple sites from a single installation. It's built on a clean separation between:
- **Sites**: Individual websites with their own domain, content, and language
- **Layouts**: Reusable templates that define the structure
- **Pages**: Individual content records that use a layout
- **Fragments**: The actual editable content fields within pages
- **Snippets**: Reusable content blocks (footers, sidebars, etc.)
- **Files**: Uploaded images and attachments

---

## 1. Core Concepts

### Site
A **Site** is a complete website definition. Multiple independent sites can run in a single CMS installation.

**Key attributes:**
- `identifier` - Unique machine name (auto-derived from hostname, e.g., "example-com")
- `hostname` - Domain name that triggers this site (e.g., "example.com")
- `path` - Optional path prefix if multiple sites share a hostname (e.g., "/blog")
- `locale` - Default language code (e.g., "en", "es")
- `label` - Human-readable name

**In the database:**
```
comfy_cms_sites
├── id, identifier, hostname, path, locale, label
└── Can have many layouts, pages, snippets, files, and categories
```

### Layout
A **Layout** is an HTML template that defines page structure. Layouts can inherit from parent layouts.

**Key features:**
- Tree structure: layouts can have parent/child relationships
- Contains `{{cms:}}` tags marking editable content areas
- Child layouts inherit parent content at the `{{ cms:tag_type content }}` marker
- Can define CSS and JavaScript scoped to the layout
- Optionally references a Rails layout for integration

**Key attributes:**
- `identifier` - Machine name for reference
- `label` - Human-readable name
- `content` - HTML template with `{{cms:}}` tags
- `css`, `js` - Optional styles and scripts
- `app_layout` - Optional Rails layout wrapper

**Example layout:**
```html
<html>
  <head>
    <style>{{ layout.css }}</style>
  </head>
  <body>
    <header>
      {{ cms:text site_title }}
    </header>
    <main>
      {{ cms:wysiwyg page_content }}
    </main>
    <footer>
      {{ cms:snippet footer }}
    </footer>
    <script>{{ layout.js }}</script>
  </body>
</html>
```

### Page
A **Page** is a content record that uses a Layout. Pages form a tree under each site (parent/child relationships).

**Key features:**
- Tree structure: pages can have parent/child relationships
- Each page has fragments for each editable area defined in its layout
- URLs built from hierarchy: `/parent-slug/child-slug`
- Can be marked as draft/published
- References a layout to determine structure

**Key attributes:**
- `slug` - URL segment (auto-derived from label if not set)
- `label` - Human-readable page title
- `cms_layout_id` - References the layout template
- `cms_site_id` - Which site this page belongs to
- `position` - Order in tree
- `is_published` - Whether it's publicly viewable

**In the database:**
```
comfy_cms_pages
├── id, cms_site_id, cms_layout_id, slug, label, position
├── parent_id (for tree structure)
├── Many fragments (one per editable area)
└── Inherits from its layout's {{cms:}} tags
```

### Fragment
A **Fragment** is the actual editable content. Each `{{cms:}}` tag in a layout creates a fragment when a page is created.

**Key features:**
- Links a tag type (text, wysiwyg, file, etc.) to actual content
- Stores content in `content` column (can be text, HTML, or serialized data)
- Can have file attachments (via ActiveStorage)
- Grouped by `identifier` (matching the tag name in the layout)

**Key attributes:**
- `identifier` - The tag name (e.g., "page_content", "hero_image")
- `tag` - Type of field: "text", "wysiwyg", "file", "datetime", "checkbox", etc.
- `content` - The actual content value
- `record_type` - "Comfy::Cms::Page" or "Comfy::Cms::Snippet"
- `record_id` - ID of the page/snippet

**In the database:**
```
comfy_cms_fragments
├── id, record_type, record_id, identifier, tag, content
├── File attachment via Active Storage attachments table
└── Serialized content (YAML) for complex data types
```

### Snippet
A **Snippet** is a small reusable content block included via `{{cms:snippet identifier}}`.

**Key features:**
- Like pages but without a layout
- Used for footers, sidebars, repeated blocks
- Can use `{{cms:}}` tags within their content
- Support markdown rendering via `markdown: true`

**Key attributes:**
- `identifier` - Machine name for lookup (e.g., "footer")
- `label` - Human-readable name
- `content` - HTML/text content with possible `{{cms:}}` tags
- `markdown` - Boolean to render content as Markdown

**In the database:**
```
comfy_cms_snippets
├── id, cms_site_id, identifier, label, content, markdown
└── Have fragments like pages
```

### File
A **File** is an uploaded attachment (image, PDF, etc.) stored via Rails ActiveStorage.

**Key features:**
- Scoped by site and position
- Attached via ActiveStorage (single file per File record)
- Can be referenced in page content via `{{cms:file}}` or `{{cms:image}}` tags
- Image variants generated: `redactor` (editor preview), `thumb`, `icon`

**Key attributes:**
- `cms_site_id` - Which site owns this file
- `label` - Human-readable name for reference
- `attachment` - ActiveStorage attachment

**In the database:**
```
comfy_cms_files
├── id, cms_site_id, label, position
└── Has one attachment via Active Storage
    └── active_storage_attachments & active_storage_blobs
```

### Relationship Diagram

```
Site
├── Layouts (templates)
│   ├── child layouts (inheritance)
│   └── contains {{cms:}} tags
├── Pages (content)
│   ├── child pages (tree)
│   ├── uses a Layout
│   └── has Fragments (actual content)
├── Snippets (reusable blocks)
│   └── has Fragments
└── Files (attachments)
    └── has one attachment (Active Storage)
```

---

## 2. How the CMS Identifies What Site to Serve

When a request arrives at the CMS:

1. **Request arrives** at `example.com/some-page`
2. **Site.find_site(hostname, path) is called** with hostname `"example.com"` and optional path
3. **Site lookup logic** (in `app/models/comfy/cms/site.rb`):
   - Checks if hostname matches a site's `hostname` attribute
   - If the site has a `path`, uses it to disambiguate multiple sites on same host
   - Supports hostname aliases (multiple domains → one site)
   - Falls back to first site if only one exists
4. **Correct Site record is returned** with its layouts, pages, and snippets
5. **Page URL matching**: Within the site, looks up the page by its slug hierarchy
6. **Page rendered** using its layout with fragments

**Example:**
```ruby
# Request: GET mysite.com/about
site = Comfy::Cms::Site.find_site("mysite.com")
page = site.pages.find_by(slug: "about", parent_id: nil)
# Result: renders page with its layout, filling in fragments

# Multi-site on same host:
# Site 1: hostname="example.com", path="/blog"
# Site 2: hostname="example.com", path="/store"
# Request: example.com/blog/post-title
site = Comfy::Cms::Site.find_site("example.com", "/blog")  # Returns Site 1
```

**Key files:**
- `app/models/comfy/cms/site.rb` - Site identification logic (lines 35-54)
- `lib/comfortable_media_surfer/http/route_mapper.rb` - Request routing

---

## 3. Content Tags Reference

Content tags (also called fragment tags) define editable areas in layouts. They're written as `{{cms:tag_type identifier}}` in layout content.

### Text Input
**Tag:** `{{cms:text identifier}}`

Editable plain text field. HTML is stripped.

```html
<h1>{{ cms:text page_title }}</h1>
```

**Rendered in admin as:** text input field
**Database tag type:** `"text"`

### WYSIWYG Editor
**Tag:** `{{cms:wysiwyg identifier}}`

Rich text editor using Redactor WYSIWYG. Stores HTML.

```html
<article>
  {{ cms:wysiwyg page_content }}
</article>
```

**Rendered in admin as:** text area with HTML editor
**Database tag type:** `"wysiwyg"`

### Checkbox
**Tag:** `{{cms:checkbox identifier}}`

Boolean toggle field.

```html
{{ cms:checkbox show_sidebar }}
```

**Rendered in admin as:** checkbox input
**Database tag type:** `"checkbox"`
**Fragment.content:** `"true"` or `"false"` (string)

### DateTime
**Tag:** `{{cms:datetime identifier}}`

Date and time picker.

```html
<p>Published: {{ cms:datetime publish_date }}</p>
```

**Rendered in admin as:** datetime picker
**Database tag type:** `"datetime"`
**Fragment.content:** ISO 8601 format or similar

### Datetime (Date Only)
**Tag:** `{{cms:date identifier}}`

Date picker (no time).

```html
<p>Event: {{ cms:date event_date }}</p>
```

### File Upload
**Tag:** `{{cms:file identifier, as: type, label: "text", ...}}`

File upload with configurable rendering.

**Parameters:**
- `as` - How to render: `"url"` (file URL), `"link"` (clickable link), `"image"` (img tag)
- `label` - Displayed text (for link type)
- `resize`, `gravity`, `crop` - Image processing options

**Examples:**

```html
<!-- Simple file download link -->
<a href="{{ cms:file brochure, as: url }}">Download</a>

<!-- As clickable link with label -->
{{ cms:file whitepaper, as: link, label: "Get Whitepaper" }}

<!-- As image with sizing -->
{{ cms:file hero_banner, as: image, resize: "1200x400" }}
```

**Rendered in admin as:** file upload field
**Database tag type:** `"file"`
**Fragment.content:** Filename or attachment metadata
**Attachments:** ActiveStorage attachment

### Image Reference
**Tag:** `{{cms:image label, class: "css-class"}}`

Reference an uploaded file by its `label` (not identifier). Renders img tag.

**Use case:** Separating image management (librarians upload files, content editors reference them)

```html
<!-- Reference by file label -->
<img src="{{ cms:image site_logo, class: "header-logo" }}" />
```

**Rendered in admin as:** Dropdown to select from Files
**Database tag type:** `"image"`

### Snippet Include
**Tag:** `{{cms:snippet identifier}}`

Include another snippet's content. The snippet's content is fetched and rendered (tags within the snippet are also processed).

```html
<footer>
  {{ cms:snippet footer_content }}
</footer>
```

**Within snippet (Snippet record with identifier="footer_content"):**
```html
<p>&copy; 2026 {{ cms:text company_name }}</p>
```

**Rendered in admin as:** Read-only display (edit via Snippets admin)
**Database tag type:** `"snippet"`
**Processing:** Recursive - snippet content is rendered with tag processing

### Children Navigation
**Tag:** `{{cms:children style: "type", exclude: "slug1,slug2"}}`

Generate navigation tree from current page's child pages.

**Parameters:**
- `style` - Rendering style (default: unordered list)
- `exclude` - Comma-delimited list of slugs to skip

```html
<!-- Page navigation -->
<ul>
  {{ cms:children }}
</ul>

<!-- With exclusions -->
<nav>
  {{ cms:children exclude: "hidden-page,draft" }}
</nav>
```

**Rendered:** Nested `<ul><li><a>` structure
**Database tag type:** `"children"` (not a Fragment - doesn't need editable content)

### Additional Tags

Other available tags (less common):

- `{{cms:email identifier}}` - Email input field
- `{{cms:string identifier}}` - Short text (different from text)
- `{{cms:integer identifier}}` - Number input
- `{{cms:markdown identifier}}` - Markdown editor
- `{{cms:color_picker identifier}}` - Color input
- `{{cms:select identifier, options: "opt1,opt2"}}` - Dropdown
- `{{cms:textarea identifier}}` - Large text area

---

## 4. Working with Content

### Reading Pages, Layouts, and Snippets

#### Find a Site
```ruby
# By hostname
site = Comfy::Cms::Site.find_by(hostname: "example.com")

# By identifier
site = Comfy::Cms::Site.find_by(identifier: "example-com")

# All sites
sites = Comfy::Cms::Site.all
```

#### Find Pages
```ruby
# Root page by slug
page = site.pages.find_by(slug: "about")

# Nested page (slug in URL is full path)
page = site.pages.where("cms_pages.slug IN (?)", ["parent", "child"])
       .where(parent_id: parent.id).last

# All pages in site
pages = site.pages.all

# Published pages only
pages = site.pages.where(is_published: true)

# By full URL path (utility)
page = site.pages_by_full_path("/about/team")
```

#### Find Layouts
```ruby
# By identifier
layout = site.cms_layouts.find_by(identifier: "standard")

# All layouts in site
layouts = site.cms_layouts.all

# Get parent layout (if nested)
parent_layout = layout.parent
```

#### Find Snippets
```ruby
# By identifier
snippet = site.snippets.find_by(identifier: "footer")

# All snippets in site
snippets = site.snippets.all
```

#### Read Fragment Content
```ruby
# Fragment by identifier
fragment = page.fragments.find_by(identifier: "page_title")

# Get the content
title_text = fragment.content  # String

# Get attachment (for file fragments)
file_fragment = page.fragments.find_by(identifier: "hero_image")
attachment = file_fragment.attachments.first
file_url = attachment.service_url if attachment.attached?

# All fragments for a page
page.fragments.each do |frag|
  puts "#{frag.identifier}: #{frag.content}"
end
```

#### Read File Information
```ruby
# By label
file = site.files.find_by(label: "site_logo")

# Get attachment
attachment = file.attachment
url = attachment.service_url

# All files in site
files = site.files.all
```

### Updating Pages, Layouts, and Snippets

#### Update Page Content (Fragments)
```ruby
# Update a single fragment
fragment = page.fragments.find_by(identifier: "page_title")
fragment.update(content: "New Title")

# Update multiple fragments at once
page.update(fragments_attributes: [
  { identifier: "page_title", tag: "text", content: "New Title" },
  { identifier: "body", tag: "wysiwyg", content: "<p>New content</p>" }
])

# Save multiple fragments efficiently
attrs = []
[["title", "text", "New Title"], ["body", "wysiwyg", "<p>HTML</p>"]].each do |id, tag, content|
  fragment = page.fragments.find_or_initialize_by(identifier: id)
  fragment.update(tag: tag, content: content)
end
```

#### Create New Fragment
```ruby
# Fragments are typically auto-created from layout tags
# But you can manually create one:
fragment = page.fragments.create(
  identifier: "new_field",
  tag: "text",
  content: "Initial content"
)

# Or via update with fragments_attributes
page.update(fragments_attributes: [
  { identifier: "new_field", tag: "text", content: "Initial content" }
])
```

#### Handle File Uploads
```ruby
# Upload and attach file to fragment
fragment = page.fragments.find_or_initialize_by(identifier: "header_image")
fragment.update(tag: "file", content: "header.jpg")
fragment.attachments.attach(io: File.open("header.jpg"), filename: "header.jpg")

# Or via page update with file parameter
page.update(fragments_attributes: [
  {
    identifier: "header_image",
    tag: "file",
    files: [uploaded_file]  # ActionDispatch::Http::UploadedFile
  }
])
```

#### Update Layout Content
```ruby
# Update layout template
layout = site.cms_layouts.find_by(identifier: "standard")
layout.update(
  content: "<html>..new template..</html>",
  css: ".custom { color: blue; }",
  js: "console.log('init');"
)

# This invalidates cached page content
# Pages using this layout will be re-rendered on next request
```

#### Update Snippet
```ruby
# Update snippet content
snippet = site.snippets.find_by(identifier: "footer")
snippet.update(content: "<footer>New footer content</footer>")

# Update snippet fragments (if snippet has tags)
snippet.update(fragments_attributes: [
  { identifier: "copyright_year", tag: "text", content: "2026" }
])

# Toggle markdown rendering
snippet.update(markdown: true)
```

---

## 5. Common Workflows

### Workflow: Create a New Page
```ruby
site = Comfy::Cms::Site.find_by(hostname: "example.com")
layout = site.cms_layouts.find_by(identifier: "standard")

page = site.pages.create(
  cms_layout_id: layout.id,
  label: "About Us",
  slug: "about",
  is_published: false
)

# Fragments are auto-created from layout's {{cms:}} tags
# Now populate them:
page.update(fragments_attributes: [
  { identifier: "title", tag: "text", content: "About Us" },
  { identifier: "content", tag: "wysiwyg", content: "<p>Our story...</p>" }
])

page.update(is_published: true)  # Publish when ready
```

### Workflow: Update Page Title and Content
```ruby
page = site.pages.find_by(slug: "about")

page.update(
  label: "About Our Company",  # Update page metadata
  fragments_attributes: [
    { identifier: "title", tag: "text", content: "About Our Company" },
    { identifier: "content", tag: "wysiwyg", content: "<p>Updated story...</p>" }
  ]
)
```

### Workflow: Add a New Editable Field to a Layout
```ruby
# 1. Update the layout template to add the tag
layout = site.cms_layouts.find_by(identifier: "standard")
new_content = layout.content.sub(
  "{{ cms:wysiwyg content }}",
  "{{ cms:text subtitle }}\n{{ cms:wysiwyg content }}"
)
layout.update(content: new_content)

# 2. For each page using this layout, create the fragment
site.pages.where(cms_layout_id: layout.id).each do |page|
  page.fragments.create(
    identifier: "subtitle",
    tag: "text",
    content: "Default subtitle"
  )
end
```

### Workflow: Create a Reusable Snippet
```ruby
site = Comfy::Cms::Site.find_by(hostname: "example.com")

snippet = site.snippets.create(
  identifier: "call_to_action",
  label: "CTA Block",
  content: '<div class="cta"><h3>{{ cms:text cta_title }}</h3><a href="{{ cms:text cta_url }}">{{ cms:text cta_label }}</a></div>'
)

# Add content fragments
snippet.update(fragments_attributes: [
  { identifier: "cta_title", tag: "text", content: "Take Action" },
  { identifier: "cta_url", tag: "text", content: "/contact" },
  { identifier: "cta_label", tag: "text", content: "Contact Us" }
])

# Use in a page's layout:
# {{ cms:snippet call_to_action }}
```

### Workflow: Find and Update All Pages Using a Specific Layout
```ruby
layout = site.cms_layouts.find_by(identifier: "blog_post")

layout.pages.each do |page|
  page.update(
    label: page.label.upcase,
    fragments_attributes: [
      { identifier: "author", tag: "text", content: "Updated Author Name" }
    ]
  )
end
```

---

## 6. Database Schema Reference

### Key Tables

#### comfy_cms_sites
```
id              : integer
identifier      : string       # unique, auto-derived from hostname
label           : string       # display name
hostname        : string       # domain to match
path            : string       # optional path prefix
locale          : string       # default language (e.g., "en")
created_at      : timestamp
updated_at      : timestamp
```

#### comfy_cms_layouts
```
id              : integer
cms_site_id     : integer      # foreign key to site
parent_id       : integer      # for hierarchy (null = root layout)
identifier      : string       # unique within site
label           : string       # display name
content         : text         # HTML template with {{cms:}} tags
css             : text         # CSS styles
js              : text         # JavaScript
app_layout      : string       # optional Rails layout reference
position        : integer      # sort order
created_at      : timestamp
updated_at      : timestamp
```

#### comfy_cms_pages
```
id              : integer
cms_site_id     : integer      # foreign key to site
cms_layout_id   : integer      # foreign key to layout
parent_id       : integer      # for page hierarchy (null = root)
label           : string       # page title
slug            : string       # URL segment
full_path       : string       # cached full URL path
position        : integer      # sort order among siblings
is_published    : boolean      # visibility flag
created_at      : timestamp
updated_at      : timestamp
```

#### comfy_cms_fragments
```
id              : integer
record_type     : string       # "Comfy::Cms::Page" or "Comfy::Cms::Snippet"
record_id       : integer      # ID of page or snippet
identifier      : string       # field name (e.g., "title", "content")
tag             : string       # type: "text", "wysiwyg", "file", etc.
content         : text         # actual content value (YAML serialized)
position        : integer      # sort order
created_at      : timestamp
updated_at      : timestamp
```

#### comfy_cms_snippets
```
id              : integer
cms_site_id     : integer      # foreign key to site
identifier      : string       # unique within site
label           : string       # display name
content         : text         # HTML/text with possible {{cms:}} tags
markdown        : boolean      # whether to render as markdown
position        : integer      # sort order
created_at      : timestamp
updated_at      : timestamp
```

#### comfy_cms_files
```
id              : integer
cms_site_id     : integer      # foreign key to site
label           : string       # display name (used in cms:image tag)
position        : integer      # sort order
created_at      : timestamp
updated_at      : timestamp
```

#### active_storage_attachments
```
id              : integer
name            : string       # "attachment" for files
record_type     : string       # "Comfy::Cms::File"
record_id       : integer      # ID of file
blob_id         : integer      # foreign key to blob
created_at      : timestamp
```

#### active_storage_blobs
```
id              : integer
key             : string       # storage key/filename
filename        : string       # original filename
content_type    : string       # MIME type
metadata        : json         # custom metadata
byte_size       : integer
created_at      : timestamp
```

---

## 7. Key Files Reference

### Models
- **`app/models/comfy/cms/site.rb`** - Site identification, hostname matching
- **`app/models/comfy/cms/page.rb`** - Page tree, URL generation, rendering
- **`app/models/comfy/cms/layout.rb`** - Layout inheritance, template merging
- **`app/models/comfy/cms/fragment.rb`** - Editable content storage, associations
- **`app/models/comfy/cms/snippet.rb`** - Reusable content blocks
- **`app/models/comfy/cms/file.rb`** - File attachments, variants

### Content Rendering
- **`lib/comfortable_media_surfer/content/renderer.rb`** - Tag parsing and rendering engine
- **`lib/comfortable_media_surfer/content/tag.rb`** - Base tag class
- **`lib/comfortable_media_surfer/content/tags/*.rb`** - Individual tag implementations:
  - `text.rb`, `wysiwyg.rb`, `file.rb`, `image.rb`, `snippet.rb`, `children.rb`, etc.

### Routing & Controllers
- **`lib/comfortable_media_surfer/http/route_mapper.rb`** - Site detection and routing
- **`app/controllers/comfy/cms/content_controller.rb`** - Serves CMS content
- **`app/controllers/comfy/cms/admin/` - Admin interface controllers

### Concerns & Utilities
- **`app/models/concerns/comfy/cms/with_fragments.rb`** - Fragment handling (pages, snippets)
- **`app/models/concerns/comfy/cms/with_categories.rb`** - Category support

---

## 8. Testing Changes Locally

### Load CMS Data in Rails Console
```ruby
# Test your changes
rails console

site = Comfy::Cms::Site.find_by(hostname: "localhost:3000")
page = site.pages.find_by(slug: "home")
page.fragments.pluck(:identifier, :content)

# Preview rendered content
page_content = Comfy::Cms::Page.find(page.id).content  # Renders with all tags
```

### Run Tests
```bash
# If you modify models or tags, run tests
rails test
rails test:system  # For feature tests
```

### Manual Testing in Browser
```bash
# Start server
rails server

# Navigate to http://localhost:3000
# For admin: http://localhost:3000/admin (user/pass)
```

### Quick Fragment Update in Console
```ruby
page = site.pages.first
page.update(fragments_attributes: [
  { identifier: "title", tag: "text", content: "Test Title" }
])
page.reload
page.fragments.find_by(identifier: "title").content  # => "Test Title"
```

---

## 9. Troubleshooting

### Pages Not Rendering Content
**Problem:** Page shows empty content areas

**Causes & fixes:**
1. Fragments not created for the layout's tags
   - Manually create: `page.fragments.create(identifier: "field_name", tag: "text")`
   - Or use layout update workflow from section 5

2. Fragment identifiers don't match layout tags
   - Check layout content for `{{cms:text my_field}}`
   - Check fragment `identifier` exactly matches (case-sensitive)

3. Page not published
   - Set `page.is_published = true` and save

### Site Not Found
**Problem:** Request returns 404, correct site isn't loaded

**Causes & fixes:**
1. Hostname doesn't match site configuration
   - Check: `Comfy::Cms::Site.all` and inspect `hostname` values
   - Local testing: use site's hostname in `/etc/hosts` or `localhost:port`

2. Multiple sites on same hostname need path disambiguation
   - Site 1: hostname="example.com", path="/site1"
   - Site 2: hostname="example.com", path="/site2"
   - Access: example.com/site1/page, example.com/site2/page

### Fragment Content Not Saving
**Problem:** Update to fragment doesn't persist

**Causes & fixes:**
1. Using wrong identifier (case-sensitive)
   ```ruby
   page.update(fragments_attributes: [
     { identifier: "title", tag: "text", content: "..." }  # Must match exactly
   ])
   ```

2. File attachment not attached
   ```ruby
   fragment.attachments.attached?  # Check if file is actually attached
   fragment.attachments.attach(io: file, filename: "name.jpg")
   ```

### Tag Not Rendering
**Problem:** `{{cms:text field}}` shows as literal text instead of content

**Causes & fixes:**
1. Tag class not registered
   - Check `lib/comfortable_media_surfer/content/tags/` for tag file
   - Tag files auto-register at load time

2. Tag has typo
   ```html
   {{ cms:txt field }}     <!-- Wrong -->
   {{ cms:text field }}    <!-- Correct -->
   ```

3. Fragment with matching identifier doesn't exist
   - Create fragment: `page.fragments.create(identifier: "field", tag: "text", content: "")`

### Image Tag Not Showing
**Problem:** `{{cms:image logo}}` doesn't display

**Causes & fixes:**
1. File with that label doesn't exist
   - Create file in admin or: `site.files.create(label: "logo")`
   - Then attach image

2. File attachment isn't attached
   ```ruby
   file = site.files.find_by(label: "logo")
   file.attachment.attached?  # Should be true
   ```

---

## Additional Resources

- **GitHub Wiki:** https://github.com/shakacode/comfortable-media-surfer/wiki
- **Content Tags Docs:** https://github.com/shakacode/comfortable-media-surfer/wiki/Docs:-Content-Tags
- **API Reference:** Inline code documentation in `app/models/comfy/cms/` and `lib/comfortable_media_surfer/`
