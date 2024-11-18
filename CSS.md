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