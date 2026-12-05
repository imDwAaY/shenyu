# Licensed to the Apache Software Foundation (ASF) under one or more
# contributor license agreements.  See the NOTICE file distributed with
# this work for additional information regarding copyright ownership.
# The ASF licenses this file to You under the Apache License, Version 2.0
# (the "License"); you may not use this file except in compliance with
# the License.  You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

# ai-semantic-response-cache

## Purpose

Define the long-lived behavior contract for opt-in semantic reuse of exact AI
Proxy response-cache entries.

Proposal Issues:
- https://github.com/apache/shenyu/issues/8050

## Requirements

### Requirement: authorize semantic reuse inside the exact-cache contract

Semantic matching MUST only run for a request that the exact response cache has
already accepted as eligible and that carries a verified `AiResponseCacheScope`.
A semantic hit MUST resolve to an exact cache key and replay that stored entry
under the existing isolation, header-filtering, byte-limit and TTL rules. It MUST
NOT create a second storage format or authorize reuse from client headers,
diagnostic context or provider responses alone.

#### Scenario: semantic hit after an exact miss

- **WHEN** an authorized eligible request misses its exact key and the last user
  message is semantically similar to an indexed entry in the same partition
- **THEN** the gateway replays the stored exact entry without opening an upstream
  request

#### Scenario: tool and streaming requests remain excluded

- **WHEN** a request streams, uses fallback, contains tool-bearing or unsupported
  fields, or lacks a verified scope
- **THEN** no embedding call or semantic lookup occurs for it

### Requirement: keep semantic matching opt-in and independently switchable

Semantic matching MUST be disabled by default and MUST require both the exact
response cache and an explicitly configured embedding provider. Operators MUST
be able to disable semantic matching without disabling exact caching.

#### Scenario: disabled semantic matching

- **WHEN** `semantic-cache.enabled` is absent or false
- **THEN** the starter creates no semantic index or lookup adapter and exact
  caching behavior is unchanged

### Requirement: partition the semantic index by scope and vector identity

Every index partition MUST bind the verified tenant, subject, data-access scope,
policy revision, prompt revision, matched selector and rule, provider, effective
model, embedding model, embedding version and configured knowledge-base revision.
Vectors from different partitions MUST never be compared. The index MUST be
bounded per process and MUST store only vectors, exact cache keys and insertion
timestamps.

#### Scenario: tenant boundary

- **WHEN** two requests share question text but have different verified tenants
- **THEN** a vector indexed for one tenant MUST NOT produce a hit for the other

#### Scenario: knowledge revision change

- **WHEN** the operator changes the configured knowledge-base revision
- **THEN** vectors indexed under the previous revision MUST NOT produce a hit

#### Scenario: bounded index

- **WHEN** a partition reaches its configured entry limit or an entry exceeds its
  TTL
- **THEN** the oldest or expired entry is dropped instead of growing without bound

### Requirement: fail explicitly on lookup failure

`failure-mode` MUST decide whether an embedding or index failure bypasses to the
upstream or fails the request through the existing proxy error boundary. A failed
lookup MUST never replay an unrelated entry, and indexing after a successful fill
MUST remain best-effort without changing the delivered response.

#### Scenario: bypass mode

- **WHEN** an embedding call times out or fails while `failure-mode` is `BYPASS`
- **THEN** the request is served from the upstream and the lookup failure is
  counted

#### Scenario: fail-request mode

- **WHEN** an embedding call times out or fails while `failure-mode` is
  `FAIL_REQUEST`
- **THEN** the request fails and no upstream call is opened

### Requirement: separate semantic telemetry from exact cache counters

The exact cache MUST expose semantic hit, lookup-failure and write counters that
are distinguishable from exact hits, misses and bypasses, without prompt,
identity or provider usage data.

#### Scenario: distinguish reuse paths

- **WHEN** one request is served from an exact hit and another from a semantic hit
- **THEN** the counters report one exact hit and one semantic hit
