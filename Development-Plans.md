2019.1Q
- https://github.com/nnsuite/nnstreamer/issues/998

Item Lists
- Platform / Product
    - Tizen Release (Public OBS + Review.tizen.org)
    - Android Example App (nnstreamer-example.git)
    - Android Execution of Project:NS pipeline
    - Yocto Release (Need survey on Yocto releasing procedures)
    - Ubuntu (PPA)
    - "Demonstration Only": iOS, macOS, Windows, OBS (openSUSE) for SUSE/Fedora
- External (or any new plugin needs)
    - ROS1
    - ROS2 (Required by future products)
    - Protobuf
    - IIO (input only)
    - LIDAR / RADAR (input only)
    - save/load
- Build / CI
    - Meson (migration from cmake)
    - Cerbero (don't know if we can take this as "primary" build system.)
    - (maintenance) Launchpad-PPA, OBS, AWS + TAOS-CI
    - Repository resturcture: nnstreamer.git will have core codes only (upstreamable)
        - nnstreamer-example.git for all example apps. nnstreamer-ros for ROS pkgs. nnstreamer-nnfw for NNFW subplugins, ...
        - Objectives: No external dependencies (except for those GST already has and testing) for nnstreamer.git
    - Packaging restructure
    - App Test (Tizen, Android, Ubuntu)
- NNFW
    - Caffe2 (High Priority)
    - Tensorflow (High Priority)
    - Caffe (Mid Priority)
    - PyTorch (Mid Priority)
    - Keras (Low Priority)
- Upstream Preparation & Public Relations
    - main body: after Build/CI items are cleared.
    - typefind: after tensor_save/load is implemented. 
- NFR (Non-Functional Requirements)
    - Dynamic pipeline topology without pause/resume (LONG-TERM TASK. Requiring to touch a lot of elements)
    - Mem check (leak, memcpy, size) (CONTINUOUS TASK. Automate this!)
    - Documentation (wiki, readme, AD) (CONTINUOUS TASK)
    - Test cases, example apps (CONTINUOUS TASK)
    - Plug & Play Subplugins for custom filter, filter, decoder
        - Need deployment tests!
    - Performance overhead analysis & how-to-do survey
    - Open-sourcing MTCNN example, release as an advanced example.
    - QUEUE! We need to learn more about queue and synchronization.
        - Search for requirements, determine if we need yet another queue implementation.
    - tensor_scaler: first, determine if we need this? (MT/SIMD/Pyramid implementation)

|    |     | Platform/Product     | External     | Build / CI | NNFW | Upstream | NFR |
| :---- | :------ | :---------- | -----------: | ------------: | -----------: | --------------: | ------------: |
|  2019 1Q | 0.1.0 | Android App <br />Example | Tizen Cell Contents | More Stuff   | And Again    |
|     | Put Pipes In | Like this | |