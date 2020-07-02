# Different signals description used to communicate within the app.
All signals are defined by the *Controller* and assigned by it into other classes.

|**Signal name**|**Role**|**Slots**|**Emitter Class**|**Emission context**|***Controller* Triggered Method**|
|---|---|---|---|---|---|
|sig_add_tile|Creates a desk at a random (free) position|None|view_mainframe.CentralWidget|Button clicked|create_desk()|
|sig_quit|Saves the DataBase before quitting the app|None|view_mainframe.ViewMainFrame|closeEvent|do_quit()|
|sig_canvas_click|Performs a desk creation on the click position|tuple|view_canvas.ViewCanvas|mouseReleaseEvent|add_desk(coordinates)|