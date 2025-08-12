Modern web interface — with a nice slider, dropdown for attack method, input fields for IP/port, buttons for launching and scheduling tests, and a table showing running attacks.

Here’s a **React + Tailwind CSS** component template to get you started that closely mimics that style and functionality for your lab portal:

---

```jsx
import React, { useState, useEffect } from "react";

const attackMethods = [
  { id: "rand", label: "RAND (Random valid packets)" },
  { id: "syn_flood", label: "SYN Flood" },
  { id: "udp_flood", label: "UDP Flood" },
  { id: "http_get", label: "HTTP GET Flood" },
  // add more methods as needed
];

export default function AttackLabUI() {
  const [targetIP, setTargetIP] = useState("");
  const [port, setPort] = useState("0");
  const [duration, setDuration] = useState(60);
  const [attackMethod, setAttackMethod] = useState("rand");
  const [runningAttacks, setRunningAttacks] = useState([]);

  // Mock function to simulate launching an attack
  const launchTest = () => {
    if (!targetIP) {
      alert("Please enter a target IP address");
      return;
    }
    const newAttack = {
      id: Date.now(),
      host: targetIP,
      method: attackMethods.find((m) => m.id === attackMethod)?.label || "",
      timeRemaining: duration,
    };
    setRunningAttacks((prev) => [...prev, newAttack]);
  };

  // Countdown for running attacks
  useEffect(() => {
    const interval = setInterval(() => {
      setRunningAttacks((prevAttacks) =>
        prevAttacks
          .map((a) => ({ ...a, timeRemaining: a.timeRemaining - 1 }))
          .filter((a) => a.timeRemaining > 0)
      );
    }, 1000);
    return () => clearInterval(interval);
  }, []);

  return (
    <div className="max-w-3xl mx-auto p-6 bg-gray-900 text-white rounded-lg shadow-lg font-sans">
      <h1 className="text-2xl font-bold mb-4">NGFW LAB - Attack Portal</h1>

      {/* Target IP and Port */}
      <div className="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-4">
        <div>
          <label className="block text-sm font-semibold mb-1" htmlFor="targetIP">
            Target IP Address
          </label>
          <input
            id="targetIP"
            type="text"
            placeholder="ex: 192.168.1.1"
            className="w-full p-2 rounded bg-gray-800 border border-gray-700 focus:outline-none focus:ring-2 focus:ring-blue-500"
            value={targetIP}
            onChange={(e) => setTargetIP(e.target.value)}
          />
          <p className="text-xs text-gray-400 mt-1">Enter the IP address you want to test</p>
        </div>

        <div>
          <label className="block text-sm font-semibold mb-1" htmlFor="port">
            Port (0 = random)
          </label>
          <input
            id="port"
            type="number"
            min="0"
            max="65535"
            placeholder="ex: 80"
            className="w-full p-2 rounded bg-gray-800 border border-gray-700 focus:outline-none focus:ring-2 focus:ring-blue-500"
            value={port}
            onChange={(e) => setPort(e.target.value)}
          />
          <p className="text-xs text-gray-400 mt-1">Port from 1 to 65535</p>
        </div>
      </div>

      {/* Duration Slider */}
      <div className="mb-6">
        <label className="block text-sm font-semibold mb-2">Test Duration: <span className="text-red-500">{duration}</span> seconds</label>
        <input
          type="range"
          min="30"
          max="120"
          step="1"
          value={duration}
          onChange={(e) => setDuration(Number(e.target.value))}
          className="w-full"
        />
        <div className="flex justify-between text-xs text-gray-400 mt-1">
          <span>30s</span>
          <span>60s</span>
          <span>90s</span>
          <span>120s</span>
        </div>
      </div>

      {/* Attack Method */}
      <div className="mb-6">
        <label className="block text-sm font-semibold mb-2" htmlFor="attackMethod">
          Attack Method
        </label>
        <select
          id="attackMethod"
          className="w-full p-2 rounded bg-gray-800 border border-gray-700 focus:outline-none focus:ring-2 focus:ring-blue-500"
          value={attackMethod}
          onChange={(e) => setAttackMethod(e.target.value)}
        >
          {attackMethods.map((method) => (
            <option key={method.id} value={method.id}>
              {method.label}
            </option>
          ))}
        </select>
      </div>

      {/* Buttons */}
      <div className="flex space-x-4 mb-8">
        <button
          onClick={launchTest}
          className="flex-1 bg-red-600 hover:bg-red-700 font-semibold py-2 rounded shadow transition"
        >
          LAUNCH TEST
        </button>
        <button
          onClick={() => alert("Schedule Test: Premium feature")}
          className="flex-1 bg-gray-700 hover:bg-gray-600 font-semibold py-2 rounded shadow transition"
        >
          SCHEDULE TEST PREMIUM
        </button>
      </div>

      {/* Running Attacks Table */}
      <div className="bg-gray-800 rounded p-4">
        <div className="flex items-center mb-2">
          <span className="text-red-500 mr-2 font-semibold">●</span>
          <h2 className="text-lg font-bold flex-1">Running Attacks ({runningAttacks.length})</h2>
          <button
            onClick={() => setRunningAttacks([])}
            className="text-sm px-3 py-1 rounded bg-gray-700 hover:bg-gray-600"
          >
            Refresh
          </button>
        </div>

        {runningAttacks.length === 0 ? (
          <p className="text-center text-gray-400 py-6">No Active Attacks<br />Launch an attack to see it appear here</p>
        ) : (
          <table className="w-full text-left text-sm">
            <thead>
              <tr className="border-b border-gray-700">
                <th className="py-2 px-3">Host</th>
                <th className="py-2 px-3">Method</th>
                <th className="py-2 px-3">Time Remaining</th>
                <th className="py-2 px-3">Action</th>
              </tr>
            </thead>
            <tbody>
              {runningAttacks.map((attack) => (
                <tr key={attack.id} className="border-b border-gray-700 hover:bg-gray-700">
                  <td className="py-2 px-3">{attack.host}</td>
                  <td className="py-2 px-3">{attack.method}</td>
                  <td className="py-2 px-3">{attack.timeRemaining}s</td>
                  <td className="py-2 px-3">
                    <button
                      onClick={() =>
                        setRunningAttacks((prev) =>
                          prev.filter((a) => a.id !== attack.id)
                        )
                      }
                      className="text-red-500 hover:text-red-700 font-semibold"
                    >
                      Cancel
                    </button>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        )}
      </div>
    </div>
  );
}
```

---

### How to use:

1. Create a React app (if not already):

```bash
npx create-react-app attack-lab-ui
cd attack-lab-ui
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

2. Configure **Tailwind CSS** by editing `tailwind.config.js`:

```js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

3. Add Tailwind directives to `src/index.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

4. Replace `src/App.js` (or `.jsx`) content with the code above.

5. Run your app:

```bash
npm start
```

---

### What’s next?

* Connect this frontend to your backend API to launch and monitor real scenarios.
* Add authentication for users/operators.
* Add “Advanced Settings” collapsible section below Attack Method.
* Polish mobile responsiveness.

---

If you want, I can also help you create:

* Backend API integration examples (e.g., fetch attack methods, post new attack jobs).
* The “Advanced Settings” UI section.
* A full project repo zip ready for your lab.

Just say the word!
