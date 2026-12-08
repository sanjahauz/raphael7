# Raphael7

*Raphael7* (as in HL7): heals messy real-world HL7 v2 feeds into clean FHIR.

A Python command-line tool that scans a real HL7 v2 message feed, finds the variations and outliers, turns chosen messages into regression tests, and checks the HL7 v2 → FHIR R4 (IL Core) output. It runs locally, so patient data never leaves the customer's network.

**Status:** in development, month 1 (Nov 23 – Dec 31, 2026).

## Quick start

You need [uv](https://docs.astral.sh/uv/). Nothing to install besides that:

```sh
uvx --from git+https://github.com/sanjahauz/raphael7@v0.1.1 raphael7 scan <folder>
```

`<folder>` is a folder of HL7 v2 messages: one message per file, batch files (FHS/BHS) or MLLP-framed files, read recursively. Add `--json` for a machine-readable report. The command exits with 1 when there are odd ones out, so a CI job fails on a new one.

To try it on the synthetic sample corpus, clone the repo and run `uvx --from . raphael7 scan samples/`.

## Reading the report

The report has five parts:

1. **Summary:** files read, messages found, senders, feeds, shapes, and odd ones out by reason.
2. **Senders.** A sender is MSH-3 + MSH-4 (one application at one facility), and a feed is one sender's message type (MSH-9). Under each feed:
   - one line per **shape** (version + segment order), with its message count and an example message (`file#n`, the n-th message in the file);
   - `sometimes filled`: fields that only some messages in the shape fill (e.g. `OBX-8 14/23`, the abnormal flag);
   - `closest`: the most similar feed of the same type from another sender, and which fields only one of them fills.
3. **Odd ones out:** one row per message or file, with a reason:

   | Reason | Means |
   | --- | --- |
   | `rare-segments` | segment order used by 20% or less of the feed |
   | `other-version` | MSH-12 differs from most of the feed |
   | `missing-fields` | 2 or more fields empty that all other messages of the feed fill |
   | `parse-issue` | the parser recorded an issue (code in Details) |
   | `file-issue` | a problem with the file itself (encoding, MLLP framing, batch counts) |
   | `no-message` | a file with no HL7 message in it |

4. **Habits:** parse issues found in at least half of a feed, reported once instead of as odd ones out.
5. **Z-segments:** local segments, per sender.

Fields are named by position (`PID-5`), not by name.

## Privacy

- Raphael7 makes no network calls. Your messages stay on your machine.
- The report holds positions, sender names (MSH-3/MSH-4), message types, versions, segment IDs and file names. It never holds other field values. A broken line that would show up as a long segment ID (e.g. text split by a raw newline) is shown as `???`.
- **File names can hold patient data.** If yours contain MRNs or names, rename the files or remove them from the report before you share it.

## Feedback

Open an [issue](https://github.com/sanjahauz/raphael7/issues/new/choose) with the report summary and, if you can, the `--json` output. **Never attach the messages themselves**, not even de-identified ones.

## Docs

- [Roadmap](docs/ROADMAP.md): week-by-week plan, status and exit criteria
- [Project plan](docs/PROJECT_PLAN.md): problem, audience, v1 scope, technical design, business model, risks

## License

[Apache-2.0](LICENSE)
