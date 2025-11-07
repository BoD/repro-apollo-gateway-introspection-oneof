```shell
# Start subgraph
(cd subgraphs/users && npm install && npm start)&

# Start gateway
(npm install && npm start)&

# Query showing that `__Type.isOneOf` exists
curl --request POST \
    --header 'content-type: application/json' \
    --url http://localhost:4000/ \
    --data '{"query":"query PreIntrospectionQuery {\n  __type(name: \"__Type\") {\n    fields {\n      name\n    }\n  }\n}"}'

# Query showing that querying `__Type.isOneOf` crashes
curl --request POST \
    --header 'content-type: application/json' \
    --url http://localhost:4000/ \
    --data '{"query":"query IntrospectionQuery {\n  __schema {\n    types {\n      isOneOf\n    }\n  }\n}","variables":{}}'
```
