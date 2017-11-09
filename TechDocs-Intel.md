### Intel GPU Events

[[/images/gpuvis_intel.jpg]]
https://raw.githubusercontent.com/wiki/mikesart/gpuvis/images/gpuvis_intel.jpg

#### Supporting Intel GPU tracing in gpuvis
https://lists.freedesktop.org/archives/intel-gfx/2017-September/137622.html
```
On Wed, Sep 6, 2017, at 03:09 AM, Chris Wilson wrote:
> We already have those tracepoint equivs [to amdgpu] and a script to generate a
> similar visualisation: intel-gpu-tools/scripts/trace.pl, but only
> looking at the scheduling issue from the gpu pov. But it's really only a
> dev toy atm, plugging the gap between userspace and the gpu has been on
> the perennial wishlist.
```

#### Useful links
* https://cgit.freedesktop.org/xorg/app/intel-gpu-tools/tree/scripts/trace.pl
* https://lists.freedesktop.org/archives/intel-gfx/2017-January/118190.html
* https://people.freedesktop.org/~tursulin/trace-demo.html

#### Events

* i915_flip_request            ```"plane=%d, obj=%p"```
* i915_flip_complete           ```"plane=%d, obj=%p"```
* intel_gpu_freq_change        ```"new_freq=%u"```
* i915_gem_request_add         ```"dev=%u, ring=%u, ctx=%u, seqno=%u, global=%u"```
* **i915_gem_request_submit**     ```"dev=%u, ring=%u, ctx=%u, seqno=%u, global=%u"```
* **i915_gem_request_in**       ```"dev=%u, ring=%u, ctx=%u, seqno=%u, global=%u, port=%u"```
* **i915_gem_request_out**      ```"dev=%u, ring=%u, ctx=%u, seqno=%u, global=%u, port=%u"```
* intel_engine_notify          ```"dev=%u, ring=%u, seqno=$u, waiters=%u"```
* i915_gem_request_wait_begin  ```"dev=%u, ring=%u, ctx=%u, seqno=%u, global=%u, blocking=%u, flags=0x%x"```
* i915_gem_request_wait_end    ```"ring=%u, ctx=%u, seqno=%u, global=%u"```

**Bold events** require the ```CONFIG_DRM_I915_LOW_LEVEL_TRACEPOINTS``` Kconfig option to be enabled.

#### i915_gem_request_wait_*
```
i915_gem_request_wait_begin:
  key = db_key( ring, ctx, seqno )
  if !(key in reqwait)
    reqwait[ key ].start = s

parse i915_gem_request_wait_end
  key = db_key( ring, ctx, seqno )
  if ( key in reqwait )
    reqwait[ key ].end = s
```

#### i915_gem_request_*
[[/images/i915_diagram.jpg]]
https://raw.githubusercontent.com/wiki/mikesart/gpuvis/images/i915_diagram.jpg
* **queue**: Submit to execute. Requests waiting on fences and dependencies before they are runnable.  
  ```db[ key ].submit-delay = submit[ key ] - queue[ key ]```
* **ready**: Execute to start.  Runnable requests waiting for a slot on GPU.  
  ```req[ key ].execute-delay = req[ start ] - submit[ key ]```
* **execute**: Start to user interrupt. Requests executing on the GPU.  
  ```db[ key ].duration = db[ key ].notify - db[ key ].start```
* **ctxsave**: User interrupt to context complete.  
  ```db[key].context-complete-delay = db[key].end - db[key].notify```

```
i915_gem_request_add:
  key = db_key( ring, ctx, seqno )
  queue[ key ] = s

i915_gem_request_submit:
  key = db_key( ring, ctx, seqno )
  // submit[ key ] must not exist
  // queue[ key ] must exist
  submit[ key ] = s

i915_gem_request_in:
  key = db_key( ring, ctx, seqno )
  // db[ key ] must not exist
  // queue[ key ] must exist
  // submit[ key ] must exist
  req[ start ] = s
  req[ name ] = "ctx / seqno"
  req[ submit-delay ] = submit[ key ] - queue[ key ]
  req[ execute-delay ] = req[ start ] - submit[ key ]
  db[ key ] = req

i915_gem_request_out:
  gkey = global_key( ring, global_seqno )
  key = db_key( ring, ctx, seqno )

  // db[ key ] must exist
  // db[ key ].start must exist
  // db[ key ].end must not exist
  db[ key ].end = s

  if gkey in notify
    db[ key ].notify = notify[ gkey ]
  else
    // No notify so far. Maybe it will arrive later which
    // will be handled in the sanitation loop.
    db[ key ].notify = db[ key ].end
    db[ key ].no-notify = 1

  db[ key ].duration = db[ key ].notify - db[ key ].start
  db[ key ].context-complete-delay = db[ key ].end - db[ key ].notify

intel_engine_notify:
  gkey = global_key( ring, seqno )
  notify[ gkey ] = s
```