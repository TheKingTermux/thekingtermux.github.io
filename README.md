

## Universal artifact metadata

This repository uses `org.thekingtermux.artifact-metadata` schema v1. The canonical fields are
Author, Owner, Title, Subject, Created, Modified, Keywords, Copyright, Archive ID,
Signature Status, and Trust Status.

Generate adjacent source-file sidecars and the package-level manifest with:

```bash
python scripts/generate_source_metadata.py --root .
python scripts/generate_artifact_metadata.py --file README.md --title "thekingtermux.github.io" --subject "First-party source repository metadata" --signature-status unsigned --trust-status not_applicable --output artifact-metadata.json
```

Unsigned source is explicitly marked `unsigned` / `not_applicable`; metadata does not claim
that an artifact has a valid signature or trusted publisher. The GitHub Actions workflow
generates and validates the metadata bundle on pushes and pull requests.
