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