# Frontend

React 18 SPA for the chat app: TypeScript (strict), Webpack 5 + Babel, Apollo Client 3, React Router 6, Tailwind 3, components from `shared-ui`.

## Commands

| Task | Command |
|---|---|
| Dev server | `npm start`, which serves `http://localhost:3000` |
| Tests | `npm test` (Jest + jsdom; coverage is always collected) |
| Type check | `npx tsc --noEmit` |
| Lint | `npm run lint` (`npm run lint:fix` to auto-fix) |
| GraphQL codegen | `npm run codegen` (the backend must be running on `localhost:9000`) |
| Reinstall shared-ui | `npm run reinstall-ui` (after re-packing `../shared-ui`) |
| Production build | `npm run build` |

The npm scripts use Windows `cmd` syntax (`set`, `rmdir /s /q`). Env vars come from `.env` (`REACT_APP_*`) and are injected with `DefinePlugin`.

## Structure

```
src/
  apollo/       Apollo client: HTTP link + graphql-ws link split by operation type
  graphql/      .graphql documents: fragment/, queries/, mutations/, subscriptions/
  generated/    graphql.tsx produced by codegen; NEVER edit by hand
  pages/        route-level screens (lazy-loaded in routes/AppRoutes.tsx)
  components/   app-specific components (ChatBox, Layout, PresenseTracker, ...)
  hooks/        hooks grouped by domain: auth, common, conversations, message, participant, user
  data/         mapper classes: GraphQL DTOs to UI models (ConversationData, MessageData)
  helpers/      pure functions (date, conversation grouping); unit tested
  interfaces/   UI-side types (dtos/, types/, pagination)
  constants/    enums, pagination limits, common constants
  store/        Zustand (currently only the current user)
  routes/       AppRoutes, PrivateRoutes, PublicRoutes
```

Each folder has an `index.ts` barrel. Import through the aliases `@components`, `@pages`, `@hooks`, `@generated`, `@data`, `@helpers`, `@interfaces`, `@constants`, `@store` and `@routes`. If you add an alias, update `webpack.config.js` (`resolve.alias`), `tsconfig.json` (`paths`) and `jest.config.js` (`moduleNameMapper`).

## GraphQL workflow

1. Add or change a document in `src/graphql/`. Reuse fragments from `graphql/fragment/` (including the `response/` wrappers).
2. Run `npm run codegen`.
3. Use the generated hooks (`useXQuery`, `useXMutation`, `useXSubscription`) and types from `@generated/graphql`. Don't write `gql` operations inline in components. The exception is small cache fragments used with `readFragment`/`writeFragment`.
4. Every backend response is wrapped as `{ statusCode, message, data, error }`. Check `data`/`error` on the payload, not only GraphQL `errors`.

## State management

- **The Apollo cache is the main client state.** Server data, including the current user (`useMeQuery` with `fetchPolicy: 'cache-first'`), lives there.
- Subscription handlers update the cache directly with `cache.modify` and `cache.writeFragment`, keyed by `__typename` + `id` (see `hooks/message/useSubscribeNewMessage.ts`). Keep cache updates inside hooks, not components.
- Paginated lists use cursor pagination with `fetchMore` + `updateQuery` (see `useMyLatestConversations`, `useConversationMessages`).
- Zustand (`store/`, wrapped with `createSelectors` and read as `useXStore.use.field()`) is only for client-only state that doesn't come from the server. Don't copy server data into it.
- React context is used for cross-cutting app state (`PresenseTracker`).

## Components and styling

- Use function components with typed props (`type XProps = {...}`), a named export, and a default export. Keep logic in hooks and mapping in `data/`.
- Before building a new primitive, check `shared-ui` (`Avatar`, `Button`, `Input`, `Divider`, `ChatMessage`, `Skeleton`, `message` toast, ...). Generic, reusable UI belongs in `shared-ui`, not here.
- Style with Tailwind utility classes. The theme comes from `shared-ui/tailwind.config.js`.
- Formatting (Prettier): single quotes, no semicolons, trailing commas.

## Auth

- Auth uses a session cookie, so all requests use `credentials: 'include'`. Never store tokens in localStorage.
- `PrivateRoutes`/`PublicRoutes` gate routes on `me`.
- Google login opens a popup to the authorization endpoint. `pages/Auth/Callback` exchanges the code through the `googleLogin` mutation and returns the result to the opener with `postMessage`.
- Never put secrets in `frontend/.env`: `webpack.config.js` passes every value in it to `DefinePlugin`, not only `REACT_APP_*`, so any of them can end up in client JS. The client needs only public values, such as the Google client ID; the code exchange happens on the backend.

## Testing

- Tests go in `__tests__/` next to the code (`helpers/__tests__`, `hooks/common/__tests__`) and use `@testing-library/react` (`renderHook`).
- Prioritise tests for pure helpers, `data/` mappers and hooks with non-trivial logic.

## Conventions and gotchas

- `tsconfig` is `strict` with `noUnusedLocals`/`noUnusedParameters`. Don't add `any`.
- "Presense" (misspelled) appears in existing names. Keep it in files that already use it, and use "presence" in new names.
- Stale aliases (`@redux`, `@providers`, `@api`, `@utils`, `ui`) and the commented-out module federation config point to things that don't exist. Don't use them.
- `graphql.schema.json` at the root is stale and isn't used by codegen.
