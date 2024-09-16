# Optimization
## Performance Measurements 9/16/2024
**PC Specs:**
GPU: 3070ti 

CPU: 5900x 

RAM: 32gb 3600mhz 

| Camera View  | Lights off FPS | Lights on FPS | Music on w/Synchronize | All LED Effects |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Dynamic Aerial View   | 50 | 32 | 15 | 15 |
| Freelook   | 50-180 Depends on # of objects in view   | 30-120 Depends on # of objects in view   | 15   | 15 |
| Fixed Angle: Default   | 85 | 60 | 15 | 15 |
| Fixed Angle: Lower Deck   | 200 | 160-200 Unstable   | 15   | 15 |
| Fixed Angle: Upper Deck   | 200 | 160-200 Unstable   | 15   | 15 |
| Fixed Angle: Top Deck   | 200 | 160-200 Unstable   | 15   | 15 |
| Fixed Angle: Corner Bird View   | 50   | 32   | 15   | 15 |

### **Performance Summary:**

Until a color of the lights is selected, the FPS of the software is greatly increased. Currently all functions that affect the colors of the LEDs cause extreme dips in performance. The amount of LED objects in view greatly affects the performance of the software as well, not only decreasing the performance but also causing some performance instability. Using the Unity Profiler showed a high load in both scripts and rendering. 

### **Identified Potential Causes of High Script Load**

ColorController.Update 

ColorController.setRandom 

RenderPipelineManager.DoRenderLoopInterval 

Int_UniversalRenderTotal 

Int_RenderCamera 

GlowFadeController.Update 

MusicSynchronizer.Update 

 

### **Potential Causes of High Render Load**

Using the Frame Debugger shows that the software has 16 SRP Batches per frame and roughly 391-400 draw calls per batch. This is extremely high and is likely the cause of a considerable portion of the rendering load. At the moment common performance fixes such as occlusion culling, post processing, and dynamic batching have not led to any improvements in performance. 

 

## **Potential Fps Optimization Techniques**

Disable colliders on all LEDs 

Implement a Texture Atlas 

Implement a Tick system 

Combine meshes of LEDs 

Simplify shaders 

Object pooling 

 

### **Additional Notes**

Stadium does not appear to be a source of any performance issues in terms of how complex the model is. 

Hexacode does not seem to do anything but does reduce performance slightly if a code is inputted. 

Changing colors causes large plateaus of script load to happen. 

Disabling color crossfade leads to decent performance gains, removing the plateau and replacing with a single spike. 

The flash feature has the high render and script load the other two intensity features have but also additionally causes spikes in script load on top of the existing load. It appears to use GlowFadeController which may be the source of that problem. 

Continual Random does not visibly affect performance as much as the other features but does has massive spikes in load while active. 

Changing color and intensity leads to heavy script load that largely overshadows the render load. 

### **Links to what I used to learn about optimization**

[Optimize Your Games In Unity – The Ultimate Guide](https://awesometuts.com/blog/optimize-unity-game/?utm_source=post&utm_medium=reddit)

[Big Thread Of Optimization Tips : r/Unity3D (reddit.com)](https://www.reddit.com/r/Unity3D/comments/njrqhu/big_thread_of_optimization_tips/)

[How to profile and optimize a game | Unite Now 2020](https://www.youtube.com/watch?v=uXRURWwabF4)

[Optimization tips for maximum performance – Part 1 | Unite Now 2020](https://www.youtube.com/watch?v=ZRDHEqy2uPI)

[Optimization tips for maximum performance – Part  2 | Unite Now 2020](https://www.youtube.com/watch?v=EK8sX8oCQbw)