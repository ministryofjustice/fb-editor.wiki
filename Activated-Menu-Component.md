Documentation: Activated Menu Component

ActivatedMenu
=============

Type: Component
Description:
Wrapper around a jQueryUI menu widget that allows more preferable interaction without having to write the core widget code from scratch (reason for basing on a widget).

For information relating to the underlying jQueryUI menu component see: [https://api.jqueryui.com/menu](https://api.jqueryui.com/menu)

Syntax:
```
new ActivatedMenu(jQuery wrapped UL node [, configurable options ]);
```

Usage
-----

To add ActivatedMenu component functionality to your HTML, you simply need to create an instance by passing is, as a minimum, your target &lt;UL&gt; element.

### Code examples

```
var menu = new ActivatedMenu($("ul.menu"));
```
  
```
var menu = new ActivatedMenu($("ul.menu"), {
  container_id: "special-menu-for-some-use"
});
```

  

* * *

Documentation navigation
------------------------

Quick navigation to the various areas and content within this document

### OPTIONS

*   [activator](#options_activator)
*   [activator\_classname](#options_activator_classname)
*   [activator\_text](#options_activator_text)
*   [container\_id](#options_container_id)
*   [connected\_secondary\_menu](#options_connected_secondary_menu)
*   [container\_classname](#options_container_classname)
*   [menu](#options_menu)
*   [preventDefault](#options_preventDefault)
*   [selection\_event](#options_selection_event)

### GETTER/SETTERs

*   [connectedSecondaryMenu](#getset_connectedSecondaryMenu)

### METHODS

*   [isOpen()](#methods_isOpen)
*   [open()](#methods_open)
*   [close()](#methods_close)

### EVENTS

*   [See configurable selection\_event](#events_selection_event)

* * *

Options
-------

### activator

|Type |Default  |Optional |
--- | --- | ---|
|jQuery node |undefined |Yes |

Specify a particular (jQuery) node to enhance with ActivatedMenuActivator functionality. If nothing is provided a &lt;BUTTON&gt; element will be created and inserted directly before the targeted menu element.

#### Code example:

```
new ActivatedMenu($("ul.menu"), {
  activator: $("#target-activator")
});
```

### activator\_classname

|Type |Default  |Optional |
--- | --- | ---|
|String |undefined |Yes |

when an activator has not been specified in the configuration options, a &lt;BUTTON&gt; is created. The _activator\_classname_ option can be used to inject a class (or classes) or your choosing to that created element.&

#### Code example:

```
new ActivatedMenu($("ul.menu"), {
  activator_classname: "menuActivator"
});
```

### activator\_text

|Type |Default  |Optional |
--- | --- | ---|
|String |undefined |Yes |

when an activator has not been specified in the configuration options, a &lt;BUTTON&gt; is created. The _activator\_text_ is used to apply content to that created element.&

#### Code example:

```
new ActivatedMenu($("ul.menu"), {
  activator_text: "Open menu"
});
```

### container\_id

|Type |Default  |Optional |
--- | --- | ---|
|String |undefined |Yes |

As part of the Activated Menu creation process and resulting component composition, an [ActivatedMenuContainer](#ActivatedMenuContainer) (sub) component is created. You can specify an HTML ID attribute value to be applied to this created element by using the configuration option _container\_id_. Note: If no ID value is passed one is automatically generated and applied. This is done each time the component is created so cannot be referenced from within any CSS.

#### Code example:

```
new ActivatedMenu($("ul.menu"), {
  container_id: "menu-container"
});
```

### connected\_secondary\_menu

|Type |Default  |Optional |
--- | --- | ---|
|ActivatedMenu (or variant) |undefined |Yes |

In some circumstances, it may become necessary to link two entirely separate menu components together. For example, this maybe the result of having one choice in a menu of options relating to a specific component that needs to activate a menu of options that may be shared across several similar menus (see MOJ ConnectionMenu items, if which there is one for each FlowConnectorPath, that has an option to call the PageAdditionMenu, of which there is only one shared by all the ConnectionMenus).

#### Code example:

```
new ActivatedMenu($("ul.menu"), {
  connected_secondary_menu: instanceOfAnotherActivatedMenu
});
```

### container\_classname

|Type |Default  |Optional |
--- | --- | ---|
|String |undefined |Yes |

As part of the Activated Menu creation process and resulting component composition, an [ActivatedMenuContainer](#ActivatedMenuContainer) (sub) component is created. You can specify an HTML class attribute value to be applied to this created element by using the configuration option _container\_classname_. This mmight be required to help reference a particular menu from within any CSS.

#### Code example:

```
new ActivatedMenu($("ul.menu"), {
  container_classname: "special-activated-menu"
});
```

### prevent\_default

|Type |Default  |Optional |
--- | --- | ---|
|String |undefined |Yes |

The jQueryUI menu widget triggers selected items via a `menuselect` event attached to the initially passed &lt;UL&gt; node. Each descendant &lt;LI&gt; element has the potential to contain one or more hyperlink (&lt;A&gt;) or &lt;BUTTON&gt; elements, depending on the markup. It can sometimes be desirable to silence the default event handlers for these descendant elements. You can try that by passing the _prevent\_default_ option.

#### Code example:

```
new ActivatedMenu($("ul.menu"), {
  prevent_default: true
});
```

### selection\_event

|Type |Default  |Optional |
--- | --- | ---|
|String |undefined |Yes |

Inside the _menuselect_ event listener already in place on the initial &lt;UL&gt; element, the ActivatedMenu component will trigger a selection event on attached to the _$(document)_ element. This can allow for other separate areas of functionality to listen for such events and act according to their own design without the ActivatedMenu needing to know about them, or them needing to be part of the inner working for any such ActivatedMenu. You simply pass an event label and setup a separate listener, wherever you need it.

#### Code example:

```
new ActivatedMenu($("ul.menu"), { 
  selection_event: "label-to-identify-menu-selection-event"
});

$(document).on("label-to-identify-menu-selection-event", function(data) {
  console.log("The menu with a selecion was: ", data.menu);
});
```

#### Event data available

When the passed selection event is triggered, the ActivatedMenu functionality also makes available certain data that relates to the menu item being selected. Data takes this form:

```
{ 
  activator: <the item that was clicked>,
  menu: <the original UL element>,
  component: <the actual ActivatedMenu instance>,
  original: {
    element: event.target, // Browser event element
    event: e // Browser event object
  }
}
```

