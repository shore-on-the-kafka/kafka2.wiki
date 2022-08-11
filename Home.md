## 클러스터 접속 관련 간단 요약

- 테스트용 컨테이너 진입
  - `playground` 
- 특정 Pod(container) 진입
  - connect-to {pod-name}

---

### playground / kafka 진입 후 커맨드

1. topic 생성 
`kafka-topics.sh --bootstrap-server kafka01:9092 --create --topic {topic-name} --partitions 1 --replication-factor 3`
2. topic 삭제
`kafka-topics.sh --bootstrap-server kafka01:9092 --delete --topic {topic-name}`
3. topic 정보
`kafka-topics.sh --bootstrap-server kafka01:9092 --topic {topic-name} --describe`

- producer 실행
  - `kafka-console-producer.sh --bootstrap-server kafka01:9092 --topic {topic-name}`

- consumer 실행
  - `kafka-console-consumer.sh --bootstrap-server kafka01:9092 --topic {topic-name} -from-beginning`

- Kafka data directory (`kafka01`, `kafka02`, `kafka03`에 진입해서 접근)
  - `/bitnami/kafka/data/<TOPIC-NAME>-<PARTITION-NO>`

- Log file 출력!
  - `kafka-dump-log.sh --print-data-log --files {log-file}`
