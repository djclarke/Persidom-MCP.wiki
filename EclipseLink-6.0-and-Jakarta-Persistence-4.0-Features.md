*A running list of features new in EclipseLink 6.0 (master) and Jakarta Persistence 4.0 that EclipseLink MCP could use or that could set it apart. Started 1 December 2026. Baseline for "new": EclipseLink 5.0.x and Jakarta Persistence 3.2. EclipseLink MCP builds on EclipseLink 5.0.2 today.*

## Summary

Moving EclipseLink MCP to EclipseLink 6.0 is worth planning for once Jakarta Persistence 4.0 is final, mainly for four features. **EntityAgent** is a stateless, persistence-context-free API that matches how the server already handles each tool call (detached reads, explicit version-checked writes, cache bypass on demand). **TypedQuery.getResultCount()** and per-query **Timeout** give the query tools an exact total and a hard time limit through the standard API. **Excluded-from-versioning** attributes reduce false CONFLICT results on agent writes. **EntityManagerFactory.addListener()** gives a standard, annotation-free way to hook the audit log and future change notifications onto dynamic entities.

These are standard Jakarta Persistence features, so Hibernate will get them too. On their own they are not differentiators; their value is that they make the EclipseLink-only features in the [Differentiation Roadmap](https://docs.google.com/document/d/1C5heShQGq43RTqjc_EW1xvVGALlSRH5hQOnJcfVY05Q) (private Google Doc) (multitenancy, history and as-of reads, additional criteria, field locking) simpler and safer to build. EclipseLink MCP would be among the first servers to expose them, since EclipseLink is the reference implementation. None of the items below is Oracle-specific, and all work on PostgreSQL and H2.

Two cautions. Jakarta Persistence 4.0 is still at milestone 8 and EclipseLink implements the draft API, so names can change before release. EclipseLink MCP models its entities as dynamic entities from ORM XML, so a feature counts only if it has an ORM XML element or a programmatic API; annotation-only features are listed under "Not useful for the MCP".

## How to add a feature

Edit this page: add a row to the table in "Features at a glance", then an entry under the matching area heading with these fields, and a line in the change log at the end:

- **What it is:** the API, annotation or ORM XML element, in one or two sentences.
- **Source:** the Jakarta Persistence API version or spec issue, and the EclipseLink commit or pull request.
- **MCP use:** which tools, writes, query, tenancy, caching, history or schema work it helps, and how.
- **Differentiation:** High, Medium or Low, and why.
- **Roadmap overlap:** the Differentiation Roadmap or repository roadmap item it relates to, if any.
- **Status:** implemented on EclipseLink master, API only, or proposed; plus open questions.

## Features at a glance

| Feature                                            | MCP area                           | Value               | Roadmap overlap                                   | EclipseLink master |
|--------------------------------------------------------|----------------------------------------|-------------------------|-------------------------------------------------------|------------------------|
| EntityAgent (stateless operations)                     | All tools, writes, caching             | High                    | Optimistic locking and safe writes; H1 stateless HTTP | Implemented            |
| Query result count                                     | query_entities, named queries, reports | High                    | None                                                  | Implemented            |
| Query timeouts and query options                       | Query safety                           | Medium                  | None                                                  | Implemented            |
| Excluded-from-versioning attributes                    | Writes                                 | Medium                  | Optimistic locking and safe writes                    | Implemented            |
| Upsert and new lifecycle events                        | Writes                                 | Low to Medium           | Writes design                                         | Implemented            |
| Validation groups per write event                      | Writes, JSON Schema                    | Medium                  | None                                                  | Implemented            |
| Programmatic entity listeners                          | Audit, change notifications            | Medium                  | Change notifications (Tier 2)                         | Implemented            |
| Fetch options in entity graphs                         | Loading related data, caching          | Medium                  | Fetch groups, batch reading; caching                  | Implemented            |
| Default to-one fetch type                              | Response size                          | Low                     | Fetch groups                                          | Implemented            |
| JPQL to Criteria conversion                            | Query safety, filters, tenancy         | Medium (to investigate) | Model-level row filters                               | Implemented            |
| Typed Criteria expressions and metamodel attributes    | Query builder, describe_entity         | Medium                  | None                                                  | Implemented            |
| JPQL language additions                                | Named reports, named queries           | Low                     | None                                                  | Implemented            |
| Schema validate, populate and export                   | Startup checks, samples                | Medium                  | None                                                  | Implemented            |
| Index type and method                                  | Schema introspection                   | Low                     | None                                                  | API only               |
| Named operation registries                             | Tool discovery, startup validation     | Low                     | None                                                  | Implemented            |
| Programmatic result set mappings and procedure results | Stored procedure tools, native reports | Medium                  | Stored procedures as tools (Tier 2)                   | Implemented            |
| Statements (bulk update and delete)                    | Writes                                 | Low (use with care)     | Writes design                                         | Implemented            |
| Runtime fixes on master                                | PostgreSQL, H2, ordering, caching      | Not a differentiator    | None                                                  | Implemented            |

## Stateless operations and writes

### EntityAgent

**What it is.** A new Jakarta Persistence interface for entity operations without a persistence context. Reads (get, find, queries, stored procedures) return detached instances, never the same instance twice, and changes to them are never written automatically. Writes are explicit: insert, update, delete and upsert, each running in its own transaction unless the caller started one. Unfetched lazy relationships can be loaded later with fetch() on any open agent. Cache retrieve modes USE, BYPASS and REFRESH apply per agent or per operation. Created with EntityManagerFactory.createEntityAgent() or runInTransaction(EntityAgent.class, ...).

**Source.** Jakarta Persistence 4.0 API (EntityAgent, EntityHandler, PersistenceAgent; present in 4.0.0-M7 and M8). EclipseLink: [4b1dc7c368](https://github.com/djclarke/eclipselink/commit/4b1dc7c368) "Implement Jakarta Persistence 4.0-M7 EntityAgent" (26 October 2026) and [3d303d7192](https://github.com/djclarke/eclipselink/commit/3d303d7192) fixes; behaviour notes in docs/entity-agent.md on master.

**MCP use.** Each MCP tool call is already a short, stateless unit of work: the server creates an EntityManager per call and, on a CONFLICT, refreshes the row with refreshIdentityMapResult(). EntityAgent states that model directly. Reads cannot grow a persistence context on large result pages. update() on a detached instance carrying the version from the JSON input is the optimistic-locking write the writes design already describes (version carried in JSON, stateless server). Cache BYPASS or REFRESH on a single read gives the forced re-read after a CONFLICT without EclipseLink-specific query calls. fetch() fits an "expand this relationship" step. For hosted HTTP (H1, H3), agents are cheap to create per request and hold no state between requests.

**Differentiation.** High as an implementation base; Medium as a visible feature. No other database MCP server is built on a standard ORM API with these semantics, and the server can document its write rules as "standard Jakarta Persistence EntityAgent semantics".

**Roadmap overlap.** Optimistic locking and safe writes (Tier 1); the forced-refresh-on-CONFLICT rule; repository roadmap H1 and H3.

**Status and questions.** Implemented on master against the draft API. To check: EntityAgent with dynamic entities defined only in ORM XML; whether multitenant and additional-criteria properties can be set per agent (createEntityAgent(Map) suggests yes); that lock-through-parent for order lines (update an order line and bump the order's version) can be expressed with explicit agent writes inside one transaction. Agent writes do not cascade to related entities, which suits the named-write design.

### Excluded-from-versioning attributes

**What it is.** @ExcludedFromVersioning, and \<excluded-from-versioning\> in the 4.0 ORM XML schema, marks an attribute whose change does not increment the entity's version. The application accepts lost updates on that attribute.

**Source.** Jakarta Persistence 4.0 API and orm_4_0.xsd. EclipseLink honours it through the mapping property jakarta.persistence.excluded-from-versioning in DatabaseQueryMechanism (master).

**MCP use.** update\_\<entity\> tools write all mutable fields and require the version. Fields such as a free-text note, a "last contacted" date or a tag do not need to fail with CONFLICT when someone else changed them. Marking them excluded means fewer CONFLICT round trips (re-read, ask the user) for low-risk fields, while status, quantities and prices stay protected. An edit operation in the skill could ask, per writable entity, which fields tolerate last-writer-wins.

**Differentiation.** Medium. It makes the version-checked writes easier to use without weakening them.

**Roadmap overlap.** Optimistic locking and safe writes; field locking for legacy tables.

**Status.** Implemented. To check: interaction with EclipseLink field locking (changed-columns policy) on tables without a version column.

### Upsert and the new lifecycle events

**What it is.** EntityAgent.upsert() inserts or updates by assigned identifier. New callback annotations and ORM XML elements: PreInsert, PostInsert, PreUpsert, PostUpsert, PreDelete, PostDelete, PreMerge, PostCreate and PreClose.

**Source.** Jakarta Persistence 4.0 API; orm_4_0.xsd lifecycle-callback elements. EclipseLink: part of the EntityAgent work (4b1dc7c368) and [cdaed56aa7](https://github.com/djclarke/eclipselink/commit/cdaed56aa7) "Support persistence-unit lifecycle callbacks".

**MCP use.** An upsert named write could load reference or staging data with assigned keys. The finer events (insert versus update versus delete) give clean hook points for the audit log.

**Differentiation.** Low to Medium. Caveat from the EclipseLink notes: upsert reads before writing, is not one atomic statement, and needs an assigned identifier; concurrent upserts can fail with an optimistic-lock error. Keep it out of agent-facing writes on contended entities.

**Roadmap overlap.** Writes design (named writes only).

### Validation groups per write event and Nonnull optionality

**What it is.** New persistence-unit properties set Bean Validation groups for pre-insert, pre-update and pre-upsert (jakarta.persistence.validation.group.pre-insert and others). EclipseLink also now derives mapping optionality from @Nonnull.

**Source.** Jakarta Persistence 4.0 Persistence properties. EclipseLink: [12b90d92ee](https://github.com/djclarke/eclipselink/commit/12b90d92ee) "Honor Nonnull when deriving mapping optionality"; validation timing described in docs/entity-agent.md.

**MCP use.** Named writes can return structured validation errors (field, constraint, message) before any SQL runs, so an agent can fix its input instead of hitting a database constraint error. Optionality feeds the "required" list in the JSON Schema of write tools.

**Differentiation.** Medium. Other servers mostly pass database errors through.

**Status.** Implemented. To check: Bean Validation constraints on dynamic entities usually need XML constraint mappings (validation.xml), which Hibernate Validator supports.

## Query execution and guardrails

### Query result count

**What it is.** TypedQuery.getResultCount() returns how many results the query would return, ignoring first result and max results.

**Source.** Jakarta Persistence 4.0 API. EclipseLink implements it in EJBQueryImpl by wrapping the query's SQL in a count over a derived table, with ordering and locking removed.

**MCP use.** query_entities, named queries and reports can return "total" with each page, so an agent knows whether to page further or narrow the filter, without the server building its own count query. It also supports a guardrail: refuse or warn when a result set would exceed a configured size.

**Differentiation.** High for agent usability. Most SQL servers return a page with no total, and agents guess.

**Status.** Implemented. To check: cost on large PostgreSQL tables; make "total" opt-in per call if it is slow.

### Query timeouts and query options

**What it is.** Query.setTimeout(Timeout) and TypedQuery.setTimeout(Timeout), the jakarta.persistence.query.timeout property, and a typed option model: TypedQuery.addOption(), StoredProcedureQuery.addOption(), EntityManager options, and lock scope per query (setLockScope).

**Source.** Jakarta Persistence 4.0 API (3.2 introduced the Timeout type for find and lock).

**MCP use.** Requirements 4.4 (query safety) can set a hard per-call timeout through the standard API, configured per server or per named query, and report a clear timeout error to the agent.

**Differentiation.** Medium. Expected of a production server; doing it at the ORM layer covers relationship batch reads too.

### JPQL to Criteria conversion

**What it is.** CriteriaBuilder.createQuery(String jpql), createCriteriaUpdate(String) and createCriteriaDelete(String) parse JPQL into a Criteria object that can then be inspected and changed.

**Source.** Jakarta Persistence 4.0 API. EclipseLink: [1c9a4536fd](https://github.com/djclarke/eclipselink/commit/1c9a4536fd) "Correct result types for Criteria queries created from JPQL".

**MCP use.** Named reports and named queries are written in JPQL. Converting them to Criteria at startup would let the server check which entities and paths they touch against the definition, and add predicates (row filters, a tenant condition, a limit) programmatically. If the server ever accepts agent-written JPQL, this is the place to validate it.

**Differentiation.** Medium, to investigate. Additional criteria and multitenancy already add conditions inside EclipseLink, so this is mainly for validation and for filters that cannot be expressed as additional criteria.

**Roadmap overlap.** Model-level row filters.

### Typed Criteria expressions and specialized metamodel attributes

**What it is.** New expression types (TextExpression, NumericExpression, TemporalExpression, BooleanExpression, ComparableExpression, PluralExpression) and metamodel attribute types (TextAttribute, NumericAttribute, TemporalAttribute, BooleanAttribute, ComparableAttribute), with typed literals, least and greatest, sign, count on an expression, coalesce and nullif on expressions, and subquery quantifiers.

**Source.** Jakarta Persistence 4.0 API. EclipseLink: [f54672a899](https://github.com/djclarke/eclipselink/commit/f54672a899) (metamodel attributes), [113d7f8d5d](https://github.com/djclarke/eclipselink/commit/113d7f8d5d) (scalar), [39dcd8ff3a](https://github.com/djclarke/eclipselink/commit/39dcd8ff3a) (temporal and typed CASE), [283c8e40ff](https://github.com/djclarke/eclipselink/commit/283c8e40ff) (Boolean), [3214b58337](https://github.com/djclarke/eclipselink/commit/3214b58337) (collections), [0bfcbd4c58](https://github.com/djclarke/eclipselink/commit/0bfcbd4c58) (subquery quantifiers).

**MCP use.** The filter language of query_entities can be generated from the attribute kind: text attributes get contains and starts-with, temporal attributes get before, after and between, numeric attributes get ranges. describe_entity and the tool JSON Schema can list the operators each field allows from the standard metamodel, and the server's filter-to-query translation becomes type-checked.

**Differentiation.** Medium. Agents get fewer invalid filters and clearer schemas.

### JPQL language additions

**What it is.** CASE without ELSE, implicit constructor results, joins over basic collections in scalar expressions, and corrected arithmetic associativity.

**Source.** EclipseLink: [25f8befc88](https://github.com/djclarke/eclipselink/commit/25f8befc88), [6164419937](https://github.com/djclarke/eclipselink/commit/6164419937), [50744fb1ad](https://github.com/djclarke/eclipselink/commit/50744fb1ad), [e1ff791639](https://github.com/djclarke/eclipselink/commit/e1ff791639).

**MCP use.** Slightly richer named reports; the associativity fix matters for computed columns such as price minus discount minus tax.

**Differentiation.** Low.

## Loading related data

### Fetch options in entity graphs

**What it is.** Entity graph attribute nodes can carry options: AttributeNode.addOption(FetchOption) with BatchFetch (batch size), FetchType, and CacheRetrieveMode or CacheStoreMode for that relationship. @Fetch declares defaults per attribute, optionally per named graph. EntityType gains createEntityGraph() and getNamedEntityGraphs(), and AttributeNode gains addSubgraph() and addTreatedSubgraph().

**Source.** Jakarta Persistence 4.0 API. EclipseLink: [feeba1d3f5](https://github.com/djclarke/eclipselink/commit/feeba1d3f5), [f30ff33cfd](https://github.com/djclarke/eclipselink/commit/f30ff33cfd), [75e451c713](https://github.com/djclarke/eclipselink/commit/75e451c713).

**MCP use.** Named query graphs (requirements 4.9) are built today from EclipseLink batch hints. They could become standard entity graphs with a batch size per relationship. A cache mode per node fits the entity kinds: reference relationships (product, territory) read from the shared cache, writable relationships (order lines) bypass it, in the same graph.

**Differentiation.** Medium, mostly through the per-relationship cache mode combined with entity kinds.

**Roadmap overlap.** Fetch groups, batch reading and join fetching; caching and cache coordination; entity kinds (K1).

### Default to-one fetch type

**What it is.** PersistenceConfiguration.defaultToOneFetchType() and the matching persistence-unit default make many-to-one and one-to-one relationships lazy unless a mapping says otherwise.

**Source.** Jakarta Persistence 4.0 API. EclipseLink: [8ed42c7198](https://github.com/djclarke/eclipselink/commit/8ed42c7198).

**MCP use.** One setting keeps generated models from loading every referenced row, so responses stay small unless a graph asks for more. Low effort for init.

**Differentiation.** Low.

## Notifications and audit

### Programmatic entity listeners

**What it is.** EntityManagerFactory.addListener(entityClass, eventType, consumer) registers a lifecycle listener at runtime and returns an EntityListenerRegistration that can be cancelled.

**Source.** Jakarta Persistence 4.0 API. EclipseLink: [d08bd04e21](https://github.com/djclarke/eclipselink/commit/d08bd04e21) "Implement EntityManagerFactory.addListener()".

**MCP use.** Dynamic entities have no classes to annotate, so listeners have to be registered in code. This API does it through the standard interface: write the audit entry on PostInsert, PostUpdate and PostDelete, and feed future MCP change notifications (subscriptions/listen) for changes made through the server. Registrations can be added and cancelled when a definition is reloaded.

**Differentiation.** Medium. Same scope limit as the roadmap: only changes made through the server.

**Roadmap overlap.** Change notifications (Tier 2); live model reload.

## Schema and model introspection

### Schema validate, populate and export

**What it is.** SchemaManager.populate() runs the load script on demand; PersistenceConfiguration.exportSchema() writes DDL scripts without a database; SchemaManagementAction names the actions, including validate and populate. SchemaManager.validate() came in 3.2.

**Source.** Jakarta Persistence 4.0 API. EclipseLink: [8509242875](https://github.com/djclarke/eclipselink/commit/8509242875), [47b912d974](https://github.com/djclarke/eclipselink/commit/47b912d974), [c140d21136](https://github.com/djclarke/eclipselink/commit/c140d21136), [d6dfa47501](https://github.com/djclarke/eclipselink/commit/d6dfa47501).

**MCP use.** A startup or edit-time check that the definition still matches the database (a dropped column, a renamed table), reported clearly instead of failing on the first query. For samples and tests, populate and export make the H2 sample self-contained.

**Differentiation.** Medium for the drift check; agents get "the definition is out of date" rather than SQL errors.

### Index type and method

**What it is.** @Index gains type and using (for example a PostgreSQL GIN or BRIN index), also in orm_4_0.xsd.

**Source.** Jakarta Persistence 4.0 API. Not yet implemented in EclipseLink's IndexMetadata on master.

**MCP use.** describe_entity could tell the agent which fields are indexed, and how, so it prefers cheap filters. init could record indexes it reads from the schema.

**Differentiation.** Low. A candidate for an EclipseLink contribution.

### Named operation registries

**What it is.** EntityManagerFactory.getNamedStatements(), getResultSetMappings(type) and getNamedQueries(type), plus EntityHandler.getEntityGraphs(type) and EntityType.getNamedEntityGraphs().

**Source.** Jakarta Persistence 4.0 API (named queries map from 3.2). EclipseLink: [c75a01c798](https://github.com/djclarke/eclipselink/commit/c75a01c798).

**MCP use.** The server can list and validate every named operation from the factory at startup through one standard API, and build tools/list from it.

**Differentiation.** Low; internal simplification.

## Native SQL and stored procedures

### Programmatic result set mappings and procedure results

**What it is.** The new jakarta.persistence.sql package builds result set mappings in code (entity, column, constructor, tuple, embedded). StoredProcedureQuery gains getResultList(ResultSetMapping), getResultList(Class), registerResultParameter() for function return values, setParameters(), output values by position, setTimeout() and close().

**Source.** Jakarta Persistence 4.0 API. EclipseLink: [80355d6452](https://github.com/djclarke/eclipselink/commit/80355d6452) "Implement 4.0 features for StoredProcedureQueryImpl"; [5962756b4b](https://github.com/djclarke/eclipselink/commit/5962756b4b) (method-level native queries); [fb294fb06b](https://github.com/djclarke/eclipselink/commit/fb294fb06b) (native query offsets).

**MCP use.** Stored procedure tools and native-SQL reports can map result columns to tuples without annotations, which suits a model built from ORM XML. Database functions (PostgreSQL functions that return a value) become callable through registerResultParameter(). On PostgreSQL, named procedure parameters need eclipselink.jpa.naming_into_indexed=true and declaration order (see docs/entity-agent.md).

**Differentiation.** Medium; it lowers the effort of the roadmap's stored procedure tools on PostgreSQL.

**Roadmap overlap.** Stored procedures as tools (Tier 2).

### Statements (bulk update and delete)

**What it is.** Statement is now separate from Query for JPQL UPDATE and DELETE and for native SQL that returns a row count, with named statements (\<named-statement\>, \<named-native-statement\> in orm_4_0.xsd) and CriteriaStatement.

**Source.** Jakarta Persistence 4.0 API.

**MCP use.** A definition could declare an approved bulk operation (for example "cancel all open orders older than N days for this customer") as a named write. Bulk statements skip per-entity callbacks, validation and version checks, which conflicts with the write rules, so this needs a separate opt-in and confirmation if used at all.

**Differentiation.** Low. Recorded so the decision is explicit.

## Runtime fixes on master that help the MCP

Not differentiators, but reasons the MCP benefits from tracking 6.0 on the databases it targets.

| Fix                                                                      | Why it matters to the MCP                                       | Commit                                                                                                                                       |
|------------------------------------------------------------------------------|---------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| Null UUID binding on PostgreSQL                                              | Nullable UUID columns in PostgreSQL schemas                         | [13f42de407](https://github.com/djclarke/eclipselink/commit/13f42de407)                                                                          |
| OffsetDateTime converted to java.sql.Timestamp                               | ISO-8601 offsets in the fixed JSON type contract                    | [6b48b91e73](https://github.com/djclarke/eclipselink/commit/6b48b91e73)                                                                          |
| H2: FOR UPDATE after LIMIT/OFFSET; LOCALTIMESTAMP                            | Locked, paged reads on the H2 sample                                | [cdc8e572fa](https://github.com/djclarke/eclipselink/commit/cdc8e572fa)                                                                          |
| Fetch-joined collections ordered by @OrderBy; ordering in report fetch joins | Order lines come back in a stable order                             | [40d48d51ca](https://github.com/djclarke/eclipselink/commit/40d48d51ca), [e29f1c4365](https://github.com/djclarke/eclipselink/commit/e29f1c4365) |
| Ordered collection changes kept across flushes and cache coordination        | add_order_line with cached orders and multiple instances            | [62bf0ebf43](https://github.com/djclarke/eclipselink/commit/62bf0ebf43), [a41bf03d47](https://github.com/djclarke/eclipselink/commit/a41bf03d47) |
| Transactional batch reads isolated in the UnitOfWork                         | Batch-read relationships inside a write see the write's own changes | [4abe8ffec2](https://github.com/djclarke/eclipselink/commit/4abe8ffec2)                                                                          |
| Criteria array results preserved                                             | Multi-column report results                                         | [8cacd93b0b](https://github.com/djclarke/eclipselink/commit/8cacd93b0b)                                                                          |
| Reused native and SQL Server paged queries keep correct offsets              | Named queries reused across pages                                   | [fb294fb06b](https://github.com/djclarke/eclipselink/commit/fb294fb06b), [1e127869fe](https://github.com/djclarke/eclipselink/commit/1e127869fe) |
| Weak cache eviction during stale-reference cleanup                           | Long-running server processes                                       | [90b6ccb0fb](https://github.com/djclarke/eclipselink/commit/90b6ccb0fb)                                                                          |

## Not useful for the MCP

- **@JakartaQuery, @NativeQuery and @QueryOptions on methods, static metamodel query references, and Jakarta Data repository discovery.** Annotation-driven and aimed at application code with entity classes. More relevant to the EclipseLink-JPA-skills repository than to the server.
- **@PersistenceAgent injection, package and module descriptors, @Discoverable.** Container and class-scanning features; the server builds its model from ORM XML.
- **QueryFlushMode.** The server does not mix pending changes with queries.
- **Lock timeout handling for ORA-00054** ([b8f42bddca](https://github.com/djclarke/eclipselink/commit/b8f42bddca)). Oracle-specific; excluded under the current rule.

## Sources

- Jakarta Persistence API 4.0.0-M8 sources on Maven Central, compared class by class and by @since 4.0 tags with 3.2.0. EclipseLink 6.0.0-M1 was built against 4.0.0-M7; master builds against 4.0.0-SNAPSHOT.
- EclipseLink master history from [2436d6edd0](https://github.com/djclarke/eclipselink/commit/2436d6edd0) "Start with 6.0" (23 August 2026) to [8cacd93b0b](https://github.com/djclarke/eclipselink/commit/8cacd93b0b) (30 November 2026), orm_4_0.xsd compared with orm_3_2.xsd, and docs/entity-agent.md.
- EclipseLink MCP repository: docs/roadmap.md and the current runtime (ModelRuntime, ToolService, NamedWrite).

## Change log

| Date        | Change                                                                        |
|-----------------|-----------------------------------------------------------------------------------|
| 1 December 2026 | First version: Jakarta Persistence 4.0.0-M8 and EclipseLink master to 8cacd93b0b. |
