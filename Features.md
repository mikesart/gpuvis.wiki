```
* Click on Options menu and select "Info for 'amdgpu.dat'".
    - Graph Row Info will show you the graph rows and how many events they have. It also shows you the tgids or processes and how many threads were captured.
    - Event Info shows you which how many of each events were captured
    - CPU Info is general information about the trace capture and machine

* Options / Color Configuration allows you to change colors for specific events.
    - Bring it up, click on "dma_fence_signaled", select something like red, and those events will now be red in the graph

* An easy way to see specific events is to type this in the "Event Filter" field in the Event List:
    $name = dma_fence_signaled
and then hit enter. The Event List will only show dma_fence_signaled events at that point and when you double click on them the graph view will move to show that event.
    - Clicking "Clear Filter" will clear the event filter.
    - Hover the mouse over the "Event Filter" text input to see a tooltip with more filter options and examples.

* Click, hold, move to drag around the Events Graph
* Hit the z key to zoom to 3ms wherever the mouse is, and hit z again to zoom back out.
   - for example, if you have the graph Length set to 60ms, you can zoom into a specific area at 3ms and then zoom back out to the 60ms view by hitting z twice.

* Hover over events in the graph or event list to see all kinds of information.
* Right clicking on the graph should show you a ton of options.
    - You can save specific views, set markers, toggle graph to take entire window, show/hide vblank markers, move rows around, hide rows or tgid/processes, etc.
* Right clicking on the Event List has several options as well.

There are four fairly advanced features which are pretty powerful but might take a little bit to understand.

1. You can create new rows using filters. Right click on graph, choose "Add New Graph Row...".
    - Make sure you've cleared any Event Filters you've got and do this:
    - In Row Name, type vblanks and in Row Filter type "$name = drm_vblank_event && $crtc = 1

2. You can set the time scale on specific rows and use them to find your way around the trace.
    - Right click on your vblanks row, and ctrl+click on the "Zoom row 'vblanks' out: 1.00x" slider
    - Type in 20, hit enter
    - The vblanks row label should show up as "vblanks (20.0x)" now.
    - The white rounded edged rectangle in the middle of the vblanks row is where the graph is currently.
    - You can double click outside that rectangle to move the graph row to that location.
    - The tooltip will show you the time for the graph and the vblanks graph row when you hover it over the vblanks row.

3. Frame Markers allow you to focus on specific frames that are defined using filters.
    - A simple frame marker is to use vblanks. Ie:
    - Right click on graph, select "Edit Frame Markers...", click on "$name = drm_vblank_event && $crtc = 1"
    - Hit Check Filters and it should show you information about vblank 1. Ie:
        - 212 frames, ~11ms apart
    - Hit "Set Frame Markers"
    - Control+Left and Control+Right will now go through those frames and scale them to fit in the graph window
    - If you zoom out, you can see the frames in yellow or pink, and the left frame you're focused on in a lighter green.
    - Ctrl+Shift+Left/Right will move the frames without scaling them to the window

    - You can do more complicated frames as well. For this amdgpu.dat, set:
        - Left Frame Marker: $buf =~ "[Compositor] Before wait query"
        - Right Frame Marker: $buf =~ "[Compositor] After wait query"
    - Your Frame Markers are the areas between the "Before wait query" and the "After wait query" print events.

* Hitting F1 or selecting Options / GpuVis Help shows a window with all the hotkeys.


Couple things to try with this trace:

1. Hover over the gfx row and hit "ctrl+shift+z". This will toggle the
"gfx" row in the graph. You can also do this by right clicking and
saying "Zoom row 'gfx'". Also works on the print row, sdma row, etc.

2. The plot Pierre-Loup has in his screenshot can be created by doing:

Right click on one of the "[Compositor] TimeSinceLastVsync: #.###"
events

You can find these events by looking at the print graph row, or typing
this in the "Event Filter":
$buf =~ TimeSinceLastVsync

Select the "Create Plot for ..." menu item
Options are: Plot Name, Plot Filter, and Plot Scan Str
    The filter is the event filter to select the plot events.
    The scan str is used to find where the number to plot is.

Hit Create and you should have a new plot row.

You can plot duration value as well. You can see the calculated
durations for various events in the Event List duration column.

To see events with durations, type this in the "Event Filter":

$name != sched_switch && $duration > 0

You should see a bunch of dma_fence_signaled, amdgpu_cs_ioctl,
amdgpu_sched_run_job, etc. events.

Right click on one of those in the event list and there should be ~ this
item in the menu:

"Create Plot for amdgpu_cs_ioctl duration..."
```