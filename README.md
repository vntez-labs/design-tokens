# design-tokens

Shared CSS design tokens for **vntez** (`tokens.css`).

## Install

Add the pinned GitHub tag to your app's `package.json`:

```json
{
  "dependencies": {
    "@vntez-labs/design-tokens": "github:vntez-labs/design-tokens#v0.1.0"
  }
}
```

Then install dependencies
`npm install`

## Usage 
```css
@import "tailwindcss";
@import "tw-animate-css";
@import "shadcn/tailwind.css";

@import "@vntez-labs/design-tokens/tokens.css";
```
