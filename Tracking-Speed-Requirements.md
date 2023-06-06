Target response time of 0.1 seconds

OVA5647 datasheet shows the following options for capturing video:
![image](https://github.com/LordLadybug/LaserTracker/assets/34900293/8cb86f1a-e347-4218-9723-b36bef3fd433)

0.1 seconds = 10 Hz, so if we use rule of 2 frames per response time, video quality is 1080p or lower (>20 fps)
If we instead use a 10:1 rule of thumb of 10 frames per response time, video quality is restricted to QVGA (120 fps), possibly being able to use VGA quality at 90 FPS. -> Implement a version with QVGA quality and a version with VGA quality and compare performance on image processing code (number of false positives/negatives on ruler detection) and response time.

Do same time study for the servo mechanism using SG90 datasheet.

![image](https://github.com/LordLadybug/LaserTracker/assets/34900293/cf4fc918-d7ec-459e-bf77-502712fe0683)

A >60° position error makes it not possible to correct within desired response time without extra gearing to speed up swivelling action.
Even with 30 fps option, enough time to grab 1 frame of data and correct for 30 degrees of position error.