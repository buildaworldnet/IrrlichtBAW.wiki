There's one thing I admire in the UNIX philosophy, which is "do one thing and do it well", in the same spirit IrrlichtBAW does not try to re-invent the wheel or encourage anyone to do so, by rolling its/their own GUI system.

So IrrlichtBAW will never have a GUI system.
You can still however, submit your 3rdparty GUI library bindings or self-made GUI frameworks in pull requests into the `ext/gui` folder.

There are plenty of libraries that do it, and do it well and have nice GUI tools to design the UI as well as generate the underlying C++ code.

What the following does, is to describe the ideal way to draw GUI elements and/or override the drawing of a 3rd party GUI solution.

**GUI can and should be drawn in one (or two) API call(s).**

What needs to be done for this to be achieved:
1. Pool all GUI element types' bitmaps/images into one 2D texture array
2. Keep a (semi-static SSBO) semi-static list of GUI element type specifications
3. Keep a (streaming SSBO) dynamic list of GUI element instances
4. Assign a Z-value to every GUI element instance

Now lets go through the list in reverse (no Z-order blending pun intended) order.

# How is this possible in 1 (2) API Calls? (Assigning a Z-value)

Trivially, GPU will blend transparent triangles in the order that they are drawn.
So all you really need is to draw all the triangles making up your GUI from background to foreground.


_To not completely kill your blending unit, I'd advise to draw the elements in a pre-pass with alpha test (`discard` in pixel shader if to-be-output alpha<=244.0/255.0) foreground to background with Z-Buffering enabled as a prepass (also using a 1 channel alpha-only texture and a simpler shader)._

_Then for the final pass you can draw you GUI back to front with the full texture, Z-testing only and using the proper shader with early fragment tests explicitly forced._


This is why assigning a Z-value helps, and it gives you a "key" to sort-on so that you don't need to remember and dance around the GUI element draw submission order (like you do in Irrlicht or other GUI systems with no concept of a Z-layer).