# JavaScript Literacy for DevTools

A practical reading-first guide for anyone who wants to become comfortable with browser DevTools. No JavaScript development experience is assumed. All examples are small, self-contained, ordinary JavaScript programs using synthetic data. You will read code, make predictions, pause it, inspect runtime values and explain what happened. You do not need to build a website.

## How to use this guide

This README is the entire course. You do not need a companion website, an HTML file, a server, npm, or a JavaScript course. Each lesson contains a complete JavaScript example with an invocation at the end.

### Practice in a blank browser tab

1. Open a new `about:blank` tab in Firefox, Chrome, or Edge. Use only this empty tab for the examples; do not paste code into the console of a signed-in website.
2. Open DevTools (usually F12) and select Console. Also locate Debugger in Firefox or Sources in Chrome/Edge.
3. Read the example and predict the result before executing it.
4. Copy the full code block into the Console. Read the code first and only execute code you understand; do not bypass browser paste-protection prompts.
5. To pause inside a function, insert a standalone `debugger;` immediately before the target statement in your copy. Run the block. With DevTools open and debugger-statement pauses enabled, execution should pause there.
6. Inspect the Call Stack and Scopes, choose the relevant frame, and use the debugger toolbar to step through the remaining statements. Use Resume to finish the example.
7. Open a fresh blank tab for each lesson or reload the blank page to discard the previous lesson's state.

If your browser provides a Snippets editor (Chrome/Edge: Sources → Snippets), you can save and run the code there instead, placing normal line breakpoints in the snippet. Browser implementations differ, so the `debugger;` approach is the simplest portable starting point. Use the toolbar tooltips for keyboard shortcuts.

For example:

```javascript
function greet(name) {
  const message = "Hello, " + name;
  debugger; // Pause after message has been initialized.
  return message;
}

console.log(greet("Reader"));
```

At the pause, find `name` and `message` in Scopes. Select the `greet` frame and inspect them in the Console. Resume to see the result.

**Practice routine:** Read → predict → pause → inspect → step → explain. Spend 10–20 minutes per lesson. The goal is to explain execution, not memorize syntax.

All examples use fictional local data. The two asynchronous examples fetch an embedded data URL rather than contacting an external service.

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
  const title = first.title;
  const optional = catalog.owner.contact?.email;
  return { title, optional, count: catalog.items.length };
}

console.log(readCatalog());
```

**Debugger target:** `const title = first.title;`

**Practice:** Set a breakpoint on the target line. Execute the code block, inspect catalog and first in Scopes, then step over. Evaluate title in the console after the assignment.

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

**Debugger target:** `const label = name +`

**Practice:** Break inside formatLabel. Observe parameters in Scopes. Step out and inspect display once the caller's assignment finishes. Resume to observe the second invocation.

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
    details.count += 1;
    note = status + ": " + details.count;
  }
  const summary = status + " / " + note;
  return summary;
}

console.log(examineScope());
```

**Debugger target:** `details.count += 1;`

**Practice:** Break on the target line. Inspect Block and Function scopes. Step over and notice the object mutation. Step to the return and try to locate details in Scopes; it is no longer in scope.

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

**Debugger target:** `const rounded = Math.round`

**Practice:** Break inside roundPrice. Select each of the three frames and inspect its variables. Return to the top frame before stepping out. Repeat with a breakpoint at const subtotal and compare step over with step into.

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

**Debugger target:** `if (item.available && item.quantity > 0)`

**Practice:** Put breakpoints on both return lines. Predict which triggers when you execute the code block. Try a conditional breakpoint in the local example on the if line with item.quantity === 0, then remove it.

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
  const names = visible.map(({ name }) => name);
  const { id, name: title } = visible[0];
  const copy = { ...visible[0], name: "Journal" };
  return { names, id, title, copy, original: items[0] };
}

console.log(transformItems());
```

**Debugger target:** `const names = visible.map`

**Practice:** Break on the target line, inspect visible, step over and inspect names. Then inspect title, copy and original once their assignments finish.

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
  const response = await fetch(url);
  const body = await response.json();
  const title = body.data.title;
  return { title, status: response.status, count: body.data.count };
}

readDemoResponse().then(result => console.log(result));
```

**Debugger target:** `const body = await response.json();`

**Practice:** Set a breakpoint (or insert a debugger statement) immediately before each of the const response and const body statements. Compare Scopes before and after the awaited fetch. Step over JSON parsing and inspect body. If your browser supports pausing on fetch for data URLs, try a URL breakpoint containing data:application/json; otherwise use the source breakpoints. No server is required.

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

**Debugger target:** `count += 1;`

**Practice:** Break inside increment. Inspect the enclosing scope that holds count. Step over the increment and compare the value on the next call.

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
  target.textContent = message;
}

function handleDemoRender(event) {
  const message = "Hello from " + event.currentTarget.textContent;
  renderMessage(output, message);
}

button.addEventListener("click", handleDemoRender);
```

**Debugger target:** `target.textContent = message;`

**Practice:** Insert `debugger;` immediately before the target assignment, execute the block, and click the button on the blank page. Inspect `target` and `message`. Select the calling frame to inspect `event`, then return to the top frame and step over the assignment. Alternatively, inspect the output element and set a DOM mutation breakpoint on subtree changes if available.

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
function compactDemo(e){const t=e?.name??"Guest",n=!!e?.active;return{label:t,active:n,ready:!0,missing:void 0}}

function readCompact() {
  return compactDemo({ name: "Morgan", active: 0 });
}

console.log(readCompact());
```

**Debugger target:** `function compactDemo(e)`

**Practice:** Place a breakpoint on the compact function line, or insert `debugger;` just inside its opening brace and execute the code block, inspect e, then step through available column locations if your debugger offers them. Explain the function in plain English before revealing the answers.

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
  const summary = formatCatalog(parsed.records);
  return renderCatalog(summary);
}

openCatalog().then(result => console.log(result));
```

**Debugger target:** `Choose your own breakpoint.`

**Practice:** Choose your own breakpoints. Trace the response after await, select caller frames, inspect records and selected at the right time, then observe renderCatalog. Repeat without instructions until you can explain the whole flow.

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
