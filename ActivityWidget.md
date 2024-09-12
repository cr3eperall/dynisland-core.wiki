## `ActivityWidget`
This custom GTK widget is the main object that the module sends to the app to be displayed.

It handles:
- Animation between modes
- Animation when an inner widget size changes
- The minimum size for the widgets it contains

### Modes
- #### Minimal
    Shows little information in a small square or rectangle.  
    Has a fixed width and height (`config-minimal-width` and `config-minimal-height`).
- #### Compact
    Shows more information in a row.  
    Has a fixed height (`config-minimal-height`).
- #### Expanded
    Shows even more information in a custom size.  
    The size can be decided by the inner widget.
- #### Overlay
    Shows even more information in a custom size.  
    Should have a size bigger than the Expanded mode.

### Mode Widgets
Each mode can contain a widget, if `set_mode` is called on a mode with no associated widget, it does nothing.  

### Guidelines
Module builders should follow these guidelines for handling an `ActivityWidget`:
- The Minimal should always contain a widget.
- The module is responsible to register actions to change from a mode to another.
  - the only exception to this is `Minimal -> Compact` change, this should be done by the layout manager  
    `Compact -> Minimal` should still be done by the module.