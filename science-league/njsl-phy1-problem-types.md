# Science League January — every problem type, worked once

> Built from the four real January papers (2016, 2018, 2022, 2024) and the official January topic list. One example of each type, with the approach. g = 10 m/s² everywhere.

## How to use this

Twenty-eight types cover the whole paper. Each one below has the same four lines: what it looks like, an example, the approach, and the trap. Do not read it like a book. Read one type, close it, then do that type in a real past paper. The answers to every example are on the last page.

January tests only four topics: kinematics, dynamics, 2D motion (projectiles), and circular motion with gravitation. No energy, no momentum, no rotation, no SHM, no electricity. If a question looks like energy or momentum, it is really Newton's second law or a projectile in disguise.

## Formulas, one per line

| Formula | Use |
|---|---|
| v = u + at | constant acceleration, along one line |
| Δx = ut + ½at² | displacement with constant a |
| v² = u² + 2aΔx | no time given, or speed at a height |
| h = ½gt², v = gt | free fall from rest |
| t = √(2h/g) | time to fall a height h |
| R = v√(2h/g) | horizontal launch: range |
| v_f = √(v² + 2gh) | horizontal launch: landing speed |
| v_x = v·cosθ, v_y = v·sinθ | angled launch: split |
| t_up = v·sinθ / g | angled launch: time to the top |
| H = v²·sin²θ / (2g) | angled launch: max height |
| R = v²·sin2θ / g | angled launch: range on level ground |
| sin2θ equal for θ and (90° − θ) | two angles, one range |
| a = g(sinθ − μk·cosθ) | sliding down a rough incline |
| F = mg(sinθ + μk·cosθ) | pushing up a rough incline at constant speed |
| μs = tanθ | steepest angle that holds at rest |
| a = (M − m)g/(M + m) | Atwood machine |
| T = m(g + a) | string, lighter side |
| N = m(g ± a) | scale in an elevator |
| F_contact = (mass ahead)·a | boxes in a line, accelerating |
| F_contact = μ·(mass ahead)·g | boxes in a line, constant speed |
| v = 2πr/T | speed around a circle |
| a_c = v²/r | centripetal acceleration |
| T_top = mv²/r − mg | vertical circle, top |
| T_bottom = mv²/r + mg | vertical circle, bottom |
| v_max = √(μs·g·r) | flat curve |
| tanθ = v²/(rg) | banked curve |
| g = GM/r² | field strength, planet or height |
| v = √(GM/r) | orbit speed |
| T² ∝ r³ | orbit periods |
| M = v²r/G = 4π²r³/(GT²) | mass of the body being orbited |

# Part 1 — Kinematics

## K1. A graph's shape tells you the other graph

**Looks like:** "the displacement grows as d ∝ t², which graph shows velocity?" Four graph sketches.

**Example:** A cart starts from rest and its displacement grows as d = 3t². Which velocity-time graph is right? (A) a horizontal line at 3 (B) a straight line from the origin with slope 6 (C) a curve bending upward (D) a horizontal line at 6

**Approach:** the slope of the d-t graph is the velocity. d = 3t² has slope 6t, a straight line through the origin. Spot the pattern: t² becomes t, so the power drops by one. A straight d-t line gives constant velocity, so a flat v-t line. A curve in d-t gives a sloped straight line in v-t. A curve in v-t gives a sloped line in a-t.

**Answer:** B. Trap: choice C is the d-t shape copied into v-t. Each graph you draw is one power lower than the one before.

## K2. Area under a v-t graph is displacement

**Looks like:** a v-t graph with two or three straight segments, sometimes below the axis. "What is the displacement (or the distance)?"

**Example:** A runner moves at 8 m/s for 3 s, then at −4 m/s for 2 s. What is the displacement? (A) 32 m (B) 16 m (C) 24 m (D) 8 m

**Approach:** cut the graph into triangles and rectangles. Multiply each piece's height by its width. Add with sign: below the axis counts negative. For distance, add the sizes and ignore the sign.

**Answer:** (8 × 3) + (−4 × 2) = 24 − 8 = 16 m, choice B. Trap: the question says displacement and you add the sizes, or the other way round. Read which word it uses.

## K3. Free fall from a height

**Looks like:** "released from rest 45 m up, how long to land?" or "at what speed does it land?"

**Example:** A stone is dropped from a bridge 45 m above the water. How long until it hits? (A) 1.5 s (B) 2.0 s (C) 3.0 s (D) 4.5 s

**Approach:** h = ½gt², so t = √(2h/g). Then v = gt, or v = √(2gh) in one step.

**Answer:** t = √(90/10) = 3.0 s, choice C, and it lands at 30 m/s. Trap: doubling the height does not double the time or the speed. Both grow as the square root, so 4× the height is 2× the speed.

## K4. Horizontal launch, answers as expressions

**Looks like:** "a ball rolls off a table at speed V from height H. Which expression gives the range?" Letters, no numbers.

**Example:** A marble leaves a table of height H at horizontal speed V. Which expression gives its horizontal distance when it lands? (A) V√(H/2g) (B) √(2HV/g) (C) VH/g (D) V√(2H/g)

**Approach:** the fall and the forward motion are separate. The fall sets the time: t = √(2H/g). The forward motion is constant: x = Vt. Multiply them and stop. If two choices look alike, check their units.

**Answer:** D. Trap: the time depends on the height only, never on V. A faster roll lands in the same time and goes farther.

## K5. Angled launch: which angle gives this range, and the two-angle rule

**Looks like:** "launched at 50 m/s, lands 125 m away, which angle?" or "which angle gives the same range as 25°?"

**Example:** A ball launched at 50 m/s lands 125 m away on level ground. Which angle could it be? (A) 15° (B) 30° (C) 45° (D) 60°

**Approach:** put the numbers into R = v²·sin2θ/g and solve for sin2θ. Remember sin2θ has two angles below 180°, so 2θ and 180° − 2θ. That gives two launch angles that add to 90°.

**Answer:** sin2θ = (125 × 10)/2500 = 0.5, so 2θ = 30° or 150°, and θ = 15° or 75°. Choice A. The rule answers the second style at once: 25° and 65° have the same range. Trap: halving once and forgetting the second angle. Also 45° gives the largest range, never the smallest.

## K6. Scaling: the range as a square

**Looks like:** "the launch speed is doubled at the same angle. The range becomes…"

**Example:** A projectile's launch speed is tripled, with the angle unchanged. Its range becomes (A) three times (B) six times (C) nine times (D) the same

**Approach:** the formula has v² in it, so the range changes with the square of the speed. Write the ratio: (3v)²/v² = 9.

**Answer:** C. Trap: multiplying by 3. Anything with a square in the formula changes by the square: range, centripetal force, gravity, and the same trick the other way when a speed is wanted from those.

## K7. Height-time graph of a projectile

**Looks like:** a smooth arch with points marked, for example A on the way up, B at the peak, C on the way down. Then two or three questions about the same picture.

**Example:** A ball is fired at 45° and its height-time graph peaks at 20 m. (a) What was its vertical launch speed? (b) What was its launch speed? (c) How long is it in the air? (d) How far does it land from the launch point?

**Approach:** read one number off the picture, the peak height. Then H = v_y²/(2g) gives v_y. At 45°, v_x = v_y, so the launch speed is v_y√2. The fall takes as long as the rise, so the air time is 2v_y/g. The range is v_x times that time.

**Answer:** v_y = √(2 × 10 × 20) = 20 m/s. Launch speed 20√2 ≈ 28 m/s. Air time 4 s. Range 20 × 4 = 80 m. Trap: reading the peak as the launch speed. The peak gives the vertical part only. Two points at the same height have the same speed and the same size of v_y, with opposite signs.

## K8. Relative velocity

**Looks like:** a plane in wind, a boat crossing a river, or a person on a moving walkway.

**Example:** A river is 60 m wide and flows at 3 m/s. A boat points straight across and moves at 4 m/s relative to the water. (a) How long is the crossing? (b) How far downstream does it land? (c) What is its speed relative to the bank?

**Approach:** the two motions are independent, like a projectile. The crossing time uses the width and the across-speed only: t = width/v_across. The drift is the current times that time. The speed over the ground is the vector sum, so use Pythagoras on the two perpendicular speeds.

**Answer:** t = 60/4 = 15 s. Drift = 3 × 15 = 45 m. Speed = √(16 + 9) = 5 m/s. Trap: adding the speeds as plain numbers to get 7 m/s. They are perpendicular, so they add as a triangle.

# Part 2 — Dynamics

## D1. Sliding down a rough incline

**Looks like:** a block on a ramp with a length and a height, and a coefficient of kinetic friction. "Find the acceleration."

**Example:** A 4-kg block slides down a rough ramp 5 m long and 3 m high, with μk = 0.25. What is its acceleration? (A) 2 m/s² (B) 4 m/s² (C) 6 m/s² (D) 8 m/s²

**Approach:** get sinθ and cosθ from the triangle: sinθ = 3/5 = 0.6, cosθ = 4/5 = 0.8. Down the slope the pull is mg·sinθ and the friction is μk·mg·cosθ, pointing the other way. The mass divides out: a = g(sinθ − μk·cosθ).

**Answer:** a = 10(0.6 − 0.25 × 0.8) = 10(0.6 − 0.2) = 4 m/s², choice B. Trap: using mg·cosθ as the pull, or adding the friction. On an incline the normal force is mg·cosθ, and friction always opposes the motion.

## D2. Pushing up an incline at constant speed

**Looks like:** "what force parallel to the ramp keeps it moving up at constant speed?"

**Example:** The same 4-kg block is at the bottom of the same ramp. What force up the slope moves it up at constant speed? (A) 32 N (B) 24 N (C) 40 N (D) 48 N

**Approach:** constant speed means zero acceleration, so the forces balance. You fight two things: the weight's down-slope part and the friction. F = mg·sinθ + μk·mg·cosθ.

**Answer:** 40(0.6) + 0.25 × 40(0.8) = 24 + 8 = 32 N, choice A. Trap: leaving friction out because the speed is constant. Constant speed means no net force, not no friction.

## D3. The steepest angle that holds

**Looks like:** "what is the smallest coefficient of static friction that keeps the block from sliding?"

**Example:** A block sits on the 5-3 ramp. What is the smallest μs that holds it? (A) 0.60 (B) 0.70 (C) 0.75 (D) 0.80

**Approach:** at the edge of slipping, the static friction equals the down-slope part of the weight: μs·mg·cosθ = mg·sinθ. The mass cancels and μs = tanθ = height/base.

**Answer:** tanθ = 3/4 = 0.75, choice C. Trap: dividing the height by the hypotenuse. Tan is opposite over adjacent.

## D4. Newton's third law, the truck and the car

**Looks like:** "the truck pushes the car. Compare the force of the truck on the car with the force of the car on the truck."

**Example:** A truck pushes a stalled car along a level road. While they speed up, which is true? (A) the truck pushes the car harder than the car pushes back (B) the car pushes the truck harder (C) the two forces are equal in size and opposite (D) it depends on the masses

**Approach:** third-law pairs are always equal and opposite, and they act on two different bodies. Do not reason from the masses or from who is speeding up.

**Answer:** C. Trap: A, because the truck is heavier. The pair is equal whatever the masses. What speeds them up is the force of the road on the truck's tyres, not the push between them.

## D5. Boxes in a line: the force at one contact

**Looks like:** boxes of given masses pushed in a line, with a coefficient of friction, either at constant speed or speeding up. "What is the force of one box on the next?"

**Example:** Boxes of 2 kg, 3 kg and 5 kg are pushed in that order at constant speed across a floor with μ = 0.2. What is the force of the 2-kg box on the 3-kg box? (A) 16 N (B) 4 N (C) 10 N (D) 20 N

**Approach:** choose the boxes in front of the contact as your one body. The contact force is what moves everything in front of it. At constant speed it only has to beat their friction: F = μ(mass ahead)g. If they speed up, use F = (mass ahead)·a, plus their friction if the floor is rough.

**Answer:** mass ahead = 3 + 5 = 8 kg, so F = 0.2 × 8 × 10 = 16 N, choice A. Trap: using the 2-kg box, the mass behind the contact. The push travels forward, so the load is the mass in front.

## D6. Atwood machine

**Looks like:** two masses on a string over a pulley. Two questions: the acceleration, then the tension.

**Example:** 6 kg hangs on one side, 4 kg on the other. (a) The acceleration is? (b) The tension is?

**Approach:** the heavy one falls, the light one rises, and both have the same size of acceleration. a = (M − m)g/(M + m). For the tension use the light mass: it rises, so T − mg = ma, which gives T = m(g + a).

**Answer:** a = (6 − 4)10/(6 + 4) = 2 m/s². T = 4(10 + 2) = 48 N. Check on the heavy side: 6(10 − 2) = 48 N, the same. Trap: T = mg = 40 N. The string must pull harder than the weight to lift the light mass.

## D7. Elevator and apparent weight

**Looks like:** a scale in a lift. "What does it read while the lift speeds up, or slows down?"

**Example:** A 50-kg student stands on a scale in a lift that speeds up upward at 2 m/s². What does the scale read? (A) 400 N (B) 500 N (C) 600 N (D) 700 N

**Approach:** the scale reads the normal force. Write N − mg = ma with a positive upward: N = m(g + a). If the lift slows while going up, the acceleration points down, so N = m(g − a).

**Answer:** 50(10 + 2) = 600 N, choice C. When it slows going up it reads 50(10 − 2) = 400 N. Trap: taking the direction of motion as the direction of acceleration. Slowing while rising is acceleration downward.

## D8. A hanging sign on two cables

**Looks like:** a weight held by a horizontal cable and a slanted cable. "Find one tension."

**Example:** A 6-kg sign hangs from a horizontal cable and a second cable that runs up and to the right at 30° above the horizontal. What is the tension in the horizontal cable? (A) 35 N (B) 52 N (C) 104 N (D) 120 N

**Approach:** draw the free body. Vertical: only the slanted cable's upward part holds the weight, so T2·sin30 = mg. Horizontal: the horizontal cable pulls one way and the slanted cable's sideways part pulls the other, so T1 = T2·cos30.

**Answer:** T2 = 60/0.5 = 120 N, then T1 = 120 × 0.866 = 104 N, choice C. Trap: putting the whole weight on the horizontal cable, or swapping sin and cos. The angle is measured from the horizontal, so the vertical part takes sin.

## D9. Newton's first law and what friction really is

**Looks like:** a cart that rolls to a stop, a puck on ice, or an object moving at constant velocity.

**Example:** A student shoves a rusty shopping cart and it squeaks to a stop. What force slows the cart? (A) the normal force of the wheels on the axles (B) the friction of the wheels on the axles (C) the normal force of the ground on the wheels (D) the friction of the ground on the wheels

**Approach:** find the two surfaces that slide past each other. Friction acts along the surface, between the touching surfaces, and it opposes the sliding. A normal force pushes straight through the surface, so it never slows anything along the ground.

**Answer:** D. Trap: C, because "the ground touches the wheels" sounds right. The normal force is perpendicular to the surface; friction lies along it. Constant velocity means the forces balance, so the net force is zero, not zero force.

# Part 3 — 2D motion

## P1. Independence of the two motions

**Looks like:** one ball dropped, one fired horizontally, from the same height at the same moment. "Which lands first?"

**Example:** A ball is dropped from a table, and at the same moment another is fired horizontally from the same height. Which lands first? (A) the dropped one (B) the fired one (C) they land together (D) it depends on the speed

**Approach:** the vertical motion is free fall in both cases. A horizontal speed never touches the vertical motion. Same height and the same starting vertical speed means the same fall time.

**Answer:** C. Trap: A or D. Even a fast sideways launch does not change the fall time.

## P2. A plane dropping crates

**Looks like:** a plane flying level and dropping crates at a fixed time interval. "How far apart do they land?"

**Example:** A plane flies level at 60 m/s and drops crates 6 s apart. How far apart do the crates land? (A) 240 m (B) 360 m (C) 480 m (D) 600 m

**Approach:** each crate keeps the plane's horizontal speed for its whole fall, so every crate travels forward at 60 m/s. The crates land spaced by the plane's speed times the drop interval. The height never enters.

**Answer:** 60 × 6 = 360 m, choice B. Trap: working out each fall time and each height. The spacing depends on the speed and the interval only.

## P3. Angled launch: the full split

**Looks like:** "fired at 50 m/s at 53° above the horizontal", then questions about the top, the air time, or the range.

**Example:** A ball is fired at 50 m/s at 53° above level ground (sin53° = 0.8, cos53° = 0.6). (a) The max height? (b) The time in the air? (c) The range?

**Approach:** split first, always. v_x = 50 × 0.6 = 30, v_y = 50 × 0.8 = 40. The top is where v_y = 0: t_up = 40/10 = 4 s and H = v_y²/(2g). The whole flight is twice the rise time. The range is v_x times that whole time.

**Answer:** H = 1600/20 = 80 m. Air time 8 s. Range 30 × 8 = 240 m. Trap: putting the full 50 m/s into the height formula, or using the launch angle to find the air time.

## P4. Speed at a height, without energy

**Looks like:** "what is its speed when it is 15 m above the ground?" January has no energy topic, but this is still askable.

**Example:** A ball is thrown at 20 m/s. Ignoring air, what is its speed after it has risen 15 m? (A) 5 m/s (B) 10 m/s (C) 15 m/s (D) it depends on the angle

**Approach:** use v² = v₀² − 2gΔh. Only the change in height matters, never the angle or the path. The horizontal part of the velocity never changes, and the vertical part loses 2gΔh, so the total speed at that height is the same for every launch angle.

**Answer:** v² = 400 − 2(10)(15) = 100, so v = 10 m/s, choice B. Trap: D. The angle changes the path, not the speed at a given height. And at the top of the arc the speed is the horizontal part, never zero unless it was thrown straight up.

# Part 4 — Circular motion and gravitation

## C1. Speed from the period

**Looks like:** "keys on a lanyard at 1.5 revolutions per second, 0.8 m long. Find the speed."

**Example:** A 0.4-kg set of keys swings on a 0.8 m lanyard at 1.5 revolutions per second. What is their speed? (A) 3.8 m/s (B) 7.5 m/s (C) 9.4 m/s (D) 12.1 m/s

**Approach:** one revolution is one circumference, 2πr. The period is the time for one revolution, T = 1/f. Then v = 2πr/T, or simply v = 2πrf.

**Answer:** v = 2π(0.8)(1.5) = 7.54 m/s, choice B. Trap: using the diameter, 1.6 m, in place of the radius. That doubles the answer.

## C2. Tension in a vertical circle

**Looks like:** "what is the tension at the top (or the bottom) of the circle?"

**Example:** The same keys, 0.4 kg at 7.5 m/s on a 0.8 m lanyard. What is the tension at the top of the circle? (A) 20.4 N (B) 28.4 N (C) 32.4 N (D) 24.4 N

**Approach:** at the top the weight points the same way as the centre, so the tension and the weight together supply the centripetal force: T + mg = mv²/r, so T = mv²/r − mg. At the bottom the weight points away from the centre, so T = mv²/r + mg.

**Answer:** mv²/r = 0.4(56.8)/0.8 = 28.4 N, minus 4 N = 24.4 N, choice D. At the bottom it would be 32.4 N. Trap: using one formula for both. There is a 2mg gap between the top and the bottom.

## C3. A circle that turns into a projectile

**Looks like:** the string slips, the car leaves the loop, the keys fly off. Then a fall and a horizontal distance.

**Example:** The lanyard slips at the top of the circle, when the keys are 1.2 m above the ground and moving at 7.5 m/s. How far horizontally do they travel before landing? (A) 3.7 m (B) 2.6 m (C) 4.9 m (D) 6.0 m

**Approach:** at the top of a vertical circle the velocity is horizontal, so this is a horizontal launch. Fall time from the height: t = √(2h/g). The distance is v times that time.

**Answer:** t = √(2.4/10) = 0.49 s, x = 7.5 × 0.49 = 3.7 m, choice A. Trap: using the height from the ground to the pivot, or forgetting that the launch at the top is horizontal.

## C4. The fastest a car can take a flat curve

**Looks like:** a car on a flat circular road or ramp, with μs given. "Find the max speed", or "compare two cars".

**Example:** What is the highest speed a car can take a flat curve of radius 80 m if μs = 0.5? (A) 10 m/s (B) 20 m/s (C) 28 m/s (D) 40 m/s

**Approach:** the only sideways force is friction, so friction is the centripetal force: μs·mg = mv²/r. The mass cancels, so v = √(μs·g·r).

**Answer:** v = √(0.5 × 10 × 80) = √400 = 20 m/s, choice B. Trap: keeping the mass, or forgetting that a heavy car and a light car corner at the same speed.

## C5. A banked curve

**Looks like:** a track leaning at an angle, with the design speed or the angle asked for.

**Example:** A curve of radius 100 m is banked for a car at 20 m/s with no friction needed. What is the angle? (A) 12° (B) 22° (C) 35° (D) 45°

**Approach:** on a bank with no friction, tanθ = v²/(rg). Nothing else is needed, and the mass is not in it.

**Answer:** tanθ = 400/(100 × 10) = 0.4, so θ = 22°, choice B. Trap: turning the ratio upside down, or using g·r/v². Check the size: a steeper bank belongs to a faster curve.

## C6. Gravity on another planet

**Looks like:** "a planet has twice the mass and twice the radius of Earth. What is g there?"

**Example:** Planet X has 2× Earth's mass and 2× Earth's radius. Its surface gravity compared with Earth's is (A) the same (B) twice (C) half (D) four times

**Approach:** g = GM/r². The mass is on top, the radius squared is underneath. Write the ratio: (2M)/(2r)² = 2/4 = ½.

**Answer:** C, about 5 m/s². Trap: D, by forgetting to square the radius. The squared radius is the favourite mistake on this paper.

## C7. Satellites: speed and period

**Looks like:** "a satellite orbits at 4 times the radius. How does its period compare?"

**Example:** Satellite B orbits at 4 times the orbital radius of satellite A. The period of B, compared with A, is (A) 2× (B) 4× (C) 8× (D) 16×

**Approach:** T² ∝ r³, so T ∝ r^(3/2). Raise the ratio to the power 1.5. Speed goes the other way: v = √(GM/r), so v ∝ 1/√r and a wider orbit is slower.

**Answer:** 4^1.5 = 8, choice C. Trap: 4 as a straight ratio, or 16 from squaring. Periods go as r to the three halves.

## C8. The mass of the thing being orbited

**Looks like:** an orbit radius with a period or a speed, and "find the mass of the star or the planet".

**Example:** A planet orbits a star at 1.5 × 10¹¹ m with a speed of 3.0 × 10⁴ m/s. What is the star's mass? (A) 1.0 × 10³⁰ kg (B) 2.0 × 10³⁰ kg (C) 4.0 × 10³⁰ kg (D) 6.0 × 10³⁰ kg

**Approach:** gravity is the centripetal force: GMm/r² = mv²/r. The small mass cancels and M = v²r/G. Use G = 6.7 × 10⁻¹¹.

**Answer:** M = (9 × 10⁸)(1.5 × 10¹¹)/(6.7 × 10⁻¹¹) = 2.0 × 10³⁰ kg, choice B. Trap: keeping the small mass, or using v = 2πr/T with a badly worked period. Do it in powers of ten and the right answer stands out.

# The shape of the paper

| Area | Questions | What to do |
|---|---|---|
| Kinematics and graphs | 5-6 | moves K1 to K8, about 2 minutes each |
| Dynamics: forces, friction, inclines, pulleys | 8-10 | draw a free body every time |
| Projectiles | 5-6 | split into v_x and v_y first |
| Circular motion and gravitation | 4-6 | find the force that points to the centre |

Eight to ten questions come in blocks that share one setup. Read that setup twice, write the shared numbers once, then the block goes fast.

Six to eight questions have expressions as the answers. Do not calculate. Cancel, rearrange, and check the units.

# The five mistakes that cost the most marks

1. Using the diameter where the radius belongs, or the other way round.
2. Forgetting that the normal force on an incline is mg·cosθ, and adding friction instead of taking it away.
3. Believing a heavier object falls faster, or that a sideways push makes something land later.
4. Swapping sin and cos, or using the angle to the vertical when the question gives the angle to the horizontal.
5. Saying the speed is zero at the top of a throw. Only the vertical part is zero.

# Answers to the examples

K1 B · K2 B · K3 C · K4 D · K5 A · K6 C · K7 20 m/s, 28 m/s, 4 s, 80 m · K8 15 s, 45 m, 5 m/s.

D1 B · D2 A · D3 C · D4 C · D5 A · D6 2 m/s² and 48 N · D7 C · D8 C · D9 D.

P1 C · P2 B · P3 80 m, 8 s, 240 m · P4 B.

C1 B · C2 D · C3 A · C4 B · C5 B · C6 C · C7 C · C8 B.
