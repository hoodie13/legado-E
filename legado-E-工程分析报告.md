# 阅读 Sigma（legado-E）工程分析报告

> 分析对象：`d:\GITHUB\legado-E`
> 分析时间：2026-12-04
> 基座：Legado（开源阅读）3.x，本仓库为 `Luoyacheng/legado-E` 的下游 fork（`hoodie13/legado-E`）

---

## 1. 工程概览

### 1.1 基本信息

| 项 | 值 |
|---|---|
| 应用名 | 阅读 Sigma（`app_name`） |
| applicationId | `io.legado.app`（debug `.debug` / release `.release`） |
| minSdk / targetSdk / compileSdk | 21 / 36 / 36（见 `gradle.properties` 的 `compile_sdk_version`） |
| 语言 | Kotlin 2.3.10 + 少量 Java（EPUB/MOBI 解析库） |
| 构建 | AGP 8.13.2，Gradle Wrapper，KSP |
| JVM | Java 17（`sourceCompatibility` / `jvmToolchain(17)`） |
| 代码规模 | 976 个 `.kt/.java` 文件，约 37,373 行 |
| 组件数量 | 53 个 Activity、10 个 Service、1 个 BroadcastReceiver |
| 依赖注入 | **无**（无 Hilt/Koin/Dagger，全部手动管理单例） |
| 架构模式 | MVVM + ViewBinding，`BaseActivity`/`VMBaseActivity`/`BaseFragment`/`BaseViewModel` 基类体系 |

### 1.2 工程结构

```
legado-E/
├── app/                          # 主应用模块（全部业务逻辑）
│   ├── schemas/                  # Room schema 导出
│   └── src/main/java/io/legado/app/
│       ├── App.kt                # Application，全局初始化
│       ├── api/                  # 内置 HTTP 服务的接口层
│       ├── base/                 # Activity/Fragment/ViewModel 基类
│       ├── constant/             # 常量、EventBus key、IntentAction、偏好键
│       ├── data/                 # Room：AppDatabase、dao/、entities/
│       ├── exception/            # 自定义异常
│       ├── help/                 # 辅助层：网络、缓存、备份、正文处理、JS 扩展
│       ├── lib/                  # 自研/封装库：主题、对话框、WebDAV、Cronet、MOBI
│       ├── model/                # 业务模型：规则引擎、书籍、朗读、RSS、下载
│       ├── receiver/             # 广播接收器
│       ├── service/              # 10 个前台/后台 Service
│       ├── ui/                   # 全部界面（53 个 Activity）
│       ├── utils/                # 工具扩展函数
│       └── web/                  # 内置 Web 服务器（NanoHTTPD / WebSocket）
├── modules/
│   ├── book/                     # EPUB / UMD 解析库（epublib、umdlib）
│   ├── rhino/                    # Rhino JS 引擎封装（书源 JS 规则执行）
│   └── web/                      # Web 阅读器前端（Vue，构建产物在 assets/web/vue）
└── .github/workflows/            # CI：test.yml / web.yml / release.yml / cronet.yml / stale.yml
```

### 1.3 关键第三方库

| 用途 | 库 | 版本 |
|---|---|---|
| 网络 | OkHttp | 5.3.2 |
| 网络（Chromium 栈） | Cronet（自编译封装） | 128.0.6613.40 |
| HTML 解析 | Jsoup / JsoupXpath | 1.16.2 |
| JSON 解析 | Gson / JsonPath | 2.13.2 |
| 数据库 | Room + KSP | 2.7.1 |
| 协程 | kotlinx-coroutines | 1.10.2 |
| JS 引擎 | Rhino | 1.8.1 |
| 图片 | Glide | 5.0.5 |
| 媒体播放 | Media3 / ExoPlayer | 1.8.0 |
| 视频 | GSYVideoPlayer + DanmakuFlameMaster | — |
| 内置 HTTP 服务 | NanoHTTPD | — |
| 事件总线 | LiveEventBus | — |

---

## 2. 整体架构

### 2.1 分层视图

```
┌─────────────────────────────────────────────────────┐
│  UI 层  ui/ (53 Activity + Fragment)                 │
│  BaseActivity / VMBaseActivity / VMBaseFragment      │
└───────────────┬─────────────────────────────────────┘
                │ ViewModel（BaseViewModel，协程封装）
┌───────────────▼─────────────────────────────────────┐
│  业务模型层  model/                                   │
│  webBook/  analyzeRule/  localBook/  ReadBook        │
│  CacheBook / Download / ReadAloud / rss / remote     │
└───────────────┬─────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────┐
│  辅助层  help/                                        │
│  http/  cache/  backup/  book/  js 扩展              │
└───────────────┬─────────────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────┐
│  数据层  data/                                        │
│  AppDatabase（Room，v89）  + 21 Entity / 21 DAO       │
└─────────────────────────────────────────────────────┘
```

### 2.2 全局单例与初始化

`App.kt`（`io.legado.app.App`）是唯一入口，`onCreate()` 按序初始化：

1. `CrashHandler` —— 全局崩溃捕获
2. `applyDayNightInit()` —— 夜间模式
3. `defaultSharedPreferences.registerOnSharedPreferenceChangeListener(AppConfig)` —— 偏好监听
4. 异步协程内继续：
   - `LogUtils.init()` —— 日志
   - `Cronet.preDownload()` —— 预下载 Cronet `.so`
   - `LiveEventBus.config()` —— 事件总线
   - `DefaultData.upVersion()` —— 内置数据升级
   - `AppFreezeMonitor` / `DispatchersMonitor` —— 卡顿与协程调度监控
   - `initRhino()` —— 注册 JS 引擎的类型包装
   - `appDb.cacheDao.clearDeadline()` —— 清理过期缓存
   - `RuleBigDataHelp.clearInvalid()` / `BookHelp.clearInvalidCache()` —— 清理无效数据
   - `ChineseUtils.preLoad()` —— 预加载简繁转换
   - `AppWebDav.downloadAllBookProgress()` —— 同步阅读进度

**全局访问点**：`appDb`（`data/AppDatabase.kt:60`，懒加载 Room 实例）、`appCtx`（splitties 库提供）。

**无依赖注入**：所有 `object` 单例（`WebBook`、`CacheBook`、`ReadAloud`、`Backup`、`AppWebDav` 等）直接通过 Kotlin `object` 全局访问。

### 2.3 通信机制

- **LiveEventBus**：跨组件事件，key 定义在 `constant/EventBus.kt`（如 `UP_BOOKSHELF`、`ALOUD_STATE`、`AUDIO_PROGRESS`、`UP_CONFIG`）
- **Intent Action**：Service 控制，定义在 `constant/IntentAction.kt`
- **Kotlin Flow**：DAO 层 `Flow<List<T>>` 驱动 UI 自动刷新
- **Room LiveData**：`BookGroupDao.show` 等

---

## 3. 功能模块与代码路径

### 3.1 书源规则引擎（核心功能）

**总体调用链**：

```
BookSource（规则 JSON）
   → AnalyzeUrl（解析 URL、@js、page、POST 表单、请求头）
   → HttpHelper.okHttpClient（OkHttp / Cronet 发起请求）
   → AnalyzeRule（按规则类型拆分并解析）
        ├─ AnalyzeByJSoup    CSS 选择器
        ├─ AnalyzeByXPath    XPath
        ├─ AnalyzeByJSonPath JSONPath
        └─ AnalyzeByRegex    正则
   → WebBook（组装 Book / BookChapter / 正文）
```

**关键文件**

| 文件 | 说明 |
|---|---|
| `model/analyzeRule/AnalyzeUrl.kt`（978 行） | URL 规则解析：`@js`、`<js></js>`、`{{page}}` 分页、`analyzeFields()` 解析表单字段 |
| `model/analyzeRule/AnalyzeRule.kt`（973 行） | 规则求值核心：`getString` / `getStringList` / `getElements`，带规则缓存 |
| `model/analyzeRule/RuleAnalyzer.kt`（377 行） | 规则字符串分词：`splitRule()` 按 `&&`、`||`、`%%`、`@`、`##` 等切分 |
| `model/analyzeRule/AnalyzeByJSoup.kt`（524 行） | CSS 选择器解析 |
| `model/analyzeRule/AnalyzeByXPath.kt` | XPath 解析（基于 JsoupXpath） |
| `model/analyzeRule/AnalyzeByJSonPath.kt` | JSONPath 解析 |
| `model/analyzeRule/AnalyzeByRegex.kt` | 正则解析 |
| `model/analyzeRule/CustomUrl.kt` | URL 特殊语法 |

**规则语法**（详见 `app/src/main/assets/web/help/md/ruleHelp.md`）

| 语法 | 含义 | 实现位置 |
|---|---|---|
| `@@` | 默认规则，直取文本 | `AnalyzeRule.SourceRule.init` |
| `@css:` / 直接写 | CSS 选择器 | `AnalyzeByJSoup.kt` |
| `@XPath:` / 以 `//` 开头 | XPath | `AnalyzeByXPath.kt`（seimicrawler JXDocument） |
| `@Json:` / 以 `$.` 开头 | JSONPath | `AnalyzeByJSonPath.kt`（jayway JsonPath） |
| `##匹配##替换[##first]` | 正则替换，`$1..$n` 引用分组 | `AnalyzeByRegex.kt` |
| `@js:` / `<js></js>` | 执行 JavaScript | `AnalyzeRule.splitSourceRule` + `evalJS` |
| `@webjs:` | 后台 WebView 执行 JS | `help/http/BackstageWebView.kt` |
| `@put:{...}` / `@get:{...}` / `{{...}}` | 变量存取值 | `AnalyzeRule.SourceRule` |
| `&&` / `\|\|` / `%%` | 合并 / 取首个非空 / 交叉合并 | `RuleAnalyzer.splitRule` |
| `url,{"method":...}` | URL 选项（method/headers/body/charset/retry/webView/js/dnsIp 等） | `AnalyzeUrl.UrlOption` |

**CSS 选择器进阶语法**（`AnalyzeByJSoup.kt`）：`tag.div[-1,3:-2]` 索引切片、`!` 排除、`:` 索引选择；结果动作支持 `text/textNodes/ownText/html/all/属性名`。

**内置性能缓存**：`AnalyzeRule` 中 `stringRuleCache` / `regexCache` / `scriptCache` 各限 16 条，`topScopeRef` 用弱引用，是规则解析性能的关键点。

**书源在线调试**：`ui/book/source/debug/BookSourceDebugModel.kt` → `Debug.startDebug`，规则 key 前缀决定调试流程：URL=详情、`::`=发现、`++`=目录、`--`=正文、其它=搜索。

**四个业务流程入口**（`model/webBook/WebBook.kt`）

| 流程 | 方法 | 实现文件 |
|---|---|---|
| 搜索 | `searchBookAwait()` / `searchBook()` | `webBook/SearchModel.kt`、`webBook/BookList.kt` |
| 发现 | `exploreBookAwait()` | `webBook/BookList.kt` |
| 详情 | `getBookInfoAwait()` | `webBook/BookInfo.kt` |
| 目录 | `getChapterListAwait()` | `webBook/BookChapterList.kt` |
| 正文 | `getContentAwait()` | `webBook/BookContent.kt` |
| 精确搜索 | `preciseSearchAwait()` | 同 `WebBook.kt` |

**书源规则数据结构**（`data/entities/rule/`）

| 规则类 | 关键字段 |
|---|---|
| `SearchRule` | `checkKeyWord`、`bookList`、`name`、`author`、`intro`、`kind`、`lastChapter`、`updateTime`、`bookUrl`、`coverUrl`、`wordCount` |
| `ExploreRule` | 同上（无 `checkKeyWord`） |
| `BookInfoRule` | `init`、`name`、`author`、`intro`、`kind`、`lastChapter`、`updateTime`、`coverUrl`、`tocUrl`、`wordCount`、`canReName`、`downloadUrls` |
| `TocRule` | `preUpdateJs`、`chapterList`、`chapterName`、`chapterUrl`、`formatJs`、`isVolume`、`isVip`、`isPay`、`updateTime`、`nextTocUrl` |
| `ContentRule` | `content`、`subContent`、`title`、`nextContentUrl`、`webJs`、`sourceRegex`、`replaceRegex`、`imageStyle`、`imageDecode`、`payAction`、`callBackJs` |

### 3.2 JavaScript 规则引擎（Rhino）

**集成位置**

| 环节 | 文件 |
|---|---|
| 引擎封装 | `modules/rhino/src/main/java/com/script/rhino/RhinoScriptEngine.kt` |
| 类型包装注册 | `App.kt:223` `initRhino()` |
| 书源统一入口 | `data/entities/BaseSource.kt:325` `evalJS()` |
| JS 可调用 API | `help/JsExtensions.kt`、`help/JsEncodeUtils.kt`、`help/RegexJsExtensions.kt` |
| 用户文档 | `app/src/main/assets/web/help/md/jsHelp.md` |

**安全设计**

- `RhinoClassShutter.kt`：包级黑名单，禁止 `java.lang.Runtime/ProcessBuilder/Class/reflect`、`java.io.File`、`android.app.ActivityThread`、`com.script`、`org.mozilla` 等
- `RhinoWrapFactory` 对 `BookSource`/`RssSource`/`HttpTTS` 注册 `NativeBaseSource`，规则对象与 `BookChapter`/`ReadConfig` 注册 `ReadOnlyJavaObject`
- `SharedJsScope` 对 jsLib 共享作用域调用 `preventExtensions()`
- 执行限制：`instructionObserverThreshold=10000`（每 1 万条指令检查协程取消）、`maximumInterpreterStackDepth=1000`、递归深度上限 10

**JS 全局绑定**（三种 eval 上下文各不相同）

| 入口 | 可用全局变量 |
|---|---|
| `AnalyzeRule.evalJS`（规则求值） | `java`、`cookie`、`cache`、`source`、`book`、`result`、`baseUrl`、`chapter`、`title`、`src`、`nextChapterUrl`、`rssArticle`、`fromBookInfo` |
| `AnalyzeUrl.evalJS`（URL 规则） | `java`、`baseUrl`、`cookie`、`cache`、`page`、`key`、`speakText`、`speakSpeed`、`book`、`source`、`result`、`infoMap` |
| `BaseSource.evalJS`（书源级 JS） | `java`、`source`、`baseUrl`、`cookie`、`cache` |

**JS 可用的主要能力**（`JsExtensions.kt`）

- `ajax(url)` / `ajaxAll(urlList)` —— 同步 / 并发网络请求
- `connect(url)` —— 原始请求，返回 `StrResponse`
- `webView(html, url, js)` / `webViewGetSource(...)` / `webViewGetOverrideUrl(...)` —— 驱动隐藏 WebView 执行 JS
- `source.get()/put()`、`getVariable/putVariable`、`getLoginInfo/putLoginInfo` —— 书源变量与登录态存取
- `java.put()/get()` —— 净化规则变量（本 fork 增强）
- `java.searchBook(name)` —— 触发搜索（本 fork 增强）
- `openVideoPlayer()` / `startBrowser()` —— 拉起播放器 / 浏览器
- `cache` —— 三级缓存对象（`WebCacheManager`）
- `help/JsEncodeUtils.kt` —— md5、AES/DES/3DES、HMac、digest
- `help/RegexJsExtensions.kt` —— 正则扩展

### 3.3 网络层

**核心文件**

| 文件 | 作用 |
|---|---|
| `help/http/HttpHelper.kt:51` | `okHttpClient` 全局配置 |
| `help/http/HttpHelper.kt:129` | `okHttpClientManga`（漫画单独配置） |
| `help/http/HttpHelper.kt:152` | `getProxyClient()` 代理支持 |
| `help/http/OkHttpUtils.kt` | 请求构造扩展：`get/postForm/postJson/postMultipart/await` |
| `help/http/StrResponse.kt` | 响应封装（含 body/headers/url） |
| `help/http/CookieStore.kt` | Cookie 按二级域名存 Room `cookies` 表，内存缓存优先 |
| `help/http/CookieManager.kt` | Cookie 读写、会话 Cookie 合并 |
| `help/http/BackstageWebView.kt` | 后台 WebView 执行 JS 取源码（`@webjs:`） |
| `help/http/SSLHelper.kt` | 宽松 TLS（接受任意证书） |
| `help/http/DecompressInterceptor.kt` | 自动解压 |
| `help/http/ObsoleteUrlFactory.kt` | 把 `java.net.URL` 接到 OkHttp |
| `help/ConcurrentRateLimiter.kt` | 书源并发限速 |

**并发限速**（`help/ConcurrentRateLimiter.kt`）：书源 `concurrentRate` 支持 `1000`（间隔毫秒）或 `20/60000`（窗口内次数）两种格式；`AnalyzeUrl.getStrResponseAwait` 用 `withLimit {}` 包裹，JS 侧 `JsExtensions.get/post` 用 `withLimitBlocking`。超限抛 `ConcurrentException` 排队等待。

**OkHttp 配置要点**（`HttpHelper.kt:51-128`）

- 超时：connect/write 15s，read/call 60s
- `SSLHelper.unsafeSSLSocketFactory` —— 允许自签名证书
- 默认 UA 注入（`AppConfig.userAgent`），可传 `"null"` 去掉
- Cookie：仅在请求头带 `cookieJarHeader` 时启用 `CookieManager`
- 自定义 DNS：`AppConfig.addressCache` 域名→IP
- Cronet：`AppConfig.isCronet` 为真且 `.so` 加载成功时挂 `CronetInterceptor`
- 线程池命名 `OkHttp Dispatcher`

**Cronet**（`lib/cronet/`）

| 文件 | 作用 |
|---|---|
| `CronetLoader.kt` | 按 `BuildConfig.Cronet_Version` 下载并校验 `.so` |
| `CronetHelper.kt` | 构建 `cronetEngine`（HTTP/2、HTTP/3、Brotli、DNS Svcb） |
| `CronetInterceptor.kt` | OkHttp `Interceptor` 适配，失败自动回退 OkHttp |

### 3.4 阅读器（工程重心）

`ui/book/read/` 共 58 个文件，是最大子模块。

**界面体系**

| 类 | 文件 | 职责 |
|---|---|---|
| `BaseReadBookActivity` | `ui/book/read/BaseReadBookActivity.kt` | 方向、insets、菜单显隐 |
| `ReadBookActivity` | `ui/book/read/ReadBookActivity.kt` | 阅读主界面，实现大量回调接口 |
| `ReadView` | `ui/book/read/page/ReadView.kt` | 分页渲染，持有 `TextPageFactory` + 三页 `PageView` |
| `ReadMenu` | `ui/book/read/ReadMenu.kt` | 顶部/底部菜单、亮度、进度条 |
| `ReadBookViewModel` | `ui/book/read/ReadBookViewModel.kt` | 章节切换 `openChapter()` |

**翻页动画**（`constant/PageAnim.kt` + `ui/book/read/page/delegate/`）

| 常量 | 值 | 实现类 |
|---|---|---|
| `coverPageAnim` | 0 | `CoverPageDelegate` |
| `slidePageAnim` | 1 | `SlidePageDelegate` |
| `simulationPageAnim` | 2 | `SimulationPageDelegate`（仿真翻页） |
| `scrollPageAnim` | 3 | `ScrollPageDelegate`（滚动） |
| `noAnim` | 4 | `NoAnimPageDelegate` |

**排版与分页**（`ui/book/read/page/`）

- `provider/ChapterProvider.kt` —— 解析正文生成章节与页面
- `provider/TextChapterLayout.kt` / `TextPageFactory.kt` / `TextMeasure.kt` —— 文本测量与分页
- `entities/` —— `TextChapter`、`TextPage`、`TextLine`、`TextParagraph`、`TextPos`
- `entities/column/` —— `TextColumn`、`ImageColumn`、`ButtonColumn`、`ReviewColumn`

**章节切换流程**

1. 点目录 → `TocActivity` 返回章节 index
2. `ReadBookViewModel.openChapter(index)` → `model/ReadBook.kt:452`
3. `ReadBook.loadContent()` 载入正文
4. `ReadView.upContent()` → `TextPageFactory` 重新分页
5. 翻到边界 → `ReadBook.moveToNextChapter()` / `moveToPrevChapter()`

**阅读核心模型**：`model/ReadBook.kt`（1064 行），管理当前书籍、章节列表、正文缓存、朗读联动。

### 3.5 本地书籍解析

**格式分派**：`model/localBook/LocalBook.kt`，按 `Book.isEpub/isUmd/isPdf/isMobi` 分派；统一接口 `BaseLocalBookParse.kt`（`upBookInfo` / `getChapterList` / `getContent` / `getImage`）。

| 格式 | 解析器 | 关键点 |
|---|---|---|
| TXT | `model/localBook/TextFile.kt` | 编码识别 `utils/EncodingDetect.kt`（ICU4J）；章节切分靠 `txtTocRules` 规则库 + 启发式评分；无规则按 10KB 分块 |
| EPUB | `model/localBook/EpubFile.kt` | `EpubReader().readEpubLazy()`，优先 NCX 目录，回退 spine；实现在 `modules/book/me/ag2s/epublib/` |
| MOBI / AZW3 | `model/localBook/MobiFile.kt` | `lib/mobi/`，分 KF6/KF8 两套解析 |
| PDF | `model/localBook/PdfFile.kt` | `android.graphics.pdf.PdfRenderer`，每 10 页一章，正文渲染成图片 |
| UMD | `model/localBook/UmdFile.kt` | `modules/book/me/ag2s/umdlib/` |

**支持格式常量**：`constant/AppPattern.kt` → `bookFileRegex = .*\.(txt|epub|umd|pdf|mobi|azw3|azw)`

### 3.6 正文处理（ContentProcessor）

`help/book/ContentProcessor.kt`，按顺序执行：

1. 逐行 trim 重排
2. **替换净化**（`ReplaceRule`，正则带超时，超时自动禁用该规则）
3. 去除重复标题
4. 重新分段（`help/book/ContentHelp.kt` `reSegment`）
5. 简繁转换（`utils/ChineseUtils.kt`）
6. 特殊样式 HTML 保护（占位符替换，保留图片/标签）
7. 重新添加章节标题
8. NBSP 兼容处理
9. 段落缩进（`ReadBookConfig.paragraphIndent`）

### 3.7 数据层

**数据库**：`data/AppDatabase.kt`

| 项 | 值 |
|---|---|
| 库名 | `legado.db` |
| 版本 | **89** |
| Entity | **21 张表** + 1 个 DatabaseView（`book_sources_part`） |
| DAO | 21 个 |
| 迁移 | 32 个手写 `Migration`（v10→v43）+ 46 个 `AutoMigration`（v43→v89） |
| 老版本 | v1~v9 直接 `fallbackToDestructiveMigrationFrom` 重建 |

**表结构分组**

| 分组 | Entity → 表名 |
|---|---|
| 书籍 | `Book`→`books`、`BookChapter`→`chapters`、`BookGroup`→`book_groups`、`Bookmark`→`bookmarks`、`SearchBook`→`searchBooks`、`SearchKeyword`→`search_keywords` |
| 书源 | `BookSource`→`book_sources`、`RuleSub`→`ruleSubs`、`Cookie`→`cookies`、`Server`→`servers` |
| RSS | `RssSource`→`rssSources`、`RssArticle`→`rssArticles`、`RssStar`→`rssStars`、`RssReadRecord`→`rssReadRecords` |
| 配置 | `ReadRecord`→`readRecord`、`HttpTTS`→`httpTTS`、`KeyboardAssist`→`keyboardAssists`、`TxtTocRule`→`txtTocRules` |
| 规则/缓存 | `DictRule`→`dictRules`、`ReplaceRule`→`replace_rules`、`Cache`→`caches` |

**DAO 位置**：`data/dao/`，一个实体一个 DAO，通过 `appDb.xxxDao` 访问。最大是 `BookSourceDao`（371 行）。

**备份恢复**

| 文件 | 职责 |
|---|---|
| `help/storage/Backup.kt` | 打包：逐表导出 JSON + SharedPreferences → zip |
| `help/storage/Restore.kt` | 恢复：解压后逐表 `@Insert(REPLACE)` |
| `help/storage/BackupAES.kt` | 服务器密码 AES 加密 |
| `help/AppWebDav.kt` | WebDAV 上传下载，默认 `https://dav.jianguoyun.com/dav/` |
| `lib/webdav/WebDav.kt` | WebDAV 协议实现 |

**缓存**：`help/CacheManager.kt` 三级缓存

1. 内存 LRU（上限 50MB 防 OOM）
2. 磁盘 DB（`caches` 表，带 deadline）
3. 文件（`utils/ACache.kt`）

### 3.8 服务层（10 个 Service）

| Service | 文件 | 职责 |
|---|---|---|
| `TTSReadAloudService` | `service/TTSReadAloudService.kt` | 本地 TTS 朗读（Android TextToSpeech） |
| `HttpReadAloudService` | `service/HttpReadAloudService.kt` | 在线 TTS（Media3 ExoPlayer 播远端音频，支持边下边播） |
| `AudioPlayService` | `service/AudioPlayService.kt` | 音频播放（带歌词） |
| `VideoPlayService` | `service/VideoPlayService.kt` | 视频播放（带弹幕） |
| `CacheBookService` | `service/CacheBookService.kt` | 在线书离线缓存 |
| `DownloadService` | `service/DownloadService.kt` | 系统 DownloadManager 下载文件 |
| `ExportBookService` | `service/ExportBookService.kt` | 导出 TXT / EPUB / 分割 EPUB |
| `CheckSourceService` | `service/CheckSourceService.kt` | 批量校验书源 |
| `WebService` | `service/WebService.kt` | 内置 HTTP + WebSocket 服务 |
| `WebTileService` | `service/WebTileService.kt` | 快捷开关磁贴 |

朗读基类：`service/BaseReadAloudService.kt`，统一管理音频焦点、MediaSession、WakeLock/WifiLock、定时器、进度上报。
朗读派发：`model/ReadAloud.kt` `getReadAloudClass()`（`ttsEngine` 为数字且命中 `httpTTSDao` → HTTP TTS，否则本地 TTS）。

### 3.9 内置 Web 服务

**位置**：`service/WebService.kt` + `web/HttpServer.kt` + `web/WebSocketServer.kt`

| 项 | 值 |
|---|---|
| HTTP 端口 | 默认 **1122**（偏好 `webPort`，范围 1024–65530） |
| WebSocket 端口 | 默认 **1123**（HTTP 端口 + 1） |
| HTTP 框架 | NanoHTTPD |
| 前端 | `app/src/main/assets/web/`（Vue 阅读器在 `web/vue/`，源码在 `modules/web/`） |

**HTTP 接口**（控制器在 `api/controller/`）

| 方法 | 路径 |
|---|---|
| GET | `/getBookSource` `/getBookSources` `/getBookshelf` `/getChapterList` `/refreshToc` `/getBookContent` `/cover` `/image` `/getReadConfig` `/getRssSource` `/getRssSources` `/getReplaceRules` |
| POST | `/saveBookSource` `/saveBookSources` `/deleteBookSources` `/saveBook` `/deleteBook` `/saveBookProgress` `/addLocalBook` `/saveReadConfig` `/saveRssSource` `/saveRssSources` `/deleteRssSources` `/saveReplaceRule` `/deleteReplaceRule` `/testReplaceRule` |

**WebSocket 通道**（`web/socket/`）

| 路径 | 实现 |
|---|---|
| `/bookSourceDebug` | `BookSourceDebugWebSocket` —— 书源在线调试 |
| `/rssSourceDebug` | `RssSourceDebugWebSocket` —— RSS 源在线调试 |
| `/searchBook` | `BookSearchWebSocket` —— 局域网搜书 |

### 3.10 UI 导航结构

**入口**：`ui/welcome/WelcomeActivity.kt`（`Launcher1..7` 多个启动图标）→ `ui/main/MainActivity.kt`

**主容器**：`MainActivity`（`VMBaseActivity<ActivityMainBinding, MainViewModel>`），BottomNavigationView + ViewPager2

| Tab | Fragment | 路径 |
|---|---|---|
| 书架 | `BookshelfFragment1` / `BookshelfFragment2` | `ui/main/bookshelf/style1/`、`style2/` |
| 发现 | `ExploreFragment` | `ui/main/explore/ExploreFragment.kt` |
| RSS | `RssFragment` | `ui/main/rss/RssFragment.kt` |
| 我的 | `MyFragment` | `ui/main/my/MyFragment.kt` |

**主要业务界面**

| 功能 | 文件 |
|---|---|
| 书籍详情 | `ui/book/info/BookInfoActivity.kt` |
| 目录 | `ui/book/toc/TocActivity.kt` |
| 搜索 | `ui/book/search/SearchActivity.kt` |
| 发现展示 | `ui/book/explore/ExploreShowActivity.kt` |
| 书源管理 / 编辑 / 调试 | `ui/book/source/manage/BookSourceActivity.kt`、`source/edit/BookSourceEditActivity.kt`、`source/debug/BookSourceDebugActivity.kt` |
| RSS 源管理 | `ui/rss/source/manage/RssSourceActivity.kt` |
| 替换规则 | `ui/replace/ReplaceRuleActivity.kt` |
| 字典规则 | `ui/dict/rule/DictRuleActivity.kt` |
| TXT 目录规则 | `ui/book/toc/rule/TxtTocRuleActivity.kt` |
| 设置 | `ui/config/ConfigActivity.kt`（按 `configTag` 加载 Fragment） |
| 代码编辑器 | `ui/code/CodeEditActivity.kt` |
| 漫画阅读 | `ui/book/manga/ReadMangaActivity.kt` |
| 音频播放 | `ui/book/audio/AudioPlayActivity.kt` |
| 视频播放 | `ui/video/VideoPlayerActivity.kt` |
| 网页浏览 | `ui/browser/WebViewActivity.kt` |
| 源登录 | `ui/login/SourceLoginActivity.kt` |
| 导入分发 | `ui/association/`（`ImportBookSourceDialog` 等 10+ 个） |

**设置项**：`ui/config/ConfigTag.kt` 定义 `OTHER_CONFIG`、`THEME_CONFIG`、`BACKUP_CONFIG`、`COVER_CONFIG`、`WELCOME_CONFIG`，对应 `lib/prefs/fragment/PreferenceFragment` 子类。

**UI 基类**

| 类 | 文件 | 能力 |
|---|---|---|
| `BaseActivity<VB>` | `base/BaseActivity.kt` | ViewBinding、主题切换、背景图、状态栏/导航栏、菜单 tint、返回键、LiveEventBus |
| `VMBaseActivity<VB, VM>` | `base/VMBaseActivity.kt` | 增加 `abstract val viewModel` |
| `BaseFragment` | `base/BaseFragment.kt` | Toolbar 接管、菜单、多窗口刷新 |
| `VMBaseFragment<VM>` | `base/VMBaseFragment.kt` | 增加 ViewModel |
| `BaseViewModel` | `base/BaseViewModel.kt` | `AndroidViewModel` + `execute()` 协程封装（IO→Main） |
| `BaseDialogFragment` | `base/BaseDialogFragment.kt` | 软键盘适配、墨水屏适配 |

**可复用组件**

- 主题：`lib/theme/`（`ThemeStore`、`ThemeBottomNavigationVIew` 等 16 个文件）
- 对话框：`lib/dialogs/`（`AlertBuilder`、`AndroidDialogs`）+ `ui/widget/dialog/`
- 代码编辑：`ui/widget/code/CodeView.kt` + `ui/code/`
- 通用控件：`ui/widget/`（`TitleBar`、`SearchView`、`BatteryView`、`recycler/`、`seekbar/`、`text/`）

---

## 4. 本 fork（阅读 Sigma）相对原版 Legado 的差异

相对上游 `Luoyacheng/legado-E` 有 16 个提交，主要增量为：

| 功能 | 实现位置 |
|---|---|
| **导入口令分享**（`#L:` 前缀，剪贴板自动识别） | `utils/StringUtils.kt`（`toShibboleth`/`unShibboleth`，116 行新增）、`ui/main/MainActivity.kt`（`readShibboleth()`） |
| 支持书源 / 订阅源 / 字典 / TXT目录规则 / HTTP TTS 口令 | `StringUtils.BOOK_SOURCE = "sy"`、`RSS_SOURCE = "dy"`、`DICT_RULE = "zd"` 等 |
| 净化规则支持 `java.put` / `java.get` | `help/JsExtensions.kt` |
| `java.searchBook("name")` | `help/JsExtensions.kt` |
| 详情页标签点击搜索 | `ui/book/info/BookInfoActivity.kt` |
| 简介支持 `useweb` 浏览器渲染 | `help/book/ContentProcessor.kt`、`ui/book/read/...` |
| 音频歌词、视频弹幕 | `service/AudioPlayService.kt`、`service/VideoPlayService.kt`（上游已有，本 fork 强化） |
| README / 内置订阅源 / 阅读背景 | `README.md`、`assets/defaultData/rssSources.json`、`assets/bg/微信读书背景.jpg` |

---

## 5. 构建与持续集成

### 5.1 构建配置

- `app/build.gradle`：`flavorDimensions = ['mode']`，`productFlavors { app }`，即实际只有一个 `app` flavor
- BuildType：`release`（`minifyEnabled true` + `shrinkResources`）、`debug`
- 签名：`RELEASE_STORE_FILE` 属性存在时启用
- Room schema 导出到 `app/schemas/`
- 注意：`ksp { arg("room.incremental", "false") }` —— 本 fork 关闭了 Room 增量编译（原版为 `true`）

### 5.2 CI 工作流（`.github/workflows/`）

| 文件 | 触发 | 作用 |
|---|---|---|
| `test.yml` | **仅手动**（本 fork 已改为 `workflow_dispatch`；上游为 push 自动） | 构建签名 APK，产物上传 Artifact |
| `web.yml` | push/PR 改动 `modules/web/**` | pnpm 构建 Vue 前端 → 提交到 `assets/web/vue/` |
| `release.yml` | 手动 | 正式发版 |
| `cronet.yml` | 每周一 01:00 UTC | 更新 Cronet 版本 |
| `stale.yml` | 每 5 天 | 关闭陈旧 issue |

`test.yml` 的发布通道均为条件执行，需要相应 secret/variable 才会启用：`prerelease`（GitHub Release，写死上游仓库名）、`lanzou`（蓝奏云，4 个 Cookie secret）、`telegram`（BOT_TOKEN + CHANNEL_ID）、`gitee`（GITEE_TOKEN）、`update-storage`（S_GITHUB_TOKEN）。

---

## 6. 关键风险与注意点

| 项 | 说明 |
|---|---|
| **TLS 校验被完全关闭** | `HttpHelper.kt:61-64` 使用 `SSLHelper.unsafeSSLSocketFactory` + `unsafeHostnameVerifier`，这是书源抓取任意站点的需要，但整个 App 无 HTTPS 防护 |
| **Rhino 脚本执行** | 书源 JS 在 App 进程内执行，存在理论攻击面；`ReadOnlyJavaObject` 只保护了规则对象，未做全面沙箱 |
| **无混淆调试信息** | `release` 开启 minify，`mapping.txt` 由 CI 产出 |
| **数据库迁移复杂** | 79 个版本增量，v1–v9 直接丢库 |
| **`allowMainThreadQueries()`** | `AppDatabase.kt:65` 允许主线程查询，存在卡顿风险 |
| **CI 的发布通道** | 本 fork 的 `test.yml` 已改为手动触发，但发布 job 仍写死上游仓库名/账号，直接跑不会发版 |

---

## 7. 附：快速定位索引

| 想找什么 | 去看 |
|---|---|
| 书源如何解析 URL | `model/analyzeRule/AnalyzeUrl.kt` |
| 规则如何求值 | `model/analyzeRule/AnalyzeRule.kt` |
| 搜索/详情/目录/正文 | `model/webBook/WebBook.kt` |
| 阅读界面与翻页 | `ui/book/read/`（`ReadView`、`delegate/`） |
| 阅读核心状态 | `model/ReadBook.kt` |
| 正文净化 | `help/book/ContentProcessor.kt` |
| 数据库表结构 | `data/entities/` + `data/AppDatabase.kt` |
| 网络客户端 | `help/http/HttpHelper.kt` |
| JS API | `help/JsExtensions.kt` + `assets/web/help/md/jsHelp.md` |
| 内置 Web 接口 | `web/HttpServer.kt` + `api/controller/` |
| 备份恢复 | `help/storage/Backup.kt` / `Restore.kt` + `help/AppWebDav.kt` |
| 全局初始化 | `App.kt` |
| 常量与偏好键 | `constant/` |
