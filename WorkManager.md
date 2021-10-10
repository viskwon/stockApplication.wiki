**`Android Developer Site`**

https://developer.android.com/topic/libraries/architecture/workmanager/basics?hl=ko
https://developer.android.com/topic/libraries/architecture/workmanager/advanced


**`주의점 및 개발팁`**
Periodic Work 의 경우 작업 간격이 최소 15분이다.
간격이 15분보다 적으면 WorkManager 쪽에서 강제로 15분으로 시킨다.
https://github.com/viskwon/stockApplication/commit/3d1345b0ec866d5043e8f9f7fa9091811af924ed


화면에서의 빠른 주기의 refresh 경우는 다른걸 사용하는게 좋음 rx 의 repeat 혹은 coroutine delay