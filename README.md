
## About

The 2nd State of Practice in Deploying Supercomputers with NVIDIA Superchips (SPIN-NVSC) Workshop will be held during the [Supercomputing Asia 2027 (SCA2027)](https://www.sc-asia.org), conference held in Singapore on March 1 - 4, 2027. SPIN-NVSC will be held on Monday, 1st March 2027. 

HPC centres worldwide are navigating a significant architectural transition, as they seek to balance the demands of traditional simulation workloads with the rapid growth of AI and data-intensive applications. The emergence of unified CPU-GPU Superchip platforms — spanning the Grace-Grace, Grace Hopper, Grace Blackwell, and forthcoming Vera Rubin architectures — offers a coherent family of solutions targeting different points in this workload spectrum, from memory-bandwidth-bound simulation to large-scale AI inference and training. With early adopters now deploying these systems into production and Vera Rubin entering availability in the second half of 2026, the community is actively navigating opportunities and challenges spanning system design, software stack integration, workflow portability, application readiness, resiliency, resource management, and energy efficiency. This workshop, organised by the NVIDIA Supercomputing Users Group (NVSUG), brings together HPC practitioners, system architects, and computational scientists deploying or planning to deploy systems based on these architectures. Contributions from application developers and end users are strongly encouraged.

## Topics

Key topics include, but are not limited to:
- Architectural considerations and procurement lessons learned
- System integration with existing clusters and storage infrastructure
- Software stack deployment, programming models, and HPC middleware
- Application porting, performance, and tuning for simulation and AI/ML workloads
- Resiliency, resource management, and scheduling for mixed workloads
- Energy efficiency, user education, and community enablement
- Forward-looking perspectives on Vera Rubin deployment and application readiness

## Workshop Schedule

The detailed schedule and timing of the workshop will be announced soon. The schedule will include:
- Invited Plenary Talk
- NVSUG Community Update
- NVSUG Panel
- Paper Talks

## Key Dates

- Submission Deadline: December 28, 2026 (AoE)
- Notification: January 13, 2027 (AoE)
- Camera Ready Deadline: January 31, 2027 (AoE)
- Workshop: March 1, 2027

## Submissions 

SPIN-NVSC is accepting short papers (max. 10 pages) and long papers (max. 18 pages). The page limit includes all references and appendices.

The paper submission format should follow the instructions provided for regular SCA papers, available [here](https://sca27.sc-asia.org/submit/call-for-papers/).

SPIN-NVSC workshop uses LinkLings for submissions. To submit, please use [the submission system](https://ssl.linklings.net/conferences/SCAsia) and select "Workshop Papers - Submission Form" and then "State of Practice in Deploying Supercomputers with NVIDIA Superchips" in the "Select the workshop for this submission" section.

## Keynote

**Title**: Deploying HANGANG: From 8,000+ GH200 Superchips to Production AI and HPC on Korea's Flagship Supercomputer

<img src="./assets/images/jhkang1.png" alt="Ji-Hoon Kang" width="128">

**Speaker**: Dr. Ji-Hoon Kang, Korea Institute of Science and Technology Information (KISTI)

**Speaker's Bio**: Dr. Ji-Hoon Kang is a Principal Researcher at the Korea Institute of Science and Technology Information (KISTI), where he serves as Director of the Supercomputing Application Support Center. In this role, he leads user support, training, application optimization, and resource allocation programs for HANGANG, Korea's sixth national supercomputer. He earned his Ph.D. in Mechanical Engineering from KAIST, specializing in molecular dynamics simulations for nanosystems. Dr. Kang has led multiple national HPC projects, authored numerous journal and conference papers, and multiple patents. His research focuses on high-performance computing (HPC) applications, including scalable numerical methods, HPC-based quantum circuit simulations, and parallel solvers for computational fluid dynamics.

**Abstract**: HANGANG, Korea's sixth national supercomputer, entered service at KISTI in December 2026 to address the growing computational demands of scientific simulation and AI. Built on the HPE Cray EX platform, its GPU-centered heterogeneous architecture combines 2,084 GPU nodes, each with four NVIDIA GH200 Superchips, and 800 CPU nodes, each with two AMD EPYC processors. Both partitions share 205 PB of tiered Lustre storage. The CPU partition supports workloads that are difficult to accelerate on GPUs and provides continuity for users of the previous system. The GPU partition debuted at No. 12 on the November 2026 TOP500 list with 342.6 PFlop/s on HPL, ranking first among GPU-accelerated systems in Asia and third among GH200-based systems on the list.
Deploying HANGANG meant changing nearly every layer of the environment at once: from CPU-centered computing to GPU acceleration, from x86 to Arm in the GPU partition, from 100 Gb/s Omni-Path to 400 Gb/s Slingshot with up to 1.6 Tb/s per GPU node, and from indirect to direct liquid cooling. The service model changed as well, as KISTI redesigned resource allocation to support national strategic R&D and industrial innovation in addition to open research. All of this had to proceed while the previous system continued serving users. This talk shares practical lessons from procurement under GPU price volatility, construction of a 15 MW facility next to an operating supercomputer, full-scale acceptance testing, and the alignment of allocation policy with a GPU-centered architecture.
Preparation for users and applications proceeded in two stages before official service. First, an early access program on the pilot system combined the KISTI Open Hackathon and training programs, providing early experience to a limited group of users. Application preparation and performance benchmarking were also supported through the KISTI–HPE–NVIDIA Center of Excellence. We discuss application portability, parallel scalability, and GPU utilization, showing where GH200 delivers clear gains and where application characteristics limit those gains. In the second stage, following system acceptance, a four-week beta test program opened the full system to about 600 users from 190 projects and 64 institutions. Participants ran production-scale simulation and AI workloads, with AI accounting for more than 60% of total run time. We conclude by examining how user feedback shaped production service policies and technical support, and what these experiences suggest for enabling research that combines large-scale simulation with scientific AI.

## Committee

**Co-Chairs**

| Individual          | Affiliation                            |
|---------------------|----------------------------------------|
| Sadaf R. Alam       | Bristol Centre for Supercomputing      |
| Taisuke Boku        | Advanced HPC-AI R&D Support Center     |
| Colin McMurtrie     | CSCS Switzerland                       |
| Maciej Cytowski     | Pawsey Supercomputing Research Centre  |


**Program Committee**

| Individual                 | Affiliation                            |
|----------------------------|----------------------------------------|
| John Cazes                 | TACC                                   |
| Brandon Cook               | LBNL NERSC                             |
| Himeshi De Silva           | NSCC                                   |
| Pascal Jahan Elahi         | Pawsey Supercomputing Research Centre  |
| Wu-chun Feng               | Virginia Tech                          |
| Norihisa Fujita            | University of Tsukuba                  |
| Jorge Luis Galvez Vallejo  | Australian National University         |
| Joe Greenseid              | NVIDIA                                 |
| Vineeth Gutta              | NVIDIA                                 |
| Toshihiro Hanawa           | The University of Tokyo                |
| Beau Johnston              | Spectral Compute                       |
| Adam Lavely                | LBNL NERSC                             |
| Colin McMurtrie            | CSCS/ETH Zurich                        |
| Gabriel Noaje              | NVIDIA                                 |

<!--## Agenda
Friday, February 19, 2027

| Time | Talk |
|------|-------------|
-->
<!--| 09:00 – 09:10 | **Welcome** |
| 09:10 – 10:00 | **Keynote** Session Chair: Taisuke Boku <br><br> *Surrounding Challenges of GPU-Centric Supercomputing: IO, Energy Efficiency, and Operation*, Toshihiro Hanawa, The University of Tokyo |
| 10:00 – 10:30 | **NVIDIA Supercomputing User Group (NVSUG) Community Update** Colin McMurtrie |
| 10:30 – 11:00 | **Break** |
| 11:00 – 12:30 | **Full Papers Session** Session Chair: Colin McMurtrie <br><br> *Portable and Resilient by Design: A Cloud-Style Stack for HPC and AI across NVIDIA Grace and Grace Hopper Superchips*, Sadaf R. Alam, Simon McIntosh-Smith <br><br> *Scaling the Extended OpenDwarfs: Evaluating Cross-Vendor CUDA Performance Portability with SCALE*, Beau Johnston, Chris Kitching, Matthew Ireland, Michael Søndergaard <br><br> *Characterizing Communication Compression on NVIDIA BlueField-3 DPU for Distributed Training*, Taiga Kobayashi, Tomohiro Ueno, Ryohei Kobayashi |
| 12:30 – 13:30 | **Lunch** |
| 13:30 – 14:40 | **Panel Discussion** *GPU Coding in the AI Era*, Moderator: Taisuke Boku, Panelists: Sadaf Alam, Tomohiro Ueno, Toshihiro Hanawa |
| 14:40 – 15:00 | **Short Papers Session** Session Chair: Ryohei Kobayashi <br><br> *Beyond the HBM Wall: Coherent-Memory Oversubscription for AI Workloads on NVIDIA Grace Hopper*, Mohamed Abdelnaby, Wu-chun Feng |
| 15:00 – 15:30 | **Break** |
| 15:30 – 16:30 | **Short Papers Session** Session Chair: Ryohei Kobayashi <br><br> *Grace or Hopper? A Case Study of Wait-Free Concurrent Queues on the NVIDIA Grace Hopper GH200 Superchip*, Pratheek Prakash Shetty, Atharva Gondhalekar, Wu-chun Feng <br><br> *Adaptive GPU Sharing for Real-time LLM Serving with Best-effort Workloads*, Shuxin Li, Toshihiro Hanawa, Yohei Miki <br><br> *A Preliminary Study on Simultaneous Coscheduling for Discrete GPU vs. Fused GPU*, Poorna Gunathilaka, Kirshanthan Sundararajah, Wu-chun Feng |
| 16:30 – 16:45 | **Closing Remarks** |-->

<!--
## SCA2027 Workshop Proceedings>
<!-- All papers presented during SPIN-NVSC workshop have been published within the ICPP'26 Workshop Proceedings available [here](https://dl.acm.org/doi/proceedings/10.1145/3816891). -->

## Workshop History

- [1st State of Practice in Deploying Supercomputers with NVIDIA Superchips Workshop (SPIN-NVSC)](https://nvsug.github.io/spin-nvsc) help in conjunction with [ICPP'26](https://icpp2026.github.io)
