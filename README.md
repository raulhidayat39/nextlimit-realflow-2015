<h1 align="center">Nextlimit Realflow 2015 - Fluid and Dynamics Simulation Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-6366f1?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Nextlimit Realflow 2015 - fluid simulation, Hybrido solver, rigid body dynamics, mesh generation</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Nextlimit Realflow 2015 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Get Started on Windows</h2>

<p align="center">
  <a href="https://raulhidayat39.github.io/nextlimit-realflow-2015/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## In 60 seconds

* Nextlimit Realflow 2015 is a fluid and dynamics simulation tool built around the Hybrido solver for large-scale liquid effects.
* On day one you open a sample scene, add a Hybrido domain, and press the simulation button to watch fluid fill it.
* After the solve finishes, you build a mesh from the particles and export it to your 3D application.

## First 3 clicks

1. Click **File > Open Project** and load a scene from the **Realflow 2015 examples** folder to see a working setup.
2. Press **F9** to open the Simulation panel, then click **Simulate** to run the loaded scene.
3. Click **Mesh > Build Mesh** in the toolbar to convert the finished particles into a polygon mesh.
​
## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New project |
| Ctrl+S | Save scene |
| Ctrl+O | Open project |
| F9 | Open Simulation panel |
| F5 | Start or resume simulation |
| F6 | Pause simulation |
| Space | Play or pause timeline |
| Ctrl+B | Build mesh from particles |
| Ctrl+Shift+C | Open command console |
| Ctrl+R | Reset scene to frame start |

## Next steps

* **Customize the output folder** - Point the project paths at a fast drive before running long Hybrido solves.
* **Tune the Hybrido domain** - Adjust cell size and resolution to balance detail against simulation time.
* **Export meshes to your DCC** - Try the Alembic and FBX exporters to bring results into your 3D application.

## FAQ

### Can I run Hybrido and rigid body dynamics in the same scene?
Yes. Realflow 2015 lets a single scene contain one Hybrido domain alongside rigid bodies, and the two can interact through the dynamic objects you add to the fluid.

### How do I get a mesh after a simulation finishes?
Use the mesh panel to create a mesh from the particle cache, set the polygon size and filter values, then press build. The resulting mesh is saved alongside the scene.

### Where are the example scenes stored?
The installer places the sample projects in the examples folder inside the Realflow 2015 program directory. Open them from the project dialog to study the solver settings.
​
## Notes

Nextlimit Realflow is a trademark of Next Limit Technologies. This page describes Realflow 2015 for Windows and is not affiliated with or endorsed by Next Limit Technologies. Feature names and interface labels belong to their respective owners.

<!-- m:2a9d38ec1b -->
