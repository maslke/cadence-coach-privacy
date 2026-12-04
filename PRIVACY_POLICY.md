# 步频助手 / Cadence Coach 隐私政策

开发者：maslke

联系邮箱：cadencecoach.support@gmail.com

生效日期：2026-12-05

适用包名：`com.maslke.cadence`。本政策对应当前版本的应用内隐私说明。

## 简体中文

### 我们处理的数据

为了提供训练功能，应用会处理训练设置，例如目标步频、时长、训练方案、音效、音量、反馈方式、主题、提醒计划和蓝牙延迟设置。您允许“附近的设备”权限后，应用还会保存本地派生的耳机标识、设备显示名称及该耳机的延迟设置。应用也会保存训练记录，例如开始和结束时间、有效与暂停时长、完成状态、目标与实际步频样本、估算步数及所用训练配置。应用不要求您提供姓名、手机号、邮箱或账号。应用还会按训练 ID 保存成就计次凭据、已获得徽章和佩戴状态。

### 传感器数据

训练运行期间，应用优先读取系统步伐检测器；该传感器不可用或未获身体活动权限时，可使用加速度计估算步频。原始加速度数据仅在内存中实时计算，不写入数据库，也不包含在导出文件中。应用只保存计算后的步频样本和步数。

### 处理目的

这些数据仅用于播放训练节拍、显示实时步频和步数、生成总结和趋势、恢复设置、发送重复提醒，以及在您主动操作时导出或恢复数据。购买相关信息用于查询商品、处理可选的一次性支持购买及完成消费确认。

### 存储、网络与系统备份

训练记录和设置默认保存在 Android 应用沙箱内。训练进行期间，应用会维护一份原子写入的本地恢复快照，用于在中断后恢复训练；训练结束后会删除该快照。应用还会在不参与备份的应用存储中保留小型滚动诊断日志和最近一次未处理崩溃，用于排查问题。应用包含 Google Play Billing 引入的网络访问权限，用于查询商品、处理可选的一次性支持购买及消费确认。付款由 Google Play 处理，应用不会读取银行卡或银行账户信息；商品 ID、购买状态和购买令牌仅在内存中用于处理购买，不保存交易明细，也不发送到开发者服务器。训练数据和应用本机的“生产诊断”报告不会发送给购买服务。应用不连接开发者自有服务器，未接入广告 SDK 或独立分析 SDK；本机“生产诊断”报告不会自动上传。另行集成的 Google Play Billing 及其服务组件可能在购买客户端连接或使用时，通过 HTTPS 自动向 Google 发送购买服务诊断，包括连接和错误事件、应用与 SDK 版本、Android 及设备信息、网络信息和随机生成的购买会话标识。这些诊断用于分析购买服务运行、错误和性能，与训练记录及本机报告不同；应用没有关闭这项 SDK 诊断收集的开关。Google 服务端的数据处理和保留受 Google 条款和隐私政策约束；应用未提供删除该服务端诊断数据的机制。如果设备开启 Android 系统备份，系统可能按照设备和账号设置，对应用数据库及偏好设置进行加密备份或设备间迁移；活跃训练快照不参与备份。该过程由操作系统及其备份服务管理，不由应用主动上传。

### 权限与系统能力

• 身体活动：使用硬件步伐检测器；拒绝后可在支持的设备上改用加速度计估算。 • 附近的设备：识别当前蓝牙音频设备，为每副耳机分别应用延迟设置。 • 通知：显示训练控制通知和计划提醒。 • 振动：提供节拍或训练结束反馈。 • 前台服务与唤醒锁：在锁屏或后台训练时维持节拍和计时。 • 开机完成：设备重启后恢复已启用的提醒计划。 网络与 Google Play Billing：查询商品并完成可选支持购买，核心训练可离线使用。

### 您的控制权与保留期限

您可以在“数据管理”中导出 CSV、导出或恢复 JSON 备份，也可以清除全部训练记录。“生产诊断”仅在您主动选择保存位置后导出本机技术报告；诊断日志会自动滚动，并在清除应用数据或卸载应用时删除。训练数据会保留到您主动删除、清除应用数据或卸载应用为止；系统备份副本的保留与删除由设备备份设置管理。您主动导出的文件由所选存储位置或存储服务管理，请自行妥善保管和删除。删除单条训练会保留其成就计次凭据；清除全部训练数据默认同时清除成就，也可明确选择保留。JSON 备份可包含成就凭据和已获得徽章。

### 安全与政策更新

开发者为 maslke，隐私问题或数据请求请联系 cadencecoach.support@gmail.com。应用使用 Android 应用沙箱保护本地数据，但任何存储方式都无法保证绝对安全。导出文件离开应用沙箱后，其安全性取决于您选择的位置和服务。功能或数据处理方式发生变化时，本说明会相应更新。

## 繁體中文

### 我們處理的資料

為了提供訓練功能，應用程式會處理訓練設定，例如目標步頻、時間、訓練方案、音效、音量、回饋方式、主題、提醒計畫和藍牙延遲設定。您允許“附近的裝置”權限後，應用程式還會儲存本地派生的耳機標識、裝置顯示名稱及該耳機的延遲設定。應用程式也會儲存訓練紀錄，例如開始和結束時間、有效與暫停時間、完成狀態、目標與實際步頻樣本、估算步數及所用訓練設定。應用程式不要求您提供姓名、手機號、電子郵件或帳號。應用程式也會按訓練 ID 儲存成就計次憑據、已獲得徽章和佩戴狀態。

### 感測器資料

訓練執行期間，應用程式優先讀取系統步伐偵測器；該感測器不可用或未獲身體活動權限時，可使用加速度計估算步頻。原始加速度資料僅在記憶體中即時計算，不寫入資料庫，也不包含在匯出檔案中。應用程式只儲存計算後的步頻樣本和步數。

### 處理目的

這些資料僅用於播放訓練節拍、顯示即時步頻和步數、產生總結和趨勢、恢復設定、傳送重複提醒，以及在您主動操作時匯出或恢復資料。購買相關資訊用於查詢商品、處理可選的一次性支援購買及完成消費確認。

### 儲存、網路與系統備份

訓練紀錄和設定預設儲存在 Android 應用程式沙箱內。訓練進行期間，應用程式會維護一份原子寫入的本地恢復快照，用於在中斷後恢復訓練；訓練結束後會刪除該快照。應用程式還會在不參與備份的應用程式儲存中保留小型滾動診斷日誌和最近一次未處理崩潰，用於排查問題。應用程式包含 Google Play Billing 引入的網路訪問權限，用於查詢商品、處理可選的一次性支援購買及消費確認。付款由 Google Play 處理，應用程式不會讀取銀行卡或銀行帳戶資訊；商品 ID、購買狀態和購買令牌僅在記憶體中用於處理購買，不儲存交易明細，也不傳送到開發者伺服器。訓練資料和應用程式本機的“生產診斷”報告不會傳送給購買服務。應用程式不連線開發者自有伺服器，未接入廣告 SDK 或獨立分析 SDK；本機“生產診斷”報告不會自動上傳。另行整合的 Google Play Billing 及其服務元件可能在購買客戶端連線或使用時，透過 HTTPS 自動向 Google 傳送購買服務診斷，包括連線和錯誤事件、應用程式與 SDK 版本、Android 及裝置資訊、網路資訊和隨機產生的購買會話標識。這些診斷用於分析購買服務執行、錯誤和效能，與訓練紀錄及本機報告不同；應用程式沒有關閉這項 SDK 診斷收集的開關。Google 服務端的資料處理和保留受 Google 條款和隱私權政策約束；應用程式未提供刪除該服務端診斷資料的機制。如果裝置開啟 Android 系統備份，系統可能按照裝置和帳號設定，對應用程式資料庫及偏好設定進行加密備份或裝置間遷移；活躍訓練快照不參與備份。該過程由作業系統及其備份服務管理，不由應用程式主動上傳。

### 權限與系統能力

• 身體活動：使用硬體步伐偵測器；拒絕後可在支援的裝置上改用加速度計估算。 • 附近的裝置：識別目前藍牙音訊裝置，為每副耳機分別套用延遲設定。 • 通知：顯示訓練控制通知和計畫提醒。 • 振動：提供節拍或訓練結束回饋。 • 前景服務與喚醒鎖：在鎖定螢幕或背景訓練時維持節拍和計時。 • 開機完成：裝置重啟後恢復已啟用的提醒計畫。 網路與 Google Play Billing：查詢商品並完成可選支援購買，核心訓練可離線使用。

### 您的控制權與保留期限

您可以在“資料管理”中匯出 CSV、匯出或還原 JSON 備份，也可以清除全部訓練紀錄。“生產診斷”僅在您主動選擇儲存位置後匯出本機技術報告；診斷日誌會自動滾動，並在清除應用程式資料或解除安裝應用程式時刪除。訓練資料會保留到您主動刪除、清除應用程式資料或解除安裝應用程式為止；系統備份副本的保留與刪除由裝置備份設定管理。您主動匯出的檔案由所選儲存位置或儲存服務管理，請自行妥善保管和刪除。刪除單筆訓練會保留其成就計次憑據；清除全部訓練資料預設同時清除成就，也可明確選擇保留。JSON 備份可包含成就憑據和已獲得徽章。

### 安全與政策更新

開發者為 maslke，隱私權問題或資料請求請聯絡 cadencecoach.support@gmail.com。應用程式使用 Android 應用程式沙箱保護本地資料，但任何儲存方式都無法保證絕對安全。匯出檔案離開應用程式沙箱後，其安全性取決於您選擇的位置和服務。功能或資料處理方式發生變化時，本說明會相應更新。

## English

### Data we process

To provide workout features, the app processes settings such as target cadence, duration, plan, sound, volume, feedback, theme, reminders, and Bluetooth latency. When you allow Nearby devices, it also stores a locally derived headphone key, the device display name, and that headphone’s delay setting. It also saves workout records such as start and end time, active and paused duration, completion status, target and actual cadence samples, estimated steps, and the workout configuration used. The app does not require your name, phone number, email address, or an account. The app also stores achievement credit keyed by workout ID, earned badges and the equipped badge.

### Sensor data

While a workout is running, the app prefers the system step detector. If that sensor is unavailable or physical activity permission is not granted, it can use the accelerometer to estimate cadence. Raw acceleration values are processed in memory only. They are not written to the database or included in exports. Only calculated cadence samples and step counts are saved.

### Why data is processed

Data is used to play workout ticks, display live cadence and steps, create summaries and trends, restore settings, deliver repeating reminders, and export or restore data when requested. Purchase information is used to query products, process optional one-time support purchases, and confirm consumption.

### Storage, network, and system backup

Workout records and settings are stored in the Android app sandbox by default. While a workout is active, an atomic local recovery snapshot is maintained so an interrupted session can be restored; it is removed when the session ends. A small rotating diagnostic log and the most recent unhandled crash are stored in no-backup app storage for troubleshooting. The app includes network permission from Google Play Billing to query products, process optional one-time support purchases, and confirm consumption. Google Play processes payments; the app does not read payment card or bank account information. Product IDs, purchase states, and purchase tokens are handled in memory without storing transaction details or sending them to a developer server. Workout data and the local Production Diagnostics report are not sent to the billing service. The app has no developer-operated server, advertising SDK, or separate analytics SDK. The local Production Diagnostics report is not uploaded automatically. Separately, Google Play Billing and its service components may automatically send service diagnostics to Google over HTTPS when the billing client connects or is used, including billing connection and error events, app and SDK versions, Android and device information, network information, and a randomly generated billing-session identifier. These diagnostics help analyze billing operation, errors, and performance; they are distinct from workout records and the local report. The app provides no switch to disable this SDK diagnostic collection. Google service-side handling and retention are governed by Google terms and privacy policy; the app does not provide a mechanism to delete those service-side diagnostics. If Android system backup is enabled, the operating system may make an encrypted backup of the app database and preferences or transfer them to another device according to device and account settings. The active-session snapshot is excluded from that backup. This is managed by the operating system and its backup service, not uploaded directly by the app.

### Permissions and system capabilities

• Physical activity: use the hardware step detector; supported devices can fall back to accelerometer estimates if denied. • Nearby devices: identify the active Bluetooth audio device so each headphone can use a separate delay setting. • Notifications: show workout controls and scheduled reminders. • Vibration: provide tick or workout-completion feedback. • Foreground service and wake lock: maintain ticks and timing during lock-screen or background workouts. • Boot completed: restore enabled reminder schedules after a restart. Network access and Google Play Billing: query products and complete optional support purchases; core training works offline.

### Your controls and retention

Data Management lets you export CSV, export or restore a JSON backup, and clear all workout records. Production Diagnostics lets you review and export a local technical report only when you choose a destination. Diagnostic logs rotate automatically and are deleted when app data is cleared or the app is uninstalled. Workout data remains until you delete it, clear app storage, or uninstall the app. Retention and deletion of system backup copies are controlled by the device backup settings. Files you export are managed by the storage location or provider you choose. You are responsible for securing and deleting those files. Deleting a single workout keeps its achievement credit; clearing all training data also clears achievements by default, with an explicit option to keep them. JSON backups can include achievement credit and earned badges.

### Security and policy updates

The developer is maslke. For privacy questions or data requests, contact cadencecoach.support@gmail.com. The app relies on the Android app sandbox to protect local data, but no storage method can guarantee absolute security. After export, file security depends on the destination and service you choose. This policy will be updated when features or data practices change.
