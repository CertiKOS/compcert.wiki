Draft message for
[a pull request like this](https://github.com/AbsInt/CompCert/compare/master...CertiKOS:globmem)

# RFC: stable memory block names for globals

This switches to a more structured namespace for memory block identifiers:
a block id can either be a global `ident` (new), or a dynamically
allocated `positive` (as before).
Using this approach, we can ensure that global environments always assign
the same block identifier to a given global identifier, so that for all
`ge1`, `ge2`, we have:

    Genv.find_symbol ge1 id = Some b1 ->
    Genv.find_symbol ge2 id = Some b2 ->
    b1 = b2,

## Rationale

In all work around compositional semantics, we need to ensure that the blocks
for globals are named in a consistent manner across modules. For instance,

  * In CompCertX, we force programs to follow a predetermined structure so that
    the same identifiers will always be mapped to the same block ids.
  * Compositional Compcert assumes that the global environments of linked
    modules are consistent, arguing that they can always be made so by adding
    the necessary declarations of external functions and variables.

These hacks/assumptions can be eliminated using our changes.

## Status

We have updated all of CompCert v3.2 to use this new naming scheme.

We plan to use these changes in our own ongoing work
on compositional compilation,
and may tweak them further over the coming weeks.
However, since these changes have a broader potential applicability
and we're hoping for them to be merged in Compcert at some point,
we wanted to collect some feedback as we go forward with that plan.

Notes:
  * In Initializers.v, it is no longer necessary for constval/transl_init to
    abuse Vptr to store the global identifier of referenced variables, since
    it is now possible to use a pointer value that makes sense.
  * Since global pointers are now preserved by compilation,
    it is now possible to use `val` directly in events,
    as demonstrated by our `globmem-eventval`
    [branch](https://github.com/CertiKOS/compcert/compare/globmem...globmem-eventval),
    which defines `eventval := val`.
  * With the uniform block naming convention,
    it should be easier to define a linker for global environments
    corresponding to the existing linker for programs,
    and relating semantic and syntactic composition
    (a missing piece in Compositional CompCert).

Known remaining issues:
  * Our implementation of BMap using EMap may be problematic for the
    interpreter performance. This be can be easily fixed with some more work.
