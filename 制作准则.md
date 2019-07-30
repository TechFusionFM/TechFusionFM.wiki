### 剪辑
1. 确认所有音轨都有各自的文件(防止剪坏之后没有源文件)。
1. 剪。
1. 将两轨分别导出成为单独的音频文件，命名为 ##-Jerry-Cut 和 ##-Dean-Cut

### Audacity
1. 将两个文件同时导入 Audacity，试听来确认音轨已对齐
1. 点击 Effect -> Compressor, 使用默认值压缩音频 
![](https://d2mxuefqeaa7sj.cloudfront.net/s_C95AC175C151188B1FB177A05930B89D18C6003327BFA4727BFE08114B96C87A_1512148319612_Screen+Shot+2017-08-03+at+1.45.49+PM.png)

1. 点击 Effect -> Noise Reduction, 点击 Step 1 中的 “Get Noise Profile” 来检测噪音
1. 点击 Effect -> Noise Reduction，设置降噪程度如下 ￼
![](https://d2mxuefqeaa7sj.cloudfront.net/s_C95AC175C151188B1FB177A05930B89D18C6003327BFA4727BFE08114B96C87A_1512148347603_Screen+Shot+2017-08-03+at+1.49.31+PM.png)

1. 点击 Preview， 将耳机或音响开到耳朵能接受的最大音量，听噪音状态，
    1. 如果噪音过大，把 Noise reduction (dB) 适当调高，尽量不超过 10 dB。同时可以适当调高 Sensitivity， 尽量不要超过 6.0。
    1. 如果人声中高频部分被严重压缩， 把 Noise reduction (dB) 适当调低，尽量不低于 3dB。同时可以适当调低 Sensitivity， 尽量不要低于 1.0。
    1. 如果声音过小，把 Noise reduction (dB) 适当调低，尽量不低于 3dB。
    1. 如果合适，点击 OK。
1. 试听， 重复试听第七步中的噪音状态， 进行微调。
1. 点击 Effect -> Truncate Silence， 设置间隔缩减如下。 ￼
![](https://d2mxuefqeaa7sj.cloudfront.net/s_C95AC175C151188B1FB177A05930B89D18C6003327BFA4727BFE08114B96C87A_1512148343844_Screen+Shot+2017-08-03+at+1.58.10+PM.png)

1. 点击 Preview， 试听
    1. 如果间隔缩减完毕后句子之间间隔很密集，把 Truncate to: 设置调高， 0.4 至 0.6 秒为最佳范围。
    1. 如果间隔缩减完毕之后音量低的部分被意外剪掉，把 Level 调低，-30dB 至 -40dB 为最佳范围。
    1. 如果间隔缩减没什么效果，把 Level 调高，-30dB 至 -40dB 为最佳范围。
    1. 如果合适， 点击 OK。
1. 试听， 重复试听第十步中的噪音状态， 进行微调。
1. 点击 File -> Export Multiple，将文件导出为 AIFF 格式，点击 Export
1. 找到文件， 拖拽至 Logic Pro X 或 Garageband， 同时把主题曲导入，调节对齐。
1. 点击工具栏里面的 Automation （图标如下），将人声调高， 主题曲渐入渐出。
![](https://d2mxuefqeaa7sj.cloudfront.net/s_C95AC175C151188B1FB177A05930B89D18C6003327BFA4727BFE08114B96C87A_1512148393569_Screen+Shot+2017-08-03+at+2.06.06+PM.png)

1. 导出音频，发至手机上与其他播客音量对比，进行微调。
1. 使用 Podcast Chapters 写入元数据。
