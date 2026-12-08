---
title: "GPU Jobs"
---

The SCF hosts a number of GPUs, available only by submitting a job
through our Slurm scheduling software. The GPUs are quite varied in
their hardware configurations (different generations of GPUS, with
different speeds and GPU memory). We have [documented the GPU
servers](../gpu-servers#research-group-gpus) to guide you in selecting which GPU you may want
to use. One GPU is available to all SCF users on an equal basis and 
many other GPUs purchased by research groups that are available to group members at 
regular priority and to other SCF users at lower (preemptible) priority. 

## Preemption

Members of each research  group have priority access to the GPUs of their group.
Other SCF users can submit jobs that use these GPUs, but those
jobs will be preempted (killed) if higher-priority jobs need access to
the GPUs. Pre-emptible jobs are requeued when preemption happens and should
restart when the needed resources become available. If you see that your
job is not being requeued, please contact us. Note also the implications
for [interactive sessions](submitting.md#interactive-jobs).

## General GPU job submission info

### Basic GPU requests

To use the GPUs, you need to submit a job via our Slurm scheduling
software. In doing so, you need to specifically request that your job
use the GPU as follows using the `--gpus` flag (the older `--gres=gpu:1`
syntax also works):

```{code} shell
sbatch --partition=<partition> --gpus=1 job.sh
```

where you'll need to replace `<partition>` with either `gpu` (
for access to the single old GPU
we have available for equal use by all SCF users) or [one of these research group partitions](../gpu-servers.md#research-group-gpus),
as discussed in more detail below.

Once it starts your job will have exclusive access to the GPU and its
memory. If another user is using the GPU, your job will be queued until
the current job finishes.

[Interactive jobs](./submitting.md#interactive-jobs) should use that same `--gpus` flag with the usual `srun`
syntax for an interactive job.

```{code} shell
srun --pty --partition=<partition> --gpus=1 /bin/bash
```


### Requesting multiple GPUs

In partitions with more than one GPU (see next section; this does not include the `gpu`
partition), you can request multiple GPUs by replacing the "1" after `--gpus=`
with the number needed. 

Note that in most cases you would want all the
GPUs to be on the same machine, which you can guarantee either by using
`--gpus-per-node` in place of `--gpus` or by including the
`--nodes=1` flag in addition to the `--gpus` flag.

### GPU partitions

You will need to specify the partition to use for your job, using the `-p` or `--partition` flag, and
choosing a partition that contains servers with GPUs.

For members of specific research groups, this will generally be the [partition
associated with the group](../gpu-servers.md#research-group-gpus).

If you are submitting a job that could be preempted, you may
want to first check on overall GPU usage in each partition when deciding which
partition to submit to.

We have a helper script, `sgpus`, that will give overall GPU usage:

```{code} shell-session
paciorek@gandalf:~> sgpus
NODELIST       PARTITION     GPUs      GPUs_USED
lorax          berkeleynlp   H200:8    H200:6
horton         berkeleynlp   H200:8    H200:2
roo            gpu           TITAN:1   TITAN:0
smaug          jsteinhardt   RTX8000:2 RTX8000:0
shadowfax      jsteinhardt   RTX2080:8 RTX2080:0
sunstone       jsteinhardt   A4000:8   A4000:0
rainbowquartz  jsteinhardt   A5000:8   A5000:0
cubbins        jsteinhardt   H200:8    H200:0
mooney         jsteinhardt   H200:8    H200:0
sneetches      jsteinhardt   H200:8    H200:0
mcfuzz         jsteinhardt   H200:8    H200:0
smokyquartz    jsteinhardt   A4000:8   A4000:3
balrog         jsteinhardt   A100:8    A100:4
saruman        jsteinhardt   A100:10   A100:8
feanor         songmei       H200:8    H200:5
luthien        yss           A100:4    A100:4
beren          yss           A100:8    A100:7
merry          yugroup       GTX:1     GTX:0
treebeard      yugroup       A100:1    A100:0
morgoth        yugroup       TITAN:2   TITAN:0
```

If you don't care what partition a job runs on, you can specify multiple
partitions. In some cases one might want to specify a particular GPU
type as well. For example to request an A100 on any of the partitions
with A100 GPUs:

```{code} shell
sbatch --partition=yss,jsteinhardt,yugroup --gpus=A100:1 job.sh
```


(tiered-qos)=
### Tiered priority and preemption (QoS)

In some research group partitions there are two tiers of priority,
implemented as Slurm QoS:

| Priority | QoS | Can preempt | Can be preempted by |
| -------- | --- | ----------- | ------------------- |
| Highest  | `preemptive_high` or `preemptive_high_<PI>` | `preemptive` and non-group jobs | nobody |
| Middle   | `preemptive` | non-group jobs | `preemptive_high*` |
| Lowest   | `normal` (non-group members) | nothing | both of the above |

Jobs in the highest tier are never preempted. Jobs are only preempted
when there are not enough resources for a higher-priority job, and
preempted jobs are requeued.

In some research groups, all group members have access to both tiers,
and in other groups some group members can only use `preemptive`.
By default, jobs will run under the highest priority QoS available
to a user. To see which QoS you have access to:

```{code} shell
sacctmgr show assoc user=$USER format=partition,qos%60
```

(tiered-qos-limits)=
#### GPU limits in the highest tier

The highest tier is capped to correspond to the number of GPUs purchased
by each group. Jobs that would exceed the cap are queued, not rejected.

- **`preemptive_high`** (`jsteinhardt`, `songmei`, and `yss` partitions):
  each user can use at most 8 GPUs at a time. A job waiting on this limit
  shows the reason `QOSMaxGRESPerUser`.
- **`preemptive_high_<PI>`** (`berkeleynlp` partition): the limit is
  shared by *all* members of the PI's group combined, not applied per user.
  A job waiting on this limit shows the reason `QOSGrpGRES`.

| QoS | Max GPUs (shared by group) |
| --- | -------------------------- |
| `preemptive_high_sewonm` | 8 |
| `preemptive_high_suhr` | 4 |
| `preemptive_high_emmapierson` | 4 |
| `preemptive_high_lijiechen` | 4 |
| `preemptive_high_serinac` | 4 |

To use more GPUs than your highest-tier limit, submit to the `preemptive`
QoS, which has no limit on the number of GPUs (apart from hardware
availability) but whose jobs can be preempted by highest-tier jobs:

```{code} shell
sbatch -p jsteinhardt -q preemptive --gpus=1 job.sh
```

### CPUs per task

If you need more than one CPU for your GPU-using job, please request that using the
`--cpus-per-task` flag. The value you specify actually requests that
number of hardware threads, but with the caveat that a given job is
allocated all the threads on a given core to avoid contention between
jobs for a given physical core. So the default of `-c 1` allocates one
physical core and two hardware threads. Your CPU usage will be
restricted to the number of threads you request. 

As an example, if a machine had 48 CPUs (actually 48 threads and 24
physical cores as discussed above) and 8 GPUs, there are 6 CPUs per GPU.
You could request more than 6 CPUs per GPU for your job, but note that
if other group members do the same, it's possible that the total number
of CPUs may be fully used before all the GPUs are used.


### Requesting a specific GPU type

Given the heterogenity in the GPUs available on some partitions (`jsteinhardt` and `yugroup`), 
or if you are submitting a job to multiple partitions,
you may want to request use of a specific GPU type. To do so, you can add the type to the `--gpus` flag, e.g.,
requesting an A100 GPU:

```{code} shell
sbatch --partition=jsteinhardt --gpus=A100:1 job.sh
```

### Monitoring use

If you want to interactively logon to the GPU node to check on compute
or memory use of an sbatch job that uses the GPU, you can ssh directly
to the node (this is only possible if you have a running job on the
node). This will give you an shell running in the context of your
original job.

Some tools that you can use to monitor GPU use from the shell include `nvidia-smi` commands, e.g.,

```{code} shell
nvidia-smi -q -d UTILIZATION,MEMORY -l 1
```

and the [`gpustat` utility](https://github.com/wookayin/gpustat), which makes it easy to see what processes of what user are using each GPU:

```{code} shell
gpustat -h   # Get help information on the `gpustat` options.
gpustat -fup  # Get full information on all GPU-using processes.
```

as well `nvtop`, which is an `htop`-like (`htop` is a graphical version of `top`) tool.

Finally, we have installed the various utilities in the [`cuda-samples` repository](https://github.com/NVIDIA/cuda-samples). These executables will not be on your PATH, so you'll need to go to `/usr/local/linux/cuda-samples/build/Samples` and then find and run the utility of interest. One useful one is the `deviceQuery` utility, which gives details on the GPU hardware that can be useful for CUDA programming (e.g., giving information about the GPU threads/grids/blocks).

```{code} shell
cd /usr/local/linux/cuda-samples/build/Samples/1_Utilities/deviceQuery
./deviceQuery
```


### Software

There are many ways to [set up your code to use the GPU](../../software/gpu-software.md).

## Research group details

This section provides some details of usage for particular research groups.

### Steinhardt Group

Group members have access to [tiered preemption](#tiered-qos).

In addition to the notes below, more details on optimal use of these
servers can be obtained from the guide prepared by Steinhardt group
members and the SCF and available by contacting one of us.

The `cubbins`,`sneetches`, `mcfuzz`, `mooney`, `smaug`, `saruman`, and `balrog` GPUs have a lot of GPU memory and are
primarily intended for training very large models (e.g., ImageNet not
CIFAR10 or MNIST), but it is fine to use these GPUs for smaller problems
if `shadowfax`, `sunstone`, `rainbowquartz`, and `smokyquartz` are busy.

By default, if you do not specify a GPU type or a particular GPU server,
Slurm will try to run the job on `shadowfax`, `sunstone`, `rainbowquartz`, or
`smokyquartz`, unless they are busy. 

#### Large local disks (and avoiding latency issues)

The four H200 GPU servers (aka nodes) ( `cubbins`,`sneetches`, `mcfuzz`, `mooney`)
are located at a remote data center at the NASA Ames facility
and access data in home and scratch directories on the SCF filesystems located here in Berkeley.

Often this is not a problem, but in some cases and for some workflows that
access many (often small) files, including working with Conda/Mamba
environments, users can experience slowness (sometimes extreme). To avoid this users may want
to put data, and possibly Conda/Mamba environments, on local disks on the
berkeleynlp nodes.

All four of the nodes have a very large and fast 14TB NVMe disk
available to group members via the `/data` directory. For jobs that do a
lot of I/O, it may speed things up to read and write from `/data` rather
than home or scratch directories. One can also put data into `/tmp` or
`/var/tmp` temporarily for fast I/O, though the amount of space there is
limited (less than 1 TB total across all users).

In addition, users can access `/data` on a given node from any SCF machine
at `/net/<node_name/data` (e.g., `/net/mcfuzz/data`). Therefore one does not
need to copy data specifically to the node on which your job is running --
as long as the data is on a node at NASA Ames and your job is also running on
a node at NASA Ames, any latency issues associated with network traffic between
NASA Ames and Berkeley should be avoided. 

However for very intensive I/O it may 
still help to have the data on the specific node the job is running on.
If one does want to automatically copy data specifically to the local disk, one can 
insert syntax like this in one's job script:

```shell-session
someuser@mcfuzz:~$ rsync -av /net/mooney/data/project1 /data/
```

Data will be copied only if not already present on the machine 
being copied to.

#### GPU-to-GPU interconnect

All of the GPUs on `cubbins`, `mcfuzz`, `mooney`, and
`sneetches` are cross-connected via NVSwitch, which provides
fast GPU-to-GPU transfer between all pairs of GPUs.


### Song Mei Group

Some group members have access to [tiered preemption](#tiered-qos).

#### Large local disk (and avoiding latency issues)

`feanor` is located at a remote data center at the NASA Ames facility
and accesses data in home and scratch directories on the SCF filesystems located here in Berkeley.

Often this is not a problem, but in some cases and for some workflows involving
accessing many (often small) files, including working with Conda/Mamba
environments, users can experience slowness. To avoid this users may want
to put data, and possibly Conda/Mamba environments, on feanor's local disk.

That local disk is a very large, very fast (NVMe) disk with 6.6 TB of storage
available to group members via the `/data` directory. For jobs that do
a lot of I/O, it may speed things up to read and write from `/data`
rather than home or scratch directories. One can also put data into
`/tmp` or `/var/tmp` temporarily for fast I/O, though the amount of
space there is limited (less than 1 TB total across all users).

For ease of use, one can access feanor's `/data` directory at 
`/net/feanor/data` from any SCF machine.

#### GPU-to-GPU interconnect

All of the GPUs on `feanor`  are cross-connected via NVSwitch, which provides
fast GPU-to-GPU transfer between all pairs of GPUs.

### Berkeley NLP Group

Some group members have access to [tiered preemption](#tiered-qos)
through a PI-specific QoS (e.g., `preemptive_high_sewonm`). The GPU
limit for each of these QoS is shared by everyone in that PI's group;
see the [table of limits](#tiered-qos-limits).

For example, a member of the `preemptive_high_sewonm` group can run a
single 8-GPU job that will not be preempted, provided no one else in
the group is currently using GPUs under `preemptive_high_sewonm`:

```{code} shell
sbatch -p berkeleynlp --nodes=1 --gpus=8 job.sh
```

`horton` and `thidwick` each have 8 H200 GPUs, so an 8-GPU single-node
job will run on one of those. (`--nodes=1` prevents Slurm from splitting
the job across nodes.)

#### Large local disks (and avoiding latency issues)

The `berkeleynlp` GPU servers (aka nodes) are located at a remote data center at the NASA Ames facility
and access data in home and scratch directories on the SCF filesystems located here in Berkeley.

Often this is not a problem, but in some cases and for some workflows that
access many (often small) files, including working with Conda/Mamba
environments, users can experience slowness (sometimes extreme). To avoid this users may want
to put data, and possibly Conda/Mamba environments, on local disks on the
berkeleynlp nodes.

`lorax`, `horton`, and `thidwick` have four very large and fast 14TB NVMe disks
available to group members via the `/data` directory. For jobs that do a
lot of I/O, it may speed things up to read and write from `/data` rather
than home or scratch directories. One can also put data into `/tmp` or
`/var/tmp` temporarily for fast I/O, though the amount of space there is
limited (less than 1 TB total across all users).

As of June 2026, users can access `/data` on a given node from any SCF machine
at `/net/<node_name/data` (e.g., `/net/lorax/data`). Therefore one does not
need to copy data specifically to the node on which your job is running --
as long as the data is on a node at NASA Ames and your job is also running on
a node at NASA Ames, any latency issues associated with network traffic between
NASA Ames and Berkeley should be avoided. 

However for very intensive I/O it may 
still help to have the data on the specific node the job is running on.
If one does want to automatically copy data specifically to the local disk, one can 
insert syntax like this in one's job script:

```shell-session
someuser@lorax:~$ rsync -av /net/horton/data/project1 /data/
```

Data will be copied only if not already present on the machine 
being copied to.

#### GPU-to-GPU interconnect

All of the GPUs on `horton`  are cross-connected via NVSwitch, whereas on `lorax` only the GPU
pairs 0-1, 2-3, 4-5, 6-7 are connected directly, and with `thidwick` all pairs within GPUs 0-3 
and within GPUs 4-7 via NVLink. Multi-GPU
workloads that do a lot of data transfer between GPUs are likely to run faster
on NVSwitch-based nodes. To request a specific node, you can use `-w
{hostname}` in your Slurm invocation.
