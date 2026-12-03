# Friendly Party Rental — Warehouse 3D

A standalone, interactive, photo-informed reference model of the recognizable Minoa warehouse showroom and exterior. Open `index.html` in a modern browser with WebGL enabled. No package install, external libraries, server, account, API key, or paid service is required.

## Controls

- **Showroom:** orbit and zoom a cutaway view of the modeled showroom.
- **Exterior:** view the brick facade, gable, sign, front entrance and garage door.
- **Floor plan:** top-down view of the approximate footprint.
- **Walk inside:** look around by dragging; move with WASD, arrow keys, or the on-screen arrows.
- **Edit layout:** choose a furniture item, change its offsets or rotation, then save locally or export/import JSON.
- **Thermal curtain:** switch on a visual-only concept across the assumed interior walkthrough opening.

## Reference and limits

The exterior and furnished showroom are reconstructed from supplied photographs and a short walkthrough video. Recognizable features include the flower wall, two gold throne chairs, overhead loft storage, central metal post, dark linen racks, display tables, ring-light booth, desk, and concession machines. The photographs and video themselves are not published in this repository.

The 30 × 40 ft starting footprint is an assumption that matches the previously reported approximate 1,200 sq ft area; width, length, ceiling height, room proportions, door positions, unseen storage and loft dimensions have not been measured. Geometry is stylized, not photogrammetry. First-person movement is constrained to the modeled showroom but does not check furniture collisions. This is not a structural drawing, evacuation plan or installation recommendation. Do not obstruct exits or install a curtain or heater based on this model alone.

Changes are saved in your browser, not to a shared backend. Export a JSON file to transfer layout changes between devices.

## Local serving (optional)

Run `python3 -m http.server 8080` from the repository directory and open `http://localhost:8080`. You can also open the HTML directly. A static host can serve the same file if you decide to publish it.

This repository contains a reference model only; no live hosting or paid service is provisioned.
