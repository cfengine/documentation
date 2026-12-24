---
layout: default
title: Environment variables
categories: [Reference, Environment variables]
---

Some environment variables change how the CFEngine components behave.
They are read from the environment of the component itself, so for daemons they must be set where the daemon is started, for example in the systemd unit.

To set environment variables for the commands `cf-agent` runs, see [`environment`][cf-agent#environment] in `body agent control`.

## Supported variables

### AVAHI_PATH

Path to the Avahi client library, for when it is not installed in a standard location.
Used by `cf-agent` when discovering a policy server, see [Automatic bootstrapping][cf-agent#Automatic bootstrapping].

### CF_SERVERD_LISTEN_QUEUE_SIZE

Length of the queue of pending connections (listen backlog) for `cf-serverd`.
Must be from `1` to `2048`.
Other values cause a warning, and the default is used.

**Default value:** 128

**Example:**

```
[Service]
Environment=CF_SERVERD_LISTEN_QUEUE_SIZE=512
```

### CFENGINE_COLOR

Set to `1` to enable colorized log output.
Any other value has no effect.
The `--color` option takes precedence.

### SOURCE_DATE_EPOCH

Date to use in generated man pages (`--manpage`), in seconds since the Unix epoch, for reproducible builds.

### TCDB_OPTIMIZE_PERCENT

How often to optimize Tokyo Cabinet databases when opening them, from `0` (never) to `100` (always).
For values in between, the chance is 1 in (100 - value) each time a database is opened.
Only has an effect in binaries built with Tokyo Cabinet, not with the default, LMDB.

**Default value:** 1

## Variables for testing only

These exist for CFEngine's own tests.
They are unsupported, can change or disappear without notice, and should not be used in production.

- `CFENGINE_TEST_OVERRIDE_WORKDIR` - Use another work directory than `/var/cfengine`, and the directories below it.
- `CFENGINE_TEST_OVERRIDE_PROCDIR` - Prefix for the path to `/proc`.
- `CFENGINE_TEST_OVERRIDE_PROCPID` - Process ID to use when looking up the component's own entry in `/proc`.
- `CFENGINE_TEST_OVERRIDE_EXTENSION_LIBRARY_DIR` - Directory to load the CFEngine Enterprise extension library from.
- `CFENGINE_TEST_OVERRIDE_EXTENSION_LIBRARY_DO_CLOSE` - Allow the extension library to be unloaded.
- `CFENGINE_TEST_PURIFY_OPENSSL` - Turn off RSA blinding when generating TLS certificates.
