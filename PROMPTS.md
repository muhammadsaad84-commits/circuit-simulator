##  PROMPT  1 :
Build a single-page web app in plain HTML, CSS and JavaScript. Show a grid 

where I can place a DC voltage source, resistors, a ground and wires, connect 

them, and set their values. Add a Run button that solves the circuit with 

nodal analysis and prints every node voltage and branch current. Start with 

the simplest version that works for one source and two resistors in series, 

and explain the code structure before writing it.

## PROMT  2 :
I am giving you my existing index.html file. It is a DC Circuit Simulator
built with HTML, Tailwind CSS and vanilla JavaScript. It already works
correctly for Part 1: placing DC sources, resistors, wires and ground on
a grid, and solving the circuit using Modified Nodal Analysis (MNA) with
Union-Find. Node voltages and branch currents are shown in tables.

Your task: Edit this same file and add ONLY the Part 2 features listed
below. Do not rewrite the whole file. Do not change the existing solver,
the existing presets, the grid size, the colors or the layout. Part 1
must keep working exactly as before, with the same answers.

PART 2 FEATURES TO ADD:

1. SWITCH COMPONENT
- Add a "Switch" button in the toolbar, next to Resistor.
- A switch is placed by dragging between two grid points, same as a resistor.
- Clicking a placed switch with the Select tool toggles it OPEN / CLOSED.
- The switch must be clearly drawn: a diagonal blade when OPEN, a straight
  line when CLOSED, with the label "S1 CLOSED" or "S1 OPEN" above it.
- Electrically: CLOSED switch = almost zero resistance, OPEN switch =
  almost infinite resistance, so the MNA solver handles it correctly.
- Test case that must pass: 12V source + 1k ohm resistor + 1k ohm resistor
    + switch, all in series. Switch CLOSED must give 6 mA. Switch OPEN must
  give 0 mA. Add a "Switch Test" preset button that loads this circuit.

2. ROTATE
- Add a "Rotate 90" button. It rotates the selected component 90 degrees
  around its own center and snaps it back onto the grid.
- After rotating, the simulation runs again automatically.

3. DELETE
- The existing Delete tool and Remove button must keep working.
- Also allow deleting the selected component with the Delete key.

4. UNDO
- Add an "Undo" button that reverses the last action: placing, deleting,
  rotating, or toggling a switch.
- Keep at least the last 50 actions in the undo history.

5. SAVE AND LOAD
- Add "Save" and "Load" buttons.
- Save stores the complete circuit (all components, values, switch states)
  in localStorage.
- Load restores it, even after the page is refreshed, and runs the
  simulation automatically.

6. MOVING CURRENT DOTS
- After a successful simulation, show small moving dots flowing along the
  components in the direction of conventional current.
- Dot speed must depend on current: more current = faster dots,
  less current = slower dots.
- When current is 0 mA (for example switch OPEN), the dots must stop
  completely.
- Use requestAnimationFrame for smooth animation. Do not break dragging,
  hovering or selecting while the animation runs.

7. LIVE LABELS
- Show the voltage across each resistor and its current in mA as a small
  label next to the resistor on the canvas.
- When a component value is changed in the inspector, the simulation,
  labels, dots and tables must update automatically without pressing
  "Run Simulation" again.

8. POWER TABLE
- Add a "Power Table" below the Branch Currents table.
- Columns: Element, Voltage, Current, Power.
- For every resistor: P = V x I, shown in mW.
- Below the table show: Total power used by resistors, total power
  supplied by the source, and whether they balance.

RULES:
- Keep everything in ONE single index.html file. No extra files.
- Use only vanilla JavaScript. No new libraries.
- Do not remove or rename any existing element id, because other code
  depends on them.
- Handle errors gracefully: an open circuit must show 0 mA, not crash
  or show a singular matrix error.
- Return the COMPLETE updated index.html file, ready to save and open
  in a browser. Do not return only the changed lines.
- At the end, give me a short checklist of how to test each Part 2
  feature, with the expected result for each test.

##  PROMPTS  3 :
The file you just gave me is broken. I opened it in the browser and:

1. The toolbar buttons are visible (Switch, Undo, Rotate 90, Save, Load,
   Switch Test), so the HTML loaded.
2. BUT the canvas area is completely blank. There are no grid dots,
   no grid lines and no circuit components at all.
3. The preset dropdown says "Wheatstone Bridge" but no circuit is drawn.
4. Clicking Resistor, DC Source or any tool does nothing. I cannot place
   anything on the canvas.
5. In my old Part 1 file, the grid and the preset circuit appeared
   immediately when the page opened. In your new file, nothing appears.

This means there is a JavaScript error stopping the canvas from drawing,
most likely in one of these places. Check all of them:
- The requestAnimationFrame loop for the moving current dots. If it calls
  render() every frame, or throws an error, it can clear the canvas or
  stop all drawing.
- resizeCanvas() and getGridMetrics(). If canvas width/height become 0
  or NaN, the grid will not draw.
- The new drawComponent code for the switch. If it throws an error for
  normal components, the whole render() stops.
- Duplicate element IDs or a renamed ID that the old code depends on.
- Code that runs before the canvas exists, or window.onload being
  overwritten by your new code so loadPreset('series') never runs.
- Any function you redefined (render, runSimulation, addComponent,
  setTool) that broke the original behaviour.

FIX IT with these rules:
- First make the Part 1 behaviour work again: on page load, the grid dots
  must be visible and the default series preset circuit must be drawn and
  solved, exactly like my old file.
- Then make sure every Part 2 feature works: Switch open/closed,
  Rotate 90, Delete, Undo, Save, Load, moving current dots, live labels
  and the Power Table.
- The animation loop must never clear the grid or the components. Draw
  the dots AFTER the normal render, on top of it.
- Wrap risky new code so one error cannot stop the whole canvas.
- Do not change the solver, presets, grid size, colors or layout.
- Keep everything in one single index.html file, vanilla JavaScript only.

Before giving me the file, mentally test it step by step:
page load -> grid visible -> preset circuit visible -> Run Simulation
works -> Switch Test gives 6 mA closed and 0 mA open -> dots move and
stop -> Save, refresh, Load brings the circuit back.

Return the COMPLETE fixed index.html file, not only the changed lines.
Also tell me in 2 or 3 lines what the bug was and what you fixed.

##  PROMPTS  4 :
There are TWO bugs in the file you gave me. Both appeared after the
Part 2 editing. In my old Part 1 file neither bug existed. Fix BOTH
in this one edit.

BUG 1: THE CIRCUIT STRETCHES AFTER RUN SIMULATION
- I draw a small, compact circuit. It looks correct.
- I press "Run Simulation".
- The canvas stretches vertically. Grid dots spread far apart in the
  vertical direction and my small circuit becomes a tall, long box.
- Horizontal size stays the same. Only the height grows.

BUG 2: THE MOUSE HOVER CIRCLE IS NOT UNDER THE MOUSE
- In my old file, the small hover circle snapped to the grid point
  exactly under my mouse cursor and followed it instantly.
- In your file, the circle appears far away from my cursor, often
  much lower or to the side, and it lags behind when I move the mouse.
- Because of this, wires and components get placed at the wrong grid
  points, far from where I clicked. I got a huge stray triangle wire
  on the right side that I never meant to draw.
- After pressing Run Simulation, the offset becomes even worse.

These two bugs most likely have the SAME root cause. Check all of these:
- The canvas CSS display size and its internal width/height attributes
  do not match, and mouse coordinates are not scaled by the ratio
  between them. Mouse position must be calculated as:
  (event.clientX - rect.left) * (canvas.width / rect.width), and the
  same for Y with height. If devicePixelRatio scaling is used, it must
  be applied consistently in drawing AND in mouse handling.
- The canvas height grows when the right sidebar tables fill up after
  simulation, so the canvas takes its height from the page/sidebar.
- resizeCanvas() runs again after simulation and recalculates grid
  spacing from the new taller height.
- Horizontal and vertical grid spacing are calculated separately, so
  grid cells become tall rectangles instead of squares.
- ctx.scale() is called every render/animation frame without resetting
  the transform, so scaling accumulates.
- The hover circle is only redrawn inside the animation loop or is
  throttled, so it lags behind the mouse. It must update immediately
  on every mousemove, exactly like the old file.

FIX RULES:
- Canvas has a FIXED height. It must never change when tables, labels
  or results appear. The right sidebar scrolls on its own instead.
- Grid cells are always perfect squares: horizontal spacing equals
  vertical spacing, exactly like my old Part 1 file.
- Canvas size is recalculated ONLY when the browser window resizes,
  never after Run Simulation.
- Reset the transform at the start of every render with
  ctx.setTransform(...) before any scaling.
- The hover circle must sit exactly on the grid point under the mouse
  cursor, with zero offset, and follow instantly with no lag, before
  AND after Run Simulation.
- Clicking and dragging must place components exactly between the grid
  points I clicked on. No offset, no stray wires.
- Do not change the solver, readings, presets, Switch, Undo, Rotate,
  Save, Load, moving dots, live labels or Power Table. Those all work.
  Fix ONLY these two bugs.
- One single index.html file, vanilla JavaScript only.

Test yourself before giving me the file:
1. Move the mouse around: hover circle stays exactly under the cursor.
2. Draw a small circuit: every component lands where I clicked.
3. Press Run Simulation: circuit size and shape do not change at all,
   grid dots stay evenly spaced in both directions.
4. Move the mouse again after simulation: circle is still exactly
   under the cursor, and I can still draw correctly.
5. Readings are still correct.

Return the COMPLETE fixed index.html file, not only changed lines.
Also tell me in 2 or 3 lines what was causing both bugs.
