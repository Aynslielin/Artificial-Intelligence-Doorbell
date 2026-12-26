# AI Doorbell

**National Taiwan Ocean University** · Department of Electrical Engineering  
MCU Interface and Driver Design · February–June 2024  
**Instructor** — Richard Kuo  
**Team** — Hsin-Wei Lin (林昕瑋), 吳玟頡, 邱筠婷, 陳微凌, 莊詠瑜, 溫翔宇

## 1. Project overview

This doorbell lets a resident watch a live video feed or review a visitor’s photo later. A Realtek AMB82-mini processes faces on the device, streams video over RTSP, and uploads snapshots to Google Drive when a face appears.

[Watch demo 1](https://youtu.be/YFg1xQlTuxs) · [Watch demo 2](https://www.youtube.com/watch?v=IumI-uAtkRU) · [Device firmware](demo_accomplish.ino) · [Google Apps Script](Google%20Appscript%20Code)

> **Project status** — The 2024 prototype used IFTTT and LINE Notify to deliver photos. [LINE retired LINE Notify on March 31, 2025](https://developers.line.biz/en/news/2024/?article=line-notify-will-be-discontinued&day=07&month=10). Recreating the notification step requires a replacement integration.

| On-device face recognition | Original LINE notification |
| --- | --- |
| ![Face detection overlay](face%20detection.jpg) | ![Visitor photo delivered through LINE Notify](line%20notify.jpg) |

*Figure 1. The live view identifies faces in the camera image. The phone screenshot shows the notification delivered by the original prototype.*

## 2. System architecture

A live stream helps someone who can check the door immediately. A stored snapshot helps someone who misses the visit. We used the same camera for both tasks and kept face recognition on the board so that the doorbell could decide when to take a picture locally.

```mermaid
flowchart TD
 A[JXF37 camera] --> B[Main video channel]
 A --> C[VGA RGB channel]
 C --> D[On-device face recognition]
 D -->|Names and boxes| E[Video overlay]
 B -->|H.264| E
 E --> F[RTSP viewer]
 D -->|Face present| G[Capture JPEG]
 B --> G
 G --> H[Google Apps Script]
 H --> I[Google Drive]
 I -. 2024 workflow .-> J[IFTTT]
 J -.-> K[LINE Notify]
```

*Figure 2. Live video and still-image storage share a camera. The dotted path shows the original notification service.*

[View the team’s original system diagram](https://github.com/Wuwenchie/smart-doorbell/blob/main/IMG_D14E690486E6-1.JPEG)

## 3. Camera configuration and embedded processing

The JXF37 camera supplies two video channels. The main channel provides H.264 video for RTSP viewing and JPEG snapshots for upload. A separate VGA RGB stream feeds the board’s face recognition engine at 10 frames per second.

| Channel | Format | Purpose |
| --- | --- | --- |
| Main | D1, H.264 and JPEG | Stream live video and supply a still image for upload |
| Recognition | VGA, RGB, 10 fps | Supply frames to the built-in recognition model |

The 10 fps setting applies to the recognition input. It does not measure the number of recognition results per second or the time it takes a notification to reach the phone.

## 4. What triggers a photograph?

The callback answers two separate questions. **Is a face visible?** determines whether to capture a photo. **Is the face recognized?** determines how to label it.

| Recognition result | Video overlay | Capture flag |
| --- | --- | --- |
| No face | No face label | Off |
| Unknown face | Red box and unknown label | On |
| Recognized face | Green box and returned name | On |

The callback updates the overlay for each face and sets one flag for the frame. The main loop checks that flag before capturing a JPEG. If a face remains visible, the flag can stay active across multiple passes through the loop.

## 5. From camera memory to Google Drive

```mermaid
sequenceDiagram
    participant Board as AMB82-mini
    participant Script as Apps Script
    participant Drive as Google Drive
    participant App as IFTTT
    participant Phone as LINE Notify
    Board->>Board: Capture JPEG and encode as Base64
    Board->>Script: POST encoded image over Wi-Fi
    Script->>Script: Decode image and create a blob
    Script->>Drive: Save image file
    opt Original 2024 notification workflow
        Drive-->>App: New image available
        App->>Phone: Deliver visitor photo
    end
```

*Figure 3. The upload ends with a saved image. Notification delivery depends on a separate automation.*

**Save the image.** The firmware sends Base64-encoded image data over Wi-Fi. The Apps Script `doPost(e)` handler decodes the payload and creates a file in Google Drive.

**Notify the resident.** In the original demonstration, an IFTTT automation forwarded the new photo through LINE Notify.

## 6. Integration and demonstration

Hsin-Wei Lin integrated RTSP streaming and the AMB82-mini’s built-in face recognition with Google Apps Script, Google Drive, and IFTTT. This gave residents two ways to check the door. They could open the live feed while a visitor was present or review a saved image after the visitor left.

| Doorbell demonstration 1 | Doorbell demonstration 2 |
| :---: | :---: |
| [![Play Doorbell demonstration 1](https://img.youtube.com/vi/YFg1xQlTuxs/hqdefault.jpg)](https://youtu.be/YFg1xQlTuxs) | [![Play Doorbell demonstration 2](https://img.youtube.com/vi/IumI-uAtkRU/hqdefault.jpg)](https://youtu.be/IumI-uAtkRU) |

*Figure 4. Recordings of the original course prototype.*

## 7. Reproducing the prototype

- **Device** — Open [the Arduino sketch](demo_accomplish.ino) in the Arduino IDE with [Ameba board support](https://www.amebaiot.com/en/ameba-arduino-summary/). Configure your own Wi-Fi connection and upload destination.
- **Storage** — Use the [Apps Script source](Google%20Appscript%20Code) with a private Drive folder and your own web app deployment. Test with a non-sensitive image and verify that the saved file opens.
- **Notifications** — Verify capture and storage separately before adding a replacement messaging service. Keep visitor photos and deployment credentials private.


### Checking each stage

First open the live stream and check the overlay with a consenting participant. Next, confirm that a face triggers a readable file in the private Drive folder. If the file arrives but the phone receives nothing, check the messaging integration separately. A saved photo confirms that the camera and upload path worked even when delivery to the phone fails.

The prototype can save multiple images of one visitor. A future revision could group consecutive detections into one visit and send a single notification per visit.

## 8. Hardware and software references

[Realtek AmebaPro2 platform](https://www.amebaiot.com/en/amebapro2/) · [Ameba Arduino documentation](https://www.amebaiot.com/en/ameba-arduino-summary/) · [Device sketch](demo_accomplish.ino) · [Cloud handler](Google%20Appscript%20Code)
