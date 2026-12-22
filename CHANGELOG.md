# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.11.0, 2026-12-22

- Breaking: `V1AuthorizeUserParams.TargetFlow` changed from `*string` to `*V1AuthorizeUserParamsTargetFlow`, and `V1AuthorizeUserParams.IdpHint` changed from `*string` to `*V1AuthorizeUserParamsIdpHint`. Code that assigns plain string pointers must convert to the new types.
- Added the enum types `V1AuthorizeUserParamsTargetFlow` with the value `V1AuthorizeUserParamsTargetFlowChatgptSiwc`, and `V1AuthorizeUserParamsIdpHint` with the value `V1AuthorizeUserParamsIdpHintClaude`. Both have a `Valid` method.
- Added `Region` (`string`, `region`) to `BranchResponseOutput` and `BranchDetailResponseOutput`.

## v0.10.0, 2026-12-21

- Breaking: added `SourceSha256` (`*string`, `source_sha256`) to the items of `BulkUpdateFunctionBody`. The items are an anonymous struct, so code that builds that struct by hand, or assigns it to `V1BulkUpdateFunctionsJSONRequestBody`, must add the field.
- `V1BulkUpdateFunctions`, `V1BulkUpdateFunctionsWithResponse` and `NewV1BulkUpdateFunctionsRequest` keep their signatures, but their body type has the new field.
- Generated from the Supabase Management API spec, still version 1.0.0.

## v0.9.1, 2026-12-17

- Regenerated the generated code (1 file changed, 3 insertions(+)).
- `OrganizationProjectsResponseOutputProjectsDatabasesInfraComputeSizeSpark`: added.

## v0.9.0, 2026-12-16

- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gain `V1ExchangeProjectTokenWithBody`, `V1ExchangeProjectTokenWithFormdataBody`, `V1ExchangeProjectTokenWithBodyWithResponse` and `V1ExchangeProjectTokenWithFormdataBodyWithResponse`. Custom implementations of these interfaces must add them.
- Added the token exchange endpoint `POST /v1/projects/{ref}/oauth/token` (beta, accepts Vercel Integrations OIDC tokens). `Client` and `ClientWithResponses` have the four new methods, with the helpers `NewV1ExchangeProjectTokenRequestWithBody`, `NewV1ExchangeProjectTokenRequestWithFormdataBody` and `ParseV1ExchangeProjectTokenResponse`.
- Added `V1ExchangeProjectTokenResponse`, which decodes a 200 JSON body into `JSON200` (`*ProjectOAuthTokenResponseOutput`). Added the request body alias `V1ExchangeProjectTokenFormdataRequestBody`.
- Added `ProjectOAuthTokenBody` with the optional fields `Audience`, `GrantType`, `RequestedTokenType`, `SubjectToken` and `SubjectTokenType`.
- Added `ProjectOAuthTokenResponseOutput` with `AccessToken`, `ExpiresIn`, `IssuedTokenType` and `TokenType`, and the enums `ProjectOAuthTokenResponseOutputTokenType` (`ProjectOAuthTokenResponseOutputTokenTypeBearer`) and `ProjectOAuthTokenResponseOutputIssuedTokenType` (`ProjectOAuthTokenResponseOutputIssuedTokenTypeUrnIetfParamsOauthTokenTypeAccessToken`).

## v0.8.0, 2026-12-16

- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gain `V1ScrapeProjectMetricsLegacy` and `V1ScrapeProjectMetricsLegacyWithResponse`. Custom implementations of these interfaces must add them.
- Breaking: `V1ScrapeProjectMetrics` now calls `GET /v1/projects/{ref}/analytics/metrics` instead of `/analytics/endpoints/metrics`. Its docs and the Prometheus `metrics_path` example use the new path.
- Added `V1ScrapeProjectMetricsLegacy` on `Client` and `ClientWithResponses` (`V1ScrapeProjectMetricsLegacyWithResponse`), which keeps calling the old `/analytics/endpoints/metrics` path. Upstream marks it deprecated. Added `V1ScrapeProjectMetricsLegacyParams` with an optional `InstanceId`, `NewV1ScrapeProjectMetricsLegacyRequest`, `ParseV1ScrapeProjectMetricsLegacyResponse` and `V1ScrapeProjectMetricsLegacyResponse`.
- Added `IdpHint` (`*string`, `idp_hint`) to `V1AuthorizeUserParams`.

## v0.7.0, 2026-12-14

- Breaking: `V1ScrapeProjectMetrics` now takes a `*V1ScrapeProjectMetricsParams` argument on `ClientInterface`, `Client`, `ClientWithResponsesInterface` and `ClientWithResponses` (`V1ScrapeProjectMetricsWithResponse`). `NewV1ScrapeProjectMetricsRequest` takes it as a third argument. The new type has an optional `InstanceId` (`*string`, `instance_id`) to scrape a read replica.
- Breaking: `UpdateRunStatusBody.ApiErrors` is now `*[]ActionRunApiError`. Added `ActionRunApiError`, `ActionRunApiErrorStep` and its values `ActionRunApiErrorStepClone`, `ActionRunApiErrorStepConfigure`, `ActionRunApiErrorStepDeploy`, `ActionRunApiErrorStepHealth`, `ActionRunApiErrorStepMigrate`, `ActionRunApiErrorStepPull` and `ActionRunApiErrorStepSeed`. Removed `UpdateRunStatusBodyApiErrorsStep` and its seven values.
- Breaking: `V1ProfileResponseOutput.PrimaryEmail` changed from `string` to `*string`.
- Breaking: removed `ProjectUpgradeEligibilityResponseOutputValidationErrors10TypeProjectHibernating` and `ProjectUpgradeEligibilityResponseOutputValidationErrors9TypeX86Architecture`. Added `ProjectUpgradeEligibilityResponseOutputValidationErrors10TypeX86Architecture`, the variant `ProjectUpgradeEligibilityResponseOutputValidationErrors11` with `ProjectUpgradeEligibilityResponseOutputValidationErrors11Type` and `ProjectUpgradeEligibilityResponseOutputValidationErrors11TypeProjectHibernating`, plus the union methods `AsProjectUpgradeEligibilityResponseOutputValidationErrors11`, `FromProjectUpgradeEligibilityResponseOutputValidationErrors11` and `MergeProjectUpgradeEligibilityResponseOutputValidationErrors11`.
- Added `ColumnName`, `SchemaName`, `TableName` and `TypeName` to `ProjectUpgradeEligibilityResponseOutputValidationErrors9`, and the type value `ProjectUpgradeEligibilityResponseOutputValidationErrors9TypeTableUsingAclitemType`.
- Added `SourceSha256` (`*string`, `source_sha256`) to `DeployFunctionResponseOutput`, `FunctionResponseOutput`, `FunctionSlugResponseOutput`, `V1CreateAFunctionParams` and `V1UpdateAFunctionParams`. The `Functions` items of `BulkUpdateFunctionResponseOutput` gain it too, so code that builds that anonymous struct by hand must add the field.
- Added `ForceBundle` to `V1DeployAFunctionParams`.
- Added the region provider values `RegionsInfoV1OutputAllSpecificProviderAWSSPARK` and `RegionsInfoV1OutputRecommendationsSpecificProviderAWSSPARK`.

## v0.6.3, 2026-12-11

- Raised the `go` directive in `go.mod` from 1.26.11 to 1.26.12. The release fixes three standard library vulnerabilities, including GO-2026-7049 in `net/http`.
- Updated `Dockerfile.dev` to the `golang:1.26.12-trixie` base image, pinned by digest.
- Updated the minimum Go version in the setup reference to 1.26.12.
- No exported API changed.

## v0.6.2, 2026-12-01

- Added `ApiErrors` (`*[]struct{...}`, `api_errors`) to `UpdateRunStatusBody`. Each item has `Method`, `Path`, `StatusCode` (0 if the request timed out) and `Step`. For each step whose status is in the request, the errors replace its stored errors, or clear them if none are listed.
- Added the enum `UpdateRunStatusBodyApiErrorsStep` with `UpdateRunStatusBodyApiErrorsStepClone`, `UpdateRunStatusBodyApiErrorsStepConfigure`, `UpdateRunStatusBodyApiErrorsStepDeploy`, `UpdateRunStatusBodyApiErrorsStepHealth`, `UpdateRunStatusBodyApiErrorsStepMigrate`, `UpdateRunStatusBodyApiErrorsStepPull` and `UpdateRunStatusBodyApiErrorsStepSeed`. Its `Valid` method accepts them.
- Updated the doc example of `UpdateRunStatusBody` to show `api_errors`.
- No existing exported names changed.

## v0.6.1, 2026-11-27

- Added a `JSON400` field (`*PlanGateErrorBody`) and a `GetJSON400` method to `V1RestorePitrBackupResponse`. `ParseV1RestorePitrBackupResponse` now decodes a JSON 400 response body into it.
- Updated the doc comment of `PlanGateErrorBody.Error.UpgradeUrl`: it can point to the project add-ons page when a per-project add-on is missing. No type change.

## v0.6.0, 2026-11-19

- Added the log query endpoint `POST /v1/projects/{ref}/analytics/endpoints/logs`: `ClientInterface.V1PostProjectLogs` and `V1PostProjectLogsWithBody`, with matching methods on `Client`, `ClientWithResponses` (`V1PostProjectLogsWithResponse`, `V1PostProjectLogsWithBodyWithResponse`), and the helpers `NewV1PostProjectLogsRequest`, `NewV1PostProjectLogsRequestWithBody`, `ParseV1PostProjectLogsResponse`.
- Added the response type `V1PostProjectLogsResponse`, the body type `V1PostProjectLogsBody` and the alias `V1PostProjectLogsJSONRequestBody`.
- Added `Lql` (`*string`, query parameter `lql`) to `V1GetProjectLogsParams`. `NewV1GetProjectLogsRequest` sends it when set.
- Added the endpoint `DELETE /v1/projects/{ref}/functions` that deletes all Edge Functions of a project: `ClientInterface.V1DeleteAllFunctions`, `Client.V1DeleteAllFunctions`, `ClientWithResponses.V1DeleteAllFunctionsWithResponse`, `NewV1DeleteAllFunctionsRequest`, `ParseV1DeleteAllFunctionsResponse` and the response type `V1DeleteAllFunctionsResponse`.
- Added `DedicatedScope` (`*bool`, `dedicated_scope`) to `CreateProviderBody` and to the `Saml` object of `CreateProviderResponseOutput`, `DeleteProviderResponseOutput`, `GetProviderResponseOutput` and the items of `ListProvidersResponseOutput`. These response fields are anonymous structs, so code that builds those struct types by hand must add the field.
- Added a `JSON402` field (`*PlanGateErrorBody`) and a `GetJSON402` method to `V1CreateASsoProviderResponse` and `V1UpdateASsoProviderResponse`.
- Breaking for custom implementations: `ClientInterface` and `ClientWithResponsesInterface` have new methods (`V1PostProjectLogs`, `V1PostProjectLogsWithBody`, `V1DeleteAllFunctions` and the matching `WithResponse` methods), so custom implementations must add them.
- Reformatted the doc comments of `V1GetProjectLogs`. No behavior change.

## v0.5.4, 2026-11-17

- Added the project status value `RIGHTSIZING` to five enums: `BranchDetailResponseOutputStatusRIGHTSIZING`, `BranchResponseOutputPreviewProjectStatusRIGHTSIZING`, `OrganizationProjectsResponseOutputProjectsStatusRIGHTSIZING`, `V1ProjectResponseOutputStatusRIGHTSIZING` and `V1ProjectWithDatabaseResponseOutputStatusRIGHTSIZING`. Their `Valid` methods accept it.
- No existing exported names changed.

## v0.5.3, 2026-11-16

- Added seven optional fields to `V1CreateProjectBody`: `AuthSiteUrl` (`*string`, `auth_site_url`), `DataApiExposedSchemas` (`*[]string`, `data_api_exposed_schemas`), `DataApiRevokeDefaultPrivileges` (`*bool`, `data_api_revoke_default_privileges`), `DataApiUseApiSchema` (`*bool`, `data_api_use_api_schema`), `DbSql` (`*string`, `db_sql`), `GithubInstallationId` (`*int`, `github_installation_id`) and `GithubRepositoryId` (`*int`, `github_repository_id`).
- Added `DisableStatementTimeout` (`*bool`, `disable_statement_timeout`) to `V1ReadOnlyQueryBody` and `V1RunQueryBody`.
- No existing exported names changed.
- Generated from the Supabase Management API spec, still version 1.0.0.

## v0.5.2, 2026-11-12

- Added `ExternalEmailMagicLinkDisabled` (`*bool`, `external_email_magic_link_disabled`) to `AuthConfigResponseOutput` and `UpdateAuthConfigBody`.
- The Supabase Management API now documents a 402 response for ten endpoints. These response types have a new `JSON402` field (`*PlanGateErrorBody`) and a `GetJSON402` method: `V1BulkUpdateFunctionsResponse`, `V1CreateAFunctionResponse`, `V1CreateAProjectResponse`, `V1CreateProjectApiKeyResponse`, `V1DeployAFunctionResponse`, `V1ModifyDatabaseDiskResponse`, `V1RestoreAProjectResponse`, `V1UpdateAuthServiceConfigResponse`, `V1UpdateProjectApiKeyResponse` and `V1UpdateStorageConfigResponse`.
- The matching `Parse...Response` functions decode a JSON body on status 402 into `JSON402`.
- No existing exported names changed.
- Generated from the Supabase Management API spec, still version 1.0.0.

## v0.5.1, 2026-11-11

- The Supabase Management API now documents a 402 response for creating and updating a branch. `V1CreateABranchResponse` and `V1UpdateABranchConfigResponse` have a new `JSON402` field (`*PlanGateErrorBody`) and a `GetJSON402` method.
- `ParseV1CreateABranchResponse` and `ParseV1UpdateABranchConfigResponse` decode a JSON body on status 402 into `JSON402`.
- Raised the Go requirement from 1.26.10 to 1.26.11 in `go.mod`, the development image and the setup notes of the agent skill. Go 1.26.11 fixes GO-2026-6859 in `net/http`, which `govulncheck` flagged.
- No existing exported names changed.

## v0.5.0, 2026-11-10

- Added `ProjectRef` (`*string`, query parameter `project_ref`) to `V1AuthorizeUserParams`. `NewV1AuthorizeUserRequest` sends it when set.
- Breaking: the `Timestamp` field of the items in `V1GetUsageApiCountResponseOutput.Result` changed from `time.Time` to `string`. Code that reads it as a time must parse the string.

## v0.4.1, 2026-11-06

- Added the partial Postgres config update endpoint (`PATCH /v1/projects/{ref}/config/database/postgres`): `ClientInterface.V1PatchPostgresConfig` and `V1PatchPostgresConfigWithBody`, with matching methods on `Client`, `ClientWithResponses` (`V1PatchPostgresConfigWithResponse`, `V1PatchPostgresConfigWithBodyWithResponse`), and the helpers `NewV1PatchPostgresConfigRequest`, `NewV1PatchPostgresConfigRequestWithBody`, `ParseV1PatchPostgresConfigResponse`.
- Added the response type `V1PatchPostgresConfigResponse` and the request body alias `V1PatchPostgresConfigJSONRequestBody` for `UpdatePostgresConfigBody`.
- Added `ProjectRefs` (`*[]string`, `null` means all projects) and `Scope` (`*string`) to `OAuthTokenResponseOutput`.
- Custom implementations of `ClientInterface` and `ClientWithResponsesInterface` must add the new `V1PatchPostgresConfig` methods.

## v0.4.0, 2026-11-05

- Added the network restrictions review endpoint: `ClientInterface.V1ReviewNetworkRestrictions` and `V1ReviewNetworkRestrictionsWithBody`, with matching methods on `Client`, `ClientWithResponses` (`V1ReviewNetworkRestrictionsWithResponse`, `V1ReviewNetworkRestrictionsWithBodyWithResponse`), and the helpers `NewV1ReviewNetworkRestrictionsRequest`, `NewV1ReviewNetworkRestrictionsRequestWithBody`, `ParseV1ReviewNetworkRestrictionsResponse`.
- Added the request type `NetworkRestrictionsReviewRequest` (alias `V1ReviewNetworkRestrictionsJSONRequestBody`) and the enum `NetworkRestrictionsReviewRequestAction` with `NetworkRestrictionsReviewRequestActionApply` and `NetworkRestrictionsReviewRequestActionReject`.
- Added `PendingConfig` and `PendingRequestedAt` to `NetworkRestrictionsResponseOutput`.
- Added `ColumnName`, `SchemaName`, `TableName` and `TypeName` to `ProjectUpgradeEligibilityResponseOutputValidationErrors8`, and the constant `ProjectUpgradeEligibilityResponseOutputValidationErrors8TypeTableUsingRegType`.
- Added the union variant `ProjectUpgradeEligibilityResponseOutputValidationErrors10` with `AsProjectUpgradeEligibilityResponseOutputValidationErrors10`, `FromProjectUpgradeEligibilityResponseOutputValidationErrors10` and `MergeProjectUpgradeEligibilityResponseOutputValidationErrors10`.
- Breaking: removed `ProjectUpgradeEligibilityResponseOutputValidationErrors8TypeX86Architecture` and `ProjectUpgradeEligibilityResponseOutputValidationErrors9TypeProjectHibernating`. The values moved to `ProjectUpgradeEligibilityResponseOutputValidationErrors9TypeX86Architecture` and `ProjectUpgradeEligibilityResponseOutputValidationErrors10TypeProjectHibernating`.
- Added `ClientInterface.V1ReviewNetworkRestrictions` methods, so custom implementations of `ClientInterface` and `ClientWithResponsesInterface` must add them.

## v0.3.7, 2026-11-04

- Added the project status value `PROMOTING` to five enums: `BranchDetailResponseOutputStatusPROMOTING`, `BranchResponseOutputPreviewProjectStatusPROMOTING`, `OrganizationProjectsResponseOutputProjectsStatusPROMOTING`, `V1ProjectResponseOutputStatusPROMOTING` and `V1ProjectWithDatabaseResponseOutputStatusPROMOTING`. Their `Valid` methods accept it.
- Added a fifth warning variant to the project upgrade eligibility response: `ProjectUpgradeEligibilityResponseOutputWarnings4`, with a `Type` field of the new type `ProjectUpgradeEligibilityResponseOutputWarnings4Type` (value `ProjectUpgradeEligibilityResponseOutputWarnings4TypeCollationReindexRequired`, `collation_reindex_required`).
- Added the union methods `AsProjectUpgradeEligibilityResponseOutputWarnings4`, `FromProjectUpgradeEligibilityResponseOutputWarnings4` and `MergeProjectUpgradeEligibilityResponseOutputWarnings4` on `ProjectUpgradeEligibilityResponseOutput_Warnings_Item`.
- No existing exported names changed.
- Generated from the Supabase Management API spec, still version 1.0.0.

## v0.3.6, 2026-10-31

- Added the PostgREST pool settings `DbPoolMaxIdletime` and `DbPoolMaxLifetime` (both `*int`) to `V1UpdatePostgrestConfigBody`, `V1PostgrestConfigResponseOutput` and `PostgrestConfigWithJWTSecretResponseOutput`.
- On the response types the fields are `db_pool_max_idletime` and `db_pool_max_lifetime`. A `null` value means the server uses 30 for idle time and 1800 for lifetime.
- No existing exported names changed.
- Generated from the Supabase Management API spec, still version 1.0.0.

## v0.3.5, 2026-10-28

- Regenerated the generated code (1 file changed, 47 insertions(+), 44 deletions(-)).
- `V1ProjectAdvisorsResponseOutputLintsNameRealtimeConcurrentUsersNearLimit`: added.

## v0.3.4, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.3.3, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.

## v0.3.2, 2026-10-26

- The Supabase Management API now documents a 404 response for the project API key endpoints. The generated parsers `ParseV1GetProjectApiKeyResponse`, `ParseV1UpdateProjectApiKeyResponse` and `ParseV1DeleteProjectApiKeyResponse` handle status 404 as a response with no body.
- No exported names changed.
- Generated from the Supabase Management API spec, still version 1.0.0.

## v0.3.1, 2026-10-23

- Added two advisor lint names to `V1ProjectAdvisorsResponseOutputLintsName`: `V1ProjectAdvisorsResponseOutputLintsNameRealtimeAuthorizationTimeouts` (`realtime_authorization_timeouts`) and `V1ProjectAdvisorsResponseOutputLintsNameRealtimePostgresChangesSpike` (`realtime_postgres_changes_spike`). The `Valid` method accepts both.
- Raised the Go requirement from 1.26.9 to 1.26.10 in `go.mod`, the development image and the setup notes of the agent skill. Go 1.26.10 fixes GO-2026-6809 in `crypto/x509`, which `govulncheck` flagged.
- Generated from the Supabase Management API spec, still version 1.0.0.

## v0.3.0, 2026-10-20

- The Supabase Management API now describes the update-function request body for two content types. The generated `V1UpdateFunctionBody` type is renamed to `V1UpdateFunctionBodyJson`, with the same fields `Body`, `Name` and `VerifyJwt`.
- Added `V1UpdateFunctionBodyEszip`, an alias of `openapi_types.File`, for the raw Brotli-compressed ESZIP upload. Its doc comment lists the `EZBR` magic bytes and the `ezbr_sha256` query parameter.
- `V1UpdateAFunctionJSONRequestBody` now aliases `V1UpdateFunctionBodyJson`. Code that names `V1UpdateFunctionBody` must switch to the new name.
- Generated from the Supabase Management API spec, still version 1.0.0.

## v0.2.0, 2026-10-19

- The Supabase Management API renamed the `RegionsInfo_Output` schema to `RegionsInfoV1_Output`. The generated `RegionsInfoOutput` type is renamed to `RegionsInfoV1Output`, along with its twelve nested enum types: `RegionsInfoOutputAllSmartGroupCode`, `RegionsInfoOutputAllSmartGroupType`, `RegionsInfoOutputAllSpecificCode`, `RegionsInfoOutputAllSpecificProvider`, `RegionsInfoOutputAllSpecificStatus`, `RegionsInfoOutputAllSpecificType`, `RegionsInfoOutputRecommendationsSmartGroupCode`, `RegionsInfoOutputRecommendationsSmartGroupType`, `RegionsInfoOutputRecommendationsSpecificCode`, `RegionsInfoOutputRecommendationsSpecificProvider`, `RegionsInfoOutputRecommendationsSpecificStatus` and `RegionsInfoOutputRecommendationsSpecificType` become the matching `RegionsInfoV1Output...` names.
- `V1GetAvailableRegionsResponse.JSON200` and its `GetJSON200` method now return `*RegionsInfoV1Output` instead of `*RegionsInfoOutput`.
- The fields and enum values are the same. Code that names the old types must switch to the new names.
- Generated from the Supabase Management API spec, still version 1.0.0.

## v0.1.2, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.1, 2026-10-17

- Documentation only. The README and `AGENTS.md` describe the daily regeneration workflow: what it checks, how it fixes failing checks, how it picks the next version and which paths a fix may not touch.

## v0.1.0, 2026-10-16

- Added `supabase`, a REST client generated with oapi-codegen from Supabase's OpenAPI document (Supabase API (v1), spec version 1.0.0, OpenAPI 3.0.0, from api.supabase.com/api/v1-json). It covers all 115 paths of the Management API: organizations, projects, branches, database and pooler config, auth config, edge functions, secrets, custom domains, network restrictions, billing add-ons, analytics and OAuth.
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- `make generate` downloads the current spec, keeps the array form of the health endpoint's string-or-array `services` parameter, renames the deprecated `connectionString` field to `DeprecatedConnectionString`, and regenerates the client into `types.gen.go` and `client.gen.go`. The spec is not committed.
- Added the `go-supabase-management` agent skill. Install it with `claude plugin install go-supabase-management@psyb0t` (Claude Code), `codex plugin add go-supabase-management@psyb0t` (Codex) or `openclaw skills install @psyb0t/go-supabase-management` (ClawHub).
