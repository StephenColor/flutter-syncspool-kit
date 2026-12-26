# SyncSpool Kit for Flutter

> ### 🎮 [在线交互试玩 →](https://stephencolor.github.io/flutter-ai-starter-kit/)
>
> 这一系列套件的可点击 HTML 演示：流式 Markdown 对话、一次完整语音回合、一块看板，十款套件一页看完。不用安装、不用注册。

[English](README.md) | **简体中文**

**一套读得懂、测得过、能直接上线的离线优先同步队列。** 乐观写入、可持久化的操作队列、幂等重试、临时 ID 回填、用户能真正拍板的冲突策略、逐行同步徽标、待同步面板与内置检查器——**零第三方依赖**。

<p align="center">
  <img src="showcase/screens-overview.png" alt="八屏总览：笔记列表、离线队列、待同步、冲突面板、检查器、日志、浅色主题与 320dp 窄屏" width="900">
</p>

> **本仓库是展示页，完整源码是商业套件：**
> **[Gumroad — $1.90](https://stephencolor.gumroad.com/l/flutter-syncspool-kit)** ·
> [Codester — $15](https://www.codester.com/items/77820/syncspool-flutter-offline-first-sync-ui-kit)

---

## 它解决什么问题

任何会向服务器写数据的 App，最后都会遇到同样四个 bug：

1. 服务器已经写入成功，但响应超时；客户端重试，记录被写了两次。
2. 两次离线编辑在**第一次请求已经发出之后**被合并成同一个操作，服务器看到同一个幂等键配两份不同的数据。
3. 离线创建的记录拿到了真实 ID，但队列里其他操作还引用着临时 ID。
4. 一个失败的写入被跳过，同一记录的后续写入却成功了，服务器的状态用户从未见过。

SyncSpool Kit 认真处理这四件事，并把这些状态做成看得懂的界面，而不是一个转圈。

## 包含什么

| 部分 | 内容 |
| --- | --- |
| **引擎** | `SyncOperation` 模型、持久化 `SyncQueue`、按实体 FIFO、安全合并、带抖动的指数退避、死信失败、手动重试与丢弃、幂等键、临时 ID 回填、服务端版本透传、账号隔离、时钟漂移保护 |
| **冲突** | `serverWins`、`clientWins`、`fieldMerge`、`askUser`，合并循环上限，以及逐字段冲突面板 |
| **状态界面** | `SyncStatusChip`、`SyncBanner`、`SyncBadge`、`PendingChangesSheet`、`SyncInspectorScreen`（筛选、复制 JSON、时间线日志） |
| **演示 App** | *Field Notes*：带假版本服务器的笔记应用，可切离线、慢网、注入失败，还能在“另一台设备”修改记录制造真实冲突 |
| **文档** | 本文件、[`README.md`](README.md)、`CHANGELOG.md`、服务端契约 |
| **质量** | `flutter analyze` 无问题、**110 项测试**、深浅主题、320dp 与 3.0 倍字号实测、ZIP 解压复测 |

## 快速开始

### 1. 描述你的后端

只有一个方法。把 HTTP 状态码映射成队列认识的结果，并把操作 ID 当作幂等键发出去。

```dart
import 'package:flutter_syncspool_kit/syncspool_kit.dart';

class ApiTransport implements SyncTransport {
  ApiTransport(this.baseUrl, this.client);

  final String baseUrl;
  final dynamic client; // http、Dio、GraphQL 都行，套件不关心

  @override
  Future<SyncResponse> send(SyncOperation op) async {
    final response = await client.post(
      Uri.parse('$baseUrl/${op.entity}/${op.entityId}'),
      headers: {'Idempotency-Key': op.id},
      body: {
        'kind': op.kind.name,
        'payload': op.payload,
        'baseVersion': op.baseVersion,
      },
    );

    switch (response.statusCode) {
      case 200:
      case 201:
        return SyncResponse.success(
          serverId: response.body['id'],
          serverRecord: response.body,
          serverVersion: response.body['version'],
        );
      case 409:
        return SyncResponse.conflict(
          serverRecord: response.body,
          serverVersion: response.body['version'],
          message: '另一端先保存了',
        );
      case 401:
      case 403:
        return const SyncResponse.authRequired(message: '登录已过期');
      case 429:
        return const SyncResponse.retryable(
          message: '被限流',
          retryAfter: Duration(seconds: 30),
        );
      case 400:
      case 422:
        return SyncResponse.rejected(message: response.body['error']);
      default:
        return SyncResponse.retryable(message: 'HTTP ${response.statusCode}');
    }
  }
}
```

服务端契约：

| 服务端返回 | 客户端返回 | 队列行为 |
| --- | --- | --- |
| 写入成功 | `SyncResponse.success(serverId:, serverRecord:, serverVersion:)` | 移除操作；创建成功后回填临时 ID |
| 版本冲突 | `SyncResponse.conflict(serverRecord:, serverVersion:)` | 按策略处理，或挂起等用户决定 |
| 超时 / 5xx / 429 | `SyncResponse.retryable(retryAfter:)` | 退避 + 抖动，尊重 `retryAfter` |
| 401 / 403 | `SyncResponse.authRequired()` | 暂停整个队列，不清空重试次数 |
| 400 / 422 | `SyncResponse.rejected()` | 立即进入死信，不做无意义重试 |

服务端必须把幂等键和结果一起存下来，遇到重复键时回放原结果。这是“提交后超时”唯一安全的解法。

### 2. 创建队列

```dart
final queue = SyncQueue(
  store: JsonStringSyncStore(
    read: () async => (await prefs).getString('sync.queue'),
    write: (json) async => (await prefs).setString('sync.queue', json),
  ),
  transport: ApiTransport('https://api.example.com', client),
  backoff: const BackoffPolicy(initial: Duration(seconds: 2), maxAttempts: 6),
  conflictPolicy: ConflictPolicy.askUser,
);
await queue.init(); // 恢复上次会话遗留的操作
```

`JsonStringSyncStore` 可以接 `shared_preferences`、文件、安全存储或测试用的内存存储。套件本身不引入任何存储包。

### 3. 先写本地，再把意图入队

```dart
// 先改自己的状态，界面永远不等网络。
final tempId = 'local_${DateTime.now().microsecondsSinceEpoch}';
notes.insert(0, Note(id: tempId, title: title, body: body));

await queue.create(
  entity: 'note',
  entityId: tempId,
  payload: {'title': title, 'body': body},
);
```

后续编辑与删除：

```dart
await queue.update(
  entity: 'note',
  entityId: note.id,
  payload: {'title': nextTitle},
  basePayload: {'title': note.title}, // 你上次看到的值
  baseVersion: note.version,          // 服务端上次给的版本
);

await queue.delete(entity: 'note', entityId: note.id, baseVersion: note.version);
```

`basePayload` 与 `baseVersion` 是冲突检测与字段合并的前提，请从你后端加载的记录里带过来。

### 4. 把状态放上屏幕

```dart
SyncScope(
  queue: queue,
  child: MaterialApp(
    home: Scaffold(
      appBar: AppBar(
        actions: [
          SyncStatusChip(onTap: () => showPendingChangesSheet(context)),
        ],
      ),
      body: Column(
        children: [
          const SyncBanner(onTap: _openPending),
          Expanded(
            child: ListView(
              children: [
                for (final note in notes)
                  ListTile(
                    title: Text(note.title),
                    trailing: SyncBadge(
                      status: operationFor(queue, note.id)?.status,
                      showLabel: true,
                    ),
                  ),
              ],
            ),
          ),
        ],
      ),
    ),
  ),
);
```

```dart
SyncOperation? operationFor(SyncQueue queue, String id) {
  for (final op in queue.operations) {
    if (op.entityId == id || queue.resolveId(op.entityId) == id) return op;
  }
  return null;
}
```

随时打开检查器：

```dart
Navigator.of(context).push(
  MaterialPageRoute(builder: (_) => SyncInspectorScreen(queue: queue)),
);
```

## 引擎保证

- **先持久化，再发送。** 每次状态变化都先写入存储，再发请求、再发事件。崩溃不会让界面显示存储没接受的状态。
- **在途恢复。** 以 `sending` 持久化的操作，下次启动会变回 `retrying`，用同一个幂等键重发。
- **按实体保序。** 每个实体只有队头可发送。失败或冲突的队头会挡住该实体的后续写入（也只挡这个实体），状态永远不会乱序。
- **只在首次尝试前合并。** 连续未发送的编辑会合并；创建 + 更新合并进创建；创建 + 丢弃两者抵消；更新 + 删除变成删除。已经离开设备的操作绝不被修改。
- **创建在途时删除。** 删除会等待创建的结果，然后自动改指向服务端 ID。
- **临时 ID 回填。** 映射会持久化，队列操作的 `entityId` 以及 payload 里嵌套的 map/list 都会递归替换。
- **有限重试。** 带抖动的指数退避、上限、以及必须由人处理的死信状态。手动重试会清零次数。
- **冲突循环上限。** `clientWins` / `fieldMerge` 会以**新**操作 ID 在服务端版本上重放；超过 `maxConflictRetries` 就挂起，不空转。
- **迟到的响应无效。** 用户已丢弃的操作，即使响应后到，也不会改状态、不会发事件。
- **时钟漂移保护。** 重试时间超过 24 小时（设备时间被改）会被拉回现在，而不是把任务搁置几年。
- **Schema 保护。** 更新版本写下的队列不会被半解析，宁可不用。

## 冲突策略

| 策略 | 行为 | 适用 |
| --- | --- | --- |
| `serverWins` | 丢弃本地编辑，回传服务端记录，并重定后续写入的基线 | 服务端权威的数据 |
| `clientWins` | 在服务端版本上重发完整本地 payload | 以本机为准 |
| `fieldMerge` | 只把本次改动的字段盖到服务端记录上 | 两台设备改不同字段 |
| `askUser` | 挂起并打开逐字段面板：合并 / 保留我的 / 保留对方 / 丢弃 | 用户在乎的内容 |

```dart
queue.setConflictPolicy(ConflictPolicy.fieldMerge);
```

## 事件：把乐观界面回滚

```dart
queue.events.listen((event) {
  if (event is SyncApplied) {
    // event.serverRecord 是权威结果，版本号从它取。
  } else if (event is SyncIdsReconciled) {
    // event.temporaryId -> event.serverId
  } else if (event is SyncDiscarded || event is SyncFailed) {
    // 恢复你在乐观修改前保存的快照。
  }
});
```

## 配置项

```dart
SyncQueue(
  store: ...,                     // 必填
  transport: ...,                 // 必填
  backoff: const BackoffPolicy(
    initial: Duration(seconds: 2),
    multiplier: 2,
    maxDelay: Duration(minutes: 2),
    jitter: 0.2,                  // 0 表示关闭抖动
    maxAttempts: 5,
  ),
  conflictPolicy: ConflictPolicy.askUser,
  scheduler: TimerSyncScheduler(), // 测试里注入 ManualSyncScheduler
  clock: DateTime.now,             // 可注入，便于测试
  idGenerator: myIdGenerator,      // 可注入，便于测试
  accountId: 'user_42',            // 只发送该账号的操作
  maxLogEntries: 200,
  maxConflictRetries: 2,
  autoStart: true,
  online: true,
);
```

控制方法：`pause()`、`resume()`、`setOnline(bool)`、`syncNow()`、`retry(id)`、`retryAllFailed()`、`discard(id)`、`resolveConflict(id, choice)`、`switchAccount(id)`、`setConflictPolicy(policy)`、`resumeWithAuth()`、`clearLog()`。

## 演示 App

```bash
flutter pub get
flutter run
```

*Field Notes* 自带一个假版本服务器。展开 **Simulated backend** 可以切离线、加 1.2 秒延迟、让下两次请求失败，或在“另一台设备”修改记录后再本地编辑，制造真实冲突。套件里每个界面都能从这个页面点出来。

## 测试

```bash
flutter analyze   # No issues found
flutter test      # 110 tests
```

覆盖范围：

- 退避增长、上限、抖动边界与确定性；
- 序列化往返、损坏 payload、变更字段检测；
- 按实体 FIFO、跨实体并行、合并规则（含“首次尝试后不再合并”）、payload 隔离；
- 重试、429 `retryAfter`、死信、手动重试、丢弃、迟到响应；
- 四种冲突策略、后续写入重定基线、循环上限；
- 登录失效阻塞、离线闸门、暂停/恢复、账号切换；
- 持久化、在途恢复、时钟漂移、新版本 schema；
- 全部控件深浅主题、点击区域、**320dp + 3.0 倍字号**与 **360dp + 2.0 倍字号**布局；
- 两种主题的状态栏图标对比度，以及演示编辑器关闭时的键盘收起。

## 你需要自己提供

这是刻意做成客户端的队列。你需要提供：

- 登录与 token 刷新（`authRequired` 会告诉你何时需要）；
- 网络状态检测（调用 `queue.setOnline(...)`）；
- 尊重幂等键并返回版本号的后端；
- 可 JSON 化的 payload（`String`、`num`、`bool`、`null`、map、list）；
- 每个 isolate 一个队列。后台 isolate 需要自己的队列，或给存储加跨进程锁。

## 目录

```
lib/
  syncspool_kit.dart              统一导出
  src/
    engine/   sync_queue.dart、backoff_policy.dart、sync_store.dart、
              sync_transport.dart、sync_scheduler.dart
    model/    sync_operation.dart、sync_response.dart、sync_event.dart
    widgets/  sync_status_chip.dart、sync_banner.dart、sync_scope.dart、
              pending_changes_sheet.dart、conflict_sheet.dart
    screens/  sync_inspector_screen.dart
    theme/    sync_theme.dart
    demo/     demo_app.dart、demo_notes.dart、fake_server.dart
test/                             110 项测试
tool/                             打包与营销素材
```

## 授权

商业授权，一次买断，可用于不限数量的 App。详见 [`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md)。禁止把源码作为模板/套件二次分发。

Flutter 与 Dart 是 Google LLC 的商标。本套件与 Google 无隶属或背书关系。

---

## Flutter Production Suite 全家桶

十款零依赖 Flutter 套件，合计 1,731 项测试。本仓是其中之一——[10-in-1 全家桶](https://stephencolor.gumroad.com/l/flutter-production-suite) 一次拿到全部十款，**$14.90**，逐款单买则要 $19.00。

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite">
    <img src="showcase/series-cover-1280x720.png" alt="Flutter Production Suite 十款套件" width="880">
  </a>
</p>

| # | 套件 | 它解决什么 |
|---|------|-----------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | 流式 AI 对话 + 订阅付费墙 |
| 02 | [VoiceMode Kit](https://github.com/StephenColor/flutter-voice-mode-kit) | 全屏语音助手：波形、聆听与打断 |
| 03 | [StreamKit](https://github.com/StephenColor/flutter-streaming-markdown-kit) | 流式 Markdown 聊天界面：代码块与工具调用卡片 |
| 04 | [PaywallFlow Kit](https://github.com/StephenColor/flutter-paywall-flow-kit) | 六套付费墙与试用漏斗，共用一套购买状态机 |
| 05 | **SyncSpool Kit**（本套件） | 离线优先同步队列与同步状态 UI |
| 06 | [FirstRun Kit](https://github.com/StephenColor/flutter-firstrun-kit) | 首启引导、权限预热与聚光灯导览 |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | 多步向导表单：异步校验、分支与草稿续填 |
| 08 | [PaletteKit](https://github.com/StephenColor/flutter-palette-kit) | 命令面板：模糊搜索、排序与标签分面 |
| 09 | [SlotForge Kit](https://github.com/StephenColor/flutter-slotforge-kit) | 预约时段、日程与跨时区墙钟时间 |
| 10 | [BoardForge Kit](https://github.com/StephenColor/flutter-boardforge-kit) | 看板引擎：分数排序键、WIP 上限、批量撤销 |

每个仓库的授权一致：可用于任意数量的 App、可修改、可闭源发布。购买全家桶拿到的是同样的十个包，
外加一份总览 README 和一个列明每款版本与测试数的清单。
