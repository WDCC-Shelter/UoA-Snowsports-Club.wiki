https://firebase.google.com/docs/analytics

We use analytics to help us track whats going on in our app, and also help us make choices on optimisations and new features.

The way we should do this in the app is to call the `fireAnalytics` function exported from `client/src/firebase.ts`.

e.g for first time a component renders:

```tsx
  useEffect(() => {
    fireAnalytics("page_view")
  }, [])
```