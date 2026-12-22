---
title: Guix deployed on Top-500 supercomputer Adastra
link: https://hpc.guix.info/blog/2026/12/guix-deployed-on-top-500-supercomputer-adastra/
source: lobste-rs
published: 2026-12-21T10:47:39Z
updated: 2026-12-21T10:47:39Z
first_seen: 2026-12-22T23:29:50.029261843Z
authors:
- hpc.guix.info via FedericoSchonborn
labels:
- nix
summary: Comments
content: extracted
html: 2026-12-21-guix-deployed-on-top-500-supercomputer-adastra.html
remote_preview:
  url: https://hpc.guix.info/static/images/blog/cines-logo.webp
  alt: CINES logo.
---

As we’re wrapping up the year, we’d like to share great news: for a couple of months now, Guix has been available on Adastra, a 100 PFlop/s supercomputer operated by [CINES](https://www.cines.fr) in France and [ranked #10 in Top-500](https://www.top500.org/system/180051/) when it came out in 2022. While we have been working for many years with HPC cluster system administrators who installed Guix, it goes without saying that having Guix on a Top-500 machine is a major milestone.

This post goes into some detail as to what this entails, the challenges we had to overcome, and those that are still ahead.

![CINES logo.](https://hpc.guix.info/static/images/blog/cines-logo.webp)

## From Tier-2 to Top-500

Since the inception of Guix-HPC in 2017, a number of HPC clusters adopted Guix as the main deployment method for their users. Installing Guix on a laptop takes a few minutes but installing Guix on a cluster requires more care and consideration; working with administrators over the years led us to come up with [polished installation instructions](https://guix.gnu.org/cookbook/en/html_node/Installing-Guix-on-a-Cluster.html) that prove handy when new administrators want to get started.

To many of our colleagues operating Tier-2 clusters, such as those of [GRICAD](https://gricad.univ-grenoble-alpes.fr/), [GLICID](https://glicid.fr/), [PlaFRIM](https://www.plafrim.fr), and [Abaca/Grid’5000](https://www.grid5000.fr/), Guix has been one or *the* main deployment method offered to users. Their work ironing things out has been instrumental in making Guix a viable option for the users of HPC clusters, and we are thankful for that.

As operator of a national HPC cluster (“Tier-1”), CINES had more stringent requirements that we had to work on for many months. The first one of them is that they would not run `guix-daemon` as root. This is what led us to start work on the [“rootless” daemon](https://hpc.guix.info/blog/2025/03/build-daemon-drops-its-privileges/), which became available to all in the [1.5.0 release of Guix, published in January 2026](https://guix.gnu.org/blog/2026/gnu-guix-1.5.0-released/).

That milestone unlocked the availability of Guix on Adastra. In the subsequent months, a joint effort between the system administration team of the HPC department at CINES and Guix engineers part of [NumPEx](https://numpex.org/exadi-development-and-integration/), the French HPC program, was necessary to bring a polished and robust installation, included as part of CINES’s administration stack.

## Software stack

Providing a deployment tool in itself is of little use if the software it lets you deploy doesn’t get the best performance for the available hardware. This was, and still is, a key challenge.

One challenge of working with a variety of cluster sysadmins is that Guix has had to provide a versatile software stack. MPI had to support a variety of high-speed interconnects [in a portable fashion](https://hpc.guix.info/blog/2019/12/optimized-and-portable-open-mpi-packaging/)—and really, with the diversity of hardware that these supercomputing centers have, we have seen almost every type of interconnect ever sold in the past decade! Likewise, our stack had to support GPUs from recent to not-so-recent NVIDIA chips, as well as AMD GPUs.

Adastra is an HPE machine with a Slingshot interconnect, AMD CPUs, and AMD MI250X and MI300A GPUs. Slingshot support is something we [unlocked](https://hpc.guix.info/blog/2024/11/targeting-the-crayhpe-slingshot-interconnect/) a couple of years ago, and which we were already able to test before Guix was installed on Adastra, *via* application bundles created with `guix pack`. HIP/ROCm support has been around for two years and gained “first class” support [earlier this year](https://hpc.guix.info/blog/2026/10/hip-and-rocm-as-first-class-citizens/).

So all the pieces came into place this year. We’re building our software stack around Open MPI, while HPE’s recommended stack is based on Cray MPICH—a home-brewed fork of MPICH. The key challenge is to make sure this choice doesn’t come with serious performance hits—this wouldn’t be acceptable. We already wrote about [MPI performance with Slingshot](https://hpc.guix.info/blog/2024/11/targeting-the-crayhpe-slingshot-interconnect/) and [with ROCm](https://hpc.guix.info/blog/2026/10/hip-and-rocm-as-first-class-citizens/) before but you can expect more on these topics soon.

## First steps

Guix availability was announced in the mid-July Adastra User Committee Meeting. Getting-started documentation [was added to the Adastra documentation at CINES](https://dci.dci-gitlab.cines.fr/webextranet/software_stack/cines_software_stack/guix.html), alongside documentation of the other ways one can deploy software on Adastra—with modules, with Spack, and with Apptainer.

We made the choice to make Guix opt-in: users have to explicitly load the `guix` module if they want to use Guix:

```
module load guix
```

From there, one can use all the Guix commands we know and love, starting with `guix shell` and `guix time-machine`. For example, here is an `sbatch` script that runs rocHPL on a single node with 8 GCDs (see [our previous installment on this topic](https://hpc.guix.info/blog/2026/10/hip-and-rocm-as-first-class-citizens/)):

```
#!/bin/sh
#SBATCH -C MI250
#SBATCH -t 0:15:00
#SBATCH -N 1
#SBATCH --exclusive
#SBATCH --ntasks-per-node=8
#SBATCH --gpus-per-node=8

# Clear 'LD_LIBRARY_PATH' and other environment variables that could
# interfere with the Guix-provided software stack.
module purge

module load guix

# Choose a problem size (-N) to fill ~90% of the memory of the 8 GPUs.
guix time-machine -q --commit=4b6b807c9f864a3eae189330449aa2c810ffd00c -- \
     shell rochpl openmpi-rocm --tune=znver3 -- \
     mpirun_rochpl -P 2 -Q 4 -N 256000 --NB 512
```

Assuming the above file is `rochpl.sh`, it can then be scheduled to run with:

```
sbatch -A ACCOUNT rochpl.sh
```

In this example, we use `time-machine` to *pin* Guix to a known-good commit: we know that the entire Open MPI and HIP/ROCm stack at that commit works well. The `shell` sub-command then defines the environment so it contains `rochpl` and `openmpi-rocm`, tuned for Zen3 AMD CPUs—for good measure.

Because all or almost all the packages have [pre-built binaries available](https://hpc.guix.info/blog/2023/03/contiguous-integration-and-continuous-delivery-for-hpc/), deploying complex stacks like this is a breeze. The first run of `time-machine` and `shell` can take a few minutes though—the time needed to fetch or possibly build the software—so it’s often a good idea to run it once in advance, outside of the SLURM allocation.

Guix can only be valuable to scientists who use Adastra if we cater to their needs and train them so they not only learn how to use Guix for their work, but also understand its added value—from reproducibility to portability across machines.

To that end, we held a [first webinar](https://hpc.guix.info/events/2026/adastra/) in November introducing Guix to Adastra users, focusing on `guix shell` and `guix time-machine`—[material is on-line](https://hpc.guix.info/static/doc/adastra-training-2026/getting-started-with-guix-in-adastra.html) as well as the [video](https://www.canal-u.tv/chaines/numpex/webinar-1-getting-started-with-guix-in-adastra), check it out! We plan to follow up in the coming months with more in-depth tutorials covering topics such as running MPI and ROCm applications, and discussing pitfalls and tips and tricks.

## Outlook

Going forward, there are two things we want to strengthen: training and support, and performance monitoring.

The latter is something we have been looking at for a while: we want to be able to continuously monitor the performance of the MPI and HIP/ROCm stacks as provided by Guix. This should allow us to detect a performance regression that, say, an upgrade of one of the many components of these stacks [might bring](https://hpc.guix.info/blog/2026/07/debugging-performance-regressions/). But we also want to be able to test such upgrades before they reach the main branch of Guix. For this work, we hope to build on what CINES has already been doing for a while with its Spack builds, and on what our Inria colleagues of Abaca/Grid’5000 have been doing with their Guix-provided software stack.

We hope that this deployment on Adastra can serve as inspiration for other supercomputer system administrators. For one, LUMI, the Tier-1 EuroHPC supercomputer hosted in Finland, has the same architecture as Adastra; all the work on the software stack done for Adastra directly benefits LUMI as well. There’s also Alice-Recoque, the EuroHPC supercomputer slated to be deployed by 2028 and operated in France by CEA/TGCC, which will build upon AMD GPUs.

Beyond those technical considerations, we believe Guix is a great vehicle for improved collaboration and work sharing among supercomputing centers. For too long, customizing, tuning, and deploying the scientific software stack is something each supercomputing center would do on its own, with very little collaboration. Guix allows people to work together on their software stack. Of course, Spack and EasyBuild allow that as well, but since their stacks resort to preinstalled software, a fair amount of the work remains site-specific—contrary to Guix which takes care of the entire stack. In that sense, Guix is in a similar spot as [EESSI](https://www.eessi.io/): providing a complete, standalone HPC stack meant to run on a variety of supercomputers.

## Acknowledgments

Our gratitude goes to our colleagues of the HPC department at CINES for their work and for their support, in particular Gabriel Hautreux, then head of the department, and Carla Andrieu, system engineer on Adastra. Thanks to Sergio Pastor Pérez and Vivien Kraus for reviewing an earlier draft of this post.

Unless otherwise stated, blog posts on this site are copyrighted by their respective authors and published under the terms of the [CC-BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) license and those of the [GNU Free Documentation License](https://www.gnu.org/licenses/fdl-1.3.html) (version 1.3 or later, with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts).
