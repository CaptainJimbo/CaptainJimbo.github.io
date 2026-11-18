---
published: true
layout: page
permalink: /teaching/
title: teaching
description: Σημειώσεις και υλικό Φυσικής και Χημείας ανά τάξη.
nav: true
nav_order: 6
---

<style>
  .teach-group { color: var(--global-theme-color); margin: 1.9rem 0 0.7rem; letter-spacing: 0.04em; font-size: 1.08em; }
  .teach-rows { display: grid; grid-template-columns: repeat(auto-fill, minmax(340px, 1fr)); gap: 0.8rem; }
  .teach-row { display: flex; align-items: center; gap: 1.1rem; border: 1px solid var(--global-divider-color, #e3e3e3); border-radius: 12px; padding: 0.6rem 0.85rem; text-decoration: none; color: inherit; transition: transform .13s ease, box-shadow .13s ease, border-color .13s ease; }
  .teach-row:hover { transform: translateY(-2px); box-shadow: 0 5px 16px rgba(0,0,0,0.08); border-color: var(--global-theme-color); text-decoration: none; }
  .teach-thumb { width: 140px; height: 140px; flex: 0 0 140px; object-fit: cover; border-radius: 10px; display: block; }
  .teach-row h3 { margin: 0 0 0.2rem; color: var(--global-theme-color); font-size: 1.08em; line-height: 1.25; }
  .teach-row p { margin: 0; color: var(--global-text-color-light, #666); font-size: 0.84em; line-height: 1.35; }
  .teach-chip { display: inline-block; font-size: 0.66em; font-weight: 600; letter-spacing: 0.03em; vertical-align: middle; border: 1px solid var(--global-theme-color); color: var(--global-theme-color); border-radius: 999px; padding: 0.06rem 0.5rem; margin-left: 0.35rem; }
  .teach-row.students { border-style:dashed; }
  .teach-ico { width:140px; height:140px; flex:0 0 140px; border-radius:10px; display:grid; place-items:center; background:var(--global-theme-color); }
  .teach-ico svg { width:64px; height:64px; stroke:#fff; fill:none; stroke-width:2; stroke-linecap:round; stroke-linejoin:round; }
</style>

Σημειώσεις και υλικό **Φυσικής** και **Χημείας** ανά τάξη, οργανωμένα κατά το επίσημο σχολικό βιβλίο. Διάλεξε μάθημα:

<div class="teach-rows">
<a class="teach-row" href="{{ '/teaching/study-hacks/' | relative_url }}"><img class="teach-thumb" src="{{ '/assets/img/teach-hacks.jpg' | relative_url }}" alt="Πώς να διαβάζεις — Studying Hacks" loading="lazy"><div><h3>Πώς να διαβάζεις — Studying Hacks</h3><p>Μέθοδος Feynman, βήματα Pólya & τι να κάνεις όταν κολλάς.</p></div></a>
</div>

<h2 class="teach-group">Γυμνάσιο</h2>
<div class="teach-rows">
<a class="teach-row" href="{{ '/teaching/b-gymnasiou/' | relative_url }}"><img class="teach-thumb" src="{{ '/assets/img/teach-bgym.jpg' | relative_url }}" alt="Φυσική Β′ Γυμνασίου" loading="lazy"><div><h3>Φυσική Β′ Γυμνασίου</h3><p>Σημειώσεις ανά κεφάλαιο & διαδραστικές προσομοιώσεις PhET.</p></div></a>
<a class="teach-row" href="{{ '/teaching/chem-b-gymnasiou/' | relative_url }}"><img class="teach-thumb" src="{{ '/assets/img/teach-chem-bgym.jpg' | relative_url }}" alt="Χημεία Β′ Γυμνασίου" loading="lazy"><div><h3>Χημεία Β′ Γυμνασίου</h3><p>Σημειώσεις ανά κεφάλαιο & διαδραστικές προσομοιώσεις PhET.</p></div></a>
<a class="teach-row" href="{{ '/teaching/g-gymnasiou/' | relative_url }}"><img class="teach-thumb" src="{{ '/assets/img/teach-ggym.jpg' | relative_url }}" alt="Φυσική Γ′ Γυμνασίου" loading="lazy"><div><h3>Φυσική Γ′ Γυμνασίου</h3><p>Σημειώσεις ανά κεφάλαιο & διαδραστικές προσομοιώσεις PhET.</p></div></a>
<a class="teach-row" href="{{ '/teaching/chem-g-gymnasiou/' | relative_url }}"><img class="teach-thumb" src="{{ '/assets/img/teach-chem-ggym.jpg' | relative_url }}" alt="Χημεία Γ′ Γυμνασίου" loading="lazy"><div><h3>Χημεία Γ′ Γυμνασίου</h3><p>Σημειώσεις ανά κεφάλαιο, προσομοιώσεις PhET & ασκήσεις με λύσεις.</p></div></a>
</div>

<h2 class="teach-group">Λύκειο</h2>
<div class="teach-rows">
<a class="teach-row" href="{{ '/teaching/a-lykeiou/' | relative_url }}"><img class="teach-thumb" src="{{ '/assets/img/teach-alyk.jpg' | relative_url }}" alt="Φυσική Α′ Λυκείου" loading="lazy"><div><h3>Φυσική Α′ Λυκείου</h3><p>Τυπολόγιο, προσομοιώσεις PhET & επιλεγμένες ασκήσεις ανά ενότητα, με θέματα προετοιμασίας εξετάσεων.</p></div></a>
<a class="teach-row" href="{{ '/teaching/chem-a-lykeiou/' | relative_url }}"><img class="teach-thumb" src="{{ '/assets/img/teach-chem-alyk.jpg' | relative_url }}" alt="Χημεία Α′ Λυκείου" loading="lazy"><div><h3>Χημεία Α′ Λυκείου</h3><p>Σημειώσεις ανά κεφάλαιο, προσομοιώσεις PhET & ασκήσεις με λύσεις.</p></div></a>
<a class="teach-row" href="{{ '/teaching/b-lykeiou/' | relative_url }}"><img class="teach-thumb" src="{{ '/assets/img/teach-blyk.jpg' | relative_url }}" alt="Φυσική Β′ Λυκείου" loading="lazy"><div><h3>Φυσική Β′ Λυκείου <span class="teach-chip">Γενική Παιδεία</span></h3><p>Γενικής Παιδείας — ηλεκτρισμός, φως & ατομικά φαινόμενα: σημειώσεις ανά ενότητα, προσομοιώσεις PhET & ασκήσεις με λύσεις.</p></div></a>
<a class="teach-row" href="{{ '/teaching/b-lykeiou-pros/' | relative_url }}"><img class="teach-thumb" src="{{ '/assets/img/teach-blyk-pros.jpg' | relative_url }}" alt="Σέλας (aurora borealis) πάνω από δάσος — Φυσική Β′ Λυκείου Προσανατολισμού" loading="lazy"><div><h3>Φυσική Β′ Λυκείου <span class="teach-chip">Προσανατολισμός</span></h3><p>Θετικών Σπουδών — όλη η ύλη: κινήσεις, ορμή, αέρια, θερμοδυναμική &amp; πεδία, με λυμένα θέματα από την Τράπεζα Θεμάτων.</p></div></a>
</div>

<h2 class="teach-group">IGCSE · Pre-IGCSE</h2>
<div class="teach-rows">
<a class="teach-row" href="{{ '/teaching/igcse-maths/' | relative_url }}"><img class="teach-thumb" src="{{ '/assets/img/teach-igcse.svg' | relative_url }}" alt="IGCSE Maths & Pre-IGCSE" loading="lazy"><div><h3>IGCSE Maths <span class="teach-chip">Edexcel</span></h3><p>Key points per chapter &amp; downloadable exercise sheets with full solutions — Higher Tier, plus the Year 8 and Year 9 courses before it (English).</p></div></a>
</div>

<h2 class="teach-group">International Baccalaureate</h2>
<div class="teach-rows">
<a class="teach-row" href="{{ '/teaching/ib-physics-hl/' | relative_url }}"><img class="teach-thumb" src="{{ '/assets/img/teach-ib.jpg' | relative_url }}" alt="IB Physics SL & HL" loading="lazy"><div><h3>IB Physics SL &amp; HL</h3><p>Notes &amp; worked examples by syllabus topic (English).</p></div></a>
</div>

<h2 class="teach-group">Για τους μαθητές μου</h2>
<div class="teach-rows">
<a class="teach-row students" href="{{ '/teaching/students/' | relative_url }}"><span class="teach-ico"><svg viewBox="0 0 32 32" aria-hidden="true"><rect x="7" y="14" width="18" height="13" rx="3"/><path d="M11 14v-4a5 5 0 0 1 10 0v4"/><circle cx="16" cy="20.5" r="1.6" fill="#fff" stroke="none"/></svg></span><div><h3>Χώρος μαθητών <span class="teach-chip">με σύνδεση</span></h3><p>Τράπεζες ασκήσεων με φίλτρα, απαντήσεις &amp; εκτύπωση — Φυσική Β′ Λυκείου Προσανατολισμού και IB Physics. Μόνο για τους μαθητές μου.</p></div></a>
</div>
