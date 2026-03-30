# Vite+ TanStack Start Monorepo

A `vite-plus` monorepo starter with a TanStack Start app and a shared `shadcn/ui` package.

## Development

Install dependencies:

```bash
vp install
```

Run the app:

```bash
vp run dev
```

Check formatting, linting, typechecking, and the production build:

```bash
vp run ready
```

Add shadcn components from the app workspace:

```bash
cd apps/web
vp dlx shadcn@latest add button -c .
```
