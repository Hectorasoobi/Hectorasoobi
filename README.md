![Hectorasoobi: software, UAV and robotics R&D, defense industry](assets/cover.png)

I'm a third-year Management Information Systems student at Işık University in Istanbul, and I work where software meets aerospace, robotics and the defense industry. I lead the aerodynamics of a hybrid drone in a six-person team, build my own rover, support TÜBİTAK research projects at INTALA LAB, and write web, mobile and 3D software.

**I'm looking for an internship in software, IT and data, or in defense and aerospace R&D.**

## Aerospace, defense and robotics

### [Eyes On Radar](https://github.com/Hectorasoobi/eyes-on-radar) · [play it in the browser](https://hectorasoobi.github.io/eyes-on-radar/)

[![The flight deck in Eyes On Radar at sunset](assets/eyes-on-radar.jpg)](https://hectorasoobi.github.io/eyes-on-radar/)

A 3D story game that runs in a browser tab. It is 1942 and you are the radar officer of an aircraft carrier: you walk the ship, mark an enemy fleet on the chart, escape when the torpedoes hit and take the last fighter off a tilting deck.

- **One ship without cuts:** from your bunk to the flight deck and the command center there is no loading screen and no teleport.
- **No game engine:** the flight physics, sea, sky, volumetric clouds and sound mixing are the project's own code, on top of Three.js.
- **How it was made:** I designed and directed it and built it with AI coding tools. The README explains how that worked.

![Eight moments from the game: cabin, morning sea, command center, alarm, storm, torpedo hit, cockpit and sunset](assets/eyes-on-radar-scenes.jpg)

`Three.js` `GLSL` `JavaScript` `Vite`

### SEMRUK 2026 · Hybrid VTOL UAV

![Concept drawing of a hybrid drone with four lift rotors and a fixed wing, next to the air flow around a wing section](assets/semruk-uav.png)

A drone that takes off vertically like a multicopter and cruises on fixed wings like an airplane. We are building it as a six-person team for the Free Mission Category of the SEMRUK 2026 International UAV Competition.

- **Aerodynamics:** I lead the analysis with CFD simulations.
- **Design and manufacturing:** 3D modelling in Onshape and Blender, then 3D printing.
- **Data and hardware:** telemetry and data analysis, and hardware procurement.
- **Funding:** I ran the sponsorship talks; the project is supported by Deneyap.

<table>
  <tr>
    <td width="50%"><img src="assets/uav-flight.png" alt="Flight path: vertical take-off, transition, cruise on the wing, vertical landing"></td>
    <td width="50%"><img src="assets/uav-design-loop.png" alt="Design loop: model, simulate, print, measure, and again"></td>
  </tr>
</table>

`CFD` `Onshape` `Blender` `3D printing` `Telemetry`

### Autonomous rover

![Concept drawing of a four-wheeled rover with a camera, sensors and a Raspberry Pi, and a planned route around obstacles](assets/rover.png)

My personal robotics project: a mobile robot built on a Raspberry Pi, with a camera and several sensors. The goal is a rover that sees an obstacle, plans a way around it and drives there by itself. Work in progress.

<table>
  <tr>
    <td width="50%"><img src="assets/rover-system.png" alt="Planned setup: camera and sensors to a Raspberry Pi, then motor driver and motors"></td>
    <td width="50%"><img src="assets/rover-decisions.png" alt="Decision loop: look, check for an obstacle, keep going or plan a route around it"></td>
  </tr>
</table>

`Raspberry Pi` `Linux` `Camera vision` `Sensors`

## Software projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Hectorasoobi/mis-internship-guide"><img src="assets/mis-internship-guide.jpg" alt="Home page of the MIS Internship Guide"></a>
      <h3><a href="https://github.com/Hectorasoobi/mis-internship-guide">MIS Internship Guide</a></h3>
      <p>A bilingual website that walks students through their mandatory internship, with a personal wizard, a working-day calculator and a 17-step process map. Built as a student assistant.</p>
      <p><code>React</code> <code>TypeScript</code> <code>Tailwind CSS</code> · <a href="https://lintern.isik.workers.dev">live site</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Hectorasoobi/lumiq-shuttle-queue-tracker"><img src="assets/lumiq.jpg" alt="Three screens of the LumiQ app"></a>
      <h3><a href="https://github.com/Hectorasoobi/lumiq-shuttle-queue-tracker">LumiQ</a></h3>
      <p>How long is the shuttle queue, and will I get a seat? A course prototype with a mobile app, a web client, a REST API and a 15-table database. Built by a team of three.</p>
      <p><code>React Native</code> <code>TypeScript</code> <code>Node.js</code> <code>SQL Server</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Hectorasoobi/fatih-galata-history-map"><img src="assets/fatih-galata-map.jpg" alt="Map of historic places in Fatih and Galata"></a>
      <h3><a href="https://github.com/Hectorasoobi/fatih-galata-history-map">Fatih &amp; Galata History Map</a></h3>
      <p>120 historic places in old Istanbul, filtered by era and type and joined into five walking routes. Exports to Google My Maps.</p>
      <p><code>JavaScript</code> <code>Leaflet</code> · <a href="https://hectorasoobi.github.io/fatih-galata-history-map/">live map</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ISIKMIS/MISY2213PROJECT"><img src="assets/footsteps-of-istanbul.jpg" alt="Home page of In the Footsteps of Istanbul"></a>
      <h3><a href="https://github.com/ISIKMIS/MISY2213PROJECT">In the Footsteps of Istanbul</a></h3>
      <p>A travel guide with the team's own photographs of the city. Built by a team of three with branches and pull requests.</p>
      <p><code>HTML</code> <code>CSS</code> <code>JavaScript</code> <code>Git</code> · <a href="https://isikmis.github.io/MISY2213PROJECT/">live site</a></p>
    </td>
  </tr>
</table>

## Experience

| Where | Role | When |
|---|---|---|
| **INTALA LAB, Işık University** | Student assistant: support for TÜBİTAK R&D projects and lab hardware | June 2026 to today |
| **Simgenet Engineering** | IT infrastructure and systems intern: servers, routers, network configuration, Debian Linux | June to July 2026 |
| **IT MIS Club, Işık University** | Management team member | August 2026 to today |

## Tools I work with

| Area | Tools |
|---|---|
| **Languages** | ![Java](https://img.shields.io/badge/Java-1E3A8A?style=flat-square&logo=openjdk&logoColor=white) ![C](https://img.shields.io/badge/C-1E3A8A?style=flat-square&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C++-1E3A8A?style=flat-square&logo=cplusplus&logoColor=white) ![C#](https://img.shields.io/badge/C%23-1E3A8A?style=flat-square) ![Python](https://img.shields.io/badge/Python-1E3A8A?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-1E3A8A?style=flat-square&logo=javascript&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-1E3A8A?style=flat-square&logo=typescript&logoColor=white) |
| **Web and data** | ![React](https://img.shields.io/badge/React-1E3A8A?style=flat-square&logo=react&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js-1E3A8A?style=flat-square&logo=threedotjs&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-1E3A8A?style=flat-square&logo=nodedotjs&logoColor=white) ![HTML and CSS](https://img.shields.io/badge/HTML_and_CSS-1E3A8A?style=flat-square&logo=html5&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL_Server-1E3A8A?style=flat-square) ![Git](https://img.shields.io/badge/Git-1E3A8A?style=flat-square&logo=git&logoColor=white) |
| **Systems** | ![Debian](https://img.shields.io/badge/Debian_Linux-1E3A8A?style=flat-square&logo=debian&logoColor=white) ![Networking](https://img.shields.io/badge/Networking_(CCNA_course)-1E3A8A?style=flat-square&logo=cisco&logoColor=white) ![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-1E3A8A?style=flat-square&logo=raspberrypi&logoColor=white) |
| **Design and modelling** | ![Blender](https://img.shields.io/badge/Blender-1E3A8A?style=flat-square&logo=blender&logoColor=white) ![Onshape](https://img.shields.io/badge/Onshape-1E3A8A?style=flat-square) ![AutoCAD](https://img.shields.io/badge/AutoCAD-1E3A8A?style=flat-square&logo=autocad&logoColor=white) ![CFD](https://img.shields.io/badge/CFD-1E3A8A?style=flat-square) |

I know the programming languages from courses and from the projects above, and I use AI tools in my work.

## A few extras

- First place in the provincial and school **VEX Robotics** competitions, and third place in the project category of **FIRST LEGO League**
- First place in the Era College **entrepreneurship** competition
- Selected twice for **Erasmus+ DiscoverEU** (2025 and 2026)
- Turkish (native), English (C2), German (B1)
