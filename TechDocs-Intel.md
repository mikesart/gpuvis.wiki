### Intel GPU Events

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

**Bold events** require the CONFIG_DRM_I915_LOW_LEVEL_TRACEPOINTS Kconfig option to be enabled.

#### i915_gem_request_wait_*
```
i915_gem_request_wait_begin:
  key = db_key( ring, ctx, seqno )
  if !(key in reqwait)
    reqwait[ key ].start = s
```
```
parse i915_gem_request_wait_end
  key = db_key( ring, ctx, seqno )
  if ( key in reqwait )
    reqwait[ key ].end = s
```

#### i915_gem_request_*
* **queue**: Submit to execute. Requests waiting on fences and dependencies before they are runnable.  
  ```db[ key ].submit-delay = submit[ key ] - queue[ key ]```
* **ready**: Execute to start.  Runnable requests waiting for a slot on GPU.  
  ```req[ key ].execute-delay = req[ start ] - submit[ key ]```
* **execute**: Start to user interrupt. Requests executing on the GPU.  
  ```db[ key ].duration = db[ key ].notify - db[ key ].start```
* **ctxsave**: User interrupt to context complete.  
  ```db[key].context-complete-delay = db[key].end - db[key].notify```

```
i915_gem_request_add
  key = db_key( ring, ctx, seqno )
  queue[ key ] = s

i915_gem_request_submit
  key = db_key( ring, ctx, seqno )
  // submit[ key ] must not exist
  // queue[ key ] must exist
  submit[ key ] = s

parse i915_gem_request_in
  key = db_key( ring, ctx, seqno )
  // db[ key ] must not exist
  // queue[ key ] must exist
  // submit[ key ] must exist
  req[ start ] = s
  req[ ring ] = ring
  req[ seqno ] = seqno
  req[ ctx ] = ctx
  req[ name ] = "ctx / seqno"
  req[ global ] = global_seqno
  req[ port ] = port
  req[ queue ] = queue[ key ]
  req[ submit-delay ] = submit[ key ] - queue[ key ]
  req[ execute-delay ] = req[ start ] - submit[ key ]
  db[ key ] = req

parse i915_gem_request_out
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
    // will be handled in the sanitation loop below.
    db[ key ].notify = db[ key ].end
    db[ key ].no-notify = 1

  db[ key ].duration = db[ key ].notify - db[ key ].start
  db[ key ].context-complete-delay = db[ key ].end - db[ key ].notify

parse intel_engine_notify
  gkey = global_key( ring, seqno )
  notify[ gkey ] = s
```