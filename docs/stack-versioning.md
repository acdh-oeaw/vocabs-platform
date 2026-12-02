# Stack versioning

`compatibility.yaml` is the registry. The chart reads it with `.Files.Get` and
`fromYaml`, rejecting unknown profiles. Skosmos and Jena image tags combine the
resolved component version with a shared ACDH image revision. Runtime and tools
use the same Jena version; the build script supplies it and verified SHA512
archive hashes from the registry. Import pods also verify the image's embedded
JENA_VERSION against the selected profile. Independent Jena version values are
not supported.

`2026.09.0-dev` pairs Skosmos 3.6 with Jena 6.3.0, TDB1 and JenaText for
development. Skosmos 3.6's Docker Compose uses Jena 6.2.0 and TDB2.
The development environment mounts the separately imported TDB1 database through
`fuseki.persistence.subPath`. When activating a new claim whose data lives at
its root, set `subPath` to `""`. The previous Helm release can restore the old
image and root mount together.

New Skosmos/Jena release → candidate profile → build candidate images → integration
tests → representative import → JenaText/search tests → staging → record ACDH
acceptance evidence → mark ACDH-tested → publish a new stack/chart version.
Maintain old profiles and image artifacts for supported rollbacks. Do not adopt
a new Jena simply because it exists. Record RDF fixture checksums, graph counts,
search results, image digests, cluster/storage test conditions and approvers.

For testing only:

```yaml
compatibility:
  allowUnsupported: true
  overrides:
    jenaVersion: "5.5.0"
    storageEngine: TDB2
```

This resolves BOTH Jena tags to the overridden version. Build matching test
images separately with verified checksums; this example does not claim those
images exist or that this combination works. A manual runtime image tag must
match the importer tag. This escape hatch never disables PVC safety, retention,
internal services or the single-replica rule. Changing engine or Jena requires a
fresh RDF import, never in-place format conversion. Custom assemblers and image
contents remain operator responsibilities; Helm cannot inspect their semantics.

Vinyl Cache/Swagger values are verified against the selected profile. New supported
profiles must update these image defaults in the same chart release.
Production promotion additionally requires immutable registry tags or digests,
image scanning, SBOM/provenance publication and a tested disaster-recovery plan.
