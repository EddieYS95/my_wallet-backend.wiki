> Ether Observer는 Transaction의 처리를 위해 Block의 구독을 관리하며 Transaction Service를 이용해 데이터를 처리합니다.

```java
  public void postConstruct() // 해당 객체의 Bean이 생성 된 직후 실행됩니다. startObserver를 호출합니다.
  private void startObserver() // DB의 정보를 바탕으로 Block 처리시점을 결정합니다. 또한 DB에 기록된 미처리 Transaction을 처리합니다.
  private void subscribeFutureBlock() // startObserver를 통해 호출되며 현재의 Block부터 구독합니다.

  private void processBlock(EthBlock block) // Block을 처리하는 실행 순서를 담고 있습니다.
```