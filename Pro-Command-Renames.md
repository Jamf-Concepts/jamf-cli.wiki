# Pro Command Renames

In **v1.29.0** every `jamf-cli pro` resource command name changed source. Names now come from the Jamf Pro API's own OpenAPI tags and URL paths. They used to come from the filename each resource's paths were split into — upstream's jss module names, which appear in no published spec and in no API reference.

**163 resources became 135**: 38 renamed, 24 merged, 13 split. Every former name still works until **2027-03-09**, and warns on stderr while it does.

## Do I need this page?

Yes, if you script `jamf-cli pro` and have not run your scripts against v1.29.0 yet. The renames are broad and one class of breakage is silent.

No, if you only use `protect`, `school`, `security` or `platform`. Nothing outside the `pro` namespace is affected, and nothing addressing the **Classic API** moved: all 53 `/JSSResource` resources keep their names.

`pro classic-ldap` looks like a counter-example and is not one. It is a modern Pro API resource at `/v1/classic-ldap/{id}` whose OpenAPI tag is literally `classic-ldap`, and it *was* renamed — from `pro classic-ldaps`. The Classic API's LDAP resource is `pro classic-ldap-servers`, which is unchanged.

If you only ever type commands interactively, the deprecation warning will find you.

> **What this page is not.** Almost nothing here changes the request the CLI sends. Every rename is a command name, and the HTTP call behind it is the one v1.28.0 made. The exceptions are enumerated: [9 endpoints are no longer ingested](#9-endpoints-are-no-longer-ingested), and the handful of commands whose name used to point at the wrong endpoint are called out where they appear.

## The five ways this can break you

Find yours, then read that section.

| Symptom | Exit code | Section |
|---|---|---|
| It works, and prints `warning: … is a deprecated name` | unchanged | [The migration window](#the-migration-window) |
| `` `pro X Y` no longer exists: the operation moved …`` | 2 | [48 invocations an alias cannot cover](#48-invocations-an-alias-cannot-cover) |
| `` `pro X Y` no longer names this operation …`` | 2 | [3 verbs whose meaning moved](#3-verbs-whose-meaning-moved) |
| `` `pro X` no longer exists: …`` with no replacement named | 1 | [3 withdrawn names](#3-withdrawn-names) |
| **It exits 0 and prints help text where it used to print data** | 0 | [3 former leaves that are now command groups](#3-former-leaves-that-are-now-command-groups) |

The last row is the one to check even if nothing has failed yet. A pipeline reading its output does not fail — it reads a usage message as data.

## Why the names changed

The old name was a filename, and four unrelated things were being read off that filename with nothing stating any of them: the command name, which API version family the endpoint belonged to, whether a `-preview` tag reached a command at all, and whether the ingest was allowed to delete the file.

Two defects followed.

**The ingest was not reproducible.** Wiping `specs/` and re-ingesting the same document produced 132 resources instead of 169 — 73 operations dropped and 18 `-preview` endpoints published as commands — at exit 0.

**Version consolidation keyed on a `-vN` filename suffix.** That is how this CLI came to send `/v3/computers-inventory` on every `pro computers-inventory` command while `/v4` was the version the gateway served, and why the two v4-only operations (`erase`, `remove-mdm-profile`) were never generated at all. Nothing failed: v3 answered on an instance. It surfaced only when the gateway withdrew v1, v2 and v3, at which point the version the CLI happened to send became the one refused before a request leaves the process.

Both are now properties of the paths rather than of a filename. Ten of the renames were outright bugs the filenames had baked in — eight double plurals (`csas`, `slasas`, `oidcs`, `cloud-informations`, `inventory-informations`, `jamf-pro-informations`, `device-compliance-informations`, `jamf-remote-assist-session-histories`), `mac-os-managed-software-updates`, and two names that described the wrong thing: `patch-titles` held a single `POST` accepting a disclaimer, and `dss-proxies` held `/v1/dss-declarations/{id}`.

`pro users` and `pro patch-policies` **keep their names**, and both were briefly on the renamed list. A resource whose paths carry two tags has to be named by one of them, and the tag was being taken from whichever of its paths sorted last — which named the `/v1/users` CRUD after two `recalculate` actions tagged `smart-user-groups`, and `/v2/patch-policies` after its own logs sub-path. `pro user-smart-groups` and `pro patch-policy-logs` are the aliases now, both resources having folded into the one they act on, and every verb from each survives under its new parent unchanged.

## The migration window

Every former resource name resolves until **2027-03-09**. 100 of them resolve to their replacement and warn; 3 refuse, because their endpoints are no longer ingested.

```
$ jamf-cli pro icons list
warning: `icons` is a deprecated name for `icon` and stops working after 2027-03-09. Use `pro icon`.
```

The warning goes to **stderr** and the command then runs normally, so stdout is unchanged and a pipeline keeps working. It is **not silenced by `--quiet` or `--no-hints`** — a migration signal a CI job can turn off is a migration signal a CI job will not see.

It also fires wherever a global flag sits. `jamf-cli pro -p ci-svc icons get 1` used to read `ci-svc` as the resource name and print nothing, which meant the signal the whole window rests on was absent for all 100 names in the one invocation shape CI uses most.

After 2027-03-09 the aliases are deleted. The build fails until they are, and 60 days ahead of that a weekly scheduled build starts failing, so the removal is written rather than discovered.

`pro jcds` is the one former name that is **not** on the expiring list. It is a curated short alias now, along with `pro jcds-files` for the half the sub-resource split gave a command of its own. `jamf-cloud-distribution-service-files` is 37 characters and is not a name anyone types.

### Telling a permanent alias from an expiring one

Both kinds resolve silently in `--help` and both appear in the `aliases` field of `jamf-cli commands -o json`, which does not distinguish them. The warning on stderr is the only signal that separates the two: a curated short alias (`comp`, `cat`, `bp`, `jcds`) never warns, and every one of the 100 retired names always does.

## The renamed resources

96 names, each a cobra alias on its replacement. Every one warns and works.

| Was | Is now |
|---|---|
| `pro access-managements` | `pro enrollment` |
| `pro account-preferences` | `pro jamf-pro-account-preferences` |
| `pro activation-codes` | `pro activation-code` |
| `pro api-roles-privileges` | `pro api-role-privileges` |
| `pro app-installer-deployments` | `pro app-installers-deployments` |
| `pro app-installer-titles` | `pro app-installers-titles` |
| `pro app-requests` | `pro app-request` |
| `pro authentications` | `pro api-authentication` |
| `pro cache` | `pro cache-settings` |
| `pro certificate-authorities` | `pro certificate-authority` |
| `pro change-passwords` | `pro jamf-pro-user-account-settings` |
| `pro classic-ldaps` | `pro classic-ldap` |
| `pro cloud-azure-defaults` | `pro cloud-azure` |
| `pro cloud-azures` | `pro cloud-azure` |
| `pro cloud-distribution-points` | `pro cloud-distribution-point` |
| `pro cloud-id-p-configurations` | `pro cloud-idp` |
| `pro cloud-id-p-histories` | `pro cloud-idp` |
| `pro cloud-id-p-test-searches` | `pro cloud-idp` |
| `pro cloud-informations` | `pro cloud-information` |
| `pro cloud-ldap-connections` | `pro cloud-ldap` |
| `pro cloud-ldap-defaults` | `pro cloud-ldap` |
| `pro cloud-ldap-key-stores` | `pro cloud-ldap` |
| `pro cloud-ldap-mappings` | `pro cloud-ldap` |
| `pro cloud-ldaps` | `pro cloud-ldap` |
| `pro computer-prestage-scopes` | `pro computer-prestages` |
| `pro computer-smart-groups` | `pro computer-inventory` |
| `pro computers-inventory` | `pro computer-inventory` |
| `pro country-codes` | `pro app-store-country-codes` |
| `pro csas` | `pro csa` |
| `pro dashboards` | `pro dashboard` |
| `pro database-connections` | `pro jamf-pro-initialization` |
| `pro ddm-status` | `pro declarative-device-management` |
| `pro ddm-syncs` | `pro declarative-device-management` |
| `pro device-compliance-informations` | `pro conditional-access` |
| `pro device-enrollment-instance-sync-states` | `pro device-enrollments` |
| `pro device-enrollment-instances` | `pro device-enrollments` |
| `pro digi-cert-settings` | `pro digicert` |
| `pro distribution-points` | `pro distribution-point` |
| `pro dss-proxies` | `pro declarative-device-management` |
| `pro enrollment-customization-panels` | `pro enrollment-customization` |
| `pro enrollment-customizations` | `pro enrollment-customization` |
| `pro enrollment-settings` | `pro enrollment` |
| `pro erase-device-computers` | `pro computer-inventory` |
| `pro erase-device-mobiles` | `pro mobile-devices` |
| `pro health-checks` | `pro health-check` |
| `pro icons` | `pro icon` |
| `pro inventory-informations` | `pro inventory-information` |
| `pro inventory-preloads` | `pro inventory-preload` |
| `pro jamf-connect-deployment-tasks` | `pro jamf-connect` |
| `pro jamf-connects` | `pro jamf-connect` |
| `pro jamf-packages` | `pro jamf-package` |
| `pro jamf-pro-informations` | `pro jamf-pro-information` |
| `pro jamf-pro-versions` | `pro jamf-pro-version` |
| `pro jamf-protect-deployment-tasks` | `pro jamf-protect` |
| `pro jamf-protect-plans` | `pro jamf-protect` |
| `pro jamf-remote-assist-session-histories` | `pro jamf-remote-assist` |
| `pro last-logins` | `pro last-login` |
| `pro ldap-rs` | `pro ldap` |
| `pro local-admin-passwords` | `pro local-admin-password` |
| `pro log-flushings` | `pro log-flushing` |
| `pro mac-os-managed-software-updates` | `pro macos-managed-software-updates` |
| `pro mdm-commands` | `pro mdm` |
| `pro mdm-renewals` | `pro mdm-renewal` |
| `pro mobile-device-enrollment-profiles` | `pro mobile-device-enrollment-profile` |
| `pro mobile-device-inventory-details` | `pro mobile-devices` |
| `pro mobile-device-prestage-scopes` | `pro mobile-device-prestages` |
| `pro mobile-device-prestage-sync-states` | `pro mobile-device-prestages` |
| `pro mobile-device-smart-groups` | `pro mobile-devices` |
| `pro notifications` | `pro jamf-pro-notifications` |
| `pro oauth-token-sessions` | `pro sso-oauth-session-tokens` |
| `pro oidcs` | `pro oidc` |
| `pro onboarding-configuration` | `pro onboarding` |
| `pro onboardings` | `pro onboarding` |
| `pro package-deployments` | `pro mdm` |
| `pro patch-policy-logs` | `pro patch-policies` |
| `pro patch-titles` | `pro patch-management` |
| `pro reenrollment` | `pro re-enrollment` |
| `pro remove-computer-mdm-profiles` | `pro computer-inventory` |
| `pro remove-mobile-device-mdm-profiles` | `pro mobile-devices` |
| `pro renew-mdm-profiles` | `pro mdm` |
| `pro return-to-service-configurations` | `pro return-to-service` |
| `pro schedulers` | `pro scheduler` |
| `pro self-service-branding-images` | `pro self-service` |
| `pro service-discovery` | `pro service-discovery-enrollment` |
| `pro slasas` | `pro slasa` |
| `pro sso-failovers` | `pro sso-settings` |
| `pro static-computer-groups` | `pro computer-groups-static-groups` |
| `pro systems` | `pro jamf-pro-initialization` |
| `pro teacher-settings` | `pro teacher-app` |
| `pro team-viewer-remote-administrations` | `pro team-viewer-remote-administration` |
| `pro user-accounts` | `pro accounts` |
| `pro user-preferences` | `pro jamf-pro-user-account-settings` |
| `pro user-smart-groups` | `pro users` |
| `pro venafis` | `pro venafi` |
| `pro vpp-locations` | `pro volume-purchasing-locations` |
| `pro vpp-subscriptions` | `pro volume-purchasing-subscriptions` |

### Four that redirect two tokens deep

A cobra alias is a name on one command, so it can only resolve to a direct child of `pro`. These four point at a *nested* command and are registered as a hidden second instance of that subtree, built from the same generated constructor, so the redirect cannot drift from what it redirects to. Each warns and works.

| Was | Is now |
|---|---|
| `pro account-driven-user-enrollment-session-token-settings` | `pro enrollment adue-session-token-settings` |
| `pro app-installer-global-settings` | `pro app-installers global-settings` |
| `pro self-service-settings` | `pro self-service settings` |
| `pro sso-settings-cert` | `pro sso-settings cert` |

`pro self-service-settings get` is the one worth calling out: it resolved correctly before the nesting and would have answered `unknown command "get"` after it.

## 3 withdrawn names

These three refuse, because there is no command to alias them to. Two are endpoints that are no longer ingested; the third is a generated resource `pro.go` removes outright in favour of a hand-written command.

**They exit 1 (`general`), not 2.** A retired name that resolves is a naming mistake, and exit 2 is right for one. These are not a corrected command line away from working, and two of the three are a capability that is gone.

```
$ jamf-cli pro servers
message: `pro servers` no longer exists: `/settings/issueTomcatSslCertificate` was an
         unversioned legacy endpoint with no replacement in the versioned API

$ jamf-cli pro remote-administration-configurations
message: `pro remote-administration-configurations` no longer exists: the bare
         `/preview/remote-administration-configurations` collection is no longer ingested;
         the family under it ships as `pro team-viewer-remote-administration`

$ jamf-cli pro redeploy-jamf-management-frameworks
message: `pro redeploy-jamf-management-frameworks` no longer exists: the redeploy action
         moved to `pro computer-inventory redeploy-framework` (aliased `comp`), which
         targets by serial, name or group
```

Two of the three name somewhere to go. `pro servers` does not, because nothing replaced it.

`pro redeploy-jamf-management-frameworks` is the odd one: the endpoint is fine and the capability is not gone. The generated command took an `<id>`; the hand-written replacement targets by `--serial`, `--name` or `--group` and confirms, and `pro.go` removes the generated resource rather than shipping both. So it refuses here for the mechanical reason — nothing left to alias to — rather than because a request was withdrawn.

`--help` on any of the three prints `Removed — …` and the reason, at exit 0, so they are discoverable without running them.

## 48 invocations an alias cannot cover

An alias maps one resource name to one replacement. Where a resource **split**, or where an operation's name is derived from a path segment that now sits under a different resource, the alias resolves the resource and the subcommand then does not exist — so cobra's `unknown command` is the answer, on the class of mistake that is hardest to self-diagnose, because the resource name is right and only the verb moved.

All 48 answer with the new invocation named instead:

```
$ jamf-cli pro policy-properties policy-properties
message: `pro policy-properties policy-properties` no longer exists: the operation moved
         when command names started coming from the spec
hint:    the endpoint is unchanged; run `jamf-cli pro policy-properties get`
```

**Exit code 2**, the same as every other command that does not exist. What is missing here is the pointer, not a classification, and a second exit code for one class only makes a wrapper script harder to write.

Both spellings reach it — the old resource name through its alias, and the new one directly. `pro schedulers triggers` and `pro scheduler triggers` both report the move and both name `pro scheduler-jobs triggers`. The endpoint is unchanged in all 48 cases.

45 of them are in the table below. The other 3 are verbs whose *meaning* moved rather than their name, in [the next section](#3-verbs-whose-meaning-moved).

**Two of the refusals name two replacements each.** Two pairs of old invocations collapse onto one name once the alias resolves, and each pair's endpoints went to different places — so naming one of the two would send half the callers somewhere wrong. The table below lists each old invocation on its own row with the replacement that serves it; the runtime refusal cannot tell which of the pair you typed, so it names both:

```
$ jamf-cli pro enrollment-settings list
warning: `enrollment-settings` is a deprecated name for `enrollment` and stops working after 2027-03-09. Use `pro enrollment`.
message: `pro enrollment list` no longer exists: the operation moved when command names
         started coming from the spec
hint:    two commands share the old name: `jamf-cli pro enrollment access-management` and
         `jamf-cli pro enrollment-access-groups list`
```

The same happens for `pro mobile-device-prestages delete-multiple` and `pro mobile-device-prestage-scopes delete-multiple`, which both resolve to `pro mobile-device-prestages delete-multiple` and went to `attachments-delete-multiple` and `scope-delete-multiple` respectively. Pick by the endpoint.

The refusals retire with the aliases on 2027-03-09.

| Was | Is now | Endpoint |
|---|---|---|
| `pro access-managements list` | `pro enrollment access-management` | `GET /v4/enrollment/access-management` |
| `pro activation-codes patch` | `pro activation-code organization-name patch` | `PATCH /v1/activation-code/organization-name` |
| `pro api-roles-privileges api-role-privileges` | `pro api-role-privileges list` | `GET /v1/api-role-privileges` |
| `pro app-requests create` | `pro app-request-form-input-fields create` | `POST /v1/app-request/form-input-fields` |
| `pro app-requests delete` | `pro app-request-form-input-fields delete` | `DELETE /v1/app-request/form-input-fields/{id}` |
| `pro app-requests list` | `pro app-request-form-input-fields list` | `GET /v1/app-request/form-input-fields` |
| `pro app-requests settings` | `pro app-request get` | `GET /v1/app-request/settings` |
| `pro app-requests update-settings` | `pro app-request update` | `PUT /v1/app-request/settings` |
| `pro cloud-distribution-points cloud-distribution-point` | `pro cloud-distribution-point list` | `GET /v1/cloud-distribution-point` |
| `pro computer-inventory-collection-settings create` | `pro computer-inventory-collection-settings-custom-path create` | `POST /v2/computer-inventory-collection-settings/custom-path` |
| `pro computer-inventory-collection-settings delete` | `pro computer-inventory-collection-settings-custom-path delete` | `DELETE /v2/computer-inventory-collection-settings/custom-path/{id}` |
| `pro csas delete` | `pro csa token delete` | `DELETE /v1/csa/token` |
| `pro enrollment-languages filtered-language-codes` | `pro enrollment filtered-language-codes` | `GET /v3/enrollment/filtered-language-codes` |
| `pro enrollment-languages language-codes` | `pro enrollment language-codes` | `GET /v3/enrollment/language-codes` |
| `pro enrollment-settings create` | `pro enrollment-access-groups create` | `POST /v3/enrollment/access-groups` |
| `pro enrollment-settings delete` | `pro enrollment-access-groups delete` | `DELETE /v3/enrollment/access-groups/{id}` |
| `pro enrollment-settings enrollment` | `pro enrollment get` | `GET /v4/enrollment` |
| `pro enrollment-settings list` | `pro enrollment-access-groups list` | `GET /v3/enrollment/access-groups` |
| `pro enrollment-settings update-enrollment` | `pro enrollment update` | `PUT /v4/enrollment` |
| `pro health-checks health-check` | `pro health-check list` | `GET /v1/health-check` |
| `pro jamf-connects jamf-connect` | `pro jamf-connect list` | `GET /v1/jamf-connect` |
| `pro jamf-connects update` | `pro jamf-connect-config-profiles update` | `PUT /v1/jamf-connect/config-profiles/{id}` |
| `pro jcds delete` | `pro jamf-cloud-distribution-service-files delete` | `DELETE /v1/jcds/files/{fileName}` |
| `pro jcds files` | `pro jamf-cloud-distribution-service-files create` | `POST /v1/jcds/files` |
| `pro jcds get` | `pro jamf-cloud-distribution-service-files get` | `GET /v1/jcds/files/{fileName}` |
| `pro jcds list` | `pro jamf-cloud-distribution-service-files list` | `GET /v1/jcds/files` |
| `pro local-admin-passwords update` | `pro local-admin-password settings update` | `PUT /v2/local-admin-password/settings` |
| `pro log-flushings delete` | `pro log-flushing-task delete` | `DELETE /v1/log-flushing/task/{id}` |
| `pro log-flushings get` | `pro log-flushing-task get` | `GET /v1/log-flushing/task/{id}` |
| `pro log-flushings log-flushing` | `pro log-flushing list` | `GET /v1/log-flushing` |
| `pro log-flushings task` | `pro log-flushing-task create` | `POST /v1/log-flushing/task` |
| `pro managed-software-updates-plans abandon` | `pro managed-software-updates-plans feature-toggle abandon` | `POST /v1/managed-software-updates/plans/feature-toggle/abandon` |
| `pro managed-software-updates-plans status` | `pro managed-software-updates-plans feature-toggle status` | `GET /v1/managed-software-updates/plans/feature-toggle/status` |
| `pro managed-software-updates-plans update` | `pro managed-software-updates-plans feature-toggle update` | `PUT /v1/managed-software-updates/plans/feature-toggle` |
| `pro mdm-renewals patch` | `pro mdm-renewal-device-common-details patch` | `PATCH /v1/mdm-renewal/device-common-details` |
| `pro mobile-device-prestage-scopes delete-multiple` | `pro mobile-device-prestages scope-delete-multiple` | `POST /v2/mobile-device-prestages/{id}/scope/delete-multiple` |
| `pro mobile-device-prestages delete-multiple` | `pro mobile-device-prestages attachments-delete-multiple` | `POST /v3/mobile-device-prestages/{id}/attachments/delete-multiple` |
| `pro policy-properties policy-properties` | `pro policy-properties get` | `GET /v1/policy-properties` |
| `pro policy-properties update-policy-properties` | `pro policy-properties update` | `PUT /v1/policy-properties` |
| `pro schedulers summary` | `pro scheduler list` | `GET /v1/scheduler/summary` |
| `pro schedulers triggers` | `pro scheduler-jobs triggers` | `GET /v1/scheduler/jobs/{jobKey}/triggers` |
| `pro self-service-plus get` | `pro self-service-plus settings get` | `GET /v1/self-service-plus/settings` |
| `pro self-service-plus update` | `pro self-service-plus settings update` | `PUT /v1/self-service-plus/settings` |
| `pro sso-failovers list` | `pro sso-settings failover` | `GET /v1/sso/failover` |
| `pro sso-settings-cert cert` | `pro sso-settings cert create` | `POST /v2/sso/cert` |

## 3 verbs whose meaning moved

`enrollment-customizations` and `enrollment-customization-panels` were two resources and are one now. Both shipped a `create`, an `update` and a `delete`, and only one can keep the plain verb — it is the resource's own root, which is the customization rather than the panel.

So those three verbs under the **panels** spelling resolve to a live command that addresses a different object, and are refused rather than left to run:

```
$ jamf-cli pro enrollment-customization-panels update 1 2
warning: `enrollment-customization-panels` is a deprecated name for `enrollment-customization` and stops working after 2027-03-09. Use `pro enrollment-customization`.
message: `pro enrollment-customization-panels update` no longer names this operation:
         `enrollment-customization-panels` and `enrollment-customization` are one resource
         now, and its plain verbs are the resource's own
hint:    run `jamf-cli pro enrollment-customization ldap-update`
```

| Was | Is now | Endpoint |
|---|---|---|
| `pro enrollment-customization-panels create` | `pro enrollment-customization ldap-create` | `POST /v1/enrollment-customization/{id}/ldap` |
| `pro enrollment-customization-panels update` | `pro enrollment-customization ldap-update` | `PUT /v1/enrollment-customization/{id}/ldap/{panel-id}` |
| `pro enrollment-customization-panels delete` | `pro enrollment-customization all-delete` | `DELETE /v1/enrollment-customization/{id}/all/{panel-id}` |

The panel **reads** under that spelling (`all`, `ldap`, `sso`, `text`, `markdown`, `parse-markdown`) are unchanged.

`pro enrollment-customization create`, `update` and `delete` now address the customization: `POST /v2/enrollment-customizations`, `PUT`/`DELETE /v2/enrollment-customizations/{id}`. In v1.28.0 and earlier they addressed an LDAP panel — see [19 write operations that now ship](#19-write-operations-that-now-ship).

## 3 former leaves that are now command groups

The sharpest edge of this change, because the failure is silent in the worst way: the path still resolves, still exits **0**, and prints usage text where it used to return data. A job piping one of these into `jq` gets help.

| Was (returned data) | Is now | The data is at |
|---|---|---|
| `pro csas token` | the `pro csa token` group | `pro csa token get` |
| `pro local-admin-passwords settings` | the `pro local-admin-password settings` group | `pro local-admin-password settings get` |
| `pro managed-software-updates-plans feature-toggle` | the `… feature-toggle` group | `pro managed-software-updates-plans feature-toggle get` |

A parent that prints help at exit 0 is this CLI's convention everywhere — `pro categories` does it too — so a bare invocation still does exactly that. What changed is that these three specific paths used to be leaves.

**An invocation that asked for data is refused instead.** Where `--output`/`-o`, `--field`, `--select` or `--out-file` reaches one of the three, it exits 2 and names the leaf:

```
$ jamf-cli pro csas token -o json
warning: `csas` is a deprecated name for `csa` and stops working after 2027-03-09. Use `pro csa`.
message: `pro csa token` is a command group and returns no data; it returned data before
         the sub-resource split
hint:    run `jamf-cli pro csa token get`
```

So `pro csas token -o json | jq -r .value` fails at the CLI with the answer in it, instead of feeding `jq` a usage message. A bare `pro csa token`, and a typo beneath it, are unchanged — the guard fires on the request for data, not on the path.

The guard retires with the aliases on 2027-03-09; the groups are permanent.

## 9 endpoints are no longer ingested

The only changes on this page where a request the CLI used to send is gone rather than renamed. Each was withdrawn from the gateway's published API *and* superseded.

- **`GET`/`POST`/`PUT`/`DELETE /v1/inventory-preload{,/{id}}`** (5) — v2 moved every record operation under `records/`, so the CRUD is `pro inventory-preload-records`. Left in, the refused v1 paths held the plain `list`, `get` and `update` names while the served v2 CRUD sat under a second command.
- **`GET /preview/remote-administration-configurations`** — the bare collection stub above the team-viewer family. Dropping it leaves `/preview/remote-administration-configurations/team-viewer/…` intact, which is the surface the gateway publishes; that ships as `pro team-viewer-remote-administration`.
- **`POST /settings/issueTomcatSslCertificate`** — unversioned legacy with no replacement in the versioned API. This is the one with no successor at all.
- **`POST /v1/computer-inventory/{id}/{erase,remove-mdm-profile}`** (2) — declared `deprecated` upstream, withdrawn from the gateway, and superseded by `POST /v4/computers-inventory/{id}/…`, which spells the collection segment differently. `pro comp erase` and `pro comp remove-mdm` are the commands, and they always were: `pro.go` suppressed a generated `erase` in favour of the hand-written pair that targets by serial, name or group — but it was suppressing the *deprecated* operations, so the served v4 twins shipped beside them as `v-4-computers-inventory-erase` and `v-4-computers-inventory-remove-mdm-profile`, **without the `--confirm-destructive` gate** the hand-written pair require for a bulk destructive operation. Neither v1 operation shipped as a command in v1.28.0 either, so no capability moves.

## 3 `apply` commands are gone, and none of them worked

`apply` is synthesized from a resource's `list`, `create` and `update`. Where a resource split, those three no longer co-reside, so it is no longer generated: **`pro app-requests apply`**, **`pro enrollment-settings apply`** and **`pro managed-software-updates-plans apply`**.

The last was **destructive rather than merely absent.** `/v1/managed-software-updates/plans` publishes a collection `POST` and a `{id}` `GET` and no update at all, so the only `PUT` on the resource was the feature toggle's — and `apply` composed it. Given the name of an existing plan it resolved the name to an id and then `PUT` the plan document at `/v1/managed-software-updates/plans/feature-toggle`, replacing the tenant's managed software update feature toggle.

There is no plan update endpoint to point a working `apply` at. Use `create`.

## Independently-writable sub-paths are commands of their own

A tag can cover several path roots, and the grouping merges them into one resource. That is right for the resource's identity and wrong for its verbs: an independently-writable sub-path flattened into its parent produces a plain CRUD verb that silently belongs to the sub-path — and because a lone verb collides with nothing, no naming pass reached it.

Three of those were live in v1.28.0 and earlier:

- **`pro sso-settings delete` sent `DELETE /v2/sso/cert`.** It deleted the SSO certificate, not the SSO configuration its name names. `download` and `parse` belonged to the certificate too.
- **`pro managed-software-updates-plans update` sent `PUT /v1/managed-software-updates/plans/feature-toggle`** on a resource whose `list`, `get` and `create` are real plan CRUD — so the one verb in the set that mutated pointed at a different object entirely.
- **`pro csa delete` deleted the CSA token.**

**The rule is derived from the spec**, not from a list of exceptions. A sub-path carrying `PUT`, `PATCH` or `DELETE` on the sub-path *itself* is a separately-writable object and becomes a command of its own; a `POST`-only sub-path is an append or a command submission and stays flat. Nine sub-paths qualify, and every other one is refused by the rule — including all 18 `GET`+`POST` `/history` pairs. A sub-path holding *every* operation in its group does not split either, there being no sibling verb for the plain one to be confused with, which is why `pro app-request get` and `pro service-discovery-enrollment get` stay as they are.

| New command | Endpoint |
|---|---|
| `pro activation-code organization-name` | `/v1/activation-code/organization-name` |
| `pro app-installers global-settings` | `/v1/app-installers/global-settings` |
| `pro csa token` | `/v1/csa/token` |
| `pro enrollment adue-session-token-settings` | `/v1/adue-session-token-settings` |
| `pro local-admin-password settings` | `/v2/local-admin-password/settings` |
| `pro managed-software-updates-plans feature-toggle` | `/v1/managed-software-updates/plans/feature-toggle` |
| `pro self-service settings` | `/v1/self-service/settings` |
| `pro self-service-plus settings` | `/v1/self-service-plus/settings` |
| `pro sso-settings cert` | `/v2/sso/cert` |

Their verbs are plain again, so `pro sso-settings cert get|create|update|delete` and `pro sso-settings cert download|parse`. Every invocation the split moved is in the [48-invocation table](#48-invocations-an-alias-cannot-cover).

Two consequences for SSO in particular:

- **`pro sso-settings download` sends the SAML metadata again** — `GET /v3/sso/metadata/download`. Before this it sent the certificate, because the certificate's `download` won the name collision and the metadata download was disambiguated away. The certificate download is `pro sso-settings cert download`.
- **`pro sso-settings delete` no longer exists** rather than deleting the certificate. `pro sso-settings cert delete` does that.

## 19 write operations that now ship

A command name held by two operations used to be resolved by keeping one and **discarding the other**, with a warning on stderr and exit 0. That is the wrong resolution whichever operation loses, and the loser was twice the resource's own root.

A resource's plain verbs are its root's now, and a sub-path's write is qualified by the segment that owns it. Where two methods share one path, the method separates them. Nothing is dropped in either case.

**Three were the `enrollment-customization` CRUD, and they addressed an LDAP panel.** The tag covers a singular root carrying four panel families under `{id}` — ldap, sso, text and all — and the plural `/v2/enrollment-customizations` carrying the customization's own CRUD. Nine operations wanted three names, the panels' won, and the customization's `POST`, `PUT` and `DELETE` stopped existing. `apply` was built on top of that: it resolved a **customization** name to a customization id, substituted it into `{panel-id}` and `PUT` the document at an LDAP panel path, with `{id}` never substituted — the same shape as the `managed-software-updates-plans apply` defect above, on a different resource.

**Four were the prestage scope pairs.** `GET`, `POST` and `PUT` all sit on `/v2/computer-prestages/{id}/scope`, so once the collection-level `GET .../scope` took the name `scope`, the disambiguation had nothing left to separate the other two with and gave all three the same name. `pro computer-prestages create-scope` and `update-scope`, and the same two on `pro mobile-device-prestages`, were gone.

**The remaining twelve** were each the loser of a collision between two sub-paths, and v1.28.0 shipped none of them:

| Command | Endpoint |
|---|---|
| `pro enrollment-customization sso-create` / `sso-update` / `sso-delete` | `POST …/{id}/sso`, `PUT`/`DELETE …/{id}/sso/{panel-id}` |
| `pro enrollment-customization text-create` / `text-update` / `text-delete` | the same three on `…/{id}/text` |
| `pro enrollment-customization ldap-delete` | `DELETE /v1/enrollment-customization/{id}/ldap/{panel-id}` |
| `pro packages manifest-delete` | `DELETE /v1/packages/{id}/manifest` |
| `pro venafi proxy-trust-store-create` / `proxy-trust-store-delete` | `POST`/`DELETE /v1/pki/venafi/{id}/proxy-trust-store` |
| `pro patch-software-title-configurations dashboard-delete` | `DELETE /v3/patch-software-title-configurations/{id}/dashboard` |
| `pro computer-inventory attachments-delete` | `DELETE /v4/computers-inventory/{id}/attachments/{attachmentId}` |

The panel writes that *did* hold the plain verbs are renamed rather than restored: `pro enrollment-customization ldap-create`, `ldap-update` and `all-delete` are what `create`, `update` and `delete` used to send.

## No command name carries an API version

Three did. Two operations whose derived names collide are separated by the parts of their paths that differ, and that included the version segment — so `POST /v2/mobile-device-prestages/{id}/scope/delete-multiple` came out as `pro mobile-device-prestages v-2-scope-delete-multiple`.

A version in a command name is the thing this change exists to remove: it is how the CLI came to send `/v3` while `/v4` was the served version. A version segment names no resource and no longer enters a name.

Where a collision is between two sub-paths and **neither** addresses the resource's own root, no operation has a claim on the plain verb and each is qualified by the thing it acts on:

| Was | Is now | Endpoint |
|---|---|---|
| `pro mobile-device-prestages delete-multiple` | `pro mobile-device-prestages attachments-delete-multiple` | `POST /v3/mobile-device-prestages/{id}/attachments/delete-multiple` |
| `pro mobile-device-prestage-scopes delete-multiple` | `pro mobile-device-prestages scope-delete-multiple` | `POST /v2/mobile-device-prestages/{id}/scope/delete-multiple` |

The bare `delete-multiple` deleted attachments on one prestage resource while its computer-prestage sibling's removed scope, so both old invocations refuse and name both replacements.

## Migrating a script tree

Three checks, in the order that finds the most for the least effort.

### 1. Ask the binary what it ships, and diff your scripts against it

The catalog is authoritative for the binary you have; this page is a snapshot of v1.29.0.

```bash
# Every pro resource name this binary ships, one per line.
jamf-cli commands -o json --no-hints \
  | jq -r '.[].command' \
  | grep -E '^pro [a-z0-9-]+$' | cut -d' ' -f2 | sort -u > /tmp/jamf-current.txt

# Every pro resource token your scripts name.
grep -rhoE '\bpro[^A-Za-z0-9-]+[a-z0-9-]{3,}' ./scripts \
  | grep -oE '[a-z0-9-]{3,}$' | sort -u > /tmp/jamf-used.txt

# What you use that is not a shipped resource name.
comm -23 /tmp/jamf-used.txt /tmp/jamf-current.txt
```

The `jq` pipe reads **command names only**, deliberately — the `aliases` field mixes the 100 expiring names in with the curated short ones, so including it would hide exactly what you are looking for. The cost is that curated short aliases (`comp`, `computers`, `cat`, `dept`, `scr`, `bld`, `dev`, `pdev`, `pdg`, `ddm`, `jcds`, `jcds-files`, `smart-computer-groups`) come back as false positives. They are permanent; ignore them and look up the rest in [the renamed-resources table](#the-renamed-resources).

The grep is deliberately loose about what separates `pro` from the resource token, so it catches a quoted `argv` list (`["jamf-cli", "pro", "vpp-locations", "list"]`) as well as a shell line. It will not catch a resource name held in a variable.

### 2. Run each invocation and fail on the warning

The warning on stderr is the authoritative per-invocation signal, and the only one that separates an expiring alias from a permanent one. Neither `--quiet` nor `--no-hints` suppresses it, so this holds however the job is invoked.

Wrap the call so the warning fails the job and the command's own exit code still reaches the caller:

```bash
run_checked() {
  err=$(mktemp)
  "$@" 2>"$err"; rc=$?
  cat "$err" >&2
  if grep -q 'deprecated name' "$err"; then
    echo "retired jamf-cli name in: $*" >&2
    rm -f "$err"; return 1
  fi
  rm -f "$err"; return $rc
}

run_checked jamf-cli pro dashboards list   # returns 1, prints the warning
run_checked jamf-cli pro dashboard list    # returns whatever the command returned
```

`out=$(jamf-cli … 2>&1 >/dev/null)` and a `case` on the string is the one-liner, and it discards the exit code, which matters if you are also checking for failures.

For a read-only sweep, append `--help` instead of running the command: it reaches the alias without authenticating or sending a request. The [four nested aliases](#four-that-redirect-two-tokens-deep) and the [three withdrawn names](#3-withdrawn-names) print their notice under `--help`. The 96 plain aliases do **not** — cobra resolves an alias silently for help — so `--help` is not a substitute for check 1.

### 3. Check the three silent ones by hand

```bash
grep -rn 'csas token\|local-admin-passwords settings\|managed-software-updates-plans feature-toggle' ./scripts
```

These are the ones that keep exiting 0. Any hit that also passes `-o`, `--output`, `--field`, `--select` or `--out-file` now exits 2 with the leaf named; any hit that does not will print help where it used to print data. See [3 former leaves that are now command groups](#3-former-leaves-that-are-now-command-groups).

### What a renamed invocation costs you if you do nothing

Until 2027-03-09: one line on stderr. After it: `unknown command`, exit 2, on every one of the 100 names.

## Related

- [[Jamf Pro Commands]] — the current command surface
- [[Error Handling & Exit Codes]] — what 1, 2 and 8 mean
- [[CI/CD & Scripting]] — `JAMF_CLI_ARGS`, exit-code handling, machine-readable output
- [[Platform API GA Migration]] — the unrelated gateway-profile migration, if you also run `auth-method: platform`
