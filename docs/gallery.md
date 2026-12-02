# Gallery

The file querying mechanism is designed to seamlessly support devices with very slow thumbnail/metadata loading speeds.

The gallery will choose on its own what files to query and load, ideally a LIFO-style that loads the items on screen that
the user is currently looking at.

Gallery may also:
- Load other files not on screen
- Abruptly change order it's loading files in
- Reset all thumbnail and metadata cache and query everything again

Once a non-folder object is clicked in the gallery, it will navigate to the `viewer` screen and load the file with `on_request_file_contents`.
The user can swipe left and right in the viewer to view adjacent objects. It will navigate to the `viewer` screen each time it does this.
When `viewer` is exited, client will navigate to `gallery` again.
