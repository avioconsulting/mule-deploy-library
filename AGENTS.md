# AGENTS.md

- Mule deployment tooling for Anypoint Platform: a Groovy/Java library, a Groovy deployment DSL, a CLI, and a Maven plugin.

## Build and test

- Use the root Maven Wrapper (`./mvnw`, Maven 3.8.6) and Temurin 17, as in [GitHub Actions](.github/workflows/build.yml).
- The root POM targets Java 8 and enforces a Java 8 dependency bytecode ceiling; keep source and dependency changes compatible with that baseline.
- Build all modules and install local artifacts without running tests: `./mvnw --no-transfer-progress --batch-mode clean install -DskipTests`.
- Build and run the reactor unit suites: `./mvnw --no-transfer-progress --batch-mode clean verify -Dtest=UnitTestSuite` (about 3 minutes in a local Temurin 17 run).
- Verify just the library and its parent with a focused test: `./mvnw --no-transfer-progress --batch-mode -pl library -am clean verify -Dtest=ApiSpecificationTest`.
- Run a single library test class: `./mvnw --no-transfer-progress --batch-mode -pl library -Dtest=ApiSpecificationTest clean test`. Substitute the test class that covers the change.
- Start with `clean` for local verification: the GDSL generator removes its copied template from the output directory, so an incremental build can fail to find `evaluate.gdsl.vm`.
- `verify` includes compilation (Groovy-Eclipse), the dependency bytecode check, and Surefire tests.
- Run the focused regression test first, then the reactor unit suites before finishing a code fix.

## Repository layout

- [`library/`](library/) owns deployment behavior:
  - `com.avioconsulting.mule.deployment.api` contains `DeployerFactory`, `IDeployer`, request models, and policy models.
  - `com.avioconsulting.mule.deployment.dsl` implements the script interface.
  - `com.avioconsulting.mule.deployment.internal` contains the runtime and HTTP implementations.
- [`cli/`](cli/) owns the picocli entry point `DeployerCommandLine`. Appassembler produces the `muleDeploy` launcher in `cli/target/appassembler`.
- [`maven-plugin/`](maven-plugin/) owns `MuleDeployMojo`, `ValidateMojo`, and Maven parameter mapping; test Mojo or POM parameter changes there. See [the example Mule project](maven-plugin/examples/mule4_project/).

## Generated sources

- Apollo generates the Exchange GraphQL client from [`library/src/main/graphql/exchange_query.graphql`](library/src/main/graphql/exchange_query.graphql) and fetches the Anypoint schema during the build. Change the query source rather than generated Java.
- The GDSL is generated during compilation from [`library/src/main/resources/evaluate.gdsl.vm`](library/src/main/resources/evaluate.gdsl.vm) and the library's enum values. Change those sources when adding DSL options.

## Compatibility

- Treat the library API, documented DSL syntax and defaults, CLI flags, and Maven goals and properties as caller-facing contracts. Preserve existing method signatures, overloads, and defaults; check with maintainers before a breaking change.
- Both wrappers delegate to the deployer. Put shared deployment behavior in `library/` and keep CLI and Maven argument translation in their own modules.
- Preserve the distinctions between offline DSL validation, online read-only validation, and deployment.
- The Maven `validate` goal runs offline with placeholder properties; use it for a DSL-only reproduction.
- Deployment target behavior differs across CloudHub 1.0, CloudHub 2.0, Runtime Fabric, and on-premises. Check the relevant request model and subdeployer before applying a target-specific change across runtimes.

## Tests and CI

- Tests live under each module's `src/test/java`; Groovy tests are compiled there alongside Java suite classes.
- Some unit tests invoke Maven to package `src/test/resources/mule4_project`, so a failure in that nested build can surface as a deployment test failure.
- The `UnitTestSuite` classes provide a local validation path without Anypoint deployment credentials. Use the matching target's request, DSL, or subdeployer tests for library regressions and the affected wrapper's tests for input mapping.
- Live tests under [`library/src/test/java/com/avioconsulting/mule/integrationtest`](library/src/test/java/com/avioconsulting/mule/integrationtest/) require Anypoint credentials and can modify deployed apps. Run them only against an authorized test environment.
- GitHub Actions runs `Build and Publish` on pushes to `main`, `feat/**`, `chore/**`, and `fix/**`, and on pull requests to `main`. Its shared Maven build compiles and verifies with the Mule EE repository configured; confirm the actual suite and test results in the build run.
- `Build-Setup` intends to select `UnitTestSuite` for non-`main` branch pushes. It writes `GITHUB_TEST_SUITE` to `$GITHUB_ENV`, although `Build-Maven` reads a step output. Use the explicit suite selector above for local runs.
- Have a member of the team listed in [`CODEOWNERS`](CODEOWNERS) review changes.

## AI issue triage and fixes

- Apply `bug` for reproducible incorrect behavior, `enhancement` for new or changed capability, and `question` for usage help. Use `documentation` for doc-only gaps when the workflow permits it. Preserve existing labels and use only labels that exist and are allowed by the workflow.
- Ask which interface failed (library, DSL, CLI, or Maven plugin), the artifact version, Java and Maven versions as applicable, and whether it fails in local or CI execution.
- Ask for the deployment target and Mule runtime version, the step that fails (validation, Exchange publish, deployment, API Manager, or policy sync), and the authentication type (connected app or username/password).
- Request a minimal sanitized `muleDeploy.groovy`, request object, CLI invocation, or plugin POM fragment; expected versus actual behavior; and the first relevant error or HTTP status. For target-specific behavior, include a minimal request/response sample if it can be shared safely.
- Use placeholders for passwords, connected-app secrets, tokens, auth headers, org and environment identifiers, and private hostnames. A scrubbed snippet and the relevant stack trace are enough; do not request an unredacted effective POM or complete deployment logs.
- For a fix, reproduce with the relevant module test or offline validation where possible. Verify the affected module and reactor unit suites, and report when live behavior could not be checked.

## Updating consumer documentation

- Update the affected [library](library/README.md), [CLI](cli/README.md), or [Maven plugin](maven-plugin/README.md) usage when an approved change alters a public contract.
- For a new or changed DSL option, update the closest target-specific example in [`library/examples/`](library/examples/) or the Maven plugin's [example project](maven-plugin/examples/mule4_project/).
