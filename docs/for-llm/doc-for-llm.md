# htmlr - Public API Reference

Version: `0.2.0` (`Cargo.toml`).

Functions taking `impl Into<...Options>` accept the options directly or as `Some(options)`; `None` selects defaults.

## Functions

### pretty

```rust
pub fn pretty(html: &str, indent: impl Into<PrettyOptions>) -> String
```

- Parses as a document if the input, after leading whitespace, starts case-insensitively with `<!doctype`, `<html`, `<head`, or `<body`; otherwise parses as a fragment.
- With indentation enabled, starts block elements and direct `<head>` children on indented lines. Adds a blank line before `<body>` if no comment or element intervenes after `<head>`.

### slim

```rust
pub fn slim(html_content: &str, options: impl Into<SlimOptions>) -> Result<String>
```

- Drops `script`, `link`, `style`, `svg`, `base`, comments, whitespace-only text, and designated containers that become empty.
- Retains the doctype and unwraps `html`. Drops an empty `head`; keeps `title` and `meta` with a `property` containing `title`, `url`, `image`, or `description`, case-insensitively.
- Allowed attributes: `property`, `content` on head `meta`; `class`, `aria-label`, `href`, `title`, `id` outside `head`.
- Not a security sanitizer.

### select

```rust
pub fn select<'a, S>(html_content: impl Into<HtmlContent<'a>>, selectors: S) -> Result<Vec<Elem>>
where
    S: IntoIterator,
    S::Item: AsRef<str>;
```

- Parses raw input as a document; reuses parsed input.
- Trims selectors, skips blanks, and matches any remaining selector. No selectors yields an empty vector; invalid combined syntax yields `Error::SelectorParse`.
- Returns each match once, in document order.

### to_md

```rust
pub fn to_md(html_content: &str, options: impl Into<ToMdOptions>) -> Result<String>
```

- Uses `htmd`; omits `script` and `title` from the converted body. Converter errors become `Error::Custom`.
- By default, prepends a nonempty, entity-decoded title as H1 and shifts headings down one level only if a title was prepended. Shifted H6 uses seven `#` markers.

### md_to_html

```rust
pub fn md_to_html(md: &str, options: impl Into<MdToHtmlOptions>) -> Result<String>
```

- Uses `pulldown-cmark` with tables, footnotes, strikethrough, task lists, and smart punctuation. Currently always returns `Ok`.
- Heading IDs join lowercased alphanumeric runs from text and inline code with `-`. IDs may be empty or duplicated.
- Ordinary code blocks use `pre > code`; the first fence info word, if present, sets the `language-<language>` class on `code`.

### decode_html_entities

```rust
pub fn decode_html_entities(content: &str) -> String
```

Decodes named and numeric HTML entities.

## Types

### Elem

```rust
pub struct Elem {
    pub tag: String,
    pub attrs: Option<HashMap<String, String>>,
    pub text: Option<String>,
    pub inner_html: Option<String>,
}
```

- `attrs` is `None` if absent. `attr(&self, name: &str) -> Option<&str>` borrows a value.
- `text` concatenates descendant text; `inner_html` serializes children. Both are `None` if empty or whitespace-only, otherwise untrimmed.

### Error

```rust
pub enum Error {
    Custom(String),
    SelectorParse { selector: String, cause: String },
}
```

- `Error::custom` accepts `Into<String>`; `Error::custom_from_err` stores a `std::error::Error` as display text. `String`, `&String`, and `&str` convert to `Error::Custom`.

### Result

```rust
pub type Result<T> = core::result::Result<T, Error>;
```

### SlimOptions

```rust
pub struct SlimOptions {
    pub indent_with_tabs: bool,
    pub indent: Option<u8>,
}
```

- Default: flat output. Positive `indent` sets spaces per level; `indent_with_tabs` overrides it with one tab per level.
- Constructor: `from_indent(u8)`. Setters: `with_indent(u8)`, `with_indent_with_tabs(bool)`.

### PrettyOptions

```rust
pub struct PrettyOptions {
    pub ident: u8,
    pub wrap: Option<u16>,
}
```

- Defaults: `ident = 2` spaces per level, `wrap = Some(80)` text characters. `wrap = None` disables wrapping; `Some(0)` means `Some(1)`. `ident = 0` disables indentation and wrapping.
- Wraps `p`, `li`, `dt`, `dd`, `figcaption`, `caption`, `summary`, `blockquote`, and `h1` through `h6` only if they have no block-level descendants.

### ToMdOptions

```rust
pub struct ToMdOptions {
    pub htmd_options: htmd::options::Options,
    pub title_as_h1: bool,
    pub shift_headings: bool,
}
```

- Defaults: dash bullets, one space after list markers, both flags enabled.
- Setters: `with_title_as_h1(bool)`, `with_shift_headings(bool)`. Getters: `title_as_h1()`, `shift_headings()`.
- `htmd::options::Options` converts with both flags enabled; `into_htmd_options()` returns the underlying options.

### MdToHtmlOptions

```rust
pub struct MdToHtmlOptions {
    pub code_block_html_escape_content: bool,
    pub code_block_mermaid_as_pre: bool,
}
```

- Both default to `true`. Disabling escaping emits code block contents verbatim. Disabling Mermaid handling replaces `<pre class="mermaid">` with ordinary `language-mermaid` code blocks.

### HtmlContent

```rust
pub enum HtmlContent<'a> {
    Source(&'a str),
    Parsed(&'a HtmlParsed),
}
```

Implements `From` for `&str`, `&String`, and `&HtmlParsed`.

### HtmlParsed

```rust
pub type HtmlParsed = scraper::Html;
```

Use `HtmlParsed::parse_document(html)` once and pass `&doc` to repeated `select` calls.

