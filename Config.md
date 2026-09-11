## 설정(Config)

Go의 Viper에 해당하는 설정 스토어입니다. `.with_config(config)`로 루트 커맨드에 연결하면 모든 서브커맨드의 `ctx.config`로 접근할 수 있습니다.

### 기본값

```rust
let config = Config::new()
    .set_default("server.host", "127.0.0.1")
    .set_default("server.port", 8080i64)
    .set_default("debug",       false);
```

### 설정 파일

```rust
let mut config = Config::new()
    .set_config_name("myapp")          // 파일명 (확장자 제외)
    .set_config_type("toml")           // toml | json | yaml | ini | env(dotenv) | properties
    .add_config_path(".")              // 검색 디렉토리 (여러 개 가능)
    .add_config_path("~/.config/myapp");

config.read_in_config().ok();          // 파일 없어도 무시
```

TOML 예시:

```toml
[server]
host = "0.0.0.0"
port = 9000

[database]
url = "postgres://localhost/mydb"
```

중첩 키에는 점 표기법으로 접근합니다: `config.get_string("server.host")`.

### 설정 파일 자동 탐지

`config_type`을 지정하지 않으면 **활성화된 모든 지원 형식**(TOML, JSON, YAML, INI,
dotenv, properties)을 순서대로 시도합니다. 또 검색 경로를 직접 지정하지 않아도
표준 위치를 자동으로 탐지합니다.

**검색 순서** (Viper 스타일):

```text
1. add_config_path로 추가한 경로 (지정한 경우)
2. $XDG_CONFIG_HOME/<name>  또는  ~/.config/<name>
3. ~/.<name>
4. 현재 디렉토리 (.)
```

```rust
let mut config = Config::new()
    .set_config_name("myapp");   // 타입 미지정 → 자동 판별, 경로 미지정 → 자동 탐지

config.read_in_config().ok();    // ~/.config/myapp/{toml,json,yaml,ini,...} 등에서 검색
```

**단일 파일 직접 지정** — `set_config_file`:

```rust
let mut config = Config::new()
    .set_config_file("~/.config/myapp/custom.toml");   // 확장자에서 포맷 자동 판별

config.read_in_config()?;
```

`set_config_file`은 설정 이름/타입/검색 경로와 무관하게 그 경로에서 바로 로드합니다.

### Config ↔ Flag 자동 바인딩

명시적으로 설정되지 않은 플래그는 **설정 저장소의 값으로 자동 시드**됩니다.
즉, 설정 파일/환경변수/기본값에서 값을 찾아 플래그에 주입하므로
`ctx.flags.get_*()`와 `ctx.get_*()`가 일관된 값을 반환합니다.

```rust
// 설정에 server.port = 9000 이 있는 경우
Command::new("app")
    .flag(Flag::new("port", FlagValue::Int(0), "port"))
    .with_config(config)              // 설정 로드 완료 상태
    .on_run(|ctx| {
        // 플래그를 명시적으로 안 줬다면 9000이 들어옴
        let port = ctx.flags.get_int("port").unwrap();
    })
    .execute_with(vec![])             // "--port 5000" 같은 명시적 입력은 우선
    .unwrap();
```

**우선순위**: 명시적 CLI 플래그 > 설정(파일/환경변수/기본값). 플래그가 타입이
맞지 않는 설정값과 충돌하면 설정값은 무시됩니다.

### 환경 변수

```rust
let config = Config::new()
    .automatic_env()
    .set_env_prefix("MYAPP");
```

`automatic_env()` + `set_env_prefix("MYAPP")` 적용 시:

| 설정 키 | 환경 변수 |
| ------- | --------- |
| `server.port` | `MYAPP_SERVER_PORT` |
| `database.url` | `MYAPP_DATABASE_URL` |
| `debug` | `MYAPP_DEBUG` |

특정 키를 환경 변수에 명시적으로 연결:

```rust
config.bind_env("token", "API_TOKEN");
```

### 우선순위 규칙

```text
1. 기본값        (set_default)               ← 가장 낮음
2. 설정 파일     (read_in_config)
3. 환경 변수     (automatic_env / bind_env)
4. CLI 플래그    (사용자가 실제로 입력한 경우)
5. 명시 값       (set)                       ← 가장 높음
```

CLI 플래그 기본값은 주입되지 않습니다. 사용자가 실제로 지정한 값만 설정을 덮어씁니다.
`set`은 플래그보다 우선하며, `is_set(key)`로 어느 레이어든 값이 있는지 확인할 수 있습니다.

### 명시 값과 별칭

```rust
let config = Config::new()
    .set_default("server.port", 8080i64)
    .set("server.port", 9000i64)          // 최우선 레이어
    .register_alias("port", "server.port"); // "port"로도 조회

assert!(config.is_set("port"));
assert_eq!(config.get_int("port"), Some(9000));
```

별칭은 체인으로 연결할 수 있습니다(`a` → `b` → 정규 키).

### 키 구분자와 env 설정

```rust
let config = Config::new()
    .set_key_delimiter('/')                  // "server/port"로 중첩 접근
    .set_env_key_replacer(&[(".", "__")])   // 대문자 키에 순서대로 적용
    .allow_empty_env(false);                 // 빈 환경변수를 미설정으로 취급 (Viper 기본)
```

기본값: 구분자 `'.'`, replacer `.`/`-` → `_`, `allow_empty_env = true`(빈 값도 사용).

### 설정 조회

```rust
ctx.config.get_string("server.host")      // Option<String>
ctx.config.get_int("server.port")         // Option<i64> (get_int64 동일)
ctx.config.get_uint("workers")            // Option<u64>
ctx.config.get_bool("debug")              // Option<bool>
ctx.config.get_float("ratio")             // Option<f64>
ctx.config.get_string_vec("allowed.ips")  // Option<Vec<String>> (get_string_slice 동일)
ctx.config.get_duration("timeout")        // Option<Duration> — "1h30m", "250ms", 숫자=초
ctx.config.get_time("started_at")         // Option<SystemTime> — RFC3339 또는 Unix 초
ctx.config.get_size_in_bytes("max_body")  // Option<u64> — "1.5MB", "2GiB" (1024 기반)
```

### 열거와 맵 조회

```rust
let keys = ctx.config.all_keys();          // Vec<String>, 정렬됨 (Viper AllKeys)
let tree = ctx.config.all_settings();      // SettingsMap — 점 키를 중첩으로 재구성

// 키 하위 값을 맵으로
let server = ctx.config.get_string_map_string("server");      // BTreeMap<String, String>
let ips = ctx.config.get_string_map_string_slice("allowed");  // BTreeMap<String, Vec<String>>

// 하위 트리만 담은 Config
let sub = ctx.config.sub("server");
let host = sub.get_string("host");
```

### 런타임 읽기와 병합

```rust
let mut cfg = Config::new().set_config_type("toml");
cfg.read_config("[a]\nb = 1\n".as_bytes())?;   // 파일 레이어 교체
cfg.merge_in_config("extra.toml")?;            // 기존 키를 유지하며 병합
cfg.merge_config_map([("c".to_owned(), ConfigValue::Int(3))]);
```

`read_config`는 [`set_config_type`](Config::set_config_type)으로 포맷을 먼저 지정해야 하며,
미지정 시 `WrCliError::ConfigTypeNotSet`을 반환합니다.

### 설정 저장

```rust
// 모든 레이어를 병합한 현재 설정을 파일로 저장 (확장자로 포맷 판별)
ctx.config.write_config_as("out.toml")?;

// 대상 파일이 이미 있으면 실패
ctx.config.safe_write_config_as("out.json")?; // Err(ConfigFileExists)
```

쓰기 지원 포맷: TOML, JSON, INI, dotenv, properties (해당 피처 활성화 시).

### 구조체 역직렬화

`serde` 피처를 켜면 설정을 구조체로 바로 매핑할 수 있습니다.

```rust
#[derive(serde::Deserialize)]
struct Server {
    host: String,
    port: i64,
}

let server: Server = ctx.config.unmarshal_key("server")?; // 하위 트리
let app: App = ctx.config.unmarshal()?;                    // 전체 트리
```

지원: struct/map, `Vec`, `Option`, 원시 타입, unit enum variant.

### 설정 파일 감시

```rust
let mut cfg = Config::new()
    .set_config_file("app.toml")
    .set_watch_interval(Duration::from_millis(500))
    .on_config_change(|reloaded| {
        println!("port = {:?}", reloaded.get_int("port"));
    });
cfg.read_in_config()?;

let _watcher = cfg.watch_config()?; // drop하면 감시 중단
```

폴링 기반(기본 1초)이며 `on_config_change`와 `read_in_config`가 선행되어야 합니다.
미충족 시 `WrCliError::ConfigWatchNotReady`를 반환합니다.

---

