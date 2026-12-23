Applies to any task that creates or changes a user interface.
Goal: modern, minimal, intentional. It should not look AI-generated or templated.

## Priority
Usability and accessibility come first, then style. Never sacrifice contrast, clarity, or tap targets for looks.

## Before designing
1. Follow the user's design token preference in [[09-design-token-guide]]. Tokens are optional.
2. Choose a visual direction that fits the product and audience, and record it in `context.md`. Do not default to a generic SaaS look.
3. Reuse existing components and styles, including tokens where applicable. Do not restyle what already exists.

## Minimal means
- Remove before adding. Every element must earn its place.
- Generous whitespace. Use a consistent spacing scale (for example 4/8/12/16/24/32/48).
- One accent color, used sparingly for primary actions and key states.
- A restrained neutral palette (3-5 neutrals) with strong text contrast.
- Keep accent colors restrained, especially in dark mode; check that less saturated colors still meet contrast requirements.
- Hierarchy through size, weight, and spacing, not decoration.
- Flat surfaces with thin 1px borders. Use shadows rarely and only soft ones.

## Typography
- One font family, two weights at most for most screens.
- A defined scale (for example 12/14/16/20/28/40). Body text 14-16px.
- Left-align text. Keep line length around 60-75 characters.
- Tight, short headings. No gradient text.

### Headings

- Every page, modal, drawer, and form has one clear main heading that says what the user is doing (`Add category`, `Edit product`, `Delete order`).
- The main heading is the largest text in its container. Use at least 20px for modals and forms, and 28px for pages. Use semibold weight.
- Hierarchy inside a form: heading, then one short description (14px, secondary color), then field labels (13-14px, medium weight), then helper and error text (12-13px).
- Field labels must never be the same size or weight as the heading.
- Use real heading elements (`<h1>`, `<h2>`) and connect modals to their heading with `aria-labelledby`.
- Keep the heading to 1-4 words. Start with a verb for actions.

## Layout
- Align everything to a grid. Fewer, larger sections over many small boxes.
- Use smaller gaps within related groups and larger gaps between groups, so labels, fields, and actions read in the right order.
- Do not wrap everything in cards. Use spacing and dividers first.
- Add a distinct surface only when it helps focus attention on the most important group.
- Vary layout to fit the content. Do not repeat identical card grids.
- Mobile-first, responsive, with comfortable tap targets (44px minimum).

## Components
- One icon set, one stroke weight, consistent size. Never emoji as icons.
- One radius value family (for example 6-8px). Do not round everything fully.
- Buttons: one clear primary per view, secondary and ghost styles for the rest.
- Tables and lists: clean rows, subtle dividers, no zebra stripes unless needed.

### Form fields

- Give search fields, text fields and other inputs clear labels or accessible names. Follow [[06-design-rules#Placeholders]] for placeholder text.
- Keep fields and their wrappers free of glows, shadows and decorative rings in every state, including idle, hover, active and focused.
- Show keyboard and pointer focus by changing the 1px border color. Keep the focus indicator visible with at least 3:1 contrast against adjacent colors.
- Keep the search placeholder visible whenever the field is empty, even on focus. Use at least 4.5:1 contrast against the field background. Reserve enough space for icons so they never cover the text.
- Match each search field icon's width and height to the placeholder font size. For example, pair 14px text with a 14px square icon. Center icons vertically with the text and keep button tap targets at least 44px.

### Nested corners

For a button inside a card or an image inside a frame, measure the gap from the outer edge of the container to the outer edge of the child. When both sides of a corner have equal spacing, use `gap = padding + border`. Let `R` be the outer radius.

- Up to `R / 2`, use `inner radius = R - gap` to keep the corners concentric. With a 12px radius and 4px padding, the inner radius is 8px without a border or 7px with a 1px border.
- From `R / 2` to about `1.25 * R`, keep the inner radius at `R / 2`.
- From `1.25 * R` to `2 * R`, interpolate linearly from `R / 2` to the child's usual radius (`ownRadius`). At larger gaps, use the child's usual radius.

#### Small gaps

Use the same variables for the spacing and the radius so they update together.

```css
.card {
  --radius: 12px;
  --padding: 4px;
  --border: 1px;
  border: var(--border) solid var(--border-color);
  border-radius: var(--radius);
  padding: var(--padding);
}

.card > .inner {
  border-radius: calc(var(--radius) - var(--border) - var(--padding));
}
```

#### All gap sizes

```ts
export function nestedRadius(options: {
  outerRadius: number;
  padding: number;
  border?: number;
  ownRadius: number;
}): number {
  const { outerRadius, padding, border = 0, ownRadius } = options;
  const gap = padding + border;
  const concentricRadius = outerRadius - gap;
  const minimumRadius = outerRadius / 2;

  if (concentricRadius >= minimumRadius) return concentricRadius;

  const easeStart = outerRadius * 1.25;
  const easeEnd = outerRadius * 2;

  if (gap <= easeStart) return minimumRadius;
  if (gap >= easeEnd) return ownRadius;

  const progress = (gap - easeStart) / (easeEnd - easeStart);
  return minimumRadius + (ownRadius - minimumRadius) * progress;
}
```

#### Check nested corners

- Every rounded element inside another uses a computed inner radius, not a copied one.
- The border width is included whenever the outer element has a border.
- Only change `padding` or `border` through the same variables the radius reads from, so the radius updates with them.
- A large gap (about `R / 2` or more) uses the exception, not plain subtraction.

## Motion
- Subtle and fast (150-250ms), ease-out. Purpose only: feedback and state change.
- No bouncing, floating, parallax, or looping decoration.
- Respect `prefers-reduced-motion`.

### Checkbox feedback

1. Show a pressed state immediately. Keep the value unchanged until activation. Clear the pressed state if the user cancels.
2. On activation, update the checked state immediately. Finish the checkmark transition in 150ms using `duration-feedback` and `easing-feedback` from [[09-design-token-guide]]. Skip the transition for reduced motion.
3. For task lists, strike through the completed task label as the checkmark appears. Keep the text readable. Remove the strike when unchecked. Leave labels unchanged for settings and selection.

Verify with a tap and the Space key. Toggle twice quickly and check that the mark and label match the final value.

## States
Every screen and component needs loading, empty, error, and success states. Design the empty state with a short helpful message and an action.

## Dark mode
If supported, follow the project's theming approach. Do not just invert colors. Re-check contrast.

## AI-slop blacklist (never do these)
- Purple-to-blue or rainbow gradients, gradient text, neon glows
- Glassmorphism or heavy blur used by default
- Large soft shadows on every card
- Emoji used as icons or decoration
- Centered hero with big gradient headline and two buttons
- Rows of three identical feature cards with icon, title, and description
- Fake stats, fake testimonials, lorem ipsum, or placeholder logos
- Filler copy ("Welcome back!", "Unlock the power of...", "Seamless experience")
- Random decorative blobs, orbs, grids, or sparkles
- Different radius, spacing, or colors on every component
- Using component defaults that clash with the project's visual direction

## Copy
Short, direct, specific. Say what the thing does. No hype words.

## Self-check before finishing
- [ ] Respects the user's choice about design tokens
- [ ] Could I remove any element without losing meaning?
- [ ] One clear primary action per view
- [ ] Contrast and focus states pass
- [ ] No item from the AI-slop blacklist
- [ ] Looks intentional, not like a template
- [ ] Every page, modal, and form has a clear, large main heading
