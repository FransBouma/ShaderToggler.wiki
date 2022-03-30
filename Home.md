General things to take into account:

In the `bind_pipeline` we get the shader handle that's to be bound. We have to store that with the current active pipeline. DX12 can have multiple bound shaders. 

If a drawcall (draw or drawindexed event) is received, check if the bound shaders are in the list to be blocked. If so, return true from the event to make the drawcall a no-op.
