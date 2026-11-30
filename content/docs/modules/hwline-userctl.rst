---
title: Manual HWLine Control
---
.. image:: /images/modules-src/hwline-userctl/hwline-userctl.svg
   :width: 80
   :align: right

This module can connect with any `Firmata I/O <{{< ref "firmata-io" >}}>`_ module to allow the user manual control
over the Firmata device.

Usage
=====

Add manual outputs and raw data display controls in the module's display panel.
Once an experiment is running, and the "Firmata User Control" is connected to a "Firmata IO" module
with both its ports, data can be read from and written to the device.
The module works the same way with other modules that have *Line Control* and *Line Readings* ports,
like `Weft I/O <{{< ref "weft-io" >}}>`_. Weft I/O sends analog values on separate ports though, so
connected to its *Line Readings* port, this module only shows digital inputs.

Shortly after a run has started, the module sets every line it shows to the matching mode:
Digital or analog, input or output. For digital inputs, the pull resistor can be chosen. With
*Device default*, the input keeps the pull resistor the device module configured for the line, if it has
a configuration of its own, and has none otherwise.

.. image:: /images/modules/manual-hwline-control-dialog.avif
  :width: 480
  :alt: Manually reading Arduino pin values and writing to pins


Example wiring for manually controlling a Firmata device and reading values from it:

.. image:: /images/modules/firmata-manual-control-wiring.avif
  :height: 300
  :alt: Syntalos wiring for manually reading from / writing to a Firmata device


See also:

* Tutorial: `Firmata Interface Tutorial <{{< ref "/tutorials/04_firmata-interface" >}}>`_

Ports
=====

.. list-table::
   :widths: 14 10 22 54
   :header-rows: 1

   * - Name
     - Direction
     - Data Type
     - Description

   * - 🠺Line Readings
     - In
     - ``LineReading``
     - Read data from the *Line Readings* port of a device module, like Firmata IO.
   * - Line Control🠺
     - Out
     - ``LineCommand``
     - Write line commands to the *Line Control* port of a device module, like Firmata IO.


Stream Metadata
===============

Default stream metadata.
