# MarvinOS Astronomy

MarvinOS Astronomy searches radio telescope recordings for narrow signals that drift in frequency, the kind a distant transmitter would produce. The search runs on the local GPU.

Status: planning and early development. This is not a released part of MarvinOS.

## What it should do

- **Open observations.** Read the filterbank and HDF5 formats used for radio technosignature searches, and show metadata such as target, frequency range, and duration.
- **Find sample data.** Point to a few small public observations and download them on request.
- **Search.** Run a de-Doppler search over a chosen drift range and signal threshold.
- **Filter interference.** When an observation alternates between on-target and off-target scans, keep signals that appear only on target.
- **Inspect hits.** List hits in a sortable table and draw a waterfall plot around each one.
- **Export.** Save hits as CSV and plots as PNG, with the search settings.
- **Handle large files.** Observations can be many gigabytes, so process in chunks and check disk space first.

Describe results as candidate signals. Nearly all hits are human interference.

## Software

- [BLISS](https://github.com/UCBerkeleySETI/bliss) (BSD-3) from Breakthrough Listen. It is written in C++ and CUDA and currently has to be built from source. Pin a commit and provide a repeatable build script.
- Public observations from the Breakthrough Listen open data archive. Check the terms of any data before bundling it.

If BLISS cannot be built or maintained reasonably, evaluate alternatives with compatible licenses and report the choice.

## First milestone

A repeatable build of the search code and a command-line tool that finds a known injected signal in a small synthetic file.

## Later

- A GNOME window for browsing observations and inspecting hits.

## Expected needs from other repositories

- MarvinOS-AIFS: a low-priority GPU lease for long searches.

## Working boundaries

- Work only on files inside this repository, `MarvinOS-Astronomy`, and only on its `future` branch.
- Do not create, switch to, merge into, or push to any other branch.
- You may read other MarvinOS repositories to learn their interfaces. Do not edit, build, test, or commit in them. This includes their `AGENTS.md` files, so the note-passing habit used by older MarvinOS repositories does not apply here.
- If you need a change in another repository or another branch, tell the project owner. Say which repository, what change is needed, and why. Do not make the change yourself.

See [AGENTS.md](AGENTS.md) for the full development rules.

## License

MarvinOS-authored code is licensed under AGPLv3. See [LICENSE](LICENSE) and [AS-IS.txt](AS-IS.txt). Third-party software, models, and data keep their own licenses.
