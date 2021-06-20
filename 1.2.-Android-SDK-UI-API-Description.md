# SDK UI API Description
### Card binding
<p align="center">
  <img src="https://github.com/Aigul-Irgalina/personal_test/blob/main/guide_png/Android_API_Description_Card_binding.png" alt="Card binding component diagram" width="50%" height="50%">
</p>

### Checkout and payment
<p align="center">
  <img src="https://github.com/Aigul-Irgalina/personal_test/blob/main/guide_png/Android_API_Description_Payment.png" alt="Payment component diagram" width="50%" height="50%">
</p>

### Root detection
<p align="center">
  <img src="https://github.com/Aigul-Irgalina/personal_test/blob/main/guide_png/Android_API_Description_Root_detection.png" alt="Root detection component diagram" width="50%" height="50%">
</p>

**Close SDK**: SDK can be closed via **close()** method (for example, if INSECURE_EVENT is coming with **true**)

Please find methods description in **[Documents] link: android-sdk-demo/Code Documentation/UnlimintSDK-UI/sdk-ui/com.unlimint.sdk.ui.api/-unlimint-sdk/index.md**


```mermaid
sequenceDiagram
Alice ->> Bob: Hello Bob, how are you?
Bob-->>John: How about you John?
Bob--x Alice: I am good thanks!
Bob-x John: I am good thanks!
Note right of John: Bob thinks a long<br/>long time, so long<br/>that the text does<br/>not fit on a row.
Bob-->Alice: Checking with John...
Alice->John: Yes... John, how are you?
```