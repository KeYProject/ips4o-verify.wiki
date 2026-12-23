# Contract status: `main` vs `unify-src`

Generated from `contracts/all.txt` on `main` (349 contracts) and a full replay of all proof files on `unify-src` (commit `657d97e`) with the Makefile-generated `java-constr` copies in place.

## Legend

* **main** – what `main` has for the contract. *proof file* = a `.proof` file exists on `main` (its replay was **not** re-checked here). *inline* = block contract; `main`'s `make check` forbids it (`contracts/ignore.txt`) because it is proved inside the enclosing operation contract. *constructor check* = in `contracts/constructors.txt`; forbidden in the method check and checked in its own step against the generated `java-constr` source.
* **unify-src** – result of `key-cli replay` on the proof file(s) of that contract on `unify-src`.
  * ✅ closed = replays closed under `intRules:javaSemantics` (the only setting that counts)
  * ⚠️ closed, legacy settings = replays closed but under other arithmetic settings or removed taclets; does **not** count
  * ❌ = proof file does not replay (stale) or missing
  * ➖ inline = block contract, covered by the operation contract that contains it

## Summary

| | count |
|---|---:|
| contracts in `main`/`contracts/all.txt` | 349 |
| block contracts (inline, forbidden as standalone) | 161 |
| contracts needing a proof | 188 |
| ✅ closed under `javaSemantics` on `unify-src` | 149 |
| ⚠️ closed only under legacy settings | 1 |
| ❌ stale or missing | 38 |

### By class

| class | needing proof | ✅ closed | ⚠️ legacy | ❌ open |
|---|---:|---:|---:|---:|
| BucketPointers | 49 | 37 | 0 | 12 |
| Buffers | 24 | 22 | 0 | 2 |
| Classifier | 37 | 28 | 1 | 8 |
| Cleanup | 3 | 2 | 0 | 1 |
| Functions | 18 | 15 | 0 | 3 |
| SampleParameters | 5 | 5 | 0 | 0 |
| Sorter | 30 | 24 | 0 | 6 |
| Storage | 3 | 3 | 0 | 0 |
| Tree | 8 | 5 | 0 | 3 |
| Constants | 2 | 2 | 0 | 0 |
| Partition | 3 | 3 | 0 | 0 |
| Permute | 4 | 1 | 0 | 3 |
| Increment | 1 | 1 | 0 | 0 |
| PartitionResult | 1 | 1 | 0 | 0 |
| **total** | **188** | **149** | **1** | **38** |

## All contracts (non-block)

| # | class | contract | kind | main | unify-src |
|--:|---|---|---|---|---|
| 1 | BucketPointers | `BucketPointers::elementsToReadOfBucketBlockClassified(Classifier,[I,int,int,int)` | accessible clause | proof file | ❌ open (proof stale) |
| 2 | BucketPointers | `BucketPointers::elementsToReadOfBucketCountClassEq(Classifier,[I,int,int,int,int)` | accessible clause | proof file | ❌ open (proof stale) |
| 3 | BucketPointers | `BucketPointers::elementsToReadOfBucketCountElement([I,int,int,int,int)` | accessible clause | proof file | ✅ closed |
| 4 | BucketPointers | `BucketPointers::isAtInitialBucketState(int)` | accessible clause | proof file | ✅ closed |
| 5 | BucketPointers | `BucketPointers::lastReadOf(int)` | accessible clause | proof file | ✅ closed |
| 6 | BucketPointers | `BucketPointers::nextWriteOf(int)` | accessible clause | proof file | ✅ closed |
| 7 | BucketPointers | `BucketPointers::remainingWriteCountOfBucket(int)` | accessible clause | proof file | ✅ closed |
| 8 | BucketPointers | `BucketPointers::toReadCountOfBucket(int)` | accessible clause | proof file | ✅ closed |
| 9 | BucketPointers | `BucketPointers::writtenCountOfBucket(int)` | accessible clause | proof file | ✅ closed |
| 10 | BucketPointers | `BucketPointers::writtenElementsOfBucketClassified(Classifier,[I,int,int,[I,int)` | accessible clause | proof file | ❌ open (proof stale) |
| 11 | BucketPointers | `BucketPointers::writtenElementsOfBucketCountElement([I,int,int,[I,int,int)` | accessible clause | proof file | ❌ no proof |
| 12 | BucketPointers | `<inv>()` | accessible clause | proof file | ✅ closed |
| 13 | Buffers | `Buffers::bufferElement(int,int)` | accessible clause | proof file | ✅ closed |
| 14 | Buffers | `Buffers::bufferLen(int)` | accessible clause | proof file | ✅ closed |
| 15 | Buffers | `Buffers::count()` | accessible clause | proof file | ✅ closed |
| 16 | Buffers | `Buffers::countElement(int)` | accessible clause | proof file | ✅ closed |
| 17 | Buffers | `Buffers::isClassifiedWith(Classifier)` | accessible clause | proof file | ❌ open (proof stale) |
| 18 | Buffers | `<inv>()` | accessible clause | proof file | ✅ closed |
| 19 | Classifier | `Classifier::allElementsCounted([I,int,int,[I)` | accessible clause | proof file | ❌ open (proof stale) |
| 20 | Classifier | `Classifier::classOf(int)` | accessible clause | proof file | ✅ closed |
| 21 | Classifier | `Classifier::classify(int)` | accessible clause | proof file | ✅ closed |
| 22 | Classifier | `Classifier::countClassOfSliceEq([I,int,int,int)` | accessible clause | proof file | ✅ closed |
| 23 | Classifier | `Classifier::countElement([I,int,int,int,int,Buffers,int)` | accessible clause | proof file | ✅ closed |
| 24 | Classifier | `Classifier::isClassOfSlice([I,int,int,int)` | accessible clause | proof file | ✅ closed |
| 25 | Classifier | `Classifier::isClassifiedBlock([I,int,int)` | accessible clause | proof file | ✅ closed |
| 26 | Classifier | `Classifier::isClassifiedBlocksRange([I,int,int)` | accessible clause | proof file | ✅ closed |
| 27 | Classifier | `Classifier::isClassifiedUntil([I,int,int,int,[I,Buffers)` | accessible clause | proof file | ✅ closed |
| 28 | Classifier | `<inv>()` | accessible clause | proof file | ✅ closed |
| 29 | Cleanup | `Cleanup::cleanedUpSlice([I,int,int,int,int,Classifier,int)` | accessible clause | proof file | ❌ open (proof stale) |
| 30 | Functions | `Functions::countElement([I,int,int,int)` | accessible clause | proof file | ✅ closed |
| 31 | Functions | `Functions::isSortedSlice([I,int,int)` | accessible clause | proof file | ✅ closed |
| 32 | Functions | `Functions::isSortedSliceTransitive([I,int,int)` | accessible clause | proof file | ✅ closed |
| 33 | Functions | `Functions::isValidBucketStarts([I,int)` | accessible clause | proof file | ✅ closed |
| 34 | SampleParameters | `SampleParameters::isValidForLen(int)` | accessible clause | proof file | ✅ closed |
| 35 | Sorter | `Sorter::allBucketsInRangeSorted([I,int,int,[I,int,int,int)` | accessible clause | proof file | ❌ no proof |
| 36 | Sorter | `Sorter::allBucketsPartitioned([I,int,int,[I,int)` | accessible clause | proof file | ❌ no proof |
| 37 | Sorter | `Sorter::equalityBucketsInRange([I,int,int,[I,int,int,int)` | accessible clause | proof file | ❌ no proof |
| 38 | Sorter | `Sorter::isBucketPartitioned([I,int,int,int,int)` | accessible clause | proof file | ❌ no proof |
| 39 | Sorter | `Sorter::isEqualityBucket([I,int,int)` | accessible clause | proof file | ✅ closed |
| 40 | Sorter | `Sorter::notAllValuesInOneBucket([I,int,int)` | accessible clause | proof file | ✅ closed |
| 41 | Sorter | `Sorter::smallBucketIsSorted([I,int,int,int,int)` | accessible clause | proof file | ❌ no proof |
| 42 | Sorter | `Sorter::smallBucketsInRangeSorted([I,int,int,[I,int,int,int)` | accessible clause | proof file | ❌ no proof |
| 43 | Storage | `<inv>()` | accessible clause | proof file | ✅ closed |
| 44 | Tree | `Tree::classify(int)` | accessible clause | no proof file | ❌ no proof |
| 45 | Tree | `<inv>()` | accessible clause | proof file | ✅ closed |
| 46 | BucketPointers | `BucketPointers::alignedBoundariesKeepEnoughSpace(int,int)` | model operation contract | proof file | ✅ closed |
| 47 | BucketPointers | `BucketPointers::bucketSize(int)` | model operation contract | proof file | ❌ open (proof stale) |
| 48 | BucketPointers | `BucketPointers::bucketStart(int)` | model operation contract | proof file | ❌ open (proof stale) |
| 49 | BucketPointers | `BucketPointers::countElement([I,int,int,[I,int)` | model operation contract | proof file | ✅ closed |
| 50 | BucketPointers | `BucketPointers::disjointBucketsAreaLemma([I,int,int,int,int,int)` | model operation contract | proof file | ✅ closed |
| 51 | BucketPointers | `BucketPointers::disjointBucketsLemma(int)` | model operation contract | proof file | ✅ closed |
| 52 | BucketPointers | `BucketPointers::elementsToReadCountClassEq(Classifier,[I,int,int,int)` | model operation contract | proof file | ✅ closed |
| 53 | BucketPointers | `BucketPointers::elementsToReadCountClassEqSplitBucket(Classifier,[I,int,int,int,int,boolean)` | model operation contract | proof file | ✅ closed |
| 54 | BucketPointers | `BucketPointers::elementsToReadCountElement([I,int,int,int)` | model operation contract | proof file | ✅ closed |
| 55 | BucketPointers | `BucketPointers::elementsToReadCountElementSplitBucket([I,int,int,int,int,boolean)` | model operation contract | proof file | ✅ closed |
| 56 | BucketPointers | `BucketPointers::elementsToReadOfBucketBlockClassified(Classifier,[I,int,int,int)` | model operation contract | proof file | ✅ closed |
| 57 | BucketPointers | `BucketPointers::elementsToReadOfBucketCountClassEq(Classifier,[I,int,int,int,int)` | model operation contract | proof file | ✅ closed |
| 58 | BucketPointers | `BucketPointers::elementsToReadOfBucketCountElement([I,int,int,int,int)` | model operation contract | proof file | ✅ closed |
| 59 | BucketPointers | `BucketPointers::initialReadAreasBlockClassified(Classifier,[I,int,int)` | model operation contract | proof file | ❌ open (proof stale) |
| 60 | BucketPointers | `BucketPointers::initialReadAreasCount([I,int,int)` | model operation contract | proof file | ❌ open (proof stale) |
| 61 | BucketPointers | `BucketPointers::initialReadAreasCountBucketElements(Classifier,[I,int,int)` | model operation contract | proof file | ❌ open (proof stale) |
| 62 | BucketPointers | `BucketPointers::initialReadAreasCountBucketElementsLemma(Classifier,[I,int,int)` | model operation contract | proof file | ❌ open (proof stale) |
| 63 | BucketPointers | `BucketPointers::initialReadAreasCountLemma([I,int,int)` | model operation contract | proof file | ❌ open (proof stale) |
| 64 | BucketPointers | `BucketPointers::isAtInitialBucketState(int)` | model operation contract | proof file | ✅ closed |
| 65 | BucketPointers | `BucketPointers::isAtInitialState()` | model operation contract | proof file | ✅ closed |
| 66 | BucketPointers | `BucketPointers::isValidBucketPointer(int)` | model operation contract | proof file | ✅ closed |
| 67 | BucketPointers | `BucketPointers::lastReadOf(int)` | model operation contract | proof file | ✅ closed |
| 68 | BucketPointers | `BucketPointers::nextWriteOf(int)` | model operation contract | proof file | ✅ closed |
| 69 | BucketPointers | `BucketPointers::overflowBucketUniqueLemma(int,int,int)` | model operation contract | proof file | ✅ closed |
| 70 | BucketPointers | `BucketPointers::readIsMaximal(int,int,int,int)` | model operation contract | proof file | ✅ closed |
| 71 | BucketPointers | `BucketPointers::remainingWriteCountOfBucket(int)` | model operation contract | proof file | ✅ closed |
| 72 | BucketPointers | `BucketPointers::toReadCountOfBucket(int)` | model operation contract | proof file | ✅ closed |
| 73 | BucketPointers | `BucketPointers::writtenCountOfBucket(int)` | model operation contract | proof file | ✅ closed |
| 74 | BucketPointers | `BucketPointers::writtenElementsCountElement([I,int,int,[I,int)` | model operation contract | proof file | ✅ closed |
| 75 | BucketPointers | `BucketPointers::writtenElementsCountElementSplitBucket([I,int,int,[I,int)` | model operation contract | proof file | ✅ closed |
| 76 | BucketPointers | `BucketPointers::writtenElementsOfBucketClassified(Classifier,[I,int,int,[I,int)` | model operation contract | proof file | ✅ closed |
| 77 | BucketPointers | `BucketPointers::writtenElementsOfBucketCountElement([I,int,int,[I,int,int)` | model operation contract | proof file | ✅ closed |
| 78 | Buffers | `Buffers::blockAligned(int)` | model operation contract | proof file | ✅ closed |
| 79 | Buffers | `Buffers::bufferElement(int,int)` | model operation contract | proof file | ✅ closed |
| 80 | Buffers | `Buffers::bufferLen(int)` | model operation contract | proof file | ✅ closed |
| 81 | Buffers | `Buffers::bufferSizeForBucketLen(int)` | model operation contract | proof file | ✅ closed |
| 82 | Buffers | `Buffers::count()` | model operation contract | proof file | ✅ closed |
| 83 | Buffers | `Buffers::countElement(int)` | model operation contract | proof file | ✅ closed |
| 84 | Buffers | `Buffers::countElementInBucket(int,int)` | model operation contract | proof file | ✅ closed |
| 85 | Buffers | `Buffers::isBlockAligned(int)` | model operation contract | proof file | ✅ closed |
| 86 | Buffers | `Buffers::isBlockAlignedAdd(int,int)` | model operation contract | proof file | ✅ closed |
| 87 | Buffers | `Buffers::isBlockAlignedSub(int,int)` | model operation contract | proof file | ✅ closed |
| 88 | Buffers | `Buffers::isClassifiedWith(Classifier)` | model operation contract | proof file | ✅ closed |
| 89 | Buffers | `Buffers::isEmpty()` | model operation contract | proof file | ✅ closed |
| 90 | Classifier | `Classifier::allElementsCounted([I,int,int,[I)` | model operation contract | proof file | ✅ closed |
| 91 | Classifier | `Classifier::classOf(int)` | model operation contract | proof file | ✅ closed |
| 92 | Classifier | `Classifier::classOfClassifiedBlockFromFirst([I,int,int,int)` | model operation contract | proof file | ❌ open (proof stale) |
| 93 | Classifier | `Classifier::classOfFirstSplitters()` | model operation contract | proof file | ❌ open (proof stale) |
| 94 | Classifier | `Classifier::classOfTrans()` | model operation contract | proof file | ✅ closed |
| 95 | Classifier | `Classifier::countClassOfSliceEq([I,int,int,int)` | model operation contract | proof file | ✅ closed |
| 96 | Classifier | `Classifier::countClassOfSliceEqLemma([I,int,int,int)` | model operation contract | proof file | ❌ open (proof stale) |
| 97 | Classifier | `Classifier::countElement([I,int,int,int,int,Buffers,int)` | model operation contract | proof file | ✅ closed |
| 98 | Classifier | `Classifier::isClassOfSlice([I,int,int,int)` | model operation contract | proof file | ✅ closed |
| 99 | Classifier | `Classifier::isClassOfSliceCopy([I,int,[I,int,int,int)` | model operation contract | proof file | ❌ open (proof stale) |
| 100 | Classifier | `Classifier::isClassOfSliceSplit([I,int,int,int,int)` | model operation contract | proof file | ⚠️ closed, legacy settings (not counted) |
| 101 | Classifier | `Classifier::isClassifiedAs(int,int)` | model operation contract | proof file | ✅ closed |
| 102 | Classifier | `Classifier::isClassifiedBlock([I,int,int)` | model operation contract | proof file | ✅ closed |
| 103 | Classifier | `Classifier::isClassifiedBlocksRange([I,int,int)` | model operation contract | proof file | ✅ closed |
| 104 | Classifier | `Classifier::isClassifiedBlocksRangeSplit([I,int,int,int)` | model operation contract | proof file | ❌ open (proof stale) |
| 105 | Classifier | `Classifier::isClassifiedUntil([I,int,int,int,[I,Buffers)` | model operation contract | proof file | ✅ closed |
| 106 | Classifier | `Classifier::isValidBufferLen(int,int)` | model operation contract | proof file | ✅ closed |
| 107 | Cleanup | `Cleanup::cleanedUpSlice([I,int,int,int,int,Classifier,int)` | model operation contract | proof file | ✅ closed |
| 108 | Constants | `Constants::isLog2Of(int,int)` | model operation contract | proof file | ✅ closed |
| 109 | Functions | `Functions::bucketStartsOrdering([I,int,int)` | model operation contract | proof file | ✅ closed |
| 110 | Functions | `Functions::countElement([I,int,int,int)` | model operation contract | proof file | ✅ closed |
| 111 | Functions | `Functions::countElementSplit([I,int,int,int)` | model operation contract | proof file | ✅ closed |
| 112 | Functions | `Functions::isSortedSeqTransitive(\seq)` | model operation contract | no proof file | ❌ no proof |
| 113 | Functions | `Functions::isSortedSeqTransitiveFromSlice([I,int,int)` | model operation contract | proof file | ✅ closed |
| 114 | Functions | `Functions::isSortedSlice([I,int,int)` | model operation contract | proof file | ✅ closed |
| 115 | Functions | `Functions::isSortedSliceTransitive([I,int,int)` | model operation contract | proof file | ✅ closed |
| 116 | Functions | `Functions::isValidBucketStarts([I,int)` | model operation contract | proof file | ✅ closed |
| 117 | Partition | `Partition::allBucketsClassified([I,int,int,Classifier,[I)` | model operation contract | proof file | ✅ closed |
| 118 | Partition | `Partition::bucketCountsToTotalCount([I,int,int,[I,int)` | model operation contract | proof file | ✅ closed |
| 119 | Permute | `Permute::countBucketElementsEverywhere([I,int,int,int,BucketPointers,Classifier)` | model operation contract | proof file | ✅ closed |
| 120 | SampleParameters | `SampleParameters::isValidForLen(int)` | model operation contract | proof file | ✅ closed |
| 121 | Sorter | `Sorter::allBucketsInRangeSorted([I,int,int,[I,int,int,int)` | model operation contract | proof file | ✅ closed |
| 122 | Sorter | `Sorter::allBucketsPartitioned([I,int,int,[I,int)` | model operation contract | proof file | ✅ closed |
| 123 | Sorter | `Sorter::allBucketsPartitionedLemma(Classifier,[I,int,int,[I)` | model operation contract | proof file | ✅ closed |
| 124 | Sorter | `Sorter::bucketIndexFromOffset([I,int,int)` | model operation contract | proof file | ✅ closed |
| 125 | Sorter | `Sorter::equalityBucketsInRange([I,int,int,[I,int,int,int)` | model operation contract | proof file | ✅ closed |
| 126 | Sorter | `Sorter::equalityBucketsLemma(Classifier,[I,int,int,[I)` | model operation contract | proof file | ✅ closed |
| 127 | Sorter | `Sorter::isBucketPartitioned([I,int,int,int,int)` | model operation contract | proof file | ✅ closed |
| 128 | Sorter | `Sorter::isEqualityBucket([I,int,int)` | model operation contract | proof file | ✅ closed |
| 129 | Sorter | `Sorter::nonEmptyBucketsLemma(Classifier,[I,int,int,[I)` | model operation contract | proof file | ✅ closed |
| 130 | Sorter | `Sorter::notAllValuesInOneBucket([I,int,int)` | model operation contract | proof file | ✅ closed |
| 131 | Sorter | `Sorter::notAllValuesInOneBucketLemma([I,int,int)` | model operation contract | proof file | ✅ closed |
| 132 | Sorter | `Sorter::smallBucketIsSorted([I,int,int,int,int)` | model operation contract | proof file | ✅ closed |
| 133 | Sorter | `Sorter::smallBucketsInRangeSorted([I,int,int,[I,int,int,int)` | model operation contract | proof file | ✅ closed |
| 134 | Sorter | `Sorter::sortednessFromPartitionSorted([I,int,int,[I,int)` | model operation contract | proof file | ✅ closed |
| 135 | Tree | `Tree::classOfFirstSplitters()` | model operation contract | proof file | ❌ open (proof stale) |
| 136 | Tree | `Tree::isClassifiedAs(int,int)` | model operation contract | proof file | ✅ closed |
| 298 | BucketPointers | `BucketPointers::BucketPointers([I,int,int,[I)` | normal operation contract | proof (constructor check) | ❌ no proof |
| 299 | BucketPointers | `BucketPointers::decrement_read(int)` | normal operation contract | proof file | ✅ closed |
| 300 | BucketPointers | `BucketPointers::hasRemainingRead(int)` | normal operation contract | proof file | ✅ closed |
| 301 | BucketPointers | `BucketPointers::increment_write(int)` | normal operation contract | proof file | ✅ closed |
| 302 | BucketPointers | `BucketPointers::write(int)` | normal operation contract | proof file | ✅ closed |
| 303 | Buffers | `Buffers::Buffers([I,[I,int)` | normal operation contract | proof (constructor check) | ✅ closed |
| 304 | Buffers | `Buffers::align_to_next_block(int)` | normal operation contract | proof file | ✅ closed |
| 305 | Buffers | `Buffers::distribute(int,[I,int,int,int,int)` | normal operation contract | proof file | ✅ closed |
| 306 | Buffers | `Buffers::flush(int,[I,int,int)` | normal operation contract | proof file | ✅ closed |
| 307 | Buffers | `Buffers::len(int)` | normal operation contract | proof file | ✅ closed |
| 308 | Buffers | `Buffers::push(int,int)` | normal operation contract | proof file | ❌ open (proof stale) |
| 309 | Classifier | `Classifier::Classifier([I,[I,int,boolean)` | normal operation contract | proof (constructor check) | ✅ closed |
| 310 | Classifier | `Classifier::calculate_bucket_starts([I,int,int,int,[I,Buffers)` | normal operation contract | proof file | ✅ closed |
| 311 | Classifier | `Classifier::classify(int)` | normal operation contract | proof file | ✅ closed |
| 312 | Classifier | `Classifier::classify_all([I,int,int,[I)` | normal operation contract | proof file | ✅ closed |
| 313 | Classifier | `Classifier::classify_locally([I,int,int,[I,Buffers)` | normal operation contract | proof file | ✅ closed |
| 314 | Classifier | `Classifier::classify_locally_batched([I,int,int,[I,Buffers)` | normal operation contract | proof file | ✅ closed |
| 315 | Classifier | `Classifier::equal_buckets()` | normal operation contract | proof file | ✅ closed |
| 316 | Classifier | `Classifier::finish_batch([I,[I,int,int,int,int,[I,Buffers)` | normal operation contract | proof file | ❌ open (proof stale) |
| 317 | Classifier | `Classifier::from_sorted_samples([I,[I,int,int)` | normal operation contract | proof file | ❌ no proof |
| 318 | Classifier | `Classifier::num_buckets()` | normal operation contract | proof file | ✅ closed |
| 319 | Cleanup | `Cleanup::cleanup([I,int,int,Buffers,[I,BucketPointers,Classifier,[I)` | normal operation contract | proof file | ✅ closed |
| 320 | Constants | `Constants::log2(int)` | normal operation contract | proof file | ✅ closed |
| 321 | Functions | `Functions::copy_nonoverlapping([I,int,[I,int,int)` | normal operation contract | proof file | ❌ no proof |
| 322 | Functions | `Functions::copy_unique([I,int,int,int,int,[I)` | normal operation contract | proof file | ❌ no proof |
| 323 | Functions | `Functions::fill([I,int,int,int)` | normal operation contract | proof file | ✅ closed |
| 324 | Functions | `Functions::max(int,int)` | normal operation contract | proof file | ✅ closed |
| 325 | Functions | `Functions::min(int,int)` | normal operation contract | proof file | ✅ closed |
| 326 | Functions | `Functions::select_n([I,int,int,int)` | normal operation contract | proof file | ✅ closed |
| 327 | Increment | `Increment::Increment(boolean,int)` | normal operation contract | proof (constructor check) | ✅ closed |
| 328 | PartitionResult | `PartitionResult::PartitionResult(int,boolean)` | normal operation contract | proof (constructor check) | ✅ closed |
| 329 | Partition | `Partition::partition([I,int,int,[I,Classifier,Storage)` | normal operation contract | proof file | ✅ closed |
| 330 | Permute | `Permute::permute([I,int,int,Classifier,BucketPointers,[I,[I,[I)` | normal operation contract | proof file | ❌ no proof |
| 331 | Permute | `Permute::place_block(int,[I,int,int,Classifier,BucketPointers,[I,[I,[I)` | normal operation contract | proof file | ❌ no proof |
| 332 | Permute | `Permute::swap_block(int,[I,int,int,Classifier,BucketPointers,[I,[I,[I)` | normal operation contract | proof file | ❌ no proof |
| 333 | SampleParameters | `SampleParameters::SampleParameters(int)` | normal operation contract | proof (constructor check) | ✅ closed |
| 334 | SampleParameters | `SampleParameters::log_buckets(int)` | normal operation contract | proof file | ✅ closed |
| 335 | SampleParameters | `SampleParameters::oversampling_factor(int)` | normal operation contract | proof file | ✅ closed |
| 336 | Sorter | `Sorter::base_case_sort([I,int,int)` | normal operation contract | proof file | ✅ closed |
| 337 | Sorter | `Sorter::fallback_sort([I,int,int)` | normal operation contract | proof file | ✅ closed |
| 338 | Sorter | `Sorter::partition([I,int,int,[I,Storage)` | normal operation contract | proof file | ✅ closed |
| 339 | Sorter | `Sorter::sample([I,int,int,Storage)` | normal operation contract | proof file | ✅ closed |
| 340 | Sorter | `Sorter::sample_sort([I,int,int,Storage)` | normal operation contract | proof file | ✅ closed |
| 341 | Sorter | `Sorter::sample_sort_recurse_on([I,int,int,Storage,[I,int,boolean,int)` | normal operation contract | proof file | ✅ closed |
| 342 | Sorter | `Sorter::sort([I)` | normal operation contract | proof file | ✅ closed |
| 343 | Sorter | `Sorter::sort([I,int,int,Storage)` | normal operation contract | proof file | ✅ closed |
| 344 | Storage | `Storage::Storage()` | normal operation contract | proof (constructor check) | ✅ closed |
| 345 | Storage | `Storage::createArray(int)` | normal operation contract | proof (constructor check) | ✅ closed |
| 346 | Tree | `Tree::Tree([I,[I,int)` | normal operation contract | proof (constructor check) | ✅ closed |
| 347 | Tree | `Tree::build(int,[I,int,int)` | normal operation contract | no proof file | ❌ no proof |
| 348 | Tree | `Tree::classify(int)` | normal operation contract | proof file | ✅ closed |
| 349 | Tree | `Tree::classify_all([I,int,int,[I)` | normal operation contract | proof file | ✅ closed |

## Block contracts (forbidden as standalone checks on `main`)

| class | method | block contracts |
|---|---|---:|
| BucketPointers | `BucketPointers::<init>([I,int,int,[I)` | 5 |
| Buffers | `Buffers::distribute(int,[I,int,int,int,int)` | 2 |
| Buffers | `Buffers::flush(int,[I,int,int)` | 1 |
| Buffers | `Buffers::push(int,int)` | 1 |
| Classifier | `Classifier::<init>([I,[I,int,boolean)` | 4 |
| Classifier | `Classifier::calculate_bucket_starts([I,int,int,int,[I,Buffers)` | 4 |
| Classifier | `Classifier::classify_locally([I,int,int,[I,Buffers)` | 3 |
| Classifier | `Classifier::classify_locally_batched([I,int,int,[I,Buffers)` | 3 |
| Classifier | `Classifier::finish_batch([I,[I,int,int,int,int,[I,Buffers)` | 11 |
| Classifier | `Classifier::from_sorted_samples([I,[I,int,int)` | 3 |
| Cleanup | `Cleanup::cleanup([I,int,int,Buffers,[I,BucketPointers,Classifier,[I)` | 43 |
| Functions | `Functions::copy_unique([I,int,int,int,int,[I)` | 2 |
| Partition | `Partition::partition([I,int,int,[I,Classifier,Storage)` | 6 |
| Permute | `Permute::permute([I,int,int,Classifier,BucketPointers,[I,[I,[I)` | 18 |
| Permute | `Permute::swap_block(int,[I,int,int,Classifier,BucketPointers,[I,[I,[I)` | 38 |
| Sorter | `Sorter::partition([I,int,int,[I,Storage)` | 8 |
| Sorter | `Sorter::sample([I,int,int,Storage)` | 3 |
| Sorter | `Sorter::sample_sort([I,int,int,Storage)` | 3 |
| Sorter | `Sorter::sample_sort_recurse_on([I,int,int,Storage,[I,int,boolean,int)` | 1 |
| Sorter | `Sorter::sort([I)` | 1 |
| Tree | `Tree::<init>([I,[I,int)` | 1 |

## Contracts that exist only on `unify-src` (new helper lemmas)

| class | contract | unify-src |
|---|---|---|
| Tree | `Tree::piLemmaUpperBound(int)` (model operation contract) | ✅ closed |
| Tree | `Tree::piInRangeLower(int,int)` (model operation contract) | ✅ closed |
| Tree | `Tree::piInRangeUpper(int,int)` (model operation contract) | ✅ closed |
| Tree | `Tree::binarySearchInvariant(int,int,int)` (model operation contract) | ✅ closed |
| Tree | `Tree::binarySearchInvariant(int,int,int)` (accessible clause) | ✅ closed |
| Tree | `Tree::treeSearchInvariant(int,int,int,int)` (accessible clause) | ✅ closed |
| Tree | `Tree::piOf1(int)` (model operation contract) | ✅ closed |
| Tree | `Tree::piLemmaLeft(int,int)` (model operation contract) | ✅ closed |
| Tree | `Tree::piLemmaRight(int,int)` (model operation contract) | ✅ closed |
| Tree | `Tree::piLemma(int,int)` (model operation contract) | ✅ closed |
| Tree | `Tree::powDouble(int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::levelBounds(int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::quarterStep(int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::piStep(int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::piLastLevel(int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::powMono(int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::shiftPow(int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::powSum(int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::shiftEq(int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::buildLevel(int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::buildIdx(int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::linCase1(int,int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::linCase2(int,int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::linCase4(int,int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::linCase8(int,int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::linCase16(int,int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::linCase32(int,int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::linCase64(int,int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::linCase128(int,int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::linDispatch(int,int,int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::powCases(int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::buildInner(int,int,int,int,int,int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::build([I)` (normal operation contract) | ❌ open |
| Tree | `Tree::stepCore(int,int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::treeSplitterLemma(int)` (model operation contract) | ✅ closed |
| Tree | `Tree::treeSearchInvariantLemmaImpl(int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::binarySearchInvariantLemma(int,int,int,int)` (model operation contract) | ✅ closed |
| Tree | `Tree::bsiRange(int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::classifyStepPre(int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::classifyIdx(int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::classifyBsi(int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::classifyStepT(int,int,int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::classifyStep(int,int,int,int,int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::classifyInit(int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::classifyInitB(int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::classifyInitT(int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::classifyExit(int,int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::classifyInitAll([I,int,int,[I,[I)` (normal operation contract) | ❌ open |
| Tree | `Tree::classifyExitAll([I,int,int,[I,[I)` (normal operation contract) | ❌ open |
| Tree | `Tree::classify(int)` (normal operation contract.1) | ✅ closed |
| Classifier | `Classifier::classifyEqHelper(int,int)` (normal operation contract) | ✅ closed |
| Classifier | `Classifier::classifyNeqHelper(int,int)` (normal operation contract) | ✅ closed |
| Classifier | `Classifier::classifyLemma(int)` (model operation contract) | ✅ closed |
| BucketPointers | `BucketPointers::blockAlignedInRange(int)` (model operation contract) | ✅ closed |
| BucketPointers | `BucketPointers::blockAlignedMonotone(int,int)` (model operation contract) | ✅ closed |
| BucketPointers | `BucketPointers::bucketStartMonotone(int,int)` (model operation contract) | ✅ closed |
| BucketPointers | `BucketPointers::bucketAreaNoOverflow(int,int)` (model operation contract) | ✅ closed |
| BucketPointers | `BucketPointers::elementsToReadOfBucketCountClassEqBounds(Classifier,[I,int,int,int,int)` (model operation contract) | ✅ closed |
| BucketPointers | `BucketPointers::elementsToReadCountClassEqBounded(Classifier,[I,int,int,int)` (model operation contract) | ✅ closed |
| BucketPointers | `BucketPointers::countClassOfSliceEqSplit(Classifier,[I,int,int,int,int)` (model operation contract) | ✅ closed |
| BucketPointers | `BucketPointers::overflowBucketCharacteristic(int,int)` (model operation contract) | ✅ closed |
| Sorter | `Sorter::seqUpd(\seq,int,int)` (model operation contract) | ❌ open |
| Sorter | `Sorter::seqUpdSamePermLemma(\seq,\seq,int,int)` (model operation contract) | ❌ open |
| Sorter | `Sorter::seqUpdPermLemma(\seq,\seq,\seq,int,int)` (model operation contract) | ❌ open |
| Sorter | `Sorter::shiftStepLemma(\seq,\seq,\seq,int,int,int)` (model operation contract) | ❌ open |
| Sorter | `Sorter::countElementSeqLemma([I,int,int)` (model operation contract) | ✅ closed |
| Sorter | `Sorter::countElementSeqLemma([I,int,int)` (accessible clause) | ✅ closed |
| Sorter | `Sorter::permContainsLemma(\seq,\seq,int)` (model operation contract) | ❌ open |
| Sorter | `Sorter::notAllValuesInOneBucketFromClassesLemma(Classifier,[I,int,int,[I,int,int)` (model operation contract) | ✅ closed |
| Tree | `Object::$inv()` (accessible clause) | ❌ open |
| Classifier | `Object::$inv()` (accessible clause) | ❌ open |
| Buffers | `Object::$inv()` (accessible clause) | ❌ open |
| BucketPointers | `Object::$inv()` (accessible clause) | ❌ open |
| BucketPointers | `BucketPointers::isValidBucketPointer(int)` (accessible clause) | ✅ closed |
| Storage | `Object::$inv()` (accessible clause) | ❌ open |
| Tree | `Tree::classifyFirstLemma(int,int)` (normal operation contract) | ✅ closed |
| Tree | `Tree::classOfFirstSplitters()` (normal operation contract) | ✅ closed |
| Classifier | `Classifier::classify(int)` (normal operation contract.1) | ✅ closed |
| Classifier | `Classifier::classifyAllEqHelper(int,int)` (normal operation contract) | ✅ closed |
| Classifier | `Classifier::classifyAllNeqHelper(int,int)` (normal operation contract) | ✅ closed |
| Sorter | `Sorter::insertion_sort([I,int,int)` (normal operation contract) | ✅ closed |
