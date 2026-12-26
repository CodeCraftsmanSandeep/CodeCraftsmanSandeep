<h1 align="center">Chekkala Sandeep Reddy</h1>
<h3 align="center">Software engineer · parallel C++ · CUDA · production systems</h3>

<p align="center">
  I build software that has to be correct, fast, and usable: million-scale parallel solvers, GPU kernels, and deployed full-stack apps.
  <br/>
  Software Engineering Analyst at BNY · B.Tech CSE, IIT Palakkad
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/chekkala-sandeep-reddy/"><img src="https://img.shields.io/badge/LinkedIn-Sandeep-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://sandeep-website-bx5.pages.dev/d8c95e01f71fe31d/"><img src="https://img.shields.io/badge/Portfolio-website-1f6a64" alt="Portfolio" /></a>
  <a href="https://octopus-studio.onrender.com"><img src="https://img.shields.io/badge/Live-Octopus%20Studio-d85a3a" alt="Octopus Studio" /></a>
  <a href="https://codecraftsmansandeep.github.io/BP-MDS/"><img src="https://img.shields.io/badge/Research-BP--MDS-00599C" alt="BP-MDS" /></a>
  <a href="mailto:sandeep.chekkala.wh@gmail.com"><img src="https://img.shields.io/badge/Email-sandeep.chekkala.wh%40gmail.com-5c534b" alt="Email" /></a>
</p>

## Jump to

| Section | What you will find |
| --- | --- |
| [Highlights](#highlights) | Results a recruiter can check in one screen |
| [Featured work](#featured-work) | Live apps, papers, kernels, and repositories |
| [Experience](#experience) | BNY, IIT Madras, and ISRO |
| [Skills](#skills) | Languages, systems, and data tools |
| [Hardware](#hardware) | GPU, FPGA, and multi-core CPU work |
| [More repositories](#more-repositories) | Systems, compilers, and earlier projects |
| [Contact](#contact) | LinkedIn, portfolio, and email |

## Highlights

| Result | Detail |
| --- | --- |
| **5 million customers** | BP-MDS solves capacitated vehicle routing at that scale. First open-source result of that size as of publication. [ICPP 2026](https://dl.acm.org/doi/10.1145/3832810.3832887) |
| **1.19x Thrust** | CudaWrapfold warp-stride addition of 2.11 billion integers. Close to CUB on the same `sm_75` run. [BID 2026](https://parallel.computer/) |
| **15 hours → 10 minutes** | Rewrote a deadlocked Artifactory ETL job at BNY so BI refreshes could finish |
| **Live studio** | [Octopus Studio](https://octopus-studio.onrender.com) is deployed. Demo login: `demo` / `octopus` |
| **95.41% closeness** | Circular skip list vs `std::set` over 10,000 workloads and 50 million operations |
| **CodeChef 5★** | Peak rating 2005, global rank 2246. 2,000+ DSA problems |

## Featured work

| Project | Why it matters | Open |
| --- | --- | --- |
| **BP-MDS** | OpenMP and C++ CVRP solver. 5 million customers in 8 minutes on 40 threads. Research at IIT Madras with Prof. Rupesh Nasre. | [Overview](https://codecraftsmansandeep.github.io/BP-MDS/) · [Repo](https://github.com/CodeCraftsmanSandeep/BP-MDS) · [Paper](https://dl.acm.org/doi/10.1145/3832810.3832887) |
| **CudaWrapfold** | Grid-stride, block-stride, and warp-stride CUDA kernels for reductions, dot product, and norms. Accepted at Benchmarking in the Data Center 2026. | [Repo](https://github.com/CodeCraftsmanSandeep/CudaWrapfold) · [Slides](https://parallel.computer/presentations/ICPP26/Sandeep.pdf) · [Talk](https://www.youtube.com/watch?v=yqO2rcHplB8) |
| **Octopus Studio** | Deployed repository studio: login, public and private rooms, files, and commits. Node.js, Express, SQLite, cookie sessions. | [Live](https://octopus-studio.onrender.com) · [Repo](https://github.com/CodeCraftsmanSandeep/octopus-studio) |
| **Skip list** | C++ circular skip list with expected `O(log n)` insert, search, and remove. Tested against `std::set`. | [Repo](https://github.com/CodeCraftsmanSandeep/skip-list) |

### CudaWrapfold, one table

Times are mean milliseconds on compute capability 7.5. Host-to-device copies sit outside the timer.

| Kernel, N = 2.11B ints | Mean | vs grid-stride |
| --- | ---: | ---: |
| Grid-stride | 22.59 ms | 1.00x |
| Thrust | 17.20 ms | 1.31x |
| **Warp-stride** | **14.46 ms** | **1.56x** |
| CUB | 14.39 ms | 1.57x |

## Experience

| Role | Where | What I built |
| --- | --- | --- |
| Software Engineering Analyst · Aug 2025 – Present | BNY, Chennai | Python ETL into Snowflake and SQL Server. FastAPI services. Flask portfolio tools with Redis and Camunda. |
| Research Intern · May 2025 – Jul 2025 | IIT Madras | BP-MDS: parallel divide-and-conquer CVRP, benchmarking, and the ICPP 2026 paper. |
| Project Intern · Dec 2024 – Jan 2025 | ISRO SDSC, Sriharikota | C/C++ camera discovery, heartbeats, and alarms for launch-range monitoring. |
| Software Engineering Intern · May 2024 – Jul 2024 | BNY, Chennai | Artifactory cleanup in Python and GitLab CI/CD health reports. Server load down 10%. |

## Skills

| Area | Tools |
| --- | --- |
| Languages | C++, CUDA C++, C, Python, SQL, Verilog |
| Parallel and HPC | OpenMP, CUDA, Thrust, warp primitives, memory coalescing, benchmarking |
| Software | Flask, FastAPI, Node.js, Express, Redis, PostgreSQL, SQLite, Snowflake, ETL |
| Systems | Linux, Bash, Git, GitLab CI/CD |

## Hardware

The same systems work runs close to the hardware: GPUs, FPGAs, and multi-core CPUs.

<table>
  <tr>
    <td colspan="2" align="center">
      <p><strong>GPU</strong></p>
      <img src="assets/img/portfolio-images/GPU_Project_image_1.jpeg" alt="GPU programming" width="400" />
      <p>CUDA kernels, reductions, and loop patterns. Ranked 1st of 80 in the NSM-KLA GPU Programming Workshop. Warp-stride and block-stride patterns accepted at Benchmarking in the Data Center 2026.</p>
      <p><a href="https://github.com/CodeCraftsmanSandeep/CudaWrapfold">CudaWrapfold</a></p>
    </td>
  </tr>
  <tr>
    <td align="center">
      <p><strong>FPGA</strong></p>
      <img src="assets/img/portfolio-images/FPGA_image.jpg" alt="FPGA design" width="400" />
      <p>VHDL and Verilog on real boards, including a Zybo traffic-light controller and a 24-hour clock.</p>
      <p><a href="https://github.com/CodeCraftsmanSandeep/FPGA-Software-Development-Clock_and_Alaram">Clock and alarm</a> · <a href="https://github.com/CodeCraftsmanSandeep/64-bit_RISC-V_Processor">64-bit RISC-V</a></p>
    </td>
    <td align="center">
      <p><strong>Multi-core CPU</strong></p>
      <img src="assets/img/portfolio-images/CPU_data_structure.jpeg" alt="Multi-core CPU" width="320" />
      <p>OpenMP and C++ on multi-core CPUs, including the parallel divide-and-conquer work behind BP-MDS.</p>
      <p><a href="https://github.com/CodeCraftsmanSandeep/BP-MDS">BP-MDS</a></p>
    </td>
  </tr>
</table>

## More repositories

| Project | Focus | Link |
| --- | --- | --- |
| 64-bit RISC-V processor | Verilog CPU datapath and control | [Repo](https://github.com/CodeCraftsmanSandeep/64-bit_RISC-V_Processor) |
| Operating Systems | Scheduling, virtual memory, IPC | [Repo](https://github.com/CodeCraftsmanSandeep/Operating-Systems) |
| Simple Compiler Tool | Lexer, parser, and compiler phases | [Repo](https://github.com/CodeCraftsmanSandeep/Simple-Compiler-Tool) |
| FPGA clock and alarm | Verilog clock on a real board | [Repo](https://github.com/CodeCraftsmanSandeep/FPGA-Software-Development-Clock_and_Alaram) |
| parMDS | Earlier parallel CVRP work | [Repo](https://github.com/CodeCraftsmanSandeep/parMDS) |

## Contact

| Channel | Link |
| --- | --- |
| LinkedIn | [linkedin.com/in/chekkala-sandeep-reddy](https://www.linkedin.com/in/chekkala-sandeep-reddy/) |
| Portfolio | [sandeep-website-bx5.pages.dev](https://sandeep-website-bx5.pages.dev/d8c95e01f71fe31d/) |
| Email | [sandeep.chekkala.wh@gmail.com](mailto:sandeep.chekkala.wh@gmail.com) |
| Live app | [octopus-studio.onrender.com](https://octopus-studio.onrender.com) |
| GitHub | [github.com/CodeCraftsmanSandeep](https://github.com/CodeCraftsmanSandeep) |
