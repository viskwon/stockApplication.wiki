**`Android Developer Site`**

https://developer.android.com/topic/libraries/architecture/workmanager/basics?hl=ko
https://developer.android.com/topic/libraries/architecture/workmanager/advanced
https://developer.android.com/topic/libraries/architecture/workmanager/how-to/debugging  (Debugging)


**`주의점 및 개발팁`**

Periodic Work 의 경우 작업 간격이 최소 15분이다.
간격이 15분보다 적으면 WorkManager 에서 강제로 15분으로 조절
https://github.com/viskwon/stockApplication/commit/3d1345b0ec866d5043e8f9f7fa9091811af924ed


화면에서의 빠른 주기의 refresh 경우는 다른걸 사용하는게 좋음 rx 의 repeat 혹은 coroutine delay

androidx.work 쪽 DB 에 들어온 work 들을 DB 에 저장하여 상태에 따라 Work 를 동작 시킨다
DB 에 저장된 형태이기 떄문에 재부팅등이 되더라도 Work 가 다시 enqueue 된다.

PeriodicWorkManager 가 주기에 맞게 전혀 동작하지 않는 경우가 있어 issue tracker 에 등록함
https://issuetracker.google.com/issues/210507438