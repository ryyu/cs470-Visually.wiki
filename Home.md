# Creating New Pages

All pages are displayed with the header bar at the top. To create a new page, do the following:

1. Create a new .js file in the src/pages folder for everything that will be displayed in the content of the page.
2. In the new .js file, export a new component class or object from it.
3. Open the src/App.js file. At the top of the file, import the new .js file that you created.
4. Inside the content <div>, create a new <Route>. The path attribute is what the end of the url should look like in order for the content to be displayed. For example, if the website's url is example.com and the path is "/tickets/buy", the content in the Route would only be displayed when the user is at "localhost:3000/tickets/buy".
5. In the route, the component is what was imported in step 3. The name of the variable should go in curly braces.

### Example Route Element

`<Route exact path="/login" component={Login}/>`


