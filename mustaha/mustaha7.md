# JavaScript Practice: Functions and Buttons

A few short lessons, then 8 challenges. Do them in order.

The challenges come in pairs:

- **JS challenges** (1, 3, 5, 7): just a function and `console.log`, like in [mustaha5.md](./mustaha5.md). No page.
- **DOM challenges** (2, 4, 6, 8): a page with buttons, like in [mustaha6.md](./mustaha6.md). Each one uses the function you just wrote. Copy it into your `<script>`.

Make a new `.html` file for each DOM challenge.

Try every challenge without the hints first. If you're stuck for more than a few minutes, open a hint. Open the **Answer** only when you're done, or really stuck.

---

## Lesson 1: Reminder: the starter page

Put your `<script>` at the **bottom** of the `<body>`, so the elements exist before your code runs.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My page</title>
  </head>
  <body>
    <h1 id="titleText">Hello</h1>
    <button id="changeButton">Change</button>

    <script>
      // your JavaScript here
    </script>
  </body>
</html>
```

---

## Lesson 2: A shortcut: ids are variables

Every element with an `id` automatically gets a variable with the **same name**. You don't need `querySelector`!

```js
changeButton.onclick = function () {
  titleText.textContent = "Goodbye"
}
```

`changeButton` and `titleText` are never made with `let`. The browser makes them for you, from the ids in the HTML above.

Three rules:

**1. No `-` in the id.** JavaScript reads `new-game` as "`new` minus `game`". Use camelCase instead: `newGameButton`.

**2. Don't make your own variable with the same name as an id.**

```html
<input id="guess" />
```

```js
let guess = Number(guess.value) // ❌ error! Which "guess" do you mean?
```

Give the element a different name:

```html
<input id="guessInput" />
```

```js
let guess = Number(guessInput.value) // ✅
```

### Tip: say what the element is

Give your ids a name that says **what kind of element** it is. `plusBtn` (or `plusButton`) is a better id than just `plus`. When you read `plus.onclick` in your JavaScript, you have to go back to the HTML to check what `plus` is. `plusBtn.onclick` tells you right away.

It also fixes rule 2: the element is `guessInput`, so the number can just be `guess`.

All the ids in this file end with what the element **is**: `Input`, `Button`, `Text`.

**3. Some names are already taken by the browser.** For example, `id="name"` doesn't work. Another good reason to use names like `nameInput`.

`querySelector` still works, and you'll see it a lot in real code. The shortcut is just easier for now.

---

## Lesson 3: Reminder: `onclick`

Everything here is from mustaha6.

```html
<input id="numberInput" type="number" />
<button id="doubleButton">Double</button>
<p id="resultText"></p>
```

```js
function double(n) {
  return n * 2
}

let clicks = 0 // outside: remembered between clicks

doubleButton.onclick = function () {
  let n = Number(numberInput.value) // inside: the newest value, every click
  clicks++
  resultText.textContent = `${double(n)} (you clicked ${clicks} times)`
}
```

- `.value` is always a **string**. Use `Number()` for numbers.
- An empty input has the value `""`.
- Need to **remember** something between clicks? Make the variable **outside**.
- Need the **newest** value from an input? Read it **inside**.
- Keep the logic in a normal function that **returns** something. The `onclick` just calls it and puts the answer on the page.

---

## Lesson 4: Reminder: loops

### The normal `for` loop

```js
let fruits = ["apple", "banana", "cherry"]

for (let i = 0; i < fruits.length; i++) {
  console.log(i, fruits[i])
}
// 0 apple
// 1 banana
// 2 cherry
```

Two different things here:

| Code | Name | What it is |
| --- | --- | --- |
| `i` | the **index** | the **position**: `0`, `1`, `2`. Always a number. |
| `fruits[i]` | the **element** | the **thing** at that position: `"apple"`, `"banana"`, `"cherry"` |

### Common mistake: using the index when you want the element

```js
for (let i = 0; i < fruits.length; i++) {
  if (i === "cherry") { // ❌ never true! i is 0, 1 or 2
    console.log("Found it!")
  }
}
```

```js
for (let i = 0; i < fruits.length; i++) {
  if (fruits[i] === "cherry") { // ✅ the element
    console.log("Found it!")
  }
}
```

### `for...of`: when you don't need the index

Most of the time you only care about the **elements**. Then there's a shorter loop:

```js
for (let fruit of fruits) {
  console.log(fruit)
}
// apple
// banana
// cherry
```

No `i`, no `[i]`, no `.length`. `fruit` is the element itself, a new one every time around the loop.

It works on strings too:

```js
for (let letter of "hi") {
  console.log(letter)
}
// h
// i
```

Careful: it's `of`, not `in`. (`for...in` is something else.)

### Which one?

- Only need each element? Use `for...of`.
- Need the position, or need to count (like from `10` down to `1`)? Use the normal `for` loop.

---

## Challenges

---

### Challenge 1 (JS): Celsius to Fahrenheit

Write a function `celsiusToFahrenheit(c)` that **returns** the temperature in Fahrenheit.

The recipe: multiply by `9`, divide by `5`, then add `32`.

```js
console.log(celsiusToFahrenheit(0))   // 32
console.log(celsiusToFahrenheit(100)) // 212
console.log(celsiusToFahrenheit(20))  // 68
console.log(celsiusToFahrenheit(-40)) // -40
```

**Bonus:** write `fahrenheitToCelsius(f)`. The recipe: take away `32`, multiply by `5`, then divide by `9`.

```js
console.log(fahrenheitToCelsius(32))  // 0
console.log(fahrenheitToCelsius(212)) // 100
console.log(fahrenheitToCelsius(50))  // 10
```

<details>
<summary>Hint for the bonus</summary>

`f - 32 * 5 / 9` is wrong! JavaScript does `*` and `/` before `-`, just like in math class. Use `( )` to do the `-` first.

</details>

<details>
<summary>Answer</summary>

```js
function celsiusToFahrenheit(c) {
  return c * 9 / 5 + 32
}

// Bonus
function fahrenheitToCelsius(f) {
  return (f - 32) * 5 / 9
}
```

</details>

---

### Challenge 2 (DOM): Temperature converter

```html
<input id="celsiusInput" type="number" placeholder="Celsius" />
<button id="convertButton">Convert</button>
<p id="resultText"></p>
```

When you click `Convert`, show something like `20°C is 68°F`. Use your `celsiusToFahrenheit` function from Challenge 1.

**Bonus 1:** add another `<p id="adviceText"></p>`. Below `10`°C, show `Wear a jacket!`. Above `25`°C, show `Wear shorts!`. Otherwise, show `Nice weather!`.

**Bonus 2:** add a second input and button that go the other way, Fahrenheit to Celsius.

<details>
<summary>Hint</summary>

Don't forget `Number()`! Try it without and see what happens to `20`.

</details>

<details>
<summary>Answer</summary>

```js
function celsiusToFahrenheit(c) {
  return c * 9 / 5 + 32
}

convertButton.onclick = function () {
  let celsius = Number(celsiusInput.value)
  let fahrenheit = celsiusToFahrenheit(celsius)

  resultText.textContent = `${celsius}°C is ${fahrenheit}°F`
}
```

Bonus 1: add this inside the `onclick`:

```js
if (celsius < 10) {
  adviceText.textContent = "Wear a jacket!"
} else if (celsius > 25) {
  adviceText.textContent = "Wear shorts!"
} else {
  adviceText.textContent = "Nice weather!"
}
```

</details>

---

### Challenge 3 (JS): Count a letter

Write a function `countLetter(word, letter)` that **returns** how many times `letter` is in `word`.

```js
console.log(countLetter("cherry", "r")) // 2
console.log(countLetter("cherry", "c")) // 1
console.log(countLetter("cherry", "z")) // 0
console.log(countLetter("hello", "l"))  // 2
```

**Think about it:** what does `countLetter("Anna", "a")` give you? Why?

<details>
<summary>Hint 1</summary>

You need to look at every letter, but do you need the **index**? If not, use `for...of` (Lesson 4).

</details>

<details>
<summary>Hint 2</summary>

It's the counting pattern: `let count = 0` **before** the loop, `count++` inside an `if`, and `return count` **after** the loop.

</details>

<details>
<summary>Answer</summary>

```js
function countLetter(word, letter) {
  let count = 0

  for (let char of word) {
    if (char === letter) {
      count++
    }
  }

  return count
}
```

A normal `for` loop works too. It's just longer:

```js
for (let i = 0; i < word.length; i++) {
  if (word[i] === letter) {
    count++
  }
}
```

`countLetter("Anna", "a")` gives you `1`, not `2`. `"A"` and `"a"` are **different** letters to JavaScript.

</details>

---

### Challenge 4 (DOM): Letter counter

```html
<input id="wordInput" placeholder="Word" />
<input id="letterInput" placeholder="Letter" />
<button id="countButton">Count</button>
<p id="resultText"></p>
```

When you click `Count`, show something like `There are 3 a's in banana`. Use your `countLetter` function from Challenge 3.

If the word is empty, show `Please type a word` instead.

**Bonus:** make it sound right:

- `0` → `There are no z's in banana`
- `1` → `There is 1 b in banana`
- more → `There are 3 a's in banana`

<details>
<summary>Hint</summary>

Read both inputs **inside** the `onclick`. You want what's in them **now**, not when the page loaded.

</details>

<details>
<summary>Answer</summary>

```js
function countLetter(word, letter) {
  let count = 0

  for (let i = 0; i < word.length; i++) {
    if (word[i] === letter) {
      count++
    }
  }

  return count
}

countButton.onclick = function () {
  let word = wordInput.value
  let letter = letterInput.value

  if (word === "") {
    resultText.textContent = "Please type a word"
  } else {
    let count = countLetter(word, letter)
    resultText.textContent = `There are ${count} ${letter}'s in ${word}`
  }
}
```

Bonus: replace the `else` part with:

```js
let count = countLetter(word, letter)

if (count === 0) {
  resultText.textContent = `There are no ${letter}'s in ${word}`
} else if (count === 1) {
  resultText.textContent = `There is 1 ${letter} in ${word}`
} else {
  resultText.textContent = `There are ${count} ${letter}'s in ${word}`
}
```

</details>

---

### Challenge 5 (JS): Did I win?

Copy your `coinFlip` function from mustaha5 (Challenge 8). It returns `"Heads"` or `"Tails"`.

Now write a function `didWin(call, flip)`. `call` is what the player said, and `flip` is what the coin landed on. Return `true` if they're the same, and `false` if not.

```js
console.log(didWin("Heads", "Heads")) // true
console.log(didWin("Heads", "Tails")) // false
console.log(didWin("Tails", "Tails")) // true
console.log(didWin("Tails", "Heads")) // false
```

Then try it with a real flip. Run it a few times:

```js
let flip = coinFlip()
console.log(flip, didWin("Heads", flip))
```

<details>
<summary>Answer</summary>

```js
function coinFlip() {
  if (Math.random() < 0.5) {
    return "Heads"
  } else {
    return "Tails"
  }
}

function didWin(call, flip) {
  if (call === flip) {
    return true
  } else {
    return false
  }
}
```

A shorter way: `call === flip` is already `true` or `false`, so you can just write:

```js
function didWin(call, flip) {
  return call === flip
}
```

</details>

---

### Challenge 6 (DOM): Coin flip game

```html
<h1 id="flipText">?</h1>
<button id="headsButton">Heads</button>
<button id="tailsButton">Tails</button>
<p id="messageText"></p>
<p>Wins: <span id="winsText">0</span></p>
<p>Losses: <span id="lossesText">0</span></p>
```

- When you click `Heads`, flip the coin and show the result in the `<h1>`.
- Show `You win!` or `You lose!` in the message.
- Count the wins and losses.
- `Tails` does the same thing, but the player called `"Tails"`.

Use `coinFlip` and `didWin` from Challenge 5.

**Bonus 1:** your two `onclick` functions are almost the same. Write a function `play(call)` that does everything, and call it from both buttons.

**Bonus 2:** add a `Reset` button that sets wins and losses back to `0`.

<details>
<summary>Hint 1</summary>

Which variables have to be remembered between clicks? Those go **outside**.

</details>

<details>
<summary>Hint 2</summary>

`didWin` returns `true` or `false`, so you can put it straight into an `if`:

```js
if (didWin("Heads", flip)) {
  // ...
}
```

</details>

<details>
<summary>Answer</summary>

```js
function coinFlip() {
  if (Math.random() < 0.5) {
    return "Heads"
  } else {
    return "Tails"
  }
}

function didWin(call, flip) {
  return call === flip
}

let wins = 0
let losses = 0

headsButton.onclick = function () {
  let flip = coinFlip()
  flipText.textContent = flip

  if (didWin("Heads", flip)) {
    messageText.textContent = "You win!"
    wins++
    winsText.textContent = wins
  } else {
    messageText.textContent = "You lose!"
    losses++
    lossesText.textContent = losses
  }
}

tailsButton.onclick = function () {
  let flip = coinFlip()
  flipText.textContent = flip

  if (didWin("Tails", flip)) {
    messageText.textContent = "You win!"
    wins++
    winsText.textContent = wins
  } else {
    messageText.textContent = "You lose!"
    losses++
    lossesText.textContent = losses
  }
}
```

Bonus 1: the only difference is `"Heads"` or `"Tails"`, so that becomes the parameter:

```js
function play(call) {
  let flip = coinFlip()
  flipText.textContent = flip

  if (didWin(call, flip)) {
    messageText.textContent = "You win!"
    wins++
    winsText.textContent = wins
  } else {
    messageText.textContent = "You lose!"
    losses++
    lossesText.textContent = losses
  }
}

headsButton.onclick = function () {
  play("Heads")
}

tailsButton.onclick = function () {
  play("Tails")
}
```

</details>

---

### Challenge 7 (JS): Tries left

Write a function `triesLeftText(tries)` that **returns** a message:

```js
console.log(triesLeftText(3)) // 3 tries left
console.log(triesLeftText(2)) // 2 tries left
console.log(triesLeftText(1)) // 1 try left
console.log(triesLeftText(0)) // No tries left
```

Look carefully at `1`: it's `try`, not `tries`!

Then test it with a loop that counts **down** from `3` to `0` (mustaha5, Lesson 5). It should log all four messages. There's no array here, just numbers, so you need the normal `for` loop, not `for...of`.

<details>
<summary>Hint</summary>

Check the special cases first (`0` and `1`). Everything else goes in the `else`.

</details>

<details>
<summary>Answer</summary>

```js
function triesLeftText(tries) {
  if (tries === 0) {
    return "No tries left"
  } else if (tries === 1) {
    return "1 try left"
  } else {
    return `${tries} tries left`
  }
}

for (let i = 3; i >= 0; i--) {
  console.log(triesLeftText(i))
}
```

</details>

---

### Challenge 8 (DOM): Guess the number, 3 tries

Like Challenge 5 in mustaha6, but now you only get **3 tries**.

```html
<h1>Guess a number from 1 to 10</h1>
<input id="guessInput" type="number" />
<button id="guessButton">Guess</button>
<p id="hintText"></p>
<p id="triesText">3 tries left</p>
<button id="newGameButton">New game</button>
```

Copy `randomNumber` (mustaha5), `checkGuess` (mustaha6) and `triesLeftText` (Challenge 7).

Do it in steps. Make each step work before you start the next one.

**Step 1:** when the page loads, pick a secret number. When you click `Guess`, show `Too high`, `Too low` or `Correct!`, take away one try, and update `triesText`.

**Step 2:** if you use your last try and you're still wrong, show `Game over! It was 7` (with the real number) instead.

**Step 3:** after you win or lose, clicking `Guess` should only show `Click New game to play again`.

**Step 4:** `New game` picks a new secret number, gives you 3 tries again, and clears the hint and the input.

<details>
<summary>Hint for Step 1</summary>

`secret` and `tries` both go **outside**. Start `tries` at `3`, and use `tries--` on every guess.

</details>

<details>
<summary>Hint for Step 2</summary>

After `tries--`, check: is the answer wrong, **and** is `tries` now `0`?

Save what `checkGuess` returns in a variable, so you can check it:

```js
let result = checkGuess(guess, secret)
```

</details>

<details>
<summary>Hint for Step 3</summary>

Make one more variable outside: `let gameOver = false`. Set it to `true` when the player wins or loses.

At the top of the `onclick`:

```js
if (gameOver) {
  hintText.textContent = "Click New game to play again"
} else {
  // everything from Steps 1 and 2 goes here
}
```

</details>

<details>
<summary>Hint for Step 4</summary>

Every variable from outside has to go back to how it was at the start. Then update the page so it matches.

</details>

<details>
<summary>Answer</summary>

```js
function randomNumber(max) {
  return Math.floor(Math.random() * max) + 1
}

function checkGuess(guess, secret) {
  if (guess > secret) {
    return "Too high"
  } else if (guess < secret) {
    return "Too low"
  } else {
    return "Correct!"
  }
}

function triesLeftText(tries) {
  if (tries === 0) {
    return "No tries left"
  } else if (tries === 1) {
    return "1 try left"
  } else {
    return `${tries} tries left`
  }
}

let secret = randomNumber(10)
let tries = 3
let gameOver = false

guessButton.onclick = function () {
  if (gameOver) {
    hintText.textContent = "Click New game to play again"
  } else {
    let guess = Number(guessInput.value)
    let result = checkGuess(guess, secret)

    tries--
    triesText.textContent = triesLeftText(tries)
    hintText.textContent = result

    if (result === "Correct!") {
      gameOver = true
    } else if (tries === 0) {
      hintText.textContent = `Game over! It was ${secret}`
      gameOver = true
    }
  }
}

newGameButton.onclick = function () {
  secret = randomNumber(10)
  tries = 3
  gameOver = false

  triesText.textContent = triesLeftText(tries)
  hintText.textContent = ""
  guessInput.value = ""
}
```

`secret`, `tries` and `gameOver` are outside because both buttons need them, and they're remembered between clicks. `guess` and `result` are inside because they're new on every click.

</details>
