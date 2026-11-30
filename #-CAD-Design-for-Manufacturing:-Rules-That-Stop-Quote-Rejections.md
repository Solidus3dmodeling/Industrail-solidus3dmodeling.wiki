# CAD Design for Manufacturing: Rules That Stop Quote Rejections
_ Manufacturers reject or inflate quotes when CAD files ignore basic production rules. Learn the design-for-manufacturing checks that keep your parts quotable and affordable._

A familiar scene: a design is finished, the CAD file is sent to a manufacturer, and the reply is either a very high quote or a polite request for changes. Sometimes it is no reply at all. The design is not necessarily bad. It simply was not built with the production process in mind.
Most quote rejections trace back to a small set of repeating issues. They are cheap to fix while the model is open on your screen and expensive once suppliers, tooling or parts are involved. This guide covers the rules that matter most, why manufacturers react to each one, and how to build them into your CAD design from the start.


Why manufacturers reject or inflate quotes
A manufacturer reads your file and drawing looking for risk. Anything that suggests extra setups, special tools, scrap or inspection effort becomes cost. If the file is unclear, they price in the uncertainty or decline the job.

The most common triggers are:
• Features that are hard or impossible to make with the intended process
• Missing or unrealistic tolerances
• Ambiguous geometry or file problems
• No material or finish specified
• Over-specification where it is not needed
Notice that only some of these are about the shape itself. Several are about information. A clean, complete package gets quoted faster and more accurately than a clever design with gaps.

Rule 1: Keep walls a sensible, consistent thickness
Thin walls bend, vibrate or break. Very thick sections cause sink marks in molded parts, warping in printed parts and wasted material in machined ones. Uneven thickness causes uneven cooling or stress.
What to do: choose a wall thickness suited to the material and process, and keep it as uniform as the design allows. Transition gradually between thick and thin areas rather than abruptly.

Rule 2: Round the internal corners
Sharp internal corners concentrate stress, and a rotating cutter cannot make a perfectly sharp inside corner. Machinists work around this with smaller tools, extra passes or electrical discharge methods, all of which add cost.
What to do: add fillets to internal corners, ideally larger than the cutter radius that will be used. Where a sharp corner is truly required for a mating part, consider relief cuts instead of demanding a perfect corner.

Rule 3: Respect how tools reach the part

A machine can only cut where the tool can go. Deep narrow pockets, features on several faces and undercuts require special tools, extra setups or multiple machines.
What to do: limit pocket depth relative to width, group features so that fewer setups are needed, and avoid undercuts unless they are essential. Each additional setup adds handling time, alignment risk and cost.

Rule 4: Use standard hole sizes and thread specifications
Standard drills, reamers and taps are fast and inexpensive. Custom diameters and unusual thread pitches require special tooling or slower processes.
What to do: use standard metric or imperial hole sizes where possible. Specify threads by standard designation, and note thread depth and whether it is a through or blind hole. Avoid deep blind holes with tiny diameters, which are hard to drill and clear.

Rule 5: Set tolerances where they matter, and only there
Tolerances are one of the biggest cost drivers in manufacturing. Tight tolerances demand slower machining, better equipment, more inspection and higher scrap rates. Applying a tight general tolerance to the entire part is a common and costly habit.

What to do:
• Use a reasonable general tolerance for non-critical features
• Tighten only the features that affect fit or function
• Tie tolerances to a datum scheme so that measurements are repeatable
• Check that the tolerances you ask for are achievable by the chosen process
A useful test: if relaxing a tolerance would not change how the part works, relax it.

Rule 6: Add draft where parts are molded or cast
Molded and cast parts need slight angles on vertical faces so they release from the mold. Without draft, parts stick, scuff or require expensive mold features.

What to do: apply draft to faces parallel to the pull direction, and agree on the amount with the toolmaker. If the part will be printed first and molded later, add the draft now.

Rule 7: Design for fewer setups and fewer parts

Every time a part has to be flipped, re-clamped or moved to another machine, cost and error potential rise. Likewise, each additional part in an assembly adds drawings, inventory and assembly time.

What to do: look for ways to reach all features from as few orientations as possible, and consider whether separate parts could be combined. Consolidation is especially powerful in additive processes, where complex combined shapes are practical.

Rule 8: Think about assembly from the start
Parts that cannot be assembled consistently cause problems on the line even if each part is perfect. Fasteners that cannot be reached, parts that fit more than one way and tight stacks of tolerances are common culprits.

What to do: make sure tools can reach fasteners, add features that prevent wrong assembly, and check tolerance stacks across the assembly rather than part by part.

Rule 9: Match the design to the material
A shape that suits aluminium may fail in a plastic or behave differently in steel. Thermal expansion, stiffness, machinability and available stock sizes all differ.

What to do: choose the material early and design around its properties. Where possible, size the part so it can be cut from standard stock without wasteful removal.

Rule 10: Deliver a clean, complete data package

A lot of quote friction has nothing to do with design rules. It comes from files that are broken, ambiguous or incomplete.
A good package includes:
• A clean 3D model in a neutral format such as STEP, alongside the native file
• A drawing showing critical dimensions, tolerances, datums, threads and surface finish
• Material and finish clearly stated
• Quantity and any batch information
• Units and revision number shown on both file and drawing
• Special requirements such as inspection reports or certifications
If the model and the drawing disagree, expect questions. Decide which is the governing document and say so.

A fast self-check before you send a file
Run through these questions before requesting quotes:
1.  Is every wall thick enough for its process and material?
2.  Have internal corners been given radii?
3.  Can a tool reach every feature without special setups?
4.  Are holes and threads standard?
5.  Are tolerances tight only where function demands it?
6.  Is draft included where needed?
7.  Could any parts be combined or any setups removed?
8.  Can the assembly be built and checked reliably?
9.  Are material, finish and quantity stated?
10.  Do the 3D model and drawing match?

If any answer is no, fix it before sending. A few minutes now can save days of email later.
How design for manufacturing saves money
The point of these rules is not to limit design, but to avoid paying for complexity that adds nothing. Studies of product cost across industries repeatedly show that most of a product's manufacturing cost is locked in during design. Whether or not you accept any particular percentage, the principle is sound: changes are cheap on the screen, costly on the shop floor.

A manufacturing review can help here. A short review by someone with production experience often catches issues that look fine in CAD but cause trouble in practice. Teams without in-house manufacturing expertise sometimes bring in outside [CAD design for manufacturing](https://solidus3dmodeling.com/cad-design-services) support, particularly before a first quote request, so the file arrives clean and the quote reflects the real job rather than the uncertainty around it.

Common mistakes to avoid
Copying tolerances from a similar part. A tolerance that suited one part may be unnecessarily tight or dangerously loose for another.
Designing in isolation. A model made without any input from the people who will make it tends to contain surprises.
Leaving finish until last. Anodising, plating and painting change dimensions and need allowances.
Sending only a mesh. Mesh files lose the clean surfaces and features manufacturers need, especially for machining.
Forgetting revisions. Quotes based on an outdated file lead to disputes and rework.

Frequently asked questions
What is design for manufacturing? It is the practice of designing a part so that it can be produced reliably and economically with the chosen process, taking shape, tolerance, material and assembly into account from the start.

Do I need a drawing if I send a 3D model? For anything with critical tolerances, threads or finish requirements, yes. The model defines the shape, and the drawing communicates what matters and how accurate it must be.

Which file formats do manufacturers prefer? A neutral solid format such as STEP is widely accepted for machined parts, usually together with a PDF drawing. Printing may use STL or 3MF. Ask your supplier what they prefer.
How do tighter tolerances affect quotes? Generally they increase cost through slower processes, more inspection and higher scrap. Tighten only where function requires it.

Final thought
Manufacturers do not reject quotes to be difficult. They respond to risk. Give them a model that is easy to make, a drawing that is clear and tolerances that make sense, and the quote you receive will be faster, fairer and closer to what the part will actually cost.
