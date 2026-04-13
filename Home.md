# ✈️ FS Copilot — Definitions Guide

This page explains how to create and use **`definitions`** (`.yaml` files) in **FS Copilot**, which describe how to read and write simulation variables and events in **Microsoft Flight Simulator**.

## 🧑‍💻 Developer Mode

Before creating or testing your own **YAML definitions**, you should know that **FS Copilot** includes a built-in **Developer Mode** for quickly testing variable mappings and synchronization logic.  
You can enable it by launching the app with the `--dev` argument:

```cmd
> .\FsCopilot.exe --dev
```
![FS Copilot dev mode](https://raw.githubusercontent.com/yury-sch/FsCopilot/refs/heads/main/preview_dev.png)

This mode provides a developer-friendly interface to inspect live data updates, preview get / set variable behavior, and debug control mappings.

## 📘 Overview

A *definition* file tells FS Copilot **which variables to monitor** (`get:`) on one client and **how to update them** (`set:`) on others.  
Each definition corresponds to a single simulation parameter or control.

Example:

```yaml
- get: A:GENERAL ENG THROTTLE LEVER POSITION:1, Percent
  set: "`${value} (>K:THROTTLE_SET)`"
```

> [!WARNING]
> Keep in mind: **some aircraft variables are read-only by design**.
> In this case, reading them with `get` is fine, but to change aircraft behavior you must use `set` and call the corresponding event instead. Otherwise, FS Copilot will use an [implicit set](#1-implicit-set) for you.

## ⚙️ Fields Explained

### 🟦 `get`
The variable to **read** from the simulator.  
It can refer to:
- `A:` — Simulation variable (SimVar). This variable requires specify a unit (e.g., feet, knots, percent). See the official unit list: [SimVar Units Reference](https://docs.flightsimulator.com/html/Programming_Tools/SimVars/Simulation_Variable_Units.htm)
- `B:` — Behavior variable
- `L:` — Local variable (LVar)
- `Z:` — Z variable (custom or internal)
- `H:` — HTML event or cockpit variable
- `K:` — Key events

Example:
```yaml
get: L:PFD_Brightness
```

### 🟥 `set`
The expression used to **write or trigger** an event in the simulator.  
You can call:
- `A:` — Simulation variables
- `L:` — Local variables
- `Z:` — Custom variables
- `H:` — HTML events
- `B:` — Behavior events
- `K:` — Key events

Example:
```yaml
set: 3 (>K:TOGGLE_AIRCRAFT_EXIT)
```

### ⬜️ `skp`

Skip defines which variable should be **skipped from updating** when subscribed variable changes.  
This is useful to prevent feedback loops.

```yaml
- get: A:GPS DRIVES NAV1, Bool
  set: (>K:TOGGLE_GPS_DRIVES_NAV1)
  skp: H:AS1000_PFD_SOFTKEYS_6
```

> ⏱️ There is **no guarantee** about the update order of variables,  
> except for **H: events**, which are always delayed slightly to ensure reliable skipping.

## 🧠 Using JavaScript in `set`

The `set` field supports inline **JavaScript expressions** or **full functions**.  
This lets you add logic, math, and conditional behavior.

### Simple example
```yaml
- get: A:TRANSPONDER IDENT:1, Bool
  set: "value ? '1 (>K:XPNDR_IDENT_ON)' : '1 (>K:XPNDR_IDENT_OFF)'"
```

### Multi-line switch example
```yaml
- get: Z:AUDIO_Knob_Selector_1
  set: |
    switch (value) {
        case   0: return '(>H:KMA28_TRANSMISSION_KNOB_COM3)'
        case  20: return '(>H:KMA28_TRANSMISSION_KNOB_COM2)'
        case  40: return '(>H:KMA28_TRANSMISSION_KNOB_COM1)'
        case  60: return '(>H:KMA28_TRANSMISSION_KNOB_COM1_2)'
        case  80: return '(>H:KMA28_TRANSMISSION_KNOB_COM2_1)'
        case 100: return '(>H:KMA28_TRANSMISSION_KNOB_TEL)'
        default: return ''
    }
```

## 🧩 Multiple Parameters

Some events accept multiple arguments.  
You can list them before the event name:

```yaml
- get: A:AUTOPILOT HEADING LOCK DIR:1, Degrees
  set: "`${value} 1 (>K:HEADING_BUG_SET)`"
```

## 🔢 Transforming Values

You can use JavaScript expressions to **transform** values before sending them to the simulator.

Example — converting millibars to internal units:
```yaml
- get: A:KOHLSMAN SETTING MB:0, Millibars
  set: "`${value * 16} 0 (>K:KOHLSMAN_SET)`"
```

## 🪄 Implicit Rules

### 1. **Implicit `set`**
If you define only `get`, an implicit `set` will be created automatically with the same variable name.

```yaml
- get: A:LIGHT NAV, Bool
```
Behaves as if:
```yaml
- get: A:LIGHT NAV, Bool
  set: "`${value} (>A:LIGHT NAV)`"
```

### 2. **Implicit `value`**
If you use `set: (>var/event)` without specifying a value,  
FS Copilot automatically inserts the last `get` value:

```yaml
- get: A:GENERAL ENG FUEL PUMP SWITCH EX1:1, Bool
  set: (>K:ELECT_FUEL_PUMP1_SET)
```
is equivalent to:
```yaml
- get: A:GENERAL ENG FUEL PUMP SWITCH EX1:1, Bool
  set: "`${value} (>K:ELECT_FUEL_PUMP1_SET)`"
```

## 📘 Further Reading

You can find a detailed step-by-step guide on how to discover aircraft variables here:
👉 [Finding Simulation Variables in Microsoft Flight Simulator](https://github.com/yury-sch/FsCopilot/wiki/Finding-Simulation-Variables-in-Microsoft-Flight-Simulator)￼

> ✈️ FS Copilot Definitions let you describe the behavior of any aircraft system — from simple light switches to complex autopilot logic — using clear YAML and flexible JavaScript-powered transformations.
