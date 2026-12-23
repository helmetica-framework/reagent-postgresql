# postgresql

A helmetica reagent for PostgreSQL, wrapping `vshnpostgresql` as its prima materia and running on the CloudNativePG operator.

Ordering one provisions one to three PostgreSQL instances with TLS, network policies, credentials and backups.

Documentation: https://docs.helmetica.io/reagent-postgresql/

## Development

```console
$ just test        # helm lint and the offline unit tests, no cluster needed
$ just touchstone  # end to end against a running athanor, installs CloudNativePG first
$ just docs        # preview the docs
```

The CloudNativePG operator needs chrysopoeia v0.3.0 or newer (DependencyGroup `localRules`).
