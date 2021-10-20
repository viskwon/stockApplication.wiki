Dao - Data Access Object , DB data에 접근하기 위한 interface class 이걸 보고 Room이 DB 에 접근하기 위한 code 를 generate 함

Entity file - DB 의 Table 에 대한 정보를 가지고 있는 파일 , table name , column 정보, 등등 이걸 토대로 Room 이 table 을 구성한다

@Transaction annotation
해당 annotation 이 있으면 그 안의 transaction 을 one transaction 으로 처리 , DB 가 data 변경에 대한 broadcast 를 한번만 날린다.

DB에서 쓰는 Entity class 를 viewmodel 이나 view 단에서 data class 로 그대로 써도 될까 아니면 view 단위에 필요한 데이터를 따로 구성해야될까?
entity 와 view 에서 쓰는 데이터가 차이가 없거나 1개정도 차이가 나도 따로 view 용 data class 를 구성해서 사용하는 게 좋을까? 추가 가공할것이 없으면 불필요하지 않을까??

Room DB Version UP
https://github.com/viskwon/stockApplication/commit/e1ab872b7e02afe0124ea536c83e8e2dff943470

https://developer.android.com/training/data-storage/room/migrating-db-versions?hl=ko

Drop and re-create 전략
1.Create new table
2.Copy data
3.Drop old table
4.Rename new into old



https://developer.android.com/training/data-storage/room/migrating-db-versions#groovy
마이그레이션과 마이그레이션 테스트 방법
https://github.com/viskwon/stockApplication/commit/ca18a98d6a7c6c428b2a42acf7df0c6021350f32

해당 commit 이 scheme 자동 export 한 코드로 최신의 db scheme 를 만들어준다.

migration 은 당연히 room에 정의된 migration 을 모두 탄다
version 2>5 로 갈때 
Migration 2>3 Migration 3>4 Migration 4>5 가 순서로 불리며 최신버젼으로 migration 된다
