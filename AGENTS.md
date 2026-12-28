# blood-kit — agent guide

General-purpose standard-library-plus for Blood: math, string, collections, JSON, CSV, time, random, log, crypto, schema validation, testing, eval and tracing — one package, exported by module.

## Rules for AI agents using this package
- Namespace per module: `blood_kit.<module>`. No imports; call qualified names.
- Zero dependencies. Minimum Blood version: 0.0.21 (tested 0.0.21 / 0.0.22, pre-alpha). Deterministic, no hidden state.
- Counter variables need types: `let i: i64 = 0` (else `untyped_literal`).
- String interpolation `"${expr}"`; no `+` concatenation, use `push`.
- Verify with `blood test` — inline tests are the specification.
- Install: `blood pkg add github:monikalnbo/blood-kit@v0.1.0`.
- License APACHENC-1.0 source-available.

## Module index (find functions by module, then by name)
| `blood_kit.math` | `math.blood` | 46 public items |
| `blood_kit.string` | `string.blood` | 15 public items |
| `blood_kit.collections` | `collections.blood` | 43 public items |
| `blood_kit.json` | `json.blood` | 28 public items |
| `blood_kit.csv` | `csv.blood` | 2 public items |
| `blood_kit.time` | `time.blood` | 40 public items |
| `blood_kit.random` | `random.blood` | 15 public items |
| `blood_kit.log` | `log.blood` | 17 public items |
| `blood_kit.crypto` | `crypto.blood` | 11 public items |
| `blood_kit.schema` | `schema.blood` | 36 public items |
| `blood_kit.test` | `test.blood` | 18 public items |
| `blood_kit.eval` | `eval.blood` | 28 public items |
| `blood_kit.trace` | `trace.blood` | 20 public items |

## Public API by module

### `blood_kit.math`

- `pub const PI: f64 = 3.141592653589793`
- `pub const TAU: f64 = 6.283185307179586`
- `pub const E: f64 = 2.718281828459045`
- `pub fn abs_f(x: f64) -> f64 { if x < 0.0 { -x } else { x } }`
- `pub fn min_f(a: f64, b: f64) -> f64 { if a < b { a } else { b } }`
- `pub fn max_f(a: f64, b: f64) -> f64 { if a > b { a } else { b } }`
- `pub fn clamp_f(x: f64, lo: f64, hi: f64) -> f64 { min_f(max_f(x, lo), hi) }`
- `pub fn lerp(a: f64, b: f64, t: f64) -> f64 { a + (b - a) * t }`
- `pub fn sign_f(x: f64) -> f64`
- `pub fn sqrt(x: f64) -> f64`
- `pub fn pow_int(base: f64, exp: i64) -> f64`
- `pub fn exp(x: f64) -> f64`
- `pub fn sin(x: f64) -> f64`
- `pub fn cos(x: f64) -> f64`
- `pub fn deg_to_rad(deg: f64) -> f64 { deg * PI / 180.0 }`
- `pub fn rad_to_deg(rad: f64) -> f64 { rad * 180.0 / PI }`
- `pub struct Vec2`
- `pub struct Vec3`
- `pub fn Vec2.new(x: f64, y: f64) -> Vec2 { Vec2 { x, y } }`
- `pub fn Vec2.add(a: Vec2, b: Vec2) -> Vec2 { Vec2 { x: a.x + b.x, y: a.y + b.y } }`
- `pub fn Vec2.sub(a: Vec2, b: Vec2) -> Vec2 { Vec2 { x: a.x - b.x, y: a.y - b.y } }`
- `pub fn Vec2.scale(a: Vec2, s: f64) -> Vec2 { Vec2 { x: a.x * s, y: a.y * s } }`
- `pub fn Vec2.dot(a: Vec2, b: Vec2) -> f64 { a.x * b.x + a.y * b.y }`
- `pub fn Vec2.length(a: Vec2) -> f64 { sqrt(Vec2.dot(a, a)) }`
- `pub fn Vec2.normalize(a: Vec2) -> Vec2`
- `pub fn Vec2.distance(a: Vec2, b: Vec2) -> f64 { Vec2.length(Vec2.sub(a, b)) }`
- `pub fn Vec2.lerp(a: Vec2, b: Vec2, t: f64) -> Vec2`
- `pub fn Vec3.new(x: f64, y: f64, z: f64) -> Vec3 { Vec3 { x, y, z } }`
- `pub fn Vec3.add(a: Vec3, b: Vec3) -> Vec3 { Vec3 { x: a.x + b.x, y: a.y + b.y, z: a.z + b.z } }`
- `pub fn Vec3.sub(a: Vec3, b: Vec3) -> Vec3 { Vec3 { x: a.x - b.x, y: a.y - b.y, z: a.z - b.z } }`
- `pub fn Vec3.scale(a: Vec3, s: f64) -> Vec3 { Vec3 { x: a.x * s, y: a.y * s, z: a.z * s } }`
- `pub fn Vec3.dot(a: Vec3, b: Vec3) -> f64 { a.x * b.x + a.y * b.y + a.z * b.z }`
- `pub fn Vec3.cross(a: Vec3, b: Vec3) -> Vec3`
- `pub fn Vec3.length(a: Vec3) -> f64 { sqrt(Vec3.dot(a, a)) }`
- `pub fn Vec3.normalize(a: Vec3) -> Vec3`
- `pub fn tan(x: f64) -> f64 { sin(x) / cos(x) }`
- `pub fn floor_f(x: f64) -> f64`
- `pub fn ceil_f(x: f64) -> f64 { -floor_f(-x) }`
- `pub fn round_f(x: f64) -> f64 { floor_f(x + 0.5) }`
- `pub fn fract(x: f64) -> f64 { x - floor_f(x) }`
- `pub fn smoothstep(edge0: f64, edge1: f64, x: f64) -> f64`
- `pub fn inverse_lerp(a: f64, b: f64, v: f64) -> f64 { (v - a) / (b - a) }`
- `pub fn Vec2.perp(a: Vec2) -> Vec2 { Vec2 { x: -a.y, y: a.x } }`
- `pub fn Vec2.rotate(a: Vec2, angle: f64) -> Vec2`
- `pub fn Vec3.distance(a: Vec3, b: Vec3) -> f64 { Vec3.length(Vec3.sub(a, b)) }`
- `pub fn Vec3.lerp(a: Vec3, b: Vec3, t: f64) -> Vec3`

### `blood_kit.string`

- `pub fn char_count(s: str) -> u64`
- `pub fn join(parts: Vec<str>, sep: str) -> str { std.text.join(parts, sep) }`
- `pub fn repeat(s: str, n: u64) -> str { std.text.repeat(s, n) }`
- `pub fn count_occurrences(s: str, needle: str) -> u64`
- `pub fn pad_left(s: str, width: u64, pad: str) -> str`
- `pub fn pad_right(s: str, width: u64, pad: str) -> str`
- `pub fn truncate(s: str, max_chars: u64) -> str`
- `pub fn snake_case(s: str) -> str { join(split_words(s), "_") }`
- `pub fn kebab_case(s: str) -> str { join(split_words(s), "-") }`
- `pub fn camel_case(s: str) -> str`
- `pub fn pascal_case(s: str) -> str`
- `pub fn is_blank(s: str) -> bool { s.trim().is_empty() }`
- `pub fn split_lines(s: str) -> Vec<str>`
- `pub fn slugify(s: str) -> str`
- `pub fn levenshtein(a: str, b: str) -> u64`

### `blood_kit.collections`

- `pub struct Stack<T>`
- `pub fn Stack.new<T>() -> Stack<T>`
- `pub fn Stack.push<T>(mut s: Stack<T>, move x: T)`
- `pub fn Stack.pop<T>(mut s: Stack<T>) -> Option<T>`
- `pub fn Stack.peek<T: std.Clone>(s: Stack<T>) -> Option<T>`
- `pub fn Stack.len<T>(s: Stack<T>) -> u64 { s.items.len() }`
- `pub fn Stack.is_empty<T>(s: Stack<T>) -> bool { s.items.is_empty() }`
- `pub fn Stack.clear<T>(mut s: Stack<T>) { s.items.clear() }`
- `pub struct Queue<T>`
- `pub fn Queue.new<T>() -> Queue<T>`
- `pub fn Queue.enqueue<T>(mut q: Queue<T>, move x: T)`
- `pub fn Queue.dequeue<T: std.Clone>(mut q: Queue<T>) -> Option<T>`
- `pub fn Queue.peek<T: std.Clone>(q: Queue<T>) -> Option<T>`
- `pub fn Queue.len<T>(q: Queue<T>) -> u64 { q.items.len() - q.head }`
- `pub fn Queue.is_empty<T>(q: Queue<T>) -> bool { q.head >= q.items.len() }`
- `pub fn Queue.clear<T>(mut q: Queue<T>)`
- `pub struct PriorityQueue<T>`
- `pub fn PriorityQueue.new<T>() -> PriorityQueue<T>`
- `pub fn PriorityQueue.push<T: std.Ord + std.Clone>(mut pq: PriorityQueue<T>, move x: T)`
- `pub fn PriorityQueue.pop<T: std.Ord + std.Clone>(mut pq: PriorityQueue<T>) -> Option<T>`
- `pub fn PriorityQueue.peek<T: std.Clone>(pq: PriorityQueue<T>) -> Option<T>`
- `pub fn PriorityQueue.len<T>(pq: PriorityQueue<T>) -> u64 { pq.items.len() }`
- `pub fn PriorityQueue.is_empty<T>(pq: PriorityQueue<T>) -> bool { pq.items.is_empty() }`
- `pub fn PriorityQueue.clear<T>(mut pq: PriorityQueue<T>) { pq.items.clear() }`
- `pub struct RingBuffer<T>`
- `pub fn RingBuffer.new<T>(capacity: u64) -> RingBuffer<T>`
- `pub fn RingBuffer.push<T>(mut rb: RingBuffer<T>, move x: T)`
- `pub fn RingBuffer.pop_front<T: std.Clone>(mut rb: RingBuffer<T>) -> Option<T>`
- `pub fn RingBuffer.get<T: std.Clone>(rb: RingBuffer<T>, i: u64) -> Option<T>`
- `pub fn RingBuffer.front<T: std.Clone>(rb: RingBuffer<T>) -> Option<T>`
- `pub fn RingBuffer.back<T: std.Clone>(rb: RingBuffer<T>) -> Option<T>`
- `pub fn RingBuffer.len<T>(rb: RingBuffer<T>) -> u64 { rb.count }`
- `pub fn RingBuffer.capacity<T>(rb: RingBuffer<T>) -> u64 { rb.cap }`
- `pub fn RingBuffer.is_empty<T>(rb: RingBuffer<T>) -> bool { rb.count == 0 }`
- `pub fn RingBuffer.is_full<T>(rb: RingBuffer<T>) -> bool { rb.cap > 0 && rb.count == rb.cap }`
- `pub fn RingBuffer.clear<T>(mut rb: RingBuffer<T>)`
- `pub struct UnionFind`
- `pub fn UnionFind.new(n: u64) -> UnionFind`
- `pub fn UnionFind.find(mut uf: UnionFind, x: i64) -> i64`
- `pub fn UnionFind.union(mut uf: UnionFind, a: i64, b: i64) -> bool`
- `pub fn UnionFind.connected(mut uf: UnionFind, a: i64, b: i64) -> bool`
- `pub fn UnionFind.len(uf: UnionFind) -> u64 { uf.parent.len() }`
- `pub fn UnionFind.component_count(uf: UnionFind) -> u64 { uf.components }`

### `blood_kit.json`

- `pub const MAX_DEPTH: u64 = 256`
- `pub enum Value`
- `pub struct ParseError`
- `pub fn Value.null() -> Value { Value.Null }`
- `pub fn Value.from_bool(b: bool) -> Value { Value.Bool(b) }`
- `pub fn Value.from_f64(n: f64) -> Value { Value.Number(n) }`
- `pub fn Value.from_i64(n: i64) -> Value { Value.Number(n.to_f64()) }`
- `pub fn Value.from_str(s: str) -> Value { Value.String(s.clone()) }`
- `pub fn Value.array() -> Value { Value.Array([]) }`
- `pub fn Value.object() -> Value { Value.Object([]) }`
- `pub fn Value.array_of(items: Vec<Value>) -> Value { Value.Array(items.clone()) }`
- `pub fn Value.object_of(pairs: Vec<(str, Value)>) -> Value { Value.Object(pairs.clone()) }`
- `pub fn Value.push(mut v: Value, move item: Value) -> bool`
- `pub fn Value.set(mut v: Value, key: str, move item: Value) -> bool`
- `pub fn Value.get(v: Value, key: str) -> Option<Value>`
- `pub fn Value.at(v: Value, index: u64) -> Option<Value>`
- `pub fn Value.as_str(v: Value) -> Option<str>`
- `pub fn Value.as_f64(v: Value) -> Option<f64>`
- `pub fn Value.as_i64(v: Value) -> Option<i64>`
- `pub fn Value.as_bool(v: Value) -> Option<bool>`
- `pub fn Value.is_null(v: Value) -> bool`
- `pub fn Value.kind_name(v: Value) -> str`
- `pub fn Value.len(v: Value) -> Option<u64>`
- `pub fn Value.keys(v: Value) -> Vec<str>`
- `pub fn parse(text: str) -> Value fails { ParseError }`
- `pub fn try_parse(text: str) -> Option<Value>`
- `pub fn stringify(v: Value) -> str`
- `pub fn stringify_pretty(v: Value) -> str`

### `blood_kit.csv`

- `pub fn parse(text: str) -> Vec<Vec<str>>`
- `pub fn stringify(rows: Vec<Vec<str>>) -> str`

### `blood_kit.time`

- `pub const SECONDS_PER_MINUTE: i64 = 60`
- `pub const SECONDS_PER_HOUR: i64 = 3600`
- `pub const SECONDS_PER_DAY: i64 = 86400`
- `pub struct Date`
- `pub struct DateTime`
- `pub enum Weekday`
- `pub struct Duration`
- `pub fn is_leap_year(year: i64) -> bool`
- `pub fn days_in_month(year: i64, month: i64) -> i64`
- `pub fn days_in_year(year: i64) -> i64`
- `pub fn is_valid_date(year: i64, month: i64, day: i64) -> bool`
- `pub fn is_valid_datetime(dt: DateTime) -> bool`
- `pub fn days_from_civil(year: i64, month: i64, day: i64) -> i64`
- `pub fn civil_from_days(days: i64) -> Date`
- `pub fn unix_from_civil(`
- `pub fn DateTime.to_unix(dt: DateTime) -> i64`
- `pub fn from_unix(ts: i64) -> DateTime`
- `pub fn weekday_from_days(days: i64) -> Weekday`
- `pub fn DateTime.weekday(dt: DateTime) -> Weekday`
- `pub fn Weekday.short(w: Weekday) -> str`
- `pub fn Weekday.long(w: Weekday) -> str`
- `pub fn DateTime.add_days(dt: DateTime, n: i64) -> DateTime`
- `pub fn DateTime.add_seconds(dt: DateTime, n: i64) -> DateTime`
- `pub fn diff_seconds(a: DateTime, b: DateTime) -> i64`
- `pub fn DateTime.format(dt: DateTime) -> str`
- `pub fn format_unix(ts: i64) -> str`
- `pub fn parse(s: str) -> Option<DateTime>`
- `pub fn parse_unix(s: str) -> Option<i64>`
- `pub fn Duration.from_seconds(n: i64) -> Duration { Duration { seconds: n } }`
- `pub fn Duration.from_minutes(n: i64) -> Duration`
- `pub fn Duration.from_hours(n: i64) -> Duration`
- `pub fn Duration.from_days(n: i64) -> Duration`
- `pub fn Duration.total_minutes(d: Duration) -> i64 { d.seconds / SECONDS_PER_MINUTE }`
- `pub fn Duration.total_hours(d: Duration) -> i64 { d.seconds / SECONDS_PER_HOUR }`
- `pub fn Duration.total_days(d: Duration) -> i64 { d.seconds / SECONDS_PER_DAY }`
- `pub fn Duration.add(a: Duration, b: Duration) -> Duration`
- `pub fn DateTime.add_duration(dt: DateTime, d: Duration) -> DateTime`
- `pub fn Duration.format(d: Duration) -> str`
- `pub fn now_unix() -> i64 needs { std.sys.Clock }`
- `pub fn now_utc() -> DateTime needs { std.sys.Clock }`

### `blood_kit.random`

- `pub struct Rng`
- `pub fn Rng.new(seed: u64) -> Rng`
- `pub fn Rng.reseed(mut r: Rng, seed: u64)`
- `pub fn Rng.from_system() -> Rng needs { std.sys.Random } fails { std.os.Errno }`
- `pub fn Rng.next_u64(mut r: Rng) -> u64`
- `pub fn Rng.next_u32(mut r: Rng) -> u32`
- `pub fn Rng.next_f64(mut r: Rng) -> f64`
- `pub fn Rng.range_f64(mut r: Rng, lo: f64, hi: f64) -> f64`
- `pub fn Rng.below(mut r: Rng, n: u64) -> u64`
- `pub fn Rng.range_u64(mut r: Rng, lo: u64, hi: u64) -> u64`
- `pub fn Rng.range_i64(mut r: Rng, lo: i64, hi: i64) -> i64`
- `pub fn Rng.next_bool(mut r: Rng) -> bool`
- `pub fn Rng.fill_bytes(mut r: Rng, mut buf: Vec<u8>)`
- `pub fn Rng.shuffle<T: std.Clone>(mut r: Rng, mut xs: Vec<T>)`
- `pub fn Rng.choice<T: std.Clone>(mut r: Rng, xs: Vec<T>) -> Option<T>`

### `blood_kit.log`

- `pub enum Level`
- `pub fn Level.rank(level: Level) -> u64`
- `pub fn Level.name(level: Level) -> str`
- `pub fn Level.enabled(level: Level, min_level: Level) -> bool`
- `pub fn format(level: Level, msg: str) -> str`
- `pub fn format_seq(seq: u64, level: Level, msg: str) -> str`
- `pub struct Logger`
- `pub fn Logger.new(min_level: Level) -> Logger`
- `pub fn Logger.default() -> Logger { Logger.new(Level.Info) }`
- `pub fn Logger.set_min_level(mut logger: Logger, min_level: Level)`
- `pub fn Logger.enabled(logger: Logger, level: Level) -> bool`
- `pub fn Logger.render(mut logger: Logger, level: Level, msg: str) -> Option<str>`
- `pub fn Logger.log(mut logger: Logger, level: Level, msg: str)`
- `pub fn Logger.debug(mut logger: Logger, msg: str)`
- `pub fn Logger.info(mut logger: Logger, msg: str)`
- `pub fn Logger.warn(mut logger: Logger, msg: str)`
- `pub fn Logger.error(mut logger: Logger, msg: str)`

### `blood_kit.crypto`

- `pub fn bytes_of(text: str) -> Vec<u8>`
- `pub fn to_hex(bytes: Vec<u8>) -> str`
- `pub fn sha256(input: Vec<u8>) -> Vec<u8>`
- `pub fn sha256_str(text: str) -> Vec<u8> { sha256(bytes_of(text)) }`
- `pub fn sha256_hex(text: str) -> str { to_hex(sha256_str(text)) }`
- `pub fn fnv1a_64(input: Vec<u8>) -> u64`
- `pub fn fnv1a_64_str(text: str) -> u64 { fnv1a_64(bytes_of(text)) }`
- `pub fn fnv1a_32(input: Vec<u8>) -> u32`
- `pub fn fnv1a_32_str(text: str) -> u32 { fnv1a_32(bytes_of(text)) }`
- `pub fn crc32(input: Vec<u8>) -> u32`
- `pub fn crc32_str(text: str) -> u32 { crc32(bytes_of(text)) }`

### `blood_kit.schema`

- `pub enum Value`
- `pub fn Value.from_bool(b: bool) -> Value { Value.Bool(b) }`
- `pub fn Value.from_f64(n: f64) -> Value { Value.Number(n) }`
- `pub fn Value.from_i64(n: i64) -> Value { Value.Number(n.to_f64()) }`
- `pub fn Value.from_str(s: str) -> Value { Value.String(s.clone()) }`
- `pub fn Value.array_of(items: Vec<Value>) -> Value { Value.Array(items.clone()) }`
- `pub fn Value.object_of(pairs: Vec<(str, Value)>) -> Value { Value.Object(pairs.clone()) }`
- `pub fn Value.kind_name(v: Value) -> str`
- `pub fn Value.get(v: Value, key: str) -> Option<Value>`
- `pub enum SchemaType`
- `pub fn SchemaType.name(t: SchemaType) -> str`
- `pub struct Schema`
- `pub enum_values: Vec<Value>`
- `pub fn Schema.any() -> Schema { blank(.Any) }`
- `pub fn Schema.object() -> Schema { blank(.Object) }`
- `pub fn Schema.array() -> Schema { blank(.Array) }`
- `pub fn Schema.string() -> Schema { blank(.String) }`
- `pub fn Schema.number() -> Schema { blank(.Number) }`
- `pub fn Schema.integer() -> Schema { blank(.Integer) }`
- `pub fn Schema.boolean() -> Schema { blank(.Boolean) }`
- `pub fn Schema.with_property(move s: Schema, name: str, move prop: Schema) -> Schema`
- `pub fn Schema.with_required(move s: Schema, names: Vec<str>) -> Schema`
- `pub fn Schema.with_enum(move s: Schema, values: Vec<Value>) -> Schema`
- `pub fn Schema.with_minimum(move s: Schema, n: f64) -> Schema`
- `pub fn Schema.with_maximum(move s: Schema, n: f64) -> Schema`
- `pub fn Schema.with_min_length(move s: Schema, n: u64) -> Schema`
- `pub fn Schema.with_max_length(move s: Schema, n: u64) -> Schema`
- `pub fn Schema.with_items(move s: Schema, move item_schema: Schema) -> Schema`
- `pub fn Schema.no_additional_properties(move s: Schema) -> Schema`
- `pub struct ValidationError`
- `pub struct ValidationResult`
- `pub fn ValidationResult.ok(r: ValidationResult) -> bool`
- `pub fn ValidationResult.error_count(r: ValidationResult) -> u64`
- `pub fn ValidationResult.summary(r: ValidationResult) -> str`
- `pub fn validate(value: Value, schema: Schema) -> ValidationResult`
- `pub fn is_valid(value: Value, schema: Schema) -> bool`

### `blood_kit.test`

- `pub struct CaseResult`
- `pub fn CaseResult.new(name: str, passed: bool, message: str) -> CaseResult`
- `pub fn passed_case(name: str, message: str) -> CaseResult`
- `pub fn failed_case(name: str, message: str) -> CaseResult`
- `pub fn expect_eq_i64(name: str, actual: i64, expected: i64) -> CaseResult`
- `pub fn expect_eq_str(name: str, actual: str, expected: str) -> CaseResult`
- `pub fn expect_true(name: str, cond: bool, message: str) -> CaseResult`
- `pub fn expect_false(name: str, cond: bool, message: str) -> CaseResult`
- `pub fn expect_approx(name: str, actual: f64, expected: f64, epsilon: f64)`
- `pub struct Summary`
- `pub fn Summary.all_passed(summary: Summary) -> bool { summary.failed == 0 }`
- `pub struct Suite`
- `pub fn Suite.new(name: str) -> Suite`
- `pub fn Suite.add_case(mut suite: Suite, move result: CaseResult)`
- `pub fn Suite.add(mut suite: Suite, name: str, passed: bool, message: str)`
- `pub fn Suite.len(suite: Suite) -> u64 { suite.cases.len() }`
- `pub fn Suite.run(suite: Suite) -> Summary`
- `pub fn Suite.report(suite: Suite) -> str`

### `blood_kit.eval`

- `pub struct Assertion`
- `pub fn Assertion.pass(message: str) -> Assertion`
- `pub fn Assertion.fail(message: str) -> Assertion`
- `pub fn assert_true(condition: bool, label: str) -> Assertion`
- `pub fn assert_equals(actual: str, expected: str) -> Assertion`
- `pub fn assert_contains(haystack: str, needle: str) -> Assertion`
- `pub fn assert_not_contains(haystack: str, needle: str) -> Assertion`
- `pub enum CheckMode`
- `pub struct EvalCase`
- `pub fn EvalCase.equals(name: str, input: str, expected: str) -> EvalCase`
- `pub fn EvalCase.contains(name: str, input: str, expected: str) -> EvalCase`
- `pub fn EvalCase.not_contains(name: str, input: str, forbidden: str) -> EvalCase`
- `pub fn EvalCase.is_true(name: str, input: str) -> EvalCase`
- `pub fn evaluate(case: EvalCase, output: str) -> Assertion`
- `pub struct CaseResult`
- `pub struct Report`
- `pub fn Report.pass_rate(r: Report) -> f64`
- `pub fn Report.all_passed(r: Report) -> bool`
- `pub fn Report.failures(r: Report) -> Vec<CaseResult>`
- `pub fn Report.to_text(r: Report) -> str`
- `pub struct Runner`
- `pub fn Runner.new() -> Runner`
- `pub fn Runner.add(mut r: Runner, move case: EvalCase)`
- `pub fn Runner.case_count(r: Runner) -> u64`
- `pub fn Runner.run_one(mut r: Runner, name: str, output: str) -> bool`
- `pub fn Runner.run_all(mut r: Runner, outputs: Vec<(str, str)>)`
- `pub fn Runner.record_assertion(mut r: Runner, name: str, verdict: Assertion)`
- `pub fn Runner.report(r: Runner) -> Report`

### `blood_kit.trace`

- `pub enum Status`
- `pub fn Status.name(status: Status) -> str`
- `pub struct Span`
- `pub fn Span.is_finished(span: Span) -> bool { span.end_ms >= 0 }`
- `pub fn Span.duration_ms(span: Span) -> i64`
- `pub fn now_ms() -> i64 needs { std.sys.Clock }`
- `pub struct Tracer`
- `pub fn Tracer.new(trace_id: str) -> Tracer`
- `pub fn Tracer.trace_id(tracer: Tracer) -> str { tracer.trace_id.clone() }`
- `pub fn Tracer.span_count(tracer: Tracer) -> u64 { tracer.spans.len() }`
- `pub fn Tracer.open_count(tracer: Tracer) -> u64 { tracer.open.len() }`
- `pub fn Tracer.span_at(tracer: Tracer, index: u64) -> Option<Span>`
- `pub fn Tracer.span(tracer: Tracer, id: u64) -> Option<Span>`
- `pub fn Tracer.start_span_at(mut tracer: Tracer, name: str, at_ms: i64) -> u64`
- `pub fn Tracer.start_span(mut tracer: Tracer, name: str) -> u64`
- `pub fn Tracer.end_span_at(`
- `pub fn Tracer.end_span(mut tracer: Tracer, id: u64, status: Status) -> bool`
- `pub fn Tracer.set_attribute(`
- `pub fn Tracer.to_json(tracer: Tracer) -> str`
- `pub fn Tracer.tree(tracer: Tracer) -> str`

