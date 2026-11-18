---
layout: page
permalink: /teaching/ib-physics-hl/practice/
title: IB Physics — exam-style practice
description: Original exam-style questions for IB Physics SL & HL, with worked solutions. Filter by sub-topic, type and difficulty.
nav: false
---

<style>
  .container.mt-5 { max-width: 900px; }
  .backlink { font-size: 0.85em; }
  .pf { display:flex; flex-wrap:wrap; gap:0.5rem 1.4rem; align-items:center; border:1px solid var(--global-divider-color,#e3e3e3); border-radius:10px; padding:0.8rem 1rem; margin:1.2rem 0; font-size:0.92em; }
  .pf b { margin-right:0.4rem; }
  .pf button { font:inherit; font-size:0.92em; border:1px solid var(--global-divider-color,#ccc); background:transparent; color:inherit; border-radius:14px; padding:0.1rem 0.7rem; margin:0.15rem 0.15rem 0.15rem 0; cursor:pointer; }
  .pf button.on { background:var(--global-theme-color); border-color:var(--global-theme-color); color:#fff; }
  .pcount { font-size:0.9em; color:var(--global-text-color-light,#828282); margin-bottom:0.6rem; }
  .pq { border:1px solid var(--global-divider-color,#e3e3e3); border-radius:10px; padding:1rem 1.2rem; margin:0 0 1rem; overflow-x:auto; }
  .pq .meta { display:flex; flex-wrap:wrap; gap:0.4rem; align-items:center; font-size:0.8em; color:var(--global-text-color-light,#828282); margin-bottom:0.5rem; }
  .pq .meta b { color:var(--global-text-color); font-size:1.15em; margin-right:0.3rem; }
  .pq .tag { border:1px solid var(--global-divider-color,#ccc); border-radius:10px; padding:0 0.55rem; }
  .pq .mk { font-weight:700; white-space:nowrap; }
  .pq ol.opts { list-style:upper-alpha; padding-left:1.6rem; margin:0.4rem 0; }
  .pq ol.opts li { margin:0.25rem 0; }
  .pq table { border-collapse:collapse; margin:0.6rem 0; }
  .pq td, .pq th { border:1px solid var(--global-divider-color,#ccc); padding:0.2rem 0.8rem; text-align:center; }
  .pq svg { max-width:100%; height:auto; color:var(--global-text-color); }
  .qa { margin:0.7rem 0 0; border-top:1px dashed var(--global-divider-color,#ccc); padding-top:0.5rem; }
  .qa summary { cursor:pointer; color:var(--global-theme-color); font-weight:600; font-size:0.92em; }
  .qa .sol { margin-top:0.5rem; }
</style>

<p class="backlink"><a href="{{ '/teaching/ib-physics-hl/' | relative_url }}">&larr; IB Physics SL &amp; HL</a></p>

Exam-style questions that I wrote for my students. They practise the same skills, at the same level and with the same mark allocations, as the IB papers (Paper 1A multiple choice, and structured questions as in Papers 1B and 2), but the situations and numbers are my own. Every question has a worked solution: try the question first, then open it.

More sub-topics will be added. Use $g = 9.81\ \text{m s}^{-2}$ unless told otherwise.

<div class="pf" id="pf">
  <span><b>Sub-topic</b><span id="pf-topic"></span></span>
  <span><b>Type</b><button data-f="type" data-v="mcq">Multiple choice</button><button data-f="type" data-v="structured">Structured</button></span>
  <span><b>Difficulty</b><button data-f="diff" data-v="1">1</button><button data-f="diff" data-v="2">2</button><button data-f="diff" data-v="3">3</button></span>
</div>
<div class="pcount" id="pcount"></div>

<div id="plist">

<div class="pq" data-topic="A.1" data-type="mcq" data-diff="1">
<div class="meta"><b>Question 1</b><span class="tag">A.1 Kinematics</span><span class="tag">multiple choice</span><span class="tag">difficulty 1</span><span class="mk">[1 mark]</span></div>
<p>A swimmer swims three lengths of a $50\ \text{m}$ pool in $120\ \text{s}$. What are the average speed and the magnitude of the average velocity of the swimmer for the whole swim?</p>
<table>
<tr><th></th><th>Average speed / $\text{m s}^{-1}$</th><th>Magnitude of average velocity / $\text{m s}^{-1}$</th></tr>
<tr><td>A.</td><td>0.42</td><td>0.42</td></tr>
<tr><td>B.</td><td>0.42</td><td>1.25</td></tr>
<tr><td>C.</td><td>1.25</td><td>0.42</td></tr>
<tr><td>D.</td><td>1.25</td><td>1.25</td></tr>
</table>
<details class="qa"><summary>Worked solution</summary><div class="sol">
<p>Average speed uses the total distance; average velocity uses the displacement.</p>
<p>Distance $= 3 \times 50 = 150\ \text{m}$, so average speed $= \dfrac{150}{120} = 1.25\ \text{m s}^{-1}$.</p>
<p>After three lengths the swimmer is at the opposite end from the start, so the displacement is $50\ \text{m}$ and the average velocity has magnitude $\dfrac{50}{120} = 0.42\ \text{m s}^{-1}$.</p>
<p><strong>Answer C.</strong></p>
</div></details>
</div>

<div class="pq" data-topic="A.1" data-type="mcq" data-diff="2">
<div class="meta"><b>Question 2</b><span class="tag">A.1 Kinematics</span><span class="tag">multiple choice</span><span class="tag">difficulty 2</span><span class="mk">[1 mark]</span></div>
<p>The graph shows how the velocity $v$ of a tram varies with time $t$ as it travels between two stops.</p>
<svg viewBox="0 0 440 250" width="440" font-size="13" font-family="sans-serif" role="img" aria-label="Velocity–time graph of a tram">
<g stroke="currentColor" stroke-width="0.3" opacity="0.45" fill="none"><path d="M70 32V200M100 32V200M130 32V200M160 32V200M190 32V200M220 32V200M250 32V200M280 32V200M310 32V200M340 32V200M370 32V200M400 32V200"/><path d="M40 176H400M40 152H400M40 128H400M40 104H400M40 80H400M40 56H400M40 32H400"/></g>
<path d="M40 22V200H412" fill="none" stroke="currentColor" stroke-width="1.3"/>
<path d="M40 200L160 56H310L400 200" fill="none" stroke="currentColor" stroke-width="2"/>
<g fill="currentColor" text-anchor="end"><text x="34" y="204">0</text><text x="34" y="156">4</text><text x="34" y="108">8</text><text x="34" y="60">12</text></g>
<g fill="currentColor" text-anchor="middle"><text x="100" y="217">4</text><text x="160" y="217">8</text><text x="220" y="217">12</text><text x="280" y="217">16</text><text x="340" y="217">20</text><text x="400" y="217">24</text><text x="225" y="240"><tspan font-style="italic">t</tspan> / s</text></g>
<text x="4" y="18" fill="currentColor"><tspan font-style="italic">v</tspan> / m s⁻¹</text>
</svg>
<p>What is the distance between the two stops?</p>
<ol class="opts"><li>$144\ \text{m}$</li><li>$204\ \text{m}$</li><li>$240\ \text{m}$</li><li>$288\ \text{m}$</li></ol>
<details class="qa"><summary>Worked solution</summary><div class="sol">
<p>The distance travelled is the area under a velocity–time graph. Split it into a triangle, a rectangle and a triangle:</p>
<p>$$s = \tfrac{1}{2}(8)(12) + (10)(12) + \tfrac{1}{2}(6)(12) = 48 + 120 + 36 = 204\ \text{m}$$</p>
<p>$288\ \text{m}$ is the whole rectangle $24 \times 12$, which ignores the time spent speeding up and slowing down.</p>
<p><strong>Answer B.</strong></p>
</div></details>
</div>

<div class="pq" data-topic="A.1" data-type="mcq" data-diff="2">
<div class="meta"><b>Question 3</b><span class="tag">A.1 Kinematics</span><span class="tag">multiple choice</span><span class="tag">difficulty 2</span><span class="mk">[1 mark]</span></div>
<p>A stone is thrown vertically upwards at $12\ \text{m s}^{-1}$ from a bridge. It hits the water below the bridge $3.0\ \text{s}$ later. Air resistance is negligible. What is the height of the bridge above the water?</p>
<ol class="opts"><li>$8.1\ \text{m}$</li><li>$36\ \text{m}$</li><li>$44\ \text{m}$</li><li>$80\ \text{m}$</li></ol>
<details class="qa"><summary>Worked solution</summary><div class="sol">
<p>Uniform acceleration, treating the whole flight in one step. Take upwards as positive, so $u = +12\ \text{m s}^{-1}$ and $a = -g$.</p>
<p>$$s = ut - \tfrac{1}{2}gt^2 = (12)(3.0) - \tfrac{1}{2}(9.81)(3.0)^2 = 36 - 44 = -8.1\ \text{m}$$</p>
<p>The displacement is $8.1\ \text{m}$ <em>below</em> the starting point, so the bridge is $8.1\ \text{m}$ above the water. Options B and C are the two separate terms; D adds them, which is what happens when the sign of $u$ is ignored.</p>
<p><strong>Answer A.</strong></p>
</div></details>
</div>

<div class="pq" data-topic="A.1" data-type="mcq" data-diff="2">
<div class="meta"><b>Question 4</b><span class="tag">A.1 Kinematics</span><span class="tag">multiple choice</span><span class="tag">difficulty 2</span><span class="mk">[1 mark]</span></div>
<p>A marble rolls off the edge of a horizontal table of height $1.25\ \text{m}$ and lands on the floor $0.90\ \text{m}$ from the foot of the table. Air resistance is negligible. What was the speed of the marble as it left the table?</p>
<ol class="opts"><li>$0.72\ \text{m s}^{-1}$</li><li>$1.8\ \text{m s}^{-1}$</li><li>$3.5\ \text{m s}^{-1}$</li><li>$5.0\ \text{m s}^{-1}$</li></ol>
<details class="qa"><summary>Worked solution</summary><div class="sol">
<p>Projectile motion: treat the vertical and the horizontal motion separately. They share the same time.</p>
<p>Vertical (starts with no vertical velocity): $h = \tfrac{1}{2}gt^2$, so $t = \sqrt{\dfrac{2h}{g}} = \sqrt{\dfrac{2 \times 1.25}{9.81}} = 0.505\ \text{s}$.</p>
<p>Horizontal (constant velocity): $u = \dfrac{x}{t} = \dfrac{0.90}{0.505} = 1.8\ \text{m s}^{-1}$.</p>
<p>$5.0\ \text{m s}^{-1}$ is the vertical velocity on landing, not the speed at the table.</p>
<p><strong>Answer B.</strong></p>
</div></details>
</div>

<div class="pq" data-topic="A.1" data-type="mcq" data-diff="2">
<div class="meta"><b>Question 5</b><span class="tag">A.1 Kinematics</span><span class="tag">multiple choice</span><span class="tag">difficulty 2</span><span class="mk">[1 mark]</span></div>
<p>A cyclist travelling at $5.0\ \text{m s}^{-1}$ brakes with constant deceleration and stops in a distance of $6.0\ \text{m}$. The cyclist now brakes with the same deceleration from a speed of $15\ \text{m s}^{-1}$. What is the stopping distance?</p>
<ol class="opts"><li>$6.0\ \text{m}$</li><li>$18\ \text{m}$</li><li>$36\ \text{m}$</li><li>$54\ \text{m}$</li></ol>
<details class="qa"><summary>Worked solution</summary><div class="sol">
<p>With final speed zero, $v^2 = u^2 + 2as$ gives $s = \dfrac{u^2}{2|a|}$. For the same deceleration the stopping distance is proportional to the <em>square</em> of the initial speed.</p>
<p>The speed is three times greater, so the distance is $3^2 = 9$ times greater: $9 \times 6.0 = 54\ \text{m}$.</p>
<p>$18\ \text{m}$ assumes the distance is simply proportional to the speed.</p>
<p><strong>Answer D.</strong></p>
</div></details>
</div>

<div class="pq" data-topic="A.1" data-type="mcq" data-diff="3">
<div class="meta"><b>Question 6</b><span class="tag">A.1 Kinematics</span><span class="tag">multiple choice</span><span class="tag">difficulty 3</span><span class="mk">[1 mark]</span></div>
<p>A trolley starts from rest and moves in a straight line with constant acceleration. During the third second of its motion (from $t = 2.0\ \text{s}$ to $t = 3.0\ \text{s}$) it travels $5.0\ \text{m}$. What is the acceleration of the trolley?</p>
<ol class="opts"><li>$1.1\ \text{m s}^{-2}$</li><li>$1.7\ \text{m s}^{-2}$</li><li>$2.0\ \text{m s}^{-2}$</li><li>$5.0\ \text{m s}^{-2}$</li></ol>
<details class="qa"><summary>Worked solution</summary><div class="sol">
<p>From rest, $s = \tfrac{1}{2}at^2$. The distance travelled during the third second is the distance after 3.0 s minus the distance after 2.0 s:</p>
<p>$$\tfrac{1}{2}a(3.0)^2 - \tfrac{1}{2}a(2.0)^2 = \tfrac{5}{2}a = 5.0\ \text{m} \quad\Rightarrow\quad a = 2.0\ \text{m s}^{-2}$$</p>
<p>$1.1\ \text{m s}^{-2}$ comes from treating $5.0\ \text{m}$ as the distance covered in the first three seconds.</p>
<p><strong>Answer C.</strong></p>
</div></details>
</div>

<div class="pq" data-topic="A.1" data-type="mcq" data-diff="2">
<div class="meta"><b>Question 7</b><span class="tag">A.1 Kinematics</span><span class="tag">multiple choice</span><span class="tag">difficulty 2</span><span class="mk">[1 mark]</span></div>
<p>A table-tennis ball is dropped from rest from the top of a tall building. Air resistance is <strong>not</strong> negligible and the ball reaches terminal speed before it lands. Which statement describes the acceleration of the ball during the fall?</p>
<ol class="opts"><li>It is constant and equal to $g$.</li><li>It is constant and less than $g$.</li><li>It increases from zero to $g$.</li><li>It decreases from $g$ to zero.</li></ol>
<details class="qa"><summary>Worked solution</summary><div class="sol">
<p>At the moment of release the ball is not moving, so there is no air resistance and the acceleration is $g$. As the speed increases the air resistance increases, so the resultant downward force, and with it the acceleration, gets smaller. At terminal speed the air resistance equals the weight and the acceleration is zero.</p>
<p><strong>Answer D.</strong></p>
</div></details>
</div>

<div class="pq" data-topic="A.1" data-type="structured" data-diff="2">
<div class="meta"><b>Question 8</b><span class="tag">A.1 Kinematics</span><span class="tag">structured</span><span class="tag">difficulty 2</span><span class="mk">[7 marks]</span></div>
<p>A metro train leaves a station from rest. It accelerates uniformly at $1.2\ \text{m s}^{-2}$ for $15\ \text{s}$, travels at constant speed for $40\ \text{s}$, and then decelerates uniformly, coming to rest at the next station $10\ \text{s}$ later.</p>
<p><strong>(a)</strong> Calculate the maximum speed of the train. <span class="mk">[1]</span></p>
<p><strong>(b)</strong> Sketch a velocity–time graph for the journey. Label the axes with values. <span class="mk">[2]</span></p>
<p><strong>(c)</strong> Determine the distance between the two stations. <span class="mk">[2]</span></p>
<p><strong>(d)</strong> Calculate the average speed of the train for the journey. <span class="mk">[1]</span></p>
<p><strong>(e)</strong> State the magnitude of the deceleration of the train. <span class="mk">[1]</span></p>
<details class="qa"><summary>Worked solution</summary><div class="sol">
<p><strong>(a)</strong> Uniform acceleration from rest: $v = u + at = 0 + (1.2)(15) = 18\ \text{m s}^{-1}$.</p>
<p><strong>(b)</strong> Three straight sections: from $(0, 0)$ up to $(15\ \text{s}, 18\ \text{m s}^{-1})$; horizontal to $(55\ \text{s}, 18\ \text{m s}^{-1})$; down to $(65\ \text{s}, 0)$. One mark for the shape, one for the values on both axes.</p>
<p><strong>(c)</strong> The distance is the area under the graph:</p>
<p>$$s = \tfrac{1}{2}(15)(18) + (40)(18) + \tfrac{1}{2}(10)(18) = 135 + 720 + 90 = 945\ \text{m}$$</p>
<p><strong>(d)</strong> Average speed $= \dfrac{\text{total distance}}{\text{total time}} = \dfrac{945}{65} = 14.5\ \text{m s}^{-1}$. It is not the average of the speeds in the three stages.</p>
<p><strong>(e)</strong> The gradient of the last section: $\dfrac{18}{10} = 1.8\ \text{m s}^{-2}$.</p>
</div></details>
</div>

<div class="pq" data-topic="A.1" data-type="structured" data-diff="2">
<div class="meta"><b>Question 9</b><span class="tag">A.1 Kinematics</span><span class="tag">structured</span><span class="tag">difficulty 2</span><span class="mk">[8 marks]</span></div>
<p>A long jumper leaves the ground with a speed of $9.2\ \text{m s}^{-1}$ at an angle of $22^\circ$ above the horizontal. Model the jumper as a point particle that lands at the same height as the take-off point. Air resistance is negligible.</p>
<p><strong>(a)</strong> Calculate the horizontal and the vertical components of the take-off velocity. <span class="mk">[2]</span></p>
<p><strong>(b)</strong> Show that the jumper is in the air for about $0.7\ \text{s}$. <span class="mk">[2]</span></p>
<p><strong>(c)</strong> Calculate the length of the jump. <span class="mk">[1]</span></p>
<p><strong>(d)</strong> Determine the maximum height reached above the take-off point. <span class="mk">[2]</span></p>
<p><strong>(e)</strong> In practice air resistance acts on the jumper. State the effect of air resistance on the length of the jump. <span class="mk">[1]</span></p>
<details class="qa"><summary>Worked solution</summary><div class="sol">
<p><strong>(a)</strong> Resolve the velocity:</p>
<p>$$u_x = u\cos\theta = 9.2\cos 22^\circ = 8.5\ \text{m s}^{-1} \qquad u_y = u\sin\theta = 9.2\sin 22^\circ = 3.4\ \text{m s}^{-1}$$</p>
<p><strong>(b)</strong> Vertical motion only. The jumper lands at the take-off height, so the vertical displacement is zero:</p>
<p>$$0 = u_yt - \tfrac{1}{2}gt^2 \quad\Rightarrow\quad t = \frac{2u_y}{g} = \frac{2 \times 3.45}{9.81} = 0.70\ \text{s}$$</p>
<p>In a "show that" question, give the answer to one more significant figure than the value quoted.</p>
<p><strong>(c)</strong> Horizontal motion at constant velocity: $x = u_xt = 8.53 \times 0.703 = 6.0\ \text{m}$.</p>
<p><strong>(d)</strong> At the highest point the vertical velocity is zero:</p>
<p>$$0 = u_y^2 - 2gh \quad\Rightarrow\quad h = \frac{u_y^2}{2g} = \frac{3.45^2}{2 \times 9.81} = 0.61\ \text{m}$$</p>
<p><strong>(e)</strong> The jump is shorter: air resistance reduces the horizontal velocity throughout the flight (and the time in the air is slightly less).</p>
</div></details>
</div>

<div class="pq" data-topic="A.1" data-type="structured" data-diff="3">
<div class="meta"><b>Question 10</b><span class="tag">A.1 Kinematics</span><span class="tag">structured</span><span class="tag">difficulty 3</span><span class="mk">[7 marks]</span></div>
<p>A ball X is dropped from rest from the top of a tower of height $45\ \text{m}$. A second ball Y is thrown vertically downwards from the same point $1.0\ \text{s}$ later. Both balls reach the ground at the same instant. Air resistance is negligible.</p>
<p><strong>(a)</strong> Show that X takes about $3\ \text{s}$ to reach the ground. <span class="mk">[2]</span></p>
<p><strong>(b)</strong> Calculate the speed of X just before it reaches the ground. <span class="mk">[1]</span></p>
<p><strong>(c)</strong> Determine the speed with which Y was thrown. <span class="mk">[3]</span></p>
<p><strong>(d)</strong> State and explain which ball reaches the ground with the greater speed. <span class="mk">[1]</span></p>
<details class="qa"><summary>Worked solution</summary><div class="sol">
<p>Take downwards as positive.</p>
<p><strong>(a)</strong> From rest: $s = \tfrac{1}{2}gt^2$, so $t = \sqrt{\dfrac{2s}{g}} = \sqrt{\dfrac{2 \times 45}{9.81}} = 3.03\ \text{s}$.</p>
<p><strong>(b)</strong> $v = gt = 9.81 \times 3.03 = 30\ \text{m s}^{-1}$.</p>
<p><strong>(c)</strong> Y starts $1.0\ \text{s}$ later and lands at the same instant, so it is in the air for $t_\text{Y} = 3.03 - 1.0 = 2.03\ \text{s}$. It covers the same $45\ \text{m}$:</p>
<p>$$s = ut_\text{Y} + \tfrac{1}{2}gt_\text{Y}^2 \quad\Rightarrow\quad u = \frac{s - \tfrac{1}{2}gt_\text{Y}^2}{t_\text{Y}} = \frac{45 - \tfrac{1}{2}(9.81)(2.03)^2}{2.03} = 12\ \text{m s}^{-1}$$</p>
<p><strong>(d)</strong> Y. Both fall through the same height with the same acceleration, so $v^2 = u^2 + 2gs$ gives a greater final speed for the ball that started with a non-zero speed ($v_\text{Y} = 12 + 9.81 \times 2.03 = 32\ \text{m s}^{-1}$, compared with $30\ \text{m s}^{-1}$ for X).</p>
</div></details>
</div>

<div class="pq" data-topic="A.1" data-type="structured" data-diff="2">
<div class="meta"><b>Question 11</b><span class="tag">A.1 Kinematics</span><span class="tag">structured</span><span class="tag">difficulty 2</span><span class="mk">[6 marks]</span></div>
<p>A trolley is released from rest on a sloping runway. A motion sensor records the distance $s$ the trolley has travelled at different times $t$.</p>
<table>
<tr><th>$t$ / s</th><td>0</td><td>0.20</td><td>0.40</td><td>0.60</td><td>0.80</td></tr>
<tr><th>$s$ / m</th><td>0</td><td>0.030</td><td>0.120</td><td>0.270</td><td>0.480</td></tr>
</table>
<p><strong>(a)</strong> Show, using the data, that the acceleration of the trolley is constant. <span class="mk">[2]</span></p>
<p><strong>(b)</strong> Determine the acceleration of the trolley. <span class="mk">[2]</span></p>
<p><strong>(c)</strong> Determine the instantaneous speed of the trolley at $t = 0.60\ \text{s}$. <span class="mk">[2]</span></p>
<details class="qa"><summary>Worked solution</summary><div class="sol">
<p><strong>(a)</strong> For constant acceleration from rest, $s = \tfrac{1}{2}at^2$, so $\dfrac{s}{t^2}$ must be the same for every reading:</p>
<p>$$\frac{0.030}{0.20^2} = 0.75 \qquad \frac{0.120}{0.40^2} = 0.75 \qquad \frac{0.270}{0.60^2} = 0.75 \qquad \frac{0.480}{0.80^2} = 0.75$$</p>
<p>The ratio is constant, so $s \propto t^2$ and the acceleration is constant. At least three readings should be tested.</p>
<p><strong>(b)</strong> $\dfrac{s}{t^2} = \tfrac{1}{2}a = 0.75\ \text{m s}^{-2}$, so $a = 1.5\ \text{m s}^{-2}$.</p>
<p><strong>(c)</strong> From rest, $v = at = 1.5 \times 0.60 = 0.90\ \text{m s}^{-1}$.</p>
<p>Check with the data: for constant acceleration the instantaneous speed at the middle of a time interval equals the average speed over the interval. Between $0.40\ \text{s}$ and $0.80\ \text{s}$: $\dfrac{0.480 - 0.120}{0.40} = 0.90\ \text{m s}^{-1}$.</p>
</div></details>
</div>

</div>

<script>
(function () {
  var names = { 'A.1': 'A.1 Kinematics' };
  var qs = [].slice.call(document.querySelectorAll('#plist .pq'));
  var topics = [];
  qs.forEach(function (q) { if (topics.indexOf(q.dataset.topic) < 0) topics.push(q.dataset.topic); });
  var box = document.getElementById('pf-topic');
  topics.forEach(function (t) {
    var b = document.createElement('button'); b.dataset.f = 'topic'; b.dataset.v = t; b.textContent = names[t] || t; box.appendChild(b);
  });
  var sel = { topic: [], type: [], diff: [] };
  var want = new URLSearchParams(location.search).get('topic');
  if (want && topics.indexOf(want) >= 0) sel.topic.push(want);
  function draw() {
    var n = 0, marks = 0;
    qs.forEach(function (q) {
      var ok = ['topic', 'type', 'diff'].every(function (f) { return !sel[f].length || sel[f].indexOf(q.dataset[f]) >= 0; });
      q.style.display = ok ? '' : 'none';
      if (ok) { n++; marks += parseInt((q.querySelector('.meta .mk').textContent.match(/\d+/) || [0])[0], 10); }
    });
    [].forEach.call(document.querySelectorAll('#pf button'), function (b) { b.classList.toggle('on', sel[b.dataset.f].indexOf(b.dataset.v) >= 0); });
    document.getElementById('pcount').textContent = n + (n === 1 ? ' question' : ' questions') + ' · ' + marks + ' marks';
  }
  document.getElementById('pf').addEventListener('click', function (e) {
    var b = e.target.closest('button'); if (!b) return;
    var a = sel[b.dataset.f], i = a.indexOf(b.dataset.v);
    if (i >= 0) a.splice(i, 1); else a.push(b.dataset.v);
    draw();
  });
  draw();
})();
</script>
