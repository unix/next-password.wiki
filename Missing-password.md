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

### Ignore protection always

In the `next.config.js` file, you can specify that the `IGNORE_PASSWORD` is true:

```js
// this will remove protection in all environments
module.exports = {
  env: {
    IGNORE_PASSWORD: true,
  }
});
```

### Ignore protection in the specified environment

You can create env files such as `.env.local` / `.env.development` etc. Please refer to [the documentation of Next.js](https://nextjs.org/docs/basic-features/environment-variables) to set the environment variables in local files.


```shell
# .env.local
IGNORE_PASSWORD=true
```
