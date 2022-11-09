There are three basic performance metrics (in _microseconds_) that can be collected on behalf of Atom (The O3DE 3D Graphics Renderer):  
1. **Graphics Simulation Time**: Measures the time spent inside RPISystem::Simulate().
2. **Graphics Render Time**: Measures the time spent inside RPISystem::RenderTick().
3. **Engine Cpu Time**: Measures the time spent in between calls to RPISystemComponent::OnSystemTick(). The inverse of this time equates to the "Frames Per Second" for the current scene: FPS=1'000'000/`Engine Cpu Time`.  
4. **Frame Gpu Time**: Measures the time spent, per frame, in the GPU.

## How To Collect Performance Data
The type of data, how much data and when to collect the data is user controllable via the following CVARs:  
1. **r_metricsDataLogType**: Default value `statistical`. This CVAR is a string. If it starts with the letter 'a' or 'A', then the type of performance data will be "All Samples"(Verbose). This means that for each parameter a row of data will produced in the output file for each measured render frame. If data is captured for 10'000 frames, then 10'000 lines, per parameter, will be added to the output JSON file. If this string starts with a different letter then it will collect data in the compact "Statistical" format, which means that regardless of the number of frames only a single line of data will be produced per parameter. Each line of data will be a statistical summary over all the frames: min, max, avg, stdev and number of samples.
2. **r_metricsFrameCountPerCaptureBatch**= Default value `1200` frames. Number of frames per batch. Data is captured in batches. In this CVAR the user defines how many frames will be measured per batch. In "statistical" mode each batch will be represented as single line of statistical summary per parameter.
3. **r_metricsWaitTimePerCaptureBatch**: Default value `0` seconds. How many seconds to wait before capturing data on each batch.
4. **r_metricsNumberOfCaptureBatches**: Default value `0` batches (OFF, no data is collected). When this CVAR is greater than 0, the performance data collection will start for this amount of batches. Once this counter reaches back to 0 then the performance collection stops and a file named `<project>/user/Performance_Graphics_<Date>.json` will be available with the performance data.  
5. **r_metricsQuitUponCompletion**: Default value `false`. If set to `true`, the application will quit when Number Of Capture Batches reaches 0.  
6. **r_metricsMeasureGpuTime**: Default value `false`. When enabled, the metric `Frame Gpu Time` is collected. Use judiciously, as this metric, when enabled, can affect performance. For example, if a scene is running at 300fps, the performance may reduce to ~290fps .

Here is an example of the content of the output JSON file:  
```json
[
  {"name":"Graphics Simulation Time","cat":"Graphics","ph":"X","ts":1665748418715570,"pid":74772,"tid":1792,"args":{"avg":102.74759999999986,"min":76.0,"max":338.0,"sampleCount":2500,"units":"us","variance":374.0703223689477,"stdev":19.340897661922202,"mostRecentSampleValue":88.0},"dur":102},
  {"name":"Graphics Render Time","cat":"Graphics","ph":"X","ts":1665748418715758,"pid":74772,"tid":1792,"args":{"avg":16414.801200000027,"min":15229.0,"max":16838.0,"sampleCount":2500,"units":"us","variance":22914.26338391335,"stdev":151.37457971506757,"mostRecentSampleValue":16453.0},"dur":16414},
  {"name":"Engine Cpu Time","cat":"Graphics","ph":"X","ts":1665748418715802,"pid":74772,"tid":1792,"args":{"avg":16672.684273709503,"min":15537.0,"max":17977.0,"sampleCount":2499,"units":"us","variance":24357.791790214815,"stdev":156.06982985258495,"mostRecentSampleValue":16630.0},"dur":16672}
]
```
The `"dur"` property is the average value of the parameter in microseconds across all frames specified in `"args"."sampleCount"`. In the example above the number of frames was 2500.  

## Some examples:
### Example 1:  
Let's collect performance data on the AutomatedTesting project using the level named `DefaultLevel`:
In this example we'll wait 30 seconds, capture statistical data for only 1 batch of 2500 frames.
```
> D:
> cd GIT\o3de\build\bin\profile
> .\AutomatedTesting.GameLauncher.exe --r_metricsWaitTimePerCaptureBatch=30 --r_metricsFrameCountPerCaptureBatch=2500 --r_metricsNumberOfCaptureBatches=1 +LoadLevel=DefaultLevel
```
When completed you should see the following file with the results:
`D:\GIT\o3de\AutomatedTesting\user\Performance_Graphics_<date>.json`  

### Example 2:
Let's collect performance data on the Loft project using the level named `Interior_03.prefab`:
In this example we'll wait 30 seconds, capture statistical data for only 1 batch of 2500 frames, and quit when done.
```
> D:
> cd GIT\LoftSample\build\bin\profile
> .\LoftSample.GameLauncher.exe --r_metricsWaitTimePerCaptureBatch=30 --r_metricsFrameCountPerCaptureBatch=2500 --r_metricsNumberOfCaptureBatches=1 --r_metricsQuitUponCompletion=true +LoadLevel=D:\GIT\LoftSample\Prpject\Levels\ArchVis\Loft\Interior_03.prefab
```
When completed you should see the following file with the results:
`D:\GIT\LoftSample\user\Performance_Graphics_<date>.json`  

