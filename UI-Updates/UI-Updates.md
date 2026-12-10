# Updates to the Design of TopoSearch

## 1. General Overall

- [ ] I want to move toward better UI practices, so I would like to replace current buttons and menus with icons instead.

## 2. Lowest hanging fruit

- [x] Change and update the following:
    ```css
    header {
      width: fit-content;
      position: absolute !important;
      top: 10px !important;
      left: 0;
      right: 0;
      margin: auto;
      border-radius: 0.75rem;
    }
    ```

- [x] Remove `<footer class="flex flex-wrap items-baseline justify-between gap-x-6 gap-y-1 pb-2 text-xs text-stone-500">`, we will add these details back in later somewhere.

- [x] Update the map:
    ```css
    div#map {
      border: 8px solid black;
      border-radius: 20px;
    }
    ```

- [x] `.map-shell` remove `rounded-xl shadow-sm ring-1 ring-stone-300` completely.

- [x] Update header to the following (remove classes in the html tag if it requires it to be removed):
  ```css
  header {
      background: black !important;
      top: 0px !important;
      border: none !important;
  }
  header h1 {
    color: white;
  }
  header img {
    filter: invert(1);
  }
  header p.hidden.truncate.text-xs.text-stone-500.sm\:block {
    color: #ffffffa6;
  }
  ```
- [x] replace p.hidden.truncate.text-xs.text-stone-500.sm\:block text with "Adventure Racing Tool"

- [x] make button#focus-sheet display:none for now. I want to move it somewhere else later on.

- [x] Update the follow styling (remove classes in the html tag if it requires it to be removed):

  ```css
  span#quota-pill {
    background: white;
    border: none !important;
    outline: none !important;
    box-shadow: none !important;
    height: 2.5rem;
  }
  ```

  - [x] change text <span id="quota-pill-text">Download Quota Left: 10 of 10</span>

  - [x] Update the follow styling (remove classes in the html tag if it requires it to be removed):
  ```css
  button#user-menu-button {
    background: white;
    box-shadow: none !important;
  }
  span#user-initials {
    background: black;
  }
  ```

  - [x] Separate Map Settings, WayFinder and Prints & Downloads into their own <section>