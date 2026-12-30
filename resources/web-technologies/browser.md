# HTML forms, CSS and JavaScript

[Web technologies and programming](README.md) · [Core resources](../README.md)

## Essential — separate the three responsibilities

HTML gives content a structure and meaning. CSS controls presentation. JavaScript handles events, changes the document object model (DOM) and can request data after the initial page loads.

**Worked exercise.** A user selects a branch ID. Display the branch name, number of accounts and total from a JSON response. The page should remain usable as a plain GET form if JavaScript is unavailable.

Save this block as `index.html` for the [local programming exercise](server.md).

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Branch report</title>
  <style>
    body { font: 1rem/1.5 sans-serif; max-width: 36rem; margin: 2rem auto; padding: 1rem; }
    input, button { font: inherit; padding: 0.4rem; }
    #result { display: block; margin-top: 1rem; }
    .error { color: #9b2226; }
  </style>
  <script src="/report.js" defer></script>
</head>
<body>
  <main>
    <h1>Branch report</h1>
    <form id="lookup" action="/api/branches" method="get">
      <label for="branch">Branch ID</label>
      <input id="branch" name="id" inputmode="numeric"
             pattern="[1-9][0-9]{0,5}" required>
      <button type="submit">Show report</button>
    </form>
    <output id="result" for="branch" aria-live="polite"></output>
  </main>
</body>
</html>
```

The label's `for` matches the input's `id`. The input's `name` becomes the query key. Without JavaScript, submitting 1 navigates to `/api/branches?id=1`. The result is then displayed as raw JSON. The pattern permits one to six digits with no leading zero. An empty field fails `required`. A numeric keyboard hint alone does not validate input.

## Important — CSS and the DOM

The CSS selector `input` matches elements by type, `.error` matches elements with that class and `#result` targets an ID. Within the same origin, importance and cascade layer, a more specific competing selector typically wins. Equal-specificity declarations are resolved by later source order when other cascade factors are equal.

In the default content-box model, an element with width 200 px, padding 10 px on both sides and borders 2 px on both sides occupies 200 + 20 + 4 = 224 px before margins. With `box-sizing: border-box` the same declared width includes padding and borders. The content then occupies 176 px.

The browser builds a DOM tree from the HTML. The deferred script runs after parsing so the form already exists. Event listeners can handle submission by keyboard or button. Save the next block as `report.js`.

```javascript
const form = document.querySelector("#lookup");
const result = document.querySelector("#result");
const button = form.querySelector("button");
const field = form.elements.namedItem("id");

form.addEventListener("submit", async (event) => {
  event.preventDefault();
  if (button.disabled) return;
  const query = new URLSearchParams(new FormData(form));
  button.disabled = true;
  field.readOnly = true;
  result.className = "";
  result.textContent = "Loading…";
  try {
    const response = await fetch(form.action + "?" + query.toString());
    if (!response.ok) {
      result.className = "error";
      result.textContent = response.status === 404
        ? "Unknown branch." : "Request failed.";
      return;
    }
    const row = await response.json();
    result.textContent =
      row.branch + " — " + row.accounts + " accounts, total " + row.total;
  } catch {
    result.className = "error";
    result.textContent = "Could not read the report.";
  } finally {
    field.readOnly = false;
    button.disabled = false;
  }
});
```

## Trace the event

1. The browser checks form validity before normal submission. The listener cancels navigation, reads the form and constructs the query string.
2. While waiting, the handler prevents duplicate submissions and keeps the ID unchanged. Awaiting a promise lets the browser continue other work.
3. An HTTP 404 still delivers a Response. Check `response.ok` before reading the success representation. Network failure or malformed JSON can instead reach the catch block.
4. Assigning `textContent` writes plain text. The finally block restores the controls even if the error branch returns early.

This is an example of an asynchronous page update, often called AJAX. Despite its historical name, AJAX can use JSON.

## Original written practice

**Question 1.** Predict the displayed text for branch 1, branch 3 and branch 9 with the [practice database](../database-management/sql.md).

**Model answer.** Branch 1 displays `North — 3 accounts, total 1200`. Branch 3 displays `East — 0 accounts, total 0`. Branch 9 displays `Unknown branch.` because the server responds with 404. Testing the total for truthiness would incorrectly treat zero as absence.

**Question 2.** An input has `id="branch"` but no name. The label still works. Why does the server receive no branch ID during ordinary form submission?

**Model answer.** The ID associates the label with the element. Form serialization uses the control's name as the submitted key. Add `name="id"` so the server receives the expected parameter.
