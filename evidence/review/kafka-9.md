# The 9 Kafka warnings, for a person to label

Each section is one Apache Kafka issue that CoordiBu flagged on 2026-12-13: a later commit changed lines its one
commit wrote, once formatting, whitespace and comments are left out. Kafka HEAD `c342815db3`
(2026-12-13), the same as the measurement. Made by `node eval/review-kafka.ts <kafka clone>`.

**The question for each issue:** after that later commit, is what the issue promised (its summary, and what its
commit did) still true? Answer by reading the issue and the lines below, not by guessing from the numbers:

- **changed**: the later commit changed what the issue did (a fix undone, a behaviour changed, the code replaced);
- **not changed**: the issue's promise still holds (a rename, a refactor, a new parameter that keeps the behaviour);
- **can't tell**: the lines are not enough to say.

## KAFKA-20858: Refactor SubscriptionState to give cleaner separation for share groups

https://issues.apache.org/jira/browse/KAFKA-20858 · Done 2026-10-20 · its commit https://github.com/apache/kafka/commit/bfb092bbc0834048effce0a4aae1f1b4c8592d7d

### clients/src/main/java/org/apache/kafka/clients/consumer/MockShareConsumer.java

Changed by https://github.com/apache/kafka/commit/aec3926e7b1fd14253be3804cea90bb60409a0c7 (2026-10-30): MINOR: Continue refactoring of subscription state (#23956)

Line 77 of its commit:

```
-         subscriptions.subscribeToShareGroup(new HashSet<>(topics));
+         subscriptions.subscribe(new HashSet<>(topics));
```

### clients/src/main/java/org/apache/kafka/clients/consumer/internals/ShareConsumeRequestManager.java

Changed by https://github.com/apache/kafka/commit/5e15b1646861e7842ac1d6dbbfdef508c154d7ba (2026-11-17): KAFKA-21558: Resilience improvements on leadership change (#23664)

Line 172 of its commit:

```
-         for (TopicPartition partition : subscriptions.fetchablePartitions()) {
+         resolveShareSessionLeaders(cluster);
```

### clients/src/main/java/org/apache/kafka/clients/consumer/internals/ShareSubscriptionState.java

Changed by https://github.com/apache/kafka/commit/aec3926e7b1fd14253be3804cea90bb60409a0c7 (2026-10-30): MINOR: Continue refactoring of subscription state (#23956)

Line 62 of its commit:

```
-     private boolean subscribedToShareGroup;
+     /* whether the consumer is currently subscribed */
+     private boolean subscribed;
```

Line 69 of its commit:

```
-         this.subscribedToShareGroup = false;
+         this.subscribed = false;
```

Line 75 of its commit:

```
-             "subscribed=" + subscribedToShareGroup +
+             "subscribed=" + subscribed +
```

Line 85 of its commit:

```
-     public synchronized boolean subscribeToShareGroup(Set<String> topics) {
+     public synchronized boolean subscribe(Set<String> topics) {
+         subscribed = true;
```

Line 86 of its commit:

```
-         subscribedToShareGroup = true;
+     public synchronized boolean subscribe(Set<String> topics) {
+         subscribed = true;
```

Line 97 of its commit:

```
-     public synchronized boolean hasNoSubscriptionOrUserAssignment() {
+     public synchronized boolean isSubscribed() {
+         return subscribed;
```

Line 98 of its commit:

```
-         return !subscribedToShareGroup;
+     public synchronized boolean isSubscribed() {
+         return subscribed;
```

Line 142 of its commit:

```
-         return subscribedToShareGroup;
+         return subscribed;
```

Line 160 of its commit:

```
-         subscribedToShareGroup = false;
+         subscribed = false;
```

### clients/src/main/java/org/apache/kafka/clients/consumer/internals/events/ApplicationEventProcessor.java

Changed by https://github.com/apache/kafka/commit/aec3926e7b1fd14253be3804cea90bb60409a0c7 (2026-10-30): MINOR: Continue refactoring of subscription state (#23956)

Line 570 of its commit:

```
-         if (shareSubscriptions.subscribeToShareGroup(event.topics()))
+         if (shareSubscriptions.subscribe(event.topics()))
```

## KAFKA-21307: Update ShareConsumeBenchSpec with addition params to support share group  DLQ

https://issues.apache.org/jira/browse/KAFKA-21307 · Done 2026-10-20 · its commit https://github.com/apache/kafka/commit/a0d918c5b582588f9da7124d0f78409063b07517

### trogdor/src/main/java/org/apache/kafka/trogdor/workload/ShareConsumeBenchWorker.java

Changed by https://github.com/apache/kafka/commit/20fff03e76dd0ea75880a1add41b156a7eb3d326 (2026-11-06): MINOR: Retry share DLQ config setup in the share consume bench worker. (#24110)

Line 145 of its commit:

```
-             adminClient.incrementalAlterConfigs(Map.of(resource, ops)).all().get(60, TimeUnit.SECONDS);
+             Config config = adminClient.describeConfigs(List.of(resource)).all().get(ADMIN_REQUEST_TIMEOUT_SECONDS, TimeUnit.SECONDS).get(resource);
+             if (config == null) {
+                 return false;
+             }
+             for (AlterConfigOp op : ops) {
+                 ConfigEntry entry = config.get(op.configEntry().name());
+                 if (entry == null || !op.configEntry().value().equals(entry.value())) {
+                     return false;
+                 }
+             }
+             return true;
+         } catch (ExecutionException | TimeoutException e) {
+             // Not being able to read the configs just means they have to be set.
+             return false;
```

Line 146 of its commit:

```
-         } catch (Exception e) {
+             Config config = adminClient.describeConfigs(List.of(resource)).all().get(ADMIN_REQUEST_TIMEOUT_SECONDS, TimeUnit.SECONDS).get(resource);
+             if (config == null) {
+                 return false;
+             }
+             for (AlterConfigOp op : ops) {
+                 ConfigEntry entry = config.get(op.configEntry().name());
+                 if (entry == null || !op.configEntry().value().equals(entry.value())) {
+                     return false;
+                 }
+             }
+             return true;
+         } catch (ExecutionException | TimeoutException e) {
+             // Not being able to read the configs just means they have to be set.
+             return false;
```

Line 147 of its commit:

```
-             throw new RuntimeException("Failed to alter configs " + ops + " of " + resource, e);
+             Config config = adminClient.describeConfigs(List.of(resource)).all().get(ADMIN_REQUEST_TIMEOUT_SECONDS, TimeUnit.SECONDS).get(resource);
+             if (config == null) {
+                 return false;
+             }
+             for (AlterConfigOp op : ops) {
+                 ConfigEntry entry = config.get(op.configEntry().name());
+                 if (entry == null || !op.configEntry().value().equals(entry.value())) {
+                     return false;
+                 }
+             }
+             return true;
+         } catch (ExecutionException | TimeoutException e) {
+             // Not being able to read the configs just means they have to be set.
+             return false;
```

## KAFKA-21288: Add MirrorPartitionState

https://issues.apache.org/jira/browse/KAFKA-21288 · Done 2026-10-20 · its commit https://github.com/apache/kafka/commit/e149305a6589e2c22e9f24cdcc157a9daffd53e9

### server-common/src/main/java/org/apache/kafka/server/mirror/MirrorPartitionState.java

Changed by https://github.com/apache/kafka/commit/d48098b80ca7e5af266a370a1512ff88375527f2 (2026-11-25): MINOR: Enable round trip for mirror state formatter and dump log parser (#24129)

Line 98 of its commit:

```
-         switch (value) {
+         return switch (value) {
+             case 0 -> LOG_ALIGNMENT;
+             case 1 -> EPOCH_FENCING;
+             case 2 -> ULE_RECOVERY;
+             case 3 -> MIRRORING;
+             case 4 -> PAUSING;
+             case 5 -> PAUSED;
+             case 6 -> STOPPING;
+             case 7 -> STOPPED;
+             case 8 -> FAILED;
+             case -1 -> UNKNOWN;
+             default -> throw new IllegalArgumentException("Illegal mirror state: " + value);
+         };
```

Line 99 of its commit:

```
-             case 0: return LOG_ALIGNMENT;
+         return switch (value) {
+             case 0 -> LOG_ALIGNMENT;
+             case 1 -> EPOCH_FENCING;
+             case 2 -> ULE_RECOVERY;
+             case 3 -> MIRRORING;
+             case 4 -> PAUSING;
+             case 5 -> PAUSED;
+             case 6 -> STOPPING;
+             case 7 -> STOPPED;
+             case 8 -> FAILED;
+             case -1 -> UNKNOWN;
+             default -> throw new IllegalArgumentException("Illegal mirror state: " + value);
+         };
```

Line 100 of its commit:

```
-             case 1: return EPOCH_FENCING;
+         return switch (value) {
+             case 0 -> LOG_ALIGNMENT;
+             case 1 -> EPOCH_FENCING;
+             case 2 -> ULE_RECOVERY;
+             case 3 -> MIRRORING;
+             case 4 -> PAUSING;
+             case 5 -> PAUSED;
+             case 6 -> STOPPING;
+             case 7 -> STOPPED;
+             case 8 -> FAILED;
+             case -1 -> UNKNOWN;
+             default -> throw new IllegalArgumentException("Illegal mirror state: " + value);
+         };
```

Line 101 of its commit:

```
-             case 2: return ULE_RECOVERY;
+         return switch (value) {
+             case 0 -> LOG_ALIGNMENT;
+             case 1 -> EPOCH_FENCING;
+             case 2 -> ULE_RECOVERY;
+             case 3 -> MIRRORING;
+             case 4 -> PAUSING;
+             case 5 -> PAUSED;
+             case 6 -> STOPPING;
+             case 7 -> STOPPED;
+             case 8 -> FAILED;
+             case -1 -> UNKNOWN;
+             default -> throw new IllegalArgumentException("Illegal mirror state: " + value);
+         };
```

Line 102 of its commit:

```
-             case 3: return MIRRORING;
+         return switch (value) {
+             case 0 -> LOG_ALIGNMENT;
+             case 1 -> EPOCH_FENCING;
+             case 2 -> ULE_RECOVERY;
+             case 3 -> MIRRORING;
+             case 4 -> PAUSING;
+             case 5 -> PAUSED;
+             case 6 -> STOPPING;
+             case 7 -> STOPPED;
+             case 8 -> FAILED;
+             case -1 -> UNKNOWN;
+             default -> throw new IllegalArgumentException("Illegal mirror state: " + value);
+         };
```

Line 103 of its commit:

```
-             case 4: return PAUSING;
+         return switch (value) {
+             case 0 -> LOG_ALIGNMENT;
+             case 1 -> EPOCH_FENCING;
+             case 2 -> ULE_RECOVERY;
+             case 3 -> MIRRORING;
+             case 4 -> PAUSING;
+             case 5 -> PAUSED;
+             case 6 -> STOPPING;
+             case 7 -> STOPPED;
+             case 8 -> FAILED;
+             case -1 -> UNKNOWN;
+             default -> throw new IllegalArgumentException("Illegal mirror state: " + value);
+         };
```

Line 104 of its commit:

```
-             case 5: return PAUSED;
+         return switch (value) {
+             case 0 -> LOG_ALIGNMENT;
+             case 1 -> EPOCH_FENCING;
+             case 2 -> ULE_RECOVERY;
+             case 3 -> MIRRORING;
+             case 4 -> PAUSING;
+             case 5 -> PAUSED;
+             case 6 -> STOPPING;
+             case 7 -> STOPPED;
+             case 8 -> FAILED;
+             case -1 -> UNKNOWN;
+             default -> throw new IllegalArgumentException("Illegal mirror state: " + value);
+         };
```

Line 105 of its commit:

```
-             case 6: return STOPPING;
+         return switch (value) {
+             case 0 -> LOG_ALIGNMENT;
+             case 1 -> EPOCH_FENCING;
+             case 2 -> ULE_RECOVERY;
+             case 3 -> MIRRORING;
+             case 4 -> PAUSING;
+             case 5 -> PAUSED;
+             case 6 -> STOPPING;
+             case 7 -> STOPPED;
+             case 8 -> FAILED;
+             case -1 -> UNKNOWN;
+             default -> throw new IllegalArgumentException("Illegal mirror state: " + value);
+         };
```

Line 106 of its commit:

```
-             case 7: return STOPPED;
+         return switch (value) {
+             case 0 -> LOG_ALIGNMENT;
+             case 1 -> EPOCH_FENCING;
+             case 2 -> ULE_RECOVERY;
+             case 3 -> MIRRORING;
+             case 4 -> PAUSING;
+             case 5 -> PAUSED;
+             case 6 -> STOPPING;
+             case 7 -> STOPPED;
+             case 8 -> FAILED;
+             case -1 -> UNKNOWN;
+             default -> throw new IllegalArgumentException("Illegal mirror state: " + value);
+         };
```

Line 107 of its commit:

```
-             case 8: return FAILED;
+         return switch (value) {
+             case 0 -> LOG_ALIGNMENT;
+             case 1 -> EPOCH_FENCING;
+             case 2 -> ULE_RECOVERY;
+             case 3 -> MIRRORING;
+             case 4 -> PAUSING;
+             case 5 -> PAUSED;
+             case 6 -> STOPPING;
+             case 7 -> STOPPED;
+             case 8 -> FAILED;
+             case -1 -> UNKNOWN;
+             default -> throw new IllegalArgumentException("Illegal mirror state: " + value);
+         };
```

Line 108 of its commit:

```
-             case -1: return UNKNOWN;
+         return switch (value) {
+             case 0 -> LOG_ALIGNMENT;
+             case 1 -> EPOCH_FENCING;
+             case 2 -> ULE_RECOVERY;
+             case 3 -> MIRRORING;
+             case 4 -> PAUSING;
+             case 5 -> PAUSED;
+             case 6 -> STOPPING;
+             case 7 -> STOPPED;
+             case 8 -> FAILED;
+             case -1 -> UNKNOWN;
+             default -> throw new IllegalArgumentException("Illegal mirror state: " + value);
+         };
```

Line 109 of its commit:

```
-         }
+         return switch (value) {
+             case 0 -> LOG_ALIGNMENT;
+             case 1 -> EPOCH_FENCING;
+             case 2 -> ULE_RECOVERY;
+             case 3 -> MIRRORING;
+             case 4 -> PAUSING;
+             case 5 -> PAUSED;
+             case 6 -> STOPPING;
+             case 7 -> STOPPED;
+             case 8 -> FAILED;
+             case -1 -> UNKNOWN;
+             default -> throw new IllegalArgumentException("Illegal mirror state: " + value);
+         };
```

Line 110 of its commit:

```
-         throw new IllegalArgumentException("Illegal mirror state: " + value);
+         return switch (value) {
+             case 0 -> LOG_ALIGNMENT;
+             case 1 -> EPOCH_FENCING;
+             case 2 -> ULE_RECOVERY;
+             case 3 -> MIRRORING;
+             case 4 -> PAUSING;
+             case 5 -> PAUSED;
+             case 6 -> STOPPING;
+             case 7 -> STOPPED;
+             case 8 -> FAILED;
+             case -1 -> UNKNOWN;
+             default -> throw new IllegalArgumentException("Illegal mirror state: " + value);
+         };
```

## KAFKA-20391: Improve types returned by the Connect REST API

https://issues.apache.org/jira/browse/KAFKA-20391 · Done 2026-10-19 · its commit https://github.com/apache/kafka/commit/efe988d1084b61bbe1c35d4a1775b38434d43573

### connect/runtime/src/main/java/org/apache/kafka/connect/runtime/rest/resources/ConnectorsResource.java

Changed by https://github.com/apache/kafka/commit/3cb5bdee17afaecdfe2707303cd59449c8ded181 (2026-11-19): KAFKA-13976: Improve OpenAPI specs for Connect REST API (#22762)

Line 187 of its commit:

```
-     public Map<String, ActiveTopicsInfo> getConnectorActiveTopics(final @PathParam("connector") String connector) {
+     @ApiResponses({
+         @ApiResponse(
+             responseCode = "200",
+             description = "Connector active topics retrieved successfully",
+             content = @Content(
+                 mediaType = MediaType.APPLICATION_JSON,
+                 schema = @Schema(type = "object", additionalPropertiesSchema = ActiveTopicsInfo.class)
+             )
+         ),
+         @ApiResponse(
+             responseCode = "403",
+             description = "Topic tracking is disabled",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ErrorMessage.class))
+         )
+     })
+     public Map<String, ActiveTopicsInfo> getConnectorActiveTopics(final @PathParam("connector") @Parameter(description = "The name of the connector") String connector) {
```

Line 237 of its commit:

```
-     @Operation(summary = "Patch the configuration for the specified connector",
+     @Operation(
+         summary = "Patch the configuration for the specified connector",
+         requestBody = @RequestBody(
+             description = "The connector configuration patch. Properties with non-null values are updated or added, and properties with null values are removed",
+             required = true,
+             content = @Content(
+                 mediaType = MediaType.APPLICATION_JSON,
+                 schema = @Schema(type = "object"),
+                 additionalPropertiesSchema = @Schema(type = "string", nullable = true)
+             )
+         )
+     )
+     @ApiResponses({
+         @ApiResponse(
+             responseCode = "200",
+             description = "Connector configuration patched successfully",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ConnectorInfo.class))
+         ),
+         @ApiResponse(
+             responseCode = "400",
+             description = "Invalid connector configuration",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ErrorMessage.class))
+         ),
+         @ApiResponse(
+             responseCode = "404",
+             description = "Connector not found",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ErrorMessage.class))
+         ),
+         @ApiResponse(
+             responseCode = "409",
+             description = "Request cannot be completed due to a conflicting operation, such as a rebalance or concurrent configuration change",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ErrorMessage.class))
+         ),
+         @ApiResponse(
+             responseCode = "500",
+             description = "Request timed out or failed unexpectedly while patching the connector configuration",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ErrorMessage.class))
+         )
+     })
+     public ConnectorInfo patchConnectorConfig(final @PathParam("connector") @Parameter(description = "The name of the connector") String connector,
```

Line 238 of its commit:

```
-                description = "Keys with null values in the request body are removed from the connector configuration")
+     @Operation(
+         summary = "Patch the configuration for the specified connector",
+         requestBody = @RequestBody(
+             description = "The connector configuration patch. Properties with non-null values are updated or added, and properties with null values are removed",
+             required = true,
+             content = @Content(
+                 mediaType = MediaType.APPLICATION_JSON,
+                 schema = @Schema(type = "object"),
+                 additionalPropertiesSchema = @Schema(type = "string", nullable = true)
+             )
+         )
+     )
+     @ApiResponses({
+         @ApiResponse(
+             responseCode = "200",
+             description = "Connector configuration patched successfully",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ConnectorInfo.class))
+         ),
+         @ApiResponse(
+             responseCode = "400",
+             description = "Invalid connector configuration",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ErrorMessage.class))
+         ),
+         @ApiResponse(
+             responseCode = "404",
+             description = "Connector not found",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ErrorMessage.class))
+         ),
+         @ApiResponse(
+             responseCode = "409",
+             description = "Request cannot be completed due to a conflicting operation, such as a rebalance or concurrent configuration change",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ErrorMessage.class))
+         ),
+         @ApiResponse(
+             responseCode = "500",
+             description = "Request timed out or failed unexpectedly while patching the connector configuration",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ErrorMessage.class))
+         )
+     })
+     public ConnectorInfo patchConnectorConfig(final @PathParam("connector") @Parameter(description = "The name of the connector") String connector,
```

Line 239 of its commit:

```
-     public ConnectorInfo patchConnectorConfig(final @PathParam("connector") String connector,
+     @Operation(
+         summary = "Patch the configuration for the specified connector",
+         requestBody = @RequestBody(
+             description = "The connector configuration patch. Properties with non-null values are updated or added, and properties with null values are removed",
+             required = true,
+             content = @Content(
+                 mediaType = MediaType.APPLICATION_JSON,
+                 schema = @Schema(type = "object"),
+                 additionalPropertiesSchema = @Schema(type = "string", nullable = true)
+             )
+         )
+     )
+     @ApiResponses({
+         @ApiResponse(
+             responseCode = "200",
+             description = "Connector configuration patched successfully",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ConnectorInfo.class))
+         ),
+         @ApiResponse(
+             responseCode = "400",
+             description = "Invalid connector configuration",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ErrorMessage.class))
+         ),
+         @ApiResponse(
+             responseCode = "404",
+             description = "Connector not found",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ErrorMessage.class))
+         ),
+         @ApiResponse(
+             responseCode = "409",
+             description = "Request cannot be completed due to a conflicting operation, such as a rebalance or concurrent configuration change",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ErrorMessage.class))
+         ),
+         @ApiResponse(
+             responseCode = "500",
+             description = "Request timed out or failed unexpectedly while patching the connector configuration",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ErrorMessage.class))
+         )
+     })
+     public ConnectorInfo patchConnectorConfig(final @PathParam("connector") @Parameter(description = "The name of the connector") String connector,
```

### connect/runtime/src/main/java/org/apache/kafka/connect/runtime/rest/resources/LoggingResource.java

Changed by https://github.com/apache/kafka/commit/3cb5bdee17afaecdfe2707303cd59449c8ded181 (2026-11-19): KAFKA-13976: Improve OpenAPI specs for Connect REST API (#22762)

Line 84 of its commit:

```
-     public LoggerLevel getLogger(final @PathParam("logger") String namedLogger) {
+     @ApiResponses({
+         @ApiResponse(
+             responseCode = "200",
+             description = "Logger level retrieved successfully",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = LoggerLevel.class))
+         ),
+         @ApiResponse(
+             responseCode = "404",
+             description = "Logger not found",
+             content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = ErrorMessage.class))
+         )
+     })
+     public LoggerLevel getLogger(final @PathParam("logger") @Parameter(description = "The name of the logger") String namedLogger) {
```

Line 106 of its commit:

```
-     public List<String> setLevel(final @PathParam("logger") String namespace,
+     public List<String> setLevel(final @PathParam("logger") @Parameter(description = "The name of the logger") String namespace,
```

## KAFKA-14302: Infinite probing rebalance if a changelog topic got emptied

https://issues.apache.org/jira/browse/KAFKA-14302 · Done 2026-10-15 · its commit https://github.com/apache/kafka/commit/b2f85364e44abfea2bb1937d894b36edae80b968

### streams/src/main/java/org/apache/kafka/streams/processor/internals/ProcessorStateManager.java

Changed by https://github.com/apache/kafka/commit/5434bed22ab030facc47816b5f14801a096c0b54 (2026-12-02): MINOR: fix incorrect usage of "end offset" inside Kafka Streams (#24227)

Line 553 of its commit:

```
-         final Long currentOffset = storeMetadata.offset();
+         final Long storeOffset = storeMetadata.offset();
+         if (storeOffset != null && storeOffset >= lastAppliedOffset) {
```

Line 554 of its commit:

```
-         if (currentOffset != null && currentOffset >= lastAppliedOffset) {
+         final Long storeOffset = storeMetadata.offset();
+         if (storeOffset != null && storeOffset >= lastAppliedOffset) {
```

### streams/src/main/java/org/apache/kafka/streams/processor/internals/StoreChangelogReader.java

Changed by https://github.com/apache/kafka/commit/65566690ca1ddb584388c1026e2ff6673e9c6f19 (2026-10-16): MINOR: Don't block on position() when advancing standby restored offsets (#23841)

Line 804 of its commit:

```
-                     stateManager.advanceRestoredOffsetTo(storeMetadata, restoreConsumer.position(partition));
+                     stateManager.advanceRestoredOffsetTo(storeMetadata, restoreConsumer.position(partition, Duration.ZERO));
```

Line 809 of its commit:

```
-                 final long position = restoreConsumer.position(partition);
+                 final long position = restoreConsumer.position(partition, Duration.ZERO);
```

## KAFKA-21151: Extract streams group topology description orchestration into a shared runtime abstraction

https://issues.apache.org/jira/browse/KAFKA-21151 · Done 2026-10-13 · its commit https://github.com/apache/kafka/commit/22ff78304b43524c29a79b2c8073c593b8bde304

### group-coordinator/src/main/java/org/apache/kafka/coordinator/group/streams/StreamsGroupTopologyDescriptionManager.java

Changed by https://github.com/apache/kafka/commit/2bcbbb6433fbefdb4fb74a6f4e74ab92f6ac9c02 (2026-11-01): MINOR: Prefix group coordinator logs with [GroupId {}] (#24056)

Line 480 of its commit:

```
-                 log.warn("Failed to apply topology-description post-processing on the "
+                 log.warn("[GroupId {}] Failed to apply topology-description post-processing on the "
+                     + "streams group heartbeat response; returning the response unmodified.",
```

Line 481 of its commit:

```
-                     + "streams group heartbeat response for group {}; returning the response unmodified.",
+                 log.warn("[GroupId {}] Failed to apply topology-description post-processing on the "
+                     + "streams group heartbeat response; returning the response unmodified.",
```

### group-coordinator/src/main/java/org/apache/kafka/coordinator/group/streams/StreamsGroupTopologyDescriptionManager.java

Changed by https://github.com/apache/kafka/commit/8ed535f41c2a8a783e64a3b4ff9468ab682959b8 (2026-10-06): MINOR: Size hash maps and sets exactly in the group coordinator (#23721)

Line 399 of its commit:

```
-         Set<String> toFinalize = new LinkedHashSet<>(stillEligible.size());
+         Set<String> toFinalize = Utils.newLinkedHashSet(stillEligible.size());
```

## KAFKA-20998: Add HA task assignor

https://issues.apache.org/jira/browse/KAFKA-20998 · Done 2026-10-01 · its commit https://github.com/apache/kafka/commit/dbe3c9127fbc8e32425c5ea04d0af8b7656e77a7

### group-coordinator/src/main/java/org/apache/kafka/coordinator/group/streams/assignor/BalancedTaskAssignor.java

Changed by https://github.com/apache/kafka/commit/24ce9e6f3375473f5ea730fdb6ff0f57d88da1a9 (2026-10-13): KAFKA-21194 [1/N]: Place active tasks with the Sainte-Laguë method in the balanced assignor (#23755)

Line 85 of its commit:

```
-     private static final Comparator<ProcessTasks> BY_ACTIVE_LOAD =
```
(deleted)

Line 86 of its commit:

```
-         Comparator.comparingDouble(ProcessTasks::activeTaskLoad).thenComparing(ProcessTasks::processId);
```
(deleted)

Line 119 of its commit:

```
-         assignActiveStatefulTasks(processes.values(), statefulTasks);
+         // The deal refers to the processes by their index in sorted order of their ID.
+         final ProcessTasks[] processesById = processes.values().toArray(new ProcessTasks[0]);
+         final int[] period = dealPeriod(processesById);
+         dealTasks(processesById, period, 0, statefulTasks, process -> process.statefulActiveTasks);
```

Line 126 of its commit:

```
-         assignStatelessActiveTasks(processes.values(), statelessTasks);
+         // The stateless tasks come after the standbys, so that the load by which the standbys are placed counts
+         // stateful tasks only. Where they go does not depend on the standbys.
+         dealTasks(processesById, period, statefulTasks.size(), statelessTasks, process -> process.statelessActiveTasks);
```

Line 150 of its commit:

```
-     private static void assignActiveStatefulTasks(final Collection<ProcessTasks> processes,
+     private static int[] dealPeriod(final ProcessTasks[] processes) {
+         int divisor = 0;
+ 
+         for (final ProcessTasks process : processes) {
+             divisor = greatestCommonDivisor(divisor, process.capacity());
+         }
+         final int[] weights = new int[processes.length];
+         int periodLength = 0;
+         for (int i = 0; i < processes.length; i++) {
+             weights[i] = processes[i].capacity() / divisor;
+             periodLength += weights[i];
+         }
+ 
+         final int[] dealt = new int[processes.length];
+         // Orders the processes by the cost (2n + 1) / w of their next item, compared exactly by cross-multiplying,
+         // ties to the smaller index. Only a polled process changes its count, and it is offered again afterwards, so
+         // the order stays valid.
+         final PriorityQueue<Integer> processesByNextCost = new PriorityQueue<>(processes.length, (a, b) -> {
+             final int comparison = Long.compare((2L * dealt[a] + 1) * weights[b], (2L * dealt[b] + 1) * weights[a]);
+             return comparison != 0 ? comparison : Integer.compare(a, b);
+         });
+         for (int i = 0; i < processes.length; i++) {
+             processesByNextCost.add(i);
+         }
+ 
+         final int[] period = new int[periodLength];
+         for (int item = 0; item < periodLength; item++) {
+             final int process = processesByNextCost.poll();
+             period[item] = process;
+             // A process takes no more than its weight in one period, so it is not offered again once it has.
+             if (++dealt[process] < weights[process]) {
+                 processesByNextCost.add(process);
```

Line 151 of its commit:

```
-                                                   final SortedSet<TaskId> statefulTasks) {
+     private static int[] dealPeriod(final ProcessTasks[] processes) {
+         int divisor = 0;
+ 
+         for (final ProcessTasks process : processes) {
+             divisor = greatestCommonDivisor(divisor, process.capacity());
+         }
+         final int[] weights = new int[processes.length];
+         int periodLength = 0;
+         for (int i = 0; i < processes.length; i++) {
+             weights[i] = processes[i].capacity() / divisor;
+             periodLength += weights[i];
+         }
+ 
+         final int[] dealt = new int[processes.length];
+         // Orders the processes by the cost (2n + 1) / w of their next item, compared exactly by cross-multiplying,
+         // ties to the smaller index. Only a polled process changes its count, and it is offered again afterwards, so
+         // the order stays valid.
+         final PriorityQueue<Integer> processesByNextCost = new PriorityQueue<>(processes.length, (a, b) -> {
+             final int comparison = Long.compare((2L * dealt[a] + 1) * weights[b], (2L * dealt[b] + 1) * weights[a]);
+             return comparison != 0 ? comparison : Integer.compare(a, b);
+         });
+         for (int i = 0; i < processes.length; i++) {
+             processesByNextCost.add(i);
+         }
+ 
+         final int[] period = new int[periodLength];
+         for (int item = 0; item < periodLength; item++) {
+             final int process = processesByNextCost.poll();
+             period[item] = process;
+             // A process takes no more than its weight in one period, so it is not offered again once it has.
+             if (++dealt[process] < weights[process]) {
+                 processesByNextCost.add(process);
```

Line 152 of its commit:

```
-         Iterator<ProcessTasks> processIterator = null;
+     private static int[] dealPeriod(final ProcessTasks[] processes) {
+         int divisor = 0;
+ 
+         for (final ProcessTasks process : processes) {
+             divisor = greatestCommonDivisor(divisor, process.capacity());
+         }
+         final int[] weights = new int[processes.length];
+         int periodLength = 0;
+         for (int i = 0; i < processes.length; i++) {
+             weights[i] = processes[i].capacity() / divisor;
+             periodLength += weights[i];
+         }
+ 
+         final int[] dealt = new int[processes.length];
+         // Orders the processes by the cost (2n + 1) / w of their next item, compared exactly by cross-multiplying,
+         // ties to the smaller index. Only a polled process changes its count, and it is offered again afterwards, so
+         // the order stays valid.
+         final PriorityQueue<Integer> processesByNextCost = new PriorityQueue<>(processes.length, (a, b) -> {
+             final int comparison = Long.compare((2L * dealt[a] + 1) * weights[b], (2L * dealt[b] + 1) * weights[a]);
+             return comparison != 0 ? comparison : Integer.compare(a, b);
+         });
+         for (int i = 0; i < processes.length; i++) {
+             processesByNextCost.add(i);
+         }
+ 
+         final int[] period = new int[periodLength];
+         for (int item = 0; item < periodLength; item++) {
+             final int process = processesByNextCost.poll();
+             period[item] = process;
+             // A process takes no more than its weight in one period, so it is not offered again once it has.
+             if (++dealt[process] < weights[process]) {
+                 processesByNextCost.add(process);
```

Line 153 of its commit:

```
-         for (final TaskId task : statefulTasks) {
+     private static int[] dealPeriod(final ProcessTasks[] processes) {
+         int divisor = 0;
+ 
+         for (final ProcessTasks process : processes) {
+             divisor = greatestCommonDivisor(divisor, process.capacity());
+         }
+         final int[] weights = new int[processes.length];
+         int periodLength = 0;
+         for (int i = 0; i < processes.length; i++) {
+             weights[i] = processes[i].capacity() / divisor;
+             periodLength += weights[i];
+         }
+ 
+         final int[] dealt = new int[processes.length];
+         // Orders the processes by the cost (2n + 1) / w of their next item, compared exactly by cross-multiplying,
+         // ties to the smaller index. Only a polled process changes its count, and it is offered again afterwards, so
+         // the order stays valid.
+         final PriorityQueue<Integer> processesByNextCost = new PriorityQueue<>(processes.length, (a, b) -> {
+             final int comparison = Long.compare((2L * dealt[a] + 1) * weights[b], (2L * dealt[b] + 1) * weights[a]);
+             return comparison != 0 ? comparison : Integer.compare(a, b);
+         });
+         for (int i = 0; i < processes.length; i++) {
+             processesByNextCost.add(i);
+         }
+ 
+         final int[] period = new int[periodLength];
+         for (int item = 0; item < periodLength; item++) {
+             final int process = processesByNextCost.poll();
+             period[item] = process;
+             // A process takes no more than its weight in one period, so it is not offered again once it has.
+             if (++dealt[process] < weights[process]) {
+                 processesByNextCost.add(process);
```

Line 154 of its commit:

```
-             if (processIterator == null || !processIterator.hasNext()) {
+     private static int[] dealPeriod(final ProcessTasks[] processes) {
+         int divisor = 0;
+ 
+         for (final ProcessTasks process : processes) {
+             divisor = greatestCommonDivisor(divisor, process.capacity());
+         }
+         final int[] weights = new int[processes.length];
+         int periodLength = 0;
+         for (int i = 0; i < processes.length; i++) {
+             weights[i] = processes[i].capacity() / divisor;
+             periodLength += weights[i];
+         }
+ 
+         final int[] dealt = new int[processes.length];
+         // Orders the processes by the cost (2n + 1) / w of their next item, compared exactly by cross-multiplying,
+         // ties to the smaller index. Only a polled process changes its count, and it is offered again afterwards, so
+         // the order stays valid.
+         final PriorityQueue<Integer> processesByNextCost = new PriorityQueue<>(processes.length, (a, b) -> {
+             final int comparison = Long.compare((2L * dealt[a] + 1) * weights[b], (2L * dealt[b] + 1) * weights[a]);
+             return comparison != 0 ? comparison : Integer.compare(a, b);
+         });
+         for (int i = 0; i < processes.length; i++) {
+             processesByNextCost.add(i);
+         }
+ 
+         final int[] period = new int[periodLength];
+         for (int item = 0; item < periodLength; item++) {
+             final int process = processesByNextCost.poll();
+             period[item] = process;
+             // A process takes no more than its weight in one period, so it is not offered again once it has.
+             if (++dealt[process] < weights[process]) {
+                 processesByNextCost.add(process);
```

Line 155 of its commit:

```
-                 processIterator = processes.iterator();
+     private static int[] dealPeriod(final ProcessTasks[] processes) {
+         int divisor = 0;
+ 
+         for (final ProcessTasks process : processes) {
+             divisor = greatestCommonDivisor(divisor, process.capacity());
+         }
+         final int[] weights = new int[processes.length];
+         int periodLength = 0;
+         for (int i = 0; i < processes.length; i++) {
+             weights[i] = processes[i].capacity() / divisor;
+             periodLength += weights[i];
+         }
+ 
+         final int[] dealt = new int[processes.length];
+         // Orders the processes by the cost (2n + 1) / w of their next item, compared exactly by cross-multiplying,
+         // ties to the smaller index. Only a polled process changes its count, and it is offered again afterwards, so
+         // the order stays valid.
+         final PriorityQueue<Integer> processesByNextCost = new PriorityQueue<>(processes.length, (a, b) -> {
+             final int comparison = Long.compare((2L * dealt[a] + 1) * weights[b], (2L * dealt[b] + 1) * weights[a]);
+             return comparison != 0 ? comparison : Integer.compare(a, b);
+         });
+         for (int i = 0; i < processes.length; i++) {
+             processesByNextCost.add(i);
+         }
+ 
+         final int[] period = new int[periodLength];
+         for (int item = 0; item < periodLength; item++) {
+             final int process = processesByNextCost.poll();
+             period[item] = process;
+             // A process takes no more than its weight in one period, so it is not offered again once it has.
+             if (++dealt[process] < weights[process]) {
+                 processesByNextCost.add(process);
```

Line 157 of its commit:

```
-             processIterator.next().statefulActiveTasks.add(task);
```
(deleted)

Line 160 of its commit:

```
-         balanceTasksOverProcesses(processes, process -> process.statefulActiveTasks);
+     /**
+      * Hands the tasks, in their sorted order, to the processes that receive items {@code firstItem},
+      * {@code firstItem + 1}, ... of the deal.
+      */
+     private static void dealTasks(final ProcessTasks[] processes,
+                                   final int[] period,
+                                   final int firstItem,
+                                   final SortedSet<TaskId> tasks,
+                                   final Function<ProcessTasks, SortedSet<TaskId>> tasksToDeal) {
+         int position = firstItem % period.length;
+         for (final TaskId task : tasks) {
+             tasksToDeal.apply(processes[period[position]]).add(task);
+             if (++position == period.length) {
+                 position = 0;
+             }
+         }
```

Line 229 of its commit:

```
-     private static void assignStatelessActiveTasks(final Collection<ProcessTasks> processes,
```
(deleted)

Line 230 of its commit:

```
-                                                    final SortedSet<TaskId> statelessTasks) {
```
(deleted)

Line 231 of its commit:

```
-         final PriorityQueue<ProcessTasks> processesByActiveLoad = new PriorityQueue<>(BY_ACTIVE_LOAD);
```
(deleted)

Line 232 of its commit:

```
-         processesByActiveLoad.addAll(processes);
```
(deleted)

Line 234 of its commit:

```
-         for (final TaskId task : statelessTasks) {
```
(deleted)

Line 235 of its commit:

```
-             final ProcessTasks process = processesByActiveLoad.poll();
```
(deleted)

Line 236 of its commit:

```
-             process.statelessActiveTasks.add(task);
```
(deleted)

Line 237 of its commit:

```
-             processesByActiveLoad.add(process);
```
(deleted)

Line 238 of its commit:

```
-         }
```
(deleted)

Line 239 of its commit:

```
-     }
```
(deleted)

Line 371 of its commit:

```
-         private double activeTaskLoad() {
```
(deleted)

Line 372 of its commit:

```
-             return ((double) activeTaskCount()) / capacity();
```
(deleted)

Line 373 of its commit:

```
-         }
```
(deleted)

### group-coordinator/src/main/java/org/apache/kafka/coordinator/group/streams/assignor/BalancedTaskAssignor.java

Changed by https://github.com/apache/kafka/commit/8ed535f41c2a8a783e64a3b4ff9468ab682959b8 (2026-10-06): MINOR: Size hash maps and sets exactly in the group coordinator (#23721)

Line 391 of its commit:

```
-             final Map<String, Integer> taskCountByMember = new HashMap<>(capacity());
+             final Map<String, Integer> taskCountByMember = Utils.newHashMap(capacity());
+             final Map<String, Set<TaskId>> activeTasksByMember = Utils.newHashMap(capacity());
+             final Map<String, Set<TaskId>> standbyTasksByMember = Utils.newHashMap(capacity());
```

Line 392 of its commit:

```
-             final Map<String, Set<TaskId>> activeTasksByMember = new HashMap<>(capacity());
+             final Map<String, Integer> taskCountByMember = Utils.newHashMap(capacity());
+             final Map<String, Set<TaskId>> activeTasksByMember = Utils.newHashMap(capacity());
+             final Map<String, Set<TaskId>> standbyTasksByMember = Utils.newHashMap(capacity());
```

Line 393 of its commit:

```
-             final Map<String, Set<TaskId>> standbyTasksByMember = new HashMap<>(capacity());
+             final Map<String, Integer> taskCountByMember = Utils.newHashMap(capacity());
+             final Map<String, Set<TaskId>> activeTasksByMember = Utils.newHashMap(capacity());
+             final Map<String, Set<TaskId>> standbyTasksByMember = Utils.newHashMap(capacity());
```

## KAFKA-20413: Missing header-aware store variants for suppress()

https://issues.apache.org/jira/browse/KAFKA-20413 · Done 2026-09-28 · its commit https://github.com/apache/kafka/commit/b706c58dd91f2f331a91d8b94b15b0912d1a8242

### streams/src/main/java/org/apache/kafka/streams/state/internals/InMemoryTimeOrderedKeyValueChangeBuffer.java

Changed by https://github.com/apache/kafka/commit/8e51608e5c2b4c698fc579b9c5222ee4ee326405 (2026-11-24): KAFKA-16355: Fix ConcurrentModificationException in InMemoryTimeOrderedKeyValueChangeBuffer#evictWhile (#24260)

Line 458 of its commit:

```
-                 final ProcessorRecordContext bufferedContext = bufferValue.context();
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 460 of its commit:

```
-                 final K key;
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 461 of its commit:

```
-                 final Change<V> value;
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 462 of its commit:

```
-                 final ProcessorRecordContext evictionContext;
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 463 of its commit:

```
-                 if (storeHeaders) {
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 470 of its commit:

```
-                     final ValueTimestampHeaders<V> newPart = deserializeValueTimestampHeaders(bufferValue.newValue());
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 471 of its commit:

```
-                     final ValueTimestampHeaders<V> oldPart = deserializeValueTimestampHeaders(bufferValue.oldValue());
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 481 of its commit:

```
-                     final Headers newHeaders = newPart == null ? bufferedContext.headers() : newPart.headers();
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 482 of its commit:

```
-                     key = keySerde.deserializer().deserialize(changelogTopic, newHeaders, next.getKey().key().get());
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 483 of its commit:

```
-                     value = new Change<>(
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 484 of its commit:

```
-                         ValueTimestampHeaders.getValueOrNull(newPart),
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 485 of its commit:

```
-                         ValueTimestampHeaders.getValueOrNull(oldPart)
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 486 of its commit:

```
-                     );
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 489 of its commit:

```
-                     evictionContext = withHeaders(bufferedContext, newHeaders);
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 490 of its commit:

```
-                 } else {
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 493 of its commit:

```
-                     final Headers headers = bufferedContext.headers();
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 494 of its commit:

```
-                     key = keySerde.deserializer().deserialize(changelogTopic, headers, next.getKey().key().get());
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 495 of its commit:

```
-                     value = new Change<>(
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 496 of its commit:

```
-                         deserializeValue(bufferValue.newValue(), headers),
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 497 of its commit:

```
-                         deserializeValue(bufferValue.oldValue(), headers)
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 498 of its commit:

```
-                     );
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 499 of its commit:

```
-                     evictionContext = bufferedContext;
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 500 of its commit:

```
-                 }
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

Line 501 of its commit:

```
-                 callback.accept(new Eviction<K, Change<V>>(key, value, evictionContext));
+                 final Eviction<K, Change<V>> eviction = toEviction(serializedKey, bufferValue);
```

## KAFKA-21060: Make StickyAssignor aware of stateless vs stateful tasks

https://issues.apache.org/jira/browse/KAFKA-21060 · Done 2026-09-25 · its commit https://github.com/apache/kafka/commit/27f56cfc50d9afac2d036cdfda132a38a0a3cbd1

### group-coordinator/src/main/java/org/apache/kafka/coordinator/group/streams/assignor/StickyTaskAssignor.java

Changed by https://github.com/apache/kafka/commit/1990c4e8e4b8ea734a82e12b21f4cbbf5fae0ff5 (2026-11-11): KAFKA-20999: [2/N] Add rack-aware standby task assignment to sticky assignor (#23588)

Line 484 of its commit:

```
-                         int newTaskCount = prevActiveMemberProcessState.addTask(prevActiveMember.memberId, task, false, true);
+         // 1. and 2. assigning the standby tasks that make their task more rack-diverse
+         final Map<TaskId, List<ProcessState>> rackAwareStandbys = localState.rackAwareAssignmentTags.isEmpty()
+             ? Map.of()
+             : assignRackAwareStandbys(localState, standbyTasks);
```

Line 497 of its commit:

```
-                             int newTaskCount = prevStandbyMemberProcessState.addTask(prevStandbyMember.memberId, task, false, true);
+         // 3. re-assigning remaining standby tasks to clients that previously had the same task (as active or standby)
+         final ArrayList<StandbyToAssign> toLeastLoaded = new ArrayList<>(standbyTasks.size() * localState.numStandbyReplicas);
+         for (final TaskId task : standbyTasks) {
+             for (int i = rackAwareStandbys.getOrDefault(task, List.of()).size(); i < localState.numStandbyReplicas; i++) {
+                 final Member prevMember = findPrevMemberForStandby(localState, task, member -> true);
+                 if (prevMember != null) {
+                     int newTaskCount = localState.processIdToState.get(prevMember.processId).addTask(prevMember.memberId, task, false, true);
+                     maybeUpdateTotalTasksPerMember(localState, newTaskCount);
+                     continue;
```

## Labels

Fill in the label (changed, not changed or can't tell) and one line on why. Leave the rest of the file as it is.

| Issue | Label | Why |
|---|---|---|
| KAFKA-20858 | not changed | Continues the same refactor: subscribeToShareGroup/subscribedToShareGroup become subscribe/subscribed; the separate share-group state stays. The leader-resolution change is unrelated. |
| KAFKA-21307 | not changed | The DLQ params stay; the config setup now checks and retries instead of throwing, which makes the benchmark sturdier without removing what the issue added. |
| KAFKA-21288 | not changed | Same value-to-state mapping, rewritten as a switch expression. |
| KAFKA-20391 | not changed | Only adds OpenAPI annotations; the typed return types the issue introduced are unchanged. |
| KAFKA-14302 | not changed | currentOffset renamed to storeOffset with the same condition, and position() made non-blocking; the empty-changelog fix still applies. |
| KAFKA-21151 | not changed | Only a log prefix and Utils.newLinkedHashSet sizing. |
| KAFKA-20998 | changed | The active-task placement the issue wrote (round-robin plus a least-loaded queue) was replaced by a Sainte-Laguë weighted deal: the assignor still exists but distributes tasks differently. |
| KAFKA-20413 | not changed | The header-aware eviction moved into toEviction (commit 8e51608), which keeps the storeHeaders branch; the change fixes a ConcurrentModificationException. |
| KAFKA-21060 | not changed | Only standby placement changed (rack-aware); the stateful/stateless split of active tasks is untouched. |

Labelled by: José Alejandro Hernández, reviewing each case with Claude (AI assistant) as a second opinion
Date: 2026-12-16

## Freezing

Once the table is filled in, and before comparing it with anything, run
`sha256sum eval/review/kafka-9.md` (PowerShell: `Get-FileHash eval/review/kafka-9.md`), commit the file, and write
the hash in the commit message. A label changed after that shows as a different hash.
