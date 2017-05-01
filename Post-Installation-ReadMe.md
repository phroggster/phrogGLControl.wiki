## To add a new phrogGLControl in Visual Studio:
1. Build your project.
2. Open a designable component, then right-click in the `Toolbox` panel, and click `Chose Items...`.
3. Click the `Browse...` button, and select the `phrogGLControl.dll` file from your project's `bin\$(Configuration)` folder.
4. Click `OK` to dismiss the dialog, then drag and drop a phrogGLControl from the toolbox.

## Starting Out
Check out the OpenTK documentation for information on how to actually use this Control in practice.

Typically, you will want to hook in to the phrogGLControl.Load and phrogGLControl.Paint events:
*  `.Load`: Fires once before the control is first shown. Useful for setting initial matrices, vectors, etc.
* `.Paint`: Fires every time the control needs to paint (render).

**Important**: do not attempt to invoke any GL method calls before the .Load event has fired. To handle this gracefully, try:
```CS
private void phrogGLControl1_Load(object sender, EventArgs e)
{
    phrogGLControl1.Load -= phrogGLControl1_Load;   // I like early cleanup, but this isn't really necessary
    // Code to initialize GL would go here (load shaders, generate some buffers, etc)
    phrogGLControl1.Paint += phrogGLControl1_Paint; // Then attach to the paint event here.
}
```

Note that you will likely want to add an Application.Idle delegate to call `phrogGLControl1.Invalidate()` in order to force painting. This  may change to be handled by the phrogGLControl library at some point.
(TODO: handle this in phrogGLControl, and add timing to allow for measured callbacks, or something.)
