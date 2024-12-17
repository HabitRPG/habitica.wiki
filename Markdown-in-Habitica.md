# Habitica Markdown Guide
Habitica supports a modified version of Markdown for formatting text and inserting images into tasks, profiles, and messages.

_Note that Markdown formatting may not display as expected on the mobile apps._

## Table of Contents
- [Headings](#headings)
- [Styling Text](#styling-text)
- [Quoting Text](#quoting-text)
- [Code](#code)
- [Links](#links)
- [Images](#images)
- [Lists](#lists)
- [Using Emojis](#using-emojis)

## Headings
You can create a heading by adding one to three `#` symbols before your heading text. The number of `#` you use will determine the hierarchy and size of the heading.
```md
# A first-level heading
## A second-level heading
### A third-level heading
```
![](https://habitica-assets.s3.us-east-1.amazonaws.com/markdown/markdown-guide-headings-example.png)

## Styling Text
You can indicate emphasis with bold, italic, or strikethrough.
| Style                  | Syntax            | Example                                  | Output                                 |
|------------------------|-------------------|------------------------------------------|----------------------------------------|
| Bold                   | `** **`           | `**This is bold text**`                  | **This is bold text**                  |
| Italic                 | `* *` or `_ _`    | `*This text is italicized*`              | *This text is italicized*              |
| Strikethrough          | `~~ ~~`           | `~~This was mistaken text~~`             | ~~This was mistaken text~~             |
| Bold and nested italic | `** **` and `_ _` | `**This text is _extremely_ important**` | **This text is _extremely_ important** |
| All bold and italic    | `*** ***`         | `***All this text is important***`       | ***All this text is important***       |

## Quoting Text
You can quote text with a `>`.
```md
> What about second breakfast?
```
![](https://habitica-assets.s3.us-east-1.amazonaws.com/markdown/markdown-guide-quoting-text-example.png)

## Code
You can call out code with single backticks. The text within the backticks will not be formatted.
```md
This is an example of `code`.
```
![](https://habitica-assets.s3.us-east-1.amazonaws.com/markdown/markdown-guide-code-example.png)

## Links
You can create an inline link by wrapping link text in brackets `[ ]`, and then wrapping the URL in parentheses `( )`.
```md
This is a [Habitica](https://habitica.com) link.
```
![](https://habitica-assets.s3.us-east-1.amazonaws.com/markdown/markdown-guide-links-example.png)

## Images
You can display an image by adding ! and wrapping the alt text in `[ ]`. Alt text is a short description of the information in the image. Then, wrap the URL for the image in parentheses `( )`.
```md
![Pixel art of a royal purple griffin with a red and blue-tipped tail, white legs, and yellow beak.](https://habitica.com/static/presskit/Logo/Habitica%20Gryphon.png)
```
![](https://habitica-assets.s3.us-east-1.amazonaws.com/markdown/markdown-guide-images-example.png)

## Lists
You can make an unordered list by preceding one or more lines of text with `-`, `*`, or `+`.
```md
- Charmander
* Squirtle
+ Bulbasaur
```
![](https://habitica-assets.s3.us-east-1.amazonaws.com/markdown/markdown-guide-unordered-lists-example.png)

To order your list, precede each line with a number.
```md
1. Vaporeon
2. Jolteon
3. Flareon
```
![](https://habitica-assets.s3.us-east-1.amazonaws.com/markdown/markdown-guide-ordered-lists-example.png)

## Using Emojis
You can add emoji by typing `:emoji:`, the emoji name wrapped in colons.
```md
:smiley:
```
![](https://habitica-assets.s3.us-east-1.amazonaws.com/markdown/markdown-guide-emojis-example.png)