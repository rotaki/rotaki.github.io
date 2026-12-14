# Riki Otaki
<style>
@media (max-width: 768px) {
  .profile-container {
    flex-direction: column !important;
    align-items: flex-start !important;
  }
  .profile-image {
    margin-left: 0 !important;
    margin-top: 20px !important;
  }
  .profile-image img {
    width: 220px !important;
    max-width: 65vw !important;
  }
}
</style>
<div class="profile-container" style="display: flex; align-items: center;">
  <div>
    <strong>PhD Candidate, MongoDB PhD Fellow</strong><br>
    Computer Science Department, University of Chicago<br>
    rotaki [at] uchicago [dot] edu<br>
    John Crerar Library Building, 5730 South Ellis Avenue, Chicago IL 60637
  </div>
  <div class="profile-image" style="margin-left: 30px;">
    <img src="profile.jpeg" alt="Riki Otaki" style="width: 200px; height: auto; aspect-ratio: 1; object-fit: cover; border-radius: 5px;" />
  </div>
</div>

---

I am a fifth-year Ph.D. candidate in Computer Science at the University of Chicago and a [**MongoDB PhD Fellow**](https://www.mongodb.com/company/blog/innovation/announcing-the-2026-mongodb-phd-fellowship-recipients). I work with my advisor, Prof. [Aaron J. Elmore](https://people.cs.uchicago.edu/~aelmore), and collaborate closely with Dr. [Goetz Graefe](https://scholar.google.com/citations?hl=en&user=pdDeRScAAAAJ&view_op=list_works&sortby=pubdate) (Google).

**I’m looking for full-time research and software engineering positions starting in summer 2027.**

I build **resource-efficient database systems** for cloud workloads, with a focus on memory, compute, and I/O efficiency.

* **Paged query execution** lets queries spill intermediate results to disk one page at a time as memory fills up.
* **Physical address hints** speed up record access by letting the database skip index and buffer pool lookups when a hint is valid.
* **Skew-resilient parallel sorting** uses a sparse index to balance both key counts and I/O volume across workers.

My work has been accepted at VLDB, SIGMOD, and CIDR.

Prior to my doctoral studies at UChicago, I completed my Bachelor's degree in Aerospace Engineering at the University of Tokyo.

[Google Scholar](https://scholar.google.com/citations?user=tTa7P2MAAAAJ&hl=en) | [LinkedIn](https://linkedin.com/in/riki-otaki-b25a73346) | [GitHub](https://github.com/rotaki)

## News

* **Dec 2026** — Co-authored paper accepted to SIGMOD 2027: “Multi-Version Hash Tables: Reusing Derived Intermediate Operator State”.

* **Dec 2026** — I successfully defended my Ph.D. dissertation proposal!

* **Aug 2026** — Paper accepted to the special issue on "Disaggregated Memory Systems" of Datenbank-Spektrum: "Locality and Fast Paths in Buffer Pool Translation".

* **Jul 2026** — Paper accepted to VLDB 2026: "CrocSort: Resource-Efficient, Skew-Resilient Parallel External Merge Sort". See you in Boston!

* **Jun 2026** — Joining Google Spanner team as a Software Engineer Intern for Summer 2026.

* **Apr 2026** — Selected as a [MongoDB PhD Fellow](https://www.mongodb.com/company/blog/innovation/announcing-the-2026-mongodb-phd-fellowship-recipients). [[UChicago news]](https://cs.uchicago.edu/news/university-of-chicago-phd-student-riki-otaki-receives-mongodb-phd-fellowship-award/)


## Publications

* Jun Hyuk Chang, **Riki Otaki**, Guanduo Mu, Aaron J. Elmore, and Goetz Graefe\
  Multi-Version Hash Tables: Reusing Derived Intermediate Operator State\
  ACM International Conference on Management of Data (**SIGMOD**), 2027 (accepted)

* **Riki Otaki**, Kathir Meyyappan, Aaron J. Elmore, and Goetz Graefe\
  [Locality and Fast Paths in Buffer Pool Translation](https://link.springer.com/article/10.1007/s13222-026-00558-4)\
  Datenbank-Spektrum, special issue on "Disaggregated Memory Systems", 2026

* **Riki Otaki**, Charles Benello, Fuheng Zhao, Aaron J. Elmore, and Goetz Graefe\
  [CrocSort: Resource-Efficient, Skew-Resilient Parallel External Merge Sort](https://www.vldb.org/pvldb/vol19/p2978-otaki.pdf)\
  Very Large Data Bases (**VLDB**), 2026

* **Riki Otaki**, Jun Hyuk Chang, Aaron J. Elmore, and Goetz Graefe\
  [Enhancing Transaction Processing through Indirection Skipping](https://www.vldb.org/pvldb/vol18/p4104-otaki.pdf)\
  Very Large Data Bases (**VLDB**), 2025

* **Riki Otaki**, Jun Hyuk Chang, Charles Benello, Aaron J. Elmore, and Goetz Graefe\
  [Resource-Adaptive Query Execution with Paged Memory Management](https://vldb.org/cidrdb/papers/2025/p2-otaki.pdf)\
  Conference on Innovative Data Systems Research (**CIDR**), 2025

* Rui Liu, Jun Hyuk Chang, **Riki Otaki**, Zhe Heng Eng, Aaron J. Elmore, Michael J. Franklin, and Sanjay Krishnan\
  [Towards Resource-adaptive Query Execution in Cloud Native Databases](https://www.cidrdb.org/cidr2024/papers/p34-liu.pdf)\
  Conference on Innovative Data Systems Research (**CIDR**), 2024

## Recent Projects

* **CrocSort: Memory-Efficient, Skew-Resilient Parallel External Sort (2024–2025)**\
  **Sorts 200 GB stably with only 2 GB of RAM**; Postgres, DuckDB, and ClickHouse take **>2× longer**, time out, or abort. Driven by a configuration-first sort planner that derives minimum memory and thread allocation via analytical modeling and experiments. **2× faster merge under skewed keys and payloads** via novel sparse-index range partitioning that balances both key counts *and* I/O volume across workers (vs. key-range partitioning). **~30% lower merge cost** for multi-pass sorts via **Offset-Value Coding** + **Tree-of-Losers** for faster per-record comparisons.

* **LIPAH: Bridging Disk and In-Memory Transaction Processing (2023–2025)**\
  Up to 19.7× speedup on TPC-C-like workloads with 40 threads via combined index and buffer-pool skipping (index alone: 1.3× over BP skipping)—substantially narrowing the disk-vs.-memory throughput gap. **LIPAH** (Logical ID with Physical Address Hinting) is a generalized fast-path skipping technique derived from pointer-swizzling that uses stale hints with cheap validation at lookup, instantiated as index skipping and BP skipping with a concurrent Foster B-Tree as the index target.

* **Query Execution with Paged Memory (2022–2024)**\
  A pipelined execution engine where intermediate results live in the buffer pool as paged memory, enabling fine-grained spills, query suspension/resumption, and agile resource reallocation across operators. 15 of 22 TPC-H queries run within 1.5× of the non-paged baseline (slowdowns isolated to LIKE/regex-bound queries). Includes a logical optimizer with correlated-subquery unnesting (O(n²) → O(n)) and filter/projection pushdown.

## Experience

* **PhD Software Engineer Intern**, Google — Sunnyvale, CA (Summer 2026)\
  Worked on Spanner's core write path to expose internal-state and latency metrics for key stages, including **Paxos consensus** and **data compaction**. Improved diagnosis of write-pipeline performance bottlenecks, enabling faster outage resolution and proactive performance tuning across Spanner's planet-scale deployment.

* **Part-time Engineer**, Preferred Networks — Tokyo, Japan (2022)\
  Developed a storage engine from scratch for *Optuna*, a hyperparameter optimization framework, enabling use without access to RDBMS—particularly beneficial on supercomputers. Supported distributed access to the storage via Network File System (NFS), allowing parallel tuning jobs across multiple nodes.

## Invited Talks

* **Enhancing Transaction Processing through Indirection Skipping** (Nov 2025)\
  Microsoft Azure Databases Team Weekly Tech Talk — host: Hanuma Kodavalla

## Service

* Program Committee Member, Demo Track, EDBT 2027

* Demo Track Reviewer, VLDB 2026

## Teaching

* TA: CMSC 23500/33500 "Introduction to Database Systems" — Winter 2026, Spring 2025, Spring 2024

## Education

* **University of Chicago, Sep 2022 - Present**\
  PhD in Computer Science\
  Advisor: Prof. [Aaron Elmore](https://people.cs.uchicago.edu/~aelmore/)\
  Close Collaborator: Dr. Goetz Graefe (Google)\
  Transitional MS Degree was awarded in Mar 2025.

* **University of Tokyo, Mar 2017 - Mar 2022**\
  Bachelor in Aerospace Engineering\
  Advisor: Prof. [Takehisa Yairi](https://ailab.t.u-tokyo.ac.jp/en/)

* **Uppsala University, Aug 2019 - Jun 2020**\
  Exchange Student

## Thesis

* **Bridging In-memory and On-disk Transaction Processing with LIPAH** (Master Thesis, Mar 2025)

---

Last updated: Dec 14, 2026
