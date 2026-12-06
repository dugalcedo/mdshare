# JavaScript Practice: More DOM, and Objects

Some short lessons, then 3 challenges. Do them in order. Each challenge is a bit bigger than the last one.

Make a new `.html` file for each challenge. Put your `<script>` at the **bottom** of the `<body>`, like in [mustaha6.md](./mustaha6.md).

Every challenge has **hints**. Try without them first. If you're stuck for more than a few minutes, open **Hint 1**. Still stuck? Open the next one. The **Answer** is last. Only open it when you're done, or really stuck.

---

## Lesson 1: Reminder: making and removing elements

You did this in your to-do list. Here it is again.

```html
<ul id="list"></ul>
```

```js
let list = document.querySelector("#list")

let li = document.createElement("li") // 1. make it
li.textContent = "Buy milk"           // 2. fill it
list.append(li)                       // 3. put it on the page
```

Until you `append` it, the `<li>` only exists in your JavaScript. You can't see it.

To take an element off the page:

```js
li.remove()
```

### A button inside a new element

You can put a new element **inside** another new element. This is how you made the delete buttons:

```js
let li = document.createElement("li")
li.textContent = "Buy milk "

let deleteButton = document.createElement("button")
deleteButton.textContent = "Delete"
deleteButton.onclick = function () {
  li.remove()
}

li.append(deleteButton) // the button goes inside the <li>
list.append(li)         // the <li> goes inside the <ul>
```

Every time this code runs, you get a **new** `li` and a **new** `deleteButton`. Each button remembers **its own** `li`, so it deletes the right one.

---

## Lesson 2: Emptying an element

To remove **everything** inside an element:

```js
list.innerHTML = ""
```

That's useful when you want to clear something before you fill it again.

---

## Lesson 3: `return` stops a function early

You know `return` gives a value back. It also **stops the function right there**. Nothing after it runs.

```js
button.onclick = function () {
  let name = nameInput.value

  if (name === "") {
    message.textContent = "Please type your name"
    return // stop here!
  }

  message.textContent = `Hello, ${name}!` // only runs if the name is not empty
}
```

It's the same as an `if/else`, but sometimes easier to read: check for problems at the top, `return` if there's a problem, and the rest of the function is the "everything is fine" part.

---

## Lesson 4: `oninput`

`onclick` runs when you click. `oninput` runs **every time the value of an input changes**: every letter you type, every letter you delete.

```html
<input id="name" />
<p id="preview"></p>
```

```js
let nameInput = document.querySelector("#name")
let preview = document.querySelector("#preview")

nameInput.oninput = function () {
  preview.textContent = nameInput.value
}
```

Try it! The `<p>` copies whatever you type, letter by letter.

It works on `<textarea>` too. A `<textarea>` is like an `<input>`, but it can have many lines.

### Reminder: `.length`

Strings have a `.length`, just like arrays:

```js
let word = "hello"
console.log(word.length) // 5
```

So `nameInput.value.length` is how many characters are in the input.

---

## Lesson 5: `classList` and `disabled`

In mustaha6 you changed styles with `element.style.color = "red"`. When you want to change **many** styles at once, it's easier to write a **class** in CSS, and then add or remove the class with JavaScript.

```html
<style>
  .warning {
    color: red;
    font-weight: bold;
  }
</style>

<p id="message">Hello</p>
```

```js
let message = document.querySelector("#message")

message.classList.add("warning")    // now it's red and bold
message.classList.remove("warning") // back to normal
```

No `.` before the class name here! It's `"warning"`, not `".warning"`. (The `.` is only for selectors, like in `querySelector`.)

### Turning a button off

```js
button.disabled = true  // grey, and you can't click it
button.disabled = false // works again
```

---

## Lesson 6: Objects

An **array** is a list. You find things by their **position**: `fruits[0]`, `fruits[1]`...

An **object** is a group of values with **names** (we call them **keys**). You find things by their **name**.

```js
let item = {
  name: "Milk",
  price: 2,
  inStock: true,
}

console.log(item.name)  // Milk
console.log(item.price) // 2
```

Use a `.` and the name of the key to get a value. You can change values the same way:

```js
item.price = 3
console.log(item.price) // 3
```

### How to write one

- Curly brackets `{ }` around everything.
- `key: value`, with a **colon** `:`, not `=`.
- A **comma** after each one.

```js
let item = {
  name = "Milk"   // ❌ uses = instead of :
  price: 2        // ❌ missing comma on the line above
}

let item = {
  name: "Milk",   // ✅
  price: 2,       // ✅
}
```

### An object can hold an array

```js
let student = {
  name: "Ali",
  grades: [80, 95, 70],
}

console.log(student.grades)    // [80, 95, 70]
console.log(student.grades[1]) // 95
```

Read `student.grades[1]` from left to right: `student` → its `grades` → position `1` → `95`.

### An array of objects

This is very common. A list of things, where each thing has some info:

```js
let people = [
  { name: "Ali", age: 20 },
  { name: "Sara", age: 25 },
  { name: "Omar", age: 31 },
]
```

Read it from left to right, one piece at a time:

| Code | What it is |
| --- | --- |
| `people` | the whole array |
| `people[1]` | the object `{ name: "Sara", age: 25 }` |
| `people[1].name` | `"Sara"` |
| `people.length` | `3` |

And you can loop through it like any array:

```js
for (let i = 0; i < people.length; i++) {
  console.log(`${people[i].name} is ${people[i].age}`)
}
// Ali is 20
// Sara is 25
// Omar is 31
```

### Common mistake: forgetting to pick one

```js
console.log(people.name) // undefined ❌
```

`people` is an **array**. Arrays don't have a `name`. **Objects** inside it do. Pick one first: `people[0].name`.

### Practice: what does it log?

Use this:

```js
let pets = [
  { name: "Rex", type: "dog", toys: ["ball", "bone"] },
  { name: "Tom", type: "cat", toys: ["mouse"] },
]
```

1. `pets[0].name`
2. `pets[1].type`
3. `pets.length`
4. `pets[0].toys[1]`
5. `pets[1].toys.length`
6. `pets.type`

<details>
<summary>Answers</summary>

1. `"Rex"`
2. `"cat"`
3. `2`
4. `"bone"`
5. `1`
6. `undefined` (`pets` is the array, not one pet)

</details>

---

## Lesson 7: Making buttons in a loop

You can use `createElement` inside a loop to make one element for each item in an array:

```html
<div id="buttons"></div>
```

```js
let colors = ["red", "green", "blue"]
let buttonsBox = document.querySelector("#buttons")

for (let i = 0; i < colors.length; i++) {
  let button = document.createElement("button")
  button.textContent = colors[i]

  button.onclick = function () {
    document.body.style.backgroundColor = colors[i]
  }

  buttonsBox.append(button)
}
```

This makes three buttons. Click "green" and the page turns green.

Remember, the `onclick` function doesn't run in the loop. It runs **later**, when you click. But each button still remembers **its own** `i` (the "red" button has `i` = `0`, the "green" button has `i` = `1`...). Same idea as the delete buttons in Lesson 1.

---

## Challenges

---

### Challenge 1: Character counter

Like posting on social media, but with a limit of 100 characters.

Put this in the `<head>`:

```html
<style>
  .too-long {
    color: red;
    font-weight: bold;
  }
</style>
```

And this in the `<body>`:

```html
<textarea id="post" rows="4" cols="40"></textarea>
<p id="counter">0 / 100</p>
<button id="send">Post</button>
```

- Every time you type, the counter updates: `12 / 100`, `13 / 100`...
- If you go **over** 100, the counter gets the `too-long` class, and the `Post` button is disabled.
- If you go back to 100 or less, the class goes away and the button works again.

(Typing 100 characters to test is boring. Change the limit to `10` while you test!)

**Bonus 1:** the button should also be disabled when the textarea is **empty**. (When the page loads too!)

**Bonus 2:** when you click `Post`, add the text to the page as a new `<p>` inside `<div id="posts"></div>`. Then empty the textarea. Does the counter still look right after that?

<details>
<summary>Hint 1</summary>

You need `oninput` on the textarea (Lesson 4). Inside it, use `.value.length` to count the characters.

</details>

<details>
<summary>Hint 2</summary>

Put the limit in a variable, `let limit = 100`. Then you only have to change one place when you test with `10`.

</details>

<details>
<summary>Hint 3</summary>

Inside the `oninput`:

```js
if (/* more than the limit */) {
  // add the class, disable the button
} else {
  // remove the class, enable the button
}
```

</details>

<details>
<summary>Hint for Bonus 2</summary>

When **JavaScript** changes `post.value`, `oninput` does **not** run. Only the user typing makes it run. So the counter doesn't update.

Fix: move everything from inside the `oninput` into a function `updateCounter()`. Then call `updateCounter()` in the `oninput`, **and** after you empty the textarea, **and** once when the page loads.

</details>

<details>
<summary>Answer</summary>

```js
let limit = 100

let post = document.querySelector("#post")
let counter = document.querySelector("#counter")
let sendButton = document.querySelector("#send")

post.oninput = function () {
  let length = post.value.length
  counter.textContent = `${length} / ${limit}`

  if (length > limit) {
    counter.classList.add("too-long")
    sendButton.disabled = true
  } else {
    counter.classList.remove("too-long")
    sendButton.disabled = false
  }
}
```

With both bonuses:

```js
let limit = 100

let post = document.querySelector("#post")
let counter = document.querySelector("#counter")
let sendButton = document.querySelector("#send")
let posts = document.querySelector("#posts")

function updateCounter() {
  let length = post.value.length
  counter.textContent = `${length} / ${limit}`

  if (length > limit) {
    counter.classList.add("too-long")
  } else {
    counter.classList.remove("too-long")
  }

  if (length > limit || length === 0) {
    sendButton.disabled = true
  } else {
    sendButton.disabled = false
  }
}

post.oninput = function () {
  updateCounter()
}

sendButton.onclick = function () {
  let p = document.createElement("p")
  p.textContent = post.value
  posts.append(p)

  post.value = ""
  updateCounter()
}

updateCounter() // so the button starts disabled
```

</details>

---

### Challenge 2: Shopping list

Like your to-do list, but every item has a **price**, and there's a **total** at the bottom.

```html
<input id="item" placeholder="Item" />
<input id="price" type="number" placeholder="Price" />
<button id="add">Add</button>
<p id="error"></p>

<ul id="list"></ul>

<p>Total: <span id="total">0</span></p>
```

- When you click `Add`, a new `<li>` appears, like `Milk - 2`, with a `Delete` button inside it.
- The total goes up by the price.
- Both inputs get emptied, ready for the next item.
- When you click `Delete`, the `<li>` goes away, and the total goes **down** by that item's price.
- If the item name is empty, or the price is `0` or less, don't add anything. Show `Please type an item and a price` in the error `<p>` instead. (And remember to clear the error when it works!)

**Bonus 1:** add a quantity input. `Milk x3 - 6` adds `6` to the total.

**Bonus 2:** add a `Clear all` button that empties the list and sets the total back to `0`. (Lesson 2.)

**Bonus 3:** add `1.10` and then `2.20`. Look at the total. Weird, right? Computers are bad at some decimals. Search for **`toFixed`** and use it to always show 2 decimals.

<details>
<summary>Hint 1</summary>

Which variable has to be remembered between clicks? It goes **outside** the `onclick` (mustaha6, Lesson 4).

</details>

<details>
<summary>Hint 2</summary>

Don't forget: `.value` is always a string. Use `Number()` on the price.

`Number("")` is `0`. So checking `price <= 0` also catches an empty price.

</details>

<details>
<summary>Hint 3</summary>

Use Lesson 3 for the error: check for the problem at the top of the `onclick`, show the error, and `return`.

</details>

<details>
<summary>Hint 4</summary>

Make the delete button **inside** the `Add` button's `onclick`, just like Lesson 1. Then the delete button's `onclick` can use the `li` **and** the `price` from when it was made.

</details>

<details>
<summary>Answer</summary>

```js
let total = 0

let itemInput = document.querySelector("#item")
let priceInput = document.querySelector("#price")
let addButton = document.querySelector("#add")
let error = document.querySelector("#error")
let list = document.querySelector("#list")
let totalText = document.querySelector("#total")

addButton.onclick = function () {
  let name = itemInput.value
  let price = Number(priceInput.value)

  if (name === "" || price <= 0) {
    error.textContent = "Please type an item and a price"
    return
  }
  error.textContent = ""

  let li = document.createElement("li")
  li.textContent = `${name} - ${price} `

  let deleteButton = document.createElement("button")
  deleteButton.textContent = "Delete"
  deleteButton.onclick = function () {
    li.remove()
    total = total - price
    totalText.textContent = total
  }

  li.append(deleteButton)
  list.append(li)

  total = total + price
  totalText.textContent = total

  itemInput.value = ""
  priceInput.value = ""
}
```

`total` is outside because every click needs it. `name`, `price` and `li` are inside because each item has its own.

</details>

---

### Challenge 3: Quiz

A quiz that shows one question at a time.

```html
<h1 id="question"></h1>
<div id="answers"></div>
<p id="feedback"></p>
<button id="next">Next</button>
<p>Score: <span id="score">0</span></p>
```

This one is bigger, so it's split into steps. Make each step work before you start the next one. Use `console.log` a lot!

**Step 1: The questions.** Make an array of at least 3 objects. Each object is one question, like this:

```js
let questions = [
  {
    question: "Which tag makes a link?",
    answers: ["<p>", "<a>", "<link>"],
    correct: 1,
  },
  // ...more questions
]
```

`correct` is the **position** of the right answer in `answers`. Here `answers[1]` is `"<a>"`, so `correct` is `1`.

Write your own questions! Test them:

```js
console.log(questions[0].question)                       // Which tag makes a link?
console.log(questions[0].answers[questions[0].correct])  // <a>
```

**Step 2: Show one question.** Write a function `showQuestion()`. It puts the question text in the `<h1>` and makes one `<button>` for each answer inside `#answers` (Lesson 7). Call it once at the bottom of your script. Clicking the buttons doesn't have to do anything yet.

**Step 3: Check the answer.** When you click an answer button, show `Correct!` or `Wrong! The answer was ...` in `#feedback`. If it's correct, add 1 to the score.

**Step 4: Next question.** When you click `Next`, show the next question. The old answer buttons and the old feedback should go away.

**Step 5: The end.** After the last question, clicking `Next` shows `You got 2 / 3` (with the real numbers) in the `<h1>`, and hides the `Next` button.

**Step 6: Stop cheating!** Right now you can click the right answer 10 times and get 10 points. Fix it: after you answer, clicking more answers should do nothing.

**Bonus 1:** make the right answer's button green, and the wrong one red if you picked it.

**Bonus 2:** a `Play again` button that starts from question 1 with a score of `0`.

<details>
<summary>Hint for Step 2</summary>

You need a variable **outside** the function that remembers which question you're on. Start it at `0`:

```js
let current = 0
```

Then inside `showQuestion()`, get the question object:

```js
let q = questions[current]
```

Now `q.question` is the text, and `q.answers` is the array you loop through.

</details>

<details>
<summary>Hint for Step 3</summary>

Inside the loop, each button's `onclick` knows its own `i` (Lesson 7). The answer is right if `i` is the same as `q.correct`.

To show the right answer when they're wrong: `q.answers[q.correct]`.

</details>

<details>
<summary>Hint for Step 4</summary>

`current++`, then call `showQuestion()` again.

But the old buttons are still there, and the new ones get added after them! At the start of `showQuestion()`, empty `#answers` first (Lesson 2). Empty `#feedback` too.

</details>

<details>
<summary>Hint for Step 5</summary>

After `current++`, check: is `current` the same as `questions.length`? If yes, there are no more questions. (If you have 3 questions, the last one is `questions[2]`, so `current` being `3` means you're done.)

To hide the button: `nextButton.style.display = "none"`.

</details>

<details>
<summary>Hint for Step 6</summary>

Make one more variable outside: `let answered = false`.

- When you click an answer: if `answered` is already `true`, `return` (Lesson 3). If not, set it to `true` and check the answer.
- In `showQuestion()`, set it back to `false`, because it's a new question.

</details>

<details>
<summary>Answer</summary>

```js
let questions = [
  {
    question: "Which tag makes a link?",
    answers: ["<p>", "<a>", "<link>"],
    correct: 1,
  },
  {
    question: "Which symbol is for an id in CSS?",
    answers: ["#", ".", "*"],
    correct: 0,
  },
  {
    question: 'What is "5" + 1?',
    answers: ["6", "error", "51"],
    correct: 2,
  },
]

let current = 0
let score = 0
let answered = false

let questionText = document.querySelector("#question")
let answersBox = document.querySelector("#answers")
let feedback = document.querySelector("#feedback")
let nextButton = document.querySelector("#next")
let scoreText = document.querySelector("#score")

function showQuestion() {
  let q = questions[current]

  questionText.textContent = q.question
  answersBox.innerHTML = ""
  feedback.textContent = ""
  answered = false

  for (let i = 0; i < q.answers.length; i++) {
    let button = document.createElement("button")
    button.textContent = q.answers[i]

    button.onclick = function () {
      if (answered) {
        return
      }
      answered = true

      if (i === q.correct) {
        feedback.textContent = "Correct!"
        score++
        scoreText.textContent = score
      } else {
        feedback.textContent = `Wrong! The answer was ${q.answers[q.correct]}`
      }
    }

    answersBox.append(button)
  }
}

nextButton.onclick = function () {
  current++

  if (current === questions.length) {
    questionText.textContent = `You got ${score} / ${questions.length}`
    answersBox.innerHTML = ""
    feedback.textContent = ""
    nextButton.style.display = "none"
    return
  }

  showQuestion()
}

showQuestion()
```

`current`, `score` and `answered` are outside because they're remembered between clicks. `q` is inside `showQuestion()` because it's a different question every time.

Notice we used `textContent` for the answers, so `"<a>"` shows up as text. With `innerHTML`, the browser would try to make a real `<a>` tag, and you'd see nothing!

</details>
