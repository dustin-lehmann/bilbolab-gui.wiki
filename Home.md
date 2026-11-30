# bilbolab-gui

A web GUI for robots, experiments and lab setups, written and driven entirely from Python.

![The showcase](https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/demo.gif)

You describe pages in Python: widgets on a grid, callbacks for what the person does, values you set from your
own loop. The package serves the page and keeps the browser in sync. It works on a desktop, a tablet or a phone.

```bash
pip install git+https://github.com/dustin-lehmann/bilbolab-gui.git
```

## Pages

| | |
|---|---|
| [Getting started](Getting-Started) | install, the first page, how a GUI is structured |
| [Pages and categories](Pages-and-Categories) | the parts of the GUI: categories, page grids, the bottom areas, the emergency button |
| [Widgets](Widgets) | everything there is to put on a page |
| [Widget reference](Widget-Reference) | every widget with all options, defaults, callbacks and an animation |
| [Layout](Layout) | the grid, and Stack, Tabs, Collapsible and Grid nodes |
| [Callbacks, events and bindings](Callbacks-and-Bindings) | connecting widgets to your program; waiting for what happens |
| [Terminal and commands](Terminal-and-Commands) | your own command line in the page |
| [Phone and tablet app](Phone-and-Tablet-App) | the touch version, with commands to tap |
| [Plots, map and 3D](Plots-Map-and-3D) | realtime plot, line plot, 2D map, 3D scene |
| [Your own widgets](Your-Own-Widgets) | widgets and 3D objects of your own, your logo, building the front end |
| [Looks](Looks) | dark, light and classic |
| [Working on the framework](Development) | repository layout, the front end, adding a widget |

## Try it

```bash
git clone https://github.com/dustin-lehmann/bilbolab-gui.git
cd bilbolab-gui
pip install -e .
python -m examples.showcase.showcase_example
```

The showcase simulates a small robot in a testbed: double-click the map and it plans a path and drives there,
drive it by joystick in 3D, and look at one page per kind of widget.

![3D scene](https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/showcase-drive.jpg)

![The app on a phone](https://raw.githubusercontent.com/dustin-lehmann/bilbolab-gui/main/docs/images/app.jpg)
