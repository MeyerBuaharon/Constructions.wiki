The shared module encapsulate all code shared between multiple modules that is not specific to the to domain of any of them. It can contain utilities, services, types and even components. It should not contain business logic. Examples of what goes into the common module:

* Generic dialog framework/components
* Common styling and theming.
* Error handling and reporting utilities.
* Reusable function constructs.

In general, most of the code in the common module can later be extracted to a separate npm package(s) and be useful outside of the project. With time, we might do just that.

Examples to the commonly used components (e.g. dialogs) and services (e.g. common error parsing and handling)


***

### Special case for shared module access

The items in the shared modules are used very frequently and from a lot of places.

Also, it tends to grow and change rapidly. 

In many projects we tend to relax the [rules of engagement](Modules) for items inside the shared module directory. 

We either add and index in the secondary level (components, utils, services, store) or even leave it completely free of index files, such that all items can be accesses directly.

