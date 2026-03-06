# nf-cascade: Technical details

The `nf-cascade` repository demonstrates a method for daisy-chaining independent Nextflow workflows into a single meta-pipeline. Here are the key tricks and technical implementations that enable this behavior:

### 1. Nested Workflow Execution (The `exec:` Block)
The core of the pipeline is the `NEXTFLOW_RUN` module. Instead of using a standard `script:` block (which targets a compute node), it uses an `exec:` block.
- **The Trick**: `exec:` runs native Groovy code on the **submission node** (the same node running the parent pipeline).
- **Benefit**: This allows the child Nextflow process to inherit the parent's environment, credentials, and job submission capabilities (e.g., submitting its own child pipeline jobs to SLURM).

### 2. Manual Cache & Resume Management
Normally, Nextflow manages its own work directory. In a nested setup, if the child pipeline fails, the child pipeline's work directory might be lost (e.g. when using `script:`) or changed (invalidates cache).
- **The Trick**: The pipeline explicitly creates and manages a `cache_dir` for each child pipeline:
  ```groovy
  def cache_path = file(cache_dir)
  assert cache_path.mkdirs()
  // ...
  def process = nxf_cmd.execute(null, cache_path.toFile())
  ```
- **Benefit**: This ensures that even if the parent pipeline is restarted, the child pipelines can use the `-resume` flag effectively because their execution directory remains stable.

### 3. URI-based File Handling (Avoiding Cache Invalidation)
Native Groovy processes do not support standard Nextflow file staging, but there's a more subtle "trick" here in how paths are passed.
- **The Trick**: Input paths (like the `cache_dir`) are converted to URI strings using `.toUriString()` and passed as `val` instead of `path`.
- **Benefit**: If these were passed as `path` or `file` objects, Nextflow's task tracking would monitor the directory for changes. Since the child process writes its logs and outputs into this directory, Nextflow would detect a "modified input" and invalidate the cache, preventing `-resume` from working. By passing a `String` (URI), Nextflow treats it as a simple value and doesn't monitor the underlying filesystem directory for changes, keeping the cache valid.

### 4. Real-time Output Streaming
Running a pipeline inside a pipeline often hides the child's progress.
- **The Trick**: The implementation uses `consumeProcessOutput` to bridge the child process's I/O to the parent's terminal:
  ```groovy
  process.consumeProcessOutput(System.out, System.err)
  ```
- **Benefit**: Users see the output of the sub-workflows in their main terminal window in real-time, providing immediate feedback on progress or failures.

### 5. Dynamic Samplesheet Bridging
Connecting two independent workflows often requires a transformation step (e.g., `fetchngs` outputs a directory of FASTQs, but `mag` needs a CSV samplesheet).
- **The Trick**: The pipeline uses custom Groovy functions (`createMagSamplesheet`, `createFuncscanSamplesheet`) to:
  1. Scan the output directory of a completed sub-workflow using `file(results.resolve(...))`.
  2. Dynamically construct a CSV string.
  3. Use `collectFile` to write this string to a physical file that the next workflow can consume.
- **Benefit**: Completely automates the "handshake" between workflows without requiring manual intermediate steps.

### 6. Global Error Strategy (`errorStrategy = 'finish'`)
In a standard pipeline, if one task fails, everything might be killed immediately.
- **The Trick**: The `nextflow.config` sets `errorStrategy = 'finish'`.
- **Benefit**: If one sub-workflow in a parallel chain fails (e.g., `taxprofiler` fails but `mag` is still running), Nextflow will allow the other active sub-workflows to complete and gracefully shut down, preventing "stale" lock files in the child directories.

### 7. Configuration Injection
The pipeline allows passing specific `-params-file` and `-c` (config) flags to each sub-workflow.
- **The Trick**: It uses a helper `readWithDefault` to optionally include these files only if they are provided in the parameters.
- **Benefit**: High flexibility—you can run a standard `nf-core` pipeline but inject custom resource limits or parameter overrides specific to this "cascade" run.

### 8. Cache cleaning
When a pipeline successfully completes, it cleans the cache of previous runs
- **The Trick**: It runs `nextflow clean -f -before last && find work -type d -empty -delete` as a follow up command.
- **Benefit**: The cache doesn't bloat from failed runs, and only keeps the last successful run.
