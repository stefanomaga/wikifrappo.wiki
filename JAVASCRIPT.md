# REACT

## Close Icon (Mobile Navigation)

Add a "Close" Icon to MobileNavigation
> In mobile view, users need an icon to click on to hide the menu items displayed by the hamburger icon. 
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

[How to Build a Hamburger Menu in React](https://kenudeh.hashnode.dev/how-to-build-a-responsive-navigation-menu-with-react)
