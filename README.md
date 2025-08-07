# Welcome to your New Mobile app 👋

An AI‑first Expo starter that GPT‑5 knows best. TypeScript end‑to‑end with Supabase (Auth/Postgres/RLS/Edge Functions), Superwall paywall, React Native Paper (MD3), TanStack Query, Zod, Sentry/PostHog, and streaming AI via a single Edge Function. Built to let GPT‑5 ship production‑ready mobile apps in a weekend.

## Stack tuned for AI-led development

- **App**: Expo (managed) + `expo-router` + TypeScript + EAS Build
- **Backend**: Supabase (Auth, Postgres, RLS, Storage, pgvector, Edge Functions in Deno/TS)
- **AI**: Supabase Edge Function proxy with SSE streaming; single endpoint abstracts providers
- **UI**: React Native Paper (MD3) only; no Tailwind/Nativewind to avoid class churn
- **Forms/Types**: React Hook Form + Zod; `zod` schemas = DB/API contract
- **Data fetching**: TanStack Query; minimal global state (Zustand for tiny UI bits only)
- **Analytics/Crash**: PostHog + Sentry (Expo plugin)
- **Paywall**: Superwall (Expo config plugin); entitlements gate premium screens
- **Notifications**: `expo-notifications` + Expo Push
- **Config**: `app.config.ts` + Zod-validated env; secrets only in Edge Functions
- **Offline**: TanStack Query cache + `react-native-mmkv` (skip complex offline writes in v1)

## Intro

This is an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

## Get started

1. Install dependencies

   ```bash
   pnpm install
   ```

2. Start the app

   ```bash
   pnpm expo start
   ```

In the output, you'll find options to open the app in a

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

You can start developing by editing the files inside the **app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).

## Get a fresh project

When you're ready, run:

```bash
pnpm run reset-project
```

This command will move the starter code to the **app-example** directory and create a blank **app** directory where you can start developing.

## Learn more

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.

## Join the community

Join our community of developers creating universal apps.

- [Expo on GitHub](https://github.com/expo/expo): View our open source platform and contribute.
- [Discord community](https://chat.expo.dev): Chat with Expo users and ask questions.
