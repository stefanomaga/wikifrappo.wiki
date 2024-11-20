# TAG 

### Img

How to insert an image:

    <img src="img_girl.jpg" alt="Girl in a jacket" width="500" height="600">

[HTML img Tag](https://www.w3schools.com/tags/tag_img.asp)

### Button

A clickable button is marked up as follows:

    <button type="button">Click Me!</button>

[HTML button Tag](https://www.w3schools.com/tags/tag_button.asp)

### Input

An HTML form with three input fields; two text fields and one submit button:

    <form action="/action_page.php">
      <label for="fname">First name:</label>
      <input type="text" id="fname" name="fname"><br><br>
      <label for="lname">Last name:</label>
      <input type="text" id="lname" name="lname"><br><br>
      <input type="submit" value="Submit">
    </form>

[HTML input Tag](https://www.w3schools.com/tags/tag_input.asp)

### Paragraph

A paragraph is marked up as follows:

    <p>This is some text in a paragraph.</p>

[HTML p Tag](https://www.w3schools.com/tags/tag_p.asp)

### Page Title & Page Subtitles

**h1 Tag – HTML Page Title**
> The H1 tag is used to determine the **title** of the page. 
> Conceptually there are 6 levels of titles, h1 being the highest of all, that is, it should be used to indicate the most important text of the page.

**Example:**

    <h1> Title of the text of your page </ h1>

**Considerations**

* The default behavior of H1 is bold and font size xx
* Each page should have only one h1 tag, since it presupposes that each page has a single title
* Because it is a text tag, it supports CSS formatting of font, text block, background, box model, positioning, border, and layout properties.
* It should be placed at the beginning of the text. It does not make sense to use this tag in the middle of the text
* You can use the **H1 tag** Checker By Sitechecker to ensure correct markup.

**h2 to h6 Tags – Page Subtitles**
> The tag h2 to h6 complements the list of tags used for titles. 
> As these tags are sorted by levels it is correct to state that h2 should be used in a text more important than the h3 text and so on.

> It is not necessary to make use of all 6 levels, except when the text is classified in many sections, thus requiring a very rigid documentation. 
> Usually h1, h2 and h3 are used for most texts found on the web.

**Example:**

    <h2> Level 2 text title </ h2>
    <h3> Text title level 3 </ h3>
    <h2> Text title level 4 </ h2>
    <h5> Text title level 5 </ h5>
    <h6> Text title level 6 </ h6>

**Considerations**

* The standard behavior of tags h2 to h6 is bold and the size of the font varies by level, with h2 being larger and h6 being smaller
* These tags can be used more than once on the page, but without excess
* Because it is a text tag, it supports CSS formatting of font, text block, background, box model, positioning, border, and layout properties.
* It makes no sense to use h3 without using h2, conceptually we will only use h3 after using h1 and h2.

[Titles, Subtitles and Paragraphs: HTML h1 Tags and P](https://nestify.io/blog/titles-subtitles-paragraphs-html-h1-tags-p/)

### Strong

Define important text in a document:

    <strong>This text is important!</strong>

[HTML strong Tag](https://www.w3schools.com/tags/tag_strong.asp)

### Table

**Approach 1: Table with Hardcoded values**
Using HTML tables along with the hardcoded data we will simply used the HTML table elements which are `<table>`, `<tr>`, `<th>`, and <td> elements.

Example: We will see how to create a table using the hardcoded values using **HTML tables**.  

    // Filename - App.js
    import './App.css';

    function App() {
    return (
    <div className="App">
        <table>
            <tr>
                <th>Name</th>
                <th>Age</th>
                <th>Gender</th>
            </tr>
            <tr>
                <td>Anom</td>
                <td>19</td>
                <td>Male</td>
            </tr>
            <tr>
                <td>Megha</td>
                <td>19</td>
                <td>Female</td>
            </tr>
            <tr>
                <td>Subham</td>
                <td>25</td>
                <td>Male</td>
            </tr>
        </table>
    </div>
    );
    }

    export default App;

[How to create a table in ReactJS ?](https://www.geeksforgeeks.org/how-to-create-a-table-in-reactjs/)

# ASCII

## Space (%20)
> The 20 in hexadecimal numbering system is 32 in decimal. 
> 32 is the character code for a space. 
> The % is the marker to indicate the use of hexadecimal.

[How did "%20" become to mean a space in a URL?](https://www.quora.com/How-did-20-become-to-mean-a-space-in-a-URL#:~:text=A%20space%20is%20assigned%20number,20and%20services.html.))

# STYLE

## Padding

The better approach uses Shredder's css rule: padding: 0 15px 0 15px only instead of inline css, define a css rule that applies to all tds. Do This by using a style tag in your page:

    <style type="text/css">
      td {
        padding: 0 15px;
      }
    </style>

or give the table a class like "paddingBetweenCols" and in the site css use

    .paddingBetweenCols td {
      padding: 0 15px;
    }

> The site css approach defines a central rule that can be reused by all pages.

> If your doing to use the site css approach, it would be best to define a class like above and apply the padding to the class...unless you want all td's on the entire site to have the same rule applied.

[HTML table needs spacing between columns, not rows](https://stackoverflow.com/questions/11800975/html-table-needs-spacing-between-columns-not-rows)