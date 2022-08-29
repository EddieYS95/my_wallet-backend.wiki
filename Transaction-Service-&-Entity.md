## 1. Entity

```java
  private Long idfTransaction; // 고유식별번호
  private String hash; // transaction의 고유 Hash
  private BigDecimal value; // transaction을 통해 송금신청된 value
  private BigDecimal gasPrice; // transaction을 수행하기 위해 사용된 gas price (transaction fee)
  private TransactionStatus status = TransactionStatus.PENDING; // transaction의 상태 PENDING, MINED, CONFIRMED
  private String fromAddress; // 출금할 지갑의 주소
  private String toAddress; // 입금받을 지갑의 주소
  private BigInteger blockNumber; // 채굴된 block number
  private int blockConfirmation; // 해당 transaction이 채굴된 이후 추가로 채굴된 블록의 숫자

  private LocalDateTime createAt; // 생성일
  private LocalDateTime updateAt; // 최종 수정일
```

 > Transation Entity는 다음과 같이 구성됩니다. 또한 트랜잭션의 생명주기 (Pending -> Mined -> Check BlockConfirmation -> Confirmed)의 로직과 Event를 저장하기 위한 함수를 제공합니다.

```java
  public void pending();
  public void mined(BigInteger minedBlockNumber, BigDecimal usedGasPrice);
  public void addBlockConfirmation();
  public void confirm(Wallet from, Wallet to);
```

## 2. Service

Transaction Service는 Controller에서 API를 처리하기 위한 함수와 Observer에서 실시간 Transaction을 처리하기 위한 함수를 제공합니다.

```java
  // For API
  Response<String> create(CreateDto); // transaction 생성 API 처리
  Response<Page<EventDto>> getEventList(LocalDateTime startingAfter, 
                                        LocalDateTime endingBefore, 
                                        Pageable pageable); // transactions/events api 처리

  // For Observer
  void mined(web3j...Transaction web3Transaction); // 채굴 시 transaction 처리
  void confirmed(BigInteger blockNumber); // confirmation 업데이트 및 confirmed 처리
  void processPendingTransaction(); // 재실행시 미처리된 pending transaction 처리
  void processMinedTransaction(); // 재실행시 미처리된 mined transaction 처리
  BigInteger getLatestTransactionBlockNumber(); // 가장 마지막 처리된 transaction의 block number
  boolean checkRegularTransaction(web3j...Transaction web3Transaction); // 일반적인 송금 transaction인지 확인
```


