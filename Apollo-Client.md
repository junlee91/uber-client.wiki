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

### Configuring Authentication
Every time clients make `Query` or `Mutation` or `Subscription`, the ApolloClient will intercept these request objects and modify the operation context. Here, it's adding headers with `JWT` token.
```
const client = new ApolloClient({
  // all requests made by client
  request: async(operation) => {
    operation.setContext({
      headers: {
        "X-JWT": localStorage.getItem("jwt") || ""
      }
    });
  },
  ...
});
```

### defaultState
Similar to `initialState` in `redux` where it has default values such as currency, timezone, isLoggedIn, etc.
```
clientState: {
    defaults: {
      auth: {
        __typename: "Auth",
        isLoggedIn: Boolean(localStorage.getItem("jwt"))
      }
    },
    resolvers: {
      Mutation: {
        ... 
      }
    }
  },
```

**Updating defaultState**
```
Mutation: {
  logUserIn: (_, { token }, { cache }) => {
    localStorage.setItem("jwt", token);
    cache.writeData({
      data: {
        auth: {
          __typename: "Auth",
          isLoggedIn: true
        }
      }
    });
    return null;
  },
  logUserOut: (_, __, { cache }) => {
    localStorage.removeItem("jwt");
    cache.writeData({
      data: {
        __typename: "Auth",
        isLoggedIn: false
      }
    });
    return null;
  }
}
```