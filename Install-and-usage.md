# Introduction
The `uicomposition` script is installed in the host (application shell) and is used to load any dependent service component through its host API. These components then configure themselves using the component API to form a complete solution.

## Install through Bower
`bower install uicomposition`

## Host usage
Before your `</body>` tag ... 

    <script src="bower_components/uicomposition/uicomposition.js"></script>
    <script defer>
      window.uicomposition.host.registerComponent({params});
    </script>

### Parameters
#### `serviceComponent` (string)
A service and component name, e.g. `"person/find-person"`

#### `src` (uri string)
The target service's component source on its remote server, e.g. `"http://person-service.mycompany.com"`

#### `targetElementId` (element id string)
The element in the host that the component should bind its activation to. Usually a button or a link.

#### `responseElementId` (element id string)
Element in which the component are allowed to inject its (response) UI, if any.

#### events
An object literal with events to listen to from this service component, e.g.

    { 
      "person-selected": function(eventArgs) { console.log('User found Person with Id: ' + eventArgs.personId); }, 
      "cancelled": function(eventArgs) { console.log('User cancelled'); }
    }

## Component usage
Components are executed in their host's runtime and can therefore presume to have the component API available to them. However, executing in their host's runtime also means that they need to wrap their functionality in an Immediately-Invoked Function Expression (IIFE): `(function() { /* component code here */ })();`

Following the person example above, here is a sample component configuration:

First, we get a reference to our own component instance:

    var self = window.uicomposition.component('person/find-person');

Then, we register our /start-up/ or /activation/ function - i.e. the function that is called when the user is interacting with the trigger element in the host (by clicking on it). This function can also be called programmatically from the host, using the `activateServiceComponent` API.

    self.attachEventHandler(function (anyArgsPassedThrough_activateServiceComponent) { /* do stuff when activated */ });

Complete code listing:

    (function() {
      var self = window.uicomposition.component('person/find-person');

      self.attachEventHandler(function () {
        var childWindow = window.open(
          'http://person-service.mycompany.com/find-person', 
          'childWindow', 
          'width=500, height=300, top=' + (event.screenY - 100) + ', left=' + (event.screenX - 70));

        window.addEventListener('message', function (event) {
          self.callback(event.data);
          if (event.data[0] === 'accept') {
            childWindow.close();
          }
        });
      });
    })();

In this example, the component opts to open a window to its home (remote host), which I have found is the most common and useful scenario to date. After opening a child window, it listens to `postMessage` from its service application, using `window.addEventListener('message', callback)`. The service application is free to use any client and server side frameworks to complete its task and will only communicate back to its component (and through it, the host environment) via

    window.opener.postMessage(['event-name', eventArguments], '*');

Example

    window.opener.postMessage(['person-selected', {
      personId: internalPersonObject._Id, 
      presentation: internalPersonObject.firstName + ' ' + internalPersonObject.lastName
    }], '*');

Note that the service owns both its application and its component, it controls both how arguments are marshalled from the host to the application, and from the application to the host.