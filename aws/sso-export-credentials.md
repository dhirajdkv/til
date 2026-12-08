# aws configure export-credentials

After `aws sso login`, `eval "$(aws configure export-credentials --format env)"` puts the temp keys in your shell for tools that don't speak SSO.
