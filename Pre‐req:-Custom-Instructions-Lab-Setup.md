Below is a **clean prerequisite lab** that sets up the **exact starting repository** your main lab assumes—nothing Copilot-specific yet, just a deliberately *messy but runnable* React repo.

This is designed so participants **create the files locally**, understand what exists, and then flow directly into your **Repository-Specific Custom Instructions** lab without friction.

---

# Prerequisite Lab: Create the Baseline React Repository (Local Setup)

## Lab Goal

Create a **minimal React repository** that:

* Runs successfully
* Contains intentionally *non-ideal* code
* Has **no Copilot repository instructions**
* Serves as the baseline for Copilot behavior comparison

This repo will later be “shaped” using `.github/copilot-instructions.md`.

---

## Repo You Will Create

```
copilot-react-instructions-lab
```

---

## Step 0: Verify Local Prerequisites

Confirm the following are installed:

```bash
node -v
```

✔ Node.js **18+**

```bash
npm -v
```

✔ npm available

VS Code with:

* GitHub Copilot enabled
* Copilot **Agent Mode** available

---

## Step 1: Create the Project Skeleton

From a working directory:

```bash
npm create vite@latest copilot-react-instructions-lab -- --template react
cd copilot-react-instructions-lab
npm install
```

Start the dev server to confirm everything works:

```bash
npm run dev
```

You should see the default Vite React page.

Stop the server.

---

## Step 2: Clean Up Default Vite Files

Delete unused files:

```bash
rm src/App.css
rm src/assets/react.svg
```

Edit `src/main.jsx` to keep it simple:

```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
)
```

---

## Step 3: Create the Required Folder Structure

Create these directories:

```bash
mkdir -p src/components
mkdir -p src/utils
```

---

## Step 4: Create `WeatherWidget.jsx` (Intentionally Messy)

Create:

```
src/components/WeatherWidget.jsx
```

Add **exactly this code**:

```jsx
import React, { useState } from 'react'

export default function WeatherWidget(props) {
  const [temp, setTemp] = useState(72)

  function changeTemp() {
    setTemp(temp + 1)
  }

  return (
    <div style={{ border: '1px solid black', padding: '10px' }}>
      <h3>Weather</h3>
      <p>Temperature: {temp}</p>
      <button onClick={changeTemp}>+</button>
    </div>
  )
}
```

### Intentional Problems (Do NOT Fix)

* Inline styles
* Weak naming
* No props contract
* No documentation
* No tests
* UI logic mixed with state logic

This is **by design**.

---

## Step 5: Create `temperature.js` (Buggy Utility)

Create:

```
src/utils/temperature.js
```

Add:

```js
export function toCelsius(f) {
  return (f - 32) * 5 / 10
}

export function toFahrenheit(c) {
  return c * 2 + 30
}
```

### Intentional Problems

* Incorrect formulas
* No tests
* No documentation
* No validation

---

## Step 6: Wire the Component into the App

Edit:

```
src/App.jsx
```

Replace contents with:

```jsx
import WeatherWidget from './components/WeatherWidget'

function App() {
  return (
    <div>
      <WeatherWidget />
    </div>
  )
}

export default App
```

---

## Step 7: Verify the Repo Runs

Start the app:

```bash
npm run dev
```

Confirm:

* App loads
* WeatherWidget renders
* Button increments temperature

Stop the server.

---

## Step 8: Confirm Copilot Instructions Do NOT Exist

Verify **this file does not exist**:

```
.github/copilot-instructions.md
```

If `.github/` exists for any reason, delete it.

This absence is **critical** for the baseline behavior in the next lab.

---

## Final State Check

Your repo should look like this:

```
copilot-react-instructions-lab
├─ src
│  ├─ components
│  │  └─ WeatherWidget.jsx
│  ├─ utils
│  │  └─ temperature.js
│  ├─ App.jsx
│  └─ main.jsx
├─ index.html
├─ package.json
└─ vite.config.js
```

No tests.
No Copilot instructions.
Messy code.
Runnable app.

✅ **Perfect starting point.**

---

## Transition to the Main Lab

You are now ready to begin:

**Hands-On Lab: Repository-Specific Custom Instructions (React)**

Where you will:

* Run Copilot **without** instructions
* Observe generic behavior
* Add `.github/copilot-instructions.md`
* Re-run the same prompts
* Watch Copilot **conform to team standards**

---

## Teaching Note (Optional, Verbal)

> “We’re not fixing bad code yet.
> We’re observing how Copilot behaves *before* we tell it how our team works.”

This primes the contrast beautifully for the next exercise.
