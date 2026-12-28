# markdown

Markdown to HTML converter.

Official HTPL gadget. Version 0.1.1.

## Install

```sh
htpl pm install markdown
htpl pm install markdown@0.1.1
```

## Usage

```html
<import src="gadgets/markdown/gadget.htpl" />
```

## API

- `md_to_html(md: string) -> string`
- `md_escape(s: string) -> string`
- `md_inline(s: string) -> string`
- `md_find(hay: string, needle: string, start: number) -> number`

## Notes from the source

markdown gadget 0.1.1 - Markdown to HTML converter, pure HTPL.
      Public API:
        md_to_html(md: string) -> string
          Convert Markdown to HTML. Emitted shape (each block ends with
          exactly one '\n'):
            '# T'        -> '<h1>T</h1>\n'   ('## ' -> h2, '### ' -> h3;
                                             '#### ' and deeper are paragraphs)
            plain line   -> '<p>...</p>\n'   (one line = one paragraph)
            '- item'     -> '<ul>\n<li>item</li>\n...\n</ul>\n' (consecutive
                                             lines grouped into one list)
            '1. item'    -> '<ol>\n<li>item</li>\n...\n</ol>\n' (same grouping)
            '> text'     -> '<blockquote>\n<p>text</p>\n...\n</blockquote>\n'
            fenced block  -> '<pre><code>...</code></pre>\n' (lines joined
                                             with '\n', no trailing newline
                                             inside; an unterminated fence
                                             is closed at end of input)
          Inline formatting (inside headings, paragraphs, list items and
          blockquotes): '**x**' -> '<strong>x</strong>', '*x*' ->
          '<em>x</em>', '`x`' -> '<code>x</code>', '[t](u)' ->
          '<a href="u">t</a>'. Single-pass left-to-right scanner; no
          nesting (markers inside an already-open span are literal text).
          Text is HTML-escaped (& < >) BEFORE inline formatting, so a
          literal '<b>' in the source is emitted as '&lt;b&gt;', never as
          a tag. Fenced code content is escaped but never inline-formatted.
          Link text is not further inline-formatted. A marker with no
          closing partner is emitted literally.
        md_escape(s: string) -> string
          Escape '&', '<', '>' to '&amp;', '&lt;', '&gt;' (in that order).
        md_inline(s: string) -> string
          Apply the inline formatting above to an already-escaped string.
        md_find(hay: string, needle: string, start: number) -> number
          Index of needle at or after start, or -1 when absent.
      Ownership note (SPEC §16): user-function arguments move, so this
      gadget never passes a bare string variable it still needs to a user
      function - it passes index/slice/call results, or a str_slice(s, 0)
      copy. Builtins borrow, so they take bare variables freely.

## License

MITNC-1.0. See [LICENSE](LICENSE).
