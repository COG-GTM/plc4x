# Review Guidelines

- Change the version property in the root pom.xml. For a transitive artifact, add or change an entry in its 'Transitive dependencies' block, with a 'Pulled in by ...' comment. Never put a version in a module pom, and never add the artifact as a direct module dependency just to override it.
- Read the comment above the property and update every linked property to a combination the publisher really released. Correct the comment if the bump makes it untrue.
- Find all modules that declare the artifact, not only the one in the finding, and run `./mvnw -B -P with-java,skip-prerequisite-check,enable-all-checks -pl <all of them> -am verify`. Do not stop at `validate` or `test`.
- Check and fix the module in plc4go/go.mod, plc4go/tools.mod and code-generation/language/go/src/test/resources/plc4go/go.mod, each with its .sum file. Use `-modfile=tools.mod` for the tools file.
- Update go.version in plc4go/pom.xml, the toolchain line in all three Go module files, go.version in the code-generation fixture pom, and the golang image used by the BACnet integration test.
- Commit package.json and package-lock.json together, check the new packages support the Node version in website/pom.xml, and run `./mvnw -B -P skip-prerequisite-check -pl website pre-site`. For a transitive npm package, use `overrides`.
- Name the job that built the affected module. If none did, run that language's build locally and say so. For a red job, name the failing test and link a develop run with the same failure, or rerun it.
- Show the advisory result for the old and the new version, and confirm the new version adds no other advisory.
- Look for the same fix in apache/plc4x develop and in this repo's open PRs. Use upstream's approach and version unless there is a stated reason not to, and link any overlapping PR.
- Check plc4x-extras for the same artifact and state the result. Its servers, Kafka, NiFi and Calcite modules use released PLC4X versions and pin some libraries themselves, so a fix here does not reach them. Name the follow-up; do not edit that repo in the same task.
- Fix it in apache/plc4x-build-tools and then raise plc4x-code-generation.version to a released version. Do not copy or patch the plugin here. The generators and templates in code-generation/ do belong to this repo.
- Change the .mspec file or the code-generation template, regenerate with the update-generated-code profile, and commit the output. Fix hand-written StaticHelper files by hand. Check each language that implements the protocol.
- State the THREAT-MODEL.md section 13 disposition and whether the affected component ships. If the flaw is in PLC4X's own code, stop before publishing exploit details and ask the owner about private reporting.
