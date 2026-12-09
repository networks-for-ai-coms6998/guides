# GPU Resources Beyond the Course Server (Optional)

The course server (`mv.cs.columbia.edu`) gives the whole class one shared
**T4 (16 GB)** through Slurm, with jobs capped at 35 minutes; see
[Using the GPU with Slurm](slurm-gpu.md). That is enough for the homework.
For the final project you may want more memory, longer runs, or more than one
GPU. This guide lists everything else you can use, most of it free.

**None of this is required.** The course does not pay for any of it, and the
staff cannot debug your accounts on these services.

> Checked **December 2026**. Credit amounts, quotas and eligibility change
> often: confirm on the linked page before you depend on anything here. Items
> marked **(unconfirmed)** could not be verified from an official page.

## Summary

-   **Need a GPU today, for free:** [Kaggle](#kaggle-notebooks) (2x T4, about
    30 h/week) or [Modal](#modal) ($30/month of free GPU credit, no approval).
    [Colab](#google-colab) works for quick notebooks but is unreliable.
-   **Need a bigger GPU for longer runs, free:** apply to Columbia's
    [Insomnia free tier](#insomnia-free-tier) (A6000 / L40S / H100 nodes, 12 h
    jobs, about 2 business days to set up).
-   **Need a lot of GPU hours for the project:** apply for
    [NSF ACCESS Explore](#nsf-access) (grad students, about 6,000 A100-hours,
    often approved within days) or a [NAIRR Start-Up](#nairr-start-up-projects)
    (up to 2,000 GPU-hours, about 2 to 3 weeks).
-   **Willing to pay a little, or have credit:** rent one GPU by the hour.
    Google Cloud, AWS and Azure student credits **cannot be spent on GPUs until
    you upgrade to a paid account**; see [Cloud credits](#cloud-credits) and
    [Prices](#what-a-gpu-hour-costs).
-   **Apply early.** Anything with approval (Insomnia, ACCESS, NAIRR) takes days
    to weeks.

## Quick comparison

| Option | GPU | What you get | Approval / wait |
|---|---|---|---|
| Course server | T4 16 GB | Shared, 35 min jobs | Already have it |
| [Kaggle](#kaggle-notebooks) | 2x T4 (or P100) | ~30 GPU-h/week, 12 h sessions | None (phone verify) |
| [Modal](#modal) | T4 up to H100 | $30/month free credit | None |
| [Lightning AI](#lightning-ai) | T4 up to H100 | ~50 GPU-h, one time | Card on file |
| [Colab (free)](#google-colab) | Not guaranteed, often T4 | Free, fluctuating limits | None |
| [Insomnia free tier](#insomnia-free-tier) | A6000, L40/L40S, H100 | Free, low priority, 12 h jobs | ~2 business days |
| [NSF ACCESS Explore](#nsf-access) | A100, H100, GH200, V100 | 400k credits (~6,000 A100-h) | Days to 2 weeks; advisor letter |
| [NAIRR Start-Up](#nairr-start-up-projects) | A100/H100-class | Up to 2,000 GPU-h, 3 months | ~2 to 3 weeks; advisor letter |
| [Google Cloud](#google-cloud) | T4, L4, A100, H100 | $300 / 90 days | Must upgrade to paid + quota request |
| [AWS](#aws) | T4, L4, A10G, L40S, H100 | Up to $200 | Paid plan + quota request |
| [Azure for Students](#azure-for-students) | (none without upgrade) | $100 / 12 months | GPUs need pay-as-you-go |
| [National Compute](#national-compute) | 8x B300 / 8x MI355X | $100, expires in 30 days | Instant with .edu, **read the data terms** |

---

## Columbia resources

### Insomnia free tier

Columbia Research Computing (CUIT RCS) runs a free tier on **Insomnia**, the
university's shared Slurm cluster. Insomnia has about 30 GPU nodes: 8x and 4x
A6000 nodes, 2x H100, 2x L40 and 2x L40S nodes (plus newer RTX PRO 6000
nodes). It uses Slurm, so your course-server scripts carry over with small
changes.

**Who can use it:** "researchers, including graduate students, post-docs, and
sponsored undergraduates". Free accounts run at low priority, and support is
documentation only.

**How to get access**

1.  Fill in the free HPC access form on ServiceNow:
    [Free HPC access request](https://columbia.service-now.com/cu?id=sc_cat_item_cu&sys_id=9876ecc213bd160006c376022244b00a).
    Say that it is for COMS 6998 coursework. CUIT's stated target is to set up
    access within about 2 business days of approval.
2.  Set up Duo two-factor authentication.
3.  Off campus, connect through the Columbia VPN first; logins from the general
    internet are not allowed.
4.  Log in: `ssh <UNI>@insomnia.rcs.columbia.edu`

**Using it**

-   Submit with `--account=free`. Free users run in the `short` partition: jobs
    up to **12 hours**, lower priority than paying groups.
-   Request a GPU with `--gres=gpu:1` and, optionally, a type with
    `--constraint=A6000` (or `l40`, `l40s`, `h100`).
-   Storage: a small home directory and 32 GB of scratch under
    `/insomnia001/depts/free`. **Nothing is backed up.**
-   The cluster is down for maintenance for 3 days each quarter (second full
    week of March, June, September and December). Jobs that would run into the
    window will not start.

```bash
#!/bin/bash
#SBATCH --account=free
#SBATCH --partition=short
#SBATCH --gres=gpu:1
#SBATCH --constraint=A6000
#SBATCH --time=04:00:00
#SBATCH --job-name=myproject
python run.py
```

**Caveats**

-   About 1,100 free and education accounts share the free tier, so expect
    queues. **(Unconfirmed)** how often free jobs actually land on GPU nodes in
    practice; ask on Ed if you have experience.
-   **(Unconfirmed)** whether MS students need a faculty sponsor on the form.
-   The older "Free Tier" wiki pages describe retired hardware. Trust the
    [CUIT HPC page](https://columbiauniversity.atlassian.net/wiki/spaces/rcs/pages/1282539549)
    and the [queue system page](https://columbiauniversity.atlassian.net/wiki/spaces/rcs/pages/1169162241).
-   Questions: `hpc-support@columbia.edu` (include your UNI).

Docs: [Free HPC Cluster](https://columbiauniversity.atlassian.net/wiki/spaces/rcs/pages/62144271/Free+HPC+Cluster+User+Documentation),
[Insomnia](https://columbiauniversity.atlassian.net/wiki/spaces/rcs/pages/62145124).

### Other Columbia options

-   **Education tier.** An instructor can request temporary cluster access for a
    class with the
    [HPC Education access form](https://columbia.service-now.com/cu?id=sc_cat_item_cu&sys_id=d106f9d913b5160006c376022244b0d4).
    It gets better support than the free tier. Ask the teaching staff if many
    project groups need it.
-   **Ginsburg cluster.** Access normally comes from a research group that owns
    nodes. If you are in a lab, ask your advisor. Data Science Institute members
    can ask `dsi-ops@columbia.edu` about access through DSI.
-   **Empire AI** (New York State's H100/H200 consortium). Students cannot apply
    themselves: a PI-eligible faculty member must create the project and add
    you, and it is billed to them. See
    [Empire AI at Columbia](https://columbiauniversity.atlassian.net/wiki/spaces/rcs/pages/1650360322/Empire+AI).
-   **CS department Google Cloud class credits.** Instructors can get per-class
    GCP credit codes that students redeem with their LionMail account; see
    [CRF cloud](https://www.cs.columbia.edu/crf/cloud).
-   **CS department GPU servers** are research infrastructure for funded
    researchers, not available to students by default.

---

## National programs

### NSF ACCESS

[ACCESS](https://allocations.access-ci.org) is NSF's free national
supercomputing program. You get **credits** and exchange them for time on a
specific machine.

**Who can apply:** graduate students can lead an Explore or Discover project
with a signed letter from their advisor (who is listed as co-PI). Undergrads
cannot be PIs, but a faculty member can create a project and add them.
**(Unconfirmed)** whether MS students qualify; the policy says
"graduate-student level".

| Tier | Credits | Application | Decision |
|---|---|---|---|
| Explore | 400,000 | 1-page description | Usually days (target under 2 weeks) |
| Discover | 1,500,000 | Up to 3 pages | Usually days (target under 2 weeks) |

What 400,000 credits buy (from the
[exchange calculator](https://allocations.access-ci.org/exchange_calculator)):

| Machine | GPU | GPU-hours for 400k credits |
|---|---|---|
| Delta (NCSA) | A100 | ~6,000 |
| Anvil GPU (Purdue) | A100 | ~5,900 |
| Bridges-2 (PSC) | V100 / H100 | ~7,400 |
| Expanse (SDSC) | V100 | ~7,400 |
| DeltaAI (NCSA) | GH200 | ~3,000 |
| Anvil AI (Purdue) | H100 | ~3,000 |

**How to apply**

1.  Create an ACCESS ID at
    [identity.access-ci.org](https://identity.access-ci.org/new-user).
2.  Read [project types](https://allocations.access-ci.org/project-types) and
    [preparing requests](https://allocations.access-ci.org/prepare-requests).
3.  Submit an Explore request with your project abstract and advisor letter.
4.  After approval, exchange credits for the machine you want and follow its
    login docs.

Half of the credits arrive at approval; the rest after a short progress
report. Columbia Research Computing helps with onboarding: email
`hpc-support@columbia.edu`, or see the ACCESS section of the
[CUIT HPC docs](https://columbiauniversity.atlassian.net/wiki/spaces/rcs/pages/1282539549).

### NAIRR Start-Up projects

The [National AI Research Resource](https://nairrpilot.org/) gives free GPU
time for AI research. (The pilot moved to a permanent NAIRR Operations Center
in September 2026; the existing calls remain open on nairrpilot.org.)

-   **[Start-Up projects](https://nairrpilot.org/opportunities/startup-project)**
    fit a student best: graduate students can apply with an advisor letter and
    an institutional email. You pick one system and get up to **2,000
    GPU-hours for 3 months** (e.g. on Bridges-2, Anvil AI, Expanse or Vista).
    Decisions take about **2 to 3 weeks**, and you must start within 2 weeks of
    the award.
-   **[Classroom call](https://nairrpilot.org/opportunities/education-call)**
    is for instructors. Participants must be US-based.
-   Applications go through XRAS and need an ACCESS ID.

### National Compute

[National Compute](https://nationalcompute.com/) offers whole nodes of
**8x B300 or 8x MI355X** to anyone with a `.edu`, `.mil` or `.gov` email.

-   New accounts get **$100 in credit that expires after 30 days**. No
    per-hour price is published, so it is hard to tell how far $100 goes.
-   Leases are 4 hours, one node per user. Sign-ups are sometimes paused or
    waitlisted when demand is high.
-   **Data sharing:** `.edu` accounts are enrolled in data sharing as a
    condition of the program. Your checkpoints, logs, configs and datasets may
    be used to train the provider's own agent. **Do not put private, licensed
    or sensitive data there.** Read
    [the data-sharing docs](https://docs.nationalcompute.com/marshall-data-sharing.md)
    before signing up.

### Other national programs

These need a faculty PI, but your advisor may already have access:

-   **[Chameleon Cloud](https://www.chameleoncloud.org/learn/frequently-asked-questions/)**:
    bare-metal A100, H100 and GH200 nodes, with full root access. Good for
    networking experiments. A PI adds students to a project.
-   **FABRIC**: a networking testbed with small GPUs (T4, A30, A40). Needs a
    faculty project lead.
-   **[National Research Platform (Nautilus)](https://nrp.ai)**: Kubernetes
    GPU cluster. Faculty request a namespace and add students.
-   **[OSPool](https://osg-htc.org/services/ospool/)**: free, opportunistic
    GPUs for US academic researchers. Suits many short, independent jobs, not
    interactive work.

---

## Cloud credits

**Important:** free trials and student offers from Google, AWS and Azure
**do not include GPUs**. To use a GPU you must upgrade to a paid account
(your remaining credit is still used first), then request GPU quota, which
starts at zero and can take a day or two.

### Google Cloud

-   **$300 free trial for 90 days** ([cloud.google.com/free](https://cloud.google.com/free)).
    Trial accounts cannot add GPUs or request quota; upgrade to a paid billing
    account first. Upgrading does not charge you until the credit runs out.
-   Then request quota for your GPU model in your region, plus the global
    "GPUs (all regions)" quota.
-   We have a full walkthrough and setup script:
    [Using your own GCP GPU credit](gcp-personal-gpu.md).
-   Instructors can also request
    [Google Cloud education credits](https://cloud.google.com/edu/faculty) for a
    class.

### AWS

-   New accounts get **up to $200 in credits** ($100 at sign-up plus $100 for
    onboarding tasks), usable for 12 months; see
    [aws.amazon.com/free](https://aws.amazon.com/free/).
-   The free plan only allows small CPU instances. GPU instances (G and P
    families) need the paid plan **and** a vCPU quota increase, because the
    default quota is 0.
-   AWS Educate is training only, with no credits. AWS Academy Learner Labs are
    set up by instructors. [AWS Cloud Credit for Research](https://aws.amazon.com/government-education/research-and-technical-computing/cloud-credit-for-research/)
    gives grad students up to $5,000 but takes 90 to 120 days.

### Azure for Students

-   **$100 for 12 months**, no credit card, renewable each year while you are a
    student ([azure.microsoft.com/free/students](https://azure.microsoft.com/en-us/free/students)).
-   Student subscriptions cannot get quota increases, so in practice **no GPU
    VMs** without upgrading to pay-as-you-go. Useful for CPU work and storage.

### Modal

[Modal](https://modal.com/pricing) is a serverless GPU platform: you run Python
functions on GPUs and pay per second.

-   **$30/month of free credit** on the Starter plan, no application. That is
    about 55 T4 hours, 40 L4 hours, or 7 H100 hours a month.
-   [Academic credits](https://modal.com/academics) of up to $10,000 are
    available for graduate students and researchers by application.
-   Good for batch inference and benchmarks. It is not a VM: you write code
    against Modal's Python API rather than SSH in.

### Lightning AI

[Lightning AI](https://lightning.ai/pricing) Studios are cloud machines with a
real terminal, VS Code and `nvidia-smi`.

-   **One-time credit:** 5 credits at sign-up plus 25 more when you add a card,
    about 50 GPU-hours on interruptible machines. The credit expires after 12
    months; it is not monthly.
-   The free plan allows 1 GPU per Studio. A100/H100 sessions are capped at 4
    hours; T4, L4 and L40S have no cap.
-   The closest free option to a real Linux GPU box: you can run `vllm serve`
    and profile normally.

### Research grants from GPU clouds

If your project is research-grade, these accept applications (amounts set per
proposal): [Lambda research grants](https://lambda.com/research) (up to
$5,000) and [Nebius research grants](https://nebius.com/nebius-research-grants)
(graduate students and faculty).

### GitHub Student Developer Pack

The [Student Pack](https://education.github.com/pack) includes Azure ($100,
same as above) and other developer credits, but **no dedicated GPU offer**.

---

## Free notebooks

### Kaggle notebooks

[Kaggle](https://www.kaggle.com/code) is the most useful free notebook for this
course.

-   **GPU:** 1x P100 or **2x T4** (with 4 CPU cores and 29 GB RAM).
    **(Unconfirmed)** whether the P100 is still offered; pick "GPU T4 x2".
-   **Quota:** about **30 GPU-hours per week** (sometimes more). Sessions run up
    to 12 hours; interactive sessions stop after 20 minutes idle.
-   "Save & Run All" runs the notebook unattended, still within 12 hours.
-   Turn on the Internet toggle to `pip install` packages. Phone verification is
    required for GPU and Internet.
-   2x T4 in one machine is the only free way to try 2-GPU NCCL or
    tensor-parallel experiments.

### Google Colab

[Colab](https://colab.research.google.com) is free, but Google states that
resources are "not guaranteed and not unlimited, and usage limits sometimes
fluctuate".

-   The GPU type varies (often a T4) and is sometimes unavailable. Notebooks run
    for at most 12 hours and time out when idle.
-   Free runtimes may not run SSH shells, remote desktops or distributed workers,
    so you cannot use it as a remote server.
-   The free Colab Pro offer for students is **closed to new sign-ups**.
-   Good for a quick notebook; poor for long serving runs.

### Other notebook options

-   **Hugging Face ZeroGPU**: free Gradio demo Spaces with a few minutes of GPU
    per day. Only for demos, not experiments.
-   **SageMaker Studio Lab**: closed to new users.
-   **Paperspace Gradient** free tier: only an old M4000 GPU, too old for
    current vLLM.

---

## What a GPU hour costs

If you pay (or spend credit), these are typical on-demand prices for **one
GPU**, checked December 2026. Prices move often, especially on the
marketplace providers.

| GPU (memory) | Google Cloud | AWS | Modal | Cheaper GPU clouds |
|---|---|---|---|---|
| T4 (16 GB) | ~$0.35 + VM | $0.53 (g4dn.xlarge) | $0.54 | |
| L4 (24 GB) | $0.71 (g2-standard-4) | $0.80 (g6.xlarge) | $0.74 | |
| RTX 3090 / 4090 (24 GB) | | | | $0.22 to $0.50 (RunPod, Vast.ai) |
| A6000 (48 GB) | | | | $0.33 to $1.09 (RunPod, Thunder, Lambda) |
| L40S (48 GB) | | $1.86 (g6e.xlarge) | $1.99 | $0.76 to $1.57 (Vast.ai, DigitalOcean) |
| A100 (80 GB) | $5.07 (a2-ultragpu-1g) | | $2.69 | $0.94 to $2.19 (Vast.ai, Thunder, RunPod) |
| H100 (80 GB) | ~$11 (8-GPU VM only) | $6.88 (p5.4xlarge) | $4.29 | $1.99 to $4.50 (RunPod, Vast.ai, Lambda) |

As a rule of thumb, a 7 to 8B model in 16-bit needs about 16 GB just for the
weights, so it does not fit comfortably on a T4 for serving. A 24 GB card (L4,
3090/4090) handles it; a 48 GB card gives you room for long contexts and
batching.

## Practical tips

-   **Try a smaller or quantized model first.** It often fits on the course T4
    and removes the need for any of the above.
-   **Checkpoint often.** Kaggle, Colab, interruptible instances and Slurm
    queues all stop jobs. Make your runs resumable.
-   **Set a budget alert** on any cloud account, and stop or delete VMs when you
    finish. An idle GPU VM still bills by the hour.
-   **Never commit credentials.** Cloud keys and API tokens do not belong in your
    repo.
-   **Keep sensitive data off third-party services** whose terms allow them to
    reuse it (see [National Compute](#national-compute)).
-   **Submit through GitHub as usual.** Wherever you run, your code and results
    go in your repo; see [Submission](submission.md).
