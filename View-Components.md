# View Component Definition

1. A view component is a reusable piece of erb partial accessed via a view helper included module `UiHelper`.
2. Name of components should end with “_component” eg: `menu_component`
3. Parameters aka props - A component can accept a preset list of parameters or properties.
4. All the parameters should be keyword arguments. (Set sensible defaults for keyword arguments)
5. A component may validate the properties to ensure that the component can render properly.
6. A component may have an associated stimulus controller
7. The stimulus controller should have the same name as that of the view component. eg: `menu_controller.js` for `menu_component`
8. Each defined component will have an html partial
9. Every component should have a root level element with a unique id.
10. The id should match the component name ie: example_component should have an id field `example-component`

## Where to keep the erb partials (code organization)

1. Erb partials can be kept in view/view_components directory
2. Components can be organized into multiple files in that case main erb file/files should be named with the matching component name

eg:

- views
 - view_components
   - button_component
     - _outline_button.html.erb
     - _solid_button.html.erb



## Private sub component

A private sub component name start with “_”, it is meant to be used within a parent component. The purpose of child component is to 
organize a complex component such as `course_select_component` into simpler sub components.

eg: `_course_list_item_component(props…)`





