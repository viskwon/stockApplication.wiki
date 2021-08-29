 Assert 와 Verify 를 이용하여 line by line 으로 해당 코드가 잘 동작하는 지 검증해야됨

 line coverage 80 이상은 물론이고 요즘은 function 이 return 보다는 observer 를 통해 데이터를 보내거나 값을 update 하는 경우가 많으니 각 case 에 대한 verify 함수를 통해 불린 함수 내의 또 다른 함수 call 이 조건에 맞게 잘 되어있는기 체크 하는 게 중요.

 ex ) Refactoring 과정에서 ! 를 뺴먹은 경우 .. 특정 case precondition 을 true 로 준뒤 true 일 때 불리는 함수가 잘 불렸는지 verify 를 통해 검증하는 test 가 작성되어있었다면 !가 반대여서 해당 함수가 불리지 않았을 것이므로 검출이 가능함

따라서 한 함수에 test case 가 여러개 나올수 있음 .. 함수 디자인을 잘못한 것인지 봐야겠지만 .. 그리고 1 tc 에 1 assert는 현실적으로 비효율적으로 보임