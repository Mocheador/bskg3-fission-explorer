BSkG3 fission explorer
Potential-energy surfaces and fission paths from HFB + BSkG3 obtained with MOCCa.
Fission paths obtained with PyNEB.
Fission fragment distributions obtained with BSkG3 (b20,b30) surfaces + TDGCM with FELIX.
See References for more (a lot more) details.
Adrián Sánchez-Fernández, ULB Brussels (adrian.sanchez.fernandez@ulb.be)

HOW TO VIEW
------------
No install, no server, no internet connection needed.
  1. Unpack this folder (macOS / Linux: double-click or "tar -xzf";
     Windows 11: right-click > Extract All; Windows 10: use the free
     7-Zip, or run  tar -xzf <file>  in PowerShell).
  2. Open fission-pes-explorer.html in any modern browser
     (Chrome, Firefox, Safari, Edge).
All data is local to this folder; nothing is sent anywhere.

WHAT IS INSIDE
--------------
  * 2516 nuclei (Z = 90-118, Th to Og): interactive potential-energy
    surfaces in the triaxial (beta20, beta22) and axial (beta20, beta30)
    deformation planes, from self-consistent HFB calculations with the
    BSkG3 energy density functional.
  * Fission paths on the maps: the least-action path (LAP) and the
    minimum-energy path (MEP), with the action S, the spontaneous-fission
    half-life it implies, and 1D plots of energy and effective inertia
    along beta20.
  * Fission-fragment yields Y(A) and Y(Z), before and after prompt
    neutron emission, for Th through Ds (linear or log scale).
  * Hover tooltips on every panel; nuclei, views and modes are switched
    with the buttons on the right.

FILES
-----
fission-pes-explorer.html   the app (one self-contained file, no CDNs)
index.html                  redirect for web hosting (ignore locally)
data/                       per-nucleus text tables, loaded on demand
  data/pes/*.ccc, *.cuc     PES tables (beta20, beta22 / beta20, beta30)
  data/paths/*.lap, *.mep   fission paths + action values
  data/yields/*.yld         fission-fragment yields (Th-Ds only)
