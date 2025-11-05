*(This documentation is still a work in progress and will be updated over time)*  

> ⚠️ **Note:** This guide is intended for power-users who wish to locate internal simulation variables (SimVars, LVars, and Events) associated with switches, knobs, gauges, and controls in Microsoft Flight Simulator. There’s no single, universal way to find the right variables — each aircraft developer implements their systems differently.
However, there are several common methods and tools you can use to approximate and discover which variables are in use.

## ✈️ What Are SimVars, LVars & Events?

- **A:** *SimVars* — standardized variables published by the simulator which reflect aircraft, systems, weather, and control states.  
  👉 [Official SimVar List](https://docs.flightsimulator.com/html/Programming_Tools/SimVars/Simulation_Variables.htm)  
- **L:** *L-vars* — local variables specific to the loaded aircraft or instrument, defined by the developer to track custom internal logic.  
- **Z:** *Z-vars* — the same as L-vars, but has a different scope.  
- **K:** *Key Events* — standardized simulator commands (e.g., “GEAR_UP”, “PARKING_BRAKE_SET”), used to change simulator state.  
  👉 [Events Reference](https://docs.flightsimulator.com/html/Programming_Tools/Event_IDs/Event_IDs.htm)  
- **H:** *HTML Events* — events used by cockpit instruments/gauges (whose UI actually runs on html/js), triggered by UI actions or scripts.  
- **B:** *Behavior Events* — model behavior events defined in `behavior.xml`, control animations or logic, used to change aircraft state

## 🔍 How to find?

### 🧩 Method 1: Using Developer Mode (Behavior Tool)  

1. Launch Microsoft Flight Simulator and load your aircraft.  
2. Enable **Developer Mode**:  
   *Settings → General → Advanced Options → Developer Mode.*  
3. In the Dev-mode top bar: **Tools → Behaviors**. You will see all the interactive elements of your aircraft. Otherwise, enable the display of interactive elements in the *Debug → Interaction* menu of the Behaviors window that opens.
4. Hover the mouse over a cockpit switch or knob, then press **Ctrl + G**.  
5. The Behavior window will show the logic related to this element, bonded variables and events.

![FS Copilot](https://raw.githubusercontent.com/yury-sch/FsCopilot/refs/heads/main/behaviors.jpg) 

Sometimes an element doesn’t have a direct link to a variable or event, but you can still find the variables it uses in the code.
You’ll need to know a bit of programming — or just count on your luck 🙂

![FS Copilot](https://raw.githubusercontent.com/yury-sch/FsCopilot/refs/heads/main/behaviors2.jpg) 

---

### 🧩 Method 2: Inspecting Aircraft Files  

1. Navigate to your aircraft folder inside  
   `Community\` or `Official\OneStore\`.  
2. Open files like:  
   - `panel.xml`, `panel.cfg`  
   - `systems\*.xml`, `model\*.xml`  
   - `behavior\*.xml`  
3. Search for strings such as `A:`, `L:`, `K:`, `B:`.  
4. Example:  

   ```xml
   <simvar name="GENERAL ENG THROTTLE LEVER POSITION:1" unit="percent"/>
   <input event="K:TOGGLE_GPS_DRIVES_NAV1"/>