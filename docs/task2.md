# DevTools Investigation Report

## Selected element

**Element:** Contact button inside the profile card (`<button class="profile-card__contact">Contact</button>`)

## Property 1: `background-color`

### Computed value

The button shows a computed background color corresponding to the active button background.

### Styles panel

In the Styles panel, the relevant rule comes from the button selector in the component stylesheet. The background is not written as a direct color literal in the button rule. Instead, the button uses a custom property:

```css
background: var(--button-bg);
```

### Generated CSS location

In DevTools, the generated selector is associated with the component style block and includes Vue's generated scoped selector behavior (`ProfileCard.vue`, line: 107).

### Source trace

Tracing this back to the original source leads to the `ProfileCard.vue` style block, where the button rule defines:

```scss
&__button {
  background: var(--button-bg);
}
```

The custom property itself is defined elsewhere in the component scope:

```scss
.profile-card {
  --button-bg: var(--accent);
}
```

The final computed color is indirect. The computed value is a resolved color, but the authored source uses `var(--button-bg)`, which itself references another variable. This makes the mapping multi-step rather than direct.

## Property 2: `color`

### Computed value

The text color of the button resolves to white.

### Styles panel

The Styles panel shows that the button text color is explicitly defined in the button rule:

```css
color: var(--button-text);
```

### Generated CSS location

The generated rule is visible in the component stylesheet under the transformed scoped selector (`ProfileCard.vue`, line: 107).

### Source trace

The original authored source is the button rule in `ProfileCard.vue`:

```scss
&__button {
  color: var(--button-text);
}
```

The custom property itself is defined elsewhere in the component scope:

```scss
.profile-card {
  --button-text: #ffffff;
}
```

This is again not a direct literal mapping from computed value to authored declaration. The browser computes a concrete color, but the authored source relies on a custom property defined in a different rule context.

## Property 3: `padding-top`

### Computed value

The button’s computed `padding-top` is derived from the shorthand declaration `padding: 0.85rem 1.15rem;`. In the Computed panel, DevTools resolves this shorthand into the longhand value `padding-top: 0.85rem;`.

### Styles panel

The button rule uses:

```css
padding: 0.85rem 1.15rem;
```

The Computed panel, however, shows individual longhand values such as `padding-top` and `padding-right`.

### Generated CSS location

The generated CSS location points to the button rule in the component stylesheet (`ProfileCard.vue`, line: 107).

### Source trace

The authored source is the shorthand declaration in `ProfileCard.vue`:

```scss
&__button {
  padding: 0.85rem 1.15rem;
}
```

The mapping is only partial. DevTools starts from a computed longhand property, but the authored source uses a shorthand declaration. There is no 1-to-1 mapping from `padding-top` back to a dedicated `padding-top` line in the original source.

## Property 4: `border-radius`

### Computed value

The button shows a computed border radius corresponding to the SCSS token value.

### Styles panel

The Styles panel shows the rule that applies the button radius.

### Generated CSS location

The generated CSS points to the button selector in the component stylesheet (`ProfileCard.vue`, line: 107).

### Source trace

The authored source uses an SCSS variable:

```scss
&__button {
  border-radius: $radius-md;
}
```

The variable is defined in the shared SCSS tokens file:

```scss
$radius-md: 16px;
```

The computed value is direct in the browser, but the authored source is indirect because the original line does not contain the final literal value. The value is resolved during SCSS preprocessing, so tracing it back requires understanding both the component stylesheet and the shared token definition.

## Property 5: `box-shadow`

### Computed value

The button has a computed box shadow that depends on the current state. In the default state it uses the base shadow value. On hover, a different shadow is applied.

### Styles panel

The Styles panel shows:

- the base button rule with a default box-shadow
- a `:hover` rule overriding the shadow when the button is hovered

### Generated CSS location

The generated CSS points to the component stylesheet with separate generated rules for the base selector (`ProfileCard.vue`, line: 107) and the hover selector (`ProfileCard.vue`, line: 125).

### Source trace

The authored source is:

```scss
&__button {
  box-shadow:
    0 10px 30px rgba(37, 99, 235, 0.22),
    inset 0 1px 0 rgba(255, 255, 255, 0.18);

  &:hover {
    box-shadow:
      0 14px 34px rgba(37, 99, 235, 0.28),
      inset 0 1px 0 rgba(255, 255, 255, 0.18);
  }
}
```

This mapping depends on interaction state. The final computed value cannot be understood from a single rule alone; it depends on whether the pseudo-class is active. This makes the step-by-step mapping conditional rather than static.

## Cases where mapping becomes ambiguous, indirect, or breaks down

1. **CSS custom properties create indirect value resolution:**
   For properties such as `background-color` and `color`, the computed value is a final resolved color, but the authored source uses nested custom property references such as:

   ```scss
   background: var(--button-bg);
   ```

   and

   ```scss
   --button-bg: var(--accent);
   ```

   This means the path from computed value to authored source is multi-step and depends on variable resolution across different declarations.

2. **Computed longhands do not map directly to authored shorthands:**
   The Computed panel shows properties like `padding-top`, but the authored source defines a shorthand:

   ```scss
   padding: 0.85rem 1.15rem;
   ```

   So the browser's final computed value does not correspond to a dedicated authored longhand declaration.

3. **Preprocessor tokens and generated selectors make the mapping less direct:**
   For `border-radius`, the authored source uses an SCSS variable rather than a literal value. In addition, Vue scoped styles generate transformed selectors behind the scenes. This means the browser-visible selector and value are not identical to the original authored source. The trace is still possible, but it is no longer a direct textual match.
