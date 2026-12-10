---
title: "Goodbye, Roving Tabindex Code: Meet the HTML `focusgroup` Attribute"
description: "Learn how the experimental HTML focusgroup attribute replaces custom roving tabindex code for accessible keyboard navigation."
date: "2026-12-10"
author: "Sujith Gunasekaran"
tags: ["Accessibility", "HTML", "Frontend Engineering", "Design Systems", "Web Development"]
medium: "https://medium.com/@sujithg1999/goodbye-roving-tabindex-code-meet-the-html-focusgroup-attribute-496d2b6a602d"
---

If you’ve ever built a toolbar, tab list, or menu, you’ve probably written the same keyboard-navigation code more than once. I certainly have.

The good news: HTML is getting a built-in way to do it, with a single attribute. It is still in the testing phase, but it is ready to try today.

## The problem: roving tabindex

Accessibility guidelines, specifically the [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/), say a group of related controls such as a toolbar should behave in a specific way:

- The whole group is **one Tab stop**. Press `Tab` once to enter it and once more to leave.
- Inside the group, users move between items with the **arrow keys**.

This pattern is called [roving tabindex](https://developer.mozilla.org/docs/Web/Accessibility/Guides/Keyboard-navigable_JavaScript_widgets#technique_1_roving_tabindex). Until now, we had to build it ourselves in JavaScript:

```html
<div role="toolbar" aria-label="Text formatting" id="toolbar">
  <button type="button" tabindex="0">Bold</button>
  <button type="button" tabindex="-1">Italic</button>
  <button type="button" tabindex="-1">Underline</button>
</div>
```

```javascript
const items = [...document.querySelectorAll('#toolbar button')];

document.getElementById('toolbar').addEventListener('keydown', (e) => {
  const i = items.indexOf(document.activeElement);
  if (i === -1) return;
  let next = i;
  if (e.key === 'ArrowRight') next = (i + 1) % items.length;
  if (e.key === 'ArrowLeft') next = (i - 1 + items.length) % items.length;
  if (next === i) return;
  items[i].tabIndex = -1;
  items[next].tabIndex = 0;
  items[next].focus();
});
```

And this is the _simple_ version. A production-ready one also has to handle items being added or removed, remembering the last focused item, and more. Most UI libraries ship their own copy of this logic.

## The solution: `focusgroup`

With the new [`focusgroup` attribute](https://developer.chrome.com/blog/focusgroup-rfc), the same toolbar becomes:

```html
<div focusgroup="toolbar" aria-label="Text formatting">
  <button type="button">Bold</button>
  <button type="button">Italic</button>
  <button type="button">Underline</button>
  <button type="button">Strikethrough</button>
</div>
```

That’s it. No JavaScript and no manual `tabindex`. The browser now handles:

- **One Tab stop** for the whole group
- **Arrow-key navigation** between items
- **Focus memory**: when you tab back in, you land on the last item you used
- **Inferred ARIA roles**, so you don’t have to add them by hand

## How the attribute works

The value is a list of tokens. The first one says what kind of widget it is, and the rest are optional modifiers:

```text
focusgroup="<behavior> [inline|block] [wrap] [nomemory]"
```

**Behavior tokens:** `toolbar`, `tablist`, `radiogroup`, `listbox`, `menu`, `menubar`

**Modifiers:**

- `inline` / `block`: sets the arrow-key direction (left/right or up/down)
- `wrap`: moving past the last item jumps back to the first
- `nomemory`: always enter at the same item instead of the last-focused one

## A more realistic example

Here is a text editor with two groups. The first is a normal toolbar. The second is a radio group where focus should always land on the _selected_ option.

```html
<!-- Formatting buttons: one Tab stop, arrows move, wraps around -->
<div focusgroup="toolbar wrap" aria-label="Text formatting">
  <button type="button" aria-pressed="false">Bold</button>
  <button type="button" aria-pressed="false">Italic</button>
  <button type="button" aria-pressed="false">Underline</button>
</div>

<!-- Alignment: always enter on the selected option -->
<div focusgroup="radiogroup wrap nomemory" aria-label="Text alignment">
  <button type="button" aria-checked="true" focusgroupstart>Align left</button>
  <button type="button" aria-checked="false">Align center</button>
  <button type="button" aria-checked="false">Align right</button>
</div>
```

Two things to notice:

1. **`focusgroupstart`** marks the item that receives focus when the user tabs into the group.
2. **`nomemory`** turns off focus memory, so the entry point is always that marked item.

Try it yourself: press `Tab` to jump between the two groups, and use the left and right arrow keys to move inside each one. You can play with a [live CodePen demo](https://codepen.io/editor/web-dot-dev/pen/01a208e6-3ba8-78c6-af45-2c1d7d81bd53/535f5b90debf9e25ea044a7766a1b756) or the [Microsoft Edge demos](https://microsoftedge.github.io/Demos/focusgroup/).

## Where it stands today

This is the important part: `focusgroup` has **limited browser availability** and is not yet part of Baseline. It works out of the box in **Chrome 150+** and **Edge 150+**, while **Firefox** and **Safari** do not support it yet. Because the specification is still evolving based on developer feedback, you will still need a JavaScript fallback if you want to use it in production today.

## Why this matters

- **Less code:** one attribute replaces a pile of boilerplate
- **Fewer accessibility bugs:** the browser handles keyboard behavior consistently
- **Easier to maintain:** no more copy-pasted keyboard logic across components

It’s a small attribute, but it takes over one of the most repeated chores in accessible UI work. If you build design systems or component libraries, it’s well worth trying now and sending feedback to the Chrome team while the design is still open.

## Further reading

- [Chrome: Request for developer feedback on focusgroup](https://developer.chrome.com/blog/focusgroup-rfc)
- [Open UI: Scoped focusgroup explainer](https://open-ui.org/components/scoped-focusgroup.explainer/)
- [CSS Wrapped 2026: focusgroup](https://chrome.dev/css-wrapped-2026/#focusgroup)
- [web.dev: focusgroup developer signal](https://github.com/web-platform-dx/developer-signals/issues/546)
