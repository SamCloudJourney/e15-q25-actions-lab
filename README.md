# Synthetic workflow trust-boundary lab

Inert GitHub-hosted lab used to measure whether an authorized `/eval` dispatch can
cause the default-branch evaluation workflow to check out a fork pull request's
head commit and execute its candidate-controlled restore script with a repository
secret in scope.

All values are synthetic. The only secret is a random local string that has no
access to any external system. The candidate marker records only a SHA-256
fingerprint of that string, never the string itself.

Nothing here identifies a third-party repository or product.
