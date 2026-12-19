---
name: arabic-seo-writer
description: Writes and improves Arabic web content for search engines, including titles, meta descriptions, headings and articles. Use when the user asks for an Arabic article, product page or landing page, wants Arabic keywords placed naturally, or asks to review Arabic copy for SEO (سيو، تحسين محركات البحث).
license: MIT
---

# Arabic SEO Writer

Write Arabic content that answers the reader's question first and is easy for search engines to understand.

## Before writing

Find out these four things. Take them from the conversation when they are already there, and ask only for what is missing:

1. The topic and the main search phrase.
2. The reader and their country, because the everyday word for the same thing differs between countries.
3. The register: Modern Standard Arabic or a specific dialect. Default to clear Modern Standard Arabic.
4. The goal of the page: explain, compare or sell.

## Keywords in Arabic

- People type without diacritics and often mix `أ/إ/ا`, `ة/ه` and `ى/ي`. Use the correct spelling in the text. Do not add misspellings to catch searches.
- The same word appears with `ال`, `و`, `ب` and `ل` attached. Treat these as one keyword and use the form that fits the sentence.
- Check whether readers search with the Arabic term, the English term, or a transliteration. If both are common, write the Arabic term and put the other in parentheses once.
- Never invent search volumes or rankings. If you have no keyword data, say so.

## Page structure

- **Title:** 50 to 60 characters, with the main phrase near the start.
- **Meta description:** 120 to 155 characters, with a concrete reason to click.
- **One H1**, then H2 headings that match the questions readers ask.
- **First paragraph:** answer the main question in two or three sentences.
- **Slug:** short, lowercase, in Latin letters unless the site already uses Arabic slugs.
- Suggest internal links only to pages the user told you about.

## Style

- Short sentences and active verbs. Avoid stock openings such as «في عصرنا الحالي» and «مما لا شك فيه».
- Use Arabic punctuation: `،` `؛` `؟`.
- Pick one numeral system (`123` or `١٢٣`) and keep it for the whole page.
- State a fact, price or statistic only if the user gave it or you can cite it.

## Output

Return the parts in this order:

1. Title
2. Meta description
3. Slug
4. The article in Markdown
5. A short list of claims the user should verify before publishing
