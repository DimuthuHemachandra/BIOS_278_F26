# Introduction to High-Performance Computing (HPC)

**Course:** BIOS 278 - Reproducibility and Data Science in Computational Brain Image Analysis  
**Stanford University**

---

## 📋 Table of Contents

1. [What is HPC?](#what-is-hpc)
2. [HPC Architecture and Components](#hpc-architecture-and-components)
3. [Advantages and Disadvantages](#advantages-and-disadvantages)
4. [Introduction to Stanford Sherlock](#introduction-to-stanford-sherlock)
5. [Getting Started with Sherlock](#getting-started-with-sherlock)
6. [Sherlock OnDemand Web Interface](#sherlock-ondemand-web-interface)
7. [Understanding SLURM Job Scheduler](#understanding-slurm-job-scheduler)
8. [Best Practices for HPC](#best-practices-for-hpc)
9. [Common Pitfalls and How to Avoid Them](#common-pitfalls-and-how-to-avoid-them)
10. [Real-World Neuroimaging Examples](#real-world-neuroimaging-examples)

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
- ✅ Understand what HPC is and when to use it
- ✅ Identify the advantages and disadvantages of HPC systems
- ✅ Connect to Stanford Sherlock cluster via SSH and OnDemand
- ✅ Navigate the Sherlock file system
- ✅ Submit and manage jobs using SLURM
- ✅ Apply best practices for efficient HPC usage
- ✅ Use interactive applications through OnDemand
- ✅ Troubleshoot common HPC issues

---

## Part 1: What is HPC?

### Definition

**High-Performance Computing (HPC)** refers to the practice of aggregating computing power in a way that delivers much higher performance than a typical desktop computer or workstation, enabling the solution of large problems in science, engineering, and business.

### Key Characteristics

🖥️ **Many Computers Working Together**
- Hundreds to thousands of compute nodes
- Interconnected with high-speed networks
- Shared resources (storage, software, GPUs)

⚡ **Parallel Processing**
- Multiple calculations happening simultaneously
- Distributing workload across many processors
- Coordinated through job scheduling systems

📊 **Large-Scale Data Processing**
- Handling datasets too large for single machines
- Petabytes of shared storage
- High-speed I/O infrastructure

### When to Use HPC

You should consider HPC when:

| Scenario | Example |
|----------|---------|
| **Large memory requirements** | Loading entire brain connectomes, processing high-resolution 3D images |
| **Long computation times** | Whole-brain simulations, large-scale statistical analyses |
| **Parallel processing** | Processing 100+ subjects simultaneously |
| **GPU acceleration** | Deep learning, certain image processing tasks |
| **Large datasets** | Multi-site neuroimaging studies, longitudinal datasets |
| **Multiple iterations** | Parameter sweeps, monte carlo simulations |

### When NOT to Use HPC

❌ **Small, quick analyses** that run in minutes on your laptop  
❌ **Interactive data exploration** requiring immediate feedback  
❌ **Learning new tools** (use local machine first)  
❌ **Very small datasets** that fit easily in local memory  
❌ **Tasks requiring specific licensed software** not available on cluster

---

## Part 2: HPC Architecture and Components

### Basic Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     YOUR COMPUTER                        │
│                    (Local Machine)                       │
└────────────────────┬────────────────────────────────────┘
                     │ SSH / Web Browser
                     ↓
┌─────────────────────────────────────────────────────────┐
│                    LOGIN NODES                           │
│          (sh-ln01, sh-ln02, etc.)                       │
│  • Submit jobs                                           │
│  • Edit scripts                                          │
│  • Light file operations                                 │
│  • NO heavy computation!                                 │
└────────────────────┬────────────────────────────────────┘
                     │ Job Submission
                     ↓
┌─────────────────────────────────────────────────────────┐
│              JOB SCHEDULER (SLURM)                       │
│  • Manages resources                                     │
│  • Prioritizes jobs                                      │
│  • Allocates compute nodes                               │
└────────────────────┬────────────────────────────────────┘
                     │ Resource Allocation
                     ↓
┌─────────────────────────────────────────────────────────┐
│                  COMPUTE NODES                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │  Node 1  │  │  Node 2  │  │  Node N  │  ...         │
│  │ CPUs: 32 │  │ CPUs: 64 │  │ GPUs: 4  │              │
│  │ RAM: 256G│  │ RAM: 512G│  │ RAM: 1TB │              │
│  └──────────┘  └──────────┘  └──────────┘              │
└─────────────────────────────────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────────────┐
│              SHARED STORAGE SYSTEMS                      │
│  • $HOME: Your files, backed up (15GB default)          │
│  • $SCRATCH: Temporary work space (not backed up)       │
│  • $GROUP: Shared lab/group storage                     │
│  • $OAK: Large-scale storage (purchased)                │
└─────────────────────────────────────────────────────────┘
```

### Key Components Explained

**1. Login Nodes**
- Your entry point to the cluster
- Used for: editing files, submitting jobs, light file operations
- **NOT** for: running computations, heavy processing
- Shared by all users, so be considerate!

**2. Compute Nodes**
- Where your actual computations run
- Various configurations (CPU-only, GPU, high-memory)
- Accessed only through the job scheduler

**3. Job Scheduler (SLURM)**
- Manages who gets to use which resources and when
- Implements fair-share policies
- Prioritizes jobs based on various factors

**4. Storage Systems**
- Multiple file systems with different purposes
- Important to understand quotas and backup policies

---

## Part 3: Advantages and Disadvantages

### ✅ Advantages of HPC

#### 1. **Massive Computational Power**
- **Scale**: Access to thousands of CPU cores and hundreds of GPUs
- **Example**: Process 500 subjects in parallel instead of sequentially
- **Impact**: Weeks of computation → Hours of computation

#### 2. **Large Memory Capacity**
- **Scale**: Nodes with up to 1-3 TB of RAM available
- **Example**: Load entire high-resolution atlases into memory
- **Impact**: Analyses impossible on laptops become feasible

#### 3. **Cost-Effective**
- **No hardware purchase**: No need to buy expensive servers
- **No maintenance**: Professional system administrators manage infrastructure
- **Free tier**: Sherlock offers free compute time to Stanford researchers
- **Economies of scale**: Shared costs across many users

#### 4. **Professional Infrastructure**
- **Reliability**: Enterprise-grade hardware and redundancy
- **Performance**: Optimized for scientific computing
- **Support**: Expert technical support team
- **Backup**: Regular backups of home directories

#### 5. **Software Availability**
- **Pre-installed**: Many neuroimaging tools ready to use
- **Licensed software**: Access to expensive commercial software
- **Module system**: Easy version management
- **Containers**: Support for Docker/Singularity

#### 6. **Reproducibility**
- **Consistent environment**: Same software versions for all
- **Documentation**: Version control and provenance tracking
- **Sharing**: Easy to share analysis environments

#### 7. **Parallel Processing**
- **Job arrays**: Run hundreds of similar jobs automatically
- **MPI support**: Multi-node parallel applications
- **GPU acceleration**: Deep learning and specialized tasks

#### 8. **Data Management**
- **Large storage**: Petabytes of available storage
- **Fast I/O**: High-performance parallel file systems
- **Shared storage**: Collaboration within research groups

### ❌ Disadvantages of HPC

#### 1. **Learning Curve**
- **Linux/Unix**: Requires command-line proficiency
- **Job schedulers**: New concepts (SLURM, queues, partitions)
- **Shell scripting**: Need to write submission scripts
- **Time investment**: Initial learning takes time

#### 2. **Wait Times**
- **Queue delays**: May wait minutes to hours for resources
- **Not instant**: Unlike running on local machine
- **Resource contention**: Popular partitions can be busy
- **Planning needed**: Can't just run code immediately

#### 3. **Remote Access Only**
- **Network required**: Can't work offline
- **VPN needed**: May require VPN for off-campus access
- **Latency**: GUI applications may be slow
- **Connection drops**: Network issues can interrupt work

#### 4. **Limited Interactivity**
- **Batch jobs**: Most work is non-interactive
- **Debugging harder**: Can't easily step through code
- **Visualization**: Limited GUI options
- **Iteration slower**: Submit → Wait → Check → Repeat

#### 5. **Resource Constraints**
- **Time limits**: Jobs have maximum runtime
- **Memory limits**: Must estimate resource needs
- **Storage quotas**: Limited space in $HOME
- **Fair share**: Can't monopolize resources

#### 6. **File Transfer Overhead**
- **Data movement**: Need to transfer data to/from cluster
- **Bandwidth limits**: Large transfers take time
- **Network dependency**: Requires good internet connection

#### 7. **Software Limitations**
- **Installation restrictions**: Can't install system software
- **Version constraints**: May not have latest versions
- **Compatibility issues**: Software may behave differently
- **Licensing**: Some software may not be available

#### 8. **Complexity**
- **Multiple file systems**: Need to understand storage hierarchy
- **Module system**: Learning which modules to load
- **Debugging remote**: Harder to troubleshoot issues
- **Job failures**: Many new ways for things to go wrong

### 🤔 HPC vs. Local Machine: Decision Matrix

| Factor | Use Local Machine | Use HPC |
|--------|-------------------|---------|
| **Data Size** | < 10 GB | > 10 GB |
| **Memory Need** | < 16 GB RAM | > 16 GB RAM |
| **Computation Time** | < 1 hour | > 1 hour |
| **Number of Jobs** | 1-5 | > 10 |
| **GPU Requirements** | None/light | Deep learning |
| **Interactivity** | High | Low |
| **Learning Phase** | ✓ | Maybe |
| **Production Phase** | Maybe | ✓ |

---

## Part 4: Introduction to Stanford Sherlock

### What is Sherlock?

Sherlock is Stanford's main shared high-performance computing cluster, featuring over 7,900 CPU cores available to all researchers and more than 66,300 additional CPU cores available to Sherlock owners. With computing power exceeding 13.1 Petaflops, Sherlock ranks among the world's most powerful computing systems.

### Key Features

**🎓 Free for Stanford Researchers**
- No usage charge on Sherlock - no need to worry about costs when running computations
- Unlimited compute time on shared resources
- No limit on number of jobs

**🔬 Research-Focused**
- Supported by the Provost and Dean of Research
- Available to all Stanford faculty and their research teams
- For departmental or sponsored research only (not coursework)

**💻 Technical Specifications**
- Over 1,600 compute servers
- Various node types: standard CPU, GPU, high-memory
- Petabytes of storage
- High-speed interconnect for parallel jobs

**🏗️ Condominium Model**
- Base shared resources available to everyone
- Faculty can purchase dedicated nodes
- When owner nodes are idle, other owners can use them
- Purchasing owners get priority on their nodes

### Sherlock Architecture

```
Sherlock Cluster Overview:

┌─────────────────────────────────────────────┐
│  LOGIN NODES (sh-ln01, sh-ln02)            │
│  • Gateway to cluster                       │
│  • Light tasks only                         │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│  PARTITIONS (Resource Groups)               │
│                                             │
│  📌 normal    - Default partition           │
│  📌 dev       - Development/testing         │
│  📌 gpu       - GPU nodes                   │
│  📌 bigmem    - High-memory nodes           │
│  📌 owners    - PI-purchased nodes          │
│  📌 service   - Long-running services       │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│  STORAGE SYSTEMS                            │
│                                             │
│  🏠 $HOME     - 15GB, backed up             │
│  💾 $SCRATCH  - 100GB, NOT backed up        │
│  👥 $GROUP    - Shared lab storage          │
│  🗄️  $OAK      - Large-scale (purchased)    │
└─────────────────────────────────────────────┘
```

### Getting a Sherlock Account

**Prerequisites:**
- Stanford SUNet ID (or sponsored SUNet ID for external collaborators)
- Faculty sponsor
- Research purpose (departmental or sponsored research)

**Request Process:**
1. Faculty member emails srcc-support@stanford.edu
2. Include names and SUNet IDs of team members
3. Specify research purpose
4. Wait for account approval (usually quick)

**Important Notes:**
- No fee for accounts
- No limit on accounts per faculty member
- Not suitable for coursework or class assignments
- External collaborators can get sponsored SUNet IDs at no cost

---

## Part 5: Getting Started with Sherlock

### Connecting via SSH

**What is SSH?**
Secure Shell (SSH) is a network protocol for secure remote login and command execution.

#### On macOS/Linux:

```bash
# Open Terminal and type:
ssh <your_sunetid>@login.sherlock.stanford.edu

# Example:
ssh jdoe@login.sherlock.stanford.edu
```

#### On Windows:

**Option 1: Built-in SSH (Windows 10/11)**
```cmd
# Open Command Prompt or PowerShell
ssh <your_sunetid>@login.sherlock.stanford.edu
```

**Option 2: Windows Subsystem for Linux (WSL)**
- Provides full Linux environment
- Recommended for better compatibility
- See [WSL Installation Guide](https://docs.microsoft.com/en-us/windows/wsl/install)

### First Connection

When you first connect, you'll see:

```
The authenticity of host 'login.sherlock.stanford.edu' can't be established.
ECDSA key fingerprint is SHA256:eB0bODKdaCWtPgv0pYozsdC5ckfcBFVOxeMwrNKdkmg.
Are you sure you want to continue connecting (yes/no)?
```

Type `yes` and press Enter.

### Authentication

Sherlock requires two-factor authentication:
1. **Password**: Your SUNet password
2. **2FA Code**: From Duo Mobile or SMS

```
Password: [enter your SUNet password]
Duo two-factor login for <your_sunetid>

Enter a passcode or select one of the following options:

 1. Duo Push to XXX-XXX-1234
 2. SMS passcodes to XXX-XXX-1234

Passcode or option (1-2): 1
```

### Welcome to Sherlock!

Upon successful login, you'll see:

```
--------------------------------------------------------------------------
               Welcome to the Sherlock cluster
--------------------------------------------------------------------------
Sherlock is *NOT* approved for storing or processing HIPAA, PHI, PII 
nor any kind of High Risk data.
--------------------------------------------------------------------------
Docs     https://www.sherlock.stanford.edu/docs
Support  https://www.sherlock.stanford.edu/docs/#support
Status   https://status.sherlock.stanford.edu
--------------------------------------------------------------------------

[jdoe@sh-ln01 login ~]$
```

### Understanding Your Prompt

```
[jdoe@sh-ln01 login ~]$
 │    │        │     │
 │    │        │     └─ Current directory (~  = $HOME)
 │    │        └─ "login" indicates you're on a login node
 │    └─ Node name (sh-ln01 = Sherlock login node 01)
 └─ Your username
```

### Navigating the File System

```bash
# Where am I?
pwd
# Output: /home/users/jdoe

# What's in this directory?
ls

# More detailed listing
ls -lh

# Check your disk usage
df -h $HOME
du -sh $HOME/*

# Navigate to scratch space
cd $SCRATCH
pwd
# Output: /scratch/users/jdoe
```

### Understanding Sherlock Storage

| Location | Path | Quota | Backed Up | Purpose |
|----------|------|-------|-----------|---------|
| **HOME** | `$HOME` or `~` | 15 GB | ✅ Yes | Code, scripts, small files |
| **SCRATCH** | `$SCRATCH` | 100 GB | ❌ No | Temporary computation data |
| **GROUP** | `$GROUP_HOME` | Varies | ✅ Yes | Shared lab storage |
| **OAK** | `/oak/stanford/...` | Purchased | ❌ No | Large-scale storage |

**Best Practices:**
- 📝 **$HOME**: Store code, scripts, configuration files
- 🔄 **$SCRATCH**: Use for job input/output, temporary files
- 👥 **$GROUP**: Share data with lab members
- 🗄️ **$OAK**: Long-term large dataset storage

### Checking Your Quotas

```bash
# Check HOME quota
df -h $HOME

# Check SCRATCH quota
df -h $SCRATCH

# Check detailed usage
du -sh $HOME
du -sh $SCRATCH
```

### Module System

Sherlock uses a module system to manage software:

```bash
# See available modules
module avail

# Search for specific software
module spider fsl
module spider python

# Load a module
module load python/3.9.0

# See currently loaded modules
module list

# Unload a module
module unload python/3.9.0

# Unload all modules
module purge
```

### Example: Setting Up for Neuroimaging

```bash
# Load FSL
module load biology
module load fsl/6.0.4

# Load Python
module load python/3.9.0

# Load FreeSurfer
module load freesurfer/7.2.0

# Check what's loaded
module list

# Set FreeSurfer subject directory
export SUBJECTS_DIR=$SCRATCH/freesurfer_subjects
```

---

## Part 6: Sherlock OnDemand Web Interface

### What is OnDemand?

Sherlock OnDemand is a web-based interface that allows you to access the cluster through your browser, run interactive applications, manage files, and submit jobs without using the command line.

### Accessing OnDemand

**URL:** https://ondemand.sherlock.stanford.edu

**Login:**
1. Navigate to the URL
2. Enter your Stanford credentials
3. Complete 2FA authentication
4. Access the Dashboard

### OnDemand Dashboard Overview

```
┌────────────────────────────────────────────────────────┐
│  SHERLOCK ONDEMAND DASHBOARD                           │
├────────────────────────────────────────────────────────┤
│                                                         │
│  📁 Files          ► Browse and manage files           │
│  💼 Jobs           ► View and manage jobs              │
│  🖥️  Clusters       ► Shell access                      │
│  🎯 Interactive Apps ► GUI applications                │
│  ❓ Help           ► Submit support tickets            │
│                                                         │
└────────────────────────────────────────────────────────┘
```

### Key OnDemand Features

#### 1. **File Browser**

Navigate and manage files without command line:

- 📂 **Browse**: Click through directories
- ⬆️ **Upload**: Drag-and-drop files (< 10 GB)
- ⬇️ **Download**: Click to download files
- ✏️ **Edit**: Edit text files in browser
- 📋 **Copy/Move**: File operations with GUI
- 🗑️ **Delete**: Remove files easily

**How to Use:**
1. Click **Files** → **Home Directory** (or Scratch, Group, etc.)
2. Navigate through folders by clicking
3. Use the toolbar for file operations
4. Right-click for more options

#### 2. **Shell Access**

Terminal in your browser:

1. Click **Clusters** → **Sherlock Shell Access**
2. A terminal opens in your browser
3. Full command-line access, no SSH client needed!

**Great for:**
- Quick terminal access
- Users without SSH clients
- Accessing Sherlock from restricted networks

#### 3. **Interactive Applications**

OnDemand allows you to run interactive applications directly from the web interface, including Jupyter Notebooks, RStudio, MATLAB, VS Code, and TensorBoard.

##### **Available Apps:**

**Jupyter Notebook**
- Python, R, Julia support
- Interactive data analysis
- Visualization
- Access to all Sherlock storage

**RStudio Server**
- Full RStudio IDE in browser
- Access to R packages
- Project management
- Plotting and visualization

**VS Code Server**
- Full-featured code editor
- Extensions support
- Integrated terminal
- Git integration

**MATLAB**
- Full MATLAB environment
- Toolboxes available
- Interactive computing

**TensorBoard**
- Monitor deep learning training
- Visualize metrics
- Compare experiments

#### 4. **Job Composer**

Create and submit jobs through GUI:

**Steps:**
1. Click **Jobs** → **Job Composer**
2. Click **New Job** → **From Default Template**
3. Edit job script in browser
4. Specify job parameters
5. Click **Submit** button

**Benefits:**
- No need to write SLURM scripts manually (at first)
- Templates provided
- Visual job management
- Good for learning

### Using Jupyter Notebook via OnDemand

**Step-by-Step Guide:**

**Step 1: Launch Jupyter**
1. From Dashboard, click **Interactive Apps** → **Jupyter Notebook**

**Step 2: Configure Job**
Fill out the form:
```
Account (optional): [leave blank or enter PI group]
Partition: normal
Number of hours: 4
Number of cores: 4
Memory (GB): 16
GPU type (optional): [none for CPU-only work]
Number of GPUs: 0
Working Directory: $HOME or $SCRATCH
Modules: python/3.9.0
```

**Step 3: Launch**
- Click **Launch** button
- Job enters queue
- Wait for resources (usually quick on `dev` partition)

**Step 4: Connect**
- When ready, click **Connect to Jupyter**
- Jupyter interface opens in new tab
- You're now running on a compute node!

**Step 5: Work in Jupyter**
```python
# Example: Check you're on compute node
import socket
import os

print(f"Hostname: {socket.gethostname()}")
print(f"Home: {os.environ['HOME']}")
print(f"Scratch: {os.environ['SCRATCH']}")

# Example neuroimaging workflow
import nibabel as nib
import numpy as np

# Load MRI data
img = nib.load('/path/to/your/mri.nii.gz')
data = img.get_fdata()

# Process...
```

**Step 6: Manage Session**
- Return to OnDemand Dashboard
- See session info under **My Interactive Sessions**
- Can delete session when done

### Using RStudio via OnDemand

**Similar process:**

1. **Interactive Apps** → **RStudio Server**
2. Configure resources (partition, cores, memory, time)
3. Launch and wait
4. Connect to RStudio when ready

```r
# Example R code in RStudio
# Check you're on Sherlock
system("hostname")
system("echo $SCRATCH")

# Load neuroimaging packages
library(oro.nifti)

# Read NIfTI file
img <- readNIfTI("/path/to/mri.nii.gz")

# Analyze...
```

### Using VS Code via OnDemand

**Powerful web-based development:**

1. **Interactive Apps** → **VS Code Server**
2. Configure job parameters
3. Launch session
4. Access full IDE in browser

**Features:**
- Edit multiple files
- Integrated terminal
- Git support
- Extensions
- Debugging

### File Transfer via OnDemand

**Small files (< 10 GB):**
- Use built-in file browser
- Drag and drop upload
- Click to download

**Large files:**
- Use `scp`, `rsync`, or `rclone` from command line
- Or use Globus for very large transfers

### OnDemand Best Practices

✅ **DO:**
- Use OnDemand for interactive work
- Close sessions when done (saves resources)
- Start with small resource requests
- Use appropriate partitions (dev for testing)

❌ **DON'T:**
- Leave sessions running unnecessarily
- Request excessive resources
- Use for long-running batch jobs (use SLURM instead)
- Store large files in $HOME

---

## Part 7: Understanding SLURM Job Scheduler

### What is SLURM?

**SLURM** (Simple Linux Utility for Resource Management) is the job scheduler used on Sherlock. It manages:
- Who gets access to compute nodes
- For how long
- With what resources

### Key SLURM Concepts

**Job**
- An instance of your program/script
- Requests specific resources (CPUs, memory, time)
- Runs on compute node(s)

**Partition**
- Group of compute nodes with similar characteristics
- Different partitions for different purposes

**Job Script**
- Bash script with SLURM directives
- Specifies resources and commands to run

**Queue**
- Line of jobs waiting for resources
- Priority determined by various factors

### Sherlock Partitions

| Partition | Purpose | Max Time | Nodes | Access |
|-----------|---------|----------|-------|--------|
| **normal** | General computing | 48 hours | ~120 | Everyone |
| **dev** | Testing/development | 1 hour | Dedicated | Everyone |
| **gpu** | GPU computing | 48 hours | ~40 | Everyone |
| **bigmem** | Large memory jobs | 48 hours | ~10 | Everyone |
| **owners** | PI-purchased nodes | 7 days | Varies | Owners only |
| **service** | Long-running services | 7 days | Varies | Everyone |

### Basic SLURM Commands

```bash
# Submit a job
sbatch my_job.sh

# Check job status
squeue -u $USER

# Check specific job
squeue -j <job_id>

# Cancel a job
scancel <job_id>

# Cancel all your jobs
scancel -u $USER

# View job details
scontrol show job <job_id>

# Check partition info
sinfo -p normal

# View completed job info
sacct -j <job_id>

# Interactive session
srun --pty bash
```

### Creating Your First Job Script

**Example: simple_job.sh**

```bash
#!/bin/bash
#
#SBATCH --job-name=test_job
#SBATCH --output=output_%j.txt
#SBATCH --error=error_%j.txt
#
#SBATCH --time=01:00:00
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16GB
#SBATCH --partition=normal

# Load modules
module load python/3.9.0

# Print job info
echo "Job started at: $(date)"
echo "Running on node: $(hostname)"
echo "Working directory: $(pwd)"

# Run your code
python my_analysis.py

echo "Job ended at: $(date)"
```

**Understanding the directives:**

```bash
#SBATCH --job-name=test_job          # Name for your job
#SBATCH --output=output_%j.txt       # stdout file (%j = job ID)
#SBATCH --error=error_%j.txt         # stderr file
#SBATCH --time=01:00:00              # Time limit (HH:MM:SS)
#SBATCH --ntasks=1                   # Number of tasks
#SBATCH --cpus-per-task=4            # CPUs per task
#SBATCH --mem=16GB                   # Total memory
#SBATCH --partition=normal           # Which partition
```

**Submit the job:**

```bash
sbatch simple_job.sh
```

### Job Arrays for Multiple Subjects

**Perfect for neuroimaging with many subjects!**

```bash
#!/bin/bash
#SBATCH --job-name=process_subjects
#SBATCH --output=logs/subject_%A_%a.out
#SBATCH --error=logs/subject_%A_%a.err
#
#SBATCH --time=04:00:00
#SBATCH --cpus-per-task=4
#SBATCH --mem=32GB
#SBATCH --partition=normal
#
#SBATCH --array=1-20    # Process 20 subjects

# Array of subject IDs
subjects=(sub-01 sub-02 sub-03 ... sub-20)

# Get subject for this array task
subject=${subjects[$SLURM_ARRAY_TASK_ID - 1]}

echo "Processing $subject"

# Load modules
module load biology
module load fsl/6.0.4

# Process subject
bet $SCRATCH/data/${subject}/anat/${subject}_T1w.nii.gz \
    $SCRATCH/output/${subject}/${subject}_brain.nii.gz
    
echo "Finished $subject"
```

**Submit array job:**

```bash
# Create logs directory
mkdir -p logs

# Submit
sbatch array_job.sh

# This creates 20 jobs, one per subject!
```

### Interactive Sessions

**For testing and debugging:**

```bash
# Simple interactive session (1 hour, 4 CPUs, 16 GB)
srun --pty bash

# Specify resources
srun --pty --cpus-per-task=8 --mem=64GB --time=02:00:00 bash

# Use sh_dev shortcut (dev partition, 1 core, 4 GB, 1 hour)
sh_dev

# Interactive with GPU
srun --pty --gpus=1 --partition=gpu bash
```

### Monitoring Jobs

```bash
# See your jobs
squeue -u $USER

# Example output:
# JOBID    PARTITION  NAME           USER   ST  TIME  NODES
# 12345    normal     process_sub-01 jdoe   R   10:23    1
# 12346    normal     process_sub-02 jdoe   R   10:22    1
# 12347    normal     process_sub-03 jdoe   PD  0:00     1

# ST = Status: R (Running), PD (Pending), CG (Completing)

# Detailed job info
scontrol show job 12345

# Why is job pending?
squeue -j 12347 --start

# Check resource usage of running job
sstat -j 12345

# After job completes
sacct -j 12345 --format=JobID,JobName,MaxRSS,Elapsed,State
```

---

## Part 8: Best Practices for HPC

### 1. Resource Request Best Practices

#### Estimate Resources Accurately

❌ **Bad Practice:**
```bash
#SBATCH --time=7-00:00:00   # Request 7 days "just in case"
#SBATCH --mem=500GB         # Request huge memory
#SBATCH --cpus-per-task=64  # Request all cores
```

✅ **Good Practice:**
```bash
# Test with a single subject first
srun --pty --mem=32GB --time=01:00:00 bash
# Monitor with htop
# Note actual usage

# Then request slightly more than needed
#SBATCH --time=04:00:00     # Actual time + 20% buffer
#SBATCH --mem=40GB          # Actual mem + 20% buffer  
#SBATCH --cpus-per-task=4   # Only what you need
```

**Tips:**
- Start small and increase if needed
- Use `sh_dev` or short interactive sessions to test
- Monitor with `htop`, `nvidia-smi` (for GPU), `sacct`
- Over-requesting delays job start!

### 2. File System Best Practices

#### Use Appropriate Storage

```bash
# ❌ Bad: Everything in $HOME
cd $HOME
./run_analysis.sh  # Fills up 15GB quota!

# ✅ Good: Use $SCRATCH for computation
cd $SCRATCH
mkdir -p analysis_project/{data,results,logs}
cd analysis_project

# Copy only code to $HOME
cp $HOME/scripts/analysis.py .

# Run analysis, output to $SCRATCH
python analysis.py --input data/ --output results/

# Copy important results back to $HOME or $GROUP
cp results/final_report.pdf $HOME/reports/
```

**Storage Strategy:**

| Type | Store Where |
|------|-------------|
| Code, scripts | $HOME |
| Raw data | $GROUP or $OAK |
| Temporary processing | $SCRATCH |
| Final results | $GROUP or $OAK |
| Job logs | $SCRATCH or $GROUP |

#### Clean Up Regularly

```bash
# Check your usage
du -sh $HOME
du -sh $SCRATCH

# Find large files
find $SCRATCH -type f -size +1G -ls

# Remove old scratch files (>30 days)
find $SCRATCH -type f -mtime +30 -delete

# Clean temporary files
rm -rf $SCRATCH/tmp/*
```

### 3. Job Submission Best Practices

#### Use Descriptive Names

```bash
# ❌ Bad
#SBATCH --job-name=job1

# ✅ Good
#SBATCH --job-name=fmriprep_sub-01_ses-01
```

#### Organize Output Files

```bash
# ✅ Good organization
mkdir -p logs/{out,err}

#SBATCH --output=logs/out/%x_%j.out
#SBATCH --error=logs/err/%x_%j.err
# %x = job name, %j = job ID
```

#### Email Notifications

```bash
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=your.email@stanford.edu
```

### 4. Software Management Best Practices

#### Use Modules Properly

```bash
# ✅ Good: Specify versions
module load python/3.9.0
module load fsl/6.0.4

# ✅ Good: Save module list
module save my_analysis_env
module restore my_analysis_env

# ✅ Good: Load in job script
# Not in .bashrc!
```

#### Use Virtual Environments

```bash
# Create environment once
module load python/3.9.0
python -m venv $HOME/envs/neuro_env
source $HOME/envs/neuro_env/bin/activate
pip install nipype nilearn nibabel

# In job script
module load python/3.9.0
source $HOME/envs/neuro_env/bin/activate
python my_script.py
```

#### Use Containers for Reproducibility

```bash
# ✅ Best: Use Singularity containers
#SBATCH --job-name=fmriprep

module load singularity

singularity run --cleanenv \
    --bind $SCRATCH:/data \
    /scratch/containers/fmriprep-20.2.0.simg \
    /data/bids_dataset /data/derivatives participant
```

### 5. Testing Best Practices

#### Test Before Scaling

```bash
# 1. Test interactively
sh_dev
python my_script.py --subject sub-01

# 2. Test with single job
sbatch --time=01:00:00 --mem=16GB single_subject.sh

# 3. Check output carefully
# 4. Scale up with job array
sbatch --array=1-100 all_subjects.sh
```

#### Use Dev Partition

```bash
# Fast queue for testing
#SBATCH --partition=dev
#SBATCH --time=00:30:00
```

### 6. Monitoring Best Practices

#### Monitor Resource Usage

```bash
# While job is running
squeue -u $USER

# SSH to node (don't abuse this!)
ssh sh-101-58  # Use node from squeue
htop           # Check CPU/memory
nvidia-smi     # Check GPU usage
exit

# After job completes
sacct -j <jobid> --format=JobID,MaxRSS,MaxVMSize,Elapsed,State
```

#### Check Efficiency

```bash
# Was job efficient?
sacct -j 12345 --format=JobID,CPUTime,TotalCPU,Elapsed,MaxRSS

# CPUTime vs TotalCPU shows CPU utilization
# Compare MaxRSS to requested memory
```

### 7. Collaboration Best Practices

#### Share Data Properly

```bash
# ❌ Bad: Share via $HOME (limited space)

# ✅ Good: Use $GROUP
cp my_data.nii.gz $GROUP_HOME/shared/

# ✅ Good: Set permissions
chmod 750 $GROUP_HOME/shared/  # Group can read
chmod 640 my_data.nii.gz        # Group can read
```

#### Document Your Work

```bash
# Create README files
echo "# Analysis Pipeline" > README.md
echo "Run with: sbatch run_analysis.sh" >> README.md
echo "Author: $(whoami)" >> README.md
echo "Date: $(date)" >> README.md
```

### 8. Courtesy Best Practices

#### Be a Good Cluster Citizen

❌ **Don't:**
- Run heavy computations on login nodes
- Leave interactive sessions running unused
- Request resources you don't need
- Monopolize GPU nodes
- Fill up shared storage

✅ **Do:**
- Use compute nodes for computation
- Close sessions when done
- Request appropriate resources
- Share resources fairly
- Clean up old files

#### Login Node Etiquette

```bash
# ❌ Bad: Run analysis on login node
python heavy_analysis.py  # Don't do this!

# ✅ Good: Use compute node
srun --pty bash           # Get compute node
python heavy_analysis.py  # Now it's OK

# ✅ Good: Submit batch job
sbatch job_script.sh
```

### 9. Troubleshooting Best Practices

#### Save Information

```bash
# In your job script, save debugging info
echo "Job started: $(date)"
echo "Node: $(hostname)"  
echo "Directory: $(pwd)"
echo "Memory: $SLURM_MEM_PER_NODE"
echo "CPUs: $SLURM_CPUS_PER_TASK"

module list

# Your actual code
python script.py

echo "Job ended: $(date)"
```

#### Check Logs

```bash
# Always check error files
cat error_12345.txt

# Common issues to look for:
# - Module not loaded
# - File not found (wrong path)
# - Out of memory
# - Time limit exceeded
```

### 10. Reproducibility Best Practices

#### Version Everything

```bash
# Record software versions
module list > versions_$(date +%Y%m%d).txt

# Record Python packages
pip freeze > requirements.txt

# Record container versions
singularity --version > container_info.txt
```

#### Use Version Control

```bash
# Initialize git repo for your code
cd $HOME/my_project
git init
git add *.sh *.py
git commit -m "Initial commit"

# Push to GitHub
git remote add origin https://github.com/yourusername/project.git
git push -u origin main
```

---

## Part 9: Common Pitfalls and How to Avoid Them

### Pitfall 1: Running Computations on Login Nodes

**❌ Problem:**
```bash
[jdoe@sh-ln01 ~]$ python heavy_analysis.py
# This slows down the login node for everyone!
```

**✅ Solution:**
```bash
# Use interactive session
srun --pty bash
python heavy_analysis.py

# Or submit batch job
sbatch analysis_job.sh
```

### Pitfall 2: Filling Up $HOME

**❌ Problem:**
```bash
# Download large dataset to $HOME
cd $HOME
wget huge_dataset.tar.gz  # 50 GB!
# Quota exceeded! Can't log in!
```

**✅ Solution:**
```bash
# Use $SCRATCH for large data
cd $SCRATCH
wget huge_dataset.tar.gz

# Or use $GROUP/$OAK
cd $GROUP_HOME/datasets
wget huge_dataset.tar.gz
```

**Recovery:**
```bash
# If locked out, SSH and clean up
ssh jdoe@login.sherlock.stanford.edu
rm -rf $HOME/large_files/*
rm -rf $HOME/.cache/*
```

### Pitfall 3: Over-requesting Resources

**❌ Problem:**
```bash
#SBATCH --time=7-00:00:00   # 7 days
#SBATCH --mem=500GB
# Job waits forever in queue!
```

**✅ Solution:**
```bash
# Request only what you need
#SBATCH --time=04:00:00     # 4 hours (measured)
#SBATCH --mem=32GB          # 32 GB (tested)
```

### Pitfall 4: Not Checking Job Status

**❌ Problem:**
```bash
# Submit job and forget
sbatch my_job.sh
# Job fails, you don't notice for days
```

**✅ Solution:**
```bash
# Check status
squeue -u $USER

# Enable email notifications
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=your.email@stanford.edu

# Check logs regularly
tail -f output_12345.txt
```

### Pitfall 5: Wrong File Paths

**❌ Problem:**
```python
# Hardcoded local path in script
data_dir = "/Users/jdoe/data"  # Doesn't exist on cluster!
```

**✅ Solution:**
```python
import os

# Use environment variables
data_dir = os.path.join(os.environ['SCRATCH'], 'data')

# Or use command-line arguments
import argparse
parser = argparse.ArgumentParser()
parser.add_argument('--data-dir', required=True)
```

### Pitfall 6: Not Loading Modules

**❌ Problem:**
```bash
#!/bin/bash
#SBATCH --job-name=analysis

# Forgot to load modules!
python script.py  # python: command not found
```

**✅ Solution:**
```bash
#!/bin/bash
#SBATCH --job-name=analysis

# Load required modules
module load python/3.9.0
module load biology
module load fsl/6.0.4

python script.py
```

### Pitfall 7: Assuming Job Ran Successfully

**❌ Problem:**
```bash
# Job shows "COMPLETED" but actually failed!
# Check log files!
```

**✅ Solution:**
```bash
# Check exit status
sacct -j 12345 --format=JobID,State,ExitCode

# Always check log files
cat error_12345.txt
cat output_12345.txt

# Add error checking to scripts
python script.py || exit 1
```

### Pitfall 8: Not Testing First

**❌ Problem:**
```bash
# Submit 100-subject job array without testing
#SBATCH --array=1-100
# All 100 jobs fail with same error!
```

**✅ Solution:**
```bash
# Test with one subject first
#SBATCH --array=1-1
sbatch test_job.sh

# Check it works
# Then scale up
#SBATCH --array=1-100
```

---

## Part 10: Real-World Neuroimaging Examples

### Example 1: Brain Extraction with FSL BET

**Goal:** Extract brain from T1w images for 50 subjects

**Step 1: Test interactively**
```bash
# Get interactive session
sh_dev

# Load FSL
module load biology
module load fsl/6.0.4

# Test on one subject
bet $SCRATCH/data/sub-01/anat/sub-01_T1w.nii.gz \
    $SCRATCH/output/sub-01/sub-01_brain.nii.gz \
    -R -f 0.5

# Check output
fslview $SCRATCH/output/sub-01/sub-01_brain.nii.gz
```

**Step 2: Create job array script**

**brain_extraction.sh:**
```bash
#!/bin/bash
#SBATCH --job-name=brain_extract
#SBATCH --output=logs/bet_%A_%a.out
#SBATCH --error=logs/bet_%A_%a.err
#
#SBATCH --time=00:30:00
#SBATCH --cpus-per-task=1
#SBATCH --mem=8GB
#SBATCH --partition=normal
#
#SBATCH --array=1-50

# Subject list
subjects=($(ls $SCRATCH/data | grep "sub-"))
subject=${subjects[$SLURM_ARRAY_TASK_ID - 1]}

echo "Processing $subject"

# Load module
module load biology
module load fsl/6.0.4

# Create output directory
mkdir -p $SCRATCH/output/${subject}

# Run BET
bet $SCRATCH/data/${subject}/anat/${subject}_T1w.nii.gz \
    $SCRATCH/output/${subject}/${subject}_brain.nii.gz \
    -R -f 0.5

echo "Finished $subject"
```

**Step 3: Submit**
```bash
# Create logs directory
mkdir -p logs

# Submit array job
sbatch brain_extraction.sh

# Monitor
watch -n 10 squeue -u $USER
```

### Example 2: fMRIPrep Pipeline

**Goal:** Preprocess fMRI data using fMRIPrep container

**Step 1: Prepare BIDS dataset**
```bash
cd $SCRATCH
mkdir -p fmriprep_project/{bids_data,derivatives,scratch}

# Your BIDS dataset
ls bids_data/
# sub-01/ sub-02/ ... dataset_description.json
```

**Step 2: Get fMRIPrep Singularity image**
```bash
cd $SCRATCH/containers

# Pull from Docker Hub
module load singularity
singularity pull docker://nipreps/fmriprep:20.2.7
```

**Step 3: Create job script**

**run_fmriprep.sh:**
```bash
#!/bin/bash
#SBATCH --job-name=fmriprep
#SBATCH --output=logs/fmriprep_%A_%a.out
#SBATCH --error=logs/fmriprep_%A_%a.err
#
#SBATCH --time=24:00:00
#SBATCH --cpus-per-task=16
#SBATCH --mem=64GB
#SBATCH --partition=normal
#
#SBATCH --array=1-20

# Get subject
subjects=($(ls $SCRATCH/fmriprep_project/bids_data | grep "sub-"))
subject=${subjects[$SLURM_ARRAY_TASK_ID - 1]}

echo "Processing $subject with fMRIPrep"

# Load Singularity
module load singularity

# Set directories
BIDS_DIR=$SCRATCH/fmriprep_project/bids_data
OUTPUT_DIR=$SCRATCH/fmriprep_project/derivatives
WORK_DIR=$SCRATCH/fmriprep_project/scratch/${subject}
CONTAINER=$SCRATCH/containers/fmriprep_20.2.7.sif

# FreeSurfer license
export FS_LICENSE=$HOME/license.txt

# Run fMRIPrep
singularity run --cleanenv \
    --bind $BIDS_DIR:/data:ro \
    --bind $OUTPUT_DIR:/out \
    --bind $WORK_DIR:/work \
    $CONTAINER \
    /data /out participant \
    --participant-label ${subject#sub-} \
    --work-dir /work \
    --fs-license-file $FS_LICENSE \
    --n-cpus $SLURM_CPUS_PER_TASK \
    --mem-mb 64000 \
    --output-spaces MNI152NLin2009cAsym:res-2 \
    --skip-bids-validation

echo "Finished $subject"
```

**Step 4: Submit**
```bash
mkdir -p logs
sbatch run_fmriprep.sh
```

### Example 3: FreeSurfer Cortical Reconstruction

**Goal:** Run FreeSurfer recon-all on multiple subjects

**recon_all.sh:**
```bash
#!/bin/bash
#SBATCH --job-name=freesurfer
#SBATCH --output=logs/fs_%A_%a.out
#SBATCH --error=logs/fs_%A_%a.err
#
#SBATCH --time=20:00:00
#SBATCH --cpus-per-task=4
#SBATCH --mem=16GB
#SBATCH --partition=normal
#
#SBATCH --array=1-30

# Get subject
subjects=($(ls $SCRATCH/data | grep "sub-"))
subject=${subjects[$SLURM_ARRAY_TASK_ID - 1]}

echo "Running FreeSurfer on $subject"

# Load FreeSurfer
module load biology
module load freesurfer/7.2.0

# Set subjects directory
export SUBJECTS_DIR=$SCRATCH/freesurfer_subjects

# Run recon-all
recon-all \
    -s $subject \
    -i $SCRATCH/data/${subject}/anat/${subject}_T1w.nii.gz \
    -all \
    -parallel \
    -openmp $SLURM_CPUS_PER_TASK

echo "Finished $subject"
```

### Example 4: Python Analysis with Nilearn

**Goal:** Functional connectivity analysis

**connectivity_analysis.py:**
```python
#!/usr/bin/env python3
import os
import sys
import nibabel as nib
import numpy as np
from nilearn import plotting, datasets
from nilearn.maskers import NiftiLabelsMasker
from nilearn.connectome import ConnectivityMeasure

# Get subject from command line
subject = sys.argv[1]

print(f"Processing {subject}")

# Load data
scratch = os.environ['SCRATCH']
fmri_file = f"{scratch}/derivatives/{subject}/func/{subject}_task-rest_space-MNI_desc-preproc_bold.nii.gz"
confounds_file = f"{scratch}/derivatives/{subject}/func/{subject}_task-rest_desc-confounds_timeseries.tsv"

# Load atlas
atlas = datasets.fetch_atlas_harvard_oxford('cort-maxprob-thr25-2mm')

# Extract time series
masker = NiftiLabelsMasker(
    labels_img=atlas.maps,
    standardize=True,
    memory='nilearn_cache'
)

time_series = masker.fit_transform(fmri_file)

# Compute connectivity
conn_measure = ConnectivityMeasure(kind='correlation')
correlation_matrix = conn_measure.fit_transform([time_series])[0]

# Save
output_dir = f"{scratch}/connectivity/{subject}"
os.makedirs(output_dir, exist_ok=True)
np.save(f"{output_dir}/{subject}_connectivity.npy", correlation_matrix)

print(f"Finished {subject}")
```

**Job script:**
```bash
#!/bin/bash
#SBATCH --job-name=connectivity
#SBATCH --output=logs/conn_%A_%a.out
#SBATCH --error=logs/conn_%A_%a.err
#
#SBATCH --time=02:00:00
#SBATCH --cpus-per-task=4
#SBATCH --mem=32GB
#SBATCH --partition=normal
#
#SBATCH --array=1-50

# Subject list
subjects=($(ls $SCRATCH/derivatives | grep "sub-"))
subject=${subjects[$SLURM_ARRAY_TASK_ID - 1]}

# Load Python
module load python/3.9.0

# Activate environment
source $HOME/envs/neuro/bin/activate

# Run analysis
python connectivity_analysis.py $subject
```

---

## 📚 Additional Resources

### Sherlock Documentation
- [Official Sherlock Docs](https://www.sherlock.stanford.edu/docs/)
- [OnDemand User Guide](https://www.sherlock.stanford.edu/docs/user-guide/ondemand/)
- [SLURM Documentation](https://slurm.schedmd.com/)

### Training and Support
- [Sherlock Onboarding Sessions](https://srcc.stanford.edu/events)
- [SRCC Office Hours](https://srcc.stanford.edu/office-hours)
- Email: srcc-support@stanford.edu
- [Status Page](https://status.sherlock.stanford.edu/)

### External Resources
- [SLURM Cheat Sheet](https://slurm.schedmd.com/pdfs/summary.pdf)
- [Linux Command Line Tutorial](https://ryanstutorials.net/linuxtutorial/)
- [Software Carpentry - Unix Shell](https://swcarpentry.github.io/shell-novice/)

---

## 🎓 Summary

### Key Takeaways

1. **HPC provides massive computational power** but requires learning new skills
2. **Sherlock is free** for Stanford researchers with no usage limits
3. **OnDemand** offers user-friendly web interface for interactive work
4. **SLURM** manages resources fairly across all users
5. **Best practices** ensure efficient use and good cluster citizenship
6. **Test first** on small scale, then expand to full dataset
7. **Use appropriate storage** ($HOME for code, $SCRATCH for computation)
8. **Monitor your jobs** and check logs carefully
9. **Be respectful** of shared resources and other users
10. **Ask for help** when needed - SRCC support is excellent!

### Next Steps

1. ✅ Request a Sherlock account (if you haven't)
2. ✅ Log in via SSH and explore OnDemand
3. ✅ Complete the tutorial exercises
4. ✅ Run a test job on your own data
5. ✅ Scale up to full analysis
6. ✅ Share your workflows with lab mates

---

## 🏋️ Practice Exercises

### Exercise 1: Basic Navigation
1. Log in to Sherlock
2. Check your disk quotas
3. Create a project directory in $SCRATCH
4. Load Python module and check version

### Exercise 2: Interactive Session
1. Request interactive session with sh_dev
2. Load FSL module
3. Check FSL version
4. Exit session

### Exercise 3: Simple Batch Job
1. Create a simple Python script
2. Write a SLURM job script
3. Submit the job
4. Check status and output

### Exercise 4: OnDemand
1. Log in to OnDemand
2. Browse your files
3. Launch a Jupyter session
4. Run simple Python code

### Exercise 5: Job Array
1. Create a list of 5 "subjects"
2. Write job array script to process each
3. Submit and monitor
4. Check all outputs

---

**Tutorial Version:** 1.0  
**Last Updated:** November 2025  
**Course:** BIOS 278, Stanford University

---

## Acknowledgments

This tutorial is based on the official Stanford Sherlock documentation and incorporates best practices from the Stanford Research Computing Center. Special thanks to the SRCC team for maintaining excellent documentation and providing outstanding support to the Stanford research community.
