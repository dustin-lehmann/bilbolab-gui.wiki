# Widget reference

Every widget with its options and defaults, callbacks and events, methods, an example and an animation. The pages are generated from the code, so they list every option a widget really has; options that are accepted but do nothing are listed separately on each page.

Options all widgets share: [Common options](Widget-Common-Options).

## Buttons

| | Widget | |
|---|---|---|
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/Button.gif?v=714e81b0" width="220"> | [Button](Widget-Button) | A clickable tile with a text label, optional icons and an optional background image. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/MultiStateButton.gif?v=99c185e6" width="220"> | [MultiStateButton](Widget-MultiStateButton) | A button that shows one of a fixed list of named states, with a row of indicator dots (one per state). |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/ConfirmButton.gif?v=fa5ce975" width="220"> | [ConfirmButton](Widget-ConfirmButton) | A Button for actions that should not happen by accident. |

## Inputs

| | Widget | |
|---|---|---|
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/SliderWidget.gif?v=f6262d6c" width="220"> | [SliderWidget](Widget-SliderWidget) | A flat fill-bar slider: the whole tile is the track and the fill shows the value. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/ClassicSliderWidget.gif?v=1077c1cd" width="220"> | [ClassicSliderWidget](Widget-ClassicSliderWidget) | A conventional slider with a stem, a fill and a draggable handle, plus a title and a value label. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/RotaryDialWidget.gif?v=43f5bc7c" width="220"> | [RotaryDialWidget](Widget-RotaryDialWidget) | A round dial drawn on a canvas, with an arc that fills with the value and the number in the middle. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/MultiSelectWidget.gif?v=f5e7f1ce" width="220"> | [MultiSelectWidget](Widget-MultiSelectWidget) | A drop-down selector that shows the label of the selected option in a tile and opens the browser's native option list when clicked. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/CheckboxWidget.gif?v=9d230cd3" width="220"> | [CheckboxWidget](Widget-CheckboxWidget) | A labelled checkbox that sends its checked state to Python when toggled. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/InputWidget.gif?v=0cd3ce63" width="220"> | [InputWidget](Widget-InputWidget) | A single-line text field with a title that commits its text to Python on Enter. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/JoystickWidget.gif?v=ff445ac8" width="220"> | [JoystickWidget](Widget-JoystickWidget) | An on-screen joystick: a round base with a draggable knob that reports an (x, y) position in -1..1 (up is +y) to Python. |

## Displays

| | Widget | |
|---|---|---|
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/DigitalNumberWidget.gif?v=9206b5fb" width="220"> | [DigitalNumberWidget](Widget-DigitalNumberWidget) | A numeric readout with fixed-width digits, optional unit, title and value-dependent coloring. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/SparklineNumber.gif?v=659c4682" width="220"> | [SparklineNumber](Widget-SparklineNumber) | A DigitalNumberWidget with a small trace of its recent values drawn behind the number, for showing a trend without a full plot. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/DigitalClockWidget.gif?v=4f52efc0" width="220"> | [DigitalClockWidget](Widget-DigitalClockWidget) | A stopwatch-style time display that counts up in discrete steps, rendered in the browser from a start time. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/TextWidget.gif?v=3a3c6030" width="220"> | [TextWidget](Widget-TextWidget) | Displays a block of text, optionally with a title line above it. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/StatusWidget.gif?v=5d448943" width="220"> | [StatusWidget](Widget-StatusWidget) | A list of status rows, each with a colored dot, a label and a status text. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/LineScrollWidget.gif?v=f97149de" width="220"> | [LineScrollWidget](Widget-LineScrollWidget) | A scrolling log/terminal view that appends text lines, optionally with a time stamp. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/ImageWidget.gif?v=345cd5ef" width="220"> | [ImageWidget](Widget-ImageWidget) | Shows a static image from a file path, URL or data URI. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/UpdatableImageWidget.gif?v=8a7089ab" width="220"> | [UpdatableImageWidget](Widget-UpdatableImageWidget) | An image display whose content is replaced at runtime, e.g. |

## Indicators

| | Widget | |
|---|---|---|
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/CircleIndicator.gif?v=1e0cd236" width="220"> | [CircleIndicator](Widget-CircleIndicator) | A colored circle used as a status lamp, which can blink continuously or flash once. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/LoadingIndicator.gif?v=b1f57cc4" width="220"> | [LoadingIndicator](Widget-LoadingIndicator) | A spinning ring that shows that something is in progress. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/ProgressIndicator.gif?v=9b926d2a" width="220"> | [ProgressIndicator](Widget-ProgressIndicator) | A horizontal progress bar with an optional title and label text, showing a fraction between 0 and 1. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/BatteryIndicatorWidget.gif?v=ea990bd3" width="220"> | [BatteryIndicatorWidget](Widget-BatteryIndicatorWidget) | A battery icon whose fill width and color show a charge level, with a percentage or voltage label. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/ConnectionIndicator.gif?v=a8a0af74" width="220"> | [ConnectionIndicator](Widget-ConnectionIndicator) | Three signal bars that show a connection quality of low, medium or high. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/InternetIndicator.gif?v=b727d15b" width="220"> | [InternetIndicator](Widget-InternetIndicator) | A globe icon that shows whether an internet connection is available; crossed out when not. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/NetworkIndicator.gif?v=df391fe6" width="220"> | [NetworkIndicator](Widget-NetworkIndicator) | A Wi-Fi/network icon that shows whether a network is available; crossed out when not. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/JoystickIndicator.gif?v=fc9e5311" width="220"> | [JoystickIndicator](Widget-JoystickIndicator) | A gamepad icon that shows whether a joystick is connected; crossed out when not. |

## Tables

| | Widget | |
|---|---|---|
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/Table.gif?v=055b057b" width="220"> | [Table](Widget-Table) | A data table with typed columns (text, text input, number, slider, checkbox, indicator, select, multi-select, button), rows and optional collapsible row groups. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/ParameterTable.gif?v=2379ee6d" width="220"> | [ParameterTable](Widget-ParameterTable) | An editor for a set of parameters built from a dataclass, any object or a dict: one row per field with a number/text input, checkbox or select, plus a footer with status text, Revert and Apply. |

## Feedback

| | Widget | |
|---|---|---|
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/LogViewer.gif?v=87ffb742" width="220"> | [LogViewer](Widget-LogViewer) | A scrolling list of log entries with time, level and source, with level filter buttons, a text search, an entry count and a Clear button. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/Timeline.gif?v=85f2051f" width="220"> | [Timeline](Widget-Timeline) | A horizontal time strip that scrolls with time and shows single events as markers and phases as bars, with 'now' at the right edge. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/StateMachineWidget.gif?v=049feb99" width="220"> | [StateMachineWidget](Widget-StateMachineWidget) | Shows the states of any state machine as a row or column of colored circles with labels, highlights the current state and reports clicks on states reachable from it. |

## Experiments

| | Widget | |
|---|---|---|
|  | [ExperimentDesignerWidget](Widget-ExperimentDesignerWidget) | A node editor for experiments: actions (flow, timing, events, variables, logging and the actions of your robot or setup) connected on a canvas, with an action catalog, an inspector for parameters, variables and events, templates, undo and tabs. |
|  | [ExperimentViewerWidget](Widget-ExperimentViewerWidget) | Shows the result of an experiment run: overview (id, status, duration, robot), action timeline and table, log, config/meta, and a sample plotter with plot presets. |

## Plots

| | Widget | |
|---|---|---|
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/RT_Plot_Widget.gif?v=25ed08f8" width="220"> | [RT_Plot_Widget](Widget-RT_Plot_Widget) | Scrolling real-time line chart (Chart.js streaming): Python samples the latest value of every time series at a fixed rate and pushes it over a dedicated WebSocket to the browser. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/LinePlotWidget.gif?v=60c02930" width="220"> | [LinePlotWidget](Widget-LinePlotWidget) | Static x/y line chart (Chart.js) built from Python: y-axes, series of (x, y) points and straight line segments, sent through the main GUI connection. |

## Map and 3D

| | Widget | |
|---|---|---|
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/MapWidget.gif?v=04b1e7b9" width="220"> | [MapWidget](Widget-MapWidget) | 2D canvas map in world coordinates (metres) with tiles, grid, zoom and pan, on which Python places and moves map objects; it runs its own WebSocket server. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/BabylonWidget.gif?v=6b520717" width="220"> | [BabylonWidget](Widget-BabylonWidget) | Widget that embeds a BabylonJS 3D scene; the scene itself is a separate BabylonVisualization object with its own WebSocket server, attached with set_babylon(). |

## Layout

| | Widget | |
|---|---|---|
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/Grid.gif?v=589e1232" width="220"> | [Grid](Widget-Grid) | The layout-node name for Widget_Group: a grid of cells that holds widgets or other layout nodes, placed like on a page. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/Stack.gif?v=853d9058" width="220"> | [Stack](Widget-Stack) | A layout node that lines its children up in a column or a row, each with a fixed size in px or a share of the remaining space. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/Tabs.gif?v=fe91a184" width="220"> | [Tabs](Widget-Tabs) | A layout node that shows one child at a time, chosen with a tab bar. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/Collapsible.gif?v=70ce4afe" width="220"> | [Collapsible](Widget-Collapsible) | A layout node with a header bar that folds its single child away or shows it again. |

## Groups

| | Widget | |
|---|---|---|
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/Widget_Group.gif?v=2ae02d56" width="220"> | [Widget_Group](Widget-Widget_Group) | A grid container that places child widgets in cells addressed by row/column with a width/height span, like a page. |
| <img src="https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/widgets/GroupPageWidget.gif?v=9b688079" width="220"> | [GroupPageWidget](Widget-GroupPageWidget) | A container that holds several PagedWidgetGroup grids and shows one at a time, switched with a bar of buttons or icons. |

---
Generated by `tools/widget_docs.py`.
