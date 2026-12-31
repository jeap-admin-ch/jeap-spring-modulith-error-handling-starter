# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.70.0] - 2026-12-31

### Changed
- Update parent from 15.9.0 to 15.9.1
- update jeap-messaging from 19.62.0 to 19.63.0
- update jeap-spring-boot-roles-anywhere-starter from 3.93.0 to 3.94.0
- update jeap-crypto from 11.57.0 to 11.58.0
- update jeap-spring-boot-vault-starter from 25.57.0 to 25.58.0
- update jeap-messaging-outbox from 19.11.0 to 19.12.0

## [1.69.0] - 2026-12-30

### Changed
- Update parent from 15.8.0 to 15.9.0
- update jeap-messaging from 19.61.0 to 19.62.0
- update jeap-spring-boot-roles-anywhere-starter from 3.92.0 to 3.93.0
- update jeap-crypto from 11.56.0 to 11.57.0
- update jeap-spring-boot-vault-starter from 25.56.0 to 25.57.0
- update jeap-messaging-outbox from 19.10.0 to 19.11.0

## [1.68.0] - 2026-12-29

### Changed
- Update parent from 15.7.0 to 15.8.0
- update jeap-messaging from 19.60.0 to 19.61.0
- update jeap-spring-boot-roles-anywhere-starter from 3.91.0 to 3.92.0
- update jeap-crypto from 11.55.0 to 11.56.0
- update jeap-spring-boot-vault-starter from 25.55.0 to 25.56.0
- update jeap-messaging-outbox from 19.9.0 to 19.10.0

## [1.67.0] - 2026-12-29

### Changed
- Update parent from 15.6.0 to 15.7.0
- update jeap-messaging from 19.59.0 to 19.60.0
- update jeap-spring-boot-roles-anywhere-starter from 3.90.0 to 3.91.0
- update jeap-crypto from 11.54.0 to 11.55.0
- update jeap-spring-boot-vault-starter from 25.54.0 to 25.55.0
- update jeap-messaging-outbox from 19.8.0 to 19.9.0

## [1.66.0] - 2026-12-26

### Changed
- Update parent from 15.5.0 to 15.6.0
- update jeap-messaging from 19.58.0 to 19.59.0
- update jeap-spring-boot-roles-anywhere-starter from 3.89.0 to 3.90.0
- update jeap-crypto from 11.53.1 to 11.54.0
- update jeap-spring-boot-vault-starter from 25.53.1 to 25.54.0
- update jeap-messaging-outbox from 19.7.0 to 19.8.0

## [1.65.0] - 2026-12-22

### Changed
- Update parent from 15.4.1 to 15.5.0
- update jeap-messaging from 19.57.0 to 19.58.0
- update jeap-spring-boot-roles-anywhere-starter from 3.88.0 to 3.89.0
- update jeap-crypto from 11.52.0 to 11.53.1
- No changes. Republished to fix a missing artifact in the previous release.
- update jeap-messaging-outbox from 19.6.0 to 19.7.0

## [1.64.0] - 2026-12-21

### Changed
- Update parent from 15.3.0 to 15.4.1
- update jeap-messaging from 19.56.0 to 19.57.0
- update jeap-spring-boot-roles-anywhere-starter from 3.87.0 to 3.88.0
- update jeap-crypto from 11.51.0 to 11.52.0
- update jeap-spring-boot-vault-starter from 25.51.0 to 25.52.0
- update jeap-messaging-outbox from 19.5.0 to 19.6.0

## [1.63.0] - 2026-12-19

### Changed
- Update parent from 15.2.0 to 15.3.0
- update jeap-messaging from 19.55.1 to 19.56.0
- update jeap-spring-boot-roles-anywhere-starter from 3.86.0 to 3.87.0
- update jeap-crypto from 11.50.0 to 11.51.0
- update jeap-spring-boot-vault-starter from 25.50.0 to 25.51.0
- update jeap-messaging-outbox from 19.4.1 to 19.5.0

## [1.62.1] - 2026-12-18
### Changed
- update jeap-messaging from 19.55.0 to 19.55.1
- Fixed flaky encryption integration tests in `jeap-messaging-confluent-schema-registry`: poll until records arrive instead of a single short poll
- update jeap-messaging-outbox from 19.4.0 to 19.4.1

## [1.62.0] - 2026-12-18

### Changed
- Update parent from 15.1.1 to 15.2.0
- update jeap-messaging from 19.54.0 to 19.55.0
- update jeap-spring-boot-roles-anywhere-starter from 3.85.0 to 3.86.0
- update jeap-crypto from 11.49.0 to 11.50.0
- update jeap-spring-boot-vault-starter from 25.49.0 to 25.50.0
- update jeap-messaging-outbox from 19.3.0 to 19.4.0

## [1.61.0] - 2026-12-17
### Changed
- update jeap-messaging-outbox from 19.2.0 to 19.3.0
- `JeapKafkaMessageCallback.onSend` is now invoked after the commit instead of while a message is put into the outbox, and no
  longer for transactions that are rolled back, e.g. in tests. See [`onSend` callbacks](https://github.com/jeap-admin-ch/jeap-messaging-outbox/blob/main/docs/sending-messages.md#onsend-callbacks).
- If the outbox is called after the commit or rollback of the surrounding transaction, it now logs an error, and it rejects
  messages with Kafka headers or of encrypted message types with a `TransactionalOutboxException`. See
  [Do not send while a transaction completes](https://github.com/jeap-admin-ch/jeap-messaging-outbox/blob/main/docs/sending-messages.md#do-not-send-while-a-transaction-completes).
- Log and exception messages about a message that could not be sent now contain its `messageId`.
- **Breaking**, only for code that creates a `TransactionalOutbox` itself: the constructor parameter
  `List<JeapKafkaMessageCallback>` was replaced by `AfterCommitMessageCallbackInvoker`, and `TransactionalOutboxConfiguration`
  was added.
- **Breaking**, only for code that implements `DeferredMessageRepository` or calls `DeferredMessage.createDeferredMessage(..)`:
  new method `isJoinedToTransaction()` and new parameter `scheduleAfter`.
- Messages sent with `sendMessage(..)` without transaction synchronization or while the transaction was already being committed
  could get stranded, i.e. they were never sent. The relay now sends them, see
  [Fallback to the relay](https://github.com/jeap-admin-ch/jeap-messaging-outbox/blob/main/docs/sending-messages.md#fallback-to-the-relay).
  - **Upgrade:** messages that are already stranded are not sent automatically, see
    [Stranded messages](https://github.com/jeap-admin-ch/jeap-messaging-outbox/blob/main/docs/failure-handling.md#stranded-messages).
- The gauge `outbox_messages_oldest_waiting_age_seconds` no longer counts stranded messages.
- Some permanent Kafka errors were not recognized as such, so the relay kept retrying the message and did not send the messages
  behind it: message too large for the topic, no write access to the topic, topic does not exist, and message rejected as invalid
  (new failure reason `INVALID_RECORD`). These messages are now marked as failed.
  - **Upgrade:** messages that have blocked the relay up to now are marked as failed, too. Resend them once the cause has been
    fixed and all instances have been upgraded.
  - **Rollback:** older versions cannot read the failure reason `INVALID_RECORD`, remove it first. See
    [Upgrade and rollback](https://github.com/jeap-admin-ch/jeap-messaging-outbox/blob/main/docs/failure-handling.md#upgrade-and-rollback).

## [1.60.0] - 2026-12-17
### Changed
- update jeap-messaging from 19.53.0 to 19.54.0
- update jeap-crypto from 11.48.0 to 11.49.0
- Improved the validation of Vault key references: the secret engine path and the key name may contain letters, digits, `_`, `-` and `.`, with path segments separated by a single `/`. The path and the key name are each limited to 512 characters. Other secret engine paths and key names are no longer supported, neither in the configuration nor when decrypting existing data.
- Vault key references are now validated when they are created, e.g. from the configuration at application startup.
- Key references and key provider ids that are not valid are no longer included in exception messages.
- update jeap-messaging-outbox from 19.1.0 to 19.2.0

## [1.59.0] - 2026-12-16

### Changed
- Update parent from 15.1.0 to 15.1.1
- update jeap-messaging from 19.52.0 to 19.53.0
- update jeap-spring-boot-roles-anywhere-starter from 3.84.0 to 3.85.0
- update jeap-crypto from 11.47.0 to 11.48.0
- update jeap-spring-boot-vault-starter from 25.48.0 to 25.49.0
- update jeap-messaging-outbox from 19.0.0 to 19.1.0

## [1.58.0] - 2026-12-16
### Changed
- update jeap-messaging from 19.51.0 to 19.52.0
- The Glue serializer fails with an explanatory `IllegalStateException` instead of a `NullPointerException` if a value of
  an encrypted message type is serialized without record headers.
- Documented the rotation of the publisher certificate and that encryption requires record headers.
- update jeap-messaging-outbox from 18.51.0 to 19.0.0
  The outbox now requires the table `deferred_message_header`. It was added to the reference DDL `docs/postgresql-reference-ddl.sql`;
  add it to the schema of your application before you update.
- Message types whose producer contract declares an `encryptionKeyId` are now signed and encrypted with jeap-crypto when they are
  put into the outbox. Previously they were stored and sent in plain text (Confluent) or could not be enqueued (Glue,
  `NullPointerException`). The signature and encryption headers are stored in `deferred_message_header` and sent unchanged by the
  relay. See [Encryption and signing](docs/encryption-and-signing.md).
- update jeap-messaging from 19.51.0 to 19.52.0.
- **Breaking:** The table `deferred_message_header` is now part of the outbox schema and required in every service, see
  [Database](docs/database.md#header-storage). Create it with a migration before you update. The application fails to start if the
  table cannot be read. The property `jeap.messaging.transactional-outbox.headers-enabled` was removed, header storage is
  always on. The built-in header repository builds its own `JdbcTemplate` from the primary `DataSource`. Services that create their
  schema with `spring.jpa.hibernate.ddl-auto` (for example in tests) need a script for this table, because it has no JPA entity.
- **Breaking:** The constructor of `TransactionalOutbox` has a new parameter `OutboxMessageHeadersRepository` and its method
  `setMessageHeadersRepository` was removed.
- **Breaking:** `OutboxMetrics.countMessagingSend` has a new parameter `boolean encrypted`, `DeferredMessageRepository` has a new method
  `findCreatedOfOldestWaitingMessage()`, and custom `MessageSerializer` implementations must implement the new method
  `isEncryptionRequired` and, if it returns `true`, override `serializeMessage(message, topic, headers)` and
  `serializeKey(key, topic, headers)` (they delegate to the old methods by default).
- Messages of encrypted types that are still plain text when the outbox is updated are signed and encrypted when they are sent,
  see [Rollout](docs/encryption-and-signing.md#rollout).
- **Rollback:** Do not roll back to 18.x while encrypted message types are in use, see
  [Rollback](docs/encryption-and-signing.md#rollback). Older instances cannot read the new failure reasons either.
- New send failure reason `ENCRYPTION_FAILED`, see [Failure handling](docs/failure-handling.md).
- New gauge `outbox_messages_oldest_waiting_age_seconds` and `encrypted` tag value on the `jeap_messaging` send metric, see
  [Metrics](docs/metrics.md).
- The header name `jeap_encrypted_value` is reserved.

## [1.57.0] - 2026-12-15

### Changed
- Update parent from 15.0.0 to 15.1.0
- update jeap-messaging from 19.50.1 to 19.51.0
- update jeap-spring-boot-roles-anywhere-starter from 3.83.0 to 3.84.0
- update jeap-crypto from 11.46.1 to 11.47.0
- update jeap-spring-boot-vault-starter from 25.47.1 to 25.48.0
- update jeap-messaging-outbox from 18.50.1 to 18.51.0

## [1.56.1] - 2026-12-15
### Changed
- update jeap-messaging from 19.50.0 to 19.50.1
- update jeap-crypto from 11.46.0 to 11.46.1
- update jeap-spring-boot-vault-starter from 25.47.0 to 25.47.1
- security-starter: read the client id of access tokens from the claims `client_id`, `azp` and `clientId` (in this order) instead of from `clientId` only. `JeapAuthenticationToken.getClientId()` and the log messages about tokens without an audience now also provide the client id for user tokens issued by Keycloak.
- security-starter: the log message about a token with a non-matching audience now identifies the token (issuer, subject, client id, context, audience).
- update jeap-messaging-outbox from 18.50.0 to 18.50.1

## [1.56.0] - 2026-12-12

### Changed
- Update parent from 14.1.0 to 15.0.0
- update jeap-messaging from 19.49.0 to 19.50.0
- update jeap-crypto from 11.45.0 to 11.46.0
- update jeap-spring-boot-vault-starter from 25.46.0 to 25.47.0
- update jeap-spring-boot-roles-anywhere-starter from 3.82.0 to 3.83.0
- update jeap-messaging-outbox from 18.49.0 to 18.50.0

## [1.55.0] - 2026-12-11
### Changed
- update jeap-messaging from 19.48.0 to 19.49.0
- update jeap-crypto from 11.44.0 to 11.45.0
- update jeap-spring-boot-vault-starter from 25.45.0 to 25.46.0
- security-starter: suppress Bearer authentication error descriptions by default (`suppress-error-description: false` opts out); retain suppressed diagnostics at DEBUG when INFO failure logging is disabled (ALVA-486).
- update jeap-messaging-outbox from 18.48.0 to 18.49.0

## [1.54.0] - 2026-12-11

### Changed
- Update parent from 14.0.0 to 14.1.0
- update jeap-messaging from 19.47.0 to 19.48.0
- update jeap-spring-boot-roles-anywhere-starter from 3.81.0 to 3.82.0
- update jeap-crypto from 11.43.0 to 11.44.0
- update jeap-spring-boot-vault-starter from 25.44.0 to 25.45.0
- update jeap-messaging-outbox from 18.47.1 to 18.48.0

## [1.53.0] - 2026-12-10

### Changed
- Update parent from 13.5.0 to 14.0.0
- update jeap-messaging from 19.46.0 to 19.46.2
- update jeap-crypto from 11.42.0 to 11.42.1
- update jeap-spring-boot-vault-starter from 25.43.0 to 25.43.1
- postgresql-aws-starter: avoid an additional DB roundtrip per NULL parameter without SQL type (JEAP-7981) by
  setting `spring.jdbc.getParameterType.ignore=true` (Spring does not detect the PostgreSQL driver behind the
  AWS JDBC Wrapper)
- update jeap-spring-boot-vault-starter from 25.43.1 to 25.43.2
- postgresql-aws-starter: fix Sonar code smell (empty methods) in the NullParameterRoundtripProbe test helper
- update jeap-messaging from 19.46.2 to 19.47.0
- update jeap-spring-boot-roles-anywhere-starter from 3.80.0 to 3.81.0
- update jeap-crypto from 11.42.1 to 11.43.0
- update jeap-spring-boot-vault-starter from 25.43.2 to 25.44.0
- update jeap-messaging-outbox from 18.47.0 to 18.47.1
- update jeap-messaging from 19.46.0 to 19.46.1
- Refactor `CertificateHelperTest` so that the lambdas passed to `assertThrows` contain a single invocation
- update jeap-messaging from 19.46.1 to 19.46.2

## [1.52.0] - 2026-12-09

### Changed
- Update parent from 13.4.0 to 13.5.0
- update jeap-messaging from 19.45.0 to 19.46.0
- update jeap-spring-boot-roles-anywhere-starter from 3.79.0 to 3.80.0
- update jeap-crypto from 11.41.0 to 11.42.0
- update jeap-spring-boot-vault-starter from 25.42.0 to 25.43.0
- update jeap-messaging-outbox from 18.46.0 to 18.47.0

## [1.51.0] - 2026-12-09
### Changed
- update jeap-messaging from 19.44.0 to 19.45.0
- Message signing: the certificates of a subscriber certificate chain can now be configured in any order, the chain is
  ordered by issuer/subject relationship before validation
- Message signing: an entry of a subscriber certificate chain can contain several certificates, e.g. a PEM bundle of
  the intermediate and the root certificate
- update jeap-messaging-outbox from 18.45.0 to 18.46.0

## [1.50.0] - 2026-12-08

### Changed
- Update parent from 13.3.0 to 13.4.0
- update jeap-messaging from 19.43.1 to 19.44.0
- update jeap-crypto from 11.40.0 to 11.41.0
- update jeap-spring-boot-vault-starter from 25.41.0 to 25.42.0
- update jeap-spring-boot-roles-anywhere-starter from 3.78.0 to 3.79.0
- update jeap-messaging-outbox from 18.44.1 to 18.45.0

## [1.49.1] - 2026-12-07
### Changed
- update jeap-messaging from 19.43.0 to 19.43.1
- jeap-messaging-avro-maven-plugin: when deploying message type artifacts, also treat Nexus rejecting the upload with a
  bare "HTTP Status: 409" as an already deployed artifact instead of failing the build
- update jeap-messaging-outbox from 18.44.0 to 18.44.1

## [1.49.0] - 2026-12-07

### Changed
- Update parent from 13.2.0 to 13.3.0
- update jeap-messaging from 19.42.0 to 19.43.0
- update jeap-spring-boot-roles-anywhere-starter from 3.77.0 to 3.78.0
- 
- update jeap-crypto from 11.39.0 to 11.40.0
- update jeap-spring-boot-vault-starter from 25.40.0 to 25.41.0
- update jeap-messaging-outbox from 18.43.0 to 18.44.0

## [1.48.0] - 2026-12-05

### Changed
- Update parent from 13.1.0 to 13.2.0
- update jeap-messaging from 19.41.0 to 19.42.0
- update jeap-spring-boot-roles-anywhere-starter from 3.76.0 to 3.77.0
- update jeap-crypto from 11.38.0 to 11.39.0
- update jeap-spring-boot-vault-starter from 25.39.0 to 25.40.0
- update jeap-messaging-outbox from 18.42.0 to 18.43.0

## [1.47.0] - 2026-12-04

### Changed
- Update parent from 13.0.0 to 13.1.0
- update jeap-messaging from 19.40.0 to 19.41.0
- update jeap-spring-boot-roles-anywhere-starter from 3.75.0 to 3.76.0
- update jeap-crypto from 11.37.0 to 11.38.0
- update jeap-spring-boot-vault-starter from 25.38.0 to 25.39.0
- update jeap-messaging-outbox from 18.41.0 to 18.42.0

## [1.46.0] - 2026-12-03

### Changed
- Update parent from 12.0.1 to 13.0.0
- update jeap-messaging from 19.39.0 to 19.40.0
- update jeap-spring-boot-roles-anywhere-starter from 3.74.0 to 3.75.0
- update jeap-crypto from 11.36.0 to 11.37.0
- update jeap-spring-boot-vault-starter from 25.37.0 to 25.38.0
- Security starter IT support (`jeap-spring-boot-security-starter-it`): depend on `io.rest-assured:json-path-gpath`
  explicitly, as REST Assured 7 no longer brings a JSON path engine along with `rest-assured`.
- jeap-messaging-avro-maven-plugin: when deploying message type artifacts, treat Nexus rejecting the upload with a bare
  "HTTP Status: 400" as an already deployed artifact instead of failing the build, so the remaining types still get
  published
- update jeap-messaging-outbox from 18.40.0 to 18.41.0

## [1.45.0] - 2026-12-02
### Changed
- update jeap-messaging from 19.38.0 to 19.39.0
- The `jeap_messaging_total` metric has a new `encrypted` (`0`/`1`) tag, so it shows per message type whether
  messages are sent and received encrypted
- `KafkaMessagingMetrics.incrementSend` and `incrementConsume` take an additional `encrypted` parameter
- update jeap-messaging-outbox from 18.39.0 to 18.40.0

## [1.44.0] - 2026-12-01

### Changed
- Update parent from 12.0.0 to 12.0.1
- Publish releases to Maven Central again
- update jeap-messaging from 19.37.0 to 19.38.0
- update jeap-spring-boot-roles-anywhere-starter from 3.73.0 to 3.74.0
- update jeap-crypto from 11.35.0 to 11.36.0
- update jeap-spring-boot-vault-starter from 25.35.0 to 25.37.0
- update jeap-messaging-outbox from 18.38.0 to 18.39.0

## [1.43.0] - 2026-11-25

### Changed
- Update parent from 11.17.0 to 12.0.0
- update jeap-messaging from 19.36.0 to 19.37.0
- update jeap-spring-boot-roles-anywhere-starter from 3.72.0 to 3.73.0
- update jeap-crypto from 11.34.0 to 11.35.0
- update jeap-spring-boot-vault-starter from 25.34.0 to 25.35.0
- Application starter: adapt the reverse proxy defaults to Spring Boot 4.2. The forwarded header strategy now
  defaults to `server.request.header.forwarded.strategy=web-server` (replacing the deprecated
  `server.forward-headers-strategy=NATIVE`), and only if the application sets neither of the two properties itself,
  so an application's own setting of either property is respected (Spring Boot refuses to start if both are set).
  The `server.tomcat.use-relative-redirects=true` default was dropped, as Spring Boot defaults to relative redirects.
- update jeap-messaging-outbox from 18.37.0 to 18.38.0

## [1.42.0] - 2026-11-21

### Changed
- Update parent from 11.16.0 to 11.17.0
- update jeap-messaging from 19.35.0 to 19.36.0
- update jeap-spring-boot-roles-anywhere-starter from 3.71.0 to 3.72.0
- update jeap-crypto from 11.33.0 to 11.34.0
- update jeap-spring-boot-vault-starter from 25.33.0 to 25.34.0
- update jeap-messaging-outbox from 18.36.0 to 18.37.0

## [1.41.0] - 2026-11-19

### Changed
- Update parent from 11.15.0 to 11.16.0
- update jeap-messaging from 19.34.0 to 19.35.0
- update jeap-spring-boot-roles-anywhere-starter from 3.70.0 to 3.71.0
- update jeap-crypto from 11.32.0 to 11.33.0
- update jeap-spring-boot-vault-starter from 25.32.0 to 25.33.0
- update jeap-messaging-outbox from 18.35.0 to 18.36.0

## [1.40.0] - 2026-11-17

### Changed
- Update parent from 11.14.0 to 11.15.0
- update jeap-messaging from 19.33.1 to 19.34.0
- update jeap-spring-boot-roles-anywhere-starter from 3.69.0 to 3.70.0
- update jeap-crypto from 11.31.0 to 11.32.0
- update jeap-spring-boot-vault-starter from 25.31.0 to 25.32.0
- update jeap-messaging-outbox from 18.34.1 to 18.35.0

## [1.39.1] - 2026-11-16
### Changed
- update jeap-messaging from 19.33.0 to 19.33.1
- How-to guides under `docs/how-tos/` for integrating Kafka into a service, declaring message contracts,
  using the idempotent message handler, configuring error handling, updating the message type registry,
  enabling message signing, switching from Confluent to AWS Glue + MSK IAM authentication, and evolving
  a self-consumed message type
- update jeap-messaging-outbox from 18.34.0 to 18.34.1

## [1.39.0] - 2026-11-14

### Changed
- Update parent from 11.13.0 to 11.14.0
- update jeap-messaging from 19.32.0 to 19.33.0
- update jeap-spring-boot-roles-anywhere-starter from 3.68.0 to 3.69.0
- update jeap-crypto from 11.30.0 to 11.31.0
- update jeap-spring-boot-vault-starter from 25.30.0 to 25.31.0
- update jeap-messaging-outbox from 18.33.0 to 18.34.0

## [1.38.0] - 2026-11-10

### Changed
- Update parent from 11.12.0 to 11.13.0
- update jeap-messaging from 19.31.0 to 19.32.0
- update jeap-spring-boot-roles-anywhere-starter from 3.67.0 to 3.68.0
- update jeap-crypto from 11.29.0 to 11.30.0
- update jeap-spring-boot-vault-starter from 25.29.0 to 25.30.0
- update jeap-messaging-outbox from 18.32.0 to 18.33.0

## [1.37.0] - 2026-11-09

### Changed
- Update parent from 11.11.0 to 11.12.0
- update jeap-messaging from 19.30.0 to 19.31.0
- update jeap-spring-boot-roles-anywhere-starter from 3.66.0 to 3.67.0
- update jeap-crypto from 11.28.0 to 11.29.0
- update jeap-spring-boot-vault-starter from 25.28.0 to 25.29.0
- update jeap-messaging-outbox from 18.31.0 to 18.32.0

## [1.36.0] - 2026-11-04
### Changed
- update jeap-messaging from 19.29.0 to 19.30.0
- Message type registry verifier compares existing schema files by the schema they define: comments,
  documentation and formatting may change, schema changes are still rejected
- Unused-import check of the message type registry verifier no longer depends on comments or formatting
- Message type registry verifier reports changed common files and changed message type schemas in one run
- Lexical errors in Avro IDL files (e.g. an unterminated comment or an invalid unicode escape such as a Windows path
  in a comment) are reported as parse errors instead of aborting the build
- update jeap-messaging-outbox from 18.30.0 to 18.31.0

## [1.35.0] - 2026-11-03

### Changed
- Update parent from 11.10.0 to 11.11.0
- update jeap-messaging from 19.28.0 to 19.29.0
- update jeap-spring-boot-roles-anywhere-starter from 3.65.0 to 3.66.0
- update jeap-crypto from 11.27.0 to 11.28.0
- update jeap-spring-boot-vault-starter from 25.27.0 to 25.28.0
- update jeap-messaging-outbox from 18.29.0 to 18.30.0

## [1.34.0] - 2026-11-03

### Changed
- Update parent from 11.9.2 to 11.10.0
- update jeap-messaging from 19.27.0 to 19.28.0
- update jeap-spring-boot-roles-anywhere-starter from 3.64.0 to 3.65.0
- update jeap-crypto from 11.26.0 to 11.27.0
- update jeap-spring-boot-vault-starter from 25.26.0 to 25.27.0
- update jeap-messaging-outbox from 18.28.0 to 18.29.0

## [1.33.0] - 2026-10-31

### Changed
- Update parent from 11.9.1 to 11.9.2
- update jeap-messaging from 19.26.0 to 19.27.0
- update jeap-spring-boot-roles-anywhere-starter from 3.63.0 to 3.64.0
- update jeap-crypto from 11.25.0 to 11.26.0
- update jeap-spring-boot-vault-starter from 25.25.0 to 25.26.0
- update jeap-messaging-outbox from 18.27.0 to 18.28.0

## [1.32.0] - 2026-10-28

### Changed
- Update parent from 11.9.0 to 11.9.1
- update jeap-messaging from 19.25.0 to 19.26.0
- update jeap-spring-boot-roles-anywhere-starter from 3.62.0 to 3.63.0
- update jeap-crypto from 11.24.0 to 11.25.0
- update jeap-spring-boot-vault-starter from 25.24.0 to 25.25.0
- update jeap-messaging-outbox from 18.26.0 to 18.27.0

## [1.31.0] - 2026-10-27

### Changed
- Update parent from 11.8.1 to 11.9.0
- update jeap-messaging from 19.24.0 to 19.25.0
- update jeap-spring-boot-roles-anywhere-starter from 3.61.0 to 3.62.0
- update jeap-crypto from 11.23.0 to 11.24.0
- update jeap-spring-boot-vault-starter from 25.23.0 to 25.24.0
- update jeap-messaging-outbox from 18.25.0 to 18.26.0

## [1.30.0] - 2026-10-27

### Changed
- Update parent from 11.8.0 to 11.8.1
- update jeap-messaging from 19.23.0 to 19.24.0
- update jeap-spring-boot-roles-anywhere-starter from 3.60.0 to 3.61.0
- update jeap-crypto from 11.22.0 to 11.23.0
- update jeap-spring-boot-vault-starter from 25.22.0 to 25.23.0
- update jeap-messaging-outbox from 18.24.0 to 18.25.0

## [1.29.0] - 2026-10-27
### Changed
- update jeap-messaging from 19.22.0 to 19.23.0
- Classify a database failover with the AWS Advanced JDBC Wrapper (`SQLException` with SQLState `08S02`) as
  `TEMPORARY`, also when it is wrapped, e.g. in a `DataAccessResourceFailureException`.
- update jeap-messaging-outbox from 18.23.0 to 18.24.0

## [1.28.0] - 2026-10-26

### Changed
- Update parent from 11.7.0 to 11.8.0
- update jeap-messaging from 19.21.0 to 19.22.0
- update jeap-spring-boot-roles-anywhere-starter from 3.59.0 to 3.60.0
- update jeap-crypto from 11.21.0 to 11.22.0
- update jeap-spring-boot-vault-starter from 25.21.0 to 25.22.0
- update jeap-messaging-outbox from 18.22.0 to 18.23.0

## [1.27.0] - 2026-10-24

### Changed
- Update parent from 11.6.0 to 11.7.0
- update jeap-messaging from 19.20.0 to 19.21.0
- update jeap-crypto from 11.20.0 to 11.21.0
- update jeap-spring-boot-vault-starter from 25.20.0 to 25.21.0
- update jeap-spring-boot-roles-anywhere-starter from 3.58.0 to 3.59.0
- update jeap-messaging-outbox from 18.21.0 to 18.22.0

## [1.26.0] - 2026-10-20

### Changed
- Update parent from 11.5.0 to 11.6.0
- update jeap-messaging from 19.19.0 to 19.20.0
- update jeap-spring-boot-roles-anywhere-starter from 3.57.0 to 3.58.0
- update jeap-crypto from 11.19.0 to 11.20.0
- update jeap-spring-boot-vault-starter from 25.19.0 to 25.20.0
- update jeap-messaging-outbox from 18.20.0 to 18.21.0

## [1.25.0] - 2026-10-17

### Changed
- Update parent from 11.4.1 to 11.5.0
- update jeap-messaging from 19.18.0 to 19.19.0
- update jeap-spring-boot-roles-anywhere-starter from 3.56.0 to 3.57.0
- update jeap-crypto from 11.18.0 to 11.19.0
- update jeap-spring-boot-vault-starter from 25.18.0 to 25.19.0
- update jeap-messaging-outbox from 18.19.0 to 18.20.0

## [1.24.0] - 2026-10-15
### Changed
- update jeap-messaging from 19.17.1 to 19.18.0
- update jeap-crypto from 11.17.0 to 11.18.0
- update jeap-spring-boot-vault-starter from 25.17.0 to 25.18.0
- Add the platform-independent `@RetryOnDatabaseFailover` annotation. Retryable failures remain
  limited to the supported AWS JDBC failover case.
- Deprecate `@RetryOnAwsJdbcFailover` in favor of `@RetryOnDatabaseFailover`; retain it as a
  compatibility alias with the same retry settings.
- update jeap-messaging-outbox from 18.18.1 to 18.19.0

## [1.23.1] - 2026-10-14
### Changed
- update jeap-messaging from 19.17.0 to 19.17.1
- Consolidate error-handling documentation and configuration, preserve consumer safety guidance, and link service setup to the EHS documentation.
- update jeap-messaging-outbox from 18.18.0 to 18.18.1

## [1.23.0] - 2026-10-13

### Changed
- Update parent from 11.4.0 to 11.4.1
- update jeap-messaging from 19.16.0 to 19.17.0
- update jeap-spring-boot-roles-anywhere-starter from 3.55.0 to 3.56.0
- update jeap-crypto from 11.16.0 to 11.17.0
- update jeap-spring-boot-vault-starter from 25.16.0 to 25.17.0
- update jeap-messaging-outbox from 18.17.0 to 18.18.0

## [1.22.0] - 2026-10-10

### Changed
- Update parent from 11.2.0 to 11.4.0
- update jeap-messaging from 19.15.2 to 19.16.0
- update jeap-spring-boot-roles-anywhere-starter from 3.54.0 to 3.55.0
- update jeap-crypto from 11.15.0 to 11.16.0
- update jeap-spring-boot-vault-starter from 25.15.0 to 25.16.0
- update jeap-messaging-outbox from 18.16.2 to 18.17.0

## [1.21.3] - 2026-10-08
### Changed
- update jeap-messaging from 19.15.1 to 19.15.2
- Removed the duplicated processing round cleanup in the contract annotation processors without changing their behaviour.
- update jeap-messaging-outbox from 18.16.1 to 18.16.2

## [1.21.2] - 2026-10-08
### Changed
- update jeap-messaging from 19.15.0 to 19.15.1
- Clean up the contract annotation processors and the schema extraction without changing their behaviour: no longer catch `Error`, and reduce the complexity of the schema classfile and source readers.
- update jeap-messaging-outbox from 18.16.0 to 18.16.1

## [1.21.1] - 2026-10-07

### Added
- Architecture documentation: a diagram of how a failed Spring Modulith publication reaches an operator and comes
  back, showing the boundary between the application's own tables and the jEAP Error Handling Service's. The
  diagram is kept as a draw.io source next to the SVG exported from it, `docs/images/failed-publication-flow.drawio`
  and `.svg`; edit the source, export it over the SVG and commit both files. The build refuses a source that was
  committed without re-exporting its image.

## [1.21.0] - 2026-10-07
### Changed
- update jeap-messaging from 19.14.0 to 19.15.0
- Generate and upload Avro schemas with message contracts without executing message classes, avoiding registry access in the Message Contract Service. Schema generation and upload can be disabled independently.
- update jeap-messaging-outbox from 18.15.0 to 18.16.0

## [1.20.0] - 2026-10-05
### Changed
- update jeap-messaging from 19.13.0 to 19.14.0
- Automatically classify known transient framework and jEAP exceptions as `TEMPORARY` for the Error Handling
  Service, with an `ExceptionTemporalityResolver` hook for application-specific classification.
- update jeap-messaging-outbox from 18.14.0 to 18.15.0

## [1.19.0] - 2026-10-05

### Changed
- Update parent from 11.1.3 to 11.2.0
- update jeap-messaging from 19.12.0 to 19.13.0
- update jeap-spring-boot-roles-anywhere-starter from 3.53.0 to 3.54.0
- update jeap-crypto from 11.14.0 to 11.15.0
- update jeap-spring-boot-vault-starter from 25.14.0 to 25.15.0
- update jeap-messaging-outbox from 18.13.0 to 18.14.0

## [1.18.0] - 2026-10-01

### Changed
- Update parent from 11.1.2 to 11.1.3
- update jeap-messaging from 19.11.0 to 19.12.0
- update jeap-spring-boot-roles-anywhere-starter from 3.52.0 to 3.53.0
- update jeap-crypto from 11.13.0 to 11.14.0
- update jeap-spring-boot-vault-starter from 25.13.0 to 25.14.0
- update jeap-messaging-outbox from 18.12.0 to 18.13.0

## [1.17.0] - 2026-10-01

### Changed
- Update parent from 11.1.1 to 11.1.2
- update jeap-messaging from 19.10.0 to 19.11.0
- update jeap-spring-boot-roles-anywhere-starter from 3.51.0 to 3.52.0
- update jeap-crypto from 11.12.0 to 11.13.0
- update jeap-spring-boot-vault-starter from 25.12.0 to 25.13.0
- update jeap-messaging-outbox from 18.11.0 to 18.12.0

## [1.16.0] - 2026-09-29

### Changed
- Update parent from 11.1.0 to 11.1.1
- update jeap-messaging from 19.9.0 to 19.10.0
- update jeap-spring-boot-roles-anywhere-starter from 3.50.0 to 3.51.0
- update jeap-crypto from 11.11.0 to 11.12.0
- update jeap-spring-boot-vault-starter from 25.11.0 to 25.12.0
- update jeap-messaging-outbox from 18.10.0 to 18.11.0

## [1.15.0] - 2026-09-26

### Changed
- Update parent from 11.0.0 to 11.1.0
- update jeap-messaging from 19.8.0 to 19.9.0
- update jeap-spring-boot-roles-anywhere-starter from 3.49.0 to 3.50.0
- update jeap-crypto from 11.10.0 to 11.11.0
- update jeap-spring-boot-vault-starter from 25.10.0 to 25.11.0
- update jeap-messaging-outbox from 18.9.0 to 18.10.0

## [1.14.0] - 2026-09-24
### Changed
- update jeap-messaging from 19.7.0 to 19.8.0
- update jeap-crypto from 11.9.0 to 11.10.0
- update jeap-spring-boot-vault-starter from 25.9.0 to 25.10.0
- Add configurable transaction retries for AWS JDBC Wrapper `FailoverSuccessSQLException` errors with SQL state
  `08S02`. Applications can opt in individual methods with `@RetryOnAwsJdbcFailover` or enable retries globally;
  every retryable top-level invocation gets a new transaction per attempt, existing `REQUIRED` transactions retain
  their atomicity, and unknown transaction outcomes are not retried.
- Retry failover errors only after observed rollback or transaction-begin failure; exclude committed attempts
  and uncertain completion outcomes, preserving checked-exception and `noRollbackFor` semantics.
- Preserve the original database failure when failover retry backoff is interrupted, attaching the interruption
  as a suppressed exception and retaining the thread's interrupt flag.
- Use the transaction context stack instead of a redundant nesting-depth counter.
- update jeap-messaging-outbox from 18.8.0 to 18.9.0

## [1.13.0] - 2026-09-22

### Changed
- Update parent from 10.0.1 to 11.0.0
- update jeap-messaging from 19.6.0 to 19.7.0
- update jeap-spring-boot-roles-anywhere-starter from 3.48.0 to 3.49.0
- update jeap-crypto from 11.8.0 to 11.9.0
- update jeap-spring-boot-vault-starter from 25.8.0 to 25.9.0
- update jeap-messaging-outbox from 18.7.0 to 18.8.0

## [1.12.0] - 2026-09-22

### Changed
- Update parent from 9.7.1 to 10.0.1
- update jeap-messaging from 19.5.0 to 19.6.0
- update jeap-spring-boot-roles-anywhere-starter from 3.46.0 to 3.48.0
- update jeap-crypto from 11.6.0 to 11.8.0
- Update parent from 10.0.0 to 10.0.1
- update jeap-spring-boot-vault-starter from 25.7.0 to 25.8.0
- update jeap-messaging-outbox from 18.6.0 to 18.7.0

## [1.11.0] - 2026-09-17

### Changed
- Update parent from 9.6.2 to 9.7.1
- Update parent from 9.6.2 to 9.7.0
- update jeap-messaging from 18.10.1 to 19.5.0
- update jeap-spring-boot-roles-anywhere-starter from 3.44.0 to 3.46.0
- update jeap-crypto from 11.4.0 to 11.6.0
- Update parent from 9.7.0 to 9.7.1
- update jeap-spring-boot-vault-starter from 25.5.0 to 25.6.0
- Configure the AWS JDBC Wrapper's HikariCP exception override so recoverable failover connections are not evicted.
- update jeap-messaging-outbox from 17.19.0 to 18.6.0
- update jeap-messaging from 19.4.0 to 19.5.0

## [1.10.1] - 2026-09-16

### Fixed

- Align Modulith failure stack-trace hashes and limits with standard jEAP Messaging error handling.

## [1.10.0] - 2026-09-15

### Changed

- Update parent from 9.6.1 to 9.6.2

## [1.9.0] - 2026-09-15

### Changed

- Update parent from 9.6.0 to 9.6.1

## [1.8.0] - 2026-09-12

### Changed

- Update parent from 9.5.0 to 9.6.0

## [1.7.0] - 2026-09-11

### Changed

- Update parent from 9.4.2 to 9.5.0

## [1.6.0] - 2026-09-10

### Changed

- Update parent from 9.4.1 to 9.4.2

## [1.5.0] - 2026-09-09

### Changed

- Update parent from 9.4.0 to 9.4.1

## [1.4.0] - 2026-09-09

### Changed

- Update parent from 9.3.0 to 9.4.0

## [1.3.1] - 2026-09-07

### Changed

- Require explicit retry/discard consumer contracts and validate their configured topics at application startup.
- Use the Messaging producer exemption for framework-owned failure events, verified through the real transactional
  outbox without a failure-event producer contract.

## [1.3.0] - 2026-09-05

### Changed

- Update parent from 9.2.2 to 9.3.0

## [1.2.1] - 2026-09-03

### Changed

- Replace the mocked tests of the starter with integration tests that run a real Spring Modulith application,
  with asynchronous and synchronous persistent listeners, PostgreSQL created from the reference DDL, the transactional
  outbox, and Kafka.
- Support asynchronous `@ApplicationModuleListener` and synchronous `@TransactionalEventListener(AFTER_COMMIT)`
  publications, and document that `max-completion-attempts` includes the first invocation of the listener.
- Make the initial delay of retry and reconciliation jobs configurable.
- Announce a new release to the jEAP parent dependency update job, so the managed version of this starter is
  updated automatically.

## [1.2.0] - 2026-09-03

### Changed

- Update parent from 9.2.1 to 9.2.2

## [1.1.0] - 2026-09-02

### Changed

- Update parent from 9.0.1 to 9.2.1

## [1.0.0] - 2026-09-01

### Added

- Add the initial starter and integration-test repository structure.
- Add Spring Modulith 2.1 compatibility tests for failure interception and targeted resubmission behavior.
- Add persistent retry and reconciliation for Spring Modulith JDBC v2 publications on PostgreSQL.
- Coordinate retry and reconciliation jobs across application instances with ShedLock.
- Add idempotent failure escalation through the jEAP transactional outbox.
- Add UUID-exact retry and discard command handling.
- Add PostgreSQL reference DDL for application-owned migrations.
- Make retry claims generation-aware and enforce the automatic retry limit atomically.
- Bind commands to the current escalation event so stale, duplicate and tokenless commands are safe no-ops.
- Lock and reload the exact failed generation before transactional escalation.
- Load only selected failed publications and reuse an application-provided `Clock`.
- Scope command consumer groups to the configured application service.
