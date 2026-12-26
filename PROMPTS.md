# Prompt log
Build a single_page web app in plain HTML,CSS and JawaScript.Show a grid where i can place a DC voltage source,resistors,a ground and wire 
Connect them and set their values.Add a run button that solves a circuit with nodal analysis and prints every node voltages and branch currents
Starts with the simple version for one source and two resistors in series ,and explain code structure befor writing it.
# Status: Worked
    12v DC source and two 1 k ohm resistors in series gave 0.0060A (6mA)
# First Bug
    For floating/open circuit , the output gives 0.000A. It did not give floating node error message
# Error fixation
 **Prompt:** 
    Update the nodal analysis solver so it show a clear error message for a floating node, a short volatge source and a missing ground instead of a running 0A
 **Status:** Worked
 - **Missing ground reference :**
          Showed clear error when no ground was placed.
 - **Floating node(open circuit) :** 
          Showed clear error instead of running 0A.
 - **Shorted voltage source :**
          Showed clear error when source terminals were shorted directly.
# Part 1 — Undo, Rotate, mA Display & Solver Error Guard
 **Key Changes (`index.html`):**
  - Added an **Undo** button and `Ctrl+Z`.
  - Added a **Select / Rotate** tool, **Rotate 90°** button.
  - Updated branch current output to show `mA` alongside `A` (e.g., `6.000 mA (0.0060 A)`).
  - Hardened MNA pre-checks and input validation for missing ground, shorted voltage sources, conflicting parallel sources, invalid/shorted resistors,      
    floating/dangling nodes, and unreachable ground paths.
 **Status:** Worked
# Further Problems
- There is no option to save the current file.
- There is no option to adjust the current of source.
- There is no option to copy the item.
# Error Fixation
  **Prompt**
     Add save button to save the file and there is also an option of new schematic  and add the option to adjust dc source current along with voltage and also           add the option of copy button in index.html.
  **Status:** Worked
 #  Test
    12v source in parallel with two resistors of 1k ohm
 ### After Running:
    Source current is 24mA because 12V delivered the same 24mA.
 # Further needs:
- There is no option to select whole circuit at a time.
- There is no option to adjust current in mA for source.
  **Prompt:**
     Now add a selection button to select whole circuit at a time and there must be an option of adjusting currents in mA and A both for source.
  **Status:** Worked
# History:
     There is a need of History so that we can see our previous circuits.
 **Prompt:**
     Now add the option of History in which we can see the circuits we make before going to new schematic.
 **Status:** not worked
 **Prompt:**
     Remove the bug from code so that it runs easily.
 **Status:** worked
# More options:
- There is also a need to shuffle items by drag and drop.
 **Prompt**
     Also add the Shuffle option to Shuffle the items positions and also show the max current that we can give to the source after adjusting its voltage value.
     Add the option of adjusting the current of source in mA.
 **Status:** worked
# Test:
  Test the new checklist and it works accurately , also indicate error when there is no ground,shorted source or floating element.
# Animation:
  Add Animation Feature so that we can see the flow of current.
# Current Source:
  Add a current source button .
# Status: worked
# One Extra:
  - Add a voltmeter to measure the voltage across each resistor separately.
  - Add an Ammeter to measure the current across each resistors separately.
  - Add Export PNG
  - Add the feature to check my own answer and the program tells that either is it right or wrong.
# status : not worked
# Prompt:
   Try again the code didn't run.
# Status: Worked

  
  
