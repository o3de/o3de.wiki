There are three basic performance metrics (in _microseconds_) that can be collected on behalf of Atom (The O3DE 3D Graphics Renderer):  
1. **Graphics Simulation Time**: Measures the time spent inside RPISystem::Simulate().
2. **Graphics Render Time**: Measures the time spent inside RPISystem::RenderTick().
3. **Engine Cpu Time**: Measures the time spent in between calls to RPISystemComponent::OnSystemTick(). The inverse of this time equates to the "Frames Per Second" for the current scene: FPS=1'000'000/`Engine Cpu Time`.  

## How To Collect Performance Data
The type of data, how much data to and when to collect the data is user controllable via the following CVARs:
1.         r_metricsDataLogType=statistical [ ]
        r_metricsFrameCountPerCaptureBatch=1200 [ ]
        r_metricsNumberOfCaptureBatches=0 [ ]
        r_metricsWaitTimePerCaptureBatch=0[ ]