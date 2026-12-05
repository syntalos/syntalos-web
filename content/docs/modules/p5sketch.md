---
title: p5.js Sketch
---
<img class="align-right" src="/images/modules-src/p5sketch/p5sketch.svg" width="80px" />

The "p5.js Sketch" module runs a [p5.js](https://p5js.org/) sketch that is connected to the data
streams of your project. It can be used to draw and animate with the data of sensors and devices,
to build live visualizations and interactive displays, and to record what happened in the sketch
together with everything else.

A sketch runs in an embedded web page, so data needs a few milliseconds to get to it and back.
That is usually not consciously noticeable for humans, but if something has to happen within a
millisecond of an event, you may want to look at a different module for online data processing
(e.g. [Python Script]({{< ref "pyscript" >}}), [C++ Workbench]({{< ref "cpp-workbench" >}})
or [µPython Workbench]({{< ref "upy-workbench" >}})).

![The Stage window of Syntalos' p5.js Sketch module](/images/modules/p5sketch-stage1.jxl)


## Usage

Open the module settings to get to the *Studio*, which contains the sketch editor, the ports panel,
the module options and a console. The sketch itself is shown in the *Stage* window, which is opened
via the module's display button, or the *Show Stage* button in the Studio.

![The studio window (settings) of Syntalos' p5.js Sketch module](/images/modules/p5sketch-settings1.jxl)

When the module is used for the first time, it asks for a one-time download of p5.js and other
JavaScript components, which are not shipped with Syntalos.

Press *Play* (or <kbd>Ctrl</kbd>+<kbd>Enter</kbd>) to load the sketch into the Stage. With *Auto-refresh*
enabled, a sketch that is shown in the Stage is reloaded whenever you pause typing. This also works
during a run, so you can change a sketch while experiment data is coming in. A sketch that got stuck
in an endless loop is ended when the next one is loaded.

Every run starts with a freshly loaded sketch. If the sketch fails to load, or fails at any time
until the run ends, the run is stopped with an error. Once the sketch was changed during the run, its
errors are only shown in the console, so typing does not end the run. Click the line number next to
an error in the console to get to that line in the editor.

The Stage can be shown fullscreen on a selected screen. The *Fullscreen during runs* option is applied
whenever a run is started, the *Fullscreen* button in the Studio toolbar and the <kbd>Esc</kbd> key only
change the window until the next run. Normally, every pixel of the canvas is one pixel of the screen.
With *Scale the canvas to fit*, the canvas fills the Stage instead, which changes neither what the
sketch sees nor what is recorded. The Stage can not be closed during a run, because a page that is
not visible is not drawn. Closing it at any other time stops the sketch.


### Files of a Sketch

Images, fonts, sounds and any other files a sketch needs are kept in a folder next to the project
file. Its name can be changed in the Studio, and *Open folder* shows it in the file manager. The
sketch loads the files by their name, for example `loadImage('cat.png')`. To pass a project on,
copy the folder along with the project file.

Sketches can load files from the web as well, but they can not read other files of the computer.
If a sketch wants to use the camera or microphone, Syntalos asks once whether that is allowed. The
answer is remembered for the projects in this folder on this computer and can be changed in the Studio.


## Ports

* Input and output ports are defined in the ports panel of the Studio. Changes take effect when
  *Apply* is clicked. Changing the ID or type of a port removes its existing connections, changing
  its title does not. Ports can not be changed while a run is active, and neither can the recording
  options.
* Inputs can receive `Frame`, `TableRow`, `LineReading`, `ControlCommand` and `SignalBlock*` data.
* Outputs can send `Frame`, `TableRow`, `LineCommand` and `ControlCommand` data.
* One `Frame` output can be selected as the capture port, to record the canvas as a video
  automatically.


## Stream Metadata

* Frame outputs announce the size of the canvas in pixels. On a screen with a scale factor, this is
  bigger than the size passed to `createCanvas()`. Keep the canvas size constant during a run, frames
  of a different size are dropped.
* Frame outputs announce the frame rate that is set for recording the canvas.
* `TableRow` outputs announce the column names the sketch set with `syntalos.setColumns()`.


## The `syntalos` Object

Sketches can use the complete API of p5.js 2. The global `syntalos` object connects sketches to Syntalos.
Port IDs are the ones defined in the ports panel. Times are in microseconds since the start of the run,
unless their name says otherwise. The timestamps of signal blocks keep the unit of their source. Using a
port that does not exist is an error of the sketch, which is reported with the line it happened in.

### Receiving Data

`syntalos.onData(port, (value) => { ... })`
: Calls the function for every item that arrives on an input port. When an item was recorded is
  part of the item: Line readings have a `timeUsec`, signal blocks their `timestamps`. Table rows
  and control commands have no time of their own, `syntalos.timeSinceStartUsec()` tells when the sketch got
  them. The `value` depends on the type of the port:

  | Type | Value |
  |------|-------|
  | `TableRow` | Array with one entry per column. Numbers are numbers, everything else is a string. |
  | `LineReading` | `{lineId, value, timeUsec}` |
  | `ControlCommand` | `{kind, command, durationMsec}`, with `kind` one of `start`, `pause`, `stop`, `step`, `custom` |
  | `SignalBlock*` | `{timestamps, data, rows, cols, stride}`, where `data` has one array with `cols` channel values for each of the `rows` samples (`length` is the same as `rows`). Fast signals are thinned out to at most 100000 values per second: only every `stride`-th sample is passed on then, otherwise `stride` is 1. |

`syntalos.metadata(port)`
: Returns the metadata the source of an input port announced for the run. It is known once the run has
  started, so `onStart()` is a good place to look at it. Common entries are:

  | Entry | Meaning |
  |-------|---------|
  | `table_header` | Column names of a table |
  | `time_unit`, `sample_rate` | What the `timestamps` of signal blocks are (like `microseconds` or `index`), and the sampling rate in Hz. The timestamps are passed on as their source made them. |
  | `size`, `framerate` | Size of video frames as `{width, height}`, and their rate |

  The other entries are explained in [Common Stream Metadata]({{< ref "/docs/common-stream-metadata" >}}).

`syntalos.onFrame(port, (img, meta) => { ... })`
: Calls the function for every video frame, as `p5.Image`. `meta` is `{index, timeUsec, width, height}`,
  with `timeUsec` being the time the frame was recorded at.
  Frames are delivered at most at the rate that is set for them in the options of the Studio.

`syntalos.frame(port)`, `syntalos.frameMeta(port)`
: The latest frame of a port and its metadata, or `null`. The image is used again for the next
  frame, so call `img.get()` if you want to keep a copy.

### Sending Data

`syntalos.send(port, value)`
: Sends data to an output port. A `TableRow` port takes an array of values, or a single value for a
  row with one column. A `ControlCommand` port takes one of `'start'`, `'pause'`, `'stop'` and `'step'`,
  or `{kind, command, durationMsec}` for a command of the kind `custom` or one with a duration.
  A `LineCommand` port takes `{kind, lineId, value, durationUsec, flags}`, with `kind` one of `setMode`,
  `writeDigital`, `writeAnalog`, `writeDigitalPulse` and `writeAnalogPulse`.

`syntalos.send(port, row, {time: true})`
: Sends a table row with the current time as its first cell. The time is taken by Syntalos when the
  row arrives, which is more exact than `syntalos.timeSinceStartUsec()`.

`syntalos.event(port, name, ...values)`
: Records that something happened. This is short for
  `syntalos.send(port, [name, ...values], {time: true})`.

`syntalos.setColumns(port, names)`
: Sets the column names of a `TableRow` output, for example `['Time [µs]', 'Event', 'Value']`.
  Call it in `setup()`. The names are announced when a run is prepared, so changing them during a
  run has no effect on that run.

`syntalos.sendCanvas(port, source)`
: Sends the canvas as a video frame. Pass a `p5.Graphics` of the same size as `source` to send that instead. The
  *Record the canvas as video* option does this automatically at a fixed rate. Transparent parts of
  the canvas are black in the video, like they are in the Stage.

Data is only passed on while a run is active. During a run, sending something a port can not take,
like a line command without `lineId` or an object as a table cell, is treated like any other error
of the sketch.

### Run State

`syntalos.timeSinceStartUsec()`, `syntalos.timeSinceStartMsec()`
: Estimated time since the run started in microseconds or milliseconds, or -1 outside of a run.
  The estimate is good to about a millisecond.

`syntalos.isRunning`
: True while a run is active.

`syntalos.onStart(fn)`, `syntalos.onStop(fn)`
: Calls the function when a run starts or stops. The `onStart` functions are called once `setup()`
  is done and before any data arrives, also if the sketch is loaded while a run is already active.
  When the `onStop` functions are called, the run is over, so nothing they send is passed on.

`syntalos.ports`
: The list of ports, as `{id, title, type, direction}`.

`print(...)`, `console.log(...)`, `syntalos.log(...)`
: Write to the Studio console. Objects and arrays are shown as JSON. When a line is printed more
  than once in a row, the console counts it instead of repeating it.


## Example Sketch

This sketch flashes a circle whenever a table row arrives, and records when it did:

```javascript
let flashUntil = 0;

function setup() {
  createCanvas(800, 600);
  syntalos.setColumns('events', ['Time [µs]', 'Event', 'Value']);
  syntalos.onData('rows-in', (row) => {
    flashUntil = millis() + 500;
    syntalos.event('events', 'flash', row[0]);
  });
}

function draw() {
  background(0);
  if (millis() < flashUntil) {
    fill(255);
    circle(width / 2, height / 2, 200);
  }
}
```
