- [Introduction](#introduction)
- [Development](#development)
- [Best Practices](#best-practices)
- [Examples](#examples)
- [Implementation](#implementation)

# Introduction

React Email allows you to create pretty email templates using React JSX.

# Development

To preview the development server, you can use

```
just email-dev
```

or if you would like to run the dev server manually:

```
cd email && pnpm email dev
```

# Best Practices

1. Use this base HTML component:

```tsx
    <Html
      style={{
        fontFamily:
          "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif",
      }}
    >
    // your email template here
    </Html>
```

1. Use Tailwind instead of `style` props or CSS files.

1. All prop input elements must have an `id` with the following format: `input-inputName-target`. For example: `input-verifyUrl-href` or `input-verificationCode-text`.

# Examples:

[school-email.tsx](https://github.com/tahminator/codebloom/blob/main/email/emails/school-email.tsx)

# Implementation

Traditionally, React Email requires Node.js (or the web using polyfills) in order to use the [`render`](https://react.email/docs/utilities/render) function, which converts the JSX and it's props into an HTML string:

```js
import { MyTemplate } from './email';
import { render, pretty } from '@react-email/render';

const html = await pretty(await render(<MyTemplate />));

console.log(html);
```

Instead, we use the [React Email CLI](https://react.email/docs/cli) to export the templates as regular HTML files. These files are then copied into the `static` directory of our backend, after which the backend will handle the implementation from there ([read about it here](/tahminator/codebloom/wiki/React-Email-Client))