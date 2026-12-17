# The 8 FLINK warnings, for a person to label

Each section is one Apache FLINK issue that CoordiBu flagged on 2026-12-17: a later commit changed lines its one
commit wrote, once formatting, whitespace and comments are left out. FLINK HEAD `11f4089a79`
(2026-12-16). Made by `node eval/measure-apache.ts <clone> --project FLINK --from 2026-08-13 --to 2026-10-28`.
The rules are the ones used on Kafka, not tuned for FLINK.

**The question for each issue:** after that later commit, is what the issue promised (its summary, and what its
commit did) still true? The same three labels as for Kafka (eval/review/kafka-9.md): **changed**, **not changed**,
**can't tell**.

### FLINK-41180: VARIANT objects sort and search field names in UTF-16 order instead of UTF-8 byte order

https://issues.apache.org/jira/browse/FLINK-41180 · Done 2026-10-26, commit [`dab40d31eb`](https://github.com/apache/flink/commit/dab40d31eba000411f919fe9b77afc6d77bfa1a7): 93 written, 8 changed, 9 ignored.

- 2026-10-28 `e36950aff2` [FLINK-41241][core] Add VariantFieldGetter to read an object field by a fixed key, BinaryVariant.java: 6 line(s)
  https://github.com/apache/flink/commit/e36950aff2f61bafdb046eb3293d55fc725b7953

  ```
  -         byte[] keyBytes = encodeKey(key);
  -                     int index;
  -                         index = findFieldLinear(keyBytes, size, idSize, idStart);
  -                         index = findFieldBinary(keyBytes, size, idSize, idStart);
  -                         if (index < 0 && hasCodePointFromE000(keyBytes)) {
  -                             index = findFieldLinear(keyBytes, size, idSize, idStart);
  +         return getFieldByKey(encodeKey(key), null);
  +     }
  + 
  +     /**
  +      * Returns the field whose key has the UTF-8 bytes {@code key}, or null if there is none.
  +      *
  +      * <p>A {@code getter} remembers the index at which it last found its key. That field is checked
  +      * first, so a correct guess skips the search and a wrong one costs one key comparison.
  +      *
  +      * @throws VariantTypeException if the variant is not an object
  +      */
  +     @Nullable
  +     BinaryVariant getFieldByKey(byte[] key, @Nullable VariantFieldGetter getter) {
  +         // Decode the header here instead of in `handleObject` and its capturing lambda, so that a
  +         // lookup allocates nothing but the returned view.
  +         int typeInfo = objectTypeInfo(value, pos);
  +         int sizeBytes = objectSizeBytes(typeInfo);
  +         int size = readUnsigned(value, pos + 1, sizeBytes);
  +         int idSize = objectIdSize(typeInfo);
  +         int idStart = pos + 1 + sizeBytes;
  +         // Read the remembered index once, so that a getter shared between threads only ever
  +         // returns a field whose key it checked.
  +         int index = getter == null ? -1 : getter.lastIndex;
  +         if (index < 0 || !hasKeyAt(key, index, size, idSize, idStart)) {
  +             index = findField(key, size, idSize, idStart);
  +             if (index < 0) {
  +                 return null;
  +             }
  +             if (getter != null) {
  +                 getter.lastIndex = index;
  +             }
  +         }
  +         int offsetSize = objectOffsetSize(typeInfo);
  +         int offsetStart = idStart + size * idSize;
  +         int dataStart = offsetStart + (size + 1) * offsetSize;
  +         int offset = readUnsigned(value, offsetStart + offsetSize * index, offsetSize);
  +         return new BinaryVariant(value, metadata, dataStart + offset);
  +     }
  + 
  +     private boolean hasKeyAt(byte[] key, int index, int size, int idSize, int idStart) {
  +         return index < size
  +                 && metadataKeyEquals(
  +                         metadata, readUnsigned(value, idStart + idSize * index, idSize), key);
  +     }
  + 
  +     /**
  +      * Like {@code findFieldLinear}, but uses binary search from {@code BINARY_SEARCH_THRESHOLD}
  +      * fields on.
  +      */
  +     private int findField(byte[] key, int size, int idSize, int idStart) {
  +         if (size < BINARY_SEARCH_THRESHOLD) {
  +             return findFieldLinear(key, size, idSize, idStart);
  +         }
  +         int index = findFieldBinary(key, size, idSize, idStart);
  +         // Objects that earlier Flink versions wrote are sorted in UTF-16 order instead. Only a miss
  +         // for a key with a code point from U+E000 up can be wrong there, see
  +         // `hasCodePointFromE000`. Such a miss scans all fields, because an object does not record
  +         // which order it uses.
  +         if (index < 0 && hasCodePointFromE000(key)) {
  +             index = findFieldLinear(key, size, idSize, idStart);
  +         }
  +         return index;
  ```
- 2026-11-19 `a5d46ea968` [FLINK-41559][core] Skip Jackson in JsonVariantFormatter for strings without escapes, BinaryVariantUtil.java: 2 line(s)
  https://github.com/apache/flink/commit/a5d46ea96879cca1f00d87dc4f25851ac43d5075

  ```
  -         int start = keyStart(range);
  +         int start = rangeStart(range);
  -                 metadata, start, start + keyLength(range), key, 0, key.length);
  +                 metadata, start, start + rangeLength(range), key, 0, key.length);
  ```

### FLINK-41110: Find VARIANT object fields by comparing UTF-8 bytes

https://issues.apache.org/jira/browse/FLINK-41110 · Done 2026-10-26, commit [`82834bb220`](https://github.com/apache/flink/commit/82834bb220ba01a948786273cda6eb59ab57a7ba): 42 written, 9 changed, 3 ignored.

- 2026-10-26 `dab40d31eb` [FLINK-41180][core] Sort VARIANT object fields by UTF-8 bytes, BinaryVariant.java: 2 line(s)
  https://github.com/apache/flink/commit/dab40d31eba000411f919fe9b77afc6d77bfa1a7

  ```
  -                         byte[] keyBytes = encodeKey(key);
  -                             if (metadataKeyEquals(metadata, id, keyBytes)) {
  +                         index = findFieldLinear(keyBytes, size, idSize, idStart);
  ```
- 2026-11-25 `2060aa97ba` [FLINK-40318][core] Move the header and size decoding of variant values into helpers, BinaryVariantUtil.java: 1 line(s)
  https://github.com/apache/flink/commit/2060aa97ba7dcab98a5d9894a340dffd3d0b06a3

  ```
  -         int offsetSize = ((metadata[0] >> 6) & 0x3) + 1;
  +         int offsetSize = metadataOffsetSize(metadata);
  ```
- 2026-11-19 `a5d46ea968` [FLINK-41559][core] Skip Jackson in JsonVariantFormatter for strings without escapes, BinaryVariantUtil.java: 6 line(s)
  https://github.com/apache/flink/commit/a5d46ea96879cca1f00d87dc4f25851ac43d5075

  ```
  -         return new String(metadata, keyStart(range), keyLength(range), StandardCharsets.UTF_8);
  +         return new String(metadata, rangeStart(range), rangeLength(range), StandardCharsets.UTF_8);
  -         int start = keyStart(range);
  -         int length = keyLength(range);
  +         int start = rangeStart(range);
  +         int length = rangeLength(range);
  -     private static long metadataKeyRange(byte[] metadata, int id) {
  +     static long metadataKeyRange(byte[] metadata, int id) {
  -     private static int keyStart(long range) {
  +     static int rangeStart(long range) {
  -     private static int keyLength(long range) {
  +     static int rangeLength(long range) {
  ```
- warning on BinaryVariantUtil.java: `{"kind":"blame-mismatch","kept":26,"blamed":28}`

### FLINK-40135: [PyFlink] Prevent Beam state access after runner shutdown

https://issues.apache.org/jira/browse/FLINK-40135 · Done 2026-10-24, commit [`6de8055d00`](https://github.com/apache/flink/commit/6de8055d00c5c7afcc7ec68b8edd5e2c944fd2d2): 505 written, 1 changed, 0 ignored.

- 2026-11-11 `e790cfb252` [FLINK-41271][python] Fail Python tasks when the data RPC channel between Java/Python process terminates (#29677), BeamPythonFunctionRunner.java: 1 line(s)
  https://github.com/apache/flink/commit/e790cfb25215448268df2cdbab7cbcd556c21acb

  ```
  -             failure = new RuntimeException("Failed to close remote bundle", t);
  +             failure =
  +                     dataChannelFailure != null
  +                             ? dataChannelFailure
  +                             : new RuntimeException("Failed to close remote bundle", t);
  ```

### FLINK-38574: Avoid reusing re-uploaded sst files when checkpoint notification is delayed

https://issues.apache.org/jira/browse/FLINK-38574 · Done 2026-10-23, commit [`9b21a9716c`](https://github.com/apache/flink/commit/9b21a9716cc8421ea4902216b96c87f85211201c): 187 written, 1 changed, 0 ignored.

- 2025-11-06 `1e36750983` [hotfix] Suppress log for reusing sst files (#27197), RocksIncrementalSnapshotStrategy.java: 1 line(s)
  https://github.com/apache/flink/commit/1e3675098332145ca06b24a3404a8213dc2ca719

  ```
  -                 LOG.info("Will re-use {} SST files. {}", sstFiles.size(), sstFiles);
  +                 LOG.trace(
  +                         "Will re-use {} SST files for incremental checkpoint: {}",
  +                         sstFiles.size(),
  +                         sstFiles);
  ```

### FLINK-41034: Streaming joins store rows with a NULL join key in state, even though they can never match

https://issues.apache.org/jira/browse/FLINK-41034 · Done 2026-10-22, commit [`8d01380ff5`](https://github.com/apache/flink/commit/8d01380ff5bf9892462ef9808b1b56fd9723f54d): 49 written, 4 changed, 10 ignored.

- 2026-12-02 `a3e6f69079` [FLINK-41764][table] Extract the join logic of StreamingJoinOperator into StreamingJoinLogic, StreamingJoinOperator.java: 3 line(s)
  https://github.com/apache/flink/commit/a3e6f690796c9347a2ce14987667a22570df47ce

  ```
  -     private void retract(
  -             RowData record,
  -             RowKind recordKind,
  +         joinLogic.processElement(
  +                 input, inputSideStateView, otherSideStateView, inputIsLeft, pairedRecord);
  ```
- 2026-10-30 `5a4f05bd64` [FLINK-40842][table] Handle upsert inputs in the streaming semi/anti join, StreamingSemiAntiJoinOperator.java: 1 line(s)
  https://github.com/apache/flink/commit/5a4f05bd645caf1eca56f44d723b6e787ee32822

  ```
  -                 leftRecordStateView.addRecord(input, Iterators.size(associatedRecords));
  +                 leftRecordStateView.addRecord(input, numOfAssociations);
  +             }
  +         } else {
  +             final RowData retractedRecord =
  +                     retractedRecord(input, inputRowKind, leftRecordStateView, true);
  +             final boolean hasMatches =
  +                     AbstractStreamingJoinOperator.iterator(
  +                                     retractedRecord, true, rightRecordStateView, joinCondition)
  +                             .hasNext();
  +             if (isAntiJoin != hasMatches) {
  +                 collect(retractedRecord, inputRowKind);
  ```

### FLINK-41017: Use DecimalData#isCompact while casting

https://issues.apache.org/jira/browse/FLINK-41017 · Done 2026-10-18, commit [`a1a3ca7ea6`](https://github.com/apache/flink/commit/a1a3ca7ea6415f0491d1db2960f6702ed4557b69): 35 written, 2 changed, 2 ignored.

- 2026-10-24 `9b8faccb88` [FLINK-41056][table] Keep non-compact decimals with unscaled value fitting in a long as long to avoid BigDecimal on read, add, subtract, cas, DecimalDataUtils.java: 2 line(s)
  https://github.com/apache/flink/commit/9b8faccb8842a6be4f84e3f71da7c82b0c499e00

  ```
  -         if (dec.isCompact() && precision <= DecimalData.MAX_COMPACT_PRECISION) {
  +         if (dec.longBacked) {
  +             if (DecimalData.isCompact(precision)) {
  +                 if (dec.scale < POW10.length) {
  +                     return DecimalData.fromCompactRescale(dec.longVal, dec.scale, precision, scale);
  +                 }
  +             } else {
  +                 final DecimalData scaled =
  +                         rescaleUpAsLong(dec.longVal, dec.scale, precision, scale);
  +                 if (scaled != null) {
  +                     return scaled;
  +                 }
  +             }
  -         if (p <= DecimalData.MAX_COMPACT_PRECISION) {
  +         if (DecimalData.isCompact(p)) {
  ```

### FLINK-40996: Make TRY_PARSE_JSON, PARSE_JSON reuse parsed json

https://issues.apache.org/jira/browse/FLINK-40996 · Done 2026-10-16, commit [`13b74a36de`](https://github.com/apache/flink/commit/13b74a36de2a88aa39ff23b482995b94e55e2c92): 246 written, 17 changed, 8 ignored.

- 2026-11-25 `44682de5b0` [FLINK-41664][table] Parse only the needed parts of JSON in PARSE_JSON when only fixed paths are read, JsonCodeGenUtils.java: 3 line(s)
  https://github.com/apache/flink/commit/44682de5b0b86340dd7d17dfe0a3c9b64e60a652

  ```
  -             boolean isTry) {
  +             boolean isTry,
  +             @Nullable String variantPathReader) {
  -                         + (allowDup == null ? "" : allowDup.resultTerm());
  +                         + (allowDup == null ? "" : allowDup.resultTerm())
  +                         + (variantPathReader == null ? "" : "#" + variantPathReader);
  -                             + CodeGenUtils.qualifyMethod(BuiltInMethods.PARSE_JSON())
  +                             + (variantPathReader == null
  +                                     ? CodeGenUtils.qualifyMethod(BuiltInMethods.PARSE_JSON())
  +                                     : variantPathReader + ".parse")
  ```
- 2026-10-25 `34c36e6371` [FLINK-41087][table] Don't build the `PARSE_JSON` error for rows `TRY_PARSE_JSON` rejects (#29579), JsonCodeGenUtils.java: 1 line(s)
  https://github.com/apache/flink/commit/34c36e6371467181bd0a130b760b5fd681d608dc

  ```
  -                                 + "    org.apache.flink.util.ExceptionUtils.rethrow("
  +                                 + "    throw "
  +                                 + CodeGenUtils.qualifyMethod(BuiltInMethods.PARSE_JSON_ERROR())
  +                                 + "("
  +                                 + input.resultTerm()
  +                                 + ", "
  ```
- 2026-11-25 `44682de5b0` [FLINK-41664][table] Parse only the needed parts of JSON in PARSE_JSON when only fixed paths are read, ExprCodeGenerator.scala: 2 line(s)
  https://github.com/apache/flink/commit/44682de5b0b86340dd7d17dfe0a3c9b64e60a652

  ```
  -             JsonCodeGenUtils.generateParseJson(ctx, resultType, operands, false)
  +             JsonCodeGenUtils.generateParseJson(
  +               ctx,
  +               resultType,
  +               operands,
  +               false,
  +               parseJsonReader(call))
  -             JsonCodeGenUtils.generateParseJson(ctx, resultType, operands, true)
  +             JsonCodeGenUtils.generateParseJson(
  +               ctx,
  +               resultType,
  +               operands,
  +               true,
  +               parseJsonReader(call))
  ```
- 2026-10-25 `34c36e6371` [FLINK-41087][table] Don't build the `PARSE_JSON` error for rows `TRY_PARSE_JSON` rejects (#29579), SqlJsonUtils.java: 11 line(s)
  https://github.com/apache/flink/commit/34c36e6371467181bd0a130b760b5fd681d608dc

  ```
  -     public static Variant parseJsonToVariant(StringData jsonStr, boolean allowDuplicateKeys) {
  +     /**
  +      * Parses a JSON string into a {@link Variant}.
  +      *
  +      * <p>Malformed input fails with the parser's own exception, which {@code TRY_PARSE_JSON} can
  +      * drop cheaply. {@code PARSE_JSON} reports it through {@link #parseJsonError}.
  +      */
  +     public static Variant parseJsonToVariant(StringData jsonStr, boolean allowDuplicateKeys)
  +             throws IOException {
  +         return BinaryVariantInternalBuilder.parseJson(jsonStr.toBytes(), allowDuplicateKeys);
  +     }
  + 
  +     /**
  +      * Builds the error that {@code PARSE_JSON} throws when {@link #parseJsonToVariant} rejects
  +      * {@code jsonStr}. Input that is not valid UTF-8 is reported by the index of its first invalid
  +      * byte rather than by its content.
  +      */
  +     public static TableRuntimeException parseJsonError(StringData jsonStr, Throwable cause) {
  -         try {
  -             return BinaryVariantInternalBuilder.parseJson(bytes, allowDuplicateKeys);
  -         } catch (Exception e) {
  -             final int invalidIndex =
  -                     StringUtf8Utils.firstInvalidUtf8ByteIndex(bytes, 0, bytes.length);
  -                 throw new TableRuntimeException(
  -                         e);
  -             }
  -             throw new TableRuntimeException(
  -                     String.format("Failed to parse JSON string: %s", jsonStr), e);
  +         final int invalidIndex = StringUtf8Utils.firstInvalidUtf8ByteIndex(bytes, 0, bytes.length);
  +         if (invalidIndex >= 0) {
  +             return new TableRuntimeException(
  +                     String.format(
  +                             "Failed to parse JSON string: Invalid UTF-8 byte at index %d of %d.",
  +                             invalidIndex, bytes.length),
  +                     cause);
  ```

### FLINK-40294: Instrument async scalar and table UDF calls with metrics

https://issues.apache.org/jira/browse/FLINK-40294 · Done 2026-10-15, commit [`d97668c120`](https://github.com/apache/flink/commit/d97668c120938dcfc621852b13c3999a745eefae): 190 written, 1 changed, 0 ignored.

- 2026-11-27 `6fe9e8c957` [FLINK-41585][table] Refine UDF metrics registration (#30044), BridgingFunctionGenUtil.scala: 1 line(s)
  https://github.com/apache/flink/commit/6fe9e8c957ef374f95174880f482337c57abb3da

  ```
  -     case Some(name) if ctx.tableConfig.get(ExecutionConfigOptions.TABLE_EXEC_UDF_METRIC_ENABLED) =>
  +     case Some(name)
  +         if ctx.tableConfig.get(ExecutionConfigOptions.TABLE_EXEC_UDF_METRIC_ENABLED) &&
  +           ctx.supportsUdfMetrics =>
  ```


## Labels

Fill in the label (changed, not changed or can't tell) and one line on why. Leave the rest of the file as it is.

| Issue | Label | Why |
|---|---|---|
| FLINK-41180 |  |  |
| FLINK-41110 |  |  |
| FLINK-40135 |  |  |
| FLINK-38574 |  |  |
| FLINK-41034 |  |  |
| FLINK-41017 |  |  |
| FLINK-40996 |  |  |
| FLINK-40294 |  |  |

Labelled by:
Date:

## Freezing

Once the table is filled in, and before comparing it with anything, run `sha256sum eval/review/flink-8.md`,
commit the file, and write the hash in the commit message.
