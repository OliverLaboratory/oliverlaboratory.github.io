---
layout: page
title: "People"
permalink: /members
nav: true
order: 4
---

<head>
<style>
/* General table styling */
.members-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 11pt;
}

/* Image styling */
.member-img {
    width: 120px !important; /* Fixed width for consistency */
    min-width: 120px;
    height: 120px !important; /* Fixed height for consistency */
    object-fit: cover; /* Ensures images scale proportionally */
    border: 1px solid #787878; /* Subtle border */
    border-radius: 5px; /* Rounded corners */
}

/* Prevent latex.css table borders on this table */
.members-table,
.members-table tr,
.members-table td,
.members-table th {
    border: none !important;
}

/* Table cell styling */
td {
    padding: 15px; /* More breathing room */
    vertical-align: top; /* Align text to top */
}

/* Bold names */
b {
    font-size: 12pt;
}

/* Links */
a {
    text-decoration: none;
}

/* Responsive design for mobile */
@media (max-width: 600px) {
    .members-table tr {
        display: block; /* Stack rows vertically */
        margin-bottom: 20px; /* Space between stacked entries */
    }
    .members-table td {
        display: block; /* Stack cells vertically */
        width: 100%; /* Full width on mobile */
        padding: 10px; /* Adjust padding */
    }
    .member-img {
        width: 100px; /* Slightly smaller on mobile */
        height: 100px;
        margin: 0 auto; /* Center image */
        display: block;
    }
}
</style>
</head>

<table class="members-table">
  <tr>
    <td><img src="/assets/me_lowlow.png" class="member-img" alt="Carlos Oliver"></td>
    <td><b>Carlos Oliver [<a href="https://carlosoliver.co" target="_blank">homepage</a>, <a href="https://x.com/carlosgoliver" target="_blank">@carlosgoliver</a>]</b><br>
    Principal Investigator <br>
    <i>Assistant Professor of Molecular Physiology and Biophysics</i><br>
    <i>Assistant Professor of Computer Science</i>
    </td>
  </tr>

 <tr>
    <td><img src="/assets/kaiwen.png" class="member-img" alt="Kaiwen Shi"></td>
    <td><b>Kaiwen Shi [<a href="https://kwfredshi.github.io/" target="_blank">homepage</a>]</b><br>
    <i>PhD Student in Computer Science</i>
    </td>
  </tr>

 <tr>
    <td><img src="/assets/jason.jpg" class="member-img" alt="Jason Wang"></td>
    <td><b>Jason Wang [<a href="https://jasonwang2002.github.io/" target="_blank">homepage</a>]</b><br>
    <i>MD-PhD Student (Medical Scientist Training Program)</i>
    </td>
  </tr>

 <tr>
    <td><img src="/assets/luka.jpg" class="member-img" alt="Luka Butkskhrikidze"></td>
    <td><b>Luka Butkskhrikidze [<a href="https://www.linkedin.com/in/luka-butskhrikidze-4a6bb4200/" target="_blank">homepage</a>]</b><br>
    <i>AI Engineer</i>
    </td>
  </tr>

 <tr>
    <td><img src="/assets/angela.jpg" class="member-img" alt="Angela Milkowski"></td>
    <td><b>Angela Milkowski</b><br>
    <i>Quantitative & Chemical Biology (QCB) Rotation Student</i>
    </td>
  </tr>

 <tr>
    <td><img src="/assets/aoyang.jpg" class="member-img" alt="Aoyang (Roland) Liu"></td>
    <td><b>Aoyang (Roland) Liu [<a href="https://rolandliuay.github.io/" target="_blank">homepage</a>]</b><br>
    <i>Undergraduate Researcher</i>
    </td>
  </tr>

</table>

# Alumni

<table class="members-table">
  <tr>
    <td><img src="/assets/allen.png" class="member-img" alt="Allen Wang"></td>
    <td><b>Allen Wang [<a href="https://xwang112358.github.io/" target="_blank">homepage</a>]</b><br>
    <i>Graduate Student at Yale University</i>
    </td>
  </tr>
  <tr>
    <td></td>
    <td><b>Alex Lin</b><br>
    <i>Graduate Student at MIT</i>
    </td>
  </tr>
</table>

# Collaborators

<style>
#collab-map { position: relative; width: 100%; border: 1px solid #787878; border-radius: 5px; overflow: hidden; line-height: 0; }
#collab-map img { width: 100%; height: auto; display: block; margin: 0; border: 0; }
#collab-map svg { position: absolute; top: 0; left: 0; width: 100%; height: 100%; }
#collab-map circle { fill: #c0392b; stroke: #fff; stroke-width: 1.5; cursor: pointer; }
#collab-map circle:hover, #collab-map circle.active { fill: #7b1d13; }
#collab-tip { position: absolute; display: none; transform: translate(-50%, -100%); margin-top: -10px; padding: 5px 9px; background: #333; color: #fff; font-size: 10pt; line-height: 1.3; border-radius: 4px; white-space: nowrap; pointer-events: none; }
#collab-list { font-size: 11pt; margin-top: 10px; }
</style>
<div id="collab-map">
  <img src="/assets/world_map.svg" alt="World map of collaborators">
  <svg viewBox="0 0 1000 394.4" preserveAspectRatio="none"></svg>
  <div id="collab-tip"></div>
</div>
<ul id="collab-list"></ul>
<script>
// To add a collaborator: append a line to this list.
var collaborators = [
  {name: "Vincent Mallet", place: "Paris, France", lat: 48.8566, lng: 2.3522},
  {name: "Jérôme Waldispühl", place: "Montréal, Canada", lat: 45.5017, lng: -73.5673},
  {name: "Juan G. C. Carvajal Patiño", place: "Colombia", lat: 4.7110, lng: -74.0721},
  {name: "Allen Wang", place: "Yale University, New Haven, USA", lat: 41.3083, lng: -72.9279}
];
(function () {
  // assets/world_map.svg is an equirectangular map: 1000 units wide, latitudes 84 to -58.
  var box = document.getElementById('collab-map');
  var svg = box.querySelector('svg');
  var tip = document.getElementById('collab-tip');
  var list = document.getElementById('collab-list');
  var active = null;
  function hide() { tip.style.display = 'none'; if (active) active.classList.remove('active'); active = null; }
  collaborators.forEach(function (c) {
    var x = (c.lng + 180) / 360 * 1000, y = (84 - c.lat) / 360 * 1000;
    var dot = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
    dot.setAttribute('cx', x); dot.setAttribute('cy', y); dot.setAttribute('r', 6);
    function show() {
      hide();
      tip.innerHTML = '<b></b><br>';
      tip.firstChild.textContent = c.name;
      tip.appendChild(document.createTextNode(c.place));
      tip.style.left = (x / 10) + '%'; tip.style.top = (y / 394.4 * 100) + '%';
      tip.style.display = 'block';
      dot.classList.add('active'); active = dot;
    }
    dot.addEventListener('mouseenter', show);
    dot.addEventListener('mouseleave', hide);
    dot.addEventListener('click', function (e) { e.stopPropagation(); show(); });
    svg.appendChild(dot);
    var li = document.createElement('li');
    li.textContent = c.name + ' — ' + c.place;
    li.addEventListener('mouseenter', show);
    li.addEventListener('mouseleave', hide);
    list.appendChild(li);
  });
  document.addEventListener('click', hide);
})();
</script>

# Open Positions

Hiring at all levels. Please contact me with your CV and project ideas: carlos.oliver@vanderbilt.edu
