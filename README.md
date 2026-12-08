# Duckietown contributions

Since 2024, I've helped develop the [Duckiebot](https://docs.duckietown.com/ente/duckietown-manual/09-db-opmanual-intro/db-opmanual-intro.html) ([DB-J kit](https://get.duckietown.com/products/duckiebot-db21)) and the [Duckiematrix](https://docs.duckietown.com/ente/duckietown-manual/50-duckiematrix/introduction-to-the-duckiematrix-virtual-environment.html), both part of [Duckietown](https://duckietown.com/), a robotics and AI ecosystem for education and research.

The Duckiebot is a small wheeled robot for learning autonomous driving. I've also helped develop the [Duckiedrone DD24](https://docs.duckietown.com/ente/opmanual-dd24/) ([DD24-C kit](https://get.duckietown.com/products/duckiedrone-dd24-c)), a small quadcopter for learning autonomous flight.

The Duckiematrix is Duckietown's simulator for developing and testing robot software. It supports physical robots as well as [virtual Duckietown robots](https://docs.duckietown.com/ente/duckietown-manual/50-duckiematrix/virtual-duckietown-robots/introduction-to-virtual-duckiebots.html) that run the full software stack without robot hardware.

I've also helped develop the [Duckietown Hub](https://hub.duckietown.com/), the web portal where users manage their accounts and [Duckietown Plans](https://hub.duckietown.com/plans/).

I've authored [280+ merged pull requests](https://github.com/search?q=org%3Aduckietown+is%3Apublic+is%3Apr+is%3Amerged+author%3Aliammcalpineduckietown+-author%3Aapp%2Fcopilot-swe-agent&type=pullrequests) across 48 public repositories and [reviewed 90+ public pull requests opened by other contributors](https://github.com/search?q=org%3Aduckietown+is%3Apublic+is%3Apr+reviewed-by%3Aliammcalpineduckietown+-author%3Aliammcalpineduckietown&type=pullrequests).

## Robot development

### 2024

I helped develop the [Duckietown Viewer](https://docs.duckietown.com/ente/duckietown-manual/20-operations/03-subsystem-testing/duckiebot-subsystem-introduction.html), a suite of apps for operating the Duckiebot and calibrating its camera. I helped update the camera driver to use [camera-to-ground calibration](https://docs.duckietown.com/ente/duckietown-manual/20-operations/04-calibrations/duckiebot-extrinsics-camera-calibration.html) data saved on the robot. I also helped design the Duckiedrone DD24's hardware.

### 2025

I helped improve [switching between manual and autonomous driving](https://docs.duckietown.com/ente/duckietown-manual/20-operations/03-subsystem-testing/make-it-move-duckiebot-keyboard-control.html) and make the Duckiebot's motion estimates reflect executed wheel commands. I also helped add timestamps to sensor and actuator messages.

I helped integrate the Duckiebot's existing [hardware checks](https://docs.duckietown.com/ente/duckietown-manual/21-testing-debugging/02-components-testing/introduction-to-hardware-component-testing.html) with the [Duckietown Postal Service](https://docs.duckietown.com/ente/duckietown-manual/04-software-tools/duckietown-postal-service-dtps.html) (DTPS), Duckietown's messaging system, while keeping them available in the Dashboard.

I helped streamline DTPS message handling and make ROS 1 camera feeds available to DTPS clients. I also helped add live sensor readings and browser access to the Duckietown Viewer.

### 2026

I helped improve Raspberry Pi camera support and add a fallback for invalid JPEG frames. I also helped add optional shared-memory transport to DTPS for local camera feeds on both robots. I helped build tools to compare shared-memory and HTTP camera feeds.

I helped expand the Duckiebot's onboard display to show detected hardware and calibration status. I also helped build the Duckietown Viewer's Graph Plotter to visualise live robot data over time.

## Simulation with the Duckiematrix

### 2025

I helped bring the [Duckiematrix Renderer to the browser](https://docs.duckietown.com/ente/duckietown-manual/50-duckiematrix/getting-started/duckiematrix-first-steps.html#common-optional-run-flags) and add browser launch support to the [Duckietown Shell](https://docs.duckietown.com/ente/duckietown-manual/10-setup/02-software/duckietown-shell-dts-installation.html) (DTS), Duckietown's command-line tool. I also helped automate the Renderer's installation at launch and improve its graphics settings.

I helped add simulated motion sensing and relay the readings, along with collision reports, to attached robots. I also helped restore robot LED control and add traffic light entities to the Duckiematrix.

I helped streamline how the simulator handles camera frames and messages. I also helped make the Engine's existing profiler available through DTS and add a command to inspect messaging topics.

### 2026

- **Simulation and Python:** I helped restore and extend [Gym mode](https://docs.duckietown.com/ente/duckietown-manual/70-developer-manual/duckiematrix/modes.html#simulation-gym-mode) so Python programs can advance a simulation step by step. I helped update the [Duckietown SDK](https://github.com/duckietown/duckietown-sdk) to synchronise robot actions and sensor readings. In [`gym-duckiematrix`](https://github.com/duckietown/gym-duckiematrix), I helped add support for stepping several robots together. I also helped rebuild the training environment for a single Duckiebot.

  I also helped update and test the Duckiebot motion model and improve simulated distance sensors.

- **Renderer and controls:** I helped improve player and spectator controls with more flexible camera views, keyboard flight for the Duckiedrone, and camera-relative controls for both robots. I also helped add a mode that renders only robot camera feeds.

  I helped connect Hub announcements to the native Renderer's existing in-world billboards and loading screen. I also helped improve the tools for releasing and installing specific Renderer versions and add support for running local or containerised builds.

- **Running locally:** I helped add DTS support for running multiple Engine instances on one computer. Separately, I helped improve startup and networking for virtual robots so users can run several on one computer. I also helped add live startup logs for both physical and virtual robots.

## Duckietown Hub

### 2025

I helped make the Hub's API more consistent and improve email verification. I also helped add Google sign-in and sign-up.

### 2026

I helped develop Stripe-backed billing, seat management, and automatic updates to software access for Duckietown Plans. I also helped expand sign-in options and give users more control over their profiles and linked accounts.

I helped build tools that let staff send account setup invitations, manage accounts in bulk, and schedule announcements for DTS and the Duckiematrix. I also helped improve the Hub's deployment and database maintenance tools.

## Developer tooling

I use [GitHub Copilot](https://github.com/features/copilot) as part of my development workflow.

### 2026

I helped build the [Duckietown Workspace](https://docs.duckietown.com/ente/duckietown-manual/10-setup/00-computer/setup-duckietown-workspace.html), a prebuilt VS Code dev container for macOS and Windows. I helped add support for launching the native Duckietown Viewer and Renderer and managing SD cards from the Workspace terminal. These features require DTS to be installed on the host. I also helped make virtual robots in the Workspace discoverable from the host.

In DTS, I helped add support for [flashing SD cards](https://docs.duckietown.com/ente/duckietown-manual/10-setup/03-duckiebot/flashing-sd-card-duckiebot-initialization-complete.html#burning-the-sd-card-with-dts-sd-card-init) on macOS and [updating selected Duckiebot settings without reflashing](https://docs.duckietown.com/ente/duckietown-manual/10-setup/03-duckiebot/updating-duckietown-robot-sd-card.html#updating-an-initialized-sd-card).

I helped automate Workspace builds and Docker image tests in CI. I also helped add multi-architecture build support and automate macOS signing and notarisation for the desktop Duckietown Viewer.

## Documentation and education

### 2024

I helped improve the Duckiebot's [assembly instructions](https://docs.duckietown.com/ente/duckietown-manual/10-setup/03-duckiebot/assembly-instructions-duckiebot-db21j.html).

### 2025

I helped update the [Duckietown Manual](https://docs.duckietown.com/ente/duckietown-manual/welcome-to-the-duckietown-manual.html) by revising the Duckiebot's setup guides and writing [developer documentation for the Duckiematrix](https://docs.duckietown.com/ente/duckietown-manual/70-developer-manual/duckiematrix/intro.html).

### 2026

I helped add a script to check formatting in the Duckietown Manual. I also helped create three [hands-on Learning Experiences](https://docs.duckietown.com/ente/opmanual-dd24/50-learning-experiences/index.html):

- [Linux and Networking on the Duckiedrone](https://docs.duckietown.com/ente/opmanual-dd24/50-learning-experiences/supported-lxs/linux-and-networking.html)
- [ROS 2 Middleware on the Duckiedrone](https://docs.duckietown.com/ente/opmanual-dd24/50-learning-experiences/supported-lxs/middlewares-and-ros2.html)
- [Docker on the Duckiedrone](https://docs.duckietown.com/ente/opmanual-dd24/50-learning-experiences/supported-lxs/containerization-with-docker-in-duckietown.html)
