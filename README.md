# Save the Egg — NUS MIEC 2021

A 3D-printed egg-protection device developed by Team CS4 from Singapore Polytechnic for the NUS Materials Innovation and Engineering Challenge 2021. Inspired by spacecraft landing structures, the design combines a supported egg enclosure, a snap-fit cap and flexure landing legs.

**Result:** 1st Runner-up, Polytechnic Category · 2.4 m recorded in the [official competition results](https://cde.nus.edu.sg/mse/event-detail/materials-innovation-and-engineering-2021/).

**Status:** Completed competition project, 2021. This repository preserves the design story, native Fusion file, model views and competition photographs.

[My contribution](#my-contribution) · [Why flexure landing legs](#why-flexure-legs)

| The printed device | The Fusion assembly |
| --- | --- |
| ![Printed egg-drop device photographed for the original team website](assets/images/website-printed-prototype.png) | ![Fusion model showing the supported enclosure and compliant landing legs](assets/images/cad-landing-gear-view.jpg) |

**[Explore the original team website](https://cs4fromsp.wixsite.com/nusmiec2021)** · [Explore the 3D model](https://ichat2283.autodesk360.com/g/shares/SH35dfcQT936092f0e43fc2d2e148baf790a) · [Download the Fusion file](hardware/cad/egg-drop-product.f3d) · [Official results](https://cde.nus.edu.sg/mse/event-detail/materials-innovation-and-engineering-2021/)

## The challenge

How could a printed structure protect an egg during a drop? Our team explored a spacecraft-inspired approach, combining a structure that held the egg in position with landing legs intended to cushion contact with the ground.

The project brought together mathematical reasoning, structural design, Fusion 360 modelling, 3D printing and physical drop testing.

## From spacecraft inspiration to an egg enclosure

The starting point was a landing problem: a spacecraft needs to protect what it carries when it reaches the ground. We explored that idea at the scale of an egg, separating the structure that held it in place from the legs that would meet the landing surface.

Our [original website](https://cs4fromsp.wixsite.com/nusmiec2021) records the concept in four steps:

| Step | Reference idea | How it appears in our design |
| --- | --- | --- |
| 1. Cushion the landing | Spacecraft landing structures | An enclosure raised above the ground on landing legs |
| 2. Fit the egg snugly | A circular space around the egg | A central support ring, surrounding beams and a closing cap |
| 3. Support the enclosure | Beams around a lander's structure | Support beams at the vertices of the base |
| 4. Introduce flexibility | Hybrid flexure geometry | Repeated compliant sections in the landing legs |

### References behind the concept

<table>
  <tr><th>Spacecraft landing structure</th><th>Support-beam arrangement</th><th>Hybrid flexure reference</th></tr>
  <tr>
    <td><img src="assets/images/reference-spacecraft-landers.png" width="280" alt="Third-party spacecraft lander reference from the team's original ideation gallery"></td>
    <td><img src="assets/images/reference-lander-supports.png" width="280" alt="Third-party lander diagram labelling its decks, panels, landing gear and footpads"></td>
    <td><img src="assets/images/reference-hybrid-flexure.png" width="170" alt="Third-party reference illustrating repeated diamond-shaped flexure sections"></td>
  </tr>
</table>

*These are inspiration references from the original website, not models designed by our team. The website credits its spacecraft references to [Team Indus Moonshot](https://medium.com/teamindus/structural-evolution-of-the-teamindus-spacecraft-that-will-land-on-the-moon-b5aa6bc73ccc) and embeds [Precision Engineering, University of Twente's flexure-joint video](https://www.youtube.com/watch?v=4fFH2RHpcTY). See [media sources](docs/media-sources.md) for attribution and the distinction between reference material and our own work.*

## My contribution

I worked on the calculations and geometric design of the flexure landing gear and lower structure, exploring how the device could cushion impact during landing. I coordinated these with my teammates' upper enclosure design so the assembled structure held the egg snugly while providing protection during the drop.

The upper enclosure was developed by my teammates, and we brought the upper and lower designs together as one assembly. The photographs, CAD model and competition result are credited to the full team.

## How the design works

| Part | Intended role |
| --- | --- |
| Flexure landing legs | Deform during landing to help cushion the impact |
| Lower structure | Connect the landing gear to the central egg support |
| Central support ring and surrounding beams | Position the egg within the structure and limit unwanted movement |
| Snap-fit cap | Close the upper enclosure and help keep the egg securely positioned |

### The enclosure and the lower structure

The egg sits in the centre on a circular ring. The backs of the surrounding support beams and the snap-fit cap keep it in place, as described on the original website. Below it, the lower frame connects the enclosure to the flexure legs.

| Enclosure and central supports | Lower frame, support ring and landing legs |
| --- | --- |
| ![Elevated Fusion view showing the top cap, support beams and central rings](assets/images/cad-assembly-view.jpg) | ![Underside Fusion view showing the lower structure, circular support and flexure landing legs](assets/images/cad-underside-view.jpg) |

*Screenshots captured from the Fusion viewer linked on the original website. The native design archive is available in [`hardware/cad/`](hardware/cad/).*

### Why flexure legs?

The repeated geometry gives the landing legs a way to deform rather than making the entire device rigid. The design intent was to provide movement during landing while keeping the egg supported within its enclosure.

The underlying mechanics are that a falling device has energy to manage on impact, and allowing deformation provides a distance over which it can slow down. My work focused on the calculations and geometry for this lower assembly. The original calculation sheets are not included here, so the model and drop-test outcome should not be read as a quantified force or stress validation.

## Design decisions and learnings

**Treating the landing gear and enclosure as one system.** My lower structure had to work with my teammates' upper design. Cushioning the landing and holding the egg securely were connected requirements; the parts needed to fit together around the egg.

**Giving different parts different jobs.** The beam-supported enclosure held the egg in place, while the flexure legs were intended to accommodate movement at landing. The design combined support and compliance rather than applying the same geometry throughout.

**Taking the design into a physical test.** The printed prototype let the team test the assembled design through actual drops. The reported outcome applies to those trials; it does not establish reliability for every landing orientation or repeated use.

## Testing and outcome

The [original team website](https://cs4fromsp.wixsite.com/nusmiec2021) reports that the device protected its enclosed egg through drops from **2 m and 2.4 m**. NUS's [official results](https://cde.nus.edu.sg/mse/event-detail/materials-innovation-and-engineering-2021/) list **Singapore Polytechnic's CS4 as first runner-up at 240 cm** in the Polytechnic Category.

[![Preview from the original website's product-performance video showing the printed device being handled](assets/images/website-test-preview.jpg)](https://cs4fromsp.wixsite.com/nusmiec2021)

**[Watch the original demonstration on the team website](https://cs4fromsp.wixsite.com/nusmiec2021)** — select **Product** and scroll to **Product Performance**. The image above is the original video's preview; it links to the website rather than a separate video upload.

![Display photograph showing the egg-protection device at the upper right beside the team's Silver Technical Award](assets/images/prototype-and-award.jpg)

*The egg-drop device is at the upper right of the display. The award is labelled Silver Technical Award; the official results identify the team's placing as first runner-up.*

<details>
<summary>Competition design graphic</summary>

![Team CS4 competition graphic showing the printed egg-protection device](assets/images/competition-design.jpg)

</details>

## Project files and references

- [`hardware/cad/egg-drop-product.f3d`](hardware/cad/egg-drop-product.f3d): the native Fusion archive supplied for this project.
- [`hardware/README.md`](hardware/README.md): opening the design and understanding the available CAD material.
- [`assets/images/`](assets/images/): model screenshots, website project media, credited inspiration references and competition photographs.
- [Original team website](https://cs4fromsp.wixsite.com/nusmiec2021): the project explanation, ideation references and embedded Fusion model.
- [Shared Fusion model](https://ichat2283.autodesk360.com/g/shares/SH35dfcQT936092f0e43fc2d2e148baf790a): the model linked from the original website; it is hosted externally.
- [Official NUS competition page](https://cde.nus.edu.sg/mse/event-detail/materials-innovation-and-engineering-2021/): competition context and published results.
- [Media sources](docs/media-sources.md): provenance of the photographs included here.

The original calculation sheets, print settings and separate STL exports are not included. The Fusion archive preserves the available design; it has not been reprinted or mechanically retested for this portfolio release.

## Team and acknowledgements

**Team CS4, Singapore Polytechnic:** Andrew Sim, Tan Min Jin Albie, Lian Zhi Yao and Pang Da Quan Darius.

**Lecturer in charge:** Dr Noel Kristian.

**Competition:** NUS Materials Innovation and Engineering Challenge 2021, Polytechnic Category.

![Team members with their medals and the competition award, alongside staff](assets/images/team-award-photo.jpg)

The design and outcome document a collaborative student competition project. My individual contribution is described above. The spacecraft and flexure illustrations are third-party inspiration references, retained with attribution from the original website; they are distinct from the team's printed device and Fusion model.
