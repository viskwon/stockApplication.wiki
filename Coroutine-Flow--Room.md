 Room 에서 Flow 로 데이터를 제공할 수 있음 
 해당 table 이 업데이트 될 때마다 Flow stream 으로 데이터가 전달 됨.
 Transaction 단위로 데이터가 오게 되어있음 ( transaction 이 끝나면 sync 가 불리며 데이터가 flow 로 나감 ) 
 Transaction 단위를 잘 설정하여 짧은 시간에 flow 로 여러번 데이터가 emit 되지 않도록 관리가 필요 insert 나 update 시 연관있는 데이터는 @Transaction annotation 으로 묶어서 처리 필요