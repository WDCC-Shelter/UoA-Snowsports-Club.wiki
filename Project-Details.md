## Tech Stack and recommended docs:

- React (google it)
   - [React Query for server state management](https://tanstack.com/query/latest/docs/framework/react/guides/queries)
   - [Sweet state for client state management](https://atlassian.github.io/react-sweet-state/)
   - [Storybook for isolated development and self-documenting code](https://storybook.js.org/tutorials/intro-to-storybook/react/en/simple-component/)
- Express (google it)
   - [tsoa](https://tsoa-community.github.io/docs/getting-started.html)
- Firebase - Auth and Firestore v9 (docs suck, google and stack overflow)
   - [Emulators](https://firebase.google.com/docs/emulator-suite)
- [Stripe](https://docs.stripe.com/development)
- [typescript](https://www.typescriptlang.org/docs/handbook/typescript-from-scratch.html)
   - [OpenAPI Typescript for swagger to ts interfaces](https://openapi-ts.pages.dev/introduction)
   - [OpenAPI Fetch for unopinionated fetching on front end, with type safety](https://openapi-ts.pages.dev/openapi-fetch/)
- [Jest](https://jestjs.io/docs/getting-started)
   - [Supertest](https://github.com/ladjs/supertest)
   - [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
  
### Recommended readings about tech stack
Typescript
- [utility types](https://www.typescriptlang.org/docs/handbook/utility-types.html)
- [generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [compiling](https://www.typescriptlang.org/docs/handbook/compiler-options.html)

Express
- [tsoa for route and documentation generation](https://tsoa-community.github.io/docs/getting-started.html)

Firebase
- [type safety in firestore](https://plainenglish.io/blog/using-firestore-with-typescript-in-the-v9-sdk-cf36851bb099)
- [basic CRUD in firestore](https://firebase.google.com/docs/firestore/query-data/get-data)
- [authentication in firebase with tokens](https://firebase.google.com/docs/auth/admin/create-custom-tokens)

Yarn
- [workspaces](https://classic.yarnpkg.com/lang/en/docs/workspaces/)

REST API
- [Layered architecture](https://www.ibm.com/topics/three-tier-architecture)
- [MVC architecture](https://www.geeksforgeeks.org/mvc-framework-introduction/)
- [HTTP Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)

## Architecture
**Note**: Contact bcho892@aucklanduni.ac.nz if you want edit access to this diagram.
![UASC Architecture](https://github.com/UoaWDCC/uasc-web/assets/100653148/aee15ed0-36c4-43f3-855f-bf6e6fdaef4d)

## No-Nos

- Don't import anything outside the directory you are working in (i.e if you are in `server` do not import modules from `client` using relative paths)