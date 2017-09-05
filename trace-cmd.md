#### Capturing traces
Example trace-cmd command to capture a trace.dat file with amdgpu gpu information:
```
trace-cmd record -i \
    -p function \
    -e "sched:sched_switch" \
    -e "sched:sched_process_exec" \
    -e "sched:sched_process_fork" \
    -e "sched:sched_process_exit" \
    -e "amdgpu:amdgpu_vm_flush"  \
    -e "amdgpu:amdgpu_cs_ioctl"  \
    -e "amdgpu:amdgpu_sched_run_job"  \
    -e "drm:drm_vblank_event"  \
    -e "drm:drm_vblank_event_queued"  \
    -e "amdgpu:amdgpu_vm_flush" \
    -e "amdgpu:amdgpu_cs_ioctl" \
    -e "amdgpu:amdgpu_sched_run_job" \
    -e "amdgpu:amdgpu_ttm_bo_move" \
    -e "*fence:*fence_signaled"  \
    sleep 2
```
_Note: amdgpu events require Linux kernel v4.12+_

#### trace-cmd links
* [trace-cmd: A front-end for Ftrace](https://lwn.net/Articles/410200/)
* [trace-cmd tips](http://elinux.org/Ftrace)
* [trace-cmd tracing](https://burzalodowa.wordpress.com/2013/07/19/trace-cmd/)
* upstream source: ```git://git.kernel.org/pub/scm/linux/kernel/git/rostedt/trace-cmd.git```
* trace-cmd capture is integrated into steamvr. Enable GPU profiling then press F6 to capture and launch gpuvis.

#### To capture tgid (thread group information), you will need this modified trace-cmd:
```https://github.com/mikesart/trace-cmd```

Several of the trace-cmd changes have been submitted upstream (waiting for merge):  
[[https://www.mail-archive.com/linux-kernel@vger.kernel.org/msg1467935.html]]

Patches for tgid information will be submitted after above patches are accepted. Specifically, these commits add tgid information to the trace file:
```
* Add tgid support to trace record and report
* Read tgid info from procfs if saved_tgids file not found
* When saved_tgids file is empty, read tgid info from procfs
```

### Gpuvis tgid screenshots

#### Thread group information in main gpuvis window
[[/images/gpuvis_tgid_tooltip.jpg]]

#### Thread group information in ```Info for 'trace.dat'``` (Under Options Menu)
[[/images/gpuvis_tgid_info.jpg]]

#### Context menu item for hiding tgid process rows
[[/images/gpuvis_tgid_hide.jpg]]