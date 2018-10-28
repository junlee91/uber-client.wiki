## Project setup
[`create-react-app-typescript`](https://github.com/wmonk/create-react-app-typescript)

## TypeScript configuration
[tsconfig.json](https://github.com/junlee91/uber-client/blob/master/tsconfig.json)

## What is Apollo
Apollo is a client communicates to GraphQL and this project uses [`apollo-boost`](https://www.npmjs.com/package/apollo-boost).

**Installation:** `yarn add apollo-boost graphql react-apollo`

## Configure Apollo with React
### Create ApolloClient
```
import ApolloClient from "apollo-boost";

const client = new ApolloClient({
  uri: "http://localhost:4000/graphql"
});

export default client;
```

### Set ApolloProvider
```
import React from "react";
import { ApolloProvider } from "react-apollo";
import ReactDOM from "react-dom";
import client from "./apollo";
import App from "./App";

ReactDOM.render(
  <ApolloProvider client={client}>
    <App />
  </ApolloProvider>,
  document.getElementById("root") as HTMLElement
);

```