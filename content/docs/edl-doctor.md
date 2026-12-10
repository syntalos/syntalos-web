---
title: EDL Doctor
weight: 22
---
<img class="align-right" src="/images/syntalos-edldoctor.svg" width="96px" />

Syntalos comes with **EDL Doctor**, a small tool that repairs broken recordings in the
[EDL directory layout]({{< ref "reading-data" >}}), and merges data from external sources into an existing EDL layout.
That way, all data of an experiment ends up in one unified EDL structure.
You can start it from the Syntalos main window via *Help → Repair & Merge Recordings*, as *Syntalos EDL Doctor*
from your desktop's application menu, or by running `syntalos-edldoctor` directly.

It does two things:

* **Repairing broken recordings.** If Syntalos stops unexpectedly during a run (it crashed, or the computer
  lost power, or the disk ran full), the recording never gets its final metadata, and some data files are left
  unfinished. The same can happen to the data of a single module that runs in its own process, if that process
  stops unexpectedly. EDL Doctor completes such recordings, so they can be read again.
* **Merging external data.** Some data is recorded by other software, possibly on another computer, while Syntalos
  controls the recording. Once you have copied it over, EDL Doctor moves it into the recording it belongs to.
  Currently, this works for data recorded by SpikeGLX under the control of the
  [SpikeGLX Remote]({{< ref "modules/spikeglx" >}}) module, but more kinds of external data may be supported
  in future.

## Using EDL Doctor

Choose a folder, and EDL Doctor checks all recordings and all external data below it. It then shows what it found,
and what it proposes to do. Select a recording to see the details: Which files need to be repaired, which problems
can not be solved automatically, and which external data belongs to it.
Nothing is changed until you have reviewed the changes and confirmed them.

![The EDL Doctor task selection page](/images/edldoctor-page-taskselect.jxl)

EDL Doctor can also be used in other programs from the command-line without a GUI. To check what it would
do to a recording (without changing anything) run:

```bash
syntalos-edldoctor --scan /path/to/recordings
```

Add `--json` to get the result in machine-readable form.

## Repairing broken recordings

Syntalos writes a first, provisional version of the metadata of a recording about ten seconds into a run. It holds
everything that was known at that point: the subject, the experimenter, the modules that were used, and a
description of every dataset. When the run ends, it is replaced by the final metadata.

Readers like `edlio` refuse to load a non-finalized EDL layout, as some of its data may be incomplete.
EDL Doctor tries its best to complete it:

* Timestamp (*tsync*) files that were never closed are completed, keeping all timestamps that made it to disk.
  Files without any timestamps are no longer listed as data.
* Intan data that ends with an incomplete data block, and tables that end with an incomplete line, are cut back to
  their last complete block or line.
* Zarr arrays are made to describe exactly the data that is on disk.
* Data files that are empty are no longer listed as data.
* The recording is marked with `state = 'recovered'`, `success = false`, and a note in its comment. The time the
  recording lasted is estimated from its data.

Before you complete an interrupted recording, you can also correct its subject ID and comment, in case they were
missing or wrong when the run started. If no experimenter was recorded, you can add one as well.
EDL Doctor stores this information with the recording.

Every file that is changed is backed up first, and data that is cut off is kept, so nothing is lost. You can find
the backups and a report of all changes in the folder `edl-doctor` inside the recording.

{{< callout type="warning" >}}
Be aware that in a power-loss or crash scenario, you will have lost data, and while EDL Doctor tries its best to
recover lost data, and Syntalos ensures that data has checkpoints so recovery is possible, you will likely end up
with an incomplete recording either way. The resulting EDL layout can be read with `edlio` as usual.
As some timestamps may not have been written to disk before the run was interrupted, a video can be a little
longer than its timestamps. `edlio` stops at the last frame that has a timestamp in that case, and warns you about it.
{{< /callout >}}

Problems EDL Doctor can not solve on its own, like an Intan file with an unreadable header, are listed for the
recording and left as they are.
Recordings made with Syntalos versions that did not write provisional metadata yet, or that come from a severely
damaged disk, can not be completed by EDL Doctor.

{{< callout type="error" >}}
Do not repair a recording that Syntalos is still writing to! EDL Doctor warns you if data was written to a recording
less than a minute ago.
{{< /callout >}}

## Merging SpikeGLX data

SpikeGLX stores the ID of the Syntalos recording, and the name of the [SpikeGLX Remote]({{< ref "modules/spikeglx" >}}) dataset,
in the metadata of every file it records while it is controlled by the SpikeGLX Remote module.
EDL Doctor uses them to find out which recording and dataset the data belongs to, so you only need to copy the
SpikeGLX run folders somewhere below the folder you check, e.g. right next to your recordings.
If the data of a recording can not be found, or some of its files are missing or smaller than SpikeGLX
recorded, EDL Doctor tells you, as the copy may not have finished yet.

The data is placed in a new group of the recording, together with the dataset the module wrote:

```
TestRun-1/
  spikeglx/
    sglx-remote/          the dataset of the SpikeGLX Remote module
    sglx-data/            the SpikeGLX data
      20261206_MTX-12_TestRun-1_4f3a70d7_g0/
        20261206_MTX-12_TestRun-1_4f3a70d7_g0_imec0/
          20261206_MTX-12_TestRun-1_4f3a70d7_g0_t0.imec0.ap.bin
          ...
```

The SpikeGLX files keep their names and folder structure, so tools like CatGT and Kilosort work on them as before.
This layout is used if the dataset of the module has its default name, `spikeglx-remote`. Any other dataset keeps
its name and gets a group named `spikeglx-` followed by that name, so if several SpikeGLX Remote modules were used,
each one gets a group of its own. If the dataset of the module already is part of a group, the SpikeGLX data is
added to that group instead.

By default, the data is moved, which is instant on the same disk. You can choose to copy it instead, and to have
EDL Doctor verify the copied data against the checksums SpikeGLX recorded. Data that goes to another disk is always
copied. Before anything is copied, EDL Doctor tells you how much data that is, and whether there is enough free
space for it.
