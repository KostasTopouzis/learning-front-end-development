# Lesson 01: CSS Layout Algorithms Tasks

## Task 01, Example 01

In the example below, the context inside App is governed by a flow layout algorithm: the Filter component is a block element, and will get all the available horizontal space in its block. If we add `flex` as a class in App, then we notice the Filter element is positioned on the left, but only gets as much space as its content. This is because the algorithm governing its behavior is now a flexbox algorithm. If we want to make it stretch for the whole block space, we need to add  the `grow-1` class in Filter.

```tsx

export default function Filter() {
  return (
    <nav className="">
      <ul className="flex border gap-2 bg-indigo-200 px-2 py-1 rounded-md">
        <li>
          <a>Link 1</a>
        </li>
        <li>
          <a>Link 2</a>
        </li>
        <li>
          <a>Link 3</a>
        </li>
      </ul>
    </nav>
  );
}


function App() {
    return (
        <div className="border">
          <Filter />
        </div>
    );
}
```

---

## Task 01, Example 02

After creating the li elements with .map(), and trying to write the CSS for them, I bumped on another problem:

```tsx
export default function Filter() {
  return (
    <nav className="">
      <ul className="flex gap-2 bg-indigo-200 px-2 py-1 rounded-md text-sm">
        {options.map((option) => (
            <li key={option}>
              <a
                className="hover:bg-indigo-400 rounded p-2" // the padding option creates overflow
              >{option}
              </a>
            </li>
        ))}
      </ul>
    </nav>
  );
}
```

`p-2` creates overflow: the indigo-400 area of the a element spreads out over the limits of the indigo-200 area of the ul element. In other words, the containerr will not grow to fit the a. The child will simply overflow its container.

One solution is to change the child to an inline-block element (blocks works fine too). This changes the layout algorithm behavior to a mixed one: the element remains an inline one so it won't "break" to a new line, but it will behave like a block element in other respects: vertical padding and border will push the parent elements outside, so the element will not overflow. The total padding on the top will be: py-1 from the ul element + p-2 from the a: p-3. Another consequence is that any width of height properties will now be respected. For example, if we add `w-40` it will grow the a element to that width growing the nav's size. This may or may not be a desirable characteristic.

NOTE: Turning the <a> element into a block one works fine too without breaking into a new line. Neither does <li class="block"> break into a new line. I believe this is because their positioning is governed by the flexbox algorithm.

NOTE: I also noticed a weird quirk: when I turn the first <a> into an inline-block, the other two elements move upwards. In order to line them on the same level you need to turn all of them into inline-block elements. At this point, I don't understand the reason for this behaviour.

---

## Bonus Task: Find Preflight image rules

This is the image rule:

```css
/*
1. Make replaced elements `display: block` by default. (https://github.com/mozdevs/cssremedy/issues/14)
2. Add `vertical-align: middle` to align replaced elements more sensibly by default. (https://github.com/jensimmons/cssremedy/issues/14#issuecomment-634934210)
   This can trigger a poorly considered lint error in some tools but is included by design.
*/

img,
svg,
video,
canvas,
audio,
iframe,
embed,
object {
  display: block; /* 1 */
  vertical-align: middle; /* 2 */
}
```

Another rule is this one, affecting the behaviour of images and videos:

```css
/*
Constrain images and videos to the parent width and preserve their intrinsic aspect ratio. (https://github.com/mozdevs/cssremedy/issues/14)
*/

img,
video {
  max-width: 100%;
  height: auto;
}
```

NOTE: I don't understand what the term 'replaced elements' in the comments refer to.