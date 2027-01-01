# Junction Linked List (JLI)

An externally indexed sorted linked list, also called the **AMJ List** (Anna Mani Junction List) in tribute to the Indian physicist Anna Mani.

## Why

A linked list inserts and deletes cheaply once the position is known, but finding the position takes a linear scan. JLI asks whether search can be improved while keeping that local update, using a memory-light index held outside the nodes.

## How it works

| Layer | Role |
|---|---|
| Block skip list | Routes a key to a block |
| Blocks | Group consecutive junctions |
| Junctions | Hold shortcut pointers into one segment of the list |
| Base list | A sorted singly linked list with no index data in its nodes |

A mutation may leave the index slightly stale. Three maintenance tiers (local repair, region rebuild, global rebuild) limit how stale it becomes. The top layer could in principle be replaced, for example by a B-tree; this has not been tested.

## Results

Compared with a textbook skip list (p = 0.5), 32-bit integer keys, single-threaded:

- **Memory:** 75–80 % of the skip list's analytical, payload-free memory in all 87 configurations.
- **Build:** bulk construction was 2.1–2.2× faster than building the skip list by repeated insertion.
- **Static search:** faster in 25 of 30 configurations on the main machine (latency ratios 0.81–1.23).
- **Insertion and deletion:** usually slower (17 of 25 and 19 of 25 configurations). Tail deletion is the weakest case, up to 2.05×.

Parameters were tuned per workload, so these are best-case figures for JLI. They do not establish general superiority.

**Compiler sensitivity:** a note in `8.c` records that GCC 13 at `-O2` made JLI about 40–50 % slower on predictable query patterns. Check this on your own compiler.

## Quick start

Requires GCC. Python 3 is needed for the scripts, and SciPy is recommended.

```bash
git clone https://github.com/mehal17chaudhary-sudo/Junction-Linked-List_V2.git
cd Junction-Linked-List_V2/JLI_V3
gcc -O2 -o bench 8.c -lm
./bench --section STATIC --pattern random --n 50000 --runs 3 --nops 5000 --seed 42
```

This short run checks the setup with default parameters. It does not reproduce the paper's figures. See [REPO_STRUCTURE.md](REPO_STRUCTURE.md) for the full procedure.

## Documentation

- [JLI_paper.pdf](JLI_paper.pdf): design, method, results and limitations
- [JLI_explained.md](JLI_explained.md): conceptual overview
- [REPO_STRUCTURE.md](REPO_STRUCTURE.md): files, data and reproduction steps
- [CHANGES.md](CHANGES.md): changes from earlier versions

## Status

JLI is an early-stage research project. We believe it has potential on some workloads, particularly memory-constrained and read-heavy ones, and this remains to be tested further. Feedback is welcome.

## Author

Mehal Chaudhary (mehal17chaudhary@gmail.com)

## License

GNU General Public License v3.0. See [LICENSE](LICENSE).
