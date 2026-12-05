# CIT331 Web Technologies – Lab 5 Notes
Project: Marks Tracker  
Student: Abdul Rafey  
Roll No.: 24L-0043

---

 Predictions (Task 1)

| Line | My prediction | Actual |
|---|---|---|
| C1 | 101 | 101 |
| C2 | 102 | 102 |
| C3 | 1 | 1 |
| C4 | true | true |
| C5 | false | false |
| Order of D1 to D5 | D1, D2, D3, D5, D4 | D1, D2, D3, D5, D4 |

Why did other() start at 1?

Each call of `makeCounter()` creates a separate private count variable. The `nextId` counter starts at 100, while `other` starts at the default value 0.

 Hoisting

Actual output:
```text
50
Uncaught ReferenceError: Cannot access 'isPass' before initialization
```

Explanation:

A function declaration can be called before its definition because it is hoisted. An arrow function stored in a `const` variable cannot be accessed before initialization.

Section A – Functions

- A1: `percent(42, 50)` = 84
- A2: `letter(84)` = B
- A3: `isPass(49)` = false

 Section B – Default and Rest Parameters

- B1: CIT331 Quiz
- B2: CIT331 Midterm
- B3: CIT331 Lab (late, bonus)
- B4: 60

The `...notes` rest parameter collects all remaining arguments into an array.

 Section C – Closures

- C1: 101
- C2: 102
- C3: 1
- C4: true
- C5: false

 Section D – Callbacks and Timers

Actual execution order:

1. D1: round 0
2. D2: round 1
3. D3: round 2
4. D5: this runs first
5. D4: this runs later

`setTimeout()` runs its callback later, so D5 appears before D4.

---

 Objects and JSON (Task 2)

 1. G2 and G3 look similar. Why did only G3 change the original object?

G2 uses the spread operator `{...record}` to create a separate object. Changing the copy does not change the original. G3 assigns the same object to another variable, so both variables refer to the same object.

 2. Why is F2 undefined, and how would you fix it?

F2 is undefined because an arrow function does not have its own `this`. It uses `this` from its surrounding scope. Fix it by using a normal method:

```javascript
read() {
  return this.label;
}
```

 3. When is ?? better than ||?

`??` is better when zero, false, or an empty string are valid values. It only uses the default when the value is `null` or `undefined`.

 4. Which error name did JSON.parse produce for single-quoted text?

It produced a `SyntaxError` because valid JSON requires double quotes around property names and string values.

 5. How do JSON.stringify and JSON.parse solve localStorage's text-only limitation?

`JSON.stringify()` converts an object or array into a JSON string for storage. `JSON.parse()` converts the saved JSON string back into JavaScript data.

 this

The `this` keyword refers to the object that calls the method. A normal object method can use `this` to access its object's properties. Arrow functions do not create their own `this`.

 Section E – Objects

- E1: CIT331
- E2: The obtained value changes to 9, the date is added, and tags are deleted.
- E3: Quiz
- E4: false

 Section F – Methods and this

- F1: 85
- F2: undefined

 Section G – Destructuring and Spread

- G1: CIT331 9 none
- G2: 9 vs 10
- G3: 1

 Section H – Optional Chaining and Nullish Coalescing

- H1: Lab 2
- H2: undefined
- H3: default
- H4: 0

 Section I – JSON

- I1: JSON string of the record
- I2: CIT331
- I3: SyntaxError
- I4 tea: 120
- I4 coffee: 250

---

Arrays (Task 3)

 Section K – map

- K0 records: 12
- K1 percentages: `[80,85,84,80,60,62,45,54,40,90,60,90]`
- K2 first three labels: `["CIT331 Quiz","CIT331 Lab","CIT331 Assignment"]`

`map()` creates a new array by transforming every item.

 Section L – filter

- L1 failing count: 2
- L2 failing labels: `["CSC210 Lab","MTH101 Quiz"]`
- L3 CIT331 count: 4
- L4 after removing id 4: 11

`filter()` returns a new array containing only the items that match a condition.

 Section M – reduce

- M1 obtained / possible: 239 / 340
- M2 weighted percentage: 70
- M3 best record: MTH101 Assignment 90%

`reduce()` combines array values into one result.

 Section N – find, findIndex, some and every

- N1 first Lab: `{"id":2,"course":"CIT331","type":"Lab","obtained":17,"total":20,"date":"2026-09-28"}`
- N2 find missing: undefined
- N3 index of id 7: 6
- N4 any below 50%: true
- N5 all have a date: true
- N6 all above 50%: false

Section O – sort

- O1 top three: `["MTH101 Assignment 90%","MTH101 Quiz 90%","CIT331 Lab 85%"]`
- O2 earliest: 2026-09-21
- O3 original first id still: 1
- O4 default sort of numbers: `[1,10,100,9]`
- O5 numeric sort: `[1,9,10,100]`

Why use [...records]?

It creates a copy of the original array. Sorting the copy does not change the original array.

Why is default sort different?

Default `sort()` compares values as strings. A numeric comparison function is needed for correct number sorting.

 Section P – Chaining

- P1 CIT331 average: 82
- P2 quiz marks obtained: 27

Chaining allows multiple array methods to be used one after another.
 Section Q – Grouping and unique values

- Q CIT331: 4 records, average 82%
- Q CSC210: 4 records, average 55%
- Q MTH101: 4 records, average 70%
- Q4 unique courses: `["CIT331","CSC210","MTH101"]`

`Set` stores unique values and removes duplicates.

 Four Array Challenges

- R1 total marks obtained in all Lab records: 26
- R2 Midterm records with 60% or more: `["CIT331 Midterm 80%","MTH101 Midterm 60%"]`
- R3 average percentage of all Quiz records: 68
- R4 id of the record with the lowest percentage: 9

---

 Tracker Page (Task 4)

The Marks Tracker uses an array of objects to store assessment records.

- `render()` displays records on the page.
- `map()` and `Set` help generate unique course options.
- `filter()` displays records for the selected course.
- `sort()` changes the order of displayed records.
- `textContent` safely displays text.
- `summarise()` calculates the summary statistics.

The tracker displays the total records, average percentage, best result and passed records.

---

Validation (Task 5)

 Course validation

A course code must contain 3 or 4 letters followed by 3 digits, such as CIT331.

 Total marks validation

Total marks must be a whole number from 1 to 200.

 Obtained marks validation

Obtained marks must be zero or more and cannot exceed total marks.

 Date validation

The date cannot be empty or in the future.

 Cross-field validation

The obtained marks are compared with total marks. If obtained marks are greater than total marks, an error is displayed.

 Console test results

```text
rules.course("cit331")
""

rules.course("CIT3315")
"Use a course code like CIT331 (3 or 4 letters, then 3 digits)."

rules.total("0")
"Total marks must be a whole number from 1 to 200."

validateRecord({
  course: "CIT331",
  type: "Quiz",
  obtained: "12",
  total: "10",
  date: "2026-01-01"
})
{obtained: "Marks obtained cannot be more than the total."}
```

 Why do regex anchors matter?

The `^` anchor checks the beginning of the string, and `$` checks the end. Together they ensure the entire course code matches the required pattern. Without these anchors, an invalid value like `123CIT331` may be accepted.

 novalidate

The `novalidate` attribute disables the browser's built-in form validation so that our JavaScript validation can display its own error messages.

 FormData

`new FormData(form)` collects the form values, and `Object.fromEntries()` converts them into a normal JavaScript object.

---

Storage (Task 6)

 localStorage

`localStorage` stores data in the browser even after the page is refreshed.

 JSON.stringify()

Converts JavaScript objects and arrays into JSON strings before saving them.

 JSON.parse()

Converts JSON strings back into JavaScript objects and arrays.

 try...catch

`try...catch` handles errors without stopping the entire application.

saveRecords()

Saves the records array into localStorage.

 loadRecords()

Loads saved records from localStorage and checks whether they are valid.

parseImport()

Checks imported JSON data and verifies that every record is valid before importing.

Export and Import

- Export JSON downloads the records as a JSON file.
- Import JSON reads and validates a JSON file.
- Reset sample loads the original sample records.
- Clear all removes all records.

Remove record

The `filter()` method removes a record by keeping all records whose IDs do not match the selected ID.

 Safe DOM updates

`textContent` is safer for displaying user input because it treats the input as text rather than HTML.

---

 Bug log (Task 7)

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | Function returned undefined | Arrow function did not return a value | Add `return` or use an expression body |
| 2 | Numbers sorted incorrectly | Default sort compares values as strings | Use `(a, b) => a - b` |
| 3 | Exactly 50 did not pass | Incorrect comparison operator | Use `>= 50` |
| 4 | Last array item was missing | Incorrect array index or length | Use the correct index and array length |
| 5 | Empty array caused an error | reduce had no initial value | Provide an initial accumulator value |
| 6 | Condition gave incorrect result | Used assignment instead of comparison | Use `===` |
| 7 | Result was undefined | Used forEach instead of map | Use map to return a new array |
| 8 | Changing copy changed original | Both variables referred to the same object | Use spread or JSON copying |
| 9 | Invalid JSON crashed the operation | JSON.parse was not handled | Use try...catch |
| 10 | Invalid course code was accepted | Regex anchors were missing | Use `^` and `$` |

 Debug result

All ten bugs were fixed.

Final test result: 10 of 10 tests pass.

---
 Final Project Summary

The Marks Tracker is a JavaScript application that allows users to:

- Add assessment records.
- Calculate percentages and grades.
- View summary statistics.
- Filter records by course.
- Sort records.
- Validate user input.
- Save data in localStorage.
- Remove records.
- Export and import JSON files.

The project uses HTML, CSS and JavaScript and is published through GitHub Pages.
