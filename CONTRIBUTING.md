# Contributing

Conventions for writing skill text are in [`.claude/CLAUDE.md`](.claude/CLAUDE.md).

## The Register

The **Register** -- how text going into the record should read -- is authored once, in a fenced
section of [`ietf-contributing/SKILL.md`](ietf-contributing/SKILL.md), and copied from there into
every skill that depends on it: `make register` regenerates the copies, and `make check` fails when
one is stale. `ietf-reviewing/register.md` is such a copy, so each skill stays self-contained and
none has to reach across an install boundary to find it. Edit the source section, never a copy.

## Bundled RFCs

`ietf-http` and `ietf-reviewing` carry RFC texts under `reference/`. Add one as the RFC Editor's
published `.txt` rendering, stripping only a byte-order mark, leading blank lines and trailing
whitespace; the `NOTICE` in that directory covers it.

`ietf-reviewing`'s lenses for BCP 190 / RFC 8820 and BCP 56 / RFC 9205 have a rubric but no bundled
text, since `ietf-http` already carries both.
