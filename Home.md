# wrcli

Go의 [cobra](https://github.com/spf13/cobra) + [viper](https://github.com/spf13/viper)에서
영감을 받은 Rust CLI 프레임워크 라이브러리. 트리 구조 서브커맨드, 타입 안전 플래그,
다중 소스 설정을 플루언트 빌더 API로 조합합니다.

## 설치

```toml
[dependencies]
wrcli = "0.2"

# YAML 등 추가 포맷이 필요하면
wrcli = { version = "0.2", features = ["yaml-config"] }
```

## 위키 문서

- [Guide](Guide) — 커맨드, 플래그, 설정, completion, 에러, 테스트
- [Config](Config) — Viper 수준 설정 관리 (5계층, 별칭, unmarshal, watch)
- [Style](Style) — 터미널 스타일링
- [Changelog](Changelog) — 릴리스 변경 이력

## 링크

| | |
| --- | --- |
| crates.io | https://crates.io/crates/wrcli |
| docs.rs | https://docs.rs/wrcli |
| 저장소 | https://github.com/wkqco33/wrcli |
| 라이선스 | MIT |
