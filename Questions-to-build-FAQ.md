Go ahead and edit / paste questions below along with the channel it was posted in:

```
Channel: General
**Q: how do you set the asset processor to only do a certain amount of jobs?**

**A: The file with the minimum number of jobs and maximum number of jobs for the AssetProcessor is located at:
<engine-root>/Registry/AssetProcessorPlatformConfig.setreg
We can also override it by placing that json section in your own *.setreg file as follows**


{
    "Amazon": {
        "AssetProcessor": {
            "Settings": {
                "Jobs": {
                    "minJobs": 1,
                    "maxJobs": <Change This Value>
                }
            }
        }
    }
}
```
