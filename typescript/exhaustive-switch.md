# Exhaustive switch

In the default branch do `const _: never = value`. Adding a new union member then fails to compile until you handle it.
