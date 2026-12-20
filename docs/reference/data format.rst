Data format
===========

.. raw:: html

  <style type="text/css">
    li > code:first-child {
      font-weight: bold;
      /* Slightly darker red */
      color: #c74032 !important;
    }
  </style>

Most studies built with ``lab.js`` use a very similar data structure. We hope that, once you're familiar with the general setup, you'll find your way around all kinds of different studies easily. Among general features you'll encounter are the following:

* **One line per component**: Every component in a study is represented in the data by a single line that contains all of the information pertaining to that component. This line is saved when the study moves beyond the component. Thus, data is written not only when a :js:class:`screen <canvas.Screen>`'s presentation is over, but also when a :js:class:`loop <flow.Loop>` or :js:class:`sequence <flow.Sequence>` come to their end.
* **Log all available information**: We tend to err on the side of saving too much data, and rely on you to filter the relevant parts in the analysis. In our experience, you can never have enough records for an experiment!

In the following, we'll walk you through the columns that are present in a typical study.

----

Default columns
---------------

For a line that represents a component, the following columns contain **metadata** that contextualizes the remaining information in the row:

* ``sender`` reflects the component's **title**.
* ``sender_type`` contains the **type** of the component that collected the data. It stores both the part of the library that the component comes from, and the type of component itself, separated by a period. Values you might see, for example, are ``canvas.Screen``, ``html.Form`` or ``flow.Sequence``
* ``sender_id`` represents the **position** of the component in the experiment's timeline. This might seem confusing at first, because it reflects the studies' nested structure. The first component in the experiment (e.g. an instruction screen at the beginning) will receive the number ``0``, and a :js:class:`loop <flow.Loop>` following it the number ``1``. However, inside of the :js:class:`loop <flow.Loop>` or :js:class:`sequence <flow.Sequence>`, the counter starts anew, so the first repetition would be represented as ``1_0``, the second as ``1_1``, and so on. If you have a :js:class:`sequence <flow.Sequence>` inside of the :js:class:`loop <flow.Loop>`, the first screen inside of that :js:class:`sequence <flow.Sequence>` would be ``1_0_0`` when it's shown for the first time, ``1_1_0`` when it is displayed for the second time, and so on.
* ``timestamp`` contains the absolute **time** at which the data were recorded. This column uses the `ISO 8601`_ date format.
* ``meta`` is added by the :js:class:`Metadata <plugins.Metadata>` plugin, and records the ``URL`` used to access the study, as well as **technical information** about the participant's browser, screen size, and language settings. This information is encoded as `JSON`_ so as not to clutter the remaining columns. There is usually a single entry in this column at the beginning of the study.

The remaining columns reflect **participants' behaviour**:

* ``response`` encodes the response chosen by the participant, or more specifically the **label** associated with this response.
* ``correctResponse`` contains the **normative response**, if one is specified.
* ``correct`` compares the previous two values, and indicates whether they match.
* ``duration`` records the **component interval** in milliseconds. For a response, lab.js computes the interval from the show or render timestamp to the response. For a timeout, lab.js can update the interval when the browser switches to the next component.
* ``ended_on`` separates the **ways in which a component can end**: It might have been because a ``response`` was recorded, or that the component was terminated by a ``timeout``; less commonly, the component might have been ``skipped`` or ``aborted``. :js:class:`Sequences <flow.Sequence>`, :js:class:`loops <flow.Loop>` and other flow control components end when their content is ``completed``.

The study records **timestamps** in milliseconds relative to the browser page's time origin:

* ``time_run`` records when the component starts running.
* ``time_render`` records the browser frame used to render the component.
* ``time_show`` records the frame callback after rendering, when available.
* ``time_end`` records when the component ends. For a response, this reflects the browser's response timestamp.
* ``time_switch`` records the frame used to switch away from the component, when available.
* ``time_commit`` records when the data was saved to the :js:class:`data store <data.Store>`.

These timestamps and ``duration`` describe the component's lifecycle in the browser. If a component plays audio, measure acoustic onset and exposure independently whenever your analysis requires knowing when sound reaches the participant or how long it lasts.

Additional information
----------------------

Besides the columns described above (which should be present in any study), additional columns are create for all **parameters** you add to your study. That is, all `loop variables` and `task parameters` you vary during the study are logged in all components for which they are active.

.. _JSON: https://en.wikipedia.org/wiki/JSON
.. _ISO 8601: https://en.wikipedia.org/wiki/ISO_8601
