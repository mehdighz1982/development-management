# Local recovery archive

This directory preserves small local repositories that were missing from GitHub at the audit. It is an archive, not a choice to merge their products.

- JobCompass/history.bundle: all local committed refs/history; original HEAD 3ebb65c8d6954658c2af073475af48d86e7b50a3.
- JobCompass/working-tree/: exact tracked starter files. The source local checkout has no remote.
- vulntest/history.bundle: original local commit 50a37e2493b3104caa9de415d9aad6476745d04e.
- vulntest/working-tree/ioc_list.db: exact current modified JSON database; .DS_Store excluded. The canonical GitHub vulntest repository was empty at the audit.
- manifest.json: SHA-256 and byte counts for archive verification.

Bundles were verified with Git before publication. Restore into a new directory using git clone <history.bundle> <destination>, then overlay the saved working-tree files. For vulntest the overlay preserves an uncommitted modification. Review before pushing to its active repository. The archive contains no local credential stores or tool checkpoints.

OneDrive course/rpi-clone/tutorial checkouts remain incomplete because filesystem reads timed out. Their files/history are not backed up here; hydrate them and complete verification before removing any local copy.
