Dao - Data Access Object , DB data에 접근하기 위한 interface class 이걸 보고 Room이 DB 에 접근하기 위한 code 를 generate 함

Entity file - DB 의 Table 에 대한 정보를 가지고 있는 파일 , table name , column 정보, 등등 이걸 토대로 Room 이 table 을 구성한다

@Transaction annotation
해당 annotation 이 있으면 그 안의 transaction 을 one transaction 으로 처리 , DB 가 data 변경에 대한 broadcast 를 한번만 날린다.