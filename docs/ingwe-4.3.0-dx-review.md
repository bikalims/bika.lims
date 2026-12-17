# Ingwe 4.3.0 DX review

These checks used SENAITE Core `ad7f240ea`.

## bika.ui 1.0.3

Keep `20093f0`. The review found no required Dexterity changes.
CRMS still provides the AlertDate field on Archetypes Reference Samples.

The package had no bundled tests. Two temporary Plone integration tests passed.

- A fresh install set the Bika LIMS title, toolbar logo path and logo styles.
- The upgrade from profile 1.0.2 reached 1.0.3 with both Dispatch and Dispose
  available in the sample workflow.

## senaite.storage 2.7.0

Keep upstream `a5838e4`. The original suite passed 15 of 16 tests.
In `StorageMigration.rst`, migrated boxes retained their UIDs, but the
layout could not resolve those UIDs. The cause remains open.

Before upgrading a legacy storage site, run the migration on a copy and
compare box positions and UID lookups with the original. Track the failure
with upstream SENAITE.
