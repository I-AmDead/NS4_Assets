---
title: Markdig syntax reference for the launcher
language: en
---

# Markdig syntax reference for the launcher

[TOC]

This page is a visual smoke-test document for the launcher Markdown viewer. It covers CommonMark, GitHub Flavored Markdown, Markdig's advanced extensions, the project's `buttons`/`spoiler` containers, and the project-page HTML forms.

## Headings and inline formatting

# Heading level 1
## Heading level 2
### Heading level 3
#### Heading level 4
##### Heading level 5
###### Heading level 6

Headings receive automatic anchor IDs, and this one also has a custom ID: [jump to this heading](#custom-heading-id).

## Custom heading ID {#custom-heading-id}

**Bold**, *italic*, ***both***, ~~strikethrough~~, ++inserted text++, ==highlighted text==, ~subscript~, ^superscript^, and `inline code`.

Escapes: \*literal asterisks\*, \# literal hash, and a hard line break\
on the next line. Emoji shortcode: :rocket:.

## Links, references, and images

[Inline link](https://example.com "Link title") · <https://example.com> · <reader@example.com>

[Reference link][ref]

[ref]: https://example.com "Reference title"

![Remote image](https://raw.githubusercontent.com/I-AmDead/Mods_list/main/Mods/Secret_Trails.png "Remote image title")

## Lists and task lists

- Unordered item
  - Nested item
1. Ordered item
2. Another item

- [x] Completed task
- [ ] Open task

## Quotes, alerts, and containers

> A blockquote with **formatted** content.
>
> > A nested quote.

> [!NOTE]
> GitHub alert block.

::: spoiler Details container
This project-specific spoiler should render as a collapsible section.
:::

::: buttons
[Discord](https://discord.gg/tQNPCEC469) [GitHub](https://github.com/I-AmDead/Secret-Trails)
:::

## Code

Inline: `var answer = 42;`

```csharp
public static string Greeting(string name) => $"Hello, {name}!";
```

    Indented code block
    with two lines.

## Tables

| Left | Center | Right |
|:-----|:------:|------:|
| a    | b      | c     |

+-------+--------+
| Grid  | Table  |
+=======+========+
| first | second |
+-------+--------+

Ordered-list markers beyond decimal (`a.`, `A.`, `i.`, `I.`) are enabled by Markdig's list extras extension.

a. First alphabetic item
b. Second alphabetic item
i. First Roman item
ii. Second Roman item

## Markdig advanced extensions

*[GFM]: GitHub Flavored Markdown

GFM is an abbreviation.

Term
: Definition list description.

""A citation-style quote"".

Footnote reference[^sample].

[^sample]: Footnote text.

^^^ Figure caption
![Figure image](https://raw.githubusercontent.com/I-AmDead/Mods_list/main/Mods/Secret_Trails.png)
^^^

^^ Footer text rendered by Markdig's footer extension.

$$
\int_0^\infty e^{-x^2} dx = \frac{\sqrt{\pi}}{2}
$$

Inline math also works: $E = mc^2$.

```mermaid
graph TD
  A[Start] --> B[Finish]
```

```nomnoml
[Launcher] -> [Markdig]
```

![Embedded media](https://youtu.be/dQw4w9WgXcQ)

::: warning
Custom Markdig container.
:::

## HTML subset and Generic Attributes

<p align="center"><img src="https://raw.githubusercontent.com/I-AmDead/Mods_list/main/Mods/Secret_Trails.png" alt="Centered image" width="400"></p>

<span style="color: #e65c00;">**Orange inline text.**</span>

**# Centered heading{style="text-align: center;"}**

## Other built-in extensions

The table of contents above is generated from headings by Markdig's TOC extension. This page also exercises YAML front matter, HTML attributes, automatic heading IDs, globalization, line anchors, referral attributes, and Bootstrap HTML classes.

العربية RTL: يعالج امتداد Globalization اتجاه الفقرة تلقائيًا.

<details>
<summary>Native HTML details</summary>

Details body with **Markdown** inside.
</details>

## Other Markdig syntaxes

~~Delete~~ and ==mark==; smart punctuation: "quotes" and -- dashes...

---

This page is deliberately broad. Markdig extensions that create custom block types may also need a matching Avalonia renderer or MarkView extension before their syntax can be displayed as a visual control.
