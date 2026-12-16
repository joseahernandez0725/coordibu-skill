# Apache Kafka open pull requests: meaning clashes, measured 2026-12-13

- trunk: `9d0410b774e04eec82bcb159b97581b17ffaf2c4`
- Open pull requests to trunk updated since 2026-11-13: 452; with a merge base in the clone: **400**
- Script: `node eval/measure-kafka-meaning.ts <kafka clone> --since 2026-11-13` (core's `meaningClashes`)

| | Pairs | Pull requests involved |
|---|---:|---:|
| all pairs compared | 79800 | 400 |
| **with a meaning clash** | **46** | 53 |

## Pairs

- #24623 × #24387: `RaftControllerNodeProvider` removed by #24623 (RaftControllerNodeProvider.java), used in BrokerServer.scala
- #24640 × #22848: `MirrorUtils` removed by #24640 (MirrorUtils.java), used in MirrorSourceTask.java
- #24640 × #22852: `MirrorUtils` removed by #24640 (MirrorUtils.java), used in MirrorSourceTask.java
- #24640 × #24511: `MirrorUtils` removed by #24640 (MirrorUtils.java), used in MirrorSourceTaskTest.java
- #24640 × #22819: `MirrorUtils` removed by #24640 (MirrorUtils.java), used in MirrorSourceTask.java
- #24640 × #24124: `MirrorUtils` removed by #24640 (MirrorUtils.java), used in CheckpointStore.java
- #24627 × #24629: `KafkaStreams` removed by #24627 (KafkaStreams.java), used in PunctuationTransactionTimeoutIntegrationTest.java
- #24627 × #21826: `KafkaStreams` removed by #24627 (KafkaStreams.java), used in ResetIntegrationTest.java
- #24627 × #22725: `subtopologyToTopicsInfo` changed by #24627 (InternalTopologyBuilder.java), used in MultiPartitionTopologyPlan.java; `TaskConfig` removed by #24627 (TopologyConfig.java), used in MultiPartitionRuntime.java
- #24627 × #24379: `getTaskConfig` removed by #24627 (TopologyConfig.java), used in TaskManagerTest.java
- #24624 × #24529: `TaskId` removed by #24624 (TaskId.java), used in MeteredVersionedKeyValueStoreWithHeadersTest.java
- #23483 × #24538: `extensionBytesNeeded` changed by #24538 (ChunkedProducerBatch.java), used in ChunkedProducerBatch.java; `tryAppend` changed by #24538 (ChunkedProducerBatch.java), used in ChunkedProducerBatch.java
- #23483 × #23754: `ChunkedByteBufferOutputStream` changed by #23483 (ChunkedByteBufferOutputStream.java), used in ChunkedRecordAccumulatorTest.java; `ChunkedProducerBatch` changed by #23754 (ChunkedProducerBatch.java), used in ChunkedRecordAccumulatorTest.java; `MemoryRecordsBuilder` changed by #23754 (MemoryRecordsBuilder.java), used in ChunkedRecordAccumulatorTest.java; `stream` removed by #23754 (ChunkedProducerBatch.java), used in ChunkedProducerBatch.java
- #23483 × #24302: `ChunkedByteBufferOutputStream` changed by #23483 (ChunkedByteBufferOutputStream.java), used in ChunkedByteBufferOutputStreamTest.java; `throwIfChunksNeededExceedsPool` removed by #24302 (BufferPool.java), used in BufferPool.java
- #22531 × #22669: `Builder` removed by #22669 (RaftClientTestContext.java), used in KafkaRaftClientReconfigTest.java; `isAtLeast` removed by #22669 (RaftClientTestContext.java), used in RaftClientTestContext.java
- #22531 × #23136: `Builder` removed by #23136 (RaftClientTestContext.java), used in KafkaRaftClientReconfigTest.java; `isAtLeast` removed by #23136 (RaftClientTestContext.java), used in RaftClientTestContext.java
- #23569 × #22345: `filterPartitions` removed by #22345 (RemoteLogManager.java), used in RemoteLogManager.java
- #24387 × #24335: `Metrics` changed by #24335 (Metrics.java), used in KafkaRaftManagerTest.java
- #24586 × #24335: `Metrics` changed by #24335 (Metrics.java), used in RateWindowBatchBenchmark.java
- #24584 × #22345: `StopPartition` changed by #24584 (StopPartition.java), used in ConfigHandler.scala
- #24373 × #23924: `pick` changed by #24373 (RackAwareStandbyPicker.java), used in BalancedTaskAssignor.java; `Pick` changed by #24373 (RackAwareStandbyPicker.java), used in BalancedTaskAssignor.java
- #24291 × #24312: `ListenerContext` changed by #24291 (ConsumerSubscriptionState.java), used in ConsumerSubscriptionState.java
- #24380 × #23803: `assignedTaskLoad` removed by #23803 (BalancedTaskAssignor.java), used in BalancedTaskAssignor.java; `processId` removed by #23803 (BalancedTaskAssignor.java), used in BalancedTaskAssignor.java; `ProcessTasks` removed by #23803 (BalancedTaskAssignor.java), used in BalancedTaskAssignor.java
- #24552 × #24335: `Metrics` changed by #24335 (Metrics.java), used in ThreadCacheTest.java
- #24538 × #24512: `appendWithOffset` removed by #24512 (MemoryRecordsBuilder.java), used in MemoryRecordsBuilder.java; `estimatedBytesWritten` removed by #24512 (MemoryRecordsBuilder.java), used in MemoryRecordsBuilder.java; `nextRecordSizeInBytes` removed by #24512 (MemoryRecordsBuilder.java), used in MemoryRecordsBuilder.java; `nextSequentialOffset` removed by #24512 (MemoryRecordsBuilder.java), used in MemoryRecordsBuilder.java
- #24538 × #23754: `appendWithOffset` removed by #23754 (MemoryRecordsBuilder.java), used in MemoryRecordsBuilder.java; `estimatedBytesWritten` removed by #23754 (MemoryRecordsBuilder.java), used in MemoryRecordsBuilder.java; `MemoryRecordsBuilder` changed by #23754 (MemoryRecordsBuilder.java), used in MemoryRecordsBuilderTest.java; `nextRecordSizeInBytes` removed by #23754 (MemoryRecordsBuilder.java), used in MemoryRecordsBuilder.java; `nextSequentialOffset` removed by #23754 (MemoryRecordsBuilder.java), used in MemoryRecordsBuilder.java
- #23969 × #24196: `countActiveTasks` changed by #23969 (AssignmentRefiner.java), used in AssignmentRefiner.java; `countActiveTasks` changed by #24196 (AssignmentRefiner.java), used in AssignmentRefiner.java; `forEachStatefulActiveTask` changed by #23969 (AssignmentRefinerImpl.java), used in AssignmentRefinerImpl.java; `forEachStatefulActiveTask` changed by #24196 (AssignmentRefinerImpl.java), used in AssignmentRefinerImpl.java; `forEachStatefulTask` changed by #23969 (AssignmentRefinerImpl.java), used in AssignmentRefinerImpl.java; `forEachStatefulTask` changed by #24196 (AssignmentRefinerImpl.java), used in AssignmentRefinerImpl.java
- #24500 × #24168: `buildInitializeShareGroupStateRequest` removed by #24168 (GroupMetadataManager.java), used in GroupMetadataManager.java
- #23754 × #23442: `chunkedRecordsBuilder` changed by #23442 (ChunkedRecordAccumulator.java), used in ChunkedRecordAccumulator.java
- #23803 × #23924: `assignedTaskCount` removed by #23803 (BalancedTaskAssignor.java), used in BalancedTaskAssignor.java; `assignedTaskLoad` removed by #23803 (BalancedTaskAssignor.java), used in BalancedTaskAssignor.java; `assignStandbyReplicaTasks` removed by #23803 (BalancedTaskAssignor.java), used in BalancedTaskAssignor.java; `BalancedTaskAssignor` removed by #23803 (BalancedTaskAssignor.java), used in BalancedTaskAssignorTest.java; `balanceTasksOverProcesses` removed by #23803 (BalancedTaskAssignor.java), used in BalancedTaskAssignor.java; `capacity` removed by #23803 (BalancedTaskAssignor.java), used in BalancedTaskAssignor.java; `dealTasks` removed by #23803 (BalancedTaskAssignor.java), used in BalancedTaskAssignor.java; `hasTask` removed by #23803 (BalancedTaskAssignor.java), used in BalancedTaskAssignor.java; `member` removed by #23803 (BalancedTaskAssignorTest.java), used in BalancedTaskAssignorTest.java; `processId` removed by #23803 (BalancedTaskAssignor.java), used in BalancedTaskAssignor.java; `ProcessTasks` removed by #23803 (BalancedTaskAssignor.java), used in BalancedTaskAssignor.java
- #24254 × #24238: `runClassicGroupJoin` changed by #24254 (GroupCoordinatorService.java), used in GroupCoordinatorService.java
- #22719 × #24335: `Metrics` changed by #24335 (Metrics.java), used in RocksDBStoreTest.java
- #22618 × #22669: `Builder` removed by #22669 (RaftClientTestContext.java), used in KafkaRaftClientReconfigTest.java
- #22618 × #23136: `Builder` removed by #23136 (RaftClientTestContext.java), used in KafkaRaftClientReconfigTest.java
- #22669 × #22111: `Builder` removed by #22669 (RaftClientTestContext.java), used in KafkaRaftClientAutoJoinTest.java; `poll` removed by #22669 (RaftClientTestContext.java), used in RaftClientTestContext.java; `pollUntilRequest` removed by #22669 (RaftClientTestContext.java), used in RaftClientTestContext.java; `RaftProtocol` removed by #22669 (RaftClientTestContext.java), used in KafkaRaftClientAutoJoinTest.java; `withRaftProtocol` removed by #22669 (RaftClientTestContext.java), used in KafkaRaftClientFetchTest.java
- #22669 × #24335: `Metrics` changed by #24335 (Metrics.java), used in RaftClientContextBuilder.java
- #22669 × #23136: `buildBatch` removed by #23136 (RaftClientTestContext.java), used in RaftClientContextBuilder.java; `collectPreVoteRequests` changed by #22669 (RaftClientTestContext.java), used in RaftClientTestContext.java; `collectPreVoteRequests` changed by #23136 (RaftClientTestContext.java), used in RaftClientTestContext.java; `collectVoteRequests` changed by #22669 (RaftClientTestContext.java), used in RaftClientTestContext.java; `collectVoteRequests` changed by #23136 (RaftClientTestContext.java), used in RaftClientTestContext.java; `localIdOrThrow` removed by #22669 (RaftClientTestContext.java), used in RaftClientTestContext.java; `localIdOrThrow` removed by #23136 (RaftClientTestContext.java), used in RaftClientTestContext.java; `mockAddress` removed by #23136 (RaftClientTestContext.java), used in RaftClientContextBuilder.java; `poll` removed by #22669 (RaftClientTestContext.java), used in RaftClientTestContext.java; `RaftClientTestContext` changed by #23136 (RaftClientTestContext.java), used in RaftClientContextBuilder.java; `raftResponseVersion` removed by #22669 (RaftClientTestContext.java), used in RaftClientTestContext.java; `raftResponseVersion` removed by #23136 (RaftClientTestContext.java), used in RaftClientTestContext.java
- #22669 × #22203: `localIdOrThrow` removed by #22669 (RaftClientTestContext.java), used in RaftClientTestContext.java; `withElectedLeader` removed by #22669 (RaftClientTestContext.java), used in RaftClientTestContext.java
- #22111 × #23136: `Builder` removed by #23136 (RaftClientTestContext.java), used in KafkaRaftClientAutoJoinTest.java; `mockAddress` removed by #23136 (RaftClientTestContext.java), used in KafkaRaftClientAutoJoinTest.java; `pollUntilRequest` removed by #23136 (RaftClientTestContext.java), used in RaftClientTestContext.java; `RaftProtocol` removed by #23136 (RaftClientTestContext.java), used in KafkaRaftClientAutoJoinTest.java; `withRaftProtocol` removed by #23136 (RaftClientTestContext.java), used in KafkaRaftClientFetchTest.java
- #24232 × #24238: `Request` changed by #24232 (Request.java), used in SocketServer.scala; `Request` changed by #24238 (Request.java), used in SocketServer.scala
- #24290 × #24278: `memoryCacheEntrySize` changed by #24278 (ThreadCacheTest.java), used in ThreadCacheTest.java
- #23773 × #24335: `Metrics` changed by #24335 (Metrics.java), used in StreamsMembershipManagerReconciliationTest.java
- #23773 × #24134: `assignTasks` changed by #24134 (StreamsMembershipManager.java), used in StreamsMembershipManager.java; `topicPartitionsForActiveTasks` changed by #24134 (StreamsMembershipManager.java), used in StreamsMembershipManager.java
- #18216 × #23857: `ProduceResponse` changed by #18216 (ProduceResponse.java), used in KafkaProducerTest.java
- #24335 × #23136: `Metrics` changed by #24335 (Metrics.java), used in RaftClientContextBuilder.java
- #23136 × #22203: `localIdOrThrow` removed by #23136 (RaftClientTestContext.java), used in RaftClientTestContext.java; `withElectedLeader` removed by #23136 (RaftClientTestContext.java), used in RaftClientTestContext.java
