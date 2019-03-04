2019.1Q
- https://github.com/nnsuite/nnstreamer/issues/998



***

- Contiuous Tasks: BC3, NR2, NR3, NR4
- **Bold**: key feature of the release.
- (s) : start of the task
- (c) : continuing the task
- (p) : partial ("core" only)
- Release versions are tentative. If we have notable key features, second digit will be incremented.

|    | Release | Plat/Prod     | External     | Build/CI | NNFW | Upstream | NFR |
| :---- | :------ | :---------- | :--------- | :------------ | :----------- | :---------- | :----------- |
|  2019.1 | 0.1.0 <br /> | PP1-a <br /> PP5 |  | **BC1**  | **NN2** | | **[NR5](https://github.com/nnsuite/nnstreamer/issues/846)-a** |
| 2019 1Q   | 0.2.0 | PP1-b <br /> **[PP2](https://github.com/nnsuite/nnstreamer/issues/724)** <br /> [PP3](https://github.com/nnsuite/nnstreamer/issues/978) | **[E1](https://github.com/nnsuite/nnstreamer/issues/1059)** | BC4 <br /> BC5 <br /> BC6 | | | [NR1(s)](https://github.com/nnsuite/nnstreamer/issues/420)<br />[NR5](https://github.com/nnsuite/nnstreamer/issues/846)-b/c<br />NR6 |
| 2019 2Q | 0.3.0 | PP1-c <br /> **[PP4](https://github.com/nnsuite/nnstreamer/issues/1005)**<br /> **[PP7-b](https://github.com/nnsuite/nnstreamer/issues/1141)** | **[E2](https://github.com/nnsuite/nnstreamer/issues/928)**|  | **[NN1](https://github.com/nnsuite/nnstreamer/issues/422)**| | [NR1(c)](https://github.com/nnsuite/nnstreamer/issues/420)<br />[NR7](https://github.com/nnsuite/nnstreamer/issues/858) |
| 2019 3Q | 1.0.0 | **[PP7-a](https://github.com/nnsuite/nnstreamer/issues/1139)**   |  E4<br />**[E6](https://github.com/nnsuite/nnstreamer/issues/388)**     |          | [NN3](https://github.com/nnsuite/nnstreamer/issues/421)<br />**NN4** |   | NR8<br />NR9  |
| 2019 4Q | 1.1.0 | PP6 | **[E3](https://github.com/nnsuite/nnstreamer/issues/849)** | BC2<br />[BC7](https://github.com/nnsuite/nnstreamer/issues/817) | NN5 | **[UP1](https://github.com/nnsuite/nnstreamer/issues/1061)**(p)<br />**UP2** |   |

Not Scheduled (and not maintenance/continous) EPIC: E5, E7, E8, PP8, NFR12. Schedule them if the needs arises.

<table>
<tr>
  <th>Year</th>
  <th>Version</th>
  <th>Key Feature</th>
</tr>
<tr>
  <td rowspan=3>2020</td>
  <td rowspan=3>2.x</td>
  <td>Soft Real-Time and Qos Support (throttling filters)</td>
</tr>
<tr><td>Distributed NN Pipeline</td></tr>
<tr><td>N-bit Tensor Support (for quantization)</td></tr>
<tr><td>2021</td><td>3.0</td><td>In-Pipeline Model (Re)Training</td></tr>
</table>

***


Item Lists
- [PP] Platform / Product
    * 1 Tizen Release
        * a Public OBS (devel)
        * b Review.tizen.org
        * c Public OBS (Tizen:Unified)
    * 2 Android Example GUI App (nnstreamer-example.git) [#724](https://github.com/nnsuite/nnstreamer/issues/724)
    * 3 Android Platform Execution & Project:NS pipeline in Android [#978](https://github.com/nnsuite/nnstreamer/issues/978)
    * 4 Yocto Release (Need survey on Yocto releasing procedures) [#1005](https://github.com/nnsuite/nnstreamer/issues/1005)
    * 5 Ubuntu (PPA)
    * 6 "Demonstration Only": iOS, macOS, Windows, OBS (openSUSE) for SUSE/Fedora
    * 7 Advanced Release for Tizen
        * a Custom Filter support for .tpk applications [#1139](https://github.com/nnsuite/nnstreamer/issues/1139)
        * b NNStreamer Tizen API [#1141](https://github.com/nnsuite/nnstreamer/issues/1141)
    * 8 Jupyter-Notebook [#1186](https://github.com/nnsuite/nnstreamer/issues/1186)
- [E] External (or any new plugin needs)
    * 1 ROS1 [#1059](https://github.com/nnsuite/nnstreamer/issues/1059)
    * 2 ROS2 (Required by future products) [#928](https://github.com/nnsuite/nnstreamer/issues/928)
    * 3 Protobuf [#849](https://github.com/nnsuite/nnstreamer/issues/849)
    * 4 IIO (input only)
    * 5 LIDAR / RADAR (input only)
    * 6 save/load [#388](https://github.com/nnsuite/nnstreamer/issues/388)
    * 7 RESTful API [#966](https://github.com/nnsuite/nnstreamer/issues/966)
    * 8 Tizen Sensor Framework [#1143](https://github.com/nnsuite/nnstreamer/issues/1143)
- [BC] Build / CI
    * 1 Meson (migration from cmake)
    * 2 Cerbero (don't know if we can take this as "primary" build system.)
    * 3 (maintenance) Launchpad-PPA, OBS, AWS + TAOS-CI
        - #911 (Model files in AWS)
    * 4 Repository resturcture: nnstreamer.git will have core codes only (upstreamable)
        - nnstreamer-example.git for all example apps. nnstreamer-ros for ROS pkgs. nnstreamer-nnfw for NNFW subplugins, ...
        - Objectives: No external dependencies (except for those GST already has and testing) for nnstreamer.git
    * 5 Packaging restructure
    * 6 App Test (Tizen, Android, Ubuntu)
    * 7 AWS-ARM [#817](https://github.com/nnsuite/nnstreamer/issues/817)
- [NN] NNFW
    * 1 Caffe2 (High Priority) [#422](https://github.com/nnsuite/nnstreamer/issues/422)
    * 2 Tensorflow (High Priority)
        - Bugs: [#1038](https://github.com/nnsuite/nnstreamer/issues/1038)
    * 3 Caffe (Mid Priority) [#421](https://github.com/nnsuite/nnstreamer/issues/421)
    * 4 PyTorch (Mid Priority)
    * 5 Keras (Low Priority)
- [UP] Upstream Preparation & Public Relations
    * 1 main body: after Build/CI items are cleared. [#1061](https://github.com/nnsuite/nnstreamer/issues/1061)
        * Partially, we can start with core elements. (start as early as possible)
    * 2 typefind: after tensor_save/load is implemented. 
    * 3 Documentation / README / Wiki / AD (CONTINUOUS TASK)
        - [#894](https://github.com/nnsuite/nnstreamer/issues/894) Add release & deployment status page to README.md
- [NR] NFR (Non-Functional Requirements)
    * 1 Dynamic pipeline topology without pause/resume (LONG-TERM TASK. Requiring to touch a lot of elements) [#420](https://github.com/nnsuite/nnstreamer/issues/420)
    * 2 Mem check (leak, memcpy, size) (CONTINUOUS TASK. Automate this!)
    * 3 Documentation (wiki, readme, AD) (CONTINUOUS TASK)
        - [#937](https://github.com/nnsuite/nnstreamer/issues/937) Regression
    * 4 Add or verify with new test cases, example apps, new models, new scenarios (CONTINUOUS TASK)
        - [#822](https://github.com/nnsuite/nnstreamer/issues/822) Deep Speech
    * 5 Plug & Play Subplugins for custom filter, filter, decoder [#846](https://github.com/nnsuite/nnstreamer/issues/846)
        * a Runtime-attachable filter/decoder/custom filters
        * b Need deployment tests
        * c Independently built filter/decoder/custom filters
    * 6 Performance overhead analysis & how-to-do survey
    * 7 Open-sourcing MTCNN example, release as an advanced example. [#858](https://github.com/nnsuite/nnstreamer/issues/858)
    * 8 QUEUE! We need to learn more about queue and synchronization.
        - Search for requirements, determine if we need yet another queue implementation.
    * 9 tensor_scaler: first, determine if we need this? (MT/SIMD/Pyramid implementation)
    * 10 Performance optimization (CONTINUOUS TASK)
        - #[871](https://github.com/nnsuite/nnstreamer/issues/871) Internal recurrence
    * 11 Minor features (CONTINUOUS TASK)
        - #[946](https://github.com/nnsuite/nnstreamer/issues/946) Option error handinling at transform
        - #[1007](https://github.com/nnsuite/nnstreamer/issues/1007) Proper error messages for tensor-cap-nefo fails.
    * 12 Capability declarations for variable-dimension of custom filters. #[1181](https://github.com/nnsuite/nnstreamer/issues/1181)