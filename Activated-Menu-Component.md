<h1>ActivatedMenu</h1>

<dl>
  <dt>Type</dt>
  <dd>Component</dd>
  <dt>Description</dt>
  <dd>
    <p>Wrapper around a jQueryUI menu widget that allows more preferable interaction without having to write the core widget code from scratch (reason for basing on a widget).</p>
    <p>For information relating to the underlying jQueryUI menu component see: <a href="https://api.jqueryui.com/menu">https://api.jqueryui.com/menu</a></p>
  </dd>
  <dt>Syntax</dt>
  <dd>
    <code>
new ActivatedMenu(jQuery wrapped UL node [, configurable options ]);
    </code>
  </dd>
</dl>


<h2>Usage</h2>
<p>To add ActivatedMenu component functionality to your HTML, you simply need to create an instance by passing is, as a minimum, your target &lt;UL&gt; element.</p>

<h3>Code examples</h3>
<code>
var menu = new ActivatedMenu($("ul.menu"));
</code>
<br />
<br />
<code>
var menu = new ActivatedMenu($("ul.menu"), {
             container_id: "special-menu-for-some-use"
           });
</code>
<br />
<br />

<hr />

<h2>Documentation navigation</h2>
<p>Quick navigation to the various areas and content within this document</p>


<h3>OPTIONS</h3>
<ul>
  <li><a href="#options_activator">activator</a></li>
  <li><a href="#options_activator_classname">activator_classname</a></li>
  <li><a href="#options_activator_text">activator_text</a></li>
  <li><a href="#options_container_id">container_id</a></li>
  <li><a href="#options_connected_secondary_menu">connected_secondary_menu</a></li>
  <li><a href="#options_container_classname">container_classname</a></li>
  <li><a href="#options_menu">menu</a></li>
  <li><a href="#options_preventDefault">preventDefault</a></li>
  <li><a href="#options_selection_event">selection_event</a></li>
</ul>


<h3>GETTER/SETTERs</h3>
<ul>
  <li><a href="#getset_connectedSecondaryMenu">connectedSecondaryMenu</a></li>
</ul>

<h3>METHODS</h3>
<ul>
  <li><a href="#methods_isOpen">isOpen()</a></li>
  <li><a href="#methods_open">open()</a></li>
  <li><a href="#methods_close">close()</a></li>
</ul>

<h3>EVENTS</h3>
<ul>
  <li><a href="#events_selection_event">See configurable selection_event</a></li>
</ul>

<hr />

<h2>Options</h2>

<h3 id="options_activator">activator</h3>
<dl>
  <dt>Type:</dt>
  <dd>jQuery node</dd>
  <dt>Default:</dt>
  <dd>undefined</dd>
  <dt>Optional:</dt>
  <dd>Yes</dd>
</dl>
<p>Specify a particular (jQuery) node to enhance with ActivatedMenuActivator functionality. If nothing is provided a &lt;button&gt; element will be created and inserted directly before the targeted menu element.</p>

<h4>Code example:</h4>
<code>
new ActivatedMenu($("ul.menu"), {
  activator: $("#target-activator")
});
</code>


<h3>activator_classname</h4>
<dl>
  <dt>Type:</dt>
  <dd>String</dd>
  <dt>Default:</dt>
  <dd>undefined</dd>
  <dt>Optional:</dt>
  <dd>Yes</dd>
</dl>
<p>when an activator has not been specified in the configuration options, a &lt;button&gt; is created. The <em>activator_classname</em> option can be used to inject a class (or classes) or your choosing to that created element.&</p>

<h4>Code example:</h4>
<code>
new ActivatedMenu($("ul.menu"), {
  activator_classname: "menuActivator"
});
</code>


<h3>activator_text</h3>
<dl>
  <dt>Type:</dt>
  <dd>String</dd>
  <dt>Default:</dt>
  <dd>undefined</dd>
  <dt>Optional:</dt>
  <dd>Yes</dd>
</dl>
<p>when an activator has not been specified in the configuration options, a &lt;button&gt; is created. The <em>activator_text</em> is used to apply content to that created element.&</p>

<h4>Code example:</h4>
<code>
new ActivatedMenu($("ul.menu"), {
  activator_text: "Open menu"
});
</code>

<h3>container_id</h3>
<dl>
  <dt>Type:</dt>
  <dd>String</dd>
  <dt>Default:</dt>
  <dd>undefined</dd>
</dl>
<p>As part of the Activated Menu creation process and resulting component composition, an <a href="#ActivatedMenuContainer">ActivatedMenuContainer</a> (sub) component is created. You can specify an HTML ID attribute value to be applied to this created element by using the configuration option <em>container_id</em>. Note: If no ID value is passed one is automatically generated and applied. This is done each time the component is created so cannot be referenced from within any CSS.</p>

<h4>Code example:</h4>
<code>
new ActivatedMenu($("ul.menu"), {
  container_id: "menu-container"
});
</code>


<h3>connected_secondary_menu</h3>
<dl>
  <dt>Type:</dt>
  <dd>ActivatedMenu (or variant)</dd>
  <dt>Default:</dt>
  <dd>undefined</dd>
  <dt>Optional:</dt>
  <dd>Yes</dd>
</dl>
<p>In some circumstances, it may become necessary to link two entirely separate menu components together. For example, this maybe the result of having one choice in a menu of options relating to a specific component that needs to activate a menu of options that may be shared across several similar menus (see MOJ ConnectionMenu items, if which there is one for each FlowConnectorPath, that has an option to call the PageAdditionMenu, of which there is only one shared by all the ConnectionMenus). </p>

<h4>Code example:</h4>
<code>
new ActivatedMenu($("ul.menu"), {
  connected_secondary_menu: instanceOfAnotherActivatedMenu
});
</code>


<h3>container_classname</h3>
<dl>
  <dt>Type:</dt>
  <dd>String</dd>
  <dt>Default:</dt>
  <dd>undefined</dd>
  <dt>Optional:</dt>
  <dd>Yes</dd>
</dl>
<p>As part of the Activated Menu creation process and resulting component composition, an <a href="#ActivatedMenuContainer">ActivatedMenuContainer</a> (sub) component is created. You can specify an HTML class attribute value to be applied to this created element by using the configuration option <em>container_classname</em>. This mmight be required to help reference a particular menu from within any CSS.</p>

<h4>Code example:</h4>
<code>
new ActivatedMenu($("ul.menu"), {
  container_classname: "special-activated-menu"
});
</code>


<h3>preventDefault</h3>
<dl>
  <dt>Type:</dt>
  <dd>String</dd>
  <dt>Default:</dt>
  <dd>null</dd>
  <dt>Optional:</dt>
  <dd>Yes</dd>
</dl>
<p>The jQueryUI menu widget triggers selected items via a "menuselect" event attached to the initially passed &lt;UL&gt; node. Each decendant &lt;LI&gt; element has the potentional to contain one or more hyperlink (&lt;a&gt;) or &lt;button&gt; elements, depending on the markup. It can sometimes be desireable to silence the default event handlers for these decendant elements. You can try that by passing the <em>prevent_default</em> option.</p>

<h4>Code example:</h4>
<code>
new ActivatedMenu($("ul.menu"), {
  prevent_default: true
});
</code>


<h3>selection_event</h3>
<dl>
  <dt>Type:</dt>
  <dd>String</dd>
  <dt>Default:</dt>
  <dd>undefined</dd>
  <dt>Optional:</dt>
  <dd>Yes</dd>
</dl>
<p>Inside the <em>menuselect</em> event listener already in place on the initial &lt;UL&gt; element, the ActivatedMenu component will trigger a selection event on attached to the <em>$(document)</em> element. This can allow for other separate areas of functionality to listen for such events and act according to their own design without the ActivatedMenu needing to know about them, or them needing to be part of the inner working for any such ActivatedMenu. You simply pass an event label and setup a separate listener, wherever you need it.</p>

<h4>Code example:</h4>
<code>
new ActivatedMenu($("ul.menu"), {
  selection_event: "label-to-identify-menu-selection-event"
});

$(document).on("label-to-identify-menu-selection-event", function(data) {
  console.log("The menu with a selecion was: ", data.menu);
});
</code>

<h4>Event data available</h4>
<p>When the passed selection event is triggered, the ActivatedMenu functionality also makes available certain data that relates to the menu item being selected. Data takes this form:</p>
<code>
{
  activator: &lt;the item that was clicked&gt;, 
  menu: &lt;the original UL element&gt;,
  component: &ltthe actual ActivatedMenu instance&gt;,
  original: {
    element: event.target, // Browser event element
    event: e // Browser event object
  }
</code>
