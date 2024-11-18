## Round Button

Create a `button` that is square all the time, than add `border-radius: 50`; I suggest you go with some `min-width` / `width` or `padding` on it. 
**You don't need to add `height`**;

    button {
      background: red;
      border: 0;
      border-radius: 50%;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 0; 
    }

    button::after {
      content: "";
      display: block;
      padding-bottom: 100%;
    }

    <button>test</button>

[How to create round button with text inside](https://stackoverflow.com/questions/47312456/how-to-create-round-button-with-text-inside)

## Title & Subtitles

You could achieve your desired result by setting the `margin-bottom` for the title and `margin-top` for the subtitle, e.g. in the code below I set both to `0px`:

    ---
    title: "for question"
    subtitle: "is too far away"
    author: "CAWA"
    output: html_document
    ---

    ```{r}
    knitr::opts_chunk$set(echo = TRUE)
    ```

    ```{css}
    h1.title {
      font-size: 38px;
      text-align: center;
      margin-bottom: 0px;
    }
    h3.subtitle {
      font-size: 18px;
      text-align: center;
      margin-top: 0px;
    }
    h4.author {
      font-size: 12px;
      text-align: center;
    }
    ```

[Adjust spacing between title and subtitle of html_document output from Rmarkdown](https://stackoverflow.com/questions/76964448/adjust-spacing-between-title-and-subtitle-of-html-document-output-from-rmarkdown)

## Remove Bold from Headline

The heading looks bold because of its large size. If you have applied bold or want to change behaviour, you can do:

    h1 { font-weight: normal; }

[How can I remove the bold from a headline?](https://stackoverflow.com/questions/8079070/how-can-i-remove-the-bold-from-a-headline)
