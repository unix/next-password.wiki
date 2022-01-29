## Error

You are using `next-password` but didn't set any password.

## Why

You are using `next-password` to protect a page in your project, but forgot to set a password, `next-password` will throw an error when you forget to set a password until you ignore or add a password.

## Solutions

### Hard code

Set the password directly in the `_middleware.ts` file with a hard code.

```ts
//_middleware.ts
initPasswordMiddleware('/home', {
  password: '123',
})
```

### Environment Variables

1. You can set the environment variables directly in the configuration file `next.config.js`:

```js
// next.config.js
module.exports = {
  env: {
    PASSWORD: 'my-password',
  }
});
```

2. You can add environment variables to your project from the [Vercel settings page](https://vercel.com/docs/concepts/projects/environment-variables).

### Ignore password

Password protection can be ignored by specifying special environment variables, which are usually tied to a specific environment:

```shell
IGNORE_PASSWORD: true
IGNORE_PASSWORD: process.env.development
```
