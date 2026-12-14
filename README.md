# Duckietown contributions

Since 2024, I've helped develop the [Duckiebot](https://docs.duckietown.com/ente/duckietown-manual/09-db-opmanual-intro/db-opmanual-intro.html) ([DB-J kit](https://get.duckietown.com/products/duckiebot-db21)) and the [Duckiematrix](https://docs.duckietown.com/ente/duckietown-manual/50-duckiematrix/introduction-to-the-duckiematrix-virtual-environment.html), both part of [Duckietown](https://duckietown.com/), a robotics and AI ecosystem for education and research.

The Duckiebot is a small wheeled robot for learning autonomous driving. I've also helped develop the [Duckiedrone DD24](https://docs.duckietown.com/ente/opmanual-dd24/) ([DD24-C kit](https://get.duckietown.com/products/duckiedrone-dd24-c)), a small quadcopter for learning autonomous flight.

The Duckiematrix is Duckietown's simulator for developing and testing robot software. It supports physical robots as well as [virtual Duckietown robots](https://docs.duckietown.com/ente/duckietown-manual/50-duckiematrix/virtual-duckietown-robots/introduction-to-virtual-duckiebots.html) that run the full software stack without robot hardware.

I've also helped maintain the [Duckietown Manual](https://docs.duckietown.com/ente/duckietown-manual/welcome-to-the-duckietown-manual.html), the official guide to setting up, using, and developing with Duckietown, and develop the [Duckietown Hub](https://hub.duckietown.com/), the web portal where users manage their accounts and [Duckietown Plans](https://hub.duckietown.com/plans/).

I've authored [280+ merged pull requests](https://github.com/search?q=org%3Aduckietown+is%3Apublic+is%3Apr+is%3Amerged+author%3Aliammcalpineduckietown+-author%3Aapp%2Fcopilot-swe-agent&type=pullrequests) across 48 public repositories and [reviewed 90+ public pull requests opened by other contributors](https://github.com/search?q=org%3Aduckietown+is%3Apublic+is%3Apr+reviewed-by%3Aliammcalpineduckietown+-author%3Aliammcalpineduckietown&type=pullrequests).

## Robot development

The [Duckietown Viewer](https://docs.duckietown.com/ente/duckietown-manual/20-operations/03-subsystem-testing/duckiebot-subsystem-introduction.html) offers the Image Viewer, Intrinsics Calibrator, Extrinsics Calibrator, and Graph Plotter for both Duckiebots and Duckiedrones. The Keyboard Controller and LED Controller are Duckiebot-only.

### 2024

I helped develop the Duckietown Viewer and update the camera driver to use [camera-to-ground calibration](https://docs.duckietown.com/ente/duckietown-manual/20-operations/04-calibrations/duckiebot-extrinsics-camera-calibration.html) data saved on the robot. I also helped design the Duckiedrone DD24's hardware.

### 2025

I helped improve [switching between manual and autonomous driving](https://docs.duckietown.com/ente/duckietown-manual/20-operations/03-subsystem-testing/make-it-move-duckiebot-keyboard-control.html) and make the Duckiebot's motion estimates reflect executed wheel commands. I also helped add timestamps to sensor and actuator messages.

I helped integrate the Duckiebot's existing [hardware checks](https://docs.duckietown.com/ente/duckietown-manual/21-testing-debugging/02-components-testing/introduction-to-hardware-component-testing.html) with the [Duckietown Postal Service](https://docs.duckietown.com/ente/duckietown-manual/04-software-tools/duckietown-postal-service-dtps.html) (DTPS), Duckietown's messaging system, while keeping them available in the Dashboard.

I helped streamline DTPS message handling and make ROS 1 camera feeds available to DTPS clients. I also helped add live sensor readings and browser access to the Duckietown Viewer.

### 2026

I helped improve robot hardware drivers and add a fallback for invalid JPEG frames. I also helped add optional shared-memory transport to DTPS for local camera feeds on both robots. I helped build tools to compare shared-memory and HTTP camera feeds.

I helped expand the Duckiebot's onboard display to show detected hardware and calibration status. I also helped build the Duckietown Viewer's Graph Plotter to visualise live robot data over time.

## Simulation with the Duckiematrix

### 2025

I helped bring the Unity [Duckiematrix Renderer to the browser](https://docs.duckietown.com/ente/duckietown-manual/50-duckiematrix/getting-started/duckiematrix-first-steps.html#common-optional-run-flags) using WebGL and build a WebSocket bridge to the Python Engine for control and sensor data. I also helped add browser launch support and automate Renderer installation at launch in the [Duckietown Shell](https://docs.duckietown.com/ente/duckietown-manual/10-setup/02-software/duckietown-shell-dts-installation.html) (DTS).

I helped refactor the Engine, add simulated inertial measurement unit (IMU) readings for attached robots, and relay collision reports. I also helped restore robot LED control and add traffic light entities.

I helped reuse GPU readback buffers for camera frames and reduce copying in the Engine's message transport. I also helped expose the Engine's existing profiler through DTS and add a command to inspect messaging topics.

I helped build the Renderer's Settings panel so users could save their preferences for mouse sensitivity, camera field of view, target frame rate, graphics quality, and robot camera JPEG quality. I also helped make the startup keyboard tutorial optional.

### 2026

- **Synchronous simulation:** I helped restore and extend [Gym mode](https://docs.duckietown.com/ente/duckietown-manual/70-developer-manual/duckiematrix/modes.html#simulation-gym-mode) across the Python Engine and Unity Renderer. The Engine waits for a batch of actions for robots in one scene, applies those actions before advancing physics, and collects camera, time-of-flight, and IMU data from the Renderer for the resulting step. Python clients can exchange actions and observations over network DTPS or optional local shared memory without starting the robots' full software stacks.

  I helped update the [Duckietown SDK](https://github.com/duckietown/duckietown-sdk) and add multi-robot stepping in [`gym-duckiematrix`](https://github.com/duckietown/gym-duckiematrix). I also helped rebuild its single-Duckiebot Gymnasium environment to pair each camera image with the robot pose from the same step, laying the groundwork for future work on camera-based lane following using reinforcement and imitation learning.

- **Rendering and diagnostics:** I helped add automatic Renderer reconnection after Engine restarts, a mode that renders only robot camera feeds, and live profiling for the Engine and Renderer. I also helped add regression tests for step timing, sensor capture, and connection recovery, and verify recovery in native macOS and WebGL builds.

- **Player controls and UI:** I helped add keyboard flight with altitude controls for the Duckiedrone and a switchable camera-relative control scheme for Duckiebots and Duckiedrones in third-person view. I also helped add a more distant third-person view and a detachable spectator camera for exploring the scene without moving a robot.

  I helped add on-screen prompts and show the new key bindings in the [Renderer Settings panel](https://docs.duckietown.com/ente/duckietown-manual/50-duckiematrix/getting-started/duckiematrix-first-steps.html#common-optional-run-flags). I also helped connect Hub announcements to the native Renderer's existing in-world billboards and loading screen.

- **Maps, sensors, and the virtual laboratory:** I helped refactor map loading to exchange frame data as JSON while preserving YAML support, improve simulated time-of-flight ranging and visualization with Unity shaders, and update and test the Duckiebot motion model. I also helped add support for Duckiedrone camera intrinsics calibration in the virtual laboratory, with animated takeoff, hovering, and landing.

- **Running locally:** I helped add DTS support for running multiple Engine instances on one computer, improve release and installation tooling for specific Renderer versions, and add support for launching local or containerized builds. Separately, I helped improve startup and Docker networking for running several virtual robots on one computer and add live startup logs for both physical and virtual robots.

## Duckietown Manual and learning experiences

I've authored [16 merged pull requests in the public Manual repository](https://github.com/search?q=repo%3Aduckietown%2Fduckietown-manual+is%3Apublic+is%3Apr+is%3Amerged+author%3Aliammcalpineduckietown+sort%3Aupdated-desc&type=pullrequests).

### 2024

I helped improve the Duckiebot's [assembly instructions](https://docs.duckietown.com/ente/duckietown-manual/10-setup/03-duckiebot/assembly-instructions-duckiebot-db21j.html).

### 2025

I helped document [switching from `daffy` to `ente`](https://docs.duckietown.com/ente/duckietown-manual/10-setup/02-software/duckietown-shell-dts-installation.html#dt-account-switch-profile) and write [Duckiematrix developer documentation](https://docs.duckietown.com/ente/duckietown-manual/70-developer-manual/duckiematrix/intro.html). I also helped update the simulator's installation, browser launch, and virtual robot setup guides.

### 2026

- **Setup and onboarding:** I helped reorganize [computer setup](https://docs.duckietown.com/ente/duckietown-manual/10-setup/00-computer/computer-setup.html) around native Ubuntu and the [Duckietown Workspace](https://docs.duckietown.com/ente/duckietown-manual/10-setup/00-computer/setup-duckietown-workspace.html) on macOS and Windows. I helped update the guides for installing Docker, discovering Duckiebots on the network, and [updating SD cards without reflashing](https://docs.duckietown.com/ente/duckietown-manual/10-setup/03-duckiebot/updating-duckietown-robot-sd-card.html#updating-an-initialized-sd-card).
- **Robot and simulator guides:** I helped expand the instructions for running the Duckiematrix and [virtual Duckietown robots](https://docs.duckietown.com/ente/duckietown-manual/50-duckiematrix/virtual-duckietown-robots/introduction-to-virtual-duckiebots.html), clarify how to launch the Duckietown Viewer from a Workspace, and revise Duckiebot operation and calibration guides.
- **Documentation tooling:** I helped standardize Markdown and MyST in a [280-file refactor](https://github.com/duckietown/duckietown-manual/pull/39), move reusable content into Markdown includes, and add a Python audit tool that checks formatting and include targets. I also helped fix the published site's GitHub edit links and an HTML rendering regression in a Sphinx extension.

I also helped create three hands-on [Learning Experiences (LXs)](https://docs.duckietown.com/ente/opmanual-dd24/50-learning-experiences/index.html) for the Duckiedrone:

- [Linux and Networking](https://docs.duckietown.com/ente/opmanual-dd24/50-learning-experiences/supported-lxs/linux-and-networking.html)
- [Middlewares and ROS 2](https://docs.duckietown.com/ente/opmanual-dd24/50-learning-experiences/supported-lxs/middlewares-and-ros2.html)
- [Introduction to Containerization](https://docs.duckietown.com/ente/opmanual-dd24/50-learning-experiences/supported-lxs/containerization-with-docker-in-duckietown.html) (Docker)

## Duckietown Hub

### 2025

I helped make the Hub's API more consistent and improve email verification. I also helped add Google sign-in and sign-up.

### 2026

I helped build subscription billing and seat management for Duckietown Plans using Django and Stripe, with webhooks that keep software access in sync during trials and when subscriptions pause or resume.

I helped add OAuth sign-in with Slack, LinkedIn, and Stack Overflow, along with account linking and self-service username and email changes.

I helped build tools that let staff import and manage accounts in bulk, send account setup invitations, and schedule announcements for DTS and the Duckiematrix. I also helped improve the Hub's deployment and database maintenance tools.

## Duckietown Shell and developer tooling

I use [GitHub Copilot](https://github.com/features/copilot) as part of my development workflow, and I review and test generated changes.

### 2025

I helped add descriptions for built-in DTS commands, improve dependency installation in the Shell's virtual environments, and fix command-set updates on first run.

### 2026

I helped prevent package import conflicts in DTS command sets and standardize argument handling when one command calls another. I helped apply that shared logic to data and development commands.

I helped build the [Duckietown Workspace](https://docs.duckietown.com/ente/duckietown-manual/10-setup/00-computer/setup-duckietown-workspace.html), a prebuilt VS Code dev container for macOS and Windows. I helped extend DTS so commands run from the Workspace terminal can launch the native Duckietown Viewer and Renderer or manage SD cards on the host. Those operations require DTS to be installed on the host. I also helped make virtual robots in the Workspace discoverable from the host.

In DTS, I helped add support for [flashing SD cards](https://docs.duckietown.com/ente/duckietown-manual/10-setup/03-duckiebot/flashing-sd-card-duckiebot-initialization-complete.html#burning-the-sd-card-with-dts-sd-card-init) on macOS and [updating selected Duckiebot settings without reflashing](https://docs.duckietown.com/ente/duckietown-manual/10-setup/03-duckiebot/updating-duckietown-robot-sd-card.html#updating-an-initialized-sd-card).

I helped automate Workspace builds and Docker image tests in CI. I also helped add multi-architecture build support and automate macOS signing and notarisation for the desktop Duckietown Viewer.
