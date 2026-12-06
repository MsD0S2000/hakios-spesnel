#!/bin/bash
# One-line patch for tools/apfs/mkapfs.py: worker count from MKAPFS_WORKERS.
# The stock script uses ProcessPoolExecutor() (one worker per CPU); on a machine
# whose WSL2 memory is capped this OOM-kills workers (BrokenProcessPool).
#   sed -i "s/pool = concurrent.futures.ProcessPoolExecutor()/pool = concurrent.futures.ProcessPoolExecutor(max_workers=int(os.environ.get('MKAPFS_WORKERS', '0')) or None)/" tools/apfs/mkapfs.py
# Then: MKAPFS_WORKERS=3 python3 tools/apfs/mkapfs.py -z -o OUT.apfs System=TREE
#
# Measured 2026-12-06 (spesn, image-tree-prune 10,055 MB):
#   6 workers, WSL2 4 GB  -> BrokenProcessPool (OOM) after ~2.4 GB of spool
#   3 workers, WSL2 4 GB  -> steady, ~950 MB RSS total headroom left