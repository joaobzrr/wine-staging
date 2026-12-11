# Downstream Wine-Staging maintenance

This fork tracks [wine-staging/wine-staging](https://github.com/wine-staging/wine-staging)
and carries owner-specific downstream patches in `downstream/`.

| Branch | Purpose |
|---|---|
| `downstream/11.23-pigments` | Wine-Staging `v11.23` plus the Pigments transparent-initial-surface fix |

Each downstream fix lives in its own directory with a patch, a README and the
exact upstream Wine/Staging revisions. Downstream patches are applied after the
staging patchset.

Upstream history and attribution are preserved. Do not rewrite published
branches.

The external `giang17/wine` D2D/DComp fork is a separate dependency and is not
part of this repository.
