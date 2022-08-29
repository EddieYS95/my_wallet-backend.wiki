## Entity

> 빠른 검색을 위해 address를 기준으로 인덱스를 수행합니다.

```java
  private Long idfWallet; // 지갑의 고유 식별자
  private String address; // 지갑의 주소
  private String privateKey; // Aes방식을 통해 암호화된 Private key
  private WalletType type; // 지갑의 속성을 의미 ETHEREUM
  private BigDecimal balance; // 지갑의 잔액

  private LocalDateTime createAt; // 생성일
  private LocalDateTime updateAt; // 최종 수정일

  public void receivedEther(BigDecimal ether) // 입금을 수행하는 함수
  public void transfer(Wallet to, BigDecimal ether, BigDecimal gasPrice) // 출금을 수행하는 함수
```

## Service

> 각 함수는 Wallet Controller와 1대1 대응됩니다.

```java
  public Response<WalletDto> create(CreateDto createDto) // 지갑 생성을 호출하는 함수 (POST wallets)
  public Response<List<WalletDto>> getList() // DB에 저장된 모든 지갑 불러오는 함수 (GET wallets)
  public Response<WalletDto> getDetailByAddress(String address) // 특정 지갑의 상세 내용 표시 (잔액 확인) 함수 (GET wallets/:address)
  public Response<Page<TransactionDto>> getTransactionList(String walletAddress,
      LocalDateTime startingAfter,
      LocalDateTime endingBefore,
      Pageable pageable) // 해당 지갑의 모든 transaction 가져오기 (GET wallets/:address/transactions)
```
