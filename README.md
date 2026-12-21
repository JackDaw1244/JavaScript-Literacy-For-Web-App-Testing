# JavaScript Literacy for DevTools

A practical reading-first guide for anyone who wants to become comfortable with browser DevTools. No JavaScript development experience is assumed. All examples are small, self-contained, ordinary JavaScript programs using synthetic data. You will read code, make predictions, pause it, inspect runtime values and explain what happened. You do not need to build a website.

## Start here: run your first debugger exercise

You only need a browser and this README. Each lesson contains a complete, runnable JavaScript example with a built-in pause point. You do not need to create any files, install software, write HTML, or find an existing application's source code.

### Firefox (recommended for this walkthrough)

1. Open a new tab and type `about:blank` into the address bar. Use this empty tab, not a signed-in website.
2. Press **F12** and open the **Debugger** tab.
3. Under **Breakpoints**, make sure **Pause on debugger statement** is checked and breakpoints are not globally disabled.
4. Switch to the **Console** tab. Use the editor-mode toggle beside the input field (or press **Ctrl+B** on Windows/Linux, **Cmd+B** on macOS with the Console focused) to open a multi-line JavaScript editor.
5. Read the complete example below, then copy it into that editor. Use **Run**, or **Ctrl+Enter** (Windows/Linux) / **Cmd+Return** (macOS). Only run code you understand. If the browser prevents pasting, type the small example yourself rather than bypassing its paste protection.
6. Firefox will pause when execution reaches `debugger;`. If the Debugger panel does not open automatically, select it. The source shown may have a generated filename; that's normal for code entered through the Console.
7. In the Debugger, use **Esc** to open a split Console. This is where you can inspect variables while paused. Use **Resume** (the play button) to finish the exercise.

```javascript
function greet(name) {
  const message = "Hello, " + name;
  debugger; // Pause here.
  return message;
}

console.log(greet("Reader"));
```

**What you should see:**

- The debugger is paused inside `greet`.
- The Call Stack contains a frame named `greet`.
- Scopes contains `name` and `message`.
- In the split Console, enter `name` (then Enter). It returns `"Reader"`.
- Enter `message`. It returns `"Hello, Reader"`.
- Click Resume. The returned message appears in the Console log.

If that works, you are ready for Lesson 1.

### Chrome and Edge

Open `about:blank`, then DevTools → Sources → Snippets. Create a new snippet, paste the entire example, and run it using the Run button. The built-in `debugger;` statement pauses execution as long as breakpoints are active. A snippet can also be opened in the source editor to set regular line breakpoints before running. Alternatively, run these small examples through the blank tab's Console.

### Why there is a debugger statement in every lesson

A line containing `debugger;` is an explicit request to pause execution. It is not a vulnerability or a special browser command. The browser runs the JavaScript normally until it reaches that statement. All the examples include their own pause points so you don't have to search for the relevant source file.

After a pause, **Step over** advances through the function. Depending on where a browser highlights a pause, you may need a first step to reach the next statement, then another step to execute that statement. Always look at the currently highlighted line before inspecting a variable.

For each lesson, use a fresh blank tab (or reload the blank tab) before running the next complete block. Read it, predict a result, run it, inspect the pause, step through the code, and explain what happened.

### If something goes wrong

| Symptom | What to do |
|---|---|
| Code runs without pausing | Confirm the Debugger is open, debugger-statement pauses are enabled, and breakpoints are active. Run the whole block again. |
| The Console editor contains the whole script, not a variable input | Switch to the Debugger while paused, then open the split Console with Esc in Firefox. |
| A variable is unavailable | Confirm execution is actually paused, select the correct Call Stack frame, then check whether the assignment has completed. |
| The page seems frozen | The debugger is probably paused. Click Resume. |

All data in this guide is fictional. Both asynchronous examples use embedded data URLs rather than contacting an external service.

## Debugger mental model

| Panel / control | Meaning |
|---|---|
| Source editor | The code you are viewing |
| Call Stack | Which active function calls led to the pause |
| Scopes | Bindings visible in the selected frame |
| Console | Evaluate expressions in the selected paused frame |
| Step over | Execute the current statement without entering nested calls where possible |
| Step into | Enter the next called function where possible |
| Step out | Continue until the current function returns or another pause occurs |
| Resume | Continue until another breakpoint or completion |

## Lessons

### 1. Objects, arrays and property access

**Goal:** Read structured data without getting lost in nested objects.

An object groups named properties. An array is an ordered list (indexes begin at zero). Dot notation reads a named property; brackets accept a key or index. A missing property normally yields undefined. Optional chaining (?.) stops if the object to its left is null or undefined.

```javascript
function readCatalog() {
  const catalog = {
    owner: { name: "Morgan", region: "West" },
    items: [
      { id: 101, title: "Notebook", available: true },
      { id: 102, title: "Pencil", available: false }
    ]
  };
  const first = catalog.items[0];
  debugger; // Pause here.
  const title = first.title;
  const optional = catalog.owner.contact?.email;
  return { title, optional, count: catalog.items.length };
}

console.log(readCatalog());
```

**Follow along in DevTools**

1. Run the entire example. It pauses immediately after `first` is assigned.
2. In Scopes, expand `catalog` and `first`. Think of `catalog` as a container with two properties: `owner` and `items`. The array's index 0 contains the Notebook object.
3. In the paused Console, enter `first`. Then enter `first.title`. The second expression returns `"Notebook"`.
4. Try inspecting `title` before executing its assignment. It is uninitialized; a ReferenceError is expected if evaluated at that point.
5. Step over until the highlight moves past the `const title` assignment. Enter `title` again; now it returns `"Notebook"`. Resume to finish.

**What this teaches:** The key distinction is that `first.title` is an existing property of an object, while `title` is a new variable that receives that property. The final result is an object containing title, optional (undefined), and count (2).

**Predict before running:**

1. What is first.id?
2. What is catalog.items[1].title?
3. What is optional after its assignment? Why?

<details>
<summary>Show answers</summary>

1. 101.
2. Pencil.
3. undefined; the optional chain stops because contact is missing.

</details>

### 2. Functions, parameters and return values

**Goal:** Read how values are supplied to and returned from a function.

A parameter is a name in the function definition. An argument is a value supplied when invoking it. return exits the current function and hands a value back to its caller. A function without an explicit returned value returns undefined.

```javascript
function formatLabel(name, count = 1) {
  debugger; // Pause here.
  const label = name + " (" + count + ")";
  return label;
}

function prepareLabel() {
  const name = "Notebook";
  const quantity = 3;
  const display = formatLabel(name, quantity);
  return { display, fallback: formatLabel("Pencil") };
}

console.log(prepareLabel());
```

**Follow along in DevTools**

1. Run the block. The first pause is inside `formatLabel`. Inspect `name` and `count`; they are `"Notebook"` and `3`.
2. Step over the label assignment. Inspect `label`; it is now `"Notebook (3)"`.
3. Select `prepareLabel` in Call Stack. Inspect its `name` and `quantity`. Its `display` is not initialized until the function call returns.
4. Return to the top frame, then use Step out (or Resume). The second invocation pauses with `count` equal to `1`. Resume again.

**What this teaches:** Arguments go into a function and the return value comes back. The same function may run multiple times with different inputs.

**Predict before running:**

1. Which values become the parameters name and count on the first call?
2. What value is returned to display?
3. Why does the second call use 1?

<details>
<summary>Show answers</summary>

1. Notebook and 3.
2. Notebook (3).
3. The default parameter is used when count is omitted or undefined.

</details>

### 3. Scope, let, const and initialization

**Goal:** Know why a variable may be missing or uninitialized.

Scope determines where a binding is accessible. let and const are block-scoped; a lexical binding cannot be read before initialization (the temporal dead zone). const prevents reassignment of the binding, not changes to an object's properties. undefined is a value, not the same thing as an inaccessible variable.

```javascript
function examineScope() {
  let status = "outer";
  let note;
  {
    const status = "inner";
    const details = { count: 2 };
    debugger; // Pause here.
    details.count += 1;
    note = status + ": " + details.count;
  }
  const summary = status + " / " + note;
  return summary;
}

console.log(examineScope());
```

**Follow along in DevTools**

1. Run the block. The pause occurs inside the inner block.
2. Inspect `status`, `details.count`, and `note`. Expected: `"inner"`, `2`, and `undefined`.
3. Step over the increment and inspect `details.count` again. It is now 3.
4. Step over until the summary assignment. The outer `status` is now visible, and `details` is out of scope. Resume.

**What this teaches:** An inaccessible variable is not the same as a variable whose value is undefined. Scope and execution timing both matter.

**Predict before running:**

1. Which status is visible inside the block?
2. What is note before its assignment?
3. What does the function return? Can details be read after the block?

<details>
<summary>Show answers</summary>

1. inner; the inner binding shadows the outer binding.
2. undefined; it has been declared and initialized without a supplied value.
3. outer / inner: 3. No, details is block-scoped.

</details>

### 4. Call stack and stepping

**Goal:** Understand the difference between a caller and the function it invokes.

The call stack shows active function calls, generally newest first. Selecting a stack frame changes the context you inspect, not the executing instruction. Step into enters a call when possible; step over runs it without entering; step out continues until the current frame returns (or another pause occurs).

```javascript
function roundPrice(amount) {
  debugger; // Pause here.
  const rounded = Math.round(amount * 100) / 100;
  return rounded;
}

function calculateSubtotal(price, qty) {
  const amount = price * qty;
  return roundPrice(amount);
}

function summarizeOrder() {
  const unitPrice = 4.125;
  const quantity = 2;
  const subtotal = calculateSubtotal(unitPrice, quantity);
  return { subtotal, quantity };
}

console.log(summarizeOrder());
```

**Follow along in DevTools**

1. Run the block. Find the active `roundPrice` frame in the Call Stack.
2. In that frame, inspect `amount`. It is 8.25.
3. Click the `calculateSubtotal` frame and inspect `price` and `qty`. Click `summarizeOrder` and inspect `unitPrice` and `quantity`.
4. Return to `roundPrice`, Step over the assignment, then Step out to its caller. Resume to see the final subtotal.

**What this teaches:** Clicking stack frames changes the context you inspect, not the instruction executing. The top frame is normally the most recent function call.

**Predict before running:**

1. List the three lesson functions on the stack, newest first.
2. Which frame contains unitPrice?
3. What does subtotal become after the call?

<details>
<summary>Show answers</summary>

1. roundPrice, calculateSubtotal, summarizeOrder.
2. summarizeOrder.
3. 8.25.

</details>

### 5. Conditions and short-circuit evaluation

**Goal:** Read the decisions code makes and predict which branch runs.

if executes a branch only when its condition is truthy. === compares without coercion. && stops on a falsy left operand; || stops on a truthy left operand. ?? falls back only for null or undefined. A ternary chooses one of two expressions.

```javascript
function chooseMessage(item) {
  const label = item.title ?? "Untitled";
  debugger; // Pause here.
  if (item.available && item.quantity > 0) {
    return label + ": ready";
  }
  return label + ": waiting";
}

function checkStock() {
  const item = { title: "Notebook", available: true, quantity: 0 };
  const message = chooseMessage(item);
  return { message, emptyLabel: "" || "Fallback", zeroCount: 0 ?? 5 };
}

console.log(checkStock());
```

**Follow along in DevTools**

1. Run and inspect `item` at the pause.
2. Evaluate `item.available`, `item.quantity > 0`, and the complete condition `item.available && item.quantity > 0` individually. The results are true, false, and false.
3. Step over until you reach a return statement. Predict the message before resuming.
4. Resume and compare the result with your prediction.

**What this teaches:** A true flag does not guarantee a branch will run: all required conditions must be satisfied.

**Predict before running:**

1. Which return executes, and why?
2. Why is emptyLabel Fallback?
3. Why is zeroCount 0 rather than 5?

<details>
<summary>Show answers</summary>

1. The waiting branch; quantity > 0 is false.
2. The empty string is falsy, so || evaluates its right operand.
3. 0 is not null or undefined; ?? keeps it.

</details>

### 6. Arrow functions, destructuring and array transformations

**Goal:** Recognize compact code commonly found in JavaScript bundles.

Arrow functions are a concise function syntax. An expression body returns implicitly; braces require an explicit return. Destructuring pulls properties into named bindings. map builds a new array; filter selects entries; find returns the first match or undefined. Spread copies enumerable own properties into a new object (shallow copy).

```javascript
function transformItems() {
  const items = [
    { id: 101, name: "Notebook", active: true },
    { id: 102, name: "Pencil", active: false }
  ];
  const visible = items.filter(item => item.active);
  debugger; // Pause here.
  const names = visible.map(({ name }) => name);
  const { id, name: title } = visible[0];
  const copy = { ...visible[0], name: "Journal" };
  return { names, id, title, copy, original: items[0] };
}

console.log(transformItems());
```

**Follow along in DevTools**

1. Run and inspect `items` and `visible`. The original array has two objects; the filtered array has one.
2. Step over the map assignment and inspect `names`. It contains just `"Notebook"`.
3. Step over the destructuring assignment. Inspect `id` and `title`.
4. Step over the spread assignment. Compare `copy.name` and `items[0].name` before resuming.

**What this teaches:** Map transforms data, filter selects data, and destructuring extracts values. Reading these operations is much more useful here than memorizing framework syntax.

**Predict before running:**

1. What does names contain?
2. Where does title come from?
3. Does creating copy change items[0].name?

<details>
<summary>Show answers</summary>

1. ["Notebook"].
2. The name property of visible[0] is renamed to the local binding title.
3. No; the spread creates a new object with an overridden name. Nested references would still be shared.

</details>

### 7. Promises, async/await and response timing

**Goal:** Understand why a response variable might be inaccessible when a request starts.

An async function returns a Promise. await suspends that function until the awaited value settles, allowing other work to proceed. Calling fetch returns a Promise for a Response; reading its JSON body is another asynchronous operation. A rejected promise can be handled with try/catch. The request here uses a data URL with synthetic JSON, not an external server.

```javascript
async function readDemoResponse() {
  const fixture = { data: { title: "Notebook", count: 2 } };
  const url = "data:application/json," +
    encodeURIComponent(JSON.stringify(fixture));
  debugger; // Pause 1: before fetch.
  const response = await fetch(url);
  debugger; // Pause 2: after fetch.
  const body = await response.json();
  debugger; // Pause 3: after parsing.
  const title = body.data.title;
  return { title, status: response.status, count: body.data.count };
}

readDemoResponse().then(result => console.log(result));
```

**Follow along in DevTools**

1. Run the block. At pause 1, inspect `fixture` and `url`. `response` has not been assigned yet.
2. Resume to pause 2. Inspect `response.status` (200). The response exists, but `body` has not been initialized.
3. Resume to pause 3. Inspect `body` and `body.data.title`. You can now access the parsed object and its title.
4. Resume to finish. Asynchronous code can be suspended and resumed; the checkpoints make the difference visible.

**What this teaches:** The first await waits for a Response object; the second waits for its parsed body. A variable cannot be read before its assignment finishes.

**Predict before running:**

1. Is response initialized before fetch completes?
2. What is the difference between response and body?
3. When can title be inspected?

<details>
<summary>Show answers</summary>

1. No; the const assignment has not finished.
2. response is a Response object with status and methods; body is the parsed JSON data.
3. After its assignment finishes.

</details>

### 8. Closures and application state

**Goal:** Recognize why variables can remain available after the outer function returns.

A closure is a function plus access to its lexical environment. A returned function can keep access to bindings from the function that created it. Each call to the outer function can create independent state.

```javascript
function createCounter(start) {
  let count = start;
  return function increment() {
    debugger; // Pause here.
    count += 1;
    return count;
  };
}

function observeState() {
  const next = createCounter(10);
  const first = next();
  const second = next();
  const other = createCounter(0);
  return { first, second, other: other() };
}

console.log(observeState());
```

**Follow along in DevTools**

1. Run the block. At the first pause, inspect `count` in the enclosing scope. It is 10.
2. Step over the increment and inspect `count` again; it is 11.
3. Resume to the second invocation. Its count is still 11 before the increment, even though the outer function already returned.
4. Resume to the third invocation. It starts at 0 because it belongs to a different closure. Resume to finish.

**What this teaches:** A closure can preserve state between calls. Different calls to the outer function can create independent state.

**Predict before running:**

1. Where does count originate?
2. What are first and second?
3. What value comes from other(), and why?

<details>
<summary>Show answers</summary>

1. The lexical environment of createCounter.
2. 11 and 12.
3. 1, because the second createCounter call creates a separate count binding.

</details>

### 9. Events, DOM and rendering

**Goal:** Connect an ordinary button interaction with JavaScript execution and DOM changes.

An event listener registers a callback to run when an event occurs. `event.target` is the original event target; `event.currentTarget` is the element whose listener is executing. DOM writes such as `textContent` update the page. The document represents the live DOM, not necessarily the original HTML response.

This example creates a button and output element in your blank tab. You do not need to write any HTML.

```javascript
const button = document.createElement("button");
button.textContent = "Render message";

const output = document.createElement("p");
output.textContent = "Waiting for a click";
document.body.append(button, output);

function renderMessage(target, message) {
  debugger; // Pause here.
  target.textContent = message;
}

function handleDemoRender(event) {
  const message = "Hello from " + event.currentTarget.textContent;
  renderMessage(output, message);
}

button.addEventListener("click", handleDemoRender);
```

**Follow along in DevTools**

1. Run the block. It adds a button and a paragraph to the blank page. There is no pause yet because the callback has not run.
2. Click the newly created **Render message** button on the page. The debugger pauses inside `renderMessage`.
3. Inspect `message` and `target.textContent`. The message is ready, but the paragraph still says Waiting for a click.
4. Select the `handleDemoRender` caller to inspect `event`, then return to the top frame.
5. Step over the DOM assignment, inspect `target.textContent` again, and resume. The paragraph changes.

**What this teaches:** Registering an event listener does not execute it. The callback runs when the event occurs.

**Predict before running:**

1. What is target?
2. What triggers handleDemoRender?
3. What changes when the assignment executes?

<details>
<summary>Show answers</summary>

1. The paragraph element created by the example.
2. The button's click event, through the registered event listener.
3. The paragraph's text content becomes Hello from Render message.

</details>

### 10. Reading minified JavaScript

**Goal:** Translate unfamiliar compact syntax without treating variable names as clues.

Minification shortens names and removes whitespace. Pretty-print helps with formatting, not original naming. Identify inputs, outputs, and each expression's effect. !0 means true; !1 means false; void 0 means undefined; ?. is optional chaining; ?? is a nullish fallback.

```javascript
function compactDemo(e){
  debugger; // Pause here.
  const t=e?.name??"Guest",n=!!e?.active;return{label:t,active:n,ready:!0,missing:void 0}}

function readCompact() {
  return compactDemo({ name: "Morgan", active: 0 });
}

console.log(readCompact());
```

**Follow along in DevTools**

1. Run the block. At the pause inside `compactDemo`, inspect `e.name` and `e.active`.
2. Before proceeding, translate the compact syntax: `?.`, `??`, `!!`, `!0`, and `void 0`.
3. Resume and compare the output with what you predicted. If needed, pretty-print the source in your debugger and read it again.

**What this teaches:** Minified names carry little meaning. Determine a variable's role from its value and the operations applied to it.

**Predict before running:**

1. What do t and n mean?
2. What will ready and missing contain?
3. What is the returned label and active state?

<details>
<summary>Show answers</summary>

1. t holds a name or Guest; n converts active to a boolean.
2. true and undefined.
3. Morgan and false.

</details>

### 11. Capstone: trace a small application

**Goal:** Independently connect a request, parsed data, transformation, condition and UI rendering.

This local catalog uses the same building blocks as the previous lessons. Predict its flow before running it. Do not rely on the names of the functions alone: confirm your understanding in the debugger.

```javascript
function renderCatalog(message) {
  const target = document.createElement("p");
  debugger; // Pause 2: before rendering.
  target.textContent = message;
  document.body.append(target);
  return target.textContent;
}

function pickAvailable(records) {
  return records.filter(record => record.available);
}

function formatCatalog(records) {
  const selected = pickAvailable(records);
  const names = selected.map(record => record.title);
  return names.length ? names.join(", ") : "Nothing available";
}

async function openCatalog() {
  const payload = { records: [
    { title: "Notebook", available: true },
    { title: "Pencil", available: false },
    { title: "Ruler", available: true }
  ] };
  const url = "data:application/json," +
    encodeURIComponent(JSON.stringify(payload));
  const reply = await fetch(url);
  const parsed = await reply.json();
  debugger; // Pause 1: parsed data.
  const summary = formatCatalog(parsed.records);
  return renderCatalog(summary);
}

openCatalog().then(result => console.log(result));
```

**Follow along in DevTools**

1. Run the complete block. At the first pause, inspect `parsed.records`. Describe where the array came from.
2. Use Step into on the `formatCatalog` call to enter the next function. Step over the filter call and inspect `selected` and `names` after their respective assignments.
3. Resume to the second pause inside `renderCatalog`. Inspect `message` and `target.textContent` before the DOM assignment. Step over the assignment, then resume to append the paragraph to the blank page.
4. Repeat using your own regular source breakpoints, rather than relying on the two built-in pause statements.

**What this teaches:** You have traced asynchronous data into object transformations, a function return, and a DOM update.

**Predict before running:**

1. Which statement would you break on to inspect the parsed response?
2. What stack frames are visible inside pickAvailable?
3. What data is removed by filter?
4. What exactly appears in the output?
5. How would you prove which line actually changes the DOM?

<details>
<summary>Show answers</summary>

1. Choose a statement after parsed is initialized, for example const summary = formatCatalog(parsed.records).
2. pickAvailable and formatCatalog, with openCatalog as the async caller where the debugger exposes that frame.
3. Pencil is excluded because available is false.
4. Notebook, Ruler.
5. Pause inside renderCatalog on the textContent assignment, step over, and observe target before and after. Continue to document.body.append(target) to see the element appear in the live DOM.

</details>

## Your first regular line breakpoint

You have been using `debugger;` to guarantee a predictable starting point. Now practice setting a breakpoint using the browser itself.

1. Run Lesson 1 again in a fresh blank tab. Wait for the built-in pause.
2. In the debugger's source pane, find the next executable line, `const title = first.title;`.
3. Click its line number in the gutter. A breakpoint marker should appear. This is a browser-managed breakpoint, not a change to the JavaScript.
4. Click Resume. Execution stops again on that line, before the assignment executes.
5. Step over and inspect `title`. Resume to finish. Remove the breakpoint by clicking its marker again.

To practice repeated runs with stable source locations in Chrome or Edge, create a snippet, set a breakpoint on an executable line, remove the `debugger;` statements from your own snippet, and rerun it. In Firefox, Console-evaluated scripts may have generated source names or change identity between runs; re-entering the code may require placing the breakpoint again.

When you can identify the right line without a supplied pause point, you have learned the underlying debugger skill rather than just following the tutorial.

## Syntax reference

| Expression | Read it as |
|---|---|
| `const x = obj.name` | Create a binding from a property |
| `obj[key]` | Properties with a computed key |
| `arr[0]` | First array entry |
| `a === b` | Strict equality |
| `a !== b` | Strict inequality |
| `a && b` | Evaluate b only when a is truthy |
| `a \|\| b` | Use a if truthy; otherwise b |
| `a ?? b` | Use b only when a is null or undefined |
| `obj?.name` | Read name only if obj is non-nullish |
| `!0 / !1` | true / false |
| `!!x` | Convert to boolean |
| `void 0` | undefined |
| `x => x.id` | Arrow function returning x.id |
| `const {id} = obj` | Extract id |
| `{...obj}` | Shallow object copy |
| `await promise` | Wait in the current async function |
| `Object.keys(obj)` | Own enumerable string-keyed property names |
| `console.table(array)` | Tabular view of ordinary records |

## Troubleshooting

| Symptom | What to check |
|---|---|
| Breakpoint never hits | Confirm it is enabled, on executable code in the correct source, and the action actually calls that function. Try the first executable line of the function. Remove unrelated breakpoints. |
| Variable is not defined | Check that execution is paused and the selected Call Stack frame contains the binding. |
| Cannot access before initialization | The assignment has not completed. Set a breakpoint on a later statement, or step over the assignment. |
| Value is undefined | The binding exists but its value is undefined. A missing property, omitted argument, or uninitialized var can produce this value. |
| Too many pauses | Disable broad event or URL breakpoints, remove old breakpoints, and use a single specific source breakpoint. |
| Async step seems to jump | await suspends the current function; other tasks can run. Place a second breakpoint after await to observe the resumed function. |
| Source looks unfamiliar | Search by meaningful string or statement, inspect the function, use pretty-print if appropriate, and focus on first-party code in a local or authorized environment. |

## Graduation checklist

- [ ] Explain an unfamiliar function before running it.
- [ ] Identify a function’s parameters and return value.
- [ ] Select the right stack frame and inspect its variables.
- [ ] Predict the result of a branch and verify it with a breakpoint.
- [ ] Distinguish an uninitialized binding from undefined.
- [ ] Inspect variables on both sides of an awaited operation.
- [ ] Trace a data transformation into a DOM update.
- [ ] Complete the capstone without relying on hints.

You have finished the guide when you can read unfamiliar JavaScript, predict where execution will go, and verify your interpretation using the debugger. Revisit the capstone until you can complete it without the suggested breakpoint locations.

## Further reading

- [Firefox Web Console: JavaScript input interpreter](https://source.firefox.dev/docs/devtools-user/web_console/the_command_line_interpreter/index.html) — running multi-line examples.
- [Firefox Debugger: stepping through code](https://source.firefox.dev/docs/devtools-user/debugger/how_to/step_through_code/index.html) — stepping controls and the split Console.
- [Chrome DevTools: JavaScript snippets](https://developer.chrome.com/docs/devtools/javascript/snippets) — creating and running reusable snippets.
