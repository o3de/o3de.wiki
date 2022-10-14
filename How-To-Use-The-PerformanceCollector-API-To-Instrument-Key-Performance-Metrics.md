The `PerformanceCollector` API was introduced in this PR: https://github.com/o3de/o3de/pull/12551.  

The first customer of the API is the `RPISystemComponent` [RPISystemComponent Initializing The PerformanceCollector](https://github.com/o3de/o3de/blob/aa529d712e69d5b94058d2b23a00685151d64b86/Gems/Atom/RPI/Code/Source/RPI.Private/RPISystemComponent.cpp#L189).  

## How To Use The PerformanceCollector API
1. Make an instance of the PerformanceCollector:
```cpp
#include <AzCore/Debug/PerformanceCollector.h>

class MyClass {
    AZStd::unique_ptr<AZ::Debug::PerformanceCollector> m_performanceCollector;
}
```
2. Define in advance the Key Performance Metrics.
In this hypothetical example we'll collect two metrics:
> 2.1. `RunAI Time`: Measures the duration of a function named `MyClass::RunAI()`.  
> 2.2. `EnemySearchUpdate Time`: Measures the time spent between calls of a function called `MyClass::OnEnemySearchUpdated()`.
```cpp
#include <AzCore/Debug/PerformanceCollector.h>

class MyClass {
    void RunAI();
    void OnEnemySearchUpdated()();

    static constexpr string_view RunAITime = "RunAI Time";
    static constexpr string_view EnemySearchUpdateTime = "EnemySearchUpdate Time";
    AZStd::unique_ptr<AZ::Debug::PerformanceCollector> m_performanceCollector;
}
```

3. Initialize The PerformanceCollector.
```cpp
MyClass::MyClass()
{
            auto onBatchCompleteCallback = [](AZ::u32 pendingBatches) {
                AZ_TracePrintf("RPISystem", "Completed a performance batch, still %u batches are pending.\n", pendingBatches);
                r_metricsNumberOfCaptureBatches = pendingBatches;
            };

            auto performanceMetrics = AZStd::to_array<AZStd::string_view>({
                PerformanceSpecGraphicsSimulationTime,
                PerformanceSpecGraphicsRenderTime,
                PerformanceSpecEngineCpuTime,
                });
            m_performanceCollector = AZStd::make_unique<AZ::Debug::PerformanceCollector>(
                PerformanceLogCategory, performanceMetrics, onBatchCompleteCallback);
}
```


