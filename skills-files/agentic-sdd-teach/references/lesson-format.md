# Lesson and reference format

A lesson is one short, local HTML file that teaches one capability and gives the user a practice step with immediate feedback. A reference uses the same styling rules but has no practice step; it is the compressed artifact the user returns to.

## File naming and links

- `lessons/NNNN-slug.html`, numbered with the next unused four-digit prefix.
- `reference/<slug>.html` for durable summaries, linked from the lesson that produced them.
- Link `../assets/lesson.css` from every lesson and reference.
- Link the previous lesson, any related reference and exactly one primary source.

## Shape

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>NNNN — <lesson title></title>
  <link rel="stylesheet" href="../assets/lesson.css">
</head>
<body>
  <main>
    <p class="kicker">Lesson NNNN · <topic></p>
    <h1><one capability></h1>
    <p class="goal">After this lesson you can <observable action>.</p>
    <section aria-labelledby="why">
      <h2 id="why">Why this matters</h2>
      <p><tie to the mission></p>
    </section>
    <section aria-labelledby="idea">
      <h2 id="idea">The idea</h2>
      <p><short explanation with citations></p>
    </section>
    <section aria-labelledby="practice">
      <h2 id="practice">Practice</h2>
      <p><one task or quiz with immediate feedback></p>
    </section>
    <section aria-labelledby="source">
      <h2 id="source">Primary source</h2>
      <p><a href="<url>"><title></a></p>
    </section>
    <footer><p>Ask your teacher about anything unclear.</p></footer>
  </main>
</body>
</html>
```

## Content rules

- One capability per lesson, completable in a short sitting. Split rather than lengthen.
- Explain only as deeply as the practice needs; working memory is the constraint.
- Cite every factual claim and link the single best primary source at the end.
- Give the practice immediate, specific feedback. A quiz answer explains why it is right or wrong.
- Keep quiz options equal in word and character count, rotate the correct position, and remove formatting or ordering clues.
- Keep typography clean and print-friendly: one column, readable measure, semantic headings.
- Reuse `assets/` components; never inline a widget a second lesson would duplicate.

## Safety and portability

- No remote script, style, font, image, tracker or analytics, and no network requests from the page.
- Escape user-provided or pasted text; never inject it as markup.
- Keyboard operable, visible focus, sufficient contrast, readable at default zoom.
- Relative links only, so the workspace works offline and after being moved or committed elsewhere.
