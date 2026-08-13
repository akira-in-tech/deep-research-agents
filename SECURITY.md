# Security policy

## Supported version

Security fixes are applied to the latest commit on `main`.

## Reporting a vulnerability

Please use GitHub's private vulnerability reporting for this repository. Do not include API keys, connection strings, user data, or exploit details in a public issue.

## Deployment assumptions

This reference application does not authenticate the GraphQL `userId` or `sessionId` arguments. They are storage namespaces supplied by a trusted caller. A deployment exposed to untrusted clients must add authentication and authorization at an identity-aware gateway and bind those namespaces to verified claims.

Keep Anthropic, Tavily, Voyage, PostgreSQL, Redis, and Milvus credentials outside source control. Disable GraphQL Playground and TypeORM schema synchronization in production, apply migrations before startup, and restrict service network access.
