# Java

**Scope:** apply this file only when the task involves Java (`*.java`, `pom.xml`, or `mvn`/`mvnw`/`java`/`javac` commands). Otherwise ignore it completely. It adds to `AGENTS.md` and doesn't replace it. Where a repo's own established pattern differs, follow the repo and point out the difference.

## Tooling
- Always use the repo's build wrapper (`./gradlew` / `gradlew.bat`, `./mvnw` / `mvnw.cmd`), never bare `gradle` or `mvn`. Check the repo's target Java baseline (`options.release`, `sourceCompatibility`, `maven.compiler.release`) before using newer JDK APIs.
- Scope builds and tests to the touched module (`./gradlew :<module>:test --tests …`, `./mvnw -pl <module> test -Dtest=…`). Don't run `clean` unless build state is stale.
- Let the repo's formatter and static analysis tools own formatting and checks (`Spotless`, `Error Prone`, `NullAway`, `Checkstyle`, `SpotBugs`); never bypass them or hand-sort imports when a plugin formats them. Fix findings instead of adding `@SuppressWarnings`; when a suppression is genuinely unavoidable, scope it to the narrowest declaration with a justifying comment.
- Never hand-edit generated sources (MapStruct, Protobuf, OpenAPI, ANTLR, annotation processors). Edit the source and regenerate.

## Null safety & types
- Default to non-null with JSpecify (`org.jspecify.annotations`): `@NullMarked` in `package-info.java` and explicit `@Nullable` where null is valid (type-use syntax on arrays: `String @Nullable []`, not `@Nullable String[]`). Never mix legacy nullness annotations (`javax.annotation`, JetBrains) in a JSpecify codebase; pair with Error Prone + NullAway on new projects.
- Validate public boundaries early (`Objects.requireNonNull`, compact record constructors). Never use raw types or unchecked casts.
- Use `Optional` only as a return type for legitimate absence — never for fields, parameters, or collection elements. Never return `null` for an `Optional` or collection (return `Optional.empty()` / `List.of()`).

## Language & modeling
- Use `record` for immutable data carriers (defensive copies like `List.copyOf` in compact constructors for mutable inputs) and `sealed` interfaces/classes with exhaustive `switch` expressions for closed hierarchies. Never use `default:` in a `switch` to catch valid cases; omit it on exhaustive switches or reserve it to throw on truly unexpected values.
- Prefer unmodifiable collection factories (`List.of`, `Set.of`, `Map.of`, `List.copyOf`, `Stream.toList()`) across boundaries.
- Use `java.time` (`Instant`, `LocalDate`, `Duration`) with an injected `Clock` for testable time — never `java.util.Date`, `Calendar`, or `SimpleDateFormat`.
- Use `var` only when the concrete type is obvious on the right-hand side (skip it if the repo forbids `var`).
- Default visibility to package-private for internal classes and members; make types `public` only for real API boundaries. No wildcard imports (`import foo.*;`), no inline fully qualified class names, and no `@author` Javadoc tags.
- Prefer plain loops over dense multi-step streams (see `AGENTS.md`), and never mutate external state inside stream operations.
- Always manage `AutoCloseable` resources with `try-with-resources`.

## Architecture, DI & error handling
- Use constructor injection exclusively (Spring, Quarkus, Guice, or plain Java) — never field injection (`@Autowired` on fields), so dependencies stay `final` and testable without a DI container.
- Catch specific exceptions, never bare `Exception`/`Throwable` outside a top-level boundary; never swallow exceptions or log-and-rethrow; always chain the cause (`new DomainException("…", cause)`).
- Never use `System.out`, `System.err`, or `printStackTrace()`. Use the repo's logger with parameterized messages (`logger.info("order {}", orderId)`), never string concatenation, and never log tokens, credentials, headers, or PII.
- Prefer unchecked domain exceptions for unrecoverable failures; reserve checked exceptions for genuinely recoverable caller conditions.

## Concurrency
- On JDK 21+, prefer virtual threads (`Executors.newVirtualThreadPerTaskExecutor()`) for blocking I/O; never pool virtual threads. Below JDK 24, avoid `synchronized` around blocking I/O (use `ReentrantLock` to avoid pinning); JDK 24+ (JEP 491) unmounts `synchronized` cleanly.
- On JDK 25+, prefer `ScopedValue` over `ThreadLocal` for immutable context propagation across threads.
- Never use `Thread.sleep` for synchronization or polling.

## Tests (only when I ask for them)
- Use JUnit 5 (Jupiter) and AssertJ (`assertThat`, `assertThatThrownBy`) — no JUnit 4 or Hamcrest in new code. Match the repo's test class suffix (`*Test` or `*Tests`).
- Prefer real objects, fakes, and Testcontainers over mocks; use Mockito only at external boundaries, and never mock value objects, records, or types you don't own unless unavoidable.
- Inject `Clock` for time-dependent logic; never use `Thread.sleep` or assert on wall-clock elapsed time.
- Use `@Nested` to group related behaviors and `@ParameterizedTest` for input variations.

## Current language
Reviewed at Java 27 (2026-12-03) against [OpenJDK JDK releases](https://openjdk.org/projects/jdk/) and [JDK 27](https://openjdk.org/projects/jdk/27/). Use the newest form the project's target Java baseline allows:
- 26: HTTP/3 in standard `java.net.http.HttpClient` (JEP 517).
- 25 (LTS): flexible constructor bodies (validate/compute before `super(...)`/`this(...)`, JEP 513), finalized `ScopedValue` over `ThreadLocal` (JEP 506), `import module` declarations (JEP 511), compact source files and instance `main` methods (JEP 512).
- 24: `Stream.gather(...)` with `Gatherers` for custom intermediate ops like windowing/folding (JEP 485), standard `java.lang.classfile` API instead of ASM (JEP 484), `synchronized` no longer pins virtual threads (JEP 491).
- 22: unnamed variables and patterns (`_`) for ignored bindings and catch variables (JEP 456), Foreign Function & Memory API replacing JNI (JEP 454).
- 21 (LTS): record patterns (`case Point(var x, var y) ->`), exhaustive pattern matching for `switch`, virtual threads (`Executors.newVirtualThreadPerTaskExecutor()`), sequenced collections (`getFirst()`/`getLast()`/`reversed()`).
