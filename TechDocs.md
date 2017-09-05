AMD GPU Events added to Linux Kernel v4.12 which gpuvis uses to create the gpu timeline.

[[/images/gpuvis_gfx.jpg]]

"gfx" row shows the "SW queue", "HW queue", and "HW Execution" durations. "gfx hw" row shows "HW Execution" sections.

Hovering the mouse over a "HW Execution" block in "gfx hw" will highlight the corresponding section in the "gfx" row and vice versa with a tooltip for details on event IDs, time, and duration.

### AMD GPU Events
From ```TraceEvents::calculate_event_durations()``` in [gpuvis.cpp](https://github.com/mikesart/gpuvis/blob/master/src/gpuvis.cpp)
```
 amdgpu_cs_ioctl   amdgpu_sched_run_job   fence_signaled
       |-----------------|---------------------|
       |user-->          |hw-->                |
                                               |
          amdgpu_cs_ioctl  amdgpu_sched_run_job|   fence_signaled
                |-----------------|------------|--------|
                |user-->          |hwqueue-->  |hw->    |  
```

#### amdgpu_cs_ioctl
```This event links a userspace submission with a kernel job.
    Appears when a job is received from userspace.
    Dictates the userspace PID for the whole unit of work.
      (The process that owns the work executing on the gpu represented by the bar.)
    Only event executed within the context of the userspace process.
```

#### amdgpu_sched_run_job
```
    Links a job to a dma_fence object, the queue into the HW event.
    Start of the bar in the gpu timeline;
        either right now if no job is running, or when the currently running job finishes
```

#### *fence_signaled
```
    Job completed: dictates the end of the bar
```

#### Example
````
  ; userspace submission
    SkinningApp-2837 475.1688: amdgpu_cs_ioctl:      sched_job=185904, timeline=gfx, context=249, seqno=91446, ring_name=ffff94d7a00d4694, num_ibs=3
  ; gpu starting job
            gfx-477  475.1689: amdgpu_sched_run_job: sched_job=185904, timeline=gfx, context=249, seqno=91446, ring_name=ffff94d7a00d4694, num_ibs=3
  ; job completed
         <idle>-0    475.1690: fence_signaled:       driver=amd_sched timeline=gfx context=249 seqno=91446
````

#### Notes
* amdgpu_cs_ioctl and amdgpu_sched_run_job have a common job handle
* We want to match timeline, context, seqno in the events
* There are separate timelines for each gpu engine
* There are two dma timelines (one per engine)
* 8 compute timelines (one per hw queue)
* They are all concurrently executed
* Many apps will only have a gfx timeline
* Expect to see traffic on some queues that was not directly initiated by an app as there is some work the kernel submits itself and that won't be linked to any cs_ioctl

### Linux scheduler events
```
    sched_switch (scheduler context-switch)
      prev_comm: thread_1
      prev_pid: 1154
      prev_state: [0|1|64] TASK_RUNNING:0, TASK_INTERRUPTABLE:1, TASK_UNINTERRUPTIBLE:2, TASK_DEAD:64, etc.
      next_comm: swapper/2
      next_pid: 0
```
```
    sched_wakeup / sched_wakeup_new (tracepoint called when task is actually woken)
      pid: 1144
      success: 1
      target_cpu: 4
```
```
    sched_migrate_task (task migrated to new cpu)
      com: rcu_sched
      pid: 8
      orig_cpu: 1
      dest_cpu: 4
```
```
    sched_process_exec (exec)
      filename: /home/mikesart/dev/amdgpu/pthreads
      pid: 1152
      old_pid: 1152
```
```
    sched_process_fork (do_fork)
      parent_comm: thread_main
      parent_pid: 1152
      child_comm: thread_main
      child_pid: 1154
```
```
    sched_process_exit (task exiting)
      Comm: thread_1-1154
      comm: thread_1
      pid: 1154
```
```
    sched_wait_task (waiting on task to unschedule)
```
```
    sched_process_wait (waiting task)
```