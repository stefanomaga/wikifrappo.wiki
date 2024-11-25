# REACT

## React App

> Create React App is a command line utility that generates React projects for you. It’s a convenient tool because it also offers commands to build and optimize your project for production. It uses webpack under the covers to build everything.

Create a new project in the `jugtours` directory with `npx`.

    npx create-react-app@5 app

After the app creation process completes, navigate into the `app` directory and install **Bootstrap**, cookie support for React, React Router, and **Reactstrap**.

    cd app
    npm i bootstrap@5 react-cookie@4 react-router-dom@6 reactstrap@9

> You’ll use Bootstrap’s CSS and Reactstrap’s components to make the UI look better, especially on mobile phones. 
> If you’d like to learn more about Reactstrap, see **reactstrap.github.io**. 
> It has extensive documentation on Reactstrap’s various components and their use.

Add Bootstrap’s CSS file as an import in `app/src/index.js`.

    import 'bootstrap/dist/css/bootstrap.min.css';

[Use React and Spring Boot to Build a Simple CRUD App](https://developer.okta.com/blog/2022/06/17/simple-crud-react-and-spring-boot#create-a-react-ui-with-create-react-app)

## React Use 

### Use State

You need to import "useState":

    import React, { useEffect, useState } from "react";

['useState' is not defined no-undef React](https://stackoverflow.com/questions/63705317/usestate-is-not-defined-no-undef-react)

### Use Location

> Trying to use the useLocation hooks introduced in react-router-dom 5.1 but throws an error - Object is not a function .

I have pasted a gist of my code below

> Using
> react - 16.13
> react-router-dom - 5.2.0

**App.js**

    <Router>
      <Switch>
        <Redirect exact from='/' to='/home' />
        <Route id='home' path='/home' component={Home} />

      </Switch>
    </Router>

**Home.js**

    import { useLocation } from 'react-router-dom';

    function Home() {
      const [loc] = useLocation(); // throwing an error here
      console.log('ProductList -> loc', loc);
  
       return <div>Home</div>
    }

[useLocation throwing Object is not a function](https://stackoverflow.com/questions/63424050/uselocation-throwing-object-is-not-a-function)

## Folder Structure

**Intermediate Folder Structure**

> Already from the image above you will notice that this folder structure includes a ton more folders which cover pretty much any file type you can think of in a React project. 
> For the most part with a folder structure like this you should have almost no files in the root of your `src` folder other than things like your `index.js` file.

> The other big change between this folder structure and the simple folder structure is that we now are breaking our project into pages which encapsulate all the logic for specific pages into one single location. 
> This is really useful on larger projects since now your can find all the information related to your pages in one folder instead of having to search across multiple folders and sift through unrelated files to find what you want.

> You will also notice that our tests are now localized to the specific folder/files they are testing. 
> This makes it easier to see which code is tested which in general just makes testing code easier when the tests are located in the same location as the code being tested.

### pages
> The biggest change to this folder structure is the addition of the `pages` folder. 
> This folder should contain one folder for each page in your application. 
> Inside of those page specific folders should be a single root file that is your page (generally `index.js`) alongside all the files that are only applicable to that page. 
> For example in the above image we have a `Login` page which contains the root file `index.js`, a component called `LoginForm`, and a custom hook called `useLogin`. 
> This component and hook are only ever used in the `Login` page so they are stored with this page instead of being stored in the global `hooks` or `components` folders.

> This separation of page specific code from your more general global code is the biggest benefit of this system over the simple folder structure. 
> It is easier to see what your application is doing when all the relevant code is collocated in a single folder.

### components
> Another big change you will notice with this example is that our `components` folder is further broken down into subfolders. 
> These subfolders are really useful since they help keep your components organized into different sections instead of just being one massive blob of components. 
> In our example we have a `ui` folder which contains all our UI components like buttons, modals, cards, etc. 
> We also have a form folder for `form` specific controls like checkboxes, inputs, date pickers, etc.

> You can customize and breakdown this `components` folder however you see fit based on your project needs, but ideally this folder shouldn’t get too large as many of your more complex components will be stored in the `pages` folder.

### hooks
> The final folder that is a repeat from the simple folder structure is the `hooks` folder. 
> This folder is pretty much identical to the previous `hooks` folder, but instead of storing every hook in your application it will only store the global hooks that are used across multiple pages. 
> This is because all page specific hooks are stored in the `pages` folder.

### assets
> The `assets` folder contains all images, css files, font files, etc. for your project. 
> Pretty much anything that isn’t code related will be stored in this folder.

### context
> The `context` folder stores all your React context files that are used across multiple pages. 
> I find on larger projects you will have multiple context you use across your application and having a single folder to store them is really useful. 
> If you are using a different global data store such as Redux you can replace this folder with a more appropriate set of folders for storing Redux files instead.

### data
> The `data` folder is similar to the `assets` folder, but this is for storing our data assets such as JSON files that contain information used in our code (store items, theme information, etc). 
> This folder can also store a file that contains global constant variables. 
> This is useful when you have lots of constants you use across your application, such as environment variables.

### utils
> The final new folder is the `utils` folder. 
> This folder is for storing all utility functions such as formatters. 
> This is a pretty straightforward folder and all the files in this folder should likewise be straightforward. 
> I generally like to only store pure functions in this folder since if a utility function has side effects then it is most likely not just a simple utility function. 
> Obviously there are exceptions to this rule, though. 
> Also, if you are unfamiliar with pure functions check out my **complete pure functions guide**.

### Pros
> The biggest benefit to this new system is that all your files have their own folder. 
> The actual root `src` folder should have almost no files in it.

> Another huge benefit is that your files are now collocated based on the page they are used in. 
> This is good since generally as a project grows it is more and more important to have files that are used together stored together since it makes understanding, writing, and reading code easier as it reduces the amount of global code stored in your general `components`, `hooks`, etc. folders.

### Cons
> The biggest con to this system is that as your application grows even larger your `pages` folder will start to become less and less useful. 
> This is because as your application gets more pages it is more common that a single feature will be used across multiple pages instead of just one. 
> When this happens you need to move the code out of the `pages` folder and into the other folders in your app which lessens the usefulness of your `pages` folder and bloats your other folders.

> For example, if you have a simple todo list application that stores your todo list on just one page then the `pages` folder for your todo page can store all the code for your todos. 
> If you then add a second page that lets your group todos under projects you now have two pages that need to show todo information so you can no longer keep these todo files in your `pages` folder. 
> At a certain size nearly all your code will be shared across multiple pages which is where the advanced folder structure comes in.

[How To Structure React Projects From Beginner To Advanced](https://blog.webdevsimplified.com/2022-07/react-folder-structure/)

## Hamburger Menu

### Parent Folder
You need a parent folder to hold all the components of your project, not just the navigation menu. 
To create one, follow these steps:
1. Locate the `src` folder in the file tree.
2. Create a new folder within the `src` folder and name it `Components`.

### Subfolder
> Within the `Components` folder, create a new subfolder named `NavBar`. This folder will contain all files related to your navigation menu.

### Components
Within the `NavBar` folder, create the following files:
1. **NavBar.css** Create a file named `NavBar.css` that will contain the style rules for the navigation menu.
2. **NavLinks.js** Create a file named `NavLinks.js` and import the `NavBar.css` file into it. For now, this component will be a stateless function component that returns a list of menu items. 
3. **DesktopNavigation.js** Create a new file named DesktopNavigation.js. This file will also be a stateless function component with the following content:
 
     `const DesktopNavigation = () =>{ return() }`

In the return block of this component, add an element to render the text “Logo” to the browser. This will serve as the app’s logo. If you have an image, use the `<img>` tag instead of the `<h2>` tag used below:

     `<h2 className="logo">Logo</h2>`

Render the `NavLinks` component you imported, then wrap everything in a `<nav>` tag with a class name of `DesktopNavigation`. The final code for the `DesktopNavigation` component should look like this:
 
    `const DesktopNavigation = () =>{ return( <nav className="DesktopNavigation"> <h2 className="logo">Logo</h2> <NavLinks /> </nav> ) }`

4. **NavBar.js** Create a new file named `NavBar.js`, then import and render the `DesktopNavigation` component within it as follows:

    `const NavBar = () => { return() }`

### Style 
Before applying style rules to the navigation menu, locate the `index.css` file in the file tree and paste the following code into it:

    /*Index.css*/
    *{
      padding: 0;
      margin: 0;
      box-sizing: border-box;
    }
    /* This ensures that default browser styling doesn't affect your app

Then, copy the code below and paste it into your `NavBar.css` file, or apply your own custom styling.

    /*NavBar.css*/
    nav{
        display: flex;
        align-items: center;
        justify-content: space-evenly;
        background: aqua;
        padding: 30px 50px 30px 50px;
    }
    .NavLinks{
        height: 15vh;
    }
    nav ul{
        display: flex;
        flex-direction: row;
        justify-content: space-evenly;
    }
    nav ul li{
        list-style-type: none;
        display: inline-block;
        padding: 10px 20px;
    }
    nav ul li a{
        text-decoration: none;
        font-weight: bold;
        color: black;
    }
    nav ul li a:hover{
        color: white;
        transition: .3s;
    }
    /*You can style yours differently

> Check your browser to ensure that the specified styles have been applied. 

### Render
In the `NavBar` component, import and render the `MobileNavigation` component as shown below:

    //NavBar.js
    import DesktopNavigation from './DesktopNavigation';
    import MobileNavigation from './MobileNavigation';

    const NavBar = () => {
        return(
            <div>
                <DesktopNavigation />
                <MobileNavigation />
            </div>
        )
    }
    export default NavBar;

> Since `MobileNavigation` and `DesktopNavigation` are identical components, you should now see duplicate navigation menus in the browser.

> Ideally, you should render only one of `DesktopNavigation` or `MobileNavigation` based on the user's screen size, not both at once. You’ll address this issue with CSS in the next step.

### Responsive
Currently, the `MobileNavigation` component is hidden. You want to ensure it is visible on mobile devices while hiding the `DesktopNavigation` component. To achieve this, update the `NavBar.css` file with the following media query:
 
    /*NavBar.css*/
    @media (max-width: 768px){
        .DesktopNavigation{
            display: none;
        }
        .MobileNavigation{
            display: flex;
            align-items: center;
            height: 15vh;
            background-color: red;
        }
        .NavLinks{
           background-color: red; 
        }
    }
    /*the height property within this media query should be equal to the height
     of the NavLinks classname

> Resize your browser to confirm that the media query is active. 
> You can verify this by checking if the background color changes at the specified breakpoint of 768px.

### Hamburger Icon
A hamburger icon is a more conventional way to represent a navigation menu on mobile devices. To implement this functionality using the react-icons package you installed earlier, do the following:

1. Visit the **React Icons** website.
2. Search for "menu" in the search bar.
3. Browse the search results to find a hamburger icon you like.
4. Click on the icon to copy its name to your clipboard.
5. Open your `MobileNavigation` component and import the icon using the following syntax:

     `import {MdOutlineMenu} from 'react-icons/md'`

6. Create a variable named `Hamburger` and embed the imported icon within it. Assign a class name of `HamburgerMenu` to the icon, and specify values for its `size` and `color` as follows:
 
    `const Hamburger = <MdOutlineMenu className="HamburgerMenu" size="30px" color="black"/>`

7. Lastly, render the `Hamburger` variable within the `MobileNavigation` component. 

### Close Icon

Add a "Close" Icon to MobileNavigation
In mobile view, users need an icon to click on to hide the menu items displayed by the hamburger icon. 
To implement this, follow these steps:
1. Revisit the **react-icons** website.
2. Search for the term "close."
3. In the search results, find your preferred icon and click on it to copy its name to your clipboard.
4. Import the icon into your `MobileNavigation` component, just as you did with the hamburger icon:

    `import {MdClose} from 'react-icons/md';`

5. Below the `Hamburger` variable, create a new variable named `Close`.
6. Copy the content of the `Hamburger` variable and paste it into the `Close` variable.
7. Edit the code by replacing **MdOutlineMenu** with **MdClose**. Your code should look like this:

    `const Close = <MdClose className="HamburgerMenu" size="30px" color="black" onClick={() => setclick(!click)} />`

8. In the return block, use a ternary operator to conditionally render either the Hamburger or Close icon based on the state:
 
    `return( <nav className="MobileNavigation"> <h2 className="logo">Logo</h2> { click ? Close : Hamburger} {click && <NavLinks }/>} </nav> )`

For clarity, your **MobileNavigation** component should look like this:
 
    //MobileNavigation.js
    import NavLinks from "./NavLinks";
    import './NavBar.css';
    import {MdOutlineMenu} from 'react-icons/md'
    import { useState } from "react";
    import {MdClose} from 'react-icons/md';

    const MobileNavigation = () =>{
        const [click, setclick] = useState(false);
        const Hamburger = <MdOutlineMenu className="HamburgerMenu"
               size="30px" color="black"
               onClick={() => setclick(!click)} />
        const Close = <MdClose className="HamburgerMenu"
                size="30px" color="black"
               onClick={() => setclick(!click)} />
        return(
            <nav className="MobileNavigation">
                 <h2 className="logo">Logo</h2>
                 { click ? Close : Hamburger}
                 {click && <NavLinks />}
            </nav>
        )
    }
    export default MobileNavigation;

### Tidying Up
The project is almost complete, but there's one issue: the navigation menu doesn't close when you select any of its items. To fix that, follow these steps:
1. In the `MobileNavigation` component, within the `Close` variable, define a function called `closeMenu`. This function will set the state value to `false` when called:

     `const closeMenu = () => setclick(false);`

2. Since the mobile navigation menu will disappear when the state’s value is `false`, you need a way to trigger the `closeMenu` function when a menu item is selected. You can achieve this by passing props to the `NavLinks` component as follows:

     `{click && <NavLinks isClicked={true} closeMenu={closeMenu}/>}`

3. Go to the NavLinks component and receive the props:

     `const NavLinks = ({isClicked, closeMenu}) => { return ( <nav className="NavLinks"> <nav/> )`

4. Then, attach an `onClick` event to each of the list items, passing in both the `isClicked` and `closeMenu` props. 

[How to Build a Hamburger Menu in React](https://kenudeh.hashnode.dev/how-to-build-a-responsive-navigation-menu-with-react)

## Route Link

### Switch

App.js

    import React, {useEffect, useState, Component} from 'react';
    import './App.css';
    import {NewUserInfo} from './components/NewUserInfo';
    import {Login} from './components/Login';
    import {Register} from './components/Register';
    import {Container} from "semantic-ui-react";
    import {BrowserRouter, Route, Switch} from 'react-router-dom';
    import Homepage from './components/Homepage';
    import Tabs from './components/Tabs';
    //import Header from './components/Header';
    import Journal from './components/Journal';
    import Survey from './components/Survey';
    import Profile from './components/Profile';


    function App(){
        return (
          <div>
            <Switch>
              <Route exact path="/" component={Login}/>
              <Route path="/register" component={Register}/>
              <Route path="/homepage" component={Homepage}/>
              <Route path="/profile" component={Profile}/>
            </Switch>
          </div>

        );
    }

    export default App;

[How do I link routes in React with react-router-dom dynamically using button?](https://stackoverflow.com/questions/61965908/how-do-i-link-routes-in-react-with-react-router-dom-dynamically-using-button)

### Switch DEPRECATED

> In React Router version 5 and earlier, the `<Switch>` component **was used to wrap all routes in your React application**. In React Router version 6, the `<Switch>` component **has been deprecated and replaced** with the `<Routes>` component.

> The `<Routes>` component in React Router v6 provides a more declarative and flexible approach to routing compared to the deprecated `<Switch>` component.

> So, if you have recently upgraded to React Router v6 (or a newer version) and are still trying to use the deprecated `<Switch>` component, you will encounter the “‘Switch’ is not exported from ‘react-router-dom'” error.

[How To Fix “Switch is not exported from ‘react-router-dom’ in React” Error](https://kinsta.com/knowledgebase/attempted-import-error-switch-is-not-exported-from-react-router-dom/)

### Routes

> Well the thing was, that I was following a guide for the older react-router-dom;

> In order to fix that, I just read the new docs for react-router-dom@6;

There is no `<Switch>` now, instead you wrap your APP in just like this:

    ReactDOM.render(
      <Router>
        <App />
      </Router>,
      document.getElementById("root")
    ); 

> Then in the App component, you wrap your content in `<Routes>` and for every different path we use `<Route> </Route>` or just `<Route />`, depends on your project.

Theres my example, just to be more clear:

    function App() {
      return (
        <div>
        <MainNavigation/>
          <Routes>
            <Route path="/" element={<AllMeetups />}></Route>
            <Route path="/new-meetups" element={<NewMeetups />}></Route>
            <Route path="/favorites" element={<Favorites />}></Route>
          </Routes>
        </div>
      );
    }

['Routes' is not defined react/jsx-no-undef](https://stackoverflow.com/questions/70183636/routes-is-not-defined-react-jsx-no-undef)

### Underline

I see you're using inline styles. 
`textDecoration: 'none'` is used in child, where in fact it should be used inside `<Link>` as such:

    <Link to="first" style={{ textDecoration: 'none' }}>
      <MenuItem style={{ paddingLeft: 13 }}>Team 1</MenuItem>
    </Link>

> `<Link>` will essentially return a standard `<a>` tag, which is why we apply `textDecoration` rule there.

[How to get rid of underline for Link component of React Router?](https://stackoverflow.com/questions/37669391/how-to-get-rid-of-underline-for-link-component-of-react-router#:~:text=You%20can%20add%20style%3D%7B%7B,color%3A%20)

### Linking Button

Below example can fix all your issues:
* React Router Navigation
* Browser Refresh Issue.
* Browser Back Button Issue.

> Please make sure you have installed `react-router-dom`

> If not installed. Use this command to install `npm i react-router-dom`

**index.js**

    import React from "react";
    import ReactDOM from "react-dom";
    import { BrowserRouter, Route, Switch } from "react-router-dom";

    import Page1 from "./Page1";
    import Page2 from "./Page2";

     const rootElement = document.getElementById("root");
     ReactDOM.render(
       <BrowserRouter>
        <Switch>
         <Route exact path="/" component={Page1} />
         <Route path="/page2" component={Page2} />
       </Switch>
       </BrowserRouter>,
       rootElement
     );

**Page1.js**

    import React from "react";
    import {Link } from "react-router-dom";

     function Page1() {

         return (
           <div>
             <p>
               This is the first page.
               <br />
               Click on the button below.
             </p>
             <Link to="/page2"><button>
               Go to Page 2 
             </button>
             </Link>
           </div>
         );

     }

     export default Page1;

**Page2.js**

    import React from "react";

    function Page2() {

         return (
           <div>
             <p>This is the second page.</p>
           </div>
         );

     }

     export default Page2;

[Linking button to another page](https://stackoverflow.com/questions/44387318/linking-button-to-another-page)

### Background Colour: Active Link

> If activeStyle doesn't work for You, I think that's because You must be in react-router-dom V6.

In V6 I use a little tip :

    const Menu = () => {
        const {pathname} = useLocation();

        return (
            <ul>
                <ul>
                  <Link className={(pathname === '/homepage') ? 'active' : ''} to="/homepage">Dashboard</Link>
                  <Link className={(pathname === '/customers') ? 'active' : ''} to="/customers">Customers</Link>
                  <Link className={(pathname === '/products') ? 'active' : ''} to="/products">Products</Link>
                  <Link className={(pathname === '/orders') ? 'active' : ''} to="/orders">Orders</Link>
                  <Link className={(pathname === '/analytics') ? 'active' : ''} to="/analytics">Analytics</Link>
                  <Link className={(pathname === '/categories') ? 'active' : ''} to="/categories">Categories</Link>
                  <Link className={(pathname === '/discount') ? 'active' : ''} to="/discount">Discount</Link>
                  <Link className={(pathname === '/inventory') ? 'active' : ''} to="/inventory">Inventory</Link>
                  <Link className={(pathname === '/settings') ? 'active' : ''} to="/settings">Settings</Link>
                 </ul>
            </ul>
        )

    }

So, as You can see, I use pathname to get location. 
And in className I use a ternary function to apply active class or not. 
If You also use a class for each Link, you could do :

    className={`menu_item ${(pathname === '/') ? 'active' : ''}`}

> In this case Your Link will have "menu_item" as class and if it's active "menu_item active".

> In the documentation, they use a different way, but I think it's more simple like that.

> Edit: I forgot to point out that in Your css You must use "ul a.active" instead of "ul a:active"

[background colour for active link in ReactJS](https://stackoverflow.com/questions/70958339/background-colour-for-active-link-in-reactjs)

## Font

### Fonts: unplugin

**Install**

    npm i --save-dev unplugin-fonts # pnpm add -D unplugin-fonts

[unplugin-fonts](https://www.npmjs.com/package/unplugin-fonts)

### Size

**Inline Styles and External Stylesheets**
React allows developers to use inline styles, which are written as a js object and passed directly to the style attribute of an element. 
When setting font sizes using inline styles, it's important to assign the size using a 'string value' syntax within the js object. 
Here’s how you can set the font size using inline styles:

    import React from "react";

    function App() {
      const textStyle = {
        fontSize: "16px", // '16px' is a string value assigned to fontSize
      };

      return <div style={textStyle}>Hello, world!</div>;
    }

    export default App;

[The Ultimate Guide To Font Sizes In React: Everything You Need To Know](https://www.dhiwise.com/post/ultimate-guide-to-font-sizes-in-react-all-you-need-to-know)

### non.geist

**Installation**
 
    npm i non.geist

    yarn add non.geist

    pnpm i non.geist

    bun add non.geist

**Usage**
> The default import provides **variable fonts**.

In your entry .js(x) or .ts(x) file, you can import like so:

    import 'non.geist'

    // For Geist Mono
    import 'non.geist/mono'

then,

    body {
      font-family: 'Geist Variable';

      /* For Geist Mono */
      font-family: 'Geist Mono Variable';
    }

or do it in CSS directly

    @import url('non.geist');

    body {
      font-family: 'Geist Variable';
    }
    /* For Geist Mono */

    @import url('non.geist/mono');
    font-family: 'Geist Mono Variable';

Variable fonts all the way, but if you need Geist sans individual weights:

    import 'non.geist/font-faces/Geist-Black.css'
    import 'non.geist/font-faces/Geist-Bold.css'
    import 'non.geist/font-faces/Geist-Light.css'
    import 'non.geist/font-faces/Geist-Medium.css'
    import 'non.geist/font-faces/Geist-Regular.css'
    import 'non.geist/font-faces/Geist-SemiBold.css'
    import 'non.geist/font-faces/Geist-Thin.css'
    import 'non.geist/font-faces/Geist-UltraBlack.css'
    import 'non.geist/font-faces/Geist-UltraLight.css'

For Geist Mono:

    import 'non.geist/font-faces/GeistMono-Black.css'
    import 'non.geist/font-faces/GeistMono-Bold.css'
    import 'non.geist/font-faces/GeistMono-Light.css'
    import 'non.geist/font-faces/GeistMono-Medium.css'
    import 'non.geist/font-faces/GeistMono-Regular.css'
    import 'non.geist/font-faces/GeistMono-SemiBold.css'
    import 'non.geist/font-faces/GeistMono-Thin.css'
    import 'non.geist/font-faces/GeistMono-UltraBlack.css'
    import 'non.geist/font-faces/Geist-MonoUltraLight.css'

`font-family` values for individual weights:

    @import url('non.geist/font-faces/Geist-Bold.css');

    font-family: 'Geist-Bold';
    /* Geist Mono */
    @import url('non.geist/font-faces/GeistMono-Bold.css');

    font-family: 'GeistMono-Bold';

[non.geist](https://www.npmjs.com/package/non.geist)

## React Table

**Base Setup**
> In a situation where you have successfully added all your data to hygraph, or you have your content API ready, we can now fetch these data into our application and store it in a state.

> To fetch our data from Hygraph, we use GraphQL using the **graphql-request library**. 
> We can install this library using the command below in our project directory. 
> Also, we will be using **TanStack** table’s **React library** to build our table. 
> We will need to install this library as well.

    npm i graphql-request  
    npm i @tanstack/react-table

[React Table: A Complete Guide](https://hygraph.com/blog/react-table)

## React Switch Selector

**Installation**
    npm install react-switch-selector --save

or

    yarn add react-switch-selector

**Usage**
SwitchSelector will stretch to fill its parent size (both width and height), so it's required create dedicated div container.

`import SwitchSelector from "react-switch-selector";`

    const options = [
       {
           label: <span>Foo</span>,
           value: {
                foo: true
           },
           selectedBackgroundColor: "#0097e6",
       },
       {
           label: "Bar",
           value: "bar",
           selectedBackgroundColor: "#fbc531"
       }
    ];

    const onChange = (newValue) => {
        console.log(newValue);
    };

    const initialSelectedIndex = options.findIndex(({value}) => value === "bar");

    return (
        <div className="your-required-wrapper" style={{width: 100, height: 30}}>
            <SwitchSelector
                onChange={onChange}
                options={options}
                initialSelectedIndex={initialSelectedIndex}
                backgroundColor={"#353b48"}
                fontColor={"#f5f6fa"}
            />
        </div>
    );

[react-switch-selector](https://www.npmjs.com/package/react-switch-selector)

## ReST

### AXIOS

Axios is a popular JavaScript library for making HTTP requests, and it works great with React. Axios makes it easy to send asynchronous HTTP requests to `REST` **endpoints** and perform CRUD operations (create, read, update and delete), as well as handle the responses.

To use Axios in your React application you first need to install it. You can install Axios by running the following command in your terminal:

    npm install axios

Then, you’ll need to import Axios into your React component to use it, like this:

    import React, { useState, useEffect } from 'react';
    import axios from 'axios';

    function App() {
      const [posts, setPosts] = useState([]);

      useEffect(() => {
        axios.get('https://jsonplaceholder.typicode.com/posts')
          .then(response => {
            setPosts(response.data);
          })
          .catch(error => {
            console.error(error);
          });
      }, []);

      return (
        <ul>
          {posts.map(post => (
            <li key={post.id}>{post.title}</li>
          ))}
        </ul>
      );
    }

    export default App;

[How to Make API Calls in React With Examples](https://builtin.com/software-engineering-perspectives/react-api)

### JSON

**Converting Objects to Strings or Numbers**
One way to fix the error is to convert the object to a string or number before passing it as a child. 
For example:

    export default function App() {
      const message = { text: "Hello world!" };
      return (
        <div>
          {JSON.stringify(message)}
        </div>
      );
    }

In this example, we convert the `message` object to a string using the `JSON.stringify()` method before passing it as a child element. 
This will prevent the “Objects Are Not Valid as a React Child” error from occurring.

[How To Fix the “Objects Are Not Valid as a React Child” Error](https://kinsta.com/knowledgebase/objects-are-not-valid-as-a-react-child/)

### Rendering Arrays

**Rendering Arrays Correctly With the map() Method**
> Another common cause of the error is incorrect usage of arrays in React. 
> If you try to render an array directly as a child element, you will trigger the “Objects Are Not Valid as a React Child” error.

Instead, you should use the `map()` method to convert each item in the array to a valid React child element.

    export default function App() {
        const students = [
            { name: 'John Doe', age: 12 },
            { name: 'Jane Doe', age: 14 },
        ];
        const locale = {
            state: 'Florida',
            country: 'USA',
        };
        return (
            <>
                {students.map((student, index) => (
                    <div key={index}>
                        <span>{student.name}</span>
                        <span>{student.age}</span>
                    </div>
                ))}
                <div>
                    {locale.state}, {locale.country}
                </div>
            </>
        );
    }

In this code, we use the `map()` method to iterate over the `students` array and convert each element into a `div` containing the student’s name and age. We also add a key prop to each child element to optimize rendering performance.

[How To Fix the “Objects Are Not Valid as a React Child” Error](https://kinsta.com/knowledgebase/objects-are-not-valid-as-a-react-child/)

## NPM

### Error [\AppData\Roaming\npm]

[npm ERR! \AppData\Roaming\npm FIX!](https://www.youtube.com/watch?v=6Abui6Js2zc)

### Path Browserify

**Install**
> You usually do not have to install `path-browserify` yourself! 
> If your code runs in Node.js, `path` is built in. 
> If your code runs in the browser, bundlers like **browserify** or **webpack** include the `path-browserify` module by default.

But if none of those apply, with npm do:

    npm install path-browserify

[path-browserify](https://www.npmjs.com/package/path-browserify)

### Namor

**Getting Started**

`$ npm install namor`

    import namor from "namor"

    namor.generate()
    // "sandwich-invent"

    namor.generate({ salt: 5 })
    // "sandwich-invent-s86uo"

    namor.generate({ words: 3, dictionary: "rugged" })
    // "savage-whiskey-stain"

[namor](https://www.npmjs.com/package/namor)

### Material React Table V3

Installation
View the full **Installation Docs**
1. Ensure that you have React 18 or later installed
2. Install Peer Dependencies (Material UI V6)

    `npm install @mui/material @mui/x-date-pickers @mui/icons-material @emotion/react @emotion/styled`

3. Install material-react-table

    `npm install material-react-table`

> `@tanstack/react-table`, `@tanstack/react-virtual`, and `@tanstack/match-sorter-utils` are internal dependencies, so you do NOT need to install them yourself.

[material-react-table](https://www.npmjs.com/package/material-react-table)

### Chackra UI

I'm trying to install `@chakra-ui` and use it with Next, but it doesn't work at all. 
I uninstalled and installed it again and it doesn't work.

I used `npm i @chakra-ui/react @emotion/react@^11 @emotion/styled@^11 framer-motion@^6` didn't show any error on installation, but when I go to use `import {} from '@chakra-ui/react'` it just doesn't work, it says:

> Cannot find module '@chakra-ui/react' or its corresponding type declarations.

[Cannot find module '@chakra-ui/react' or its corresponding type declarations](https://stackoverflow.com/questions/73897836/cannot-find-module-chakra-ui-react-or-its-corresponding-type-declarations)

### Styled Component

You are missing an "s" at the end of `styled-components`

    npm i styled-components

[Module not found: Can't resolve 'styled-component' [closed]](https://stackoverflow.com/questions/54961117/module-not-found-cant-resolve-styled-component)

### Yarn

> Yarn is a tool created by facebook as an efficient alternative for npm. 
> In your case.. it is just informing that Yarn is not installed in your system. 
> It is not the culprit.

The problem lies in `Error occurred during initialization of VM java/lang/NoClassDefFoundError: java/lang/Object Could not install the app on the device` line. 
It looks like an error with the Java installation.

Solution: Go to `C:\Windows\System32` directory and delete `java.exe` (or rename it to something like `java.exe.old`)

> refer this answer for more details **https://stackoverflow.com/a/30577609/5597641**.

> btw you can install Yarn by typing `npm install -g yarn` in your command prompt.

[React Native Error - yarn' is not recognized as an internal or external command](https://stackoverflow.com/questions/43313178/react-native-error-yarn-is-not-recognized-as-an-internal-or-external-command)

### CORS

> Run `npm install cors --save` from the command line in the main project directory to install it and add it to your package.json

> It is possible that the cors module was separated from the main express package a long time ago, and the code you are using was written before that. 
> (Or never was a part of it, to begin with)

[Error: Cannot find module 'cors'](https://stackoverflow.com/questions/47706022/error-cannot-find-module-cors)

## Plugin

### vitejs

> Cannot find module '@vitejs/plugin-react' or its corresponding type

The question itself is hinting what the issue is. 
You need to install '@vitejs/plugin-react'. 
For some reason it doesn't get included when you create a vite project.

If you're using yarn

    yarn add @vitejs/plugin-react

if you're using npm

    npm i -S @vitejs/plugin-react 

[Cannot find module '@vitejs/plugin-react' or its corresponding type](https://stackoverflow.com/questions/71286740/cannot-find-module-vitejs-plugin-react-or-its-corresponding-type)