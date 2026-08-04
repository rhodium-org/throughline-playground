# throughline playground

A repository to experiment with in [editor.iddn.uk](https://editor.iddn.uk).
It is public, so it clones without a token.

It holds **two** throughline projects, so the editor offers a choice between
them rather than opening one and hiding the other:

| Graph | State | What it is for |
| --- | --- | --- |
| `library/` | **sound** | A small, complete graph — what a pass looks like. |
| `website/` | **has findings** | Left deliberately incomplete, so the findings and the item badges have something to show. |

Break either of them freely. Nothing here is depended on by anything, and it can
be reset by deleting the fork or re-cloning.

## Things worth trying

- Open `library/`, then switch to `website/` — the verdict names the graph, and
  the second one has findings attached to specific items.
- Add an item to a register. The type list leads with what the register already
  holds, and grounding is required before it can be created.
- Delete an item and read what it says before you confirm — `tl delete`
  tombstones, it does not remove, and the UID is never reused.
- Clone this repo at a tag rather than a branch, from the chooser.
